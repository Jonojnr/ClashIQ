# ClashIQ

Intelligent clash processing engine for Autodesk Forma Model Coordination,
with a Navisworks verification loop.

## Quick start (Ubuntu dev machine)
1. `git clone` this repo.
2. Install prerequisites: git, gh, uv, docker + compose plugin.
   .NET 8 SDK only if building navisworks/.
3. `cp ops/secrets.example.env .env` — fill APS credentials and LLM endpoint.
4. `docker compose -f services/compose.yaml up -d`
5. `cd services && uv sync && pytest -m smoke`

## Layout
- `contracts/` — schemas, ADRs, session protocol. The source of truth.
- `services/` — Python ingest/rules/triage/issues services.
- `navisworks/` — C# bridge add-in and packet generator (Windows target).
- `docs/adr/` — append-only decisions.
- `ops/` — bootstrap scripts, secrets template, session-manifest builder.
- `tests/fixtures/` — golden clash and cluster fixtures (committed).

## Development protocol
Every work session: build the manifest from `contracts/session-manifest.md.j2`
for your package, keep context under 262K tokens, and close by updating
`contracts/WORKLOG.md`. See CLAUDE.md.

## License
MIT
