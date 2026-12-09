# Demo Scenarios

`make demo` (services running) replays these 7 cases and prints a ✅/❌ table.

| # | Tenant | Action | Expected | What it proves |
|---|---|---|---|---|
| 1 | tenant_a | `12 * 7` | 200, calculator, small | math routing + small model |
| 2 | tenant_a | docs question > 200 chars | 200, docs, large | long question -> large model |
| 3 | tenant_b | same long question | 200, docs, small, `capped_by_tenant_policy` | cost cap |
| 4 | tenant_b | `12 * 7` | 403 | per-agent authorization |
| 5 | unknown key | anything | 401 | authentication |
| 6 | tenant_b | read session `s1-acme` | 404 | anti-leak |
| 7 | - | `ls -R runtime/` | disjoint files | physical isolation |

The script starts with `rm -rf runtime/tenant_a runtime/tenant_b`: previous sessions are erased.

## Unit tests

| File | Covers |
|---|---|
| `test_router.py` | routing rules and cap |
| `test_auth.py` | 401, 403, cross-tenant 404 |
| `test_tenant_isolation.py` | separate files, no contamination |
| `test_a2a_client.py` | JSON-RPC client (mock HTTP), -32601 / -32602 errors |
| `test_llm_factory.py` | factory and mock determinism |
