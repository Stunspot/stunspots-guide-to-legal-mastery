---
title: Knowledge Packs
description: Verified pack sizes, canonical source authority rules, upload selection matrix, and recovery guidance for Stunspot's Guide to Legal Mastery.
---

# Knowledge Packs — Stunspot's Guide to Legal Mastery

> **Release:** `v1.2` (`2026-12-24`) · **OKF v0.3 bundle root:** `knowledge-packs/by-report/` (`15` reports: `13` `Reference`, `2` `Playbook`, plus `index.md` and `log.md`).

This repository separates public navigation from model-ingestion files.

- `docs/` contains guidance and GitHub Pages navigation.
- `knowledge-packs/by-report/` contains the **15 canonical individual source reports** (`1.48 MB` total; `57–148 KB` each).
- `knowledge-packs/compiled-packs/` contains **4 grouped upload packs** (`1.48 MB` total; `162–798 KB` each).
- `knowledge-packs/omnibus/` contains **1 whole-corpus bundle** (`1.48 MB`).

Do not look for source reports under `docs/`. This repo intentionally does **not** use `docs/reports/`.

**Canonical source rule:** Files in `knowledge-packs/by-report/` are canonical source authority. Files in `knowledge-packs/compiled-packs/` and `knowledge-packs/omnibus/` are derived verbatim packaging copies. If a pack and a source report ever disagree, the source report wins.

Need a single offline archive without Git? Grab the packaged ZIP from [Download latest release](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/releases/latest).

---

## Recommended Default

Use the **compiled packs** unless your workspace enforces a tight per-file size limit.

The compiled packs preserve the canon's four-volume architecture while reducing file count from 15 to 4. **Important size check:** Vol. 2 (`E`–`K`) is **`798 KB`**. If your AI tool rejects or silently truncates files of that size, keep Vol. 1 (`348 KB`), Vol. 3 (`162 KB`), and Vol. 4 (`209 KB`), and substitute only the specific reports you need from `knowledge-packs/by-report/` (`57–148 KB` each).

---

## Pack Selection Matrix

| Pack Type | Files | Verified Size | Path | Best Use | Trade-Off |
|---|---:|---|---|---|---|
| Source reports | 15 | `1.48 MB` total (`57–148 KB` each) | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/by-report) | Canonical source authority; tight upload limits, precise retrieval, selective upload, citation, and report-level editing. | Higher file count if you load the whole canon. |
| Compiled packs | 4 | `1.48 MB` total (`162–798 KB` each) | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/compiled-packs) | Recommended default for ChatGPT Projects, Claude Projects, NotebookLM-style tools, and agent knowledge. | Vol. 2 is `798 KB`; less granular than single reports. |
| Omnibus | 1 | `1.48 MB` | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/omnibus) | One-file import, full-corpus archive, local search, and strong long-context systems. | Large single file; weaker retrieval tools may lose focus. |

---

## Compiled Packs

Use compiled packs for most model-ingestion workflows when your platform comfortably handles up to `798 KB` per Markdown file.

| Volume | Coverage | Size | Path |
|---|---|---:|---|
| Vol. 1 | A-D — Foundations of Law, Authority, and Judgment | 348 KB | [`knowledge-vol-1-a-d-foundations-of-law-authority-and-judgment.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/compiled-packs/knowledge-vol-1-a-d-foundations-of-law-authority-and-judgment.md) |
| Vol. 2 | E-K — Core Operating Domains of Legal Practice | 798 KB | [`knowledge-vol-2-e-k-core-operating-domains-of-legal-practice.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/compiled-packs/knowledge-vol-2-e-k-core-operating-domains-of-legal-practice.md) |
| Vol. 3 | L-M — Constraint, Specialization, and Legitimacy Layers | 162 KB | [`knowledge-vol-3-l-m-constraint-specialization-and-legitimacy-layers.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/compiled-packs/knowledge-vol-3-l-m-constraint-specialization-and-legitimacy-layers.md) |
| Vol. 4 | N-O — Diagnosis, Failure Modes, and Execution Systems | 209 KB | [`knowledge-vol-4-n-o-diagnosis-failure-modes-and-execution-systems.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/compiled-packs/knowledge-vol-4-n-o-diagnosis-failure-modes-and-execution-systems.md) |

Recommended loading order:

1. Vol. 1 first, because it defines the primitives (`A-LOM`–`D-EPM`).
2. Vol. 2 next, because it covers the major operating domains (`E-POS`–`K-CCP`). If `798 KB` exceeds a workspace limit, load individual reports from `by-report/` instead.
3. Vol. 3 next, because it constrains legal power through ethics and legitimacy (`L-PRC`, `M-A2J`).
4. Vol. 4 last, because it converts the canon into diagnosis, routing, and execution (`N-LMD`, `O-LEX`, `O-QC`).

---

## Source Reports

Use source reports when you need precision, citation traceability, or smaller upload units (`57–148 KB`). They are the canonical individual units.

