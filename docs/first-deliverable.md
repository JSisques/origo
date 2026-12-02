# First deliverable

A web platform that centralizes the published information on TAR syndrome: a landing page that explains TAR in plain language, a section with the scientific literature, and Rex, an AI assistant that answers questions from that literature at the level of the person asking.

This replaces the earlier definition (five fixed answers, each reviewed by a professional before publishing), changed on 2026-12-01. The five questions are kept below as examples of what families ask.

## Audience

Families with a recent TAR diagnosis, prenatal or at birth, come first. Existing references such as Orphanet are written for clinicians ("hypomegakaryocytic thrombocytopenia", "complex autosomal recessive inheritance"): families find them but cannot understand them. Rex adapts its answers to whoever asks, so a researcher can ask technical questions too.

## Pieces

| Piece | What it is | Who writes it |
|-------|------------|---------------|
| Landing page | A general explanation of what TAR is, for people with no medical background | The ORIGO team, once; reviewed and static |
| Scientific articles | A section for researchers: the claims in each study, with their evidence labels and the later studies that confirm or contradict them | Built from the literature; who extracts and labels claims is open (backlog K6) |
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

## Limits on Rex

Rex only talks about TAR, and nobody can use it without limit. Off-topic questions are already safe: semantic search always returns the closest fragments, even unrelated ones, but the fragment check stops any answer they do not support. The problem is cost: a request for a potato recipe still spends an embedding, the writer, and the checker to end in "I don't know".

| Layer | What it does | Reason |
|-------|--------------|--------|
| Topic filter, before retrieval | A cheap check decides whether the question is about TAR. When in doubt, it lets the question through | Saves model calls on off-topic questions. It judges what the question is about, not its words: "Give me a potato recipe" is blocked, "Can my baby with TAR eat potatoes?" is not. Blocking a parent is worse than spending a few cents |
| Rate limit | A few questions per minute | A person reads and thinks between questions; a script sends many per second |
| Daily limit per IP | Generous, in the order of 100 to 200 questions | Families in the same hospital share one IP, and a TAR diagnosis usually happens in a hospital. A script asking once a minute reaches 1,440 a day |
| Human check | An invisible check when the chat opens (for example Cloudflare Turnstile) | Stops scripts before they ask |
| Global spending cap | A monthly budget; when it runs out, Rex stops | The last barrier if a script rotates IPs: it can cost the month's budget, never more (backlog G9) |

Still open: exact numbers, and what people see when the global cap is reached.

## Scientific articles section

For researchers; families go to Rex. A researcher already has PubMed, which lists the same articles, so listing them adds nothing. What ORIGO adds is what it extracts from them.

A PubMed record shows title, authors, journal, date, abstract, a full-text link, and similar articles. It does not show which later studies confirm or contradict a study, which claims the study makes, or how reliable each claim is.

Each study page in ORIGO shows:

- Basic data and a link to PubMed.
- The claims the study makes, each with its evidence label.
- For each claim, the later studies that confirm or contradict it, with links.

Labels go on claims, not on whole studies (decision D5). In a hypothetical example, a study from 1988 says both "the bleeding risk decreases after the first year" and "most patients need wrist surgery"; if a 2015 study confirms the first and contradicts the second, a single label for the 1988 study would be "half right" and would tell the researcher nothing.

The section serves two moments:

