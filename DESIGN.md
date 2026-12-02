# Two-Way Sync: Salesforce <-> Tequity Operations Portal

## 1. Assumptions and Open Questions

Because the brief leaves traffic volume, webhook payload shape, outage backfill capabilities, portal concurrency, and portal timestamps unspecified, the design locks in the following engineering assumptions. Each item notes the open question to confirm with the client and how the architecture shifts if the answer flips.

### 1.1 Peak & Quiet Edit Rates and Outbound Rate Ceiling
- **Open Question:** What are the peak and quiet-hour edit rates (edits/sec) across the 5 million records on both sides, and can we batch updates via Salesforce's Composite/Collections API or must each edit be a single-record API call?
- **Assumption:**
  - **Portal edit rate:** **15 edits/sec** at peak (54,000 edits/hour) and **2 edits/sec** during quiet hours (7,200 edits/hour).
  - **Salesforce edit rate:** **15 edits/sec** at peak and **2 edits/sec** during quiet hours (inbound webhooks do not count against our 100 RPS outbound cap).
  - **Call granularity & worker ceiling:** Each portal save maps to **1 single-record Salesforce API call** (`POST` for create, `PATCH` for update). Our sync worker enforces a hard ceiling of **80 RPS**—leaving **20 RPS** (20%) headroom under Salesforce's 100 RPS cap for retries and burst safety.
- **If the answer goes the other way:** If peak portal traffic exceeds 80 edits/sec, single-record calls can never drain an outage backlog; we would coalesce multiple pending edits per record in the outbox and switch to Salesforce's batched `sObject Collections` API (up to 200 records per request).

### 1.2 Webhook Payload Scope (Partial Delta vs. Full Record)
- **Open Question:** Does a Salesforce webhook send only the modified fields (`changedFields` as shown in the sample payload), or does it send the entire record snapshot on every change?
- **Assumption:** Webhooks carry **changed fields only** (`changedFields`). We apply only the keys present in `changedFields` and leave all other columns untouched.
- **Rule for the opposite case:** If Salesforce sends the full record on every webhook, we store a `last_sf_snapshot` (`JSONB`) column per record in Postgres and diff incoming fields against that snapshot—applying only fields whose values actually changed so stale Salesforce fields never overwrite newer portal edits or pollute audit history.

### 1.3 Recovering Missed Salesforce Changes After the 6-Hour Outage
- **Open Question:** Once Salesforce recovers from a 6-hour outage, can we query Salesforce for records modified during that window, or are dropped webhooks permanently lost?
- **Assumption:** Salesforce exposes its standard authenticated Query/SOQL endpoint (`GET /services/data/vXX.0/query`), allowing our recovery job to paginate records where `SystemModstamp >= :last_successful_webhook_at`. Backfill queries share the same **80 RPS** outbound budget.
- **If the answer goes the other way:** If no read/query API is available to us, any edit whose webhook was dropped during the 6-hour outage cannot be recovered automatically and requires an out-of-band CSV reconciliation export from the client's Salesforce admin.

### 1.4 Concurrent Portal Edits to the Same Field
- **Open Question:** When two portal users edit the same field on the same record simultaneously, what does the second user see and what gets synced to Salesforce?
- **Assumption:** The portal enforces **optimistic concurrency control** via an integer `row_version` on every customer and contact row. User A's save increments `row_version` and succeeds; User B's save (submitted with the stale `row_version`) is rejected with `409 Conflict` and returns User A's committed value so User B can intentionally re-apply if needed. Only committed saves enter the outbound queue.
- **If the answer goes the other way:** If product requirements forbid blocking User B (silent Last-Write-Wins), both saves commit sequentially in Postgres (recording both transitions in the audit log), and the outbound worker sends both updates in sequence (or coalesces to User B's value if User A's call has not yet left the outbox).

