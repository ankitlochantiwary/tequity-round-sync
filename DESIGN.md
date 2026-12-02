# Two-Way Sync: Salesforce <-> Tequity Operations Portal

## 1. Assumptions and Open Questions

Before locking the design, we explicitly resolve the five silent gaps in the specification plus three foundational technical assumptions. Each assumption includes what changes in the design if the client answers the other way.

### 1.1 Silent Gaps Resolved

| Area | Locked Assumption | What Changes If the Answer Goes the Other Way |
| :--- | :--- | :--- |
| **Traffic & Rate Budget** | Across 5M B2B records (approx. 1M Customers, 4M Contacts), traffic is diurnal: **15 edits/sec peak** and **2 edits/sec quiet** on both sides. We cap our outbound sync worker at **80 RPS**, reserving 20 RPS (20% headroom) under Salesforce's 100 RPS ceiling (which includes retries). | If sustained peak exceeds 80 RPS, single-record REST PATCHes cannot keep up; we must introduce Salesforce Composite API batching (up to 25 subrequests per call) or Bulk API 2.0 for non-urgent updates. |
| **Webhook Payload Shape** | Salesforce webhooks deliver partial payloads containing only `changedFields` (matching the sample JSON). | If Salesforce sends the full record on every webhook, `portal-api` cannot overwrite all columns blindly—it must diff incoming fields against `sf_last_known_state` so untouched fields never overwrite newer portal edits. |
| **6-Hour Outage Inbound Recovery** | Salesforce does not automatically replay webhooks dropped during a 6-hour outage, but exposes standard REST/SOQL querying (`WHERE SystemModstamp >= :watermark`) sharing our 80 RPS budget. | If we have zero query access to Salesforce, any CRM edits made during the 6-hour outage remain missing in Postgres until a sales rep next edits those records. |
| **Portal Timestamp, Ordering & Actor** | Because portal save requests omit a timestamp, `portal-api` assigns server UTC `clock_timestamp()` and a monotonically increasing `portal_seq` inside the Postgres transaction, and derives `changed_by` from the authenticated JWT session. We trust `portal_seq` for same-record portal ordering and UTC `clock_timestamp()` for cross-system comparison against Salesforce. | If portal clients are offline-capable and supply client timestamps, we must validate bounded clock drift on ingress and reject or clamp out-of-range client clocks. |
| **Concurrent Portal Edits** | Enforced synchronously via optimistic locking (`row_version`). When User A and User B edit the same field concurrently, User A's write commits, **User B sees** HTTP `409 Conflict` with User A's fresh record state so they can refresh and retry, and **Salesforce receives** only User A's committed write (User B's rejected edit never enters `sync_outbox`). | If the Portal UI cannot handle `409 Conflict` refresh prompts, we fall back to field-level Last-Write-Wins (LWW) using server-assigned UTC `clock_timestamp()` and `portal_seq`, sending both updates in order to Salesforce while preserving both edits in `field_audit_log`. |

### 1.2 Additional Technical Assumptions

- **Dedicated Integration User (`portal-sync@client.example`):** `sync-worker` authenticates to Salesforce as a dedicated service account so webhooks triggered by our own API writes carry `changedBy = "portal-sync@client.example"` (paired with per-field echo fingerprints). *If opposite:* If Salesforce shares a generic API user across multiple integrations or masks `changedBy`, we drop actor filtering and rely solely on per-field `outbound_echo_fingerprints`.
- **Clock Skew & Tie-Breaking (NTP <= 2 seconds):** Salesforce and PostgreSQL clocks are NTP-synchronized within 2 seconds of UTC. *If opposite:* If cross-system drift exceeds 2 seconds, we cannot trust raw wall-clock comparisons and must adopt Salesforce `SystemModstamp` returned on each API response as a single monotonic clock.
- **ID Mapping & Create Idempotency (`External_Id__c`):** Portal-created records receive an immediate Postgres UUID (`id`) with `sf_id = NULL`, and Salesforce exposes a unique custom `External_Id__c` field mapped to our UUID so timed-out creates retry as idempotent upserts. *If opposite:* If Salesforce admins cannot add `External_Id__c`, the worker must query Salesforce by a unique natural key (such as Contact `email`) before retrying an ambiguous POST timeout, or route unresolved collisions to `DEAD_LETTER`.

### 1.3 Open Questions Before Production Lock

