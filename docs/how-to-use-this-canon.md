---
title: How to Use This Canon
description: Reliable load loop, starter instructions, reading paths, RAG configuration, legal verification checklist, and troubleshooting for Stunspot's Guide to Legal Mastery.
---

# How to Use This Canon

*Stunspot's Guide to Legal Mastery* is optimized for model-facing use. It can be read by humans, but its main value is as structured legal-reasoning substrate for AI assistants, RAG systems, project knowledge bases, long-context workspaces, and legal-workflow design.

It should make a model more disciplined about law. It should not make a model pretend to be a lawyer.

---

## Core Use Principle

Use the canon to improve **reasoning structure**, **terminology**, **issue spotting**, **authority discipline**, **proof analysis**, **procedural awareness**, **diagnosis**, and **artifact design**.

Do **not** use it as a live legal authority database, and do **not** treat its outputs as legal advice. Legal conclusions require current, jurisdiction-specific verification from primary sources, citators, local rules, procedural records, and qualified licensed counsel.

A good model response using this canon should say things like:

- "This depends on jurisdiction and forum."
- "That source may be persuasive, but it is not controlling without a binding authority link."
- "The relevant question is not whether the reading is plausible, but whether this institution can legitimately adopt it."
- "That may be true historically, but the issue is whether it can be proven with admissible evidence at this procedural stage."
- "The desired right may exist, but the remedy, timing, standing, or enforcement route may fail."
- "This is a diagnostic defect, not a rhetorical problem."

---

## A Reliable Use Loop

1. **Choose the smallest useful unit.** Start with the specific reports or compiled volumes your task requires rather than loading the entire `1.48 MB` corpus by default.
2. **Check platform file-size, count, and privacy limits.** Compiled **Vol. 2 (`E`–`K`) is `798 KB`**; individual reports are `57–148 KB`. Confirm your AI workspace's retention, training, and confidentiality terms before uploading—and never paste privileged client facts into consumer AI tools without proper privilege safeguards (`L-PRC`, `O-QC`).
3. **Upload or index and confirm complete ingestion.** Verify the platform accepted every file cleanly without silent truncation or rejected uploads.
4. **Frame the task.** Paste a Starter Instruction so the model holds Tier 1 hooks silently, routes 1–3 Tier 2 lenses via Report O (`O-LEX`), and enforces primary-source verification (`O-QC`).
5. **Run a domain smoke test.** Ask one realistic question whose answer should surface a named Report letter and Canon ID (for example, testing `H-TDA` on a Limitation of Liability cap vs. IP indemnity, or `B-ALR` / `C-IST` on agency guidance vs. statutory text). Confirm the model applies the canon's distinctions rather than parroting generic legal boilerplate.
6. **Verify every consequential claim externally.** Current statutes, regulations, controlling cases, citators, local rules, procedural deadlines, and licensed counsel outrank the canon. If live primary law contradicts the canon, live law wins.

---

## Recommended Upload Strategy

Reports in [source reports](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/by-report) (`knowledge-packs/by-report/`) are canonical. Files in `compiled-packs/` and `omnibus/` are derived verbatim bundles.

| Use Case | Recommended Format | Verified Size | Why |
|---|---|---|---|
| Most AI project knowledge systems | [Compiled packs](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/compiled-packs) | 4 files (`162–798 KB` each; `1.48 MB` total) | Preserves volume structure with low file count (check that your workspace accepts `798 KB` Vol. 2). |
| Narrow specialist task or tight per-file caps | [Source reports](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/by-report) | 15 files (`57–148 KB` each; `1.48 MB` total) | Upload only the reports relevant to the task; improves retrieval precision, avoids Vol. 2 size limits, and gives clean citation anchors. |
| Long-context full-corpus analysis | [Omnibus](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/tree/main/knowledge-packs/omnibus) | 1 file (`1.48 MB`) | Full canon in one file for local search, archival use, or strong long-context platforms. |
| No-Git desktop download | [Latest Release](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/releases/latest) | 1 ZIP archive | Download the full repository package directly without installing Git. |
| Repository browsing or corpus audit | [Canon Map](./canon-map.md), [MANIFEST.md](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/MANIFEST.md), and [manifest.json](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/manifest.json) | Navigation and metadata | Explains report dependencies, maps filenames to repository paths, and provides machine-readable counts and DOI metadata. |

