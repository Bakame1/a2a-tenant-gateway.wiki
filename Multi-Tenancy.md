# Multi-Tenancy

Four independent protections.

| Layer | Mechanism | Error |
|---|---|---|
| Authentication | `X-API-Key` -> tenant via `tenants.yaml` | 401 |
| Authorization | per-tenant `allowed_agents` | 403 |
| Cost | `max_tier` caps the model | tier downgraded (no error) |
| Data | separate folders per tenant | 404 if session unknown |

## Demo tenants

| | tenant_a (Acme) | tenant_b (Beta) |
|---|---|---|
| Key | `key-acme-xxx` | `key-beta-yyy` |
| Agents | docs, calculator | docs |
| Max tier | large | small |

## Isolation through the filesystem

```mermaid
flowchart TD
    Root["project/"] --> Data["data/"]
    Root --> Run["runtime/"]
    Data --> DA["tenant_a/docs/<br/>policy.md, faq.md"]
    Data --> DB["tenant_b/docs/<br/>policy.md"]
    Run --> RA["tenant_a/sessions/<br/>s1-acme.jsonl"]
    Run --> RB["tenant_b/sessions/<br/>s1-beta.jsonl"]
```

- The docs agent only reads `data/{tenant_id}/docs/*.md`.
- The orchestrator only writes and reads `runtime/{tenant_id}/sessions/`.
- **Visual proof**: `ls -R runtime/` then `cat` a file.

## Anti-leak: why 404 and not 403?

If `tenant_b` asks for `tenant_a`'s session `s1-acme`:

- a **403** would reveal that this session exists for someone else;
- a **404** is identical to "session does not exist". No information leaks.

## Anti-spoofing

`tenant_id` is **never** read from the request body. It only comes from the API key (`get_current_tenant`).

## Path protection

`storage._session_path` checks that the resolved file stays under `runtime/`. A `session_id` like `../../x` is rejected (`ValueError`).
