<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Legal Mastery — The Legal Systems and Practice Architecture Canon.">
</p>

# Stunspot's Guide to Legal Mastery

**The Legal Systems and Practice Architecture Canon**  
*A model-facing field manual for authority, interpretation, proof, procedure, strategy, private ordering, ethics, legal failure diagnosis, and legal execution.*

![Status](https://img.shields.io/badge/status-v1.2_release-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
![Source Reports](https://img.shields.io/badge/source_reports-15-blue)
![Compiled Packs](https://img.shields.io/badge/compiled_packs-4-blueviolet)
![Omnibus](https://img.shields.io/badge/omnibus-1-teal)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039250.svg)](https://doi.org/10.5281/zenodo.21039250)

*Stunspot's Guide to Legal Mastery* is a Markdown-native knowledge canon built primarily for AI/RAG ingestion and legal-systems reasoning. It is readable by humans, but its first audience is the model: an assistant, retrieval pipeline, long-context workspace, or project knowledge base that needs stable legal vocabulary, source discipline, procedural awareness, proof logic, and diagnostic guardrails.

This is not a consumer legal self-help guide and it is not legal advice. Treat it as a structured reasoning substrate: a canon for helping AI systems and serious readers think more clearly about how law becomes authority, how facts become proof, how procedure gates remedies, how private ordering works, how legal work fails, and how reliable legal artifacts are produced.

When loaded into an AI workspace, RAG system, NotebookLM-style corpus, agent memory layer, or long-context session, the canon gives the model a dense operating grammar for:

- distinguishing validity, authority, legitimacy, compliance, and enforcement (`A-LOM`)
- ranking legal sources by jurisdiction, forum, source type, chronology, and precedential status (`B-ALR`)
- constructing institutionally adoptable interpretations under post-*Loper Bright* review (`C-IST`)
- separating raw reality, allegations, records, evidence, admissibility, found facts, and proof burdens under amended FRE 702 (`D-EPM`)
- preserving procedure, forum, remedy, review, enforcement, and finality constraints (`E-POS`)
- modeling litigation strategy, counseling, preventive law, transactional architecture, public law, private liability, criminal coercion, ethics, access, pathology, and execution systems (`F-ACM` through `N-LMD`)
- routing lenses selectively and enforcing primary-source citation discipline, privilege hygiene, and hallucination resistance (`O-LEX`, `O-QC`)

At its core is a practical systems premise:

> Legal reasoning is not semantic similarity with citations attached. It is the disciplined placement of claims, facts, authorities, procedures, remedies, roles, and risks inside an institutional power system that decides what can be adopted, enforced, challenged, repaired, or abandoned.

Use it as RAG substrate.  
Use it as legal-reasoning doctrine for AI systems.  
Use it as a map of legal power, proof, process, ethics, and execution.  
Verify live law before relying on it.

Part of the Stunspot's Guide to... Advanced Knowledge Base Library  
Browse the full library: [Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Latest Release](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/releases/latest) — download the packaged release ZIP directly (no Git required).
- [Canon Map](./docs/canon-map.md) — the report sequence, Canon IDs (`A-LOM`–`O-QC`), and conceptual dependency chain.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — load loop, starter instructions, RAG configuration, verification checklist, and recovery steps.
- [Knowledge Packs](./docs/knowledge-packs.md) — exact pack sizes, format trade-offs, and canonical source boundaries.

The public `docs/` directory is the navigation and guidance layer. The canonical source-report corpus does **not** live under `docs/`; it lives in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/).

---

## 60-Second Quickstart

### 1. Get the files

Pick whichever route fits your setup:

- **No Git required (recommended for most users):** Download the release ZIP from [Latest Release](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/releases/latest) and extract `knowledge-packs/`.
- **Download individual Markdown files:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) (4 volume bundles, `162–798 KB` each) or [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) (15 individual reports, `57–148 KB` each) and download only the `.md` files you need.
- **Clone with Git:**

```bash
git clone https://github.com/Stunspot/stunspots-guide-to-legal-mastery.git
```

### 2. Upload the smallest useful pack

For most AI workspaces, start with the 4 compiled packs (`1.48 MB` total). **Size check before uploading:** Vol. 2 (`E`–`K`) is **`798 KB`**. If your workspace enforces a tight per-file cap or truncates large Markdown uploads, load Vol. 1 (`348 KB`) and Vol. 4 (`209 KB`) plus only the specific domain reports you need from `knowledge-packs/by-report/` (`57–148 KB` each).

Never paste confidential or privileged client facts into consumer AI workspaces without checking your platform's retention, training, and privilege terms first.

### 3. Paste a Starter Instruction

```text
Treat Stunspot's Guide to Legal Mastery as a legal-reasoning and diagnostic framework—not legal advice and not a live-law oracle. Hold Tier 1 coordinates (A-LOM, B-ALR, and O-QC currency/non-advice checks) silently on every task. Use Report O's Legal Lens-Trigger Routing Matrix (O-LEX) to activate only the 1–3 Tier 2 lenses (C-IST through N-LMD) earned by the facts, rather than dumping every framework. Separate controlling from persuasive authority, raw allegations from admissible proof, and procedural posture from substantive merits. Name the Report letter and Canon ID when framing an issue, refuse to invent citations or holdings, and state what live primary-source, citator, local-rule, and licensed-counsel verification is still required.
```

### 4. 1-Prompt Smoke Test ("How to tell it worked")

Ask your configured workspace:

> *"A U.S. SaaS customer is negotiating an enterprise MSA with a vendor IP indemnity, a 12-month-fees Limitation of Liability cap that has no indemnity carve-out, and a California employee non-compete clause, while proposing to treat a federal agency FAQ letter as binding statutory law. Run a diagnostic triage using the loaded canon and list what live-law checks are still required."*

- **Cold generic answer (canon not active):** Gives broad advice to negotiate a higher cap, check state law on non-competes, and consult an attorney, with little structural separation of authority tiers, clause interactions, or verification gates.
- **Canon-grounded answer (loaded cleanly):** Selectively activates **`B-ALR` / `C-IST`** (separating non-binding agency guidance from enacted statutory text under post-*Loper Bright* independent review), **`H-TDA`** (flagging the Limitation of Liability cap swallowing the IP indemnity via clause-interaction audit and flagging mandatory California statutory limits under Cal. Bus. & Prof. Code §§ 16600–16600.5), and **`O-QC`** (refusing fabricated citations and itemizing exact jurisdiction, currency, and licensed-counsel verification checks)—without emitting all 17 schemas.

### 5. Quick Recovery

- **Upload rejected or silently truncated:** Step down **Omnibus (`1.48 MB`) → Compiled Packs (`162–798 KB`) → Individual Reports (`57–148 KB`)**. Because **Vol. 2 (`E`–`K`) is `798 KB`**, replace Vol. 2 with the exact single-topic files needed from [`knowledge-packs/by-report/`](./knowledge-packs/by-report/).
- **Model ignores the canon or gives generic legal prose:** Narrow the uploaded files to the 1–3 relevant reports, explicitly name the Report letter and Canon ID (for example, `Report H / H-TDA` or `Report D / D-EPM`), and restate the Starter Instruction.
- **Output turns into bloated legal bureaucracy:** Instruct the model to enforce Report O's Anti-Bureaucracy Rule—keep Tier 1 hooks silent and fire only the 1–3 Tier 2/Tier 3 lenses earned by the prompt.

---

## Corpus Shape and Knowledge Packs

Reports under [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) are the **canonical source authority**. Files under `compiled-packs/` and `omnibus/` are deterministically compiled verbatim bundles for upload convenience. If a pack and a source report ever disagree, the source report wins. Avoid indexing multiple tiers in the same RAG store without deduplication.

| Layer | Files | Verified Size | Location | Purpose |
|---|---:|---|---|---|
| Source reports | 15 | 1.48 MB total (`57–148 KB` each) | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Canonical individual report units. Best for selective retrieval, tight upload caps, citation, inspection, and editing. |
| Compiled packs | 4 | 1.48 MB total (Vol. 1: `348 KB`, Vol. 2: `798 KB`, Vol. 3: `162 KB`, Vol. 4: `209 KB`) | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Grouped upload packs by major volume. Recommended default when your workspace accepts a `798 KB` Markdown file. |
| Omnibus | 1 | `1.48 MB` | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | Whole-corpus bundle for long-context systems, local archive, and full-canon import. |
| Documentation | 4 public guide pages | Navigation only | [`docs/`](./docs/) | Site landing page, canon map, usage guide, and pack guide. |

Most users should start with the **compiled packs** (or swap Vol. 2 for individual reports from `by-report/` if a workspace limits single-file size). See [Knowledge Packs](./docs/knowledge-packs.md) for per-report sizes and selection trade-offs.

---

## Canon Architecture

The canon is organized across **15 reports**, **4 compiled volumes**, and **17 unified operational artifacts (`A-LOM` through `O-QC`)** routed by Report O.

### Volume 1 — A-D: Foundations of Law, Authority, and Judgment (`348 KB`)

This volume establishes the legal system as a layered architecture of power, authority, source hierarchy, interpretation, and proof.

- **A. Legal Reality, Sovereign Power, and Jurisprudential Foundations (`A-LOM`)** — defines law as a self-referential system that converts political, moral, economic, and social demands into enforceable normative reality.
- **B. Sources of Law, Authority Hierarchies, and Doctrinal Architecture (`B-ALR`)** — maps legal authority as a jurisdictional, hierarchical, temporal, and procedural lattice rather than a flat pile of relevant text.
- **C. Interpretation, Legal Reasoning, and Argument Architecture (`C-IST`)** — builds the interpretive stack for constructing meanings that courts, agencies, arbitrators, drafters, and other legal decision-makers can legitimately adopt.
- **D. Facts, Evidence, Proof, and Epistemic Burdens (`D-EPM`)** — explains how law converts raw events into admissible, credible, burden-satisfying proof through formal twelve-layer epistemic gates.

### Volume 2 — E-K: Core Operating Domains of Legal Practice (`798 KB`)

This volume moves from foundations into the main operating fields of legal action: procedure, advocacy, counseling, transactions, public law, private law, and criminal law.

- **E. Procedure, Remedies, and Forum Control (`E-POS`)** — treats procedure as the action architecture that determines whether rights can become enforceable institutional outcomes.
- **F. Litigation Strategy, Advocacy, and Adversarial Control (`F-ACM`)** — maps adversarial leverage, case theory, motion practice, narrative control, settlement pressure, and strategic sequencing.
- **G. Client Counseling, Risk Governance, and Preventive Law (`G-COC`, `G-RGM`)** — turns legal knowledge into decision support, risk governance, dual-track privilege hygiene, and preventive structures before disputes mature.
- **H. Transactional Architecture, Contract Design, and Private Ordering (`H-TDA`)** — frames contracts, corporate instruments, and deal structures as designed private legal systems.
- **I. Public Law, Rights Enforcement, and Administrative Governance (`I-PPA`)** — covers constitutional, statutory, regulatory, rights-enforcement, and administrative power through the 2024–2026 Supreme Court doctrinal reset.
- **J. Private Law, Civil Obligation, and Liability Systems (`J-PLO`)** — organizes tort and comparative delict, property, marital regimes, fiduciary waivers, restitution, civil liability, and insurance defense allocation.
- **K. Criminal Law, Punishment, and State Coercion (`K-CCP`)** — maps offenses, culpability, prosecution, defense, digital-search suppression, sentencing, public coercion, and collateral consequences.

### Volume 3 — L-M: Constraint, Specialization, and Legitimacy Layers (`162 KB`)

This volume constrains legal power with professional responsibility, fiduciary duty, access, legitimacy, and institutional trust.

- **L. Professional Responsibility, Fiduciary Duty, and Legal Ethics (`L-PRC`)** — defines the internal restraint system that keeps legal expertise from becoming conflict, confidentiality collapse, AI negligence, or procedural vandalism.
- **M. Power, Inequality, Access to Justice, and Institutional Legitimacy (`M-A2J`)** — examines how resources, repeat-player advantages, procedural and administrative burdens, intersectional friction, and institutional legitimacy shape law in action.

### Volume 4 — N-O: Diagnosis, Failure Modes, and Execution Systems (`209 KB`)

This volume converts the canon into diagnostic and operational practice.

- **N. Legal Failure Modes, Case Pathology, and Diagnostic Repair (`N-LMD`)** — provides the failure taxonomy for finding load-bearing defects before clever work product makes the matter worse.
- **O. Legal Research, Writing, Workflows, and Practice Artifacts (`O-LEX`, `O-QC`)** — unifies all 17 Canon artifacts (`A-LOM`–`O-QC`) via the Unified Legal Mastery Artifact Registry, the Legal Lens-Trigger Routing Matrix, the Legal Behavior Change Test, practice-artifact blueprints, and AI citation/privilege verification gates.

---

## Model-Use Doctrine

When using this canon inside an AI system, instruct the model to treat it as a reasoning framework, not as a live-law oracle.

Recommended operating rules:

1. **Verify current law externally.** Always check jurisdiction, date, amendment status, negative treatment, local rules, and governing forum before relying on a legal proposition.
2. **Preserve authority metadata.** Do not flatten constitutions, statutes, regulations, cases, dicta, dissents, treatises, agency guidance, contracts, and local rules into the same evidence type.
3. **Separate semantic relevance from legal control.** A text can sound relevant while carrying no binding authority in the forum.
4. **Track procedural posture.** Pleading, discovery, summary judgment, trial, appeal, enforcement, and collateral attack all change what matters.
5. **Connect facts to proof.** Distinguish allegation, admissible evidence, record fact, found fact, judicial notice, stipulation, presumption, and inference.
6. **Activate lenses proportionally.** Use Report O's Legal Lens-Trigger Routing Matrix to activate only the 1–3 Tier 2 lenses earned by the matter rather than emitting bureaucratic overhead.
7. **Refuse fake certainty.** Do not invent citations, holdings, rule text, local deadlines, or jurisdiction-specific outcomes.

---

## Repository Structure

```text
.
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── broken-link-or-file-issue.yml
│   │   ├── config.yml
│   │   ├── source-quality-or-citation-note.yml
│   │   └── typo-or-clarity-fix.yml
│   ├── pull_request_template.md
│   └── workflows/
│       └── line-ending-policy.yml
├── CHANGELOG.md
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSE.md
├── MANIFEST.md
├── README.md
├── SECURITY.md
├── STATUS.md
├── SUPPORT.md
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
│   └── knowledge-packs.md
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

---

## Evidence, Limitations, and Scope

This canon was constructed through AI-assisted Deep Research synthesis using GPT and Gemini Deep Research, followed by a **v1.1** doctrinal reconciliation, citation audit, and deterministic pack-compilation pass. That method enables broad cross-domain synthesis; it does not make every statement current, exhaustive, or controlling in a given jurisdiction.

- **What `v1.2` guarantees:** All 15 planned source reports (`A`–`O`), 17 unified Canon artifacts (`A-LOM`–`O-QC`), 4 deterministically compiled volume packs, 1 complete omnibus, manifests, and public navigation files are present, structurally aligned, and verified for verbatim pack parity and LF line-ending hygiene.
- **What `v1.2` does not claim:** It is not a claim of independently verified comprehensive legal accuracy, benchmarked model lift, jurisdictional completeness, or fitness for any specific filing, contract, or dispute.
- **Reality wins:** If current primary authority, citator treatment, amended statutes or rules, local court orders, or observed institutional practice conflict with the canon, current primary law wins and the canon should be corrected.
- **Non-advice boundary:** *Stunspot's Guide to Legal Mastery* is **not legal advice**, creates **no attorney-client relationship**, and is **never a live-law oracle**. Before relying on any legal conclusion or drafting work product, verify current statutes, regulations, controlling precedent, citator/negative treatment, local rules, procedural deadlines, and consult qualified licensed counsel in the governing jurisdiction.

If you find an error, stale citation, or source-quality gap, please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/issues/new/choose) with the affected report, passage, and primary-source evidence.

---

## Citation, License, and Support

- **Release:** Version **1.2** (2026-12-24, OKF v0.3; v1.1 reconciliation: 2026-12-22; initial v1.0 release: 2026-06-28) · [Latest Release](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/releases/latest) · [Release Status](./STATUS.md) · [Manifest](./MANIFEST.md)
- **Author:** **Sam "stunspot" Walker / Collaborative Dynamics**
- **DOI and Archive:** [10.5281/zenodo.21039250](https://doi.org/10.5281/zenodo.21039250) · [Citation metadata (`CITATION.cff`)](./CITATION.cff)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE.md). Commercial use is allowed with attribution; do not imply endorsement by Sam "stunspot" Walker / Collaborative Dynamics. Provided as-is for educational, research, design, AI/RAG, and reference use.
- **Project Links and Governance:** [GitHub repository](https://github.com/Stunspot/stunspots-guide-to-legal-mastery) · [GitHub Pages site](https://stunspot.github.io/stunspots-guide-to-legal-mastery/) · [Support](./SUPPORT.md) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