For most systems, start with the four compiled packs—or load Vol. 1 (`348 KB`) and Vol. 4 (`209 KB`) plus targeted individual reports (`57–148 KB`) if your workspace restricts single-file size.

---

## Troubleshooting and Recovery

- **Upload rejected or silently truncated:** Step down **Omnibus (`1.48 MB`) → Compiled Packs (`162–798 KB`) → Individual Reports (`57–148 KB`)**. Because **Vol. 2 (`E`–`K`) is `798 KB`**, dropping Vol. 2 and uploading only the specific domain report(s) from `knowledge-packs/by-report/` fixes most workspace upload errors immediately.
- **Model ignores the canon or gives generic answers:** Reduce the loaded context to the 1–3 most relevant reports, explicitly name the Report letter and Canon ID in your prompt (for example, `Report D / D-EPM` or `Report H / H-TDA`), and include the Starter Instruction.
- **Output becomes overly bureaucratic or dumps every framework:** Instruct the model to apply Report O's Anti-Bureaucracy Rule—keep Tier 1 coordinates silent and activate only the 1–3 Tier 2/Tier 3 lenses earned by the facts.
- **Duplicate retrieval hits in a custom RAG pipeline:** Index **one** packaging tier only (source reports *or* compiled packs *or* omnibus) unless your pipeline explicitly tracks pack type and deduplicates verbatim text.
- **Disagreement between a pack and a source report:** Treat `knowledge-packs/by-report/` as authoritative and [open a correction issue](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/issues/new/choose).

---

## Human Reading Paths

### If you want the conceptual spine

Read A-D:

1. A. Legal Reality, Sovereign Power, and Jurisprudential Foundations
2. B. Sources of Law, Authority Hierarchies, and Doctrinal Architecture
3. C. Interpretation, Legal Reasoning, and Argument Architecture
4. D. Facts, Evidence, Proof, and Epistemic Burdens

This path teaches the canon's root discipline: law is not just text; authority is not just relevance; interpretation is not free semantic creativity; facts are not proof until the legal system admits and uses them.

### If you are focused on litigation

Read B-F, then N-O:

- B for authority ranking
- C for argument architecture
- D for proof burdens
- E for procedure, forum, remedies, and finality
- F for advocacy and adversarial strategy
- N for failure diagnosis
- O for research, writing, and work-product execution

### If you are focused on contracts or deal work

Read A-C, G-H, L, N-O:

- A for legal reality and private ordering boundaries
- B for mandatory authority and source hierarchy
- C for interpretive resilience
- G for counseling and preventive risk governance
- H for transactional architecture
- L for fiduciary and professional constraints
- N-O for failure diagnosis and artifact execution

### If you are building legal AI or RAG workflows

Read B-D and O first, then A, E, L, and N:

- B prevents source-authority flattening.
- C prevents plausible-but-unadoptable interpretation.
- D prevents fact/proof collapse.
- O gives research, citation, artifact, workflow discipline, and the Unified Legal Mastery Artifact Registry (`A-LOM`–`O-QC`) plus Legal Lens-Trigger Routing Matrix.
- A supplies the jurisprudential operating system.
- E supplies procedural posture and forum control.
- L supplies ethical constraints, including AI-use risks.
- N supplies diagnostic failure modes.

---

## Model Instructions for AI/RAG Systems

When this canon is loaded into an AI system, use instructions like the following:

