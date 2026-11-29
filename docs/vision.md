# ORIGO vision

ORIGO is a platform focused only on TAR syndrome. It centralizes the knowledge base and the published literature on TAR to bring clarity. People can ask about their own case: ORIGO answers in general terms, grounded in the literature, and refers concrete cases to professionals. It can also generate documents to bring to professionals, so people do not have to explain highly technical matters themselves.

## Decisions

| # | Decision | Reason |
|---|----------|--------|
| D1 | Scope is TAR syndrome only | Rare-disease knowledge is scattered; depth beats breadth |
| D2 | Primary beneficiaries are families and people living with TAR | The goal is to help others, not to solve a single case |
| D3 | Technical outputs target the professional who decides | Same model as Polaris: the platform prepares work, the professional decides |
| D4 | General questions are answered with sources; individual decisions are referred | ORIGO must never take the place of a doctor |
| D5 | Every claim carries an evidence label | Prevents confident but unsupported answers |
| D6 | One private example case validates the system ("case zero") | Proves the dossier flow end to end without exposing it |
| D7 | Private case data never enters this public repository | Health and genetic data are GDPR special-category data; public commits are practically impossible to erase |

## Inspiration

ORIGO follows the approach of Polaris, a patient-led research system that organizes information about one disease, analyzes its biology, tracks literature, finds specialists and therapeutic opportunities, and prepares work so professionals can make better-informed decisions. ORIGO applies that approach to a genetic developmental condition across the whole lifespan, not only childhood.

## Two pieces

1. **Open knowledge on TAR.** Public, citable, built only from public sources (for example PubMed, Europe PMC, Orphanet, OMIM, ClinVar, ClinicalTrials.gov). A researcher can use it without seeing any personal data.
2. **Private case dossier.** Structured clinical and genetic record owned by the person. Crossing it with the open knowledge produces a technical report on which documented options may apply to that case, with their evidence and their gaps, for a specialist to review.

## Knowledge areas

- Genetics: 1q21.1 deletion, RBM8A variants, expression mechanisms.
- Hematology: megakaryocytes, platelet production, evolution with age.
- Skeletal: radius, ulna, wrist, elbow, thumbs, musculature; reconstruction and lengthening.
- Research network: groups, centers, and active studies.
- Therapeutics: targets, compounds, and experimental approaches, labeled by evidence.

## Open questions

The full list lives in [definition-backlog.md](definition-backlog.md). The ones below came out of the first definition session.

- [ ] Interview a parent who went through a TAR diagnosis: what they knew, what they searched for, and what was missing.
- [ ] Choose the first deliverable: knowledge base, specialist directory, or consultation document.
- [x] Choose a license for code and for knowledge content: Apache-2.0 for code, CC BY 4.0 for knowledge content.
- [ ] Define where private case data is stored and how ORIGO reads it.

## Out of scope

- Medical advice or treatment recommendations for a specific person.
- Self-experimentation or protocols outside clinical supervision.
- Publishing identifiable health data.
