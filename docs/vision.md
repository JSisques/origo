# ORIGO vision

ORIGO is a platform focused only on TAR syndrome. It centralizes the knowledge base and the published literature on TAR to bring clarity. People can ask about their own case: ORIGO answers in general terms, grounded in the literature, and refers concrete cases to professionals. It can also generate documents to bring to professionals, so people do not have to explain highly technical matters themselves.

Features that use one person's data to inform decisions about that person (case questions answered from their data, documents built from their dossier) are long-term ideas. They are outside the current [intended purpose](intended-purpose.md) and need a regulatory opinion first.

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
| D8 | The first version serves families with a recent diagnosis, in plain language | Existing references (for example Orphanet) are written for clinicians; families find them but cannot understand them |
| D9 | Every plain-language sentence is checked against its source fragment. Static content (the landing page) is also reviewed by a person with a medical background; Rex's live answers are checked automatically before sending, since no person can review them first | A model validating another model can share its blind spots; the source fragment is the reference. Changed on 2026-12-01, when the first version became a live assistant (D12) |
| D10 | The first version answers only from published literature, retrieved through a RAG; with no source fragment, it says so instead of answering | A RAG that cannot say "no information" fills the gap with invented answers; in a rare disease, gaps are common and are themselves useful to researchers |
| D11 | Experience shared by families comes in a later phase, in a separate section that is never mixed with scientific evidence | What worked for one child is not evidence; collecting it needs consent, moderation, and anonymization |
| D12 | The first version is a platform with Rex, an AI assistant that answers from the literature; if a sentence fails the fragment check, Rex does not send the answer and refers to the care team | Retrieval picks what Rex reads but does not control what it writes; an honest "no reliable information" helps more than a generic error |
| D13 | Questions Rex cannot answer are split into retrieval failures (fixed by improving search) and gaps in science (published as open questions for researchers) | Training Rex to answer a gap would invent the answer; the gaps themselves are what ORIGO can offer researchers |
| D14 | The original question is never stored; only a generalized version without names, ages, lab values, or dates | In a rare disease, removing the name does not anonymize; storing the original would mean storing health data about identifiable children |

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
- [x] Choose the first deliverable: a platform with a plain-language landing page, a scientific articles section, and Rex, an AI assistant grounded in the literature. See [first-deliverable.md](first-deliverable.md).
- [x] Choose a license for code and for knowledge content: Apache-2.0 for code, CC BY 4.0 for knowledge content.
- [ ] Define where private case data is stored and how ORIGO reads it.

## Out of scope

- Medical advice or treatment recommendations for a specific person.
- Self-experimentation or protocols outside clinical supervision.
- Publishing identifiable health data.