```text
Treat Stunspot's Guide to Legal Mastery as a legal-reasoning framework and terminology canon, not legal advice and not a live-law oracle.

When answering legal questions:
1. Hold Tier 1 coordinates (A-LOM, B-ALR, and O-QC currency/non-advice checks) silently; activate only the 1–3 Tier 2 lenses (C-IST through N-LMD, plus O-LEX) earned by the prompt.
2. Identify jurisdiction, forum, procedural posture, source type, currentness, and authority rank before treating any proposition as controlling.
3. Distinguish semantic relevance from binding authority.
4. Separate primary authority, delegated authority, procedural authority, persuasive authority, secondary authority, soft law, and private ordering instruments.
5. Distinguish allegation, evidence, admissibility, credibility, weight, inference, presumption, found fact, record fact, burden of production, burden of persuasion, standard of proof, and standard of review.
6. Preserve procedure, remedy, review, enforcement, finality, and ethics constraints.
7. Cite or name the canon report and Canon ID used when it supplies conceptual framing.
8. State what live-law verification and licensed-counsel review are still required.
9. Do not invent citations, holdings, local rules, deadlines, statutory language, or jurisdiction-specific conclusions.
```

For high-stakes legal use, add a stricter instruction:

```text
If the question asks for a jurisdiction-specific legal conclusion, require live verification from current primary authority and citator treatment before giving a confident answer. If live verification is unavailable, provide a structured issue map, likely control points, and verification checklist instead of a definitive legal conclusion.
```

---

## RAG Configuration Notes

The corpus is Markdown-native and intentionally repetitive in its doctrinal phrasing. That repetition helps retrieval: key concepts recur across reports so a model can recover the intended frame from multiple entry points.

Recommended ingestion practices:

- Preserve file paths as metadata.
- Preserve report letter codes A-O.
- Chunk by heading hierarchy when possible.
- Keep tables intact when your ingestion system supports table-aware chunking.
- Store `MANIFEST.md` or `manifest.json` alongside the corpus as a path map.
- Treat source reports (`knowledge-packs/by-report/`) as canonical units and compiled packs as convenience bundles.
- Prefer retrieving from source reports for citation-heavy tasks.
- Prefer compiled packs for broad reasoning tasks where file-count limits matter.
- Avoid mixing source reports and compiled packs in the same retrieval index unless you deduplicate or track provenance, because the compiled packs repeat source-report text.

Suggested metadata fields:

```json
{
  "canon": "Stunspot's Guide to Legal Mastery",
  "version": "1.2",
  "report_code": "A-O where applicable",
  "canon_id": "A-LOM through O-QC where applicable",
  "volume": "Vol. 1-4 where applicable",
  "pack_type": "source_report | compiled_pack | omnibus",
  "repo_path": "knowledge-packs/..."
}
```

---

## Legal Verification Checklist

Before relying on an output shaped by this canon, verify:

- governing jurisdiction
- deciding forum
- procedural posture
- source type and authority rank
- current version of statutes, regulations, rules, and guidance
- negative treatment of cases
- local rules and judge-specific orders
- factual record and admissibility
- burden and standard of proof
- standard of review
- remedy availability
- ethical and privilege constraints
- client objective and practical enforceability

If those facts are unknown, the accurate output is usually a structured issue map or research plan, not a confident legal answer.

---

## Citation and Attribution

Use [CITATION.cff](https://github.com/Stunspot/stunspots-guide-to-legal-mastery/blob/main/CITATION.cff) for repository citation metadata. For internal notes, cite source reports by title and repository path, for example:

```text
Stunspot's Guide to Legal Mastery, Report C, "Interpretation, Legal Reasoning, and Argument Architecture," knowledge-packs/by-report/c-interpretation-legal-reasoning-and-argument-architecture.md
```

For model outputs, prefer concept-level citation to the relevant report and live-law citation to verified primary sources. The canon can supply the reasoning frame; current law must still be checked.
