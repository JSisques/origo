# Architecture

How the monorepo is laid out (backlog A1), which frameworks each app uses (A3, A4), and which shared libraries it depends on. Storage, ingestion, and hosting are still open (A6 to A8).

## Overview

```mermaid
flowchart LR
  person([Family or researcher])

  subgraph origo [ORIGO]
    web["web<br/>Astro, static pages<br/>+ Rex chat island"]
    api["api<br/>NestJS<br/>Rex"]
    worker["worker<br/>NestJS<br/>nightly ingestion"]
    db[("PostgreSQL<br/>pgvector + full-text")]
  end

  subgraph sources [Literature]
    pubmed[PubMed]
    epmc[Europe PMC]
    openalex[OpenAlex]
  end

  subgraph models [AI providers]
    writer["Writer model<br/>EU, no retention"]
    checker["Checker model<br/>best quality"]
  end

  person --> web
  web -- "Rex questions" --> api
  api -- "hybrid search" --> db
  api --> writer
  api --> checker
  worker --> pubmed
  worker --> epmc
  worker --> openalex
  worker --> checker
  worker -- "fragments, embeddings, claims" --> db
  db -. "study pages at build time<br/>(route still open)" .-> web
```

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

## Frameworks

| App | Framework | Reason |
|-----|-----------|--------|
| `web` | Astro with static output, and React for the Rex chat island | The site is mostly content: a landing page and one page per study (220 articles on 2026-12-01). Rex lives in `api` (A1), so `web` needs no server of its own, and a Next.js server would duplicate `api`. Static pages send no JavaScript except the chat, which matters for a parent on a phone in a hospital, and they can be served from a CDN at almost no cost (F1). Rebuilding every page after each nightly `worker` run is cheap at this size |
| `api` | NestJS, with DDD and CQRS | Writer and checker providers are still open (G4). Dependency injection keeps each one behind a port (for example `WriterModel`, `CheckerModel`), so a provider changes without touching the Rex flow. Guards and interceptors hold the limits (rate, daily per IP, spending cap) and the human check apart from Rex's logic |
| `worker` | NestJS, with DDD and CQRS | Same domain model and conventions as `api`; it writes the claims that `api` reads |

The founder has shipped all three frameworks to production, so none of them is learned while building ORIGO.

### If `web` outgrows Astro

Changing `web` later is bounded to one app:

- `web` only renders. The logic lives in `api`, the claim definition in `contract`, and the check in `grounding`.
- The Rex chat is a React component, so it moves to Next.js unchanged.
- Features that would need an application framework (accounts, P7; private dossier, PD; consultation documents, P9) handle one person's health data and likely qualify as medical device software (L1). They belong in a separate app, which can use Next.js, not in the public site.

## Shared libraries

Code conventions come from three libraries owned by the founder, published to public npm and used as normal dependencies.

| Library | What it gives ORIGO | Used by | State on 2026-12-01 |
|---------|---------------------|---------|---------------------|
| [`@jsisques/eslint-config`](https://github.com/JSisques/eslint-config) | ESLint 9 flat config that enforces the DDD, CQRS, and hexagonal conventions | Every workspace | Design notes only |
| [`ddd-kit`](https://github.com/JSisques/ddd-kit) | Framework-free DDD building blocks: aggregates, value objects, domain events, criteria, repository interfaces | `api`, `worker` | Empty |
| [`nestjs-kit`](https://github.com/JSisques/nestjs-kit) | NestJS integration: CQRS command handlers, event publishing, logging | `api`, `worker` | Empty |

`ddd-kit` and `nestjs-kit` are extracted from [`@sisques-labs/nestjs-kit`](https://github.com/sisques-labs/nestjs-kit), which already runs in production, split so the domain layer does not depend on NestJS.

```mermaid
flowchart TD
  web --> contract
  api --> contract
  api --> grounding
  worker --> contract
  worker --> grounding
  api --> nestjskit[nestjs-kit]
  worker --> nestjskit
  nestjskit --> dddkit[ddd-kit]
  api --> dddkit
  worker --> dddkit
  eslint["@jsisques/eslint-config<br/>(dev dependency of every workspace)"]
```

### Building them in parallel with ORIGO

ORIGO still has definition work that needs no code (K4, K5, G5, P6, L1b), so the libraries are built while it continues.

| Order | Library | Why this order |
|-------|---------|----------------|
| 1 | `@jsisques/eslint-config` | Smallest, design already settled, and needed as soon as the first app exists (E3). Added later, it would mean fixing code already written |
| 2 | `ddd-kit` | Extracted from the domain layer of `@sisques-labs/nestjs-kit`: proven code is moved, not invented |
| 3 | `nestjs-kit` | Builds on `ddd-kit`. Kafka, MongoDB, GraphQL, and RBAC are left out unless a project needs them; ORIGO uses none of them |

Rules:

- One library is finished before the next one starts.
- Something new enters a kit only when a real project needs it. What does not come from `@sisques-labs/nestjs-kit` is written in ORIGO first and moved to a kit when it repeats.
- Versions `0.x` are published to npm from the start, even if incomplete. ORIGO never depends on a local `link:` path, because CI has no such folder; Renovate opens a pull request for each new version and CI shows what breaks.

Still open:

- `@jsisques/eslint-config` has no Astro entry point. The chat island is covered by `react`; `.astro` files need `eslint-plugin-astro`, either as a new entry point or configured in `web`. DDD rules likely do not apply to `web`, which only renders.
- Whether `contract` builds on `ddd-kit` value objects is decided with the claim definition (K4). `contract` must stay free of NestJS, because `web` uses it.
- Data access in `api` and `worker`: hybrid search needs SQL with pgvector operators and `tsvector`, which TypeORM supports poorly, so the TypeORM helpers in the kit may not fit (A11).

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

## How a Rex question flows

The steps come from [first-deliverable.md](first-deliverable.md#how-rex-answers) and [Limits on Rex](first-deliverable.md#limits-on-rex).

```mermaid
sequenceDiagram
  actor P as Person
  participant W as web (chat island)
  participant A as api
  participant DB as PostgreSQL
  participant WM as Writer model
  participant CM as Checker model

  P->>W: Question
  W->>A: Question + human check token
  A->>A: Human check, rate limit, daily limit per IP, spending cap
  A->>A: Topic filter (lets the question through when in doubt)
  A->>A: Rewrite into a general question, the only version stored
  A->>DB: Hybrid search (meaning + exact term)
  DB-->>A: Source fragments
  alt No fragment answers the question
    A-->>W: "I found no published information that answers this reliably..."
  else Fragments found
    A->>WM: Original question + fragments
    WM-->>A: Answer, each sentence linked to a fragment
    A->>A: Remove personal data from the answer
    A->>CM: Each sentence + its fragment
    CM-->>A: Supported or not
    alt Every sentence supported
      A-->>W: Answer with sources and evidence labels
    else Any sentence fails
      A-->>W: "I found no published information that answers this reliably..."
    end
  end
  W-->>P: Answer
```

Where questions about a specific person are detected and referred (G7) is still open, so it is not drawn.