### 1.5 Portal Timestamp and Actor Authority
- **Open Question:** Since the sample portal edit payload contains `editedBy` and `changedFields` with no timestamp, what is the authoritative source for edit time and actor identity?
- **Assumption:** The portal backend never trusts client clocks or client-supplied user strings. It extracts `actor` from the authenticated user's server-side session/JWT and stamps `occurred_at` using Postgres `clock_timestamp()` (UTC) inside the write transaction, alongside a per-record monotonic `portal_seq` (`BIGINT`) for strict local ordering.
- **If the answer goes the other way:** If offline or batch clients must submit pre-stamped edits, we validate `actor` against an active user allowlist and clamp client timestamps within a strict ±30-second tolerance of server receipt time.

### 1.6 Additional Technical Assumptions (Loop Detection, Clocks, and Creates)
- **Integration user identity (Loop prevention):** Our outbound worker authenticates to Salesforce using a dedicated service account (`portal-sync@client.example`), so webhooks triggered by our own API updates arrive with `changedBy = "portal-sync@client.example"`. *(If Salesforce instead stamps the human user or masks `changedBy`, we fall back to matching a short-lived outbound fingerprint `(record_id, field, value_hash)` stored when we call Salesforce.)*
- **Clock synchronization:** Salesforce (`occurredAt`) and Postgres (`clock_timestamp()`) are NTP-synchronized within ~1–2 seconds, making timestamp comparison reliable for cross-system same-field conflicts. *(If clock skew exceeds 5 seconds, we break ties using static field ownership—e.g., Salesforce wins ties on `phone`, Portal wins ties on `city`.)*
- **Create ID mapping & parent ordering:** Records created in the portal receive an internal UUID immediately; the Salesforce `recordId` (`001...` / `003...`) is populated asynchronously once the outbound worker creates the record in Salesforce, enforcing parent `Customer` creation before dependent `Contact` creation.

## 2. Systems, Boundaries, and Interfaces

### 2.1 Topology: Two Processes Decoupled by PostgreSQL
Tequity runs **two separate deployable processes**—`portal-api` and `sync-worker`—decoupled by **PostgreSQL** as the durable state and queue boundary:

```text
+-------------------+                              +---------------------------------------+
|  Portal Web UI    |                              |            Salesforce CRM             |
+---------+---------+                              +---+-------------------------------+---+
          | HTTPS (Session/JWT)                        | Inbound Webhook               ^ Outbound REST
          v                                            | POST /webhooks/salesforce     | (<= 80 RPS)
+---------+--------------------------------------------+---+                           |
|                       portal-api                         |                           |
|  - Validates auth/HMAC signatures & payload schemas      |                           |
|  - Runs per-field conflict merge & dedup/loop checks     |                           |
|  - Commits state + audit + outbox in 1 DB transaction    |                           |
+-----------------------------+----------------------------+                           |
                              | SQL (ACID)                                             |
                              v                                                        |
+-----------------------------+----------------------------+                           |
|                       PostgreSQL                         |                           |
|  - customers / contacts (current state + field versions) |                           |
|  - field_audit_log (immutable per-field history)         |                           |
|  - inbound_webhook_events (dedup ledger)                 |                           |
|  - sync_outbox (durable outbound queue)                  |                           |
+-----------------------------+----------------------------+                           |
                              ^ SQL (FOR UPDATE SKIP LOCKED)                           |
                              |                                                        |
+-----------------------------+----------------------------+                           |
|                      sync-worker                         +---------------------------+
|  - Polls sync_outbox & enforces 80 RPS token bucket      |
|  - Handles 429/5xx exponential backoff & crash recovery  |
|  - Runs post-outage SOQL SystemModstamp backfill         |
+----------------------------------------------------------+
```

