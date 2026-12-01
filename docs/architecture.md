# Architecture

How the monorepo is laid out (backlog A1). Frameworks, database, and hosting are still open (A3 to A8).

## Layout

```
apps/
  web/        Landing page, scientific articles section, and Rex chat (interface only)
  api/        Rex: retrieval, calls to the AI model, and the fragment check
  worker/     Nightly ingestion (PubMed, Europe PMC, OpenAlex) and claim extraction
packages/
  contract/   Shared definition of claims, evidence labels, and sources; no AI dependencies
  grounding/  Checks each sentence against its source fragment; uses the AI provider
```

The `knowledge/` folder holds knowledge content; whether it stays as files, moves to the database, or both is backlog A10.

## Why this split

| Decision | Reason |
|----------|--------|
| `worker` is separate from `web` and `api` | Ingestion runs with no user present. If a nightly run fails halfway, Rex keeps answering |
| `api` is separate from `web` | Rex's logic and the AI provider's keys must never run in the browser |
| `contract` is shared | The worker writes claims and the web reads them. If each defined a claim on its own, a new field added in one would break the other, sometimes silently |
| `grounding` is separate from `contract` | `api` and `worker` both need the fragment check, because extracting claims with AI can generalize the same way Rex can. `web` needs the contract but not the check, so it must not pull in the AI provider library or its keys |

## Who uses what

| | `contract` | `grounding` |
|---|---|---|
| `web` | Yes | No |
| `api` | Yes | Yes |
| `worker` | Yes | Yes |

Package names are a proposal and can change before the first package is created.
