# A2A Protocol (spec-lite)

See ADR-001 in `docs/adr/`. Only part of the A2A protocol is implemented.

## The 2 endpoints of each agent

| Endpoint | Role |
|---|---|
| `GET /.well-known/agent.json` | agent card: name, capabilities, skills |
| `POST /` | JSON-RPC 2.0, `message/send` method only |

## Request

```json
{
  "jsonrpc": "2.0",
  "id": "req-1a2b3c4d",
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [{"type": "text", "text": "How much is 12 * 7?"}],
      "messageId": "m-5e6f7a8b"
    },
    "metadata": {"tenant_id": "tenant_a", "model_tier": "small"}
  }
}
```

- `metadata.tenant_id`: **required**.
- `metadata.model_tier`: `small` or `large` (default `small`).

## Response

```json
{
  "jsonrpc": "2.0",
  "id": "req-1a2b3c4d",
  "result": {
    "kind": "message",
    "role": "agent",
    "parts": [{"type": "text", "text": "12 * 7 = 84."}],
    "messageId": "9c1d..."
  }
}
```

## JSON-RPC error codes

| Code | Case |
|---|---|
| -32600 | malformed JSON or invalid envelope |
| -32601 | method other than `message/send` |
| -32602 | missing `tenant_id`, invalid tier, missing message or empty text |
| -32603 | internal agent error |

The orchestrator turns any agent error into **HTTP 502**.

## Not implemented

`tasks/get`, `tasks/cancel`, SSE streaming, push notifications. See [Roadmap](Roadmap).
