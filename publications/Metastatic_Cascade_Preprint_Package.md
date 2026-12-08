# Metastatic Cascade Preprint Package

**Prepared:** 8 December 2026, 12:55 PM MT (America/Denver)  
**For:** Caitlyn Randels  
**Status:** Ready for preprint deposition. **Not yet deposited.** Nothing was submitted to bioRxiv, Zenodo, or OSF. No accounts, GitHub releases, or tags were created. This file is a checklist only.

Oroboro content is speculative computational modeling only. No clinical or operational claims.

## Sources reviewed

| Item | Location | Drive size | Page count |
|---|---|---|---|
| bioRxiv-style main manuscript, `Metastatic_Cascade_bioRxiv_Style_Randels_2026.pdf` | [Drive](https://drive.google.com/file/d/1oemAvTDNjGyeI8_UFkKQhXay1sP5tWDw/view) | 13,145 bytes | Not verified. The PDF binary could not be downloaded (anonymous request redirected to Google sign-in). The extracted text has no page-number markers. About 1,580 words. |
| Complete study with code, `Metastatic_Cascade_Complete_Study_with_Code_Randels_2026.pdf` | [Drive](https://drive.google.com/file/d/1OlvTYZIMGEumSyr22Mdq2uIpvbqe1BZT/view) | 105,102 bytes | Not verified for the same reason. Extracted text is 2,561 lines, about 14,700 words, and includes source code. One embedded paper (section 7) carries its own page numbers 1–15. |
| Code and earlier write-ups | [metastatic-cascade-analysis](https://github.com/caitlynrandels-del/metastatic-cascade-analysis) | — | — |
| Related ecosystem paper | [oroboro-metastasis-ecosystem](https://github.com/caitlynrandels-del/oroboro-metastasis-ecosystem) | — | — |
| Consciousness-mapping cascade notes | [Oroboro/consciousness-mapping](https://github.com/caitlynrandels-del/Oroboro/tree/main/consciousness-mapping) | — | — |

Drive also holds near-duplicates, not used as the submission files: `Metastatic_Cascade_Analysis_Main_Randels_2026.pdf` (12,896 bytes), `Metastatic_Cascade_Analysis_Randels_2026.pdf` (12,896 bytes), and two copies named `Metastatic_Cascade_Complete_Study_with_Code.pdf` (105,102 bytes each).

Both target PDFs were read through the signed-in Google Drive connector. Anonymous requests to the three Drive links in the metastatic-cascade-analysis README redirect to a Google sign-in page, so a public reader cannot open them.

## bioRxiv checklist

Guidance checked on the web on 8 December 2026: [bioRxiv FAQ](https://www.biorxiv.org/about/faq), [submission guide](https://www.biorxiv.org/submit-a-manuscript), and [submission help](https://submit.biorxiv.org/help/submissionhelp.dtl).

### Title (verbatim from the main PDF)

Computational Modeling of Post-Dissemination Dynamics in Metastatic Cancer: Effects of an Absorbent Intermediary Compartment on Dormancy and Colonization

### Abstract (verbatim from the main PDF)

The line immediately under the Conclusions paragraph is part of the front matter, before “1. Introduction”. It is included here.

> **Background.** Metastatic dissemination is inefficient: the majority of circulating tumor cells are lost, a minority persist in a dormant state, and few establish overt lesions. Computational models can systematically vary stages of the post-dissemination cascade to identify which parameters most strongly influence residual disease burden.
>
> **Methods.** A discrete-time stochastic agent-based model of the cascade (shedding, circulation, arrest, establishment, dormancy, reawakening, and overt colonization) was evaluated over a 120-month horizon. The study comprised 1,364,500 simulation runs and 14 parameter fits against publicly available metastatic datasets (primarily MSK-MET, with supporting inputs from MetMap 500, metsDB summary statistics, TCGA via cBioPortal, and SEER aggregate tables). An optional absorbent intermediary compartment (“sponge”), parameterized by capacity, permeability, and membrane gating, was introduced between circulating/dormant states and final reconciliation. Uncertainty was quantified by cluster bootstrap; significance was defined by non-overlapping 95% intervals under matched random seeds.
>
> **Results.** Incorporation of inter-patient heterogeneity in shedding rate, required for consistency with multi-organ patterns in MSK-MET, eliminated a prior systematic under-prediction of the dormant fraction (model 37.8% versus observed 36.1%). Activation of the sponge compartment reduced overt colonization from 17.1% to 13.5%, increased the residual hidden-cell pool from 21.7% to 32.4%, delayed median time to first overt lesion from 51 to 62 months, and lowered full elimination from 73.8% to 66.8% across five organotropism configurations. The sponge imposed an elimination ceiling of approximately 73–76% under the strongest single-parameter interventions; this ceiling was exceeded (reaching 98.6%) only when membrane gating was combined with elevation of the establishment threshold. No abrupt transition was observed at sponge saturation. Additional optional layers (immune exhaustion, secondary reseeding, tissue stiffness) produced measurable but configuration-dependent shifts.
>
> **Conclusions.** Within this computational framework, residual disease burden is governed primarily by tissue-level establishment and organ permissiveness, with an absorbent intermediary able to buffer circulating and dormant cells and thereby alter both the probability and timing of overt colonization. The results are model-derived and do not constitute clinical evidence.
>
> Speculative computational modeling only. Not a clinical protocol or claim of therapeutic efficacy.

No rewrite is proposed. Line wraps from the PDF text extract were joined within paragraphs; wording and numbers were not changed.

### Author and affiliation

- Author line in the main PDF: **Caitlyn C. Randels**, **Independent Researcher**, November 2026.
- Submission form: author Caitlyn C. Randels (the PDF uses the middle initial; `CITATION.cff` uses Caitlyn Connor Randels). Affiliation: Independent Researcher.
- bioRxiv’s submission guide says authors must register and supply an affiliation “so there is an entity providing oversight we can contact in the event concerns are raised about research misconduct.” The form can also ask for an institutional email or domain.
- Risk, not a published rule in the guide: in August 2026 a sole-author submission was declined with a statement that bioRxiv requires an organizational affiliation, and a later reply asked for a principal investigator at an established institution. That requirement is not in the current Submission Guide or FAQ. Treat Independent Researcher as what the PDF states, and expect the affiliation field to be scrutinized. If bioRxiv declines on that basis, Zenodo or OSF Preprints can host the same files.

### Subject category

Only one subject area can be selected.

| Rank | Category | Why |
|---|---|---|
| Recommended | **Systems Biology** | The contribution is a discrete-time stochastic model of a biological cascade, with parameter sweeps and an optional compartment. It is not a new experiment and not a sequence or omics pipeline. |
| Runner-up | **Cancer Biology** | The topic is metastatic dissemination, dormancy, and colonization, and that is the reader community. The risk is that screeners expect experimental or patient-level cancer biology, which this manuscript says it does not provide. |
| Third | Bioinformatics | bioRxiv welcomes computational papers that are full research articles with methods and results. Bioinformatics is a poorer label here because the work is not an analysis pipeline on sequence data. |

### Article type

**New Results.** bioRxiv defines New Results as an advance in a field, Confirmatory Results as largely replicating published work, and Contradictory Results as replicating approaches but not supporting the earlier result. This manuscript reports new simulation results from its own model.

### Files

| Upload slot | File | Note |
|---|---|---|
| Main manuscript | `Metastatic_Cascade_bioRxiv_Style_Randels_2026.pdf` | One PDF with text. No figures or tables were found in the extracted text. No References section. |
| Supplemental | `Metastatic_Cascade_Complete_Study_with_Code_Randels_2026.pdf` | Complete study with breakdowns and key code. See issues below before using it as-is. |

bioRxiv posts supplemental files as submitted. The simplest path is one main PDF plus the supplement as a separate file.

### License choice (distribution license for the preprint, separate from the MIT code license)

Authors keep copyright. Options bioRxiv lists:

| Option | Effect |
|---|---|
| **CC BY** (recommended) | Anyone may share, reuse, remix, or adapt, with credit. Matches the open MIT code license. |
| CC BY-NC | Same, but not for commercial purposes. |
| CC BY-ND | Share unchanged, with credit. No remixing. |
| CC BY-NC-ND | Unchanged, non-commercial, with credit. |
| CC0 | Public domain. No credit required. |
| No reuse | Reuse needs the author’s permission. |

Recommended for the preprint: **CC BY**. The code remains MIT. Do not put MIT on the manuscript license menu; MIT is a software license.

### Declarations already in the main PDF

| Declaration | Present? | Text |
|---|---|---|
| Author | Yes | Caitlyn C. Randels |
| Affiliation | Yes | Independent Researcher |
| Abstract | Yes | Structured Background / Methods / Results / Conclusions |
| Data and code availability | Yes, but no URL | “Simulation code, parameter tables, and summary outputs are available in the associated repository.” Closing note: code and full analysis files are in the associated GitHub repository under the MIT License, and a complete archive is provided as supporting material. |
| Competing interests | Yes | “The author declares no competing interests.” |
| Funding | Yes | “This work received no external funding.” |
| Speculative-modeling disclaimer | Yes | Under the abstract and again in the footer: “Speculative computational modeling only. Not a clinical protocol or claim of therapeutic efficacy.” |

### Screening expectations

bioRxiv screens for plagiarism, non-scientific content, inappropriate article types, and material that could endanger health. It does not peer-review. Out-of-scope types include hypotheses without new data, reviews, and tool announcements without data.

Computational papers are welcome if they are full research papers with methodological details and results. A purely computational or speculative model can still be screened closely. The main PDF already states limitations: sponge parameters are unmeasured assumptions; no molecular mechanisms; public data used only as aggregate site frequencies and summary statistics; results do not support clinical inference. Keep that language. Do not add clinical claims.

bioRxiv also asks authors to describe generative-AI use in the manuscript if it was used for writing, and says AI tools must not be listed as authors. No such statement is in the main PDF. If AI tools helped write it, add a short methods or acknowledgments sentence before submitting. Do not invent one.

Once posted, a bioRxiv preprint gets a DOI and cannot be removed. It can be withdrawn, with a withdrawal statement. bioRxiv strongly recommends posting on only one preprint server, and says manuscripts already on another preprint server will not be posted. Deposit on bioRxiv first if that is the preferred record. Use Zenodo for the code archive, not as a second preprint of the same manuscript, unless bioRxiv declines it.

## Issues found

### Main PDF

1. **No repository URL** in Data and Code Availability. Suggested addition, not applied: `https://github.com/caitlynrandels-del/metastatic-cascade-analysis`.
2. **No References section.** The text names MSK-MET, MetMap 500, metsDB, TCGA via cBioPortal, and SEER, but does not cite them.
3. **No figures or tables** in the extracted text.
4. **“Interventions”** appears in the abstract and results (“strongest single-parameter interventions”, “combined gating and establishment interventions”). In context these are parameter settings, and the discussion says the results do not support therapeutic recommendation. Optional softening, not applied: “single-parameter settings”.
5. The copy of the main manuscript inside the complete-study PDF differs in two small ways: it adds the subtitle “A Discrete-Time Stochastic Simulation Study Informed by Public Metastatic Datasets”, and it omits the speculative-modeling sentence that sits under the standalone abstract and the closing MIT / supporting-material sentence. Use the standalone bioRxiv-style PDF as the main file.

### Complete-study PDF (proposed supplement)

1. It begins by pasting the repository README, including the 27 November 2026 note that `metastatic_cascade_model.py` is **superseded**, and broken Markdown links split across lines.
2. Section 2, “Determinants of Metastatic Dissemination, Dormancy, and Colonization”, is credited **“Author: Pip Window (prepared for Caitlyn Connor Randels)”**.
3. Section 4, “Sponge and Layer Effects in a Calibrated Model”, is the known stub. It says “Full manuscript text extracted from the PDF (50 pages)” and then inserts a bracketed placeholder instead of that text. The same stub is `metastatic-cascade-analysis/Sponge_and_Layer_Effects_in_a_Calibrated_Metastatic_Cascade_Model.md` (243 words).
4. Section 2’s conclusions say: “Therapies acting upstream of dormancy lose the vast majority of their therapeutic potential if delayed beyond 1.5 years post-dissemination, whereas direct dormant-cell clearance offers an extended therapeutic window.” That is clinical-sounding. The later prevention-paper limitations section says the perturbations are abstract model parameters, not therapies. Soften or qualify that sentence before uploading this compilation as a supplement.
5. The appendix reprints code headed **SUPERSEDED (2026-11-27)**.
6. One availability statement in the embedded prevention paper says code is “held by the author on a local workstation and are available on request,” which conflicts with the public GitHub repository and the MIT license.

Recommendation: submit the standalone bioRxiv-style PDF as the main manuscript. Use the complete-study PDF as supplement only after removing the stub placeholder, fixing the Pip Window author line, and softening the therapies sentence. Otherwise attach the public GitHub repository as the code location and do not upload the compilation until those items are fixed.

### Repositories

| Check | Result |
|---|---|
| `metastatic-cascade-analysis/LICENSE` | Present. MIT License, Copyright (c) 2026 Caitlyn Randels. |
| `oroboro-metastasis-ecosystem/LICENSE` | Present. MIT License, Copyright (c) 2026 Caitlyn Randels. |
| `Oroboro/LICENSE` (covers `consciousness-mapping/`) | Present. MIT License, Copyright (c) 2026 caitlynrandels-del. |
| `Oroboro-Unified-System/LICENSE` | Present. MIT License, Copyright (c) 2026 Caitlyn Randels. Restored in commit `1d7debe` on 8 December 2026, 12:16 PM MT. |
| README PDF links in `metastatic-cascade-analysis` | The three Drive links are present. They are not publicly readable: anonymous requests redirect to Google sign-in. GitHub links in the same README (`Oroboro`, `consciousness-mapping`, `oroboro-relay`, `epilepsy-sim`, `metastasis-native`) returned HTTP 200. Local links (`metastatic_cascade_model.py`, `papers/v1`–`v5/view.html`, `v4_Run_Summary.md`, `papers/README.md`) exist in the repo. |
| `CITATION.cff` | Present in metastatic-cascade-analysis. Title is the repository name, not the paper title. Author: Caitlyn Connor Randels. No affiliation, no license field. |
| `.zenodo.json` | Not present in the cloned repos. |
| GitHub releases / tags | None on metastatic-cascade-analysis, oroboro-metastasis-ecosystem, or Oroboro-Unified-System. |

Consciousness-mapping cascade material (`Oroboro_Metastasis_Relational_Simulation_Paper.md`, `Oroboro_Metastasis_Architecture_Testbed.md`, `Sponge_Absorption_Mechanic.md`, `Metastasis_HeatTrace_CaseStudy.md`, `v4_Metastasis_Run_Summary.md`) is related background. It is not the bioRxiv main manuscript. The consciousness-mapping README still says papers v1–v5 PDF/Word “are staged to go into” metastatic-cascade-analysis `papers/`. Those folders contain page-image SVGs and text, not the PDF binaries.

## Other outlets

### Zenodo, via a GitHub release (not done)

Zenodo’s GitHub integration archives each new GitHub release and mints a DOI. Linking the accounts and turning the repository on are login steps on Zenodo. A published Zenodo record cannot be deleted.

Steps for Caitlyn:

1. Sign in to Zenodo and open the GitHub integration. Link the GitHub account.
2. Enable `caitlynrandels-del/metastatic-cascade-analysis`. Prefer testing on the Zenodo sandbox first.
3. Optionally add `.zenodo.json` at the repository root. If both `.zenodo.json` and `CITATION.cff` exist, Zenodo uses only `.zenodo.json`. Keep `CITATION.cff` anyway, because GitHub uses it for the citation box.
4. Update `CITATION.cff` so the title is the paper title, the author matches the PDF (Caitlyn C. Randels), and affiliation is Independent Researcher. Set the type to a publication/preprint if the record is the paper; leave it as software if the record is the code.
5. Create a GitHub release (this creates a tag). Zenodo then archives that release.
6. If the PDFs should be in the Zenodo record, upload them on the Zenodo deposit, or attach them to the GitHub release. The Drive copies are not public.

Suggested `.zenodo.json` (draft only; not committed to the code repo):

```json
{
  "title": "Computational Modeling of Post-Dissemination Dynamics in Metastatic Cancer: Effects of an Absorbent Intermediary Compartment on Dormancy and Colonization",
  "upload_type": "publication",
  "publication_type": "preprint",
  "creators": [
    {
      "name": "Randels, Caitlyn C.",
      "affiliation": "Independent Researcher"
    }
  ],
  "description": "Speculative computational modeling only. Not a clinical protocol or claim of therapeutic efficacy.",
  "access_right": "open",
  "license": "cc-by-4.0"
}
```

Do not put a DOI in `.zenodo.json`. Zenodo mints it.

Direct Zenodo REST API, without a GitHub release: create a personal token with `deposit:write` and `deposit:actions`, `POST https://zenodo.org/api/deposit/depositions`, upload files with `PUT` to the returned `links.bucket` URL, then publish with `POST .../actions/publish`. Publishing is permanent.

### OSF Preprints (not done)

1. Sign in to OSF.
2. Start a preprint on OSF Preprints (or a subject preprint service hosted there).
3. Upload the main PDF and, if cleaned, the supplement.
4. Enter title, abstract, author, affiliation Independent Researcher, and license.
5. Submit for the provider’s moderation if that service moderates.

OSF has an API that can create preprints (`POST https://api.osf.io/v2/preprints/`) with a personal token. That still needs her OSF login/token, and moderation may follow.

bioRxiv has no public submission API. Its API is read-only for posted metadata. Submission is the web Author Area at [submit.biorxiv.org](https://submit.biorxiv.org).

## What a launcher or script could automate, and what needs her login

| Action | Can a script do it? | Needs her login? |
|---|---|---|
| Assemble this checklist and metadata | Yes. Done here. | No |
| Download the Drive PDFs for upload | Only with a signed-in Drive connection. Anonymous download failed. | Yes, to share the files publicly or download them |
| Create a GitHub release or tag | Technically yes, with a GitHub token. **Not authorized and not done.** | Token belongs to her |
| Add `.zenodo.json` or edit `CITATION.cff` in metastatic-cascade-analysis | Not done. That repo is outside the authorized commit scope. | She would approve a commit there |
| Zenodo deposit via REST API | Yes, with a personal Zenodo token. Can stop before publish. | Yes, to create the token and to publish |
| Zenodo via GitHub release | The archive happens after she enables the integration and a release exists. | Yes |
| OSF preprint via API | Yes, with an OSF token, as a draft or submission depending on the provider. | Yes |
| bioRxiv submission | No public submission API. | Yes. She must log in, fill metadata, upload files, choose license, and approve the proof. |

## Exact steps Caitlyn must do herself for bioRxiv

1. Download `Metastatic_Cascade_bioRxiv_Style_Randels_2026.pdf` from Drive while signed in.
2. Decide whether to fix the missing repository URL and missing references before upload. Optional: change “interventions” to “parameter settings”.
3. Decide whether the complete-study PDF is clean enough to be the supplement. Recommended: fix the stub in section 4, the “Pip Window” author line, and the “Therapies…” sentence first.
4. Create or sign in to an account at [submit.biorxiv.org](https://submit.biorxiv.org).
5. Submit a new manuscript. Paste the title and abstract above, verbatim.
6. Author: Caitlyn C. Randels. Affiliation: Independent Researcher. Be ready for an institutional-email or affiliation check.
7. Article category: New Results. Subject area: Systems Biology (runner-up Cancer Biology).
8. License: CC BY, unless she prefers a narrower option.
9. Funding: none.
10. Upload the main PDF. Upload the supplement separately if she wants it included.
11. Review the converted PDF in the proof queue and approve it. Approval is required.
12. Do not also post the same manuscript as a preprint on Zenodo or OSF unless bioRxiv declines it.

## Blockers

- bioRxiv submission requires her login and her proof approval. No submission API.
- The Drive PDFs are not anonymously accessible, so the README links do not work for the public.
- The complete-study PDF contains a stub, a non-author credit (“Pip Window”), superseded-code banners, and one clinical-sounding therapies sentence.
- Page counts of both PDFs were not verified from the binary.
- Independent Researcher affiliation may be questioned; this is a screening risk, not a stated ban in the current guide.
