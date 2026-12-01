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

## Database and search

One PostgreSQL database with pgvector and full-text search (backlog A5).

| Decision | Reason |
|----------|--------|
| Hybrid search: by meaning and by exact term | A parent asks "¿dónde le pondrán la vía?" and the article says "venous access": no shared words, different languages, same meaning, so a keyword search misses it. A researcher searching "RBM8A" needs that exact gene, not genes with a similar meaning |
| One PostgreSQL database for both searches | One system to maintain for a project run by one person |
| No separate vector database | A PubMed search for "thrombocytopenia absent radius" OR "TAR syndrome" returned 220 articles on 2026-12-01. Split into fragments, that is tens of thousands at most; dedicated vector databases are built for hundreds of millions |
| A fragment, its embedding, and its claims are written in one transaction | If the worker fails halfway, no claim points to a fragment that does not exist |

Still open: the embedding model (with the AI provider, backlog G4) and hosting (A8).

## AI models

Rex uses two models with different jobs, and they can come from different providers (backlog G4).

| Model | Sees | Provider criteria | Reason |
|-------|------|-------------------|--------|
| Writer (`api`) | The person's original question, which can include a child's name, age, and lab values | EU servers, no retention, data processing agreement, no training on user data | It is the only model that sees personal data |
| Checker (`grounding`) | Sentences of the answer and source fragments only | Best available quality, from any provider | It is the last barrier: if it misses "34 patients" becoming "most children", the error reaches the family |

- A weaker writer is an acceptable cost. Every sentence goes through the checker, so lower writing quality means more "no reliable information" answers, not more wrong ones.
- Answers never contain personal data. Asking the writer is not enough, because a model can repeat data it was told not to; a filter, the same one that generalizes stored questions, removes it before the answer is sent to the checker.

Still open: the concrete providers and models, the embedding model, and cost limits (G9).
