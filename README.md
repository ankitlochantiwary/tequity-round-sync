# Two-Way Sync: Salesforce <-> Tequity Operations Portal

System design and architecture specification for bidirectional, near-real-time synchronization (`< 30s` SLA) across **5 million records** (`Customer` and `Contact`) between Salesforce CRM and the Tequity Operations Portal.

## Repository Contents

- **[`DESIGN.md`](./DESIGN.md)** — Complete 12-section system design covering assumptions, service boundaries, risk-first build order, PostgreSQL data model, inbound/outbound pipelines, conflict/dedup/loop rules, 6-hour outage catch-up math, SLA alerting, and v1 scope boundaries.
- **[`ai-chats/`](./ai-chats/)** — Unedited end-to-end AI working session transcripts preserved verbatim with all prompts, trade-off pushbacks, and iterations intact.

## Architecture Summary

- **Decoupled Two-Process Topology:** `portal-api` (handles portal UI writes and incoming Salesforce webhooks synchronously in ACID transactions) and `sync-worker` (drains `sync_outbox` asynchronously with `FOR UPDATE SKIP LOCKED` and an 80 RPS token bucket), isolated via PostgreSQL.
- **Per-Field Granularity:** Field-level UTC timestamps (`field_versions JSONB`), per-field optimistic concurrency (`row_version`), and an immutable `field_audit_log` ensure concurrent edits to different fields both survive without losing history.
- **Rate-Limit & Outage Resilience:** Outbound calls are capped at **80 RPS** (20% headroom under Salesforce's 100 RPS limit). A worst-case 6-hour peak outage (`324,000` queued edits at `15 edits/sec`) drains completely in **~83.1 minutes** under peak recovery arrival (`65 edits/sec` net drain) or **~69.2 minutes** during quiet hours (`78 edits/sec` net drain), followed by paginated SOQL `SystemModstamp` backfill (`162` calls).
- **Outage-Safe Loop Prevention:** Inbound webhooks never enqueue outbound jobs; outbound webhooks from `portal-sync@client.example` are suppressed per field using dispatch-time fingerprints (`outbound_echo_fingerprints`) so secondary Salesforce workflow mutations still sync cleanly.