- **Salesforce Flows, triggers & validation rules:** Do automated Flows mutate synced fields (such as `owner` or `status`) during our `PATCH`, and can validation rules reject partial updates that omit unrelated required fields?
- **Webhook authentication mechanism:** Can Salesforce sign outbound webhook payloads with HMAC-SHA256, or must `portal-api` rely on mutual TLS or Salesforce IP allowlisting?
- **Change Data Capture (CDC) vs. SOQL catch-up:** Because SOQL queries filtered by `SystemModstamp` can miss brief in-flight transactions at the timestamp boundary, is Salesforce Change Data Capture (CDC) or the Replication API licensed for outage recovery instead of overlapping SOQL windows?
- **Initial 5M-record seeding:** How do we bootstrap the existing 5M records before enabling live webhooks (e.g., Bulk API 2.0 snapshot paired with a `SystemModstamp` cutover watermark)?
- **Deletes, merges & Lead conversions:** When v2 introduces deletes and Account merges, should Postgres soft-delete records, cascade-reassign child Contacts, or hard-delete them?
- **PII & retention on `field_audit_log`:** Does compliance (GDPR/DPDP right-to-erasure) require redacting historical `phone`/`email` values in `field_audit_log`, changing it from strictly immutable to redactable or crypto-shredded?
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
    is_current       BOOLEAN NOT NULL DEFAULT TRUE,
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
    locked_until     TIMESTAMPTZ,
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

-- 7. Outage-safe echo fingerprints written at HTTP dispatch time (Section 9)
CREATE TABLE outbound_echo_fingerprints (
    entity_type      VARCHAR(16) NOT NULL CHECK (entity_type IN ('customer', 'contact')),
    sf_id            VARCHAR(18) NOT NULL,
    field_name       VARCHAR(64) NOT NULL,
    value_hash       VARCHAR(64) NOT NULL,
    expires_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (entity_type, sf_id, field_name)
);