**Why two processes instead of one:**
- **Failure and load isolation:** Draining a 6-hour outage backlog (hundreds of thousands of rows) or sleeping on Salesforce `429` backoffs never starves HTTP worker threads, event-loop latency, or DB connection pools serving live portal users and incoming Salesforce webhooks.
- **Independent scaling and restarts:** `portal-api` scales horizontally behind a load balancer for low-latency HTTP responses, while `sync-worker` runs with a centralized rate limiter so total outbound traffic never crosses 80 RPS across worker restarts.

### 2.2 Who Calls Whom and Network Boundaries
1. **Portal UI -> `portal-api` (HTTPS):** Authenticated portal users create or update Customers and Contacts. `portal-api` never calls Salesforce inline during a user request; it commits to Postgres and returns immediately.
2. **Salesforce -> `portal-api` (HTTPS):** Salesforce pushes change events to `POST /webhooks/salesforce` over TLS with an HMAC-SHA256 signature header. `portal-api` validates the signature, processes the event atomically in Postgres, and returns `200 OK` within `< 200ms` so Salesforce does not time out and retry.
3. **`sync-worker` -> PostgreSQL (Internal VPC TLS):** `sync-worker` claims due rows from `sync_outbox` using `SELECT ... FOR UPDATE SKIP LOCKED` and persists Salesforce IDs, sync status, and backoff timers back to Postgres.
4. **`sync-worker` -> Salesforce REST API (HTTPS):** `sync-worker` authenticates via OAuth 2.0 client credentials / JWT bearer flow as `portal-sync@client.example` and calls Salesforce's standard REST endpoints under a strict 80 RPS cap.

### 2.3 Side-by-Side Interface Contracts

| Interface | Caller -> Callee | Contract & Key Guarantees |
| :--- | :--- | :--- |
| **Portal Write API** | Portal UI -> `portal-api` | `POST /api/v1/{customers,contacts}` and `PATCH /api/v1/{customers,contacts}/:id`. Requires `If-Match: <row_version>` on updates; assigns server `actor` and UTC `clock_timestamp()`; writes record, audit rows, and `sync_outbox` entry in one transaction. |
| **Webhook Receiver** | Salesforce -> `portal-api` | `POST /webhooks/salesforce`. Verifies `X-SF-Signature` (HMAC-SHA256); enforces idempotency on `eventId`; runs loop filter and per-field timestamp merge; returns `200 OK` on applied, duplicate, stale, or ignored echo events (`401` on bad signature, `503` on transient DB failure). |
| **Salesforce Record API** | `sync-worker` -> Salesforce | `POST /services/data/vXX.0/sobjects/{Account,Contact}` (creates) and `PATCH /services/data/vXX.0/sobjects/{Account,Contact}/{sf_id}` (updates). Enforces 80 RPS budget (retries included); parent `Account` must succeed before dependent `Contact` `POST`. |
| **Salesforce Query API** | `sync-worker` -> Salesforce | `GET /services/data/vXX.0/query?q=SELECT+...+WHERE+SystemModstamp>=:watermark`. Used post-outage to recover webhooks dropped while Salesforce or our ingress was unreachable. |

## 3. Subproblems in Build Order

Implementation follows **irreversible risk first**—securing data integrity, ordering, and loop prevention before wiring live outbound mutations:

1. **Step 1 (Highest Risk): Core Schema, Field-Level Merge & Immutable Audit Log**
   - *What we build:* PostgreSQL tables (`customers`, `contacts`, `field_audit_log`), per-field `last_updated_at` / `last_source` metadata, optimistic `row_version` checks, and the deterministic field-merge function.
   - *Why first:* Corrupting customer data, letting concurrent edits to different fields overwrite each other, or losing prior field values cannot be repaired once live traffic flows. Verified first with unit tests covering concurrent cross-field and same-field edits.
2. **Step 2: Inbound Webhook Receiver, Idempotency & Loop Suppression**
   - *What we build:* `POST /webhooks/salesforce` with HMAC verification, `inbound_webhook_events` unique `event_id` deduplication, per-field `occurredAt` ordering guards, and `portal-sync` loop filtering.
   - *Why second:* Replaying duplicate webhooks, applying delayed out-of-order events, or echoing our own updates into an infinite loop immediately corrupts state and burns Salesforce API quota.
