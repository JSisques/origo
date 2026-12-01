# L1: Medical device and AI regulation

Research note for backlog item L1, written on 2026-11-29. It reads the official guidance; it is not legal advice. Confirm with a regulatory specialist before building any feature marked "likely in scope" below.

> **Update, 2026-12-01.** The first deliverable changed: it now includes Rex, a live AI assistant, instead of five reviewed answers. Rex falls in the "borderline" Q&A row below, and Article 50(1) applies. This note has not been redone for Rex yet; see backlog L1b.

## Answer

The first deliverable, as defined in [first-deliverable.md](../first-deliverable.md), most likely does not qualify as medical device software (MDSW) under the EU MDR, because it publishes general information that is not directed to individual patients. That status depends on how ORIGO describes its own purpose, and it changes as soon as ORIGO processes data about a specific person to inform their care.

Under the AI Act, published answers that pass the planned human review, with a person holding editorial responsibility, are exempt from the AI-generated text labelling obligation. A future chat interface would have to tell users they are talking to an AI system.

## Medical device regulation (MDR)

Source: [MDCG 2019-11 rev.1, June 2025](https://health.ec.europa.eu/system/files/2025-06/mdcg_2019_11_en.pdf), the Medical Device Coordination Group guidance on qualification and classification of software. It is not legally binding; only the Court of Justice of the EU gives binding interpretations.

| Point in the guidance | What it says | What it means for ORIGO |
|-----------------------|--------------|-------------------------|
| Intended purpose (section 2, section 3) | Qualification depends on the purpose the manufacturer states "on the label, in the instructions for use or in promotional or sales materials or statements" | The README, website copy, and any announcement are part of the intended purpose. Wording such as "helps you decide your child's treatment" could change the qualification |
| Decision step 4 (section 3, Figure 1) | Software is not for the benefit of individual patients when it is intended only to "provide generic diagnostic or treatment pathways (not directed to individual patients), scientific literature, medical atlases, models and templates" | The five general answers, with their sources, fit this description |
| Simple search (section 3.1) | Retrieval of records or information "does not qualify as MDSW (e.g. library functions)", but NLP search that contributes to a medical purpose may | A literature search is fine; a search that interprets a user's situation is not "simple search" |
| Risk is not the test (section 3.1) | "The risk of harm ... is not a criterion on whether the software qualifies as a medical device" | Being careful does not keep ORIGO out of scope; the intended purpose does |
| Laypersons (section 3.2, Note 4) | MDSW "may be intended to be used by healthcare professionals or laypersons" | Targeting families does not keep ORIGO out of scope either |
| Decision support (Annex I.b) | Tools that "combine general medical information databases and algorithms with patient-specific data" to give recommendations for individual patients are medical devices | This describes the later "cross the knowledge base with a person's dossier" idea |
| Changes (section 8) | Adding functionality or a module "may lead it to be qualified as MDSW" | Each new feature needs its own L1 check |
| Rule 11 (section 4.2.1) | MDSW that informs diagnosis or therapy is class IIa or higher; "all other software" is class I | If a future module qualifies, it is most likely class IIa, which requires a notified body |

### Features by expected status

| Feature (backlog) | Expected status | Why |
|-------------------|-----------------|-----|
| Five general answers with sources (P3) | Likely out of scope | General information and scientific literature, not directed to an individual |
| Literature and research tracking (K) | Likely out of scope | Scientific literature and simple search |
| Specialist and center directory (N) | Likely out of scope | Directory information, no processing of patient data |
| Q&A that answers general questions and refers individual ones (G7) | Borderline | Out of scope only while answers stay general; the referral rule is what keeps it there |
| Private dossier that only stores and displays a person's records (PD) | Likely out of scope | Storage and display only, comparable to the EHR examples in Annex I.c.1 |
| Report that crosses a person's dossier with the literature to list options for their case | Likely in scope | Patient-specific data combined with medical knowledge for an individual (Annex I.b) |
| Consultation document generated from a person's data | Depends on content | A summary of the person's own records is likely out; anything that interprets or recommends is likely in |

## AI Act

Sources: [Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) and the [Commission FAQ on Article 50](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act). Article 50 applies from 2 August 2026.

| Obligation | Applies to ORIGO when | Planned answer |
|------------|-----------------------|----------------|
| Label AI-generated text published to inform the public on matters of public interest (Art. 50(4)); public health is listed as such a matter | ORIGO publishes AI-written answers | Exempt if the text "has undergone a process of human review or editorial control" and "a natural or legal person holds editorial responsibility". The FAQ defines human review as examination "by one or more natural persons possessing relevant knowledge and professional judgement"; spell-checking or procedural checks do not count. Step 4 of the answer process ([first-deliverable.md](../first-deliverable.md)) must meet this bar, and someone must formally hold editorial responsibility |
| Inform people they are interacting with an AI system (Art. 50(1)) | ORIGO offers a chat or agent that users talk to | Out of the first deliverable; required when a chat exists |

Automated validation alone does not count as human review: the [Commission guidelines on Article 50](https://ai-act-service-desk.ec.europa.eu/sites/default/files/2026-07/guidelines_on_the_implementation_of_the_transparency_obligations_for_certain_ai_systems_under_article_50_of_the_ai_act_bzptwqhk0ikg1dtlddap41psfy_131215.pdf) (paragraph 135) exclude "automated review processes". This matches decision D9.

## Implications

1. Keep the first deliverable general. No feature in the first version takes data about a specific person as input.
2. Write ORIGO's intended purpose explicitly and keep every public text consistent with it: general, sourced information about TAR for families and professionals; not intended to diagnose, treat, or support decisions about an individual.
3. The human review step needs a reviewer with relevant medical knowledge, a record of each review, and a named person or entity holding editorial responsibility (backlog S1, S2, L6).
4. Before building the dossier cross-referencing report or any feature in the "likely in scope" row, get a qualification opinion from a regulatory specialist. If it qualifies, it is a separate, regulated module (MDCG 2019-11, section 7).
5. Medical disclaimers do not change the qualification on their own; the intended purpose and the features do.

## Not covered

- National rules on health information websites, if any apply in Spain.
- GDPR (backlog L2), which applies as soon as ORIGO processes personal data.
- Whether ORIGO counts as "placing on the market" while it is a free personal project; this note assumes the MDR tests apply.
