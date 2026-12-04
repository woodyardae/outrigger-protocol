# Outrigger Protocol (OPS-1) Threat Model

## 1. System Scope and Security Posture

Outrigger Protocol `v0.3.0` is the current source on `main`. Git tag `v0.3.0` is not published. It is a zero-dependency Python 3.10+ standard-library CLI and composite GitHub Action with commands `outrigger check`, `outrigger verify`, `outrigger auth-gate`, `outrigger ledger`, and `outrigger proxy`. The stdlib suite on this source is 47 tests. Those commands enforce fail-closed Git diff scope checks, OPS-1 manifest validation, secret-presence checks, credential-leak scanning, and an MCP stdio proxy gate.

Outrigger Protocol `v0.2.0` is the tagged release `v0.2.0`. That tag is a zero-dependency Python 3.9+ CLI and composite GitHub Action for `outrigger check`, `outrigger verify`, `outrigger auth-gate`, and `outrigger ledger`, with 40 tests. The `v0.2.0` tag does not include `outrigger proxy`.

Outrigger operates strictly as an application-level policy boundary. It never acts as an operating-system sandbox, container runtime, or kernel isolation layer.

Harbormaster is a separate live MCP broker and is not part of the Outrigger package. Its `mcp_server.py` runtime performs line-delimited JSON-RPC 2.0 `stdio` path containment with `ensure_within_scope` and rejects traversal with error `-32602` (719 tests in that runtime). Outrigger `v0.3.0` source exposes the standalone form of that gate as `outrigger proxy` in `src/outrigger_protocol/proxy.py`.

---

## 2. Version and Runtime Boundary

| Component / Milestone | Status | Enforcement Point | Scope and Failure Behavior |
| :--- | :--- | :--- | :--- |
| **Outrigger Protocol `v0.3.0`** | Current source on `main`. Git tag not published. 47 tests. | Post-execution CLI and CI gate, plus standalone MCP `stdio` wrapper `outrigger proxy` (`src/outrigger_protocol/proxy.py`, `action.yml`) | Zero-dependency Python 3.10+ stdlib CLI (`outrigger check`, `outrigger verify`, `outrigger auth-gate`, `outrigger ledger`, `outrigger proxy`) and composite GitHub Action. Post-execution commands compare `git diff --name-only` paths against OPS-1 `writable_scope` / `writable_paths` and `forbidden_patterns`. `outrigger proxy` rejects path traversal and out-of-scope tool arguments with JSON-RPC `-32602` and scans in-flight `content`, `diff`, `patch`, `text`, and `body` fields for credential signatures before forwarding to the downstream server. |
| **Outrigger Protocol `v0.2.0`** | Tagged release `v0.2.0`. 40 tests. | Pre-commit / CI post-execution gate (`cli/outrigger.py`, `action.yml`) | Zero-dependency Python 3.9+ stdlib CLI (`outrigger check`, `outrigger verify`, `outrigger auth-gate`, `outrigger ledger`) and composite GitHub Action. Compares `git diff --name-only` paths against OPS-1 `writable_scope` / `writable_paths` and `forbidden_patterns`. Scans reports and manifests for token signatures. Exit `2` means `BLOCKED` for out-of-scope edits or missing required secrets. Exit `1` means `FAIL` for unsafe `..` paths, credential leaks, or manifest-report mismatches. This tag does not include `outrigger proxy`. |
| **Harbormaster MCP Control Plane** | Separate live runtime. Not part of the Outrigger package. | Pre-dispatch JSON-RPC 2.0 `stdio` gate (`ensure_within_scope`) | Evaluates path parameters on mutating `tools/call` frames over line-delimited JSON-RPC 2.0 `stdio` before adapter execution. Rejects empty inputs, null bytes, `..` traversal segments, and canonical paths resolving outside `allowed_roots` with JSON-RPC error `-32602` (`Invalid params`). Rejected frames are never forwarded to downstream tools. 719 tests in that runtime. |

---

## 3. OWASP Top 10 for LLM Applications Mapping

Outrigger `v0.3.0` source, the tagged `v0.2.0` post-execution gates, and the separate Harbormaster `ensure_within_scope` broker address three categories in the OWASP Top 10 for LLM Applications (2025 taxonomy):

### LLM06: Excessive Agency
* **Attack Vector:** An autonomous coding agent with workspace write permissions modifies `.github/workflows/`, build scripts, environment files, or sibling directories outside its assigned task boundary.
* **Outrigger post-execution control (`v0.2.0` tag and `v0.3.0` source):** `check_git_diff_scope()` runs `git diff --name-only <base>` and passes every modified file through `collect_scope_violations()`. Any file outside `writable_scope` / `writable_paths` or matching `forbidden_patterns` (such as `**/*.pem` or `.env*`) halts CI with status `BLOCKED` and exit code `2`.
* **Outrigger `v0.3.0` proxy control:** `outrigger proxy` inspects path arguments on MCP `tools/call` frames and rejects traversal or out-of-scope targets with JSON-RPC error `-32602` before forwarding the frame.
* **Harbormaster live broker control:** `_enforce_outrigger_scope()` inspects path arguments (`path`, `target_path`, `output_dir`, `vault_path`) on mutating MCP `tools/call` requests via `ensure_within_scope()` prior to router dispatch. Out-of-bounds targets fail immediately with JSON-RPC error `-32602`. Harbormaster is not part of the Outrigger package.

