# Knowledge model

What ORIGO stores from the literature, and how each piece links to its source and its history (backlog K4).

## Two units: fragment and claim

| Unit | What it is | Who uses it |
|------|------------|-------------|
| Fragment | A literal piece of a study's text: what the study actually says | Rex: retrieval finds it, the writer cites it, the checker compares each sentence with it (D9) |
| Claim | A statement the study makes, extracted from one or more fragments, carrying its evidence label (D5) | The scientific articles section (P13) |

Rex links each sentence to a fragment, not to a claim. A claim points to the fragments that support it.

```mermaid
erDiagram
  STUDY ||--o{ FRAGMENT : contains
  STUDY ||--o{ CLAIM : makes
  CLAIM ||--|{ CLAIM_VERSION : "changes through"
  CLAIM_VERSION }o--|{ FRAGMENT : "supported by"
  REX_ANSWER }o--o{ FRAGMENT : "used"
```

## Fragment

| Field | Example |
|-------|---------|
| Text | Literal, short, as a quotation |
| Location | Study, section (abstract, results...), and paragraph |

The fragment stores its text, not only its position in the source:

- The checker needs the text to compare it with Rex's sentence.
- Full text is never stored without a license that allows it (K3), so most of the time there is no full text for a position to point to.

Storing literal text, even in short pieces, depends on each source's terms (K2) and on copyright (L5). PubMed abstracts can be copyrighted by the publisher; the open access subset of Europe PMC (CC BY) can be reused. The design does not change, but K2 has to be closed before anything is ingested.

A fragment never changes. If the source text is corrected, a new fragment is stored and the old one is kept.

## Claim

The main risk ORIGO guards against is generalization: "in our series of 34 patients" becoming "most children". If a claim were stored as a single sentence, that context would be lost at extraction, and neither the checker nor a researcher could recover it. So the context of the study is stored in its own fields, apart from the claim's text.

| Field | Example | What it is for |
|-------|---------|----------------|
| Text | "The bleeding risk decreased after the first year" | What the study holds, with the same scope as the source |
| Study design | Case series | K5: a single case report cannot reach "verified" |
| Sample size | 34 | Rex says "in a study of 34 patients", not "most" |
| Population | Children with TAR, followed up to age 5 | Who the claim applies to |
| Supporting fragments | The fragments it comes from | Checking and traceability |
| Evidence label | Inferred | D5 |

Sample size and population are stored on the claim, not only on the study, because a subgroup analysis can report on fewer patients than the whole study.

Writing the context into the text instead ("In a series of 34 children, the risk...") would be simpler, but it would make it impossible to filter (only claims from cohort studies), to apply K5 rules automatically, or to check that the context was not lost.

## Versions

A claim changes for three reasons:

1. Its label changes: a 2015 study confirms what a 1988 study said, and the claim goes from "inferred" to "verified".
2. Its extraction is corrected: the text was taken wrongly from the fragment.
3. Its study is retracted: PubMed marks retractions, and every claim of that study stops being valid.

Claims are immutable. Each change creates a new version with its date and reason, and earlier versions are kept.

| Decision | Reason |
|----------|--------|
| Immutable versions, not edits in place | One success criterion (P5) is that no reported error passed the fragment check. Checking it means rebuilding what Rex saw when it answered, which is impossible once rows are overwritten |
| Kept even if it costs more storage | Moving from versions to edits in place later is easy: keep only the latest. Moving the other way is not: overwritten history cannot be recovered |
| History shown in the articles section | Something PubMed does not show: "inferred in 2020, verified in 2024 after study X" |

## Rex answers

Each Rex answer records the identifiers of the fragments it used, so a reported error can be traced to exactly what Rex read. It stores identifiers only: never the original question or any personal data (D14).

## Still open

- Criteria for each evidence label (K5).
- Who extracts claims and assigns labels (K6).
- How confirmations and contradictions link claims across studies (K7).
- What each source allows ORIGO to store (K2).
