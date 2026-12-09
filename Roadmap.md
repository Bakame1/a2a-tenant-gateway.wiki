# Roadmap

Deliberately out of scope for the prototype.

| Topic | Idea |
|---|---|
| Deployment | Render, Railway, Fly.io or an Oracle ARM VM. Avoid Cloudflare Workers and Vercel (no persistent `uvicorn` processes or disk) |
| RAG | replace the word-overlap scoring in `docs_agent.py` with BM25 + embeddings (Qdrant, one collection per tenant) |
| MCP | expose docs and calculator as tool servers |
| LangGraph / LangSmith | model auth -> routing -> policy -> call -> storage as a graph |
| Full A2A | `tasks/get`, `tasks/cancel`, SSE streaming |
| Security | OAuth2 / JWT, per-tenant rate limiting, OpenTelemetry |
| Persistence | SQL database with Row-Level Security on `tenant_id` |
| Routing | lightweight intent classifier, keeping the tenant cap |
| Ollama | validate on a real installation |

## Known limitations

- An invalid `session_id` (e.g. `../x`) is blocked by `_session_path` but raises an uncaught `ValueError`: the client gets **500** instead of **400**.
- Regex routing: "explain 12 * 7" goes to the calculator.
- API keys stored in plain text in `tenants.yaml`.