| Researcher | What helps |
|------------|------------|
| Starting to study TAR | Which claims are confirmed and which are contradicted, kept up to date through OpenAlex |
| Choosing what to study | The public list of questions no study answers (see [Unanswered questions](#unanswered-questions)) |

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
- The original question still reaches the AI model provider that writes the answer. That provider needs EU servers, no retention, a data processing agreement, and no training on user data (see [architecture.md](architecture.md#ai-models), backlog G4, PD5, L2).
- Rex's answers never contain personal data. A filter enforces it before the answer goes to the checking model, which may use a different provider.

## Success criteria

A working system (the chat answers, the site is up, documents are stored correctly) is necessary but is not success. If no family used ORIGO in six months, it would work and still have failed. Success is measured on families, six months after launch:

| Signal | Target | How it is measured |
|--------|--------|--------------------|
| Families using ORIGO | 10 | Count of families, and where they came from (associations, hospitals) |
| "Did this help you?" | 5 out of 10 answers with content get "Yes". Initial hypothesis, revised with the first real data | Yes and No buttons under each Rex answer. Only the vote is stored, not the question or any personal data (decision D14). "No reliable information" answers are measured apart, since few "Yes" votes there is expected |
| Understanding | 3 to 5 parents who used ORIGO can explain in their own words what TAR is | Interviews (backlog U1). The slowest signal and the only one that measures understanding: a "Yes" button can be clicked out of politeness |
| Safety | No reported error that passed the fragment check | Error reports (backlog S3) |

## The five questions

Kept from the earlier definition as examples of what a family asks after a diagnosis. Still to check with a parent (backlog U1).

| # | Question | Golden rule note |
|---|----------|------------------|
| Q1 | What is TAR, and why did it happen to my child? | General: genetics and inheritance as described in the literature |
| Q2 | Will my child be able to live a normal life? | General: long-term outcomes reported in the literature |
| Q3 | Is there anything special to do in daily life? | General care and warning signs; what one baby needs is decided by their hematologist |
| Q4 | Could another child of mine be born with TAR? | General recurrence information; the family's own risk is a question for genetic counseling |
| Q5 | Where will they draw blood or place an IV, with arms that are different? | General: what the literature reports about venous access in TAR; the procedure for one child is decided by the care team |

### Coverage with open access studies

Checked on 2026-12-02 against the 20 open access studies with TAR in the title (Europe PMC), by keyword search over the full text and reading the matching sentences. It is an approximation, not a clinical review.

| Question | Coverage | What the open studies hold |
|----------|----------|----------------------------|
| Q1 | Covered | Own findings: compound inheritance explains 53 of 55 cases (PMC3428915, license not declared, to review one by one), plus family and case studies under CC BY (PMC9455669, PMC4635577, PMC3849061) |
| Q2 | Gap | Only background sentences citing older closed studies ("survivors usually have a normal life expectancy [1]", PMC13045293). Own findings are single adult case reports |
| Q3 | Gap | Only background sentences: platelet counts improving by one to two years of age, cow's milk allergy. Their figures disagree: 47% (PMC9885679) versus about 20% (PMC6913155) |
| Q4 | Partial | The inheritance mechanism is covered; no study gives its own recurrence figure. The family's own risk is referred to genetic counseling anyway |
| Q5 | Gap | One case mentions that central lines were placed (PMC4381885); nothing on venous access in general |

With open access studies only, the first version explains what TAR is and its genetics, but not what worries a family most: bleeding, daily care, and outlook. The gaps show which closed studies to pursue first, through their authors or after the legal opinion (backlog L5).

Most answer-like sentences in open studies are background statements in the introduction or discussion that cite older closed studies. They are not the study's own findings and cannot support its claims (backlog K5).

### Coverage with closed studies

Closed studies are not in the first version (see [knowledge-model.md](knowledge-model.md#rights-to-store-and-show-text)), but they show which gaps a later phase could close. Read by hand on 2026-12-02; the PDFs are kept locally in `literature/`, which git ignores.

Greenhalgh et al. 2002, J Med Genet, PMID 12471199: an original study of 34 patients, free to read in PMC but not in the open access subset.

| Question | Coverage | Own findings |
|----------|----------|--------------|
| Q2 | Partial | 2 of 34 died prematurely, both in infancy (complex heart disease as a newborn, intracerebral haemorrhage at 3 months). Learning difficulties in 1 case, with atypical features. Limb length correlated inversely with independence in daily activities. Only 3 adults, so no data on life expectancy |
| Q3 | Covered | Platelet count at birth 7 to 92 × 10⁹/L, 50 or below in 14 of 17 (82%), fluctuating over time. Cow's milk intolerance in 47%, replaced by soy or goat's milk; 30% had gastroenteritis needing intravenous fluids, which can precipitate thrombocytopenia. Both improved with age |
| Q4 | Covered | Empiric recurrence risk of 4 in 20 siblings (20%). The authors warn it is uncertain, because many families had no more children |
| Q5 | Gap | Only a figure caption mentions a central venous access line in one child |

Hall 1987 (J Med Genet, PMID 3560171) is a review, so it is a map, not a source (backlog K1). Its prognosis ("a normal life span after the first two years of life") rests on Hall et al. 1969 and expert experience. For Q2, the next studies to obtain are Hall et al. 1969 (Medicine, PMID 4951233, 40 cases) and Hedberg and Lipton 1988 (Am J Pediatr Hematol Oncol, 100 cases). Q5 has no study with its own data: it goes to the open questions section and to the interview with a professional (backlog U3).

### Studies outside PubMed

Some TAR literature is in journals that PubMed and Europe PMC do not index. They are out of the first version until backlog K1a is decided. Sources in any language are accepted, not only English or Spanish.

Miscione and Primono 1997, "Síndrome TAR con tetrafocomelia", Revista Española de Cirugía Osteoarticular 32: 28-31. Source: <https://revistaespcirugiaosteoarticular.com/article/495>. The website shows 2008, the date it was put online; the PDF says 1997.

| Aspect | Finding |
|--------|---------|
| Design | 7 children with TAR and tetraphocomelia at the Garrahan Hospital, Buenos Aires. A severe subgroup: the article puts tetraphocomelia at about 5% of TAR cases |
| License | The journal declares CC BY 4.0 for the whole site, with no statement on the article itself. CC BY 4.0 dates from 2013, so applying it to a 1997 article has to be confirmed with the journal |
| Q2 | Normal intelligence listed among the common signs. Leg realignment surgery after age 2, with platelet transfusion before, during, and after the operation |
| Q3 | Thrombocytopenia from birth that decreases with age. Nosebleeds and post-traumatic bruising common in the first years; strict protection from injury in early childhood |
| Q5 | Nothing |
| Limits | No figures or follow-up, own observations mixed with citations, and one error: it calls Holt-Oram syndrome autosomal recessive (it is dominant). Its claims apply only to the tetraphocomelia subgroup |

## Sources

Sources are chosen by what family questions need and what the golden rule allows, not by their general quality.

| Source | Role in the first version | Why |
|--------|---------------------------|-----|
| PubMed, Europe PMC | The only source of fragments: original studies | Each sentence must trace back to what a study actually reports |
| Orphanet, OMIM, ClinGen | Maps to find key studies; never cited | Expert summaries generalize: "in our series of 34 patients" can become "most children" |
| OpenAlex | Tracks later studies that cite the ones used | Shows when a claim is confirmed or contradicted (backlog K8) |
| ClinVar | Out | Interpreting one person's variant is an individual question, referred to genetic counseling |
| ClinicalTrials.gov | Out | "Is there a cure?" is left for a later version, and a trial registry entry is not published literature |

Fragments in the first version come only from studies in the open access subset with a license that allows reuse. Closed studies enter with metadata only and are never summarized. See [knowledge-model.md](knowledge-model.md#rights-to-store-and-show-text).

## Scope

| In | Out for now |
|----|-------------|
| Landing page, written and reviewed by the team | Landing page written by Rex (idea for later) |
| Scientific articles section, with claims and their confirmations or contradictions | Specialist and center directory |
| Rex, with sources and evidence labels for each sentence | Experience shared by other families (backlog K12) |
| Public Open questions section | Private patient dossier |
| | Consultation documents for professionals |
| | Answers about a specific person (always referred to a professional) |

## Open

- Whether a T-Rex, with its short arms, works as a mascot for a condition that affects the arms: check with families (backlog U1).
- Regulatory status of Rex: a Q&A assistant is borderline under the MDR, and the AI Act requires telling users they talk to an AI (backlog L1b).
- Who reviews the landing page (backlog S1).
- Languages: Spanish, English, or both (backlog P6).
