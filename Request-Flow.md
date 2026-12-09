# Request Flow

Example: `tenant_a` asks "How much is 12 * 7?".

```mermaid
sequenceDiagram
    actor Client
    participant O as Orchestrator
    participant Au as auth.py
    participant Ro as router.py
    participant A2A as a2a_client.py
    participant K as Calculator Agent
    participant L as LLM
    participant St as storage.py

    Client->>O: POST /ask + X-API-Key
    O->>Au: resolve_tenant(key)
    Au-->>O: tenant_a (max_tier=large)
    O->>Ro: route(question, tenant_a)
    Ro-->>O: calculator, small, "math_pattern | short_question"
    O->>Au: authorize_agent(tenant_a, calculator)
    Au-->>O: OK
    O->>A2A: send_message(tenant_id, model_tier)
    A2A->>K: POST / (JSON-RPC message/send)
    K->>K: _safe_eval("12 * 7") = 84
    K->>L: complete(prompt, small)
    L-->>K: "12 * 7 = 84."
    K-->>A2A: result message
    A2A-->>O: "12 * 7 = 84."
    O->>St: append_turn(tenant_a, session)
    O-->>Client: 200 {answer, trace}
```

## The 7 steps inside `POST /ask`

1. **Auth**: the `X-API-Key` header gives the tenant. Never a `tenant_id` in the body.
2. **Routing**: agent + tier + reason.
3. **Policy**: is the agent in `allowed_agents`? Otherwise 403.
4. **A2A call**: JSON-RPC `message/send` with `tenant_id` and `model_tier`.
5. **Agent**: does its job and calls the LLM.
6. **Storage**: one JSONL line appended under `runtime/{tenant}/sessions/`.
7. **Response**: `answer` + `trace`.

## Error codes

```mermaid
flowchart TD
    Req["POST /ask"] --> K{"Valid key?"}
    K -- no --> E401["401"]
    K -- yes --> Ag{"Agent allowed?"}
    Ag -- no --> E403["403"]
    Ag -- yes --> Call{"Agent reachable<br/>and no RPC error?"}
    Call -- no --> E502["502"]
    Call -- yes --> OK["200"]
    Sess["GET /sessions/id"] --> Ex{"Exists for THIS tenant?"}
    Ex -- no --> E404["404"]
    Ex -- yes --> OK2["200"]
```
