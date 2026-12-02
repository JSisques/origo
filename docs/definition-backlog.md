# Definition backlog

Everything ORIGO still has to define before and while building it. Each item is a question to answer, not a task to code. When an item is answered, check it, write the answer in one line, and link the document that holds the detail.

Decided items stay in the list so the history is visible.

## How to use this list

1. Pick the next item from [Order of work](#order-of-work), not from the top of the file.
2. Answer it in the relevant document (usually [vision.md](vision.md) or a new file in `docs/`).
3. Check the box here and add the one-line answer.

## Order of work

These items block most of the others. Answer them first, in this order:

1. P2: who the first audience is.
2. P3: what the first deliverable is.
3. P4: what is in and out of the first version.
4. L1: whether ORIGO falls under medical device regulation.
5. K1: which sources the first version reads.
6. A1: how the Turborepo monorepo is laid out.

## Already decided

- [x] Scope: TAR syndrome only. See [vision.md](vision.md), D1.
- [x] Golden rule: general questions answered with sources, individual decisions referred to a professional. See [vision.md](vision.md), D4.
- [x] Evidence labels: verified, inferred, experimental, unverified, refuted. See [README](../README.md#evidence-labels).
- [x] Data boundary: no real clinical or genetic data in the public repository. See [vision.md](vision.md), D7.
- [x] Licenses: Apache-2.0 for code, CC BY 4.0 for knowledge content. See [README](../README.md#license).
- [x] Repository: monorepo with pnpm and Turborepo, versioned with Release Please, dependencies updated by Renovate. Layout in [architecture.md](architecture.md) (A1).

## P. Product

- [ ] P1. Problem statement: what does a family or a person with TAR fail to find today, in one paragraph backed by the user research in U1?
- [x] P2. First audience: families with a recent TAR diagnosis. Technical content for researchers comes later. See [first-deliverable.md](first-deliverable.md).
- [x] P3. First deliverable: a platform with a plain-language landing page about TAR, a scientific articles section, and Rex, an AI assistant that answers from the literature and checks every sentence against its source fragment before sending. Replaced the five reviewed answers on 2026-12-01. See [first-deliverable.md](first-deliverable.md).
- [x] P4. Scope of the first version: landing page, articles section, Rex, and a public section of questions no study answers. Out for now: specialist directory, private dossier, consultation documents, family experience. See [first-deliverable.md](first-deliverable.md#scope).
- [x] P5. Success criteria: six months after launch, 10 families use ORIGO, 5 out of 10 Rex answers with content are rated helpful (initial hypothesis), 3 to 5 interviewed parents can explain TAR in their own words, and no reported error passed the fragment check. See [first-deliverable.md](first-deliverable.md#success-criteria).
- [ ] P6. Languages: Spanish, English, or both from the start? Who translates medical content? Decided so far: ORIGO is not limited to Spanish speakers.
- [ ] P7. Access model: fully public, accounts required, or both?
- [ ] P8. How ORIGO presents the golden rule in the interface, so a user understands why a question is referred.
- [ ] P9. Consultation document: which sections, for which specialist (hematology, orthopedics, genetics), and in what format (PDF, print, shareable link)?
- [ ] P10. Name, tagline, and how ORIGO describes itself to each audience.
- [ ] P11. Questions for later versions, kept out of the first five on purpose:
  - "Is there a cure?" (families). Needs a decision on treatment and clinical trial content; a trial registry entry is not published literature.
  - "What are the chances that a person with TAR has a child with TAR? Will every child have it?" (adults living with TAR, see U2).
- [ ] P12. Later idea: Rex writes the landing page instead of the team.
- [x] P13. Scientific articles section: for researchers. Each study page shows its claims, each with an evidence label and the later studies that confirm or contradict it, plus the public list of unanswered questions. See [first-deliverable.md](first-deliverable.md#scientific-articles-section).

## U. User research

- [ ] U1. Interview a parent who went through a TAR diagnosis: what they knew, what they searched for, what was missing.
- [ ] U2. Interview at least one adult living with TAR about their current needs.
- [ ] U3. Interview at least one professional (hematologist, orthopedic surgeon, or geneticist) about what document would actually help them.
- [ ] U4. Interview guide and consent: what is asked, how answers are stored, and whether quotes can be published.
- [ ] U5. Where to find interviewees: patient associations, communities, clinicians.

## K. Knowledge base

- [x] K1. Sources for the first version: source fragments come only from original studies found through PubMed and Europe PMC. Orphanet, OMIM, and ClinGen are maps to find key studies and are never cited. OpenAlex tracks later studies that cite the ones used (input for K8). ClinVar and ClinicalTrials.gov are out. See [first-deliverable.md](first-deliverable.md#sources).
- [ ] K1a. Proposal: also accept original studies from journals that PubMed and Europe PMC do not index, when they carry an open license that covers the article. Some TAR literature is only there. Sources in any language are accepted, not only English or Spanish. Still to decide: how such journals are found, and how the license of back issues is confirmed. First case: Miscione and Primono 1997 (see [first-deliverable.md](first-deliverable.md#studies-outside-pubmed)).
- [ ] K12. Family lived experience (later phase): a separate section, never mixed with literature or evidence labels, clearly marked as not scientific evidence. Needs consent, moderation, and anonymization first (PD and C blocks).
- [ ] K2. Terms of use of each source: what can be stored, cached, and redistributed. Decided so far: the first version only stores text from the PMC or Europe PMC open access subset with a license that allows reuse (CC BY or CC0; others one by one), retrieved through the allowed services. "Free full text" in PubMed is not enough. Still open: check-only fragments from closed studies (L5). See [knowledge-model.md](knowledge-model.md#rights-to-store-and-show-text).
- [ ] K3. What ORIGO stores per publication: metadata, abstract, own summary, extracted claims. Full text is never stored without a license that allows it. Decided so far: closed studies store metadata only, and each fragment records whether it is showable or check only.
- [x] K4. Unit of knowledge: two units. A fragment is a literal piece of a study's text with its location, used by Rex. A claim is what a study holds, with the study's context in its own fields (design, sample size, population), its supporting fragments, and its evidence label. Claims are immutable: every change creates a new version with date and reason. Each Rex answer records the fragments it used. See [knowledge-model.md](knowledge-model.md).
- [ ] K5. Criteria for each evidence label: what exactly makes a claim verified versus inferred. Decided so far: only a study's own findings support its claims. A background sentence that cites another study ("[1]") points to that study; if it is closed, the claim is a gap. See [first-deliverable.md](first-deliverable.md#coverage-with-open-access-studies).
- [ ] K6. Who assigns and reviews labels: a person, an agent, or both? Who has the final word?
- [ ] K7. Contradictions: how two sources that disagree are shown. Decided so far: on each claim, the later studies that confirm or contradict it, with links (P13). First real case: recurrence risk of 25% in Hall 1987 versus an empiric 20% in Greenhalgh 2002 (see [first-deliverable.md](first-deliverable.md#coverage-with-closed-studies)).
- [ ] K8. Update cadence: how often sources are checked for new publications, and how a refuted claim is handled.
- [ ] K9. Deduplication: how the same study from several sources is detected.
- [ ] K10. Knowledge areas and taxonomy: genetics, hematology, skeletal, research network, therapeutics. Final list and how topics are tagged.
- [ ] K11. Glossary: plain-language definitions of terms such as thrombocytopenia, megakaryocyte, RBM8A, 1q21.1.

## N. Research network and specialists

- [ ] N1. Inclusion criteria: what makes a specialist, center, or group appear in ORIGO (published work, clinical experience, both)?
- [ ] N2. Data about professionals: only public professional information, and how a person asks to be removed or corrected (GDPR).
- [ ] N3. Geographic coverage: Spain first, Europe, or worldwide?
- [ ] N4. Patient associations and communities to list and to contact.
- [ ] N5. First research groups to contact, for example the Penn State group working on Rbm8a models and the authors of the TAR iPSC study. What does ORIGO offer them?
- [ ] N6. Contact protocol: who writes, with what message, and what is promised.

## PD. Patient dossier and private data

- [ ] PD1. Dossier schema: blocks (genetics, hematology, anatomy, function, history) and their fields.
- [ ] PD2. Where private data is stored: local encrypted folder, private repository, or a managed service.
- [ ] PD3. How ORIGO reads private data without copying it into the public repository or logs.
- [ ] PD4. Encryption at rest and in transit, and who holds the keys.
- [ ] PD5. What leaves the dossier when an AI model is called: which provider sees which data, and under what terms.
- [ ] PD6. Export and deletion: how a person gets all their data and deletes it.
- [ ] PD7. Synthetic example case: what the public demo dossier looks like.
- [ ] PD8. Case zero: which data of the private example case are used, and for what.

## C. Community and cohort (later phase)

- [ ] C1. Does ORIGO ever collect data from other people? If yes, under what legal basis.
- [ ] C2. Informed consent model: what is consented, how it is withdrawn.
- [ ] C3. Anonymization and pseudonymization rules before any data is shared.
- [ ] C4. Ethics review: whether a research ethics committee is needed, and which one.
- [ ] C5. Who can access cohort data, and under what agreement.

## G. AI agents

- [ ] G1. Which agents exist in the first version (literature, genetics, hematology, skeletal, therapeutics, clinical, evidence reviewer, orchestrator)? Start with fewer.
- [ ] G2. Responsibilities and allowed sources of each agent.
- [ ] G3. Orchestration: OpenCode or Gentle AI, or a custom orchestrator inside the monorepo?
- [ ] G4. Model providers and models, and the criteria to choose them (quality, cost, data terms). Decided so far: the writer, which sees personal data, needs EU servers, no retention, a data processing agreement, and no training on user data; the checker sees no personal data and uses the best available quality. See [architecture.md](architecture.md#ai-models). Still open: concrete providers, models, and the embedding model.
- [ ] G5. Grounding rule: an agent cannot state a claim without a stored source fragment.
- [ ] G6. Cross-review: how the evidence reviewer checks other agents' output.
- [ ] G7. How the golden rule is enforced in agent answers (detect individual-decision questions and refer).
- [ ] G8. Evaluation: test questions with expected answers, and how regressions are detected.
- [ ] G9. Cost limits per query and per month. Decided so far: a permissive topic filter before retrieval, a rate limit, a generous daily limit per IP, an invisible human check, and a global monthly spending cap. See [first-deliverable.md](first-deliverable.md#limits-on-rex). Still open: exact numbers and what people see when the cap is reached.
- [ ] G10. Logging: what is logged, and that no private data ends up in logs.

## A. Architecture and stack

- [x] A1. Turborepo layout: apps `web`, `api`, and `worker`; packages `contract` (shared claim definition, no AI dependencies) and `grounding` (fragment check, used by `api` and `worker`). See [architecture.md](architecture.md).
- [x] A2. Package manager and Node version: pnpm 10.34.6 or later, Node 24 or later (`.nvmrc`).
- [x] A3. Backend framework and API style: NestJS with DDD and CQRS for `api` and `worker`, on the founder's libraries `ddd-kit` and `nestjs-kit`. REST versioned in the URL (`/v1`), with Zod schemas in `contract` and Swagger generated from them. The `web` build reads study data through `api`. Rex sends progress events, then the whole answer. See [architecture.md](architecture.md#frameworks) and [API](architecture.md#api).
- [x] A4. Frontend framework: Astro with static output, and a React island for the Rex chat. A Next.js server would duplicate `api`, and the site is mostly content. See [architecture.md](architecture.md#frameworks).
- [x] A5. Database and search: one PostgreSQL database with pgvector and full-text search, used for hybrid search (by meaning and by exact term). No separate vector database. See [architecture.md](architecture.md#database-and-search).
- [ ] A6. Storage for source documents and metadata.
- [ ] A7. Ingestion workers: queue, scheduling, and retries.
- [ ] A8. Hosting and environments (local, staging, production), and their cost.
- [ ] A9. Authentication, if accounts exist (P7).
- [ ] A10. Where the `knowledge/` content lives: files in the repository, the database, or both.
- [x] A11. Data access in `api` and `worker`: Drizzle, with explicit mapping between aggregates and database records, so the ORM never touches the domain. See [architecture.md](architecture.md#data-access).

## E. Engineering practices

- [x] E1. CI checks: `code` (format check, then lint, typecheck, test, and build of affected workspaces) and `commits` (commitlint over pull request commits). Both are required on `main`. See `.github/workflows/ci.yml`.
- [ ] E2. Testing strategy per layer.
- [ ] E3. Lint and format tools. Prettier is in place, with Husky hooks for commitlint, lint-staged, and `pnpm test:changed`; ESLint, TypeScript, and the test runner come with the first app. ESLint uses `@jsisques/eslint-config`, finished before the first app (see [architecture.md](architecture.md#shared-libraries)); it still needs Astro support.
- [ ] E4. Check that blocks clinical or genomic files from being committed, beyond `.gitignore`.
- [ ] E5. Secrets management.
- [x] E6. Versioning and releases: Release Please, one version for the whole monorepo, starting at 0.1.0. See `release-please-config.json`.
- [x] E7. Dependency update policy: Renovate with pinned versions, weekly on Monday, automerge for non-major updates outside 0.x. See `renovate.json`.
- [ ] E8. CONTRIBUTING guide and code of conduct.
- [ ] E9. Issue and PR templates.

## L. Legal and compliance

- [x] L1. Medical device regulation: the first deliverable most likely does not qualify as medical device software, because it gives general information not directed to individual patients. Features that combine a person's data with medical knowledge to inform their care likely do, and need a specialist opinion before they are built. Under the AI Act, reviewed answers with a person holding editorial responsibility need no AI label; a chat interface must say it is an AI. See [research/l1-regulation.md](research/l1-regulation.md).
- [ ] L1b. Re-check L1 for Rex: a Q&A assistant is "borderline" under the MDR (out of scope only while answers stay general), and Article 50(1) of the AI Act requires telling users they talk to an AI. Rex's answers have no human review, so the Article 50(4) exemption does not cover them; still open whether answers to one user count as text published to inform the public.
- [x] L1a. Intended purpose statement: general, sourced information about TAR; not for decisions about the diagnosis or treatment of a specific person. See [intended-purpose.md](intended-purpose.md).
- [ ] L2. GDPR: legal basis, data controller, records of processing, and whether a data protection impact assessment is needed.
- [ ] L3. Privacy policy and terms of use.
- [ ] L4. Medical disclaimer wording and where it appears.
- [ ] L5. Copyright of cited content (see K2 and K3). Needs a legal opinion before closed studies enter: whether storing check-only fragments falls under the text and data mining exception (Article 4 of Directive (EU) 2019/790), and whether keeping them permanently counts as "necessary". See [knowledge-model.md](knowledge-model.md#later-phase-check-only-fragments).
- [ ] L6. Legal entity: personal project, association, or foundation? Affects contracts, funding, and liability.

## S. Scientific governance

- [ ] S1. Scientific advisors: who reviews content, and how they are recruited. For the first version, one reviewer with a medical background for the landing page and other static content; still to confirm who.
- [ ] S2. Review process for content before it is published.
- [ ] S3. Corrections policy: how users report errors and how fixes are shown.
- [ ] S4. Conflict of interest policy.
- [ ] S5. Methodology document: how ORIGO researches, so others can audit it.

## B. Brand and communication

- [ ] B1. Logo and visual identity. The mascot is Rex, a T-Rex; check with families (U1) whether a short-armed mascot feels warm or hurtful for a condition that affects the arms.
- [ ] B2. Domain.
- [ ] B3. Tone of voice for families versus professionals.
- [ ] B4. Communication channels and launch plan.

## F. Sustainability

- [ ] F1. Running costs estimate.
- [ ] F2. Funding: self-funded, donations, grants, or partnerships.
- [ ] F3. Long-term maintenance: what happens if the founder stops working on it.

## R. Roadmap

- [ ] R1. Phases and their exit criteria (the earlier proposal: knowledge base, dossier, agents, discovery, open platform).
- [ ] R2. First milestone date, if any.