3. **Step 3: Transactional Outbox & Rate-Limited Outbound Worker (`<= 80 RPS`)**
   - *What we build:* `sync_outbox` table written inside portal transactions, `sync-worker` polling loop with `SKIP LOCKED`, parent-before-child (`Customer` -> `Contact`) dependency gating, persistent retry/backoff state, and the 80 RPS token-bucket limiter.
   - *Why third:* Guarantees zero lost portal edits across worker crashes or a 6-hour Salesforce outage while ensuring we never violate Salesforce's 100 RPS ceiling during backlog drains.
4. **Step 4: Post-Outage Watermark Backfill & SLA Observability**
   - *What we build:* Paginated SOQL `SystemModstamp` reconciliation job triggered after outage recovery, plus metrics and pager alerts tied to the 30-second sync SLA and 80 RPS ceiling.
   - *Why fourth:* Depends on Steps 1–3 already being idempotent and conflict-safe so replayed/backfilled records merge cleanly without duplicating audit rows or triggering outbound echoes.

## 4. Data Model

Designed for **5 million total records** (`customers` + `contacts`) in PostgreSQL, keeping current state, per-field version timestamps, immutable audit history, webhook deduplication, and the durable outbound queue cleanly separated.

### 4.1 Core Tables and Indexes

```sql
-- 1. Customers (~1M rows; sf_id is NULL until initial outbound create succeeds)
CREATE TABLE customers (
    id               UUID PRIMARY KEY,
    sf_id            VARCHAR(18) UNIQUE,
    name             TEXT NOT NULL,
    status           VARCHAR(50) NOT NULL,
    owner            VARCHAR(64) NOT NULL,
    row_version      INT NOT NULL DEFAULT 1,
    portal_seq       BIGINT NOT NULL DEFAULT 0,
    -- Per-field metadata: {"name": {"updated_at": "...", "source": "portal|salesforce", "seq": 4}, ...}
    field_versions   JSONB NOT NULL,
    -- Optional snapshot used only if Salesforce sends full-record webhooks instead of deltas
    last_sf_snapshot JSONB,
    created_at       TIMESTAMPTZ NOT NULL,
    updated_at       TIMESTAMPTZ NOT NULL
);

-- 2. Contacts (~4M rows; linked to parent customer via internal UUID)
CREATE TABLE contacts (
    id               UUID PRIMARY KEY,
    sf_id            VARCHAR(18) UNIQUE,
    customer_id      UUID NOT NULL REFERENCES customers(id),
    full_name        TEXT NOT NULL,
    phone            VARCHAR(50),
    email            VARCHAR(255),
    city             VARCHAR(120),
    owner            VARCHAR(64) NOT NULL,
    row_version      INT NOT NULL DEFAULT 1,
    portal_seq       BIGINT NOT NULL DEFAULT 0,
    field_versions   JSONB NOT NULL,
    last_sf_snapshot JSONB,
    created_at       TIMESTAMPTZ NOT NULL,
    updated_at       TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_contacts_customer_id ON contacts (customer_id);

-- 3. Immutable per-field audit history (preserves prior values, actor, source, and timestamp)
CREATE TABLE field_audit_log (
    id               BIGSERIAL PRIMARY KEY,
    entity_type      VARCHAR(16) NOT NULL CHECK (entity_type IN ('customer', 'contact')),
    entity_id        UUID NOT NULL,
    field_name       VARCHAR(64) NOT NULL,
    old_value        TEXT,
    new_value        TEXT,
    changed_by       VARCHAR(128) NOT NULL,
    source           VARCHAR(16) NOT NULL CHECK (source IN ('portal', 'salesforce', 'backfill')),
    event_id         VARCHAR(128),
    occurred_at      TIMESTAMPTZ NOT NULL,
    recorded_at      TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

CREATE INDEX idx_audit_entity_time ON field_audit_log (entity_type, entity_id, occurred_at DESC);

-- 4. Inbound webhook deduplication ledger
CREATE TABLE inbound_webhook_events (
    event_id         VARCHAR(128) PRIMARY KEY,
    entity_type      VARCHAR(16) NOT NULL,
    sf_record_id     VARCHAR(18) NOT NULL,
    occurred_at      TIMESTAMPTZ NOT NULL,
    outcome          VARCHAR(32) NOT NULL, -- 'applied' | 'ignored_echo' | 'ignored_stale' | 'noop'
    processed_at     TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

CREATE INDEX idx_webhook_events_processed_at ON inbound_webhook_events (processed_at);

-- 5. Transactional outbound queue (survives restarts and 6-hour Salesforce outages)
CREATE TABLE sync_outbox (
    id               BIGSERIAL PRIMARY KEY,
    entity_type      VARCHAR(16) NOT NULL CHECK (entity_type IN ('customer', 'contact')),
    entity_id        UUID NOT NULL,
    operation        VARCHAR(16) NOT NULL CHECK (operation IN ('CREATE', 'UPDATE')),
    changed_fields   JSONB NOT NULL,
    portal_seq       BIGINT NOT NULL,
    occurred_at      TIMESTAMPTZ NOT NULL,
    status           VARCHAR(16) NOT NULL DEFAULT 'PENDING'
                     CHECK (status IN ('PENDING', 'IN_FLIGHT', 'DONE', 'DEAD_LETTER')),
    attempt_count    INT NOT NULL DEFAULT 0,
    next_attempt_at  TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    last_error       TEXT,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

-- Partial index keeps worker polling O(log N) over active rows even with 300k+ backlog items
CREATE INDEX idx_outbox_poll
    ON sync_outbox (next_attempt_at, id)
    WHERE status = 'PENDING';

-- Enforces per-record ordering and parent-before-child checks
CREATE INDEX idx_outbox_entity_seq
    ON sync_outbox (entity_type, entity_id, portal_seq)
    WHERE status IN ('PENDING', 'IN_FLIGHT');

-- 6. Watermarks for post-outage Salesforce SOQL backfill
CREATE TABLE sync_watermarks (
    entity_type                VARCHAR(16) PRIMARY KEY,
    last_successful_webhook_at TIMESTAMPTZ NOT NULL,
    last_backfill_cursor       TEXT,
    updated_at                 TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);
```

