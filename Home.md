# a2a-tenant-gateway

A minimal orchestrator that demonstrates **3 ideas**:

1. **Cross-process A2A**: the orchestrator calls separate agents over JSON-RPC 2.0.
2. **Deterministic routing**: rules (regex + length) pick the agent **and** the model tier (`small` / `large`).
3. **Multi-tenancy**: each client has its own key, permissions, cost cap and isolated files.

```mermaid
flowchart LR
    C["Client<br/>X-API-Key"] --> O["Orchestrator :8000"]
    O -->|"JSON-RPC"| D["Docs Agent :8001"]
    O -->|"JSON-RPC"| K["Calculator Agent :8002"]
    D --> L["LLM<br/>mock / gemini / ollama"]
    K --> L
```

## Where to start

| I want to... | Page |
|---|---|
| Run the project | [Quickstart](Quickstart) |
| Understand the components | [Architecture](Architecture) |
| Follow a request end to end | [Request Flow](Request-Flow) |
| Understand how the agent and model are chosen | [Routing](Routing) |
| Understand tenant isolation | [Multi-Tenancy](Multi-Tenancy) |
| See the A2A message format | [A2A Protocol](A2A-Protocol) |
| Switch LLM provider | [LLM Providers](LLM-Providers) |
| Replay the demo | [Demo Scenarios](Demo-Scenarios) |
| See what is missing | [Roadmap](Roadmap) |

Design decisions (ADRs) live in the repository under `docs/adr/`.
