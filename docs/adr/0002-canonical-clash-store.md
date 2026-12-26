# ADR-0002 — Canonical clash store

Date: 2026-12-26 | Status: Accepted

## Decision
The durable asset is the canonical store, not any service. Postgres 16 +
PostGIS holds normalized clash records conforming to
`contracts/schemas/clash-record.json`, clustering results conforming to
`contracts/schemas/cluster.json`, and sync state.

Key properties:
- Every record carries `source` (forma_mc | navisworks) and a stable
  `fingerprint` (unordered dbId pair + rounded location) so re-ingest is
  idempotent and Navisworks-verified results can attach to MC records.
- Records are immutable facts; status/history live in append-only tables.
- Clusters reference records; a cluster's `representative` is the record
  used for viewpoints and issue text.
- Geometry (distance, volume, location) is metric; display units convert
  at the edges (imperial in UI and rulesets).
- Dashboards and exports read through read-only SQL views only.

## Consequences
- Schema changes require a versioned migration and an ADR amendment.
- DB dumps are backup; restore procedure lives in docs/runbook.md.
  The store is portable: pg_dump/pg_restore across machines.