### LLM02: Sensitive Information Disclosure
* **Attack Vector:** An agent reads host files outside the repository via relative path traversal (`../../etc/passwd`), prints CI secret values into logs while checking environment state, or writes live API keys into handoff artifacts.
* **Outrigger post-execution control (`v0.2.0` tag and `v0.3.0` source):** `find_leaks()` scans OPS-1 Hub Reports and manifests for GitHub tokens `ghp_` and `github_pat_`, Slack tokens `xox*`, and PEM private key headers `-----BEGIN ... PRIVATE KEY-----`. A match returns status `FAIL` and exit code `1`. `command_auth_gate()` queries `gh secret list --json name` to confirm secret presence as `PRESENT` or `ABSENT` without reading or exposing secret values.
* **Outrigger `v0.3.0` proxy control:** `outrigger proxy` scans in-flight `content`, `diff`, `patch`, `text`, and `body` fields for credential signatures and rejects the frame before forwarding.
* **Harbormaster live broker control:** `ensure_within_scope()` rejects `..` segments, null bytes, and canonicalized paths escaping `allowed_roots` with `-32602` before any file read or write adapter executes. Harbormaster is not part of the Outrigger package.

### LLM05: Improper Output Handling (Tool and Pipeline Arguments)
* **Attack Vector:** Unvalidated model-generated paths, URL-encoded traversal sequences such as `%2e%2e%2f` and `%252e%252e%252f`, null-byte injections such as `\x00` and `%00`, or mismatched task reports flow directly into downstream automation or multi-agent handoff consumers.
* **Outrigger post-execution control (`v0.2.0` tag and `v0.3.0` source):** `_normal_path()` rejects absolute paths and `..` segments in manifest scopes with `OutriggerError` and exit code `1`. `command_verify()` validates strict 15-heading OPS-1 report structure, cross-checks `task_id` and `branch` binding between manifest and report, and confirms `HEAD_SHA` resolves to an existing Git commit via `git cat-file -e`.
* **Outrigger `v0.3.0` proxy control:** `outrigger proxy` returns JSON-RPC `-32602` for path traversal and out-of-scope tool arguments before forwarding the frame to the downstream server.
* **Harbormaster live broker control:** Incoming NDJSON frames undergo parameter validation and canonical path checking via `Path.resolve(strict=False)` and `is_relative_to()` before dispatch, returning structured JSON-RPC `-32602` errors instead of executing malformed tool inputs. Harbormaster is not part of the Outrigger package.

---

## 4. NIST AI Risk Management Framework (AI RMF 1.0) Alignment

| NIST AI RMF Function | Subcategory Focus | Implementation in Outrigger OPS-1 and Harbormaster |
| :--- | :--- | :--- |
| **GOVERN** | `GV 1.2`, `GV 2.1`: Technical policies and explicit authority | Task permissions are declared before execution in version-controlled JSON manifests (`writable_scope`, `forbidden_actions`, `validation_commands`, `acceptance_criteria`). Agents do not self-authorize scope changes. |
| **MAP** | `MP 1.1`, `MP 3.4`: Intended context and blast-radius definition | Each work unit maps its allowed directory prefixes, target Git branch, and base commit SHA upfront, bounding the operational surface of every delegated task. |
| **MEASURE** | `MS 2.5`, `MS 2.6`: Reproducible safety and integrity verification | `outrigger check --json`, `outrigger verify --json`, and `outrigger ledger --json` emit deterministic status payloads (`PASS`, `FAIL`, `BLOCKED`). `outrigger proxy` rejects out-of-scope MCP frames with JSON-RPC `-32602`. Stdlib coverage is 47 tests on `v0.3.0` source and 40 tests on tagged release `v0.2.0`. Harbormaster's separate broker suite is 719 tests. |
| **MANAGE** | `MG 2.2`, `MG 3.1`: Automated containment and fail-closed response | Out-of-scope diffs fail CI pull requests with non-zero exit codes (`1` or `2`). Out-of-scope MCP `stdio` tool calls are dropped pre-execution with JSON-RPC `-32602`. |

---

## 5. Explicit Non-Goals and Known Limits

1. **Application-Level Boundary Only:** Outrigger enforces policy over Git diffs, OPS-1 manifests, and JSON-RPC `stdio` tool arguments in user space. It does not replace OS user accounts, Linux namespaces, containers, microVMs, `seccomp-bpf` filters, AppArmor/SELinux profiles, or Windows Job Objects.
2. **Unproxied Host Execution:** `outrigger check` and `outrigger verify` evaluate repository state after commands run. On `v0.3.0` source, `outrigger proxy` can reject out-of-scope MCP `stdio` tool calls before they reach the downstream server. The tagged `v0.2.0` release has no proxy. Direct shell commands or native binaries that bypass the proxy still leave Git changes that CI can block. Outrigger cannot block arbitrary host reads or network calls during that execution.
3. **OS-Level Symlink TOCTOU Races:** `ensure_within_scope()` resolves paths in user space with `Path.resolve(strict=False)` before a tool runs. Without kernel-enforced directory descriptor flags such as Linux `openat2` (`RESOLVE_BENEATH` and `RESOLVE_NO_SYMLINKS`), a concurrent local process with write access inside an allowed directory could swap a symlink between user-space validation and the downstream `open()` syscall. Multi-tenant or untrusted code execution requires kernel or VM sandboxing underneath Outrigger.
4. **Regex Secret-Scanning Scope:** Built-in leak detection targets known token formats (`ghp_`, `github_pat_`, `xox*`, `sk_live_`, `rk_live_`, `sk-ant-`, PEM private keys). It does not detect arbitrary custom secrets, encrypted payloads, or side-channel exfiltration.
