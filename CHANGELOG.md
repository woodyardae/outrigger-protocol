# Changelog

## [v0.3.0] - 2026-10-30

Current source on `main`. Git tag `v0.3.0` is not published. Python 3.10+ standard-library CLI. Includes `outrigger proxy` and 47 tests. Harbormaster stays a separate live MCP broker and is not part of the Outrigger package.

### Outrigger Protocol (OPS-1)
- Added `outrigger proxy`: zero-dependency MCP stdio security proxy that rejects path traversal and out-of-scope tool arguments with JSON-RPC `-32602`, and scans in-flight payload fields for credential signatures.
- Packaged CLI under `src/outrigger_protocol` with entry point `outrigger` (`check`, `verify`, `auth-gate`, `ledger`, `proxy`, `init`, `new`).
- Expanded stdlib test suite to 47 passing tests, including MCP proxy containment cases.
- Raised `requires-python` from `>=3.9` on tagged `v0.2.0` to `>=3.10`.
- Kept Harbormaster as the separate live MCP broker runtime. Outrigger remains the standalone CLI, GitHub Action, and stdlib MCP stdio proxy gate.

## [v0.2.0] - 2026-10-29

Tagged release `v0.2.0`. Python 3.9+ standard-library CLI. 40 tests. This tag does not include `outrigger proxy`.

### Outrigger Protocol (OPS-1)
- Zero-dependency CLI built strictly on the Python standard library.
- Fail-closed boundary gate (`outrigger check`) verifying diffs against `.outrigger/manifest.json`.
- Secret-leak scanning of patch hunks for GitHub PATs, Slack tokens, and private keys.
- OPS-1 report certification (`outrigger verify`) with strict 15-section level-2 Markdown headers.
- Composite GitHub Action (`woodyardae/outrigger-protocol@v0.2.0`).
- Documentation hub live at https://outrigger.alanwoodyard.com.
