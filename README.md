# ORIGO

[![CI](https://github.com/JSisques/origo/actions/workflows/ci.yml/badge.svg)](https://github.com/JSisques/origo/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/JSisques/origo)](LICENSE)

**Research beyond rarity.**

ORIGO is an open research platform dedicated exclusively to TAR syndrome (thrombocytopenia with absent radius), for families, people living with TAR, and the professionals who care for them.

It gathers the published knowledge and literature on TAR in one place to bring clarity. The name comes from *origo*, Latin for "origin": going back to the origin of the disease to understand it and find new therapeutic possibilities.

> Status: project definition. There is no code to install or run yet.

## What ORIGO does

| Capability | What the user gets |
|------------|--------------------|
| Understand the disease | Explanations of TAR genetics, hematology, and skeletal development, each claim linked to its source |
| Follow the research | Ongoing studies, new publications, and open questions on TAR and RBM8A |
| Explore possible treatments | What the literature reports about therapies, surgery, and experimental approaches, with its level of evidence |
| Find the right people | Specialists, centers, and research groups with published experience in TAR |
| Prepare for the consultation | General explanations and questions a person can bring to a professional, so they do not have to explain highly technical matters themselves |

## The golden rule

**General questions get answers backed by literature. Individual decisions go to a professional.**

| ORIGO answers, with sources | ORIGO refers to a professional |
|-----------------------------|--------------------------------|
| What do studies say about bone formation in TAR? | Does my child need a platelet transfusion? |
| Are there documented methods to lengthen the forearm? | Should my child have this surgery? |
| How do platelet counts evolve with age, according to the literature? | Is this result normal for me? |

ORIGO never gives medical advice and never recommends a treatment for a specific person.

## Evidence labels

Every claim carries one label:

| Label | Meaning |
|-------|---------|
| Verified | Backed by a primary source |
| Inferred | Reasonable hypothesis derived from published results |
| Experimental | Proposal that still needs validation |
| Unverified | Pending review against sources |
| Refuted | Contradicted by later evidence |

## Data boundary

| Public, in this repository | Never in this repository |
|----------------------------|--------------------------|
| Code and methodology | Real clinical or genetic data of any person |
| Knowledge base built from public sources, with citations | Reports, lab results, imaging, sequencing files |
| Patient dossier schema (fields only, no values) | Anything that links an identity to health data |
| Synthetic example data | |

Health and genetic data are special-category data under the GDPR. Private case data lives in separate storage that its owner controls, and `.gitignore` blocks the `private/` and `data/private/` folders plus common genomic and imaging formats (`.vcf`, `.bam`, `.cram`, `.fastq`, `.dcm`).

## Documentation

- [Project vision](docs/vision.md): decisions taken so far, knowledge areas, open questions, and what is out of scope.
- [First deliverable](docs/first-deliverable.md): the five family questions the first version answers, how each answer is produced, and what is out of scope.
- [Intended purpose](docs/intended-purpose.md): what ORIGO is and is not for, with the line between general information and decisions about a person.
- [L1 regulation research](docs/research/l1-regulation.md): whether ORIGO falls under the EU medical device rules and the AI Act, feature by feature.
- [Definition backlog](docs/definition-backlog.md): every product, data, AI, architecture, legal, and governance question still to answer, and the order to answer them.

## Contributing

Requirements: Node 24 or later (see `.nvmrc`) and pnpm 10.34.6 or later.

```bash
pnpm install
pnpm format:check
```

`pnpm install` also installs the Git hooks:

| Hook | Runs |
|------|------|
| `commit-msg` | commitlint with the Conventional Commits config |
| `pre-commit` | lint-staged (Prettier on staged files) |
| `pre-push` | `pnpm test:changed` (build and test of affected workspaces) |

Commits follow [Conventional Commits](https://www.conventionalcommits.org/). Pull requests are squash-merged and their branches are deleted after merge. Release Please opens a release pull request from the commits on `main`, with one version for the whole monorepo. Renovate keeps dependencies up to date.

## License

| Part | License |
|------|---------|
| Code | [Apache-2.0](LICENSE) |
| Knowledge content in `knowledge/` | [CC BY 4.0](knowledge/LICENSE) |

The CC BY 4.0 license covers only content that ORIGO writes: summaries, evidence classification, and structure. Cited publications keep their own copyright and license; ORIGO stores citations and metadata, not their full text.

## Intended purpose

ORIGO provides general information about TAR syndrome, in plain language and based on scientific literature with its sources, for families, people living with TAR, and professionals. It does not replace a doctor and must not be used to make decisions about the diagnosis or treatment of a specific person. Questions about an individual case are referred to a professional. See [docs/intended-purpose.md](docs/intended-purpose.md).
