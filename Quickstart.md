# Quickstart

**Prerequisites**: Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/<you>/a2a-tenant-gateway.git
cd a2a-tenant-gateway
uv sync
```

| Command | Effect |
|---|---|
| `make run` | starts the 3 services (ports 8000, 8001, 8002) |
| `make demo` | plays the 7 scenarios (run in a second terminal) |
| `make test` | runs pytest |
| `make lint` | ruff + black |

Wait until `GET http://localhost:8000/health` returns:

```json
{"status":"ok","agents":{"docs":"up","calculator":"up"}}
```

## First call

```bash
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -H "X-API-Key: key-acme-xxx" \
  -d '{"user_id":"alice","session_id":"s1","question":"How much is 12 * 7?"}'
```

The response contains `answer` and `trace` (agent, model_tier, routing_reason, latency_ms).

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `mock` | `mock`, `gemini` or `ollama` |
| `GEMINI_API_KEY` | - | required for `gemini` |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server |
| `OLLAMA_SMALL_MODEL` / `OLLAMA_LARGE_MODEL` | `phi3:mini` / `llama3.1:8b` | Ollama models |
| `TENANTS_FILE` | `tenants.yaml` | tenant definitions |
| `RUNTIME_DIR` | `runtime` | JSONL sessions |
| `DATA_DIR` | `data` | per-tenant docs |
| `DOCS_AGENT_URL` / `CALC_AGENT_URL` | `localhost:8001` / `:8002` | agent URLs |
