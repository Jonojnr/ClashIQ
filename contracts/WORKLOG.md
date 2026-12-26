# WORKLOG

Cross-session state. Append-only, newest on top. Every session ends here.
Format:

## YYYY-MM-DD — W<n> — <one-line summary> — <machine>
- Done: ...
- Decisions: ...
- Open questions: ...
- Next session loads: <package>, <manifest estimate>

---

## 2026-12-26 — W0 — Contracts bundle drafted — Tokoloshe2
- Done: ADR-0001..0003, five JSON schemas, session-manifest template, compose stack, secrets template, CLAUDE.md, README.
- Decisions: see ADRs. Store geometry metric / UI imperial; fingerprints for idempotent ingest. Linux dev machine, Windows target (ADR-0003).
- Open questions:
  - APS API scopes available on tenant? (blocks W1 kickoff)
  - Does any coordinator workflow truly require the Navisworks handoff, or do rules-on-data cover it? (W7 sizing)
  - LLM model + quantization pinned for triage? (W4 kickoff; record llama.cpp build hash)
- Next session loads: W1 kickoff — confirm APS MC Data Read scope, pick contract-test project/coordination space.
