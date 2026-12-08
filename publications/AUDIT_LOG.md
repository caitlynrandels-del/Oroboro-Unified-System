# Publications audit log

## Entry — 8 December 2026, 12:55 PM MT (America/Denver)

**Auditor:** Grok Bot  
**Scope:** Preprint-deposition package for the metastatic cascade papers, authorized for `Oroboro-Unified-System` on `main` only.  
**Writes:** This commit only. Other repositories were not modified. Nothing was submitted to bioRxiv, Zenodo, or OSF. No accounts, GitHub releases, or tags were created.

Oroboro content is speculative modeling only. No clinical or operational claims.

### Status recorded

The metastatic cascade bioRxiv-style manuscript and the complete study with code are **ready for public preprint deposition, not yet deposited.**

Checklist, submission steps, blockers, and links: [`Metastatic_Cascade_Preprint_Package.md`](./Metastatic_Cascade_Preprint_Package.md).

| Paper | Drive file | Size | Deposition status |
|---|---|---|---|
| bioRxiv-style main manuscript | [Metastatic_Cascade_bioRxiv_Style_Randels_2026.pdf](https://drive.google.com/file/d/1oemAvTDNjGyeI8_UFkKQhXay1sP5tWDw/view) | 13,145 bytes | Ready for deposition. Not deposited. |
| Complete study with code (proposed supplement) | [Metastatic_Cascade_Complete_Study_with_Code_Randels_2026.pdf](https://drive.google.com/file/d/1OlvTYZIMGEumSyr22Mdq2uIpvbqe1BZT/view) | 105,102 bytes | Prepared, but not clean enough to upload unchanged. Not deposited. |

Page counts were not verified. The PDF binaries could not be downloaded anonymously (redirect to Google sign-in), and the Drive text extract has no page markers for the main manuscript.

### What was checked

- Both Drive PDFs, read through the Google Drive connector.
- [metastatic-cascade-analysis](https://github.com/caitlynrandels-del/metastatic-cascade-analysis): `LICENSE` is MIT (Copyright (c) 2026 Caitlyn Randels). README links the two PDFs above plus `Metastatic_Cascade_Analysis_Main_Randels_2026.pdf`. Those Drive links redirect anonymous visitors to Google sign-in. GitHub and in-repo links in that README resolved.
- [oroboro-metastasis-ecosystem](https://github.com/caitlynrandels-del/oroboro-metastasis-ecosystem): `LICENSE` is MIT.
- [Oroboro/consciousness-mapping](https://github.com/caitlynrandels-del/Oroboro/tree/main/consciousness-mapping): cascade-related notes are present; the repository `LICENSE` is MIT. This material is background, not the bioRxiv main manuscript.
- No `.zenodo.json`. No GitHub releases or tags on metastatic-cascade-analysis, oroboro-metastasis-ecosystem, or Oroboro-Unified-System.
- No separate publications index exists in this folder besides this audit log. No index file was created.

### What was added in this commit

- `publications/Metastatic_Cascade_Preprint_Package.md`
- This audit-log entry.

### Issues to resolve before deposition

- Main PDF data/code availability statement names “the associated repository” but gives no URL.
- Main PDF has no References section and no figures or tables in the extracted text.
- The complete-study PDF opens with the repository README (including a superseded-code note), credits section 2 to “Pip Window (prepared for Caitlyn Connor Randels)”, and includes the known stub that claims a 50-page sponge-and-layer extract it does not contain.
- One embedded conclusion in that compilation says upstream “Therapies” lose “therapeutic potential”. That is clinical-sounding and should be softened before the compilation is used as a supplement.
- Drive PDF links are not public.

### What remains open from earlier audits

- Cascade v1–v5 original PDF/Word binaries, and the stub `Sponge_and_Layer_Effects_in_a_Calibrated_Metastatic_Cascade_Model.md`.
- epilepsy-sim compiled DOCX/PDF.
- Prevention-lever manuscript: `oroboro-prevention-paper/papers/metastasis_insilico_paper.txt` is now present (about 6,700 words; title “Where metastasis is won and lost…”). The 30 November gap that this text was missing from that repo is closed there. It is not copied into unified `publications/`.
- Gemini shares `https://share.gemini.google/fai4zKwu3Nx4` and `https://share.gemini.google/qWQOZj1jK5Ur`.
- Meta-Thesis share transcript not recovered.
- Grok share “Cold Case for Oroboro System Analysis” full conversation not recovered.
- `Oroboro_IP_Screen_for_Counsel.pdf` remains withheld.
- Deliverables not found in any public repo on 2 December 2026: `perpendicular_spreadsheet.html`, `perpendicular_spreadsheet_loaded.html`, `minimal_perpendicular_lattice.html`, `oroboro_launch_fits.png`.

---

## Entry — 2 December 2026, 8:09 PM CT (America/Chicago)

**Auditor:** Grok Bot  
**Scope:** Follow-up update authorized by Caitlyn Randels (“Update all using”), limited to `Oroboro-Unified-System` on `main`.  
**Writes:** This commit only. Other repositories were not modified. GitHub Pages was not enabled.

Oroboro content is speculative modeling only.

### What was checked

- Public repository count for `caitlynrandels-del` is 45. The previous index (`ALL_REPOSITORIES.md`, snapshot 1 December 2026) listed 43, including `oroboro-sports-launcher`, and omitted `oroboro-twin` and `oroboro-world`. No listed repository has disappeared.
- GitHub Pages is still not enabled for `oroboro-twin`, `oroboro-world`, and `oroboro-sports-launcher` (`has_pages` is false; advertised github.io URLs return 404). That remains pending. Pages was not turned on in this run.
- Compiled chat “Perpendicular Spreadsheet & Cross-Plane Lattice Conversation” (dated 2026-12-02, by Caitlyn Randels) was added to `publications/` as clean Markdown. Every number from the source was kept verbatim.
- Referenced deliverable files were searched across all public `caitlynrandels-del` repositories (code search by filename and by the word “perpendicular,” plus workspace copies). **Not found in any public repo, so not linked:** `perpendicular_spreadsheet.html`, `perpendicular_spreadsheet_loaded.html`, `minimal_perpendicular_lattice.html`, `oroboro_launch_fits.png`. Also not found as repo files: `Magnetic_Launch_GoalSeek_Continuation.pdf` (named as a source in the chat). `Metastasis_HeatTrace_CaseStudy.md` already exists in `Oroboro/consciousness-mapping/`. The prevention-paper CSVs named in the chat (`analysis/single_lever_with_CI.csv`, `analysis/bliss_interactions.csv`, `analysis/per_cancer_with_CI.csv`) do exist and are linked from the new publication.

### What was added in this commit

- `ALL_REPOSITORIES.md` — snapshot date 2 December 2026, total 45, with `oroboro-twin` and `oroboro-world` (real repo descriptions; created/last-push times in America/Chicago). Note that GitHub Pages is not yet enabled for twin, world, and sports-launcher.
- `README.md` — count and date updated to 45 repositories as of 2 December 2026; twin, world, and sports-launcher added to the key-repos list, with the same Pages-pending caveat.
- `publications/Perpendicular_Spreadsheet_and_Cross-Plane_Lattice.md` — compiled chat, with archival header and a speculative-modeling note.
- This audit-log entry.

### What remains open (unchanged from the 30 November 2026 audit)

- Cascade v1–v5 original PDF/Word binaries, and the stub `Sponge_and_Layer_Effects_in_a_Calibrated_Metastatic_Cascade_Model.md` that claims a 50-page extract it does not contain.
- epilepsy-sim compiled DOCX/PDF (builders and SVG pages are present; the compiled file is not).
- Prevention-lever manuscript text (tables and script only in `oroboro-prevention-paper`).
- Gemini shares `https://share.gemini.google/fai4zKwu3Nx4` and `https://share.gemini.google/qWQOZj1jK5Ur` (share pages inaccessible; no transcript recovered).
- Meta-Thesis `https://www.meta.ai/share/a/6ac6c8ff-660d-449a-a876-b501d4e5ff5a` (repo is only the link; transcript not recovered).
- Grok share “Cold Case for Oroboro System Analysis” (title/og only; full conversation not recovered).
- `Oroboro_IP_Screen_for_Counsel.pdf` remains withheld from public `publications/` (counsel/IP draft).
- Optional consolidation only: `Oroboro_Research_Submission.md` and other papers already present in `Oroboro/consciousness-mapping/` were not copied here.
- New in this run, not yet in any public repo: `perpendicular_spreadsheet.html`, `perpendicular_spreadsheet_loaded.html`, `minimal_perpendicular_lattice.html`, `oroboro_launch_fits.png`.

---

## Entry — 30 November 2026, America/Chicago (original audit)

**Auditor:** Grok Bot  
**Date:** 30 November 2026, America/Chicago  
**Scope:** All GitHub repositories under `caitlynrandels-del` (42 public repositories; default branch `main`). Check for papers, documents, and links indicated for upload or publication, and whether they already exist in `Oroboro-Unified-System/publications/` or an equivalent folder in the originating repo.  
**Method:** GitHub connector (`user-GitHub-xai`) to list repositories and search code; shallow clones of all 42 public repos for full-text search (GitHub code search is incomplete); Google Drive connector (`user-Google Drive-xai`) read-only search and `read_file` for referenced Docs/PDFs; HTTP fetch of Gemini / Meta AI / Grok share URLs.  
**Writes:** This commit only. Other repositories were not modified. Nothing was written to Google Drive. `gh` was not authenticated; public HTTPS clones and the GitHub connector were used instead.

Oroboro content is speculative modeling only.

## Repositories scanned (42)

oroboro-launcher; oroboro-case-analysis; Oroboro; Oroboro-Unified-System; oroboro-repo-log; oroboro-metastasis-ecosystem; oroboro-redstone-unified; oroboro-dejavu-hivemind-epilepsy; oroboro-skeletal; oroboro-prevention-paper; metastatic-cascade-analysis; oroboro-metastasis-wall; oroboro-multidb-sim-v3; oroboro-multidb-sim-v4; oroboro-peterson-sandbox; oroboro-relay; epilepsy-sim; caitlynrandels-del; oroboro-os; sky-ari-ai; colorado-water-rights-assistant; VisionRxGuesstimate; Wattson-Widget; DnD_Widget_ChatGPT; dnd_ar_widget; O.W.L.S; wii; Oroboro-Widgets-KISS-Style-...; Meta-Thesis; Oroboro_Auto; Paradox-Engine-via-Oroboro; Track-Generator; OpenSourceDATASim; Simulation-Platform-ORO-; BROADWAY-PROJECTION-MASTER; Full-Interactive-React-App-Firefly-Edition-; The-Live-Rig-Power-Play; State-Engine-Interface; SimulationEngine---Template---Stateful-Particle-Engine; Orroboro-Wildfire-Sim-3D-Spatial-; AegisMesh; ORB.

No private repositories were returned by the GitHub connector search. Issues search for paper/publish/upload language: 0 issues across the account.

## Already in `Oroboro-Unified-System/publications/` (unchanged by this commit)

| Item | Notes |
|---|---|
| `Matthew_Center_and_Firewall_Constraint.md` | Present. Also related to firewall notes in this repo. |
| `Matthew_Full_Derivation.md` | Present. Duplicate copy in `Oroboro/consciousness-mapping/`. |
| `Observational_Equivalence_under_State_Reduction.md` | Present. This is the standing state-reduction paper described in `CONVERSATION_SYNTHESIS.md`. Also in `Oroboro/consciousness-mapping/`. |
| `Periodic_Table_of_Elements_in_Orb_Logic.md` | Present. Source: Gemini share https://share.gemini.google/7APo8ASUjlfJ (retrieved 30 November 2026 in that file's own header). |
| `Periodic_Table_Orb_Logic_with_New_Element.md` | Present. Source: Google Doc https://docs.google.com/document/d/1NQxGcO3kxkCWmI_nbrFoJNgG0xGvN5328ulDR3mtI9I/edit (readable on Drive; already published here). Cites `Oroboro_Systems_Compare_and_Contrast.pdf`. |
| `test.txt` | Present. One-line “Test file for PDF upload capability,” not a paper. |

## Added in this commit

These were linked or listed as documents to collect, fetchable, and not previously in `publications/`. Each file has a header with the source link and retrieval date. Speculative-modeling framing is preserved; no new external claims were added.

| File added | Where mentioned | Link target | Prior status | Draft/source used |
|---|---|---|---|---|
| `Conversation_Summary_and_Log.md` | `oroboro-repo-log/chat_export_2026-11-29.txt` | Google Doc https://docs.google.com/document/d/11QRo0oSgSch82lcC3ZQGkv4K02BzHinljDvW_PEkZqA/edit | Missing from publications/ and other repos | Drive connector export (readable Google Doc) |
| `Day_after_thanksgiving_2026.md` | same chat export | Google Doc https://docs.google.com/document/d/10VCYfFhEEVGtFFhLmJknUH7gQjFLzhXcO21TaOJ_Dsk/edit | Missing from publications/ | Drive connector export. Short cousin of the systems compare PDF. |
| `Oroboro_Systems_Compare_and_Contrast.md` | same chat export; cited by `Periodic_Table_Orb_Logic_with_New_Element.md` | Drive PDF https://drive.google.com/file/d/1FEaxxTeL8KHOnHisKL2RcoN1-7C8dzQA/view | Missing from publications/ and other repos as this document | Full PDF text via Drive `read_file`, formatted as Markdown. Tables reconstructed from the extract; no numbers changed. |
| `Concurrent_3D_Metastasis_Ecosystem_Bio_Grounded.md` | same chat export (txt + pdf Drive links) | https://drive.google.com/file/d/1V-rrK3vwdZv9Q9lOJpRj6_jVpOMr7Dk1/view and https://drive.google.com/file/d/1Z9VZeAukuu1iUq8ePHpasuizYYO2JIVb/view | **Present** in originating repo `oroboro-metastasis-ecosystem/paper/` (`.md` and `.txt`); missing from unified `publications/` | Copied the originating-repo Markdown (canonical). Drive PDF text was readable and matches. Figures stay in the originating repo. |
| `Oroboro_3D_Mesh_Addendum_2026-11-28.md` | same chat export | Drive PDF https://drive.google.com/file/d/103cYxlsRR_ij6nQZHtQNxlI0e3C5YOrX/view | **Present** in `oroboro-peterson-sandbox/v2-3d-mesh/` and `oroboro-case-analysis/peterson/reports/`; missing from unified `publications/` | Copied the sandbox Markdown. Figure `src` attributes were pointed at the SVG maps already in that public repo. Drive PDF text was readable and matches. Document is speculative structural modeling only and draws no conclusion about guilt or innocence. |

## Withheld (readable, not added)

| Item | Where mentioned | Link target | Why not added |
|---|---|---|---|
| `Oroboro_IP_Screen_for_Counsel.pdf` (two Drive copies, same size) | `oroboro-repo-log/chat_export_2026-11-29.txt` | https://drive.google.com/file/d/1gZONHuqsc6uVt7hxwrRdqVPdL1IzCN21/view and https://drive.google.com/file/d/1SzxHHcnopJwMMUSde3VZYKcrO8d29BzK/view | Readable via Drive `read_file` (22 pages). It is a preliminary intellectual-property screen “prepared for Caitlyn Randels, for review by her legal team,” marked “Not published or filed anywhere,” covering copyright, possible patentable subject matter, trademark, trade secret, licence status, and questions for counsel. It was **not** copied into this public `publications/` folder. |

## Inaccessible or incomplete (listed as gaps; no placeholder text written)

| Item | Where mentioned | Link target | Why inaccessible / gap |
|---|---|---|---|
| Gemini share (NaCL++ session) | `oroboro-repo-log/chat-exports/Pip_Window_Full_Chat.txt` | https://share.gemini.google/fai4zKwu3Nx4 (resolves to a `gemini.google.com/share/...` app page) | HTTP 200, but the page is a JavaScript Gemini shell with no extractable transcript (sign-in / SPA). Related NaCl notes already exist in `Oroboro/consciousness-mapping/` (`NaCl_Polarity_Mesh_Research_Note.md`, `Unbreakable_NaCl_Polarity_Mesh.md`). The original share itself was not recovered. |
| Gemini share (launcher “not reviewed” discussion link) | `oroboro-launcher/knowledge/state_archive_potato.md` (and copies under `oro-v2/` and `oroboro-metastasis-wall/launcher/`) | https://share.gemini.google/qWQOZj1jK5Ur | Same: share page not readable as text. The files themselves say the link was “not reviewed here; context only.” |
| Gemini share (Loop of Time) | `Oroboro-Unified-System/lexicon/The_Loop_of_Time_and_Explicit_Order.md`; `chats/2026-11-30_The_Loop_of_Time_Gemini.md` | https://share.gemini.google/1cevIIAYxty6 | Share page itself inaccessible; **content already ingested** in lexicon and `chats/` (not under `publications/`). Not re-fetched. |
| Gemini share (Limits of Scale) | `Oroboro-Unified-System/lexicon/Limits_of_Scale_and_Existence.md` | https://share.gemini.google/alBbus822Z84 | Share page inaccessible; **content already ingested** in the lexicon. |
| Gemini share (Periodic Table in Orb Logic) | `publications/Periodic_Table_of_Elements_in_Orb_Logic.md` | https://share.gemini.google/7APo8ASUjlfJ | Share page inaccessible now; Markdown **already published** in `publications/`. |
| Exact strings `g.co/gemini/share` and `gemini.google.com/share` | searched across all 42 repos | — | No hits. All Gemini shares used `share.gemini.google/...`. |
| Meta AI share (entire `Meta-Thesis` repo) | `Meta-Thesis/Proof` (README is only the title) | https://www.meta.ai/share/a/6ac6c8ff-660d-449a-a876-b501d4e5ff5a | HTTP 200 SPA (“Meta AI”); no transcript extracted. The thesis content is not in the repo. |
| Grok share | `oroboro-repo-log/chat-exports/Pip_Window_Full_Chat.txt` | https://grok.com/share/bGVnYWN5LWNvcHk_1494342e-35b4-42cd-a2b5-353be9597853 | Page title/og only: “Cold Case for Oroboro System Analysis.” Description: “It’s a sandbox. We’re just throwing variables in the sandbox and seeing what sticks together.” Full conversation not in the HTML. Related public work lives in `oroboro-case-analysis` / `oroboro-peterson-sandbox`, but the share transcript was not recovered. |
| `Oroboro_State_Summary_2026-11-28.pdf` | Referenced by the 3-D mesh addendum as the parent report (section 11) | Drive search by that exact title: no file | Markdown **is present** in originating repos: `oroboro-peterson-sandbox/v1-consolidation/Oroboro_State_Summary_2026-11-28.md` and `oroboro-case-analysis/peterson/reports/v1_State_Summary.md`. Not copied into `publications/` in this commit (already published there; the PDF itself was not on Drive under that name). |
| metastatic-cascade v1–v5 original PDF/Word binaries | `Oroboro/consciousness-mapping/README.md`: “Papers v1–v5 (PDF/Word) are staged to go into that repository's `papers/` folder.” `metastatic-cascade-analysis/papers/README.md`: “The original PDF and Word files could not be stored in this repository as binaries through the connected GitHub interface; they remain on the project computer and were delivered in chat.” | No Drive hits for those titles | **Partial present:** HTML/SVG page views for v1–v5; plain text for v1 and v2. `Sponge_and_Layer_Effects_in_a_Calibrated_Metastatic_Cascade_Model.md` is a stub that *claims* a full 50-page extract is included, but the body is not there. Original binaries were not found on Drive or GitHub. No fabricated manuscript was written. |
| epilepsy-sim compiled manuscript (DOCX/PDF) | `epilepsy-sim/paper/README.md` and `build_part*.py` (python-docx manuscript builder). One builder still says a public GitHub repo “is planned.” | — | Builders, SVG page images, and `view.html` are present. No `.docx` or `.pdf` of the compiled manuscript is in the repo. The public repo now exists. |
| oroboro-prevention-paper manuscript text | README: “post-processing used for the prevention-lever manuscript.” Script comments say the same. | — | Tables and `scripts/analysis.py` are present. The manuscript itself is not in that repo. `oroboro-multidb-sim-v3/archive/oroboro-prevention-sim/paper/` has builders only (`build_paper.py`), not a finished paper file. |
| Figure/PDF binaries generally | `oroboro-peterson-sandbox/README.md`: “The connected GitHub interface stores text only, so original PDF binaries and PNG figures are not in this repository.” Similar notes in case-analysis (source PDFs linked, not rehosted). | — | Text, HTML, and some SVG page images are present. Original PDF/PNG binaries remain a known connector limitation, not something this audit invented. |

## Present in originating repos (not copied into unified `publications/` unless listed above)

These are papers or paper-like documents already in other Caitlyn repos. They were not treated as missing. This commit only copied two of them into `publications/` because they were also named as Drive items in the 29 November chat export.

- `Oroboro/consciousness-mapping/`: `Oroboro_Research_Submission.md`, `Oroboro_Framework_Summary.md`, `Oroboro_Metastasis_Relational_Simulation_Paper.md`, NaCl notes, epilepsy adaptation note, heat-trace case study, and others. README describes the research submission as the November 2026 research submission paper.
- `metastatic-cascade-analysis/`: analysis notes plus `papers/v1`–`v5` page views (see binary gap above).
- `oroboro-metastasis-ecosystem/paper/`: Concurrent 3-D ecosystem paper (copied into `publications/` in this commit).
- `epilepsy-sim/paper/`: manuscript builders and page views (compiled binary missing).
- `oroboro-peterson-sandbox` and `oroboro-case-analysis`: state summary, 3-D mesh addendum (copied), and a v3 path-trace report marked **INCOMPLETE** / stopped by the user — archived, not treated as a publication to add.
- `oroboro-prevention-paper/`: statistical tables only.

## External citations (not Caitlyn papers to upload)

Zenodo record 5801902 (MSK-MET, Nguyen et al.) and https://arxiv.org/abs/0712.3929 appear as data/literature citations in the metastasis and epilepsy work. They are other people’s sources, not items to ingest into `publications/`.

## Drive files seen while resolving names (not repo-linked in this audit)

A title search on Drive for “Oroboro” also listed files that were **not** cited from the 42 repositories in this pass (for example `Oroboro_Research_Submission.pdf` / `_November_2026.pdf`, `Oroboro_Conceptual_Overview.pdf`, `Project Oroboro: The Master Manuscript`, `Oroboro Memo`, `Oroboro_Consciousness_Framework.docx`, `oroboro_launcher_code.pdf`/`.txt`). Some of these have Markdown counterparts already in `Oroboro/consciousness-mapping/`. They were not added here, because the audit is repo-mention based and this commit does not sweep Drive at large. The research-submission Markdown is already in the Oroboro repo if that PDF is needed later.

## Access notes

- GitHub: connector and public clones worked. `gh auth status` was not logged in; that did not block the audit.
- Google Drive connector: authenticated and usable. Google Docs exported as Markdown. PDFs were readable as lossy text (including the counsel screen, the systems compare PDF, the mesh addendum, and the Concurrent 3-D PDF).
- Gemini / Meta AI / Grok share pages: fetched over HTTPS but did not yield conversation text (login or client-rendered apps). No fabricated transcripts were written.
- No Zenodo / arXiv / OSF / SSRN links to Caitlyn-authored deposits were found.

## Local working copy

Scratch files and clones used for the audit live on the box under `/workspace/oroboro-publication-audit/` (inventory, search extracts, fetched Drive text, and the files staged for this commit). They are not part of any other repository.
