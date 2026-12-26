# ADR-0001 — Forma Model Coordination as detection substrate

Date: 2026-12-26 | Status: Accepted

## Decision
ClashIQ does not implement clash detection. Forma Model Coordination (via
ACC) performs detection on uploaded NWD/NFC models and exposes results
through the APS Model Coordination API. ClashIQ consumes that API and adds
the intelligence layer: dedupe, clustering, rules, severity, LLM triage,
and Issues write-back.

Navisworks is retained as a *verification workbench* on the Windows target:
Coordinators drill into clusters with Clash Detective, driven by packets
ClashIQ generates (see navisworks-packet schema). Custom tolerance and
clearance checks are implemented as rules on MC data (W3), not by scripting
Navisworks.

## Consequences
- APS credentials and API scopes (Data Read; Mods for issues) are required
  per project. Confirm tenant scopes before W1.
- We depend on MC result-state and pagination semantics; W1 must include a
  contract test against a real coordination space, with fixtures committed.
- Data Exchange participation in MC behaves inconsistently across versions;
  pin tested model versions and validate coordinate/object-ID fidelity early.
- Clash records (pair geometry, dbIds) are our raw material; object ids map
  to APS Viewer dbIds for viewpoint capture.
