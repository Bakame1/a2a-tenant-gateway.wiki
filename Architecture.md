# Architecture

Three independent `uvicorn` processes talking over HTTP.

```mermaid
flowchart LR
    Client["Client (curl)"] --> Orch
    subgraph Orch["Orchestrator :8000"]
        direction TB
        A["1. auth"] --> R["2. routing"] --> P["3. policy"] --> X["4. A2A client"] --> S["5. JSONL storage"]
    end
    X -->|"message/send"| Docs["Docs Agent :8001"]
    X -->|"message/send"| Calc["Calculator Agent :8002"]
    Docs --> LLM["BaseLLM"]
    Calc --> LLM
    Docs --> Seed["data/{tenant}/docs/*.md"]
    S --> Run["runtime/{tenant}/sessions/{sid}.jsonl"]
```

## Who does what

| File | Role |
|---|---|
| `src/orchestrator/main.py` | endpoints `POST /ask`, `GET /health`, `GET /sessions/{id}` |
| `src/orchestrator/auth.py` | API key -> tenant (401); is the agent allowed? (403) |
| `src/orchestrator/router.py` | picks agent + tier + reason |
| `src/orchestrator/a2a_client.py` | sends JSON-RPC to the agents |
| `src/orchestrator/storage.py` | writes / reads sessions per tenant |
| `src/agents/base_agent.py` | builds an A2A agent app (card + `message/send`) |
| `src/agents/docs_agent.py` | answers from the tenant's `.md` files |
| `src/agents/calc_agent.py` | computes in Python; the LLM only phrases the answer |
| `src/llm/` | `BaseLLM`, `factory`, `mock`, `gemini`, `ollama` |
| `src/common/` | Pydantic models, A2A types, config |
| `tenants.yaml` | keys, allowed agents, tier cap |

## Golden rule

**The orchestrator decides, the agents execute.** Authorization is only checked at the orchestrator; agents receive `tenant_id` and `model_tier`, log them and use them.
