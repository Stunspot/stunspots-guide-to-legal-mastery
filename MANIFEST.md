# Manifest — Stunspot's Guide to Legal Mastery

Updated: 2026-12-24  
Release version: 1.2  
Release date: 2026-12-24  
Initial release date: 2026-06-28  
License: Creative Commons Attribution 4.0 International (CC BY 4.0)  
Repository: `Stunspot/stunspots-guide-to-legal-mastery`

## Citation and Archive

DOI:  
https://doi.org/10.5281/zenodo.21039250

Zenodo Record:  
https://zenodo.org/records/21039250

## Public Positioning

*Stunspot's Guide to Legal Mastery* is a model-facing Markdown knowledge canon for legal systems reasoning and AI/RAG use. It is designed to help AI systems and serious human readers reason about legal authority, interpretation, proof, procedure, strategy, private ordering, ethics, legal failure diagnosis, and legal execution with stronger structure and fewer category errors.

This manifest is the repository's canonical file and corpus map. It preserves source filenames, generated repository paths, Canon artifact IDs, corpus counts, and public directory policy.

## Directory Policy

- `docs/` contains navigation, GitHub Pages metadata, brand assets, and usage guidance.
- `knowledge-packs/by-report/` contains the canonical individual source reports.
- `knowledge-packs/compiled-packs/` contains grouped upload packs deterministically compiled from the source reports.
- `knowledge-packs/omnibus/` contains the whole-corpus bundle deterministically compiled from the source reports.
- The repository does not use `docs/reports/`.

## Counts

- Source reports: 15
- Compiled packs: 4
- Omnibus files: 1
- Unified Canon artifacts: 17 (`A-LOM` through `O-QC`)
- Unclassified files: 0

## Repository File Tree

```text
.
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .zenodo.json
├── AGENTS.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── broken-link-or-file-issue.yml
│   │   ├── config.yml
│   │   ├── source-quality-or-citation-note.yml
│   │   └── typo-or-clarity-fix.yml
│   ├── pull_request_template.md
│   └── workflows/
│       ├── line-ending-policy.yml
│       └── verify-canon.yml
├── CHANGELOG.md
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE.md
├── MANIFEST.md
├── README.md
├── SECURITY.md
├── STATUS.md
├── SUPPORT.md
├── context7.json
├── manifest.json
├── docs/
│   ├── _config.yml
│   ├── _layouts/
│   │   └── default.html
│   ├── assets/
│   │   ├── brand/
│   │   │   ├── coldwire-bg.jpg
│   │   │   ├── pages-hero.png
│   │   │   ├── readme-hero.jpg
│   │   │   ├── readme-hero.png
│   │   │   ├── social-preview.jpg
│   │   │   └── social-preview.png
│   │   └── css/
│   │       └── style.css
│   ├── canon-map.md
│   ├── how-to-use-this-canon.md
│   ├── index.md
│   ├── knowledge-packs.md
│   ├── llms.txt
│   └── robots.txt
└── knowledge-packs/
    ├── README.md
    ├── by-report/
    │   ├── a-legal-reality-sovereign-power-and-jurisprudential-foundations.md
    │   ├── b-sources-of-law-authority-hierarchies-and-doctrinal-architecture.md
    │   ├── c-interpretation-legal-reasoning-and-argument-architecture.md
    │   ├── d-facts-evidence-proof-and-epistemic-burdens.md
    │   ├── e-procedure-remedies-and-forum-control.md
    │   ├── f-litigation-strategy-advocacy-and-adversarial-control.md
    │   ├── g-client-counseling-risk-governance-and-preventive-law.md
    │   ├── h-transactional-architecture-contract-design-and-private-ordering.md
    │   ├── i-public-law-rights-enforcement-and-administrative-governance.md
    │   ├── j-private-law-civil-obligation-and-liability-systems.md
    │   ├── k-criminal-law-punishment-and-state-coercion.md
    │   ├── l-professional-responsibility-fiduciary-duty-and-legal-ethics.md
    │   ├── m-power-inequality-access-to-justice-and-institutional-legitimacy.md
    │   ├── n-legal-failure-modes-case-pathology-and-diagnostic-repair.md
    │   └── o-legal-research-writing-workflows-and-practice-artifacts.md
    ├── compiled-packs/
    │   ├── knowledge-vol-1-a-d-foundations-of-law-authority-and-judgment.md
    │   ├── knowledge-vol-2-e-k-core-operating-domains-of-legal-practice.md
    │   ├── knowledge-vol-3-l-m-constraint-specialization-and-legitimacy-layers.md
    │   └── knowledge-vol-4-n-o-diagnosis-failure-modes-and-execution-systems.md
    └── omnibus/
        └── knowledge-legal-mastery-omnibus.md
```

## Source Reports

