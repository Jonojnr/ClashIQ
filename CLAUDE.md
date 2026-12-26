# ClashIQ — session rules

ClashIQ is an intelligence layer over Autodesk Forma Model Coordination clash
detection, with a Navisworks verification loop. Detection is not ours to
rebuild: Forma MC finds clashes; we dedupe, cluster, score, triage, and write
back.

## Stack
- Python 3.12 (uv-managed) — services/, runs natively on Ubuntu (Tokoloshe2)
- Postgres 16 + PostGIS, Redis 7 — docker compose (services/compose.yaml)
- C# / .NET 8 — navisworks/ (built for Windows target)
- LLM: local llama.cpp OpenAI-compatible endpoint, configured via
  LLM_BASE_URL / LLM_MODEL in .env

## Hard rules
1. **Contract-first.** contracts/ is the source of truth. If code and schema
   disagree, the schema wins; fix the code or propose an ADR to change it.
2. **Cold-start sessions.** Load only: CLAUDE.md, the package session
   manifest, WORKLOG.md. Never the whole repo. Every session ends by updating
   WORKLOG.md and any changed schema, and committing.
3. **Token ceiling 262K per session, target <=160K.** If a manifest exceeds
   the ceiling, split the package.
4. **Idempotent ingest and write-back.** Every write carries a stable
   idempotency key (see issue-sync schema). Re-running W1 or W5 must be safe.
5. **Units.** Imperial (feet/inches) for clearances in rulesets and UI text;
   metric (metres) in stored geometry. Convert at the edges only.
6. **No secrets in git.** .env only; ops/secrets.example.env documents it.
7. **LLM output is never trusted raw.** Triage responses must validate against
   the cluster schema triage fragment; constrained sampling only.

## Package map
W0 contracts (this bundle) - W1 ingest - W2 geometry+clustering - W3 rules
engine - W4 severity+LLM triage - W5 issues write-back - W6 dashboards -
W7 Navisworks bridge (Windows target) - W8 ops hardening.

See docs/adr/ for decisions. ADRs are append-only; supersede, never edit.
