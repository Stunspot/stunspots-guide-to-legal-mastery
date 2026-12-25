# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 13 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `N, O`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 95 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 15 source reports.
  - Converted 327 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`1.48 MB`), and the omnibus (`1.48 MB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive doctrinal, structural, citation, and packaging overhaul of *Stunspot's Guide to Legal Mastery*.

### Packaging, Metadata, and Repository Hygiene
- Removed accidental duplicate `README - Copy.md` and non-public `COPY_CONTEXT.md`.
- Fixed schemeless `(stunspot.com/#guides)` link in `README.md` to `(https://stunspot.com/#guides)`.
- Updated `SECURITY.md` out-of-scope language to legal-education / non-legal-advice / no-attorney-client-relationship terms.
- Restored complete, accurate inventory in `MANIFEST.md` (covering `.editorconfig`, `.gitattributes`, `.gitignore`, all `.github/` templates and workflows, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `knowledge-packs/README.md`, and all existing brand imagery under `docs/assets/brand/`), removing obsolete placeholder notes.
- Reconciled version (`1.1`), date (`2026-12-22`), CC BY 4.0 license metadata, and preserved Zenodo DOI (`10.5281/zenodo.21039250`) across `README.md`, `MANIFEST.md`, `manifest.json`, `CITATION.cff`, `STATUS.md`, and `docs/`.
- Cleaned link labels in `knowledge-packs/README.md` (removed raw `[KNOWLEDGE] - ...` and `.md` display labels).
- Normalized every non-binary text file across the repository to pure UTF-8 LF (`\n`) line endings.

### Substantive Legal, Doctrinal, and Citation Reconciliation (Reports A–O)
- **Public Law & Administrative Reset (Reports B, C, I):** Updated all 2025–2026 Supreme Court rulings from pending/inverted states to accurate decided holdings, including *Trump v. Slaughter* (June 29, 2026, overruling *Humphrey's Executor*), *Trump v. Cook* (June 29, 2026, denying stay of preliminary injunction), *Landor v. Louisiana Department of Corrections and Public Safety* (June 23, 2026, holding RLUIPA does not authorize individual-capacity money damages against state officials), *West Virginia v. B.P.J.* (June 30, 2026), *Learning Resources, Inc. v. Trump* (Feb. 20, 2026, removing erroneous EO 14160 citation), and *The GEO Group, Inc. v. Menocal* (Feb. 25, 2026, clarifying its unanimous procedural collateral-order holding). Fixed *Tanzin v. Tanvir* (2020) to clarify RFRA applies to federal officials. Differentiated *Mayfield v. DOL* (5th Cir. 2024, upholding salary-threshold authority) from *State of Texas v. DOL* (E.D. Tex. 2024, vacating the 2024 rule) and *Garland v. Cargill* (2024, decided on plain text at SCOTUS vs. Fifth Circuit lenity plurality). Differentiated EU direct effect (*Van Gend en Loos*, 1963) from primacy (*Costa v. ENEL*, 1964). De-duplicated Worked Example 6 in Report I.
- **Evidence, Procedure, Litigation & Failure Diagnosis (Reports D, E, F, N):** Fixed twelve-layer Epistemic Pipeline count and FRCP 11(b)(3) citation (replacing non-existent "Model Rule 11") in Report D; updated Delaware entire-fairness preponderance burden (*Weinberger v. UOP*), modern chained-inference doctrine, SHA-256 vs. collision-broken MD5, and late-2026 unenacted revision status of Proposed FRE 707 and 901(c). Fixed `28 U.S.C. § 1292(a)(1)` typo, *Hain Celestial Group, Inc. v. Palmquist* (2026) caption/holding, and certified class terminology in Report E. Fixed shifted Witness Control Matrix columns, conditional expected-value arithmetic (`USD 1.05M` net EV), bankruptcy stay citation (`11 U.S.C. § 362` vs. Rule 3002), FAA § 16(a)/(b) + *Coinbase v. Bielski*, and *Unitherm Food Systems* Rule 50(b) forfeiture in Report F. Fixed FRCP 26(a)(1)(C) initial-disclosure deadline (14 days post-Rule 26(f) conference), FRAP 4(a)/(b) jurisdictional vs. claim-processing distinction, and removed unverified slip citations in Report N.
- **Counseling, Transactions, Private Law, Criminal Law, Ethics & Access (Reports G, H, J, K, L, M):** Updated Illinois BIPA retroactivity (*Clay v. Union Pacific*, 7th Cir. 2026), *In re Grand Jury* (2023) DIG circuit split, and verified dual-track IR cases (*Capital One*, *Rutter's*) in Report G. Realigned shifted Diligence-to-Drafting Conversion Map columns, fixed California Bus. & Prof. Code §§ 16600–16600.5 + *Ryan LLC v. FTC*, updated Hague Judgments Convention dates, and added France's 2016 abolition of *cause* (*Ordonnance n° 2016-131*) in Report H. Updated French Civil Code delict renumbering (Article 1240, formerly 1382), fixed inverted Restatement (Third) premises-liability direction, and corrected community-property counts and Texas "just and right" division in Report J. Updated *Chatrie v. United States* (June 29, 2026, geofence warrant is a Fourth Amendment search), added *Alleyne v. United States* alongside *Apprendi*, and fixed Sixth vs. Seventh Amendment criminal-trial error in Report K. Expanded AI sanctions and privilege governance (*Mata*, *Gauthier*, *Wadsworth*, *Whiting*, *Payne*, *Heppner*, ABA Formal Opinions 512 and 519) in Report L. Added the two operational bias and intersectional-burden tables promised by Report M's integration note.
- **Structural, Formatting & Bibliography Overhaul (Reports A–O):** Fixed 14+ downstream report-letter misreferences in Report A's Vocabulary Charter; repaired all broken/collapsed ASCII diagrams in fenced code blocks; stripped over 5,500 bare/bracketed footnote artifacts; eliminated unvetted link dumps and irrelevant third-party directory entries in favor of verified Primary Anchor Bibliographies (strictly one work and explicit publisher/venue per bullet); protected currency pairs against MDX/KaTeX misparsing; and standardized model-facing operational architecture across every report.

### Capstone Unification & Deterministic Pack Compilation (Report O + Packs)
- Populated all 20 previously empty practice-artifact tables in Report O, restored omitted Report B in Section 54, and added the **Unified Legal Mastery Artifact Registry** (`A-LOM` through `O-QC`), **Legal Lens-Trigger Routing Matrix** (100% Canon ID coverage), and **Legal Behavior Change Test (LBCT)**.
- Deterministically recompiled all 4 volume packs and the complete omnibus directly from the 15 canonical source reports with clean headings, valid GFM TOC anchors, and verified exact inclusion parity.

## v1.0 — 2026-06-28

Initial public release of *Stunspot's Guide to Legal Mastery*.

- Added 15 canonical source reports under `knowledge-packs/by-report/`.
- Added 4 compiled upload packs under `knowledge-packs/compiled-packs/`.
- Added 1 whole-corpus omnibus bundle under `knowledge-packs/omnibus/`.
- Added GitHub Pages documentation under `docs/`.
- Added manifest metadata in `MANIFEST.md` and `manifest.json`.
- Added citation metadata in `CITATION.cff`.