| Code | Canon ID(s) | Source filename | Repo path |
|---|---|---|---|
| A | `A-LOM` | `A. Legal Reality, Sovereign Power, and Jurisprudential Foundations.md` | `knowledge-packs/by-report/a-legal-reality-sovereign-power-and-jurisprudential-foundations.md` |
| B | `B-ALR` | `B. Sources of Law, Authority Hierarchies, and Doctrinal Architecture.md` | `knowledge-packs/by-report/b-sources-of-law-authority-hierarchies-and-doctrinal-architecture.md` |
| C | `C-IST` | `C. Interpretation, Legal Reasoning, and Argument Architecture.md` | `knowledge-packs/by-report/c-interpretation-legal-reasoning-and-argument-architecture.md` |
| D | `D-EPM` | `D. Facts, Evidence, Proof, and Epistemic Burdens.md` | `knowledge-packs/by-report/d-facts-evidence-proof-and-epistemic-burdens.md` |
| E | `E-POS` | `E. Procedure, Remedies, and Forum Control.md` | `knowledge-packs/by-report/e-procedure-remedies-and-forum-control.md` |
| F | `F-ACM` | `F. Litigation Strategy, Advocacy, and Adversarial Control.md` | `knowledge-packs/by-report/f-litigation-strategy-advocacy-and-adversarial-control.md` |
| G | `G-COC`, `G-RGM` | `G. Client Counseling, Risk Governance, and Preventive Law.md` | `knowledge-packs/by-report/g-client-counseling-risk-governance-and-preventive-law.md` |
| H | `H-TDA` | `H. Transactional Architecture, Contract Design, and Private Ordering.md` | `knowledge-packs/by-report/h-transactional-architecture-contract-design-and-private-ordering.md` |
| I | `I-PPA` | `I. Public Law, Rights Enforcement, and Administrative Governance.md` | `knowledge-packs/by-report/i-public-law-rights-enforcement-and-administrative-governance.md` |
| J | `J-PLO` | `J. Private Law, Civil Obligation, and Liability Systems.md` | `knowledge-packs/by-report/j-private-law-civil-obligation-and-liability-systems.md` |
| K | `K-CCP` | `K. Criminal Law, Punishment, and State Coercion.md` | `knowledge-packs/by-report/k-criminal-law-punishment-and-state-coercion.md` |
| L | `L-PRC` | `L. Professional Responsibility, Fiduciary Duty, and Legal Ethics.md` | `knowledge-packs/by-report/l-professional-responsibility-fiduciary-duty-and-legal-ethics.md` |
| M | `M-A2J` | `M. Power, Inequality, Access to Justice, and Institutional Legitimacy.md` | `knowledge-packs/by-report/m-power-inequality-access-to-justice-and-institutional-legitimacy.md` |
| N | `N-LMD` | `N. Legal Failure Modes, Case Pathology, and Diagnostic Repair.md` | `knowledge-packs/by-report/n-legal-failure-modes-case-pathology-and-diagnostic-repair.md` |
| O | `O-LEX`, `O-QC` | `O. Legal Research, Writing, Workflows, and Practice Artifacts.md` | `knowledge-packs/by-report/o-legal-research-writing-workflows-and-practice-artifacts.md` |

## Compiled Packs

| Label | Included Reports | Repo path |
|---|---|---|
| Volume 1. A-D — Foundations of Law, Authority, and Judgment | A, B, C, D | `knowledge-packs/compiled-packs/knowledge-vol-1-a-d-foundations-of-law-authority-and-judgment.md` |
| Volume 2. E-K — Core Operating Domains of Legal Practice | E, F, G, H, I, J, K | `knowledge-packs/compiled-packs/knowledge-vol-2-e-k-core-operating-domains-of-legal-practice.md` |
| Volume 3. L-M — Constraint, Specialization, and Legitimacy Layers | L, M | `knowledge-packs/compiled-packs/knowledge-vol-3-l-m-constraint-specialization-and-legitimacy-layers.md` |
| Volume 4. N-O — Diagnosis, Failure Modes, and Execution Systems | N, O | `knowledge-packs/compiled-packs/knowledge-vol-4-n-o-diagnosis-failure-modes-and-execution-systems.md` |

## Omnibus

| Label | Included Reports | Repo path |
|---|---|---|
| Stunspot's Guide to Legal Mastery — Complete Omnibus | A through O (Volumes 1–4) | `knowledge-packs/omnibus/knowledge-legal-mastery-omnibus.md` |

## Source Directory Policy

Local build source directory omitted from public release. Source filenames, Canon IDs, and generated repository paths are preserved in this manifest.

## OKF v0.3 Bundle Metadata & Build Tooling (`v1.2`)

- `knowledge-packs/by-report/index.md` — OKF v0.3 bundle root metadata (`okf_version: "0.3"`, `license: CC-BY-4.0`) and catalog (`5 KB`)
- `knowledge-packs/by-report/log.md` — OKF chronological update log (`1 KB`, no frontmatter)
- `scripts/build_and_verify.py` — deterministic pack compiler and parity/OKF verifier (`--build` / `--check`)