| Code | Canon ID(s) | Size | Report | Path |
|---|---|---:|---|---|
| A | `A-LOM` | 104 KB | Legal Reality, Sovereign Power, and Jurisprudential Foundations | [`a-legal-reality-sovereign-power-and-jurisprudential-foundations.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/a-legal-reality-sovereign-power-and-jurisprudential-foundations.md) |
| B | `B-ALR` | 57 KB | Sources of Law, Authority Hierarchies, and Doctrinal Architecture | [`b-sources-of-law-authority-hierarchies-and-doctrinal-architecture.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/b-sources-of-law-authority-hierarchies-and-doctrinal-architecture.md) |
| C | `C-IST` | 74 KB | Interpretation, Legal Reasoning, and Argument Architecture | [`c-interpretation-legal-reasoning-and-argument-architecture.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/c-interpretation-legal-reasoning-and-argument-architecture.md) |
| D | `D-EPM` | 116 KB | Facts, Evidence, Proof, and Epistemic Burdens | [`d-facts-evidence-proof-and-epistemic-burdens.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/d-facts-evidence-proof-and-epistemic-burdens.md) |
| E | `E-POS` | 122 KB | Procedure, Remedies, and Forum Control | [`e-procedure-remedies-and-forum-control.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/e-procedure-remedies-and-forum-control.md) |
| F | `F-ACM` | 115 KB | Litigation Strategy, Advocacy, and Adversarial Control | [`f-litigation-strategy-advocacy-and-adversarial-control.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/f-litigation-strategy-advocacy-and-adversarial-control.md) |
| G | `G-COC`, `G-RGM` | 126 KB | Client Counseling, Risk Governance, and Preventive Law | [`g-client-counseling-risk-governance-and-preventive-law.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/g-client-counseling-risk-governance-and-preventive-law.md) |
| H | `H-TDA` | 139 KB | Transactional Architecture, Contract Design, and Private Ordering | [`h-transactional-architecture-contract-design-and-private-ordering.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/h-transactional-architecture-contract-design-and-private-ordering.md) |
| I | `I-PPA` | 148 KB | Public Law, Rights Enforcement, and Administrative Governance | [`i-public-law-rights-enforcement-and-administrative-governance.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/i-public-law-rights-enforcement-and-administrative-governance.md) |
| J | `J-PLO` | 65 KB | Private Law, Civil Obligation, and Liability Systems | [`j-private-law-civil-obligation-and-liability-systems.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/j-private-law-civil-obligation-and-liability-systems.md) |
| K | `K-CCP` | 95 KB | Criminal Law, Punishment, and State Coercion | [`k-criminal-law-punishment-and-state-coercion.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/k-criminal-law-punishment-and-state-coercion.md) |
| L | `L-PRC` | 97 KB | Professional Responsibility, Fiduciary Duty, and Legal Ethics | [`l-professional-responsibility-fiduciary-duty-and-legal-ethics.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/l-professional-responsibility-fiduciary-duty-and-legal-ethics.md) |
| M | `M-A2J` | 71 KB | Power, Inequality, Access to Justice, and Institutional Legitimacy | [`m-power-inequality-access-to-justice-and-institutional-legitimacy.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/m-power-inequality-access-to-justice-and-institutional-legitimacy.md) |
| N | `N-LMD` | 85 KB | Legal Failure Modes, Case Pathology, and Diagnostic Repair | [`n-legal-failure-modes-case-pathology-and-diagnostic-repair.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/n-legal-failure-modes-case-pathology-and-diagnostic-repair.md) |
| O | `O-LEX`, `O-QC` | 129 KB | Legal Research, Writing, Workflows, and Practice Artifacts | [`o-legal-research-writing-workflows-and-practice-artifacts.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/by-report/o-legal-research-writing-workflows-and-practice-artifacts.md) |

---

## Omnibus

| Pack | Size | Path | Best Use |
|---|---:|---|---|
| Legal Mastery — Omnibus | 1.48 MB | [`knowledge-legal-mastery-omnibus.md`](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/knowledge-packs/omnibus/knowledge-legal-mastery-omnibus.md) | Full-canon import, local archive, large-context analysis, single-file storage. |

Use the omnibus when your system handles a `1.48 MB` single file well. If your system struggles with large documents, step down to compiled packs or individual source reports.

---

## Use and Recovery

1. **Start with the smallest pack that covers your task.** Check your platform's file-size, count, retention, and privacy limits before uploading.
2. **Confirm full ingestion.** Verify the workspace accepted the complete file without silent truncation—especially when uploading `798 KB` Vol. 2 or the `1.48 MB` omnibus.
3. **Run a domain smoke test.** Ask one task-specific legal-systems question that should invoke a named Report and Canon ID (for example, `Report H / H-TDA` or `Report D / D-EPM`), and confirm the model applies canon distinctions rather than generic advice.
4. **Recover by stepping down.** If upload fails or retrieval gets diffuse, step down **Omnibus (`1.48 MB`) → Compiled Packs (`162–798 KB`) → Individual Reports (`57–148 KB`)**. If the model emits excessive framework overhead, instruct it to activate only 1–3 Tier 2 lenses via Report O (`O-LEX`).

For the complete load loop, starter instructions, and verification checklist, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Avoiding Duplicate Retrieval

The compiled packs and omnibus repeat source-report content verbatim. That is intentional for upload convenience, but it creates duplicate retrieval hits if you index multiple tiers together.

For RAG systems:

- Index **source reports only** (`knowledge-packs/by-report/`) when citation precision and canonical authority matter most.
- Index **compiled packs only** when broad reasoning and low file count matter most.
- Index **omnibus only** when your system is built for single-file corpora.
- Do **not** index source reports, compiled packs, and omnibus together unless your retrieval pipeline tracks pack type and deduplicates repeated text.

---

## High-Stakes Legal Caution

These packs improve legal reasoning structure. They are **not legal advice**, create **no attorney-client relationship**, and do **not** provide live law. Always verify jurisdiction, currentness, controlling authority, negative treatment, procedural posture, local rules, evidence, remedy, ethical constraints, and consult qualified licensed counsel before relying on any output.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`13` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`1.48 MB`) and the omnibus (`1.48 MB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
