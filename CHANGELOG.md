# Changelog

## Unreleased

- Security: zod 3.25.76 → 4.6.7. zod 3 is affected by GHSA-mrhx-c7xc-m3w5 (memory exhaustion while validating oversized constrained input, fixed only in 4.6.6) and has no fixed 3.x. `@modelcontextprotocol/sdk` now `^1.32.2` (the version that takes zod 4).
- Tool schemas in `tools/list` (now produced by zod 4's own JSON Schema output instead of zod-to-json-schema): same properties, types, descriptions and required lists; keys come in a different order, and objects no longer say `"additionalProperties": false`. Unknown arguments were and still are stripped, not refused.
- Also: lockfile refreshed with `npm audit fix` (no major bumps).

## 0.5.1

- Fix: start when launched through the package bin symlink. 0.5.0 compared `import.meta.url` with `file://${argv[1]}`; under `node_modules/.bin` (how the Suveren gateway starts connectors) that never matched and the process exited silently, so Deploy (GitHub) could not start ("Connection closed").

## 0.5.0

**BREAKING:** the tool argument `receipt_id` is now `ticket_id` (HAP v0.7
vocabulary); the Suveren gateway fills it — use gateway v0.7 or later.

This is a breaking change on the wire, released as a minor by the owner's
decision (pre-1.0, one implementation). `release` still forwards the value to
the downstream GitHub Actions `workflow_dispatch` as that workflow's
`receipt_id` input — the workflow YAML (in a different repository) is
unchanged and out of scope for this rename.

Also: `server` is now exported from `src/index.ts`, and the stdio transport
only connects when the module is run directly (guarded on
`import.meta.url === file://${process.argv[1]}`) — so tests can register an
in-memory transport against the real tool registrations without starting a
stdio server as a side effect of import.
