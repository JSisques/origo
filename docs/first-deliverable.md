# First deliverable

A web platform that centralizes the published information on TAR syndrome: a landing page that explains TAR in plain language, a section with the scientific literature, and Rex, an AI assistant that answers questions from that literature at the level of the person asking.

This replaces the earlier definition (five fixed answers, each reviewed by a professional before publishing), changed on 2026-12-01. The five questions are kept below as examples of what families ask.

## Audience

Families with a recent TAR diagnosis, prenatal or at birth, come first. Existing references such as Orphanet are written for clinicians ("hypomegakaryocytic thrombocytopenia", "complex autosomal recessive inheritance"): families find them but cannot understand them. Rex adapts its answers to whoever asks, so a researcher can ask technical questions too.

## Pieces

| Piece | What it is | Who writes it |
|-------|------------|---------------|
| Landing page | A general explanation of what TAR is, for people with no medical background | The ORIGO team, once; reviewed and static |
| Scientific articles | A section with the literature on TAR | To be defined |
| Rex | An AI assistant (mascot: a T-Rex) that "translates" the literature into the language of the person asking | Generated for each question, from source fragments |
| Open questions | Real questions people ask about TAR that no published study answers | Generalized automatically from Rex's unanswered questions |

## Who Rex talks to

Rex is available across the whole site, not only on one page. For families it translates the literature into plain language; for researchers it also helps find articles faster.

| Situation | What Rex does |
|-----------|---------------|
| Start of a chat | Asks whether the person has medical knowledge |
| Rex does not know the level (the person skips the question or the answer is unclear) | Answers in plain language |
| The person says they do not understand | Switches to plain language, and either summarizes the last messages simply or asks what was unclear |

Plain language is the default because the two possible errors are not equal. A hematologist who gets a plain answer can ask for more detail; a parent who gets a technical answer does not understand it and may misread something about their child.

## How Rex answers

1. Retrieve the source fragments that answer the question (RAG). Sources are published literature only (see [Sources](#sources)).
2. Write the answer. Every sentence links to the fragment it comes from.
3. Before sending, check each sentence against its fragment automatically: it must not state anything the fragment does not support. Retrieval does not prevent this error: given "in our series of 34 patients, the risk decreased after the first year", a model can still write "most children with TAR outgrow the bleeding risk after their first year".
4. If a sentence fails the check, or no fragment answers the question, Rex does not send the answer. It says instead: "I found no published information that answers this reliably. It is a good question for your child's hematologist."
5. Questions about a specific person are always referred to a professional (see [intended-purpose.md](intended-purpose.md)).
6. Rex tells users it is an AI, and asks them not to include names or details that identify anyone.

## Unanswered questions

Every time Rex gives the fallback answer of step 4, the question is reviewed for one of two causes:

| Cause | Example | What happens |
|-------|---------|--------------|
| The study exists, but retrieval missed it | The parent wrote "IV" and the article says "venous access" | Improve retrieval (synonyms, family-to-scientific language). Rex still invents nothing: the fragment already existed |
| No published study answers it | "Can children with TAR play contact sports?" | The question joins the public Open questions section, as ideas for researchers (backlog N5) |

## Privacy of questions

A parent does not write "Can babies with TAR go to daycare?". They write "My daughter Lucía is 3 months old, has TAR and 20,000 platelets, can she go to daycare?". That is health data about an identifiable child.

- The original question is never stored. It is rewritten into a general question at the moment it is asked, and only the general version is kept: "Can babies with TAR and low platelets go to daycare?"
- Removing the name is not enough. In a rare disease, age, condition, lab values, and a date can identify one child, so the general version drops all of them unless the question needs them in general form ("low platelets", not "20,000").
- The original question still reaches the AI model provider to be answered. Choosing that provider needs a data processing agreement, no training on user data, and a known retention period and location (backlog G4, PD5, L2).

## The five questions

Kept from the earlier definition as examples of what a family asks after a diagnosis. Still to check with a parent (backlog U1).

| # | Question | Golden rule note |
|---|----------|------------------|
| Q1 | What is TAR, and why did it happen to my child? | General: genetics and inheritance as described in the literature |
| Q2 | Will my child be able to live a normal life? | General: long-term outcomes reported in the literature |
| Q3 | Is there anything special to do in daily life? | General care and warning signs; what one baby needs is decided by their hematologist |
| Q4 | Could another child of mine be born with TAR? | General recurrence information; the family's own risk is a question for genetic counseling |
| Q5 | Where will they draw blood or place an IV, with arms that are different? | General: what the literature reports about venous access in TAR; the procedure for one child is decided by the care team |

## Sources

Sources are chosen by what family questions need and what the golden rule allows, not by their general quality.

| Source | Role in the first version | Why |
|--------|---------------------------|-----|
| PubMed, Europe PMC | The only source of fragments: original studies | Each sentence must trace back to what a study actually reports |
| Orphanet, OMIM, ClinGen | Maps to find key studies; never cited | Expert summaries generalize: "in our series of 34 patients" can become "most children" |
| OpenAlex | Tracks later studies that cite the ones used | Shows when a claim is confirmed or contradicted (backlog K8) |
| ClinVar | Out | Interpreting one person's variant is an individual question, referred to genetic counseling |
| ClinicalTrials.gov | Out | "Is there a cure?" is left for a later version, and a trial registry entry is not published literature |

## Scope

| In | Out for now |
|----|-------------|
| Landing page, written and reviewed by the team | Landing page written by Rex (idea for later) |
| Scientific articles section (to be defined) | Specialist and center directory |
| Rex, with sources and evidence labels for each sentence | Experience shared by other families (backlog K12) |
| Public Open questions section | Private patient dossier |
| | Consultation documents for professionals |
| | Answers about a specific person (always referred to a professional) |

## Open

- What the scientific articles section shows and how it is organized.
- Whether a T-Rex, with its short arms, works as a mascot for a condition that affects the arms: check with families (backlog U1).
- Regulatory status of Rex: a Q&A assistant is borderline under the MDR, and the AI Act requires telling users they talk to an AI (backlog L1b).
- Who reviews the landing page (backlog S1).
- Languages: Spanish, English, or both (backlog P6).
