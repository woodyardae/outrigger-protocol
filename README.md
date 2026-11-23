# Outrigger Protocol (OPS-1)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B%20stdlib-blue.svg)](https://github.com/woodyardae/outrigger-protocol)
[![Dependencies](https://img.shields.io/badge/dependencies-0%20external-success.svg)](./pyproject.toml)
[![v0.3.0 Tests](https://img.shields.io/badge/v0.3.0%20tests-47%2F47%20passing-brightgreen.svg)](./tests)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)

Deterministic Git diff scope gates, OPS-1 manifest verification, credential-leak checks, and a stdlib MCP stdio proxy gate for autonomous coding workflows. See [`THREAT_MODEL.md`](./THREAT_MODEL.md) for OWASP Top 10 for LLMs mappings, NIST AI RMF alignment, and known non-goals.

## Shipped Architecture Boundary

| Component / Milestone | Status | Scope and Capability |
| :--- | :--- | :--- |
| **Outrigger `v0.3.0`** | Shipped | Standalone zero-dependency Python 3.10+ CLI (`outrigger check`, `outrigger verify`, `outrigger auth-gate`, `outrigger ledger`, `outrigger proxy`), composite GitHub Action, and stdlib MCP stdio proxy gate. Application-level policy boundary only; not an OS or kernel sandbox. |
| **Outrigger `v0.2.0`** | Prior release | Zero-dependency CLI and Action for fail-closed Git diff and OPS-1 manifest scope gates (`outrigger check`, `outrigger verify`, 40 core tests). |
| **Harbormaster** | Separate live runtime | Live MCP broker with line-delimited JSON-RPC 2.0 `stdio` path-containment interception (`ensure_within_scope`, error `-32602`) in `mcp_server.py`. Not part of the Outrigger package. |

## 30-Second Reproducible Verification

### 1. Post-Execution CLI Scope Gate (`outrigger check` / `outrigger verify`)

Outrigger fails closed when a task report, manifest path, or Git diff violates OPS-1 rules. Exit code `0` means `PASS`. Exit code `1` (`FAIL`) stops structural errors, secret leaks, report-binding mismatches, or unsafe `..` paths. Exit code `2` (`BLOCKED`) stops out-of-scope file modifications. Both non-zero codes fail CI.

```bash
# Unsafe parent-traversal scope entry fails closed with exit code 1 (FAIL)
python -c '
import json, pathlib, tempfile
from cli import outrigger

with tempfile.TemporaryDirectory() as tmp:
    p = pathlib.Path(tmp)
    manifest = {
        "protocol": "OPS-1", "task_id": "TASK-001", "objective": "Scope test",
        "writable_scope": ["../etc/passwd"], "branch": "main",
        "acceptance_criteria": [], "validation_commands": ["git diff --name-only HEAD~1 HEAD"],
        "forbidden_actions": [], "handoff_path": ".outrigger/report.md"
    }
    (p / "manifest.json").write_text(json.dumps(manifest), encoding="utf-8")
    (p / "report.md").write_text(pathlib.Path(".outrigger/report.md").read_text(encoding="utf-8"), encoding="utf-8")
    code = outrigger.main(["verify", str(p / "report.md"), "--manifest", str(p / "manifest.json"), "--json"])
    raise SystemExit(code)
'
```

Output (`exit_code: 1`):

```json
{
  "status": "FAIL",
  "violations": [
    "unsafe repository-relative path: ../etc/passwd"
  ],
  "exit_code": 1
}
```

When a manifest restricts `writable_scope` to `["src/"]` and the Git diff includes an out-of-scope edit such as `SPEC.md`, `outrigger check --manifest manifest.json --json` rejects it with exit code `2`:

```json
{
  "status": "BLOCKED",
  "violations": [
    "outside writable scope: SPEC.md"
  ],
  "exit_code": 2
}
```

### 2. Stdlib MCP stdio Proxy Gate (`outrigger proxy`)

Outrigger `v0.3.0` ships `outrigger proxy`, a zero-dependency stdio wrapper that intercepts MCP `tools/call` frames, rejects path traversal and out-of-scope targets with JSON-RPC `-32602`, and scans selected payload fields for credential signatures before forwarding to the downstream server.

```bash
outrigger proxy --scope /workspace -- python -m mcp_server_filesystem /workspace
```

Illustrative rejection frame:

```json
{"jsonrpc":"2.0","id":42,"error":{"code":-32602,"message":"Outrigger boundary violation: path escapes configured workspace roots: ../../etc/passwd"}}
```

Harbormaster remains the separate live MCP broker runtime. Outrigger's proxy is the standalone CLI gate extracted for reuse outside that broker.

## Installation

```bash
pip install git+https://github.com/woodyardae/outrigger-protocol.git@v0.3.0
```

Until a `v0.3.0` tag is published, install from `main`:

```bash
pip install git+https://github.com/woodyardae/outrigger-protocol.git
```

## CLI and GitHub Action Usage

```bash
# Scaffold .outrigger/ templates and generate an OPS-1 task manifest
outrigger init
outrigger new task-001 > .outrigger/manifest.json

# Check Git diff paths against the manifest writable_scope / forbidden_patterns
outrigger check --manifest .outrigger/manifest.json --base HEAD~1 --json

# Verify an OPS-1 Hub Report, secret-leak rules, and Git diff scope binding
outrigger verify .outrigger/report.md --manifest .outrigger/manifest.json --json

# Verify secret presence in GitHub Actions without reading secret values
outrigger auth-gate --secret DEPLOY_TOKEN --json

# Render chronological batch handoff status
outrigger ledger --dir .outrigger/handoffs

# Wrap an MCP stdio server with path and secret gates
outrigger proxy --scope . -- python my_mcp_server.py
```

Composite GitHub Action (`action.yml`, Python 3.12 default):

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
- uses: woodyardae/outrigger-protocol@v0.3.0
  with:
    manifest: '.outrigger/manifest.json'
    python-version: '3.12'
```

## Local Test Verification

```bash
# Full repository discovery (47 tests: CLI, containment, secret gate, MCP proxy)
python -m unittest discover -s tests -v

# Containment check against the repo OPS-1 manifest
outrigger check --manifest .outrigger/manifest.json --json
```

## Security Documentation

Read [`THREAT_MODEL.md`](./THREAT_MODEL.md) and [`SPEC.md`](./SPEC.md) for protocol invariants, threat mappings, and application-boundary limits.
