# Community Bridge — Emergency Assistance Funding MCP Server

A headless MCP server (stdio) for submitting, approving and paying emergency-assistance requests against grant funds, for two isolated nonprofits. Exact-cent accounting, atomic approvals, server-side identity and role checks.

| Document | Purpose |
|---|---|
| [SPEC.md](SPEC.md) · [initial v1.0](docs/SPEC_v1.0_initial.md) | Specification: requirements (REQ-IDs), business rules, data model, MCP interface, acceptance criteria, plan, production security, open questions, **revisions** |
| [TRACEABILITY.md](TRACEABILITY.md) | Requirement → code → test mapping |
| [AI_WORKFLOW.md](AI_WORKFLOW.md) | Three AI-assisted examples with evidence and corrections |
| [CLAUDE.md](CLAUDE.md) | Rules given to the AI coding agent (scope, invariants, architecture) |

**Length note:** the narrative (this README, AI_WORKFLOW and SPEC prose) is the ~3-page core. SPEC's requirement, schema and acceptance-criteria tables and TRACEABILITY are reference material, kept complete on purpose so the spec is implementable without guessing.

## Setup and run

Requirements: [uv](https://docs.astral.sh/uv/) (it downloads Python 3.12 automatically). Dependencies are pinned in `pyproject.toml` (`==`) and `uv.lock`: `mcp==2.3.0`; dev: `pytest==9.2.0`, `ruff==0.17.5`, `mypy==2.4.1`.

```bash
make install     # uv sync --locked
make reset       # create + seed data/community_bridge.db (separate from startup; repeatable)
make check       # ruff lint + format check, mypy --strict, pytest
make demo        # reset, then scripted MCP client: discover → create → approve → pay → summary
make run CB_STAFF_ID=stf_bridge_cw   # start the stdio server as one identity
make package     # dist/community-bridge.zip: committed files + git history (no .venv/data)
```

The server never creates or seeds data; if the DB is missing it exits and tells you to run `make reset`. Logs go to stderr (`CB_LOG_LEVEL`, default INFO); stdout carries only MCP JSON-RPC.

### Fixture identities (`CB_STAFF_ID`)

| Nonprofit | Case worker | Program manager | Finance |
|---|---|---|---|
| Community Bridge (`np_bridge`) | `stf_bridge_cw` | `stf_bridge_pm` | `stf_bridge_fin` |
| Harbor Help Network (`np_harbor`) | `stf_harbor_cw` | `stf_harbor_pm` | `stf_harbor_fin` |

Seed funds: `fund_bridge_rent` $10,000.00, `fund_bridge_utility` $500.00, `fund_harbor_transit` $5,000.00, `fund_harbor_emergency` $2,500.00. Participants: `par_bridge_001..003`, `par_harbor_001..002`. All data is synthetic.

### MCP client configuration

You don't start the server yourself: with stdio, the **client launches it** as a child process from its config, talks over stdin/stdout, and stops it when done. Prerequisite: run `make reset` once so the database exists. Add **one server entry per identity** (identity is fixed at launch, never passed in tool arguments); all entries share the same database. Desktop apps don't inherit your shell `PATH`, so use the absolute path to `uv` (`which uv`, e.g. `/opt/homebrew/bin/uv`).

**Claude Desktop / Claude Code** (`claude_desktop_config.json` → `mcpServers`):

```json
{
  "mcpServers": {
    "community-bridge-manager": {
      "command": "uv",
      "args": ["run", "--directory", "<ABSOLUTE_PATH_TO_REPO>", "python", "-m", "community_bridge"],
      "env": {
        "CB_STAFF_ID": "stf_bridge_pm",
        "CB_DB_PATH": "<ABSOLUTE_PATH_TO_REPO>/data/community_bridge.db"
      }
    }
  }
}
```

**Codex** (`~/.codex/config.toml`; tested in the Codex desktop app). Set the variables inside the command via `/usr/bin/env`; in our test, Codex did not pass a `[mcp_servers.<name>.env]` table to the server, which then correctly answered `UNAUTHENTICATED`:

```toml
[mcp_servers.cb_caseworker]
command = "/usr/bin/env"
args = ["CB_STAFF_ID=stf_bridge_cw", "CB_DB_PATH=<ABSOLUTE_PATH_TO_REPO>/data/community_bridge.db",
        "/opt/homebrew/bin/uv", "run", "--directory", "<ABSOLUTE_PATH_TO_REPO>", "python", "-m", "community_bridge"]
startup_timeout_sec = 60

# Repeat for cb_manager (CB_STAFF_ID=stf_bridge_pm) and cb_finance (CB_STAFF_ID=stf_bridge_fin).
```

Quit and reopen Codex (it reads the config at startup); the servers appear under **Settings → MCP servers**. Then, in a new chat:

| Prompt | Expected |
|---|---|
| *Using cb_manager, call the whoami tool.* | PROGRAM_MANAGER, Community Bridge |
| *Using cb_caseworker, create a RENT request of 300.00 for par_bridge_001 from fund_bridge_rent, description "November rent".* | PENDING; rent fund still 10000.00 available |
| *Using cb_manager, approve that request.* | APPROVED; committed 300.00, available 9700.00 |
| *Using cb_finance, record payment for it, then show the funding summary for fund_bridge_rent.* | PAID; paid 300.00, committed 0.00, available 9700.00 |
| *Using cb_caseworker, approve that request.* | `FORBIDDEN` |
| *Using cb_finance, record payment for it again.* | `INVALID_TRANSITION` |

To start over: quit the client, run `make reset`, reopen.

**Debugging the live server (optional).** To step through the server Codex launches, run it under `debugpy` (`--with` adds it for that run only; `uv.lock` is unchanged, and debugpy writes to stderr so the MCP stream stays clean). Change just one entry, since only one process can listen on the port:

```toml
[mcp_servers.cb_manager]
command = "/usr/bin/env"
args = ["CB_STAFF_ID=stf_bridge_pm", "CB_DB_PATH=<ABSOLUTE_PATH_TO_REPO>/data/community_bridge.db",
        "/opt/homebrew/bin/uv", "run", "--directory", "<ABSOLUTE_PATH_TO_REPO>", "--with", "debugpy",
        "python", "-Xfrozen_modules=off", "-m", "debugpy", "--listen", "127.0.0.1:5678", "-m", "community_bridge"]
startup_timeout_sec = 60
```

Restart Codex and send one `cb_manager` prompt (this starts the server). Then attach from VS Code with this `.vscode/launch.json` configuration, set breakpoints (e.g. `service.approve_request`, `SqliteFundRepository.try_reserve`) and send the next prompt:

```json
{
  "name": "Attach: server launched by Codex (port 5678)",
  "type": "debugpy",
  "request": "attach",
  "connect": { "host": "127.0.0.1", "port": 5678 },
  "justMyCode": true
}
```

Revert the args when done. For step-through debugging without a client, debug any test instead (e.g. `test_ac1_full_lifecycle_matches_business_example`), which runs the service and SQL layers in-process.

**Tools (11):** `whoami`, `list_participants`, `get_participant`, `list_funds`, `get_funding_summary`, `create_assistance_request`, `list_requests`, `get_request`, `approve_request`, `reject_request`, `record_payment`. Each publishes input and output schemas; business errors are `isError: true` with body `{"error": {"code", "message", "details"}}`; arguments of the wrong type are rejected earlier by the SDK's input-schema validation (SPEC §5).

## Architecture

```
server.py (MCP adapter, thin) → service.py (use cases, policy, state machine) → ports.py (Protocols)
                                                                                    ↑ implemented by
domain.py · policy.py · errors.py · identity.py (pure)                      sqlite_store.py (UoW + repos)
bootstrap.py = composition root (wires SQLite → service → server; logging to stderr)
```

Pragmatic SOLID: one responsibility per module; table-driven transitions and role permissions (extend by data, not branches); service depends on Protocols, concrete classes injected in `bootstrap.py`; small per-aggregate repositories; Unit of Work per use case.

## How competing approvals are handled

Writes run in one SQLite transaction opened with `BEGIN IMMEDIATE` (writers serialize); the reservation is one conditional `UPDATE … WHERE allocation − committed − paid >= :amount` checked via `rowcount`, and the status change is a compare-and-set (`WHERE status = 'PENDING'`). Failures roll back everything; a DB `CHECK` is the last safety net (SPEC §3.3).

**Verified by** `tests/test_concurrency.py`: 10 threads (own connections, released by a barrier) approve 10 × $1,500 against $10,000 → exactly 6 succeed, 4 `INSUFFICIENT_FUNDS`; 8 simultaneous approvals or payments of one request → exactly one effect. Removing the SQL guard or `BEGIN IMMEDIATE` makes the test fail (mutation check, AI_WORKFLOW.md §3b).

## Results (actual, 2026-11-18)

```
$ make check
ruff check: All checks passed!   ruff format --check: 30 files already formatted
mypy (strict): Success: no issues found in 24 source files
pytest: 95 passed
$ make demo   → Result: allocation 10000.00 | committed 0.00 | paid 300.00 | available 9700.00 USD
```

Test files: `test_domain` (money, transition table), `test_service` (AC-1…9, 14–16, 19), `test_permissions` (AC-10, 11, 13), `test_concurrency` (AC-12, AC-20), `test_seed` (AC-18), `test_e2e_mcp` (AC-17, AC-21 + lifecycle, auth and validation over the SDK client), `test_stdio_protocol` (AC-23: raw JSON-RPC, stdout purity, logs on stderr).

**Failed checks during development** (fixed, details in AI_WORKFLOW.md): first E2E run failed 3 tests (SDK error-message prefix broke the JSON error contract); first raw-stdio test lost a response because it closed stdin before the call finished (test harness bug).

**Manual GUI check (2026-11-28):** Codex desktop app launched the three `cb_*` servers from the config above and `whoami` as `cb_manager` returned PROGRAM_MANAGER / Community Bridge.

**Not run / not verified:** Claude Desktop has not been tried manually (the full workflow is verified through the SDK client in the E2E tests and demo). Concurrency was tested with threads in one process (separate SQLite connections), not with multiple server processes.

## Time spent

**Total: ~2 h 40 min** of active work (within the 3-hour limit).

| Phase | Time |
|---|---|
| Understanding the brief, design decisions (storage, stack, patterns), `CLAUDE.md` | 20 min |
| Specification v1.0 (SPEC.md) and review | 30 min |
| Implementation T1–T7: domain, policy, SQLite store, seed/reset, service, MCP server | 55 min |
| Verification T6/T8: unit, concurrency, E2E, mutation checks, demo | 30 min |
| Brief-vs-code cross-check and fixes (spec v1.2) | 10 min |
| Docs: README, TRACEABILITY, AI_WORKFLOW, trimming, packaging | 15 min |

## Known limitations

- One caller identity per server process (by design for stdio fixtures; HTTP + OAuth design in SPEC §9).
- APPROVED requests that are never paid keep their commitment — cancellation/release is out of scope (SPEC Q8).
- Idempotency keys only on create; approve/reject/pay retries return `INVALID_TRANSITION` with `current_status` for the client to interpret.
- No pagination; no audit-event table beyond who/when fields on each request.
- SQLite single-writer model suits local use; a production deployment would use a server database with the same conditional-update pattern.

## Next priorities (deferred)

1. Streamable HTTP transport with OAuth resource-server validation and per-request `Caller` (SPEC §9).
2. Append-only audit events per transition.
3. Business decision + implementation for releasing stale commitments.
4. Multi-process concurrency test; pagination for list tools.
