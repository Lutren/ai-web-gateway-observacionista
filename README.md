# ai-web-gateway-observacionista

Evidence-envelope gateway for API, reader and browser observations with routing, retries, caching and MCP-facing interfaces.

Status: `STAGED_LOCAL_ONLY`. This staging repo is local-only until current
secret scan, path scrub, claims scan and ActionGate approval pass.

## What This Includes

- Defines an ObservationEnvelope contract.
- Separates source observation from research orchestration.
- Documents retry, cache and credential boundaries.

## What This Excludes

See `PRIVATE_EXCLUSIONS.md`.

## License

MIT License for this sanitized public skeleton.

## Next Steps

- Start with whitepaper and schema tests.
- Keep browser action disabled until ActionGate exists.
- Add MCP schemas with synthetic fixtures.
