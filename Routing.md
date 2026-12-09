# Routing

Code: `src/orchestrator/router.py`. **No LLM** is used to route: it is fast, free, reproducible and testable.

```mermaid
flowchart TD
    Q["Question"] --> M{"Math regex?<br/>12*7, how much is,<br/>compute, calculate, sum of"}
    M -- yes --> Calc["agent = calculator"]
    M -- no --> D{"Docs regex?<br/>document, policy, wiki,<br/>explain, how to, procedure"}
    D -- yes --> Docs["agent = docs"]
    D -- no --> Def["agent = docs (default_docs)"]
    Calc --> T
    Docs --> T
    Def --> T
    T{"Length > 200?"} -- yes --> Lg["tier = large"]
    T -- no --> Sm["tier = small"]
    Lg --> Cap{"tenant.max_tier = small?"}
    Cap -- yes --> Capped["tier = small<br/>capped_by_tenant_policy"]
    Cap -- no --> Keep["tier = large"]
```

## Output: `routing_reason`

Every response includes a readable reason in `trace.routing_reason`:

| Example | Meaning |
|---|---|
| `math_pattern \| short_question` | calculator, small model |
| `docs_pattern \| long_question` | docs, large model |
| `default_docs \| short_question` | nothing matched, docs by default |
| `docs_pattern \| capped_by_tenant_policy (was large, long_question)` | large model refused by the tenant cap |

## Good to know

- **Order matters**: math is tested before docs. "Explain 12 * 7" goes to the calculator.
- **The client never picks the tier**: it does not exist in `AskRequest`.
- **Limitation**: regexes cannot understand fuzzy intent (see [Roadmap](Roadmap)).

## Safe calculator

`calc_agent.py` extracts `number operator number` and evaluates it with a whitelisted AST (`+ - * /`), never `eval()`. The LLM only receives the already computed result to phrase the sentence.