CREATE INDEX idx_echo_fingerprints_expires ON outbound_echo_fingerprints (expires_at);
```

### 4.2 Key Modeling Decisions
- **Internal UUIDs (`id`) vs. Salesforce IDs (`sf_id`):** Portal records are addressed internally by immutable `UUID`, so a Contact created in the portal can immediately reference `contacts.customer_id` even when Salesforce is down for 6 hours and `customers.sf_id` is still `NULL`.
- **Single-row conflict evaluation (`field_versions JSONB`):** With only 3 synced fields on `customers` and 6 on `contacts`, storing per-field `{ "updated_at", "source", "seq" }` inside `field_versions` avoids a 5M-row secondary metadata table and keeps every merge inside one primary-key row lock (`SELECT ... FOR UPDATE`).
- **Append-only audit trail:** `field_audit_log` writes one row per mutated field (only when `old_value IS DISTINCT FROM new_value`), preventing no-op updates from bloating history while preserving stale out-of-order events (`is_current = FALSE`) and guaranteeing full traceability of who changed each value and when.

## 5. Inbound Path (Salesforce -> Portal)

### 5.1 Step-by-Step Request Lifecycle (`POST /webhooks/salesforce`)
`portal-api` processes every incoming Salesforce webhook synchronously inside a single PostgreSQL transaction bounded by a **5-second statement timeout** and a dedicated connection pool (max 30 connections):

1. **Verify Signature & Schema (Pre-DB):**
   - Compute HMAC-SHA256 over the raw request body using the shared webhook secret and compare in constant time against `X-SF-Signature`. Invalid signatures return `401 Unauthorized` immediately without touching PostgreSQL.
   - Validate required fields (`eventId`, `entityType`, `recordId`, `occurredAt`, `changedBy`, `changedFields`). Malformed payloads return `400 Bad Request`.
2. **Claim `event_id` Atomically (Deduplication):**
   - Execute `INSERT INTO inbound_webhook_events (event_id, entity_type, sf_record_id, occurred_at, outcome) VALUES ($1, $2, $3, $4, 'processing') ON CONFLICT (event_id) DO NOTHING`.
   - If `0` rows are inserted, a duplicate delivery already committed (or is in flight); commit and return `200 OK` immediately.
3. **Suppress Outbound Echoes (Loop Filter):**
   - If `changedBy = 'portal-sync@client.example'` (and no secondary non-echo field diff exists; see Section 9), mark `outcome = 'ignored_echo'`, commit, and return `200 OK`.
4. **Lock Target Row & Handle Parent Dependencies:**
   - Query `SELECT * FROM customers|contacts WHERE sf_id = $1 FOR UPDATE`.
   - **If no row exists (Inbound Create):** Generate a new internal `id` (`UUID`). For a `Contact`, resolve `customer_id` via `SELECT id FROM customers WHERE sf_id = :parent_customer_sf_id`. If the parent `Customer` has not arrived yet, roll back the transaction (removing the `inbound_webhook_events` row) and return `503 Service Unavailable` so Salesforce's webhook retry redelivers the child `Contact` once the parent `Customer` commits.
5. **Diff Snapshot (Full-Record Fallback Only):**
   - If Salesforce sends full records instead of partial deltas, compare incoming keys against `last_sf_snapshot` and drop unchanged keys before evaluating timestamps.
6. **Apply Per-Field Conflict & Ordering Merge:**
   - For each field in `changedFields`, compare incoming `occurredAt` against `field_versions[field].updated_at` (Sections 7 & 8). Collect only fields that win and whose new value differs from the current column value (`old_value IS DISTINCT FROM new_value`).
7. **Commit State, Audit Log & Watermark (Never Enqueue Outbox):**
   - Update winning columns, `field_versions`, `row_version = row_version + 1`, and `updated_at`.
   - Insert one immutable row per mutated field into `field_audit_log` (`source = 'salesforce'`, `event_id = $1`).
   - Advance `sync_watermarks.last_successful_webhook_at = GREATEST(last_successful_webhook_at, occurredAt)`.
   - Update `inbound_webhook_events.outcome` (`'applied'`, `'ignored_stale'`, or `'noop'`).
   - **No insert into `sync_outbox`:** Inbound Salesforce mutations never trigger an outbound API call back to Salesforce.
8. **Return `200 OK`:**
   - Commit the transaction and respond `200 OK` (target p95 `< 50 ms`, well inside Salesforce's webhook timeout). If PostgreSQL times out or hits a transient error, roll back cleanly and return `503 Service Unavailable` so Salesforce retries safely.

### 5.2 Inbound 30-Second SLA Latency Budget
- Salesforce webhook dispatch after commit: `1–3 s`
- `portal-api` signature check + single-row Postgres transaction: `< 0.1 s`
- **Total end-to-end inbound latency:** **~1–4 seconds** (leaving >25 seconds of margin under the 30-second SLA).

## 6. Outbound Path (Portal -> Salesforce)

### 6.1 Enqueueing Portal Writes (`portal-api`)
When a user creates or updates a Customer or Contact in the portal:
1. `portal-api` extracts `actor` from the authenticated session/JWT and rejects stale updates with `409 Conflict` if `If-Match` does not equal `row_version`.
2. Inside **one PostgreSQL transaction**, `portal-api` increments `row_version` and `portal_seq`, updates the record + `field_versions` using `clock_timestamp()`, appends mutated fields to `field_audit_log` (`source = 'portal'`), and inserts a `PENDING` row into `sync_outbox` containing only the changed fields and `portal_seq`.
3. Because the record update and `sync_outbox` insert commit atomically, no portal save can ever be lost—even if `portal-api` crashes immediately after responding or Salesforce is unreachable for 6 hours.

### 6.2 Claiming, Ordering & Crash Recovery (`sync-worker`)
`sync-worker` polls `sync_outbox` every `100 ms` when active (using the partial index `idx_outbox_poll`) and enforces three invariants before making any HTTP call:

```sql
-- Claim up to 50 eligible rows without blocking concurrent worker loops
WITH candidate AS (
    SELECT o.id
    FROM sync_outbox o
    LEFT JOIN contacts ct ON o.entity_type = 'contact' AND o.entity_id = ct.id
    LEFT JOIN customers cu ON ct.customer_id = cu.id
    WHERE o.status = 'PENDING'
      AND o.next_attempt_at <= clock_timestamp()
      -- 1. Strict per-record FIFO ordering: no older uncommitted sequence for the same record
      AND NOT EXISTS (
          SELECT 1 FROM sync_outbox prev
          WHERE prev.entity_type = o.entity_type
            AND prev.entity_id = o.entity_id
            AND prev.portal_seq < o.portal_seq
            AND prev.status IN ('PENDING', 'IN_FLIGHT')
      )
      -- 2. Parent-before-child ordering: Contact CREATE waits until parent Customer has sf_id
      AND NOT (
          o.entity_type = 'contact'
          AND o.operation = 'CREATE'
          AND cu.sf_id IS NULL
      )
    ORDER BY o.next_attempt_at ASC, o.id ASC
    LIMIT 50
    FOR UPDATE OF o SKIP LOCKED
)
UPDATE sync_outbox o
SET status = 'IN_FLIGHT',
    next_attempt_at = clock_timestamp() + INTERVAL '30 seconds' -- crash-recovery lease
