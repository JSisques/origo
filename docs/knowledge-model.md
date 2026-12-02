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
| Use | Showable (the user can read it) or check only (stored for the checker, never shown). Every fragment in the first version is showable |

The fragment stores its text, not only its position in the source:

- The checker needs the text to compare it with Rex's sentence.
- Full text is never stored without a license that allows it (K3), so most of the time there is no full text for a position to point to.

Storing a fragment is a copy even if nobody sees it, so it needs a legal basis. See [Rights to store and show text](#rights-to-store-and-show-text).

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

## Rights to store and show text

Most TAR literature cannot be reused freely. Measured on 2026-12-02:

| Search | Total | Reusable |
|--------|-------|----------|
| PubMed, "tar syndrome" | 194 | 61 free to read, 29 in the PMC open access subset |
| Europe PMC, TAR in the title | 136 | 20 in the open access subset |
| Europe PMC, TAR in the title, before 2005 | 59 | 1 in the open access subset |

"Free full text" in PubMed means free to read, not free to reuse: many of those articles keep traditional copyright. PubMed abstracts can also be copyrighted by the publisher. Only the open access subset of PMC and Europe PMC carries licenses that allow reuse, and those licenses vary per article.

### First version: open access only

The first version only stores text from studies in the PMC or Europe PMC open access subset whose license allows storing and showing a fragment with attribution (CC BY or CC0; other licenses, such as NC or ND variants, are reviewed one by one). Text is retrieved only through the services each archive allows for automated retrieval (PMC: OAI-PMH, E-utilities, BioC, Cloud Service; Europe PMC: its REST API and open access downloads).

Any other study enters with metadata only (authors, journal, year, DOI, link). Rex never builds a sentence on it, but may mention that it exists: "There is a 1990 study on this, but ORIGO cannot read its text, so it cannot summarize it. Here is the reference to look it up or take to your doctor."

### Later phase: check-only fragments

Most key TAR studies are older and closed, so the first version will leave gaps. A later phase can add check-only fragments from closed studies, pending a legal opinion (L5). The proposed basis is the text and data mining exception in Article 4 of Directive (EU) 2019/790: copies of lawfully accessible works are allowed for text and data mining, kept "for as long as is necessary", unless the rightholder has "expressly reserved" that use, for example by machine-readable means. Still to confirm with a lawyer: whether checking Rex's sentences counts as text and data mining, and whether keeping the fragment permanently is "necessary".

Proposed checklist before a closed study enters:

1. Lawful access: the text comes from a legitimate route (the publisher's free version, the author's accepted manuscript, a purchased copy). Never shadow libraries.
2. Open license: if it has one, the fragment can be showable.
3. Without an open license, look for a mining reservation everywhere: Crossref license metadata, TDMRep, `robots.txt`, the site's terms of use, and the publisher's mining policy. Crossref metadata alone is not enough: silence there does not prove there is no reservation elsewhere.
4. With a reservation: out, unless there is written permission (publisher, or author if they kept the rights) or a mining license from the publisher.
5. Without a reservation anywhere: enters as check only. The user sees the reference, the location, and the link, never the text.
6. Record where the text came from, its license, where the reservation was checked, and the date. Check again periodically, since a publisher can add a reservation later.

Other routes to a closed study: ask its authors for the accepted manuscript and permission to quote (see N5 and N6), or ask the publisher.

## Still open

- Criteria for each evidence label (K5).
- Who extracts claims and assigns labels (K6).
- How confirmations and contradictions link claims across studies (K7).
- Legal opinion on check-only fragments (L5).
