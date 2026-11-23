# Changelog

## [v0.3.0] - 2026-10-30

### Outrigger Protocol (OPS-1)
- Shipped `outrigger proxy`: zero-dependency MCP stdio security proxy that rejects path traversal and out-of-scope tool arguments with JSON-RPC `-32602`, and scans in-flight payload fields for credential signatures.
- Packaged CLI under `src/outrigger_protocol` with entry point `outrigger` (`check`, `verify`, `auth-gate`, `ledger`, `proxy`, `init`, `new`).
- Expanded stdlib test suite to 47 passing tests, including MCP proxy containment cases.
- Kept Harbormaster as the separate live MCP broker runtime; Outrigger remains the standalone CLI, GitHub Action, and stdlib MCP stdio proxy gate.

## [v0.2.0] - 2026-10-29

### Outrigger Protocol (OPS-1)
- Zero-Dependency CLI built strictly on Python standard library.
- Fail-Closed Boundary Gate (`outrigger check`) verifying diffs against `.outrigger/manifest.json`.
- Secret Leakage Prevention scanning patch hunks for GitHub PATs, Slack tokens, and private keys.
- OPS-1 Report Certification (`outrigger verify`) with strict 15-section level-2 Markdown headers.
- Drop-in Composite GitHub Action (`woodyardae/outrigger-protocol@v0.2.0`).
- Documentation hub live at https://outrigger.alanwoodyard.com.