FROM candidate
WHERE o.id = candidate.id
RETURNING o.*;
```

- **Crash recovery:** If `sync-worker` crashes or restarts mid-request, any `IN_FLIGHT` row whose 30-second lease (`next_attempt_at`) has expired is automatically reclaimed by a background sweeper (`SET status = 'PENDING'`) on startup—guaranteeing zero lost jobs across restarts.

### 6.3 Rate-Limited Salesforce Execution (`<= 80 RPS`)
1. **Token-Bucket Limiter (80 RPS):** Before every outbound HTTP call—including retries and post-outage SOQL backfill requests—`sync-worker` acquires 1 token from a centralized token bucket refilling at **80 tokens/sec** (burst capacity `80`). Outbound calls never exceed **80 RPS**, preserving a 20 RPS safety buffer below Salesforce's 100 RPS hard cap.
2. **Idempotent Create (`POST`):**
   - Calls `POST /services/data/vXX.0/sobjects/{Account|Contact}` passing `Portal_UUID__c = entity_id` (an External ID field on Salesforce). If a network timeout causes a retry after Salesforce already created the record, Salesforce deduplicates on `Portal_UUID__c` instead of creating a duplicate record.
   - On `201 Created`, writes the returned `sf_id` to `customers` or `contacts` and marks the outbox row `DONE`.
3. **Partial Update (`PATCH`):**
   - Calls `PATCH /services/data/vXX.0/sobjects/{Account|Contact}/{sf_id}` with `changed_fields`. On `200 OK` or `204 No Content`, marks the outbox row `DONE`.

### 6.4 Backoff & Failure Handling
- **`429 Too Many Requests` / `REQUEST_LIMIT_EXCEEDED`:** Honors Salesforce's `Retry-After` header if present; otherwise pauses token issuance globally and schedules `next_attempt_at` with exponential backoff + jitter (`1s -> 2s -> 4s -> 8s ... max 60s`), incrementing `attempt_count`.
- **`5xx` / Connection Timeout:** Retries with exponential backoff + jitter (counted against the 80 RPS budget). During a sustained Salesforce outage (3+ consecutive `5xx`/timeout failures), the circuit breaker switches to a low-rate probe (`1 req / 15s`) so workers do not burn CPU spinning while Salesforce is down (Section 10).
- **`400` / `422` Validation Errors:** Permanent data/schema rejections transition immediately to `DEAD_LETTER` with `last_error` saved and trigger an alert rather than retrying endlessly.

### 6.5 Outbound 30-Second SLA Latency Budget
- Portal DB commit: `< 0.05 s`
- Worker poll + token acquisition: `0.10–0.20 s`
- Salesforce REST `POST`/`PATCH` round-trip: `0.15–0.50 s`
- **Total steady-state outbound latency:** **under 1 second** (leaving >29 seconds of margin under the 30-second SLA).

## 7. Conflict Resolution Rule

Concurrency is resolved **per field** using `field_versions[field].updated_at`, never by overwriting whole rows:

### 7.1 Cross-System Edits (Portal vs. Salesforce)
- **Different fields edited concurrently (e.g., Sales updates `phone` in Salesforce while Finance updates `city` in Portal):**
  - **Rule:** **Both edits survive.** `portal-api` evaluates `occurredAt` solely against `field_versions["phone"].updated_at`, updates `phone`, and leaves `city` untouched. Meanwhile, `sync-worker` sends a partial `PATCH` containing only `{ "city": "Noida" }`, preserving Salesforce's new `phone`.
- **Same field edited concurrently on both sides (e.g., both edit `city`):**
  - **Rule:** **Field-level Last-Write-Wins (LWW) on UTC timestamps:**
    - If `sf.occurredAt > field_versions[field].updated_at`, Salesforce wins: Postgres updates `city`, advances `field_versions["city"]`, and appends the transition to `field_audit_log`.
    - If `sf.occurredAt < field_versions[field].updated_at`, Portal wins: Postgres keeps the Portal value, records `outcome = 'ignored_stale'` in `inbound_webhook_events`, and `sync-worker`'s queued `PATCH` updates Salesforce so both systems converge on the Portal value.
  - **Exact tie / clock-skew tie-breaker:** If `sf.occurredAt == field_versions[field].updated_at` (or falls within a 2-second NTP skew tie window), deterministic field ownership breaks the tie (matching Section 1.6: Salesforce wins ties on `phone` and `owner`; Portal wins ties on `city`, `name`, `status`, `email`, and `full_name`).

### 7.2 Same-Side Concurrent Portal Edits
- Two portal users editing **different fields** succeed sequentially (each transaction locks the row briefly with `SELECT ... FOR UPDATE`).
- Two portal users editing the **same field** simultaneously are guarded by `If-Match: <row_version>`: the first save increments `row_version` and queues to `sync_outbox`; the second save fails fast with `409 Conflict` returning the committed value so the second user can explicitly re-apply rather than silently overwriting a teammate's edit.

### 7.3 Audit History Guarantee
- Every accepted state change—whether from Portal, Salesforce, or post-outage backfill—appends `(entity_type, entity_id, field_name, old_value, new_value, changed_by, source, occurred_at)` into `field_audit_log`, guaranteeing an immutable timeline of prior values, authors, and timestamps.

## 8. Duplicate and Out-of-Order Webhook Rules

### 8.1 Duplicate Webhooks (Same `eventId` Delivered Twice)
- **Rule:** **Database-enforced idempotency gate before any domain mutation.**
- At the start of the webhook transaction, `portal-api` runs:
  ```sql
  INSERT INTO inbound_webhook_events (event_id, entity_type, sf_record_id, occurred_at, outcome)
  VALUES ($1, $2, $3, $4, 'processing')
  ON CONFLICT (event_id) DO NOTHING;
  ```
- Because `event_id` is the `PRIMARY KEY`, even two identical webhook deliveries arriving at the exact same millisecond are serialized by PostgreSQL: the first inserts `1` row and applies the event; the duplicate inserts `0` rows, skips domain updates and `field_audit_log` writes completely, and returns `200 OK`.

### 8.2 Out-of-Order Webhooks (Older `occurredAt` Arrives After Newer `occurredAt`)
- **Rule:** **Per-field monotonic timestamp guard (`incoming.occurredAt > field_versions[field].updated_at`).**
- Example walkthrough:
  1. `evt_2` (`phone = "+91-222"`, `occurredAt = 10:00:10Z`) arrives first, updates `phone`, and sets `field_versions["phone"].updated_at = 10:00:10Z`.
  2. Delayed `evt_1` (`phone = "+91-111"`, `occurredAt = 10:00:04Z`) arrives three seconds later with a new `eventId`.
  3. `evt_1` passes `inbound_webhook_events`, locks the row, and checks `10:00:04Z > 10:00:10Z` (`false`). `phone` remains `"+91-222"`, `field_audit_log` is not polluted with a regression, and `inbound_webhook_events` records `outcome = 'ignored_stale'` (preserving the rejected event's `event_id`, `sf_record_id`, and `occurred_at`).
  4. **Mixed-age multi-field payload:** If `evt_1` modified both `phone` (stale) and `city` (newer than `field_versions["city"].updated_at`), the comparison runs per field—`city` updates while `phone` is skipped.

## 9. Sync Loop Prevention Rule

When `sync-worker` writes a Portal change to Salesforce, Salesforce emits a webhook back to `portal-api`. Three independent layers prevent infinite ping-pong loops:

1. **Structural Outbox Isolation:** `portal-api`'s webhook handler (`POST /webhooks/salesforce`) **never** inserts rows into `sync_outbox`. Only authenticated user mutations on the Portal API create outbound jobs.
2. **Service Account + Per-Field Outbound Fingerprint (Outage-Safe):**
   - `sync-worker` authenticates to Salesforce exclusively as `portal-sync@client.example`.
   - Immediately **before** firing an outbound `POST`/`PATCH` (never at portal save time, so a 6-hour outage cannot expire the marker prematurely), `sync-worker` records a short-lived outbound echo fingerprint `(entity_type, sf_id, field_name, value_hash, sent_at)` with a 5-minute TTL.
   - When a webhook arrives with `changedBy = 'portal-sync@client.example'`, `portal-api` checks each key in `changedFields` against active fingerprints:
     - **Matching field + `value_hash`:** Recognized as our own echo, skipped without mutating state or audit logs, and the fingerprint is **deleted/consumed** immediately (so if a human user intentionally reverts the field back to that same value 10 seconds later, it syncs normally).
     - **Non-matching extra field in the same webhook:** If a Salesforce Flow or trigger updated a secondary field (e.g., `status`) inside the same transaction as our `PATCH`, that non-echo field passes through normal timestamp merge into Postgres.
3. **Human-Attributed API Fallback:** If Salesforce attributes API updates to the record owner instead of `portal-sync@client.example`, the same `(entity_type, sf_id, field_name, value_hash)` fingerprint check still catches and suppresses the echo within its 5-minute dispatch window.

## 10. 6-Hour Salesforce Outage and Backlog Math

### 10.1 Backlog Accumulation & Catch-Up Drain Arithmetic
Using the locked assumptions from Section 1 (`15 edits/sec` peak, `2 edits/sec` quiet, `1` single-record API call per portal edit, and an **80 RPS** worker ceiling reserving 20 RPS headroom under Salesforce's 100 RPS hard cap):

- **Outage duration:** $6\text{ hours} = 21{,}600\text{ seconds}$
- **Post-outage SOQL backfill overhead:** Up to $324{,}000$ Salesforce edits occurred during a peak 6-hour window. Using Salesforce's REST Query API (`/services/data/vXX.0/query`, which returns up to **2,000 records** per request via `nextRecordsUrl`), pulling both `Account` and `Contact` changes requires $\lceil 324{,}000 / 2{,}000 \rceil = \mathbf{162\text{ API calls}}$ (~2 seconds of budget at 80 RPS).

| Outage Traffic Scenario | Queued Portal Backlog | Recovery Arrival Rate | Net Drain Rate (`80 - live`) | Time to Fully Drain Backlog |
| :--- | :--- | :--- | :--- | :--- |
| **Worst-Case Sustained Peak** (6 hrs @ 15 edits/sec) | $15 \times 21{,}600 = \mathbf{324{,}000\text{ edits}}$ | Peak ($15\text{ edits/sec}$) | $80 - 15 = \mathbf{65\text{ edits/sec}}$ | $324{,}000 / 65 = 4{,}985\text{ s} \approx \mathbf{83.1\text{ min}}$ |
| **Worst-Case Peak -> Quiet Recovery** (6 hrs @ 15 edits/sec) | $\mathbf{324{,}000\text{ edits}}$ | Quiet ($2\text{ edits/sec}$) | $80 - 2 = \mathbf{78\text{ edits/sec}}$ | $324{,}000 / 78 = 4{,}154\text{ s} \approx \mathbf{69.2\text{ min}}$ |
| **Realistic Mixed Day** (2 hrs peak @ 15/s + 4 hrs quiet @ 2/s) | $(15 \times 7{,}200) + (2 \times 14{,}400) = \mathbf{136{,}800\text{ edits}}$ | Peak ($15\text{ edits/sec}$) | $\mathbf{65\text{ edits/sec}}$ | $136{,}800 / 65 = 2{,}105\text{ s} \approx \mathbf{35.1\text{ min}}$ |
| **Realistic Mixed Day -> Quiet Recovery** | $\mathbf{136{,}800\text{ edits}}$ | Quiet ($2\text{ edits/sec}$) | $\mathbf{78\text{ edits/sec}}$ | $136{,}800 / 78 = 1{,}754\text{ s} \approx \mathbf{29.2\text{ min}}$ |

*(Note: Even in the worst-case sustained-peak outage, the entire 6-hour backlog clears in **~83 minutes**—well within the 24-hour operational cycle—while keeping outbound traffic strictly at or below 80 RPS.)*

### 10.2 System Behavior During Outage, Restart, and Recovery
1. **During the 6-Hour Outage:**
   - `portal-api` continues accepting user edits in `< 100 ms`, updating Postgres, writing `field_audit_log`, and inserting `PENDING` rows into `sync_outbox`.
   - After 3 consecutive `5xx`/timeout failures, `sync-worker` opens its circuit breaker and drops to **1 probe call every 15 seconds** so workers do not burn CPU or flood logs.
   - **Storage & Index Impact:** $324{,}000$ queued `sync_outbox` rows (~500 bytes/row) consume **~160 MB** of disk. Because `idx_outbox_poll` is a partial index (`WHERE status = 'PENDING'`), worker claim queries remain `< 5 ms`.
2. **Surviving Process Restarts:**
   - All pending mutations live on disk in `sync_outbox` (nothing is buffered in RAM). If `sync-worker` restarts mid-outage or mid-drain, the startup lease reaper resets any expired `IN_FLIGHT` rows (`next_attempt_at < clock_timestamp()`) back to `PENDING` with zero data loss.
3. **Recovery & Ramp-Up Sequence:**
   - Once a probe succeeds with HTTP `200`, `sync-worker` closes the circuit breaker, launches the paginated SOQL backfill (`SystemModstamp >= sync_watermarks.last_successful_webhook_at`) for `Account` first and `Contact` second, and drains `sync_outbox` FIFO at **80 RPS** (enforcing parent `Customer` `CREATE` before dependent `Contact` `CREATE`).
   - Completed `DONE` rows in `sync_outbox` are retained for 7 days for debugging and pruned via a daily background `DELETE` batch.

## 11. Observability and Alert Thresholds

Three primary metrics monitor the **30-second sync SLA**, the **100 RPS Salesforce rate ceiling**, and silent pipeline stalls:

| Metric Name | What It Measures | Warning Threshold | Critical Alert (Page On-Call) | Action / Runbook |
| :--- | :--- | :--- | :--- | :--- |
| **`sync_outbox_oldest_pending_age_seconds`** | Age (`now() - MIN(created_at)`) of the oldest `PENDING` or `IN_FLIGHT` row in `sync_outbox`. | `> 15s` for 1 min (50% of SLA consumed) | `> 25s` for 1 min (imminent breach of 30s SLA) | Check Salesforce status/circuit breaker; verify `sync-worker` liveness and parent `Customer` dead-letters blocking child `Contacts`. |
| **`sf_outbound_rate_and_429_ratio`** | Outbound RPS against the 80 RPS token bucket + percentage of `429` / `REQUEST_LIMIT_EXCEEDED` / `5xx` responses. | `> 72 RPS` (90% of cap) for 2 min OR any `429` response | `429`/`5xx` rate `> 2%` over 2 min OR circuit breaker `OPEN` | Confirm token bucket cap (`<= 80 RPS`), inspect `Retry-After` headers, and verify rolling 24-hour org API quota. |
| **`inbound_webhook_health_and_lag`** | HTTP `5xx` error rate on `POST /webhooks/salesforce` + time since `sync_watermarks.last_successful_webhook_at`. | `5xx > 0.5%` for 2 min OR `DEAD_LETTER` count increases (`>= 1`) | `5xx > 2%` for 2 min OR `0` webhooks received for `> 10 min` during business hours | Inspect Postgres lock contention / pool saturation on `portal-api`; trigger manual SOQL watermark backfill if Salesforce webhook delivery stalled. |

## 12. Out of Scope

To keep v1 focused on reliable bidirectional field sync within the 30-second SLA and 100 RPS limit, the following capabilities are explicitly excluded:

1. **Record Deletes, Undeletes, and Account Merges:** The specification covers record creation and field updates only. Handling Salesforce `IsDeleted` events, `AccountMerge` winner/loser reparenting, and cascading child `Contact` tombstone rules is deferred to v2.
2. **Fields and Objects Beyond the 9 Synced Columns:** Custom Salesforce fields, attachments, notes, tasks, and relationships outside `Customer` (`name`, `status`, `owner`) and `Contact` (`full_name`, `phone`, `email`, `city`, `owner`, `customer_id`) are ignored at the API and webhook boundary.
3. **Initial 5-Million-Record Historical Seed:** Assumes the baseline 5 million Customers and Contacts are already loaded and linked via `sf_id` prior to cutover (handled via a one-time Salesforce Bulk API 2.0 migration job).
4. **Multi-Org or Multi-Region Active-Active Topologies:** Sync connects one Salesforce production org to one primary PostgreSQL database; multi-org routing and active-active multi-region database conflict resolution are out of scope.
5. **Admin UI for Dead-Letter Replay:** Permanent `400`/`422` validation failures are quarantined in `sync_outbox` (`status = 'DEAD_LETTER'`) with `last_error` logged and alerted to engineering rather than exposed through a self-service portal UI in v1.