### 4.2 Key Modeling Decisions
- **Internal UUIDs (`id`) vs. Salesforce IDs (`sf_id`):** Portal records are addressed internally by immutable `UUID`, so a Contact created in the portal can immediately reference `contacts.customer_id` even when Salesforce is down for 6 hours and `customers.sf_id` is still `NULL`.
- **Single-row conflict evaluation (`field_versions JSONB`):** With only 3 synced fields on `customers` and 6 on `contacts`, storing per-field `{ "updated_at", "source", "seq" }` inside `field_versions` avoids a 5M-row secondary metadata table and keeps every merge inside one primary-key row lock (`SELECT ... FOR UPDATE`).
- **Append-only audit trail:** `field_audit_log` writes one row per mutated field (only when `old_value IS DISTINCT FROM new_value`), preventing no-op updates or stale webhooks from bloating history while guaranteeing full traceability of who changed each value and when.

## 5. Inbound Path (Salesforce -> Portal)

## 6. Outbound Path (Portal -> Salesforce)

## 7. Conflict Resolution Rule

## 8. Duplicate and Out-of-Order Webhook Rules

## 9. Sync Loop Prevention Rule

## 10. 6-Hour Salesforce Outage and Backlog Math

## 11. Observability and Alert Thresholds

## 12. Out of Scope
