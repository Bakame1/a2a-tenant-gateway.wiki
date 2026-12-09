# LLM Providers

One interface (`BaseLLM.complete(prompt, tier)`), selected by `LLM_PROVIDER`. Application code does not change.

```mermaid
flowchart LR
    Agent["Agent"] --> F["build_llm()"]
    F -->|mock| M["MockLLM"]
    F -->|gemini| G["GeminiLLM"]
    F -->|ollama| O["OllamaLLM"]
```

| Provider | Use | small | large | Requirement |
|---|---|---|---|---|
| `mock` (default) | tests, offline demo | 50 ms simulated | 400 ms simulated | none |
| `gemini` | cloud | `gemini-2.0-flash-lite` | `gemini-2.0-flash` | `GEMINI_API_KEY` |
| `ollama` | local / sovereign | `phi3:mini` | `llama3.1:8b` | running Ollama |

```bash
LLM_PROVIDER=gemini GEMINI_API_KEY=... make run
```

- `mock` is **deterministic** (md5 of the prompt, not `hash()` which changes per process).
- `ollama` has **not been tested** by the author.
- An unknown value raises `ValueError: Unknown LLM_PROVIDER`.
