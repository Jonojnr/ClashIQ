# ADR-0003 — Linux dev machine, Windows target

Date: 2026-12-26 | Status: Accepted

## Decision
ClashIQ is developed on Ubuntu (Tokoloshe2: dual Xeon, 256 GB DDR4 ECC,
dual modded RTX 3080 20GB). Python services, Postgres+PostGIS, Redis, and
the LLM inference stack (llama.cpp, OpenAI-compatible endpoint) run natively
on the same machine. There is no WSL layer.

Windows is a *target* environment, not a dev environment:
- navisworks/ is a .NET 8 solution built for Windows (dotnet build from
  Linux; add-in verification happens on a licensed Windows machine).
- Any packaged ClashIQ deployment targeting coordinators' PCs is a Windows
  artifact; the packet schema is the contract between the two worlds.

## Consequences
- Text is eol=lf everywhere; .gitattributes marks NWD/NWC/PLY/E57 binary.
- No absolute paths, no pinned hosts; compose uses named volumes and .env.
- W4 triage evals run against the local production endpoint; pin model,
  quantization, and llama.cpp build hash in the ADR when chosen.
- Webhook receiver (W8) binds LAN-reachable; firewall rules documented in
  docs/runbook.md.
