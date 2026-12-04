# In Silico Containment and Clearance of Metastatic Colonization under Multi-Scale Relational Control: Architecture, Exact Bounds, and Large-Scale Validation of the Oroboro Framework

Caitlyn Connor Randels  
Independent Researcher  
caitlynrandels@gmail.com  

4 December 2026

> **SPECULATIVE COMPUTATIONAL MODELING ONLY. NO CLINICAL CLAIMS. NO MEDICAL ADVICE.**  
> All results are internal model outputs under assumed schematic parameters.

## Abstract

Tumor progression and metastatic escape are characterized by clonal heterogeneity, phenotypic plasticity, and microenvironmental adaptation that routinely defeat static single-target interventions. We formulate metastatic dissemination as a controllable dynamical system within the Oroboro state-reduction and relational simulation framework. Independent cellular and niche parts are processed under a conjunctive pipeline (Genesis origin, Oasis salience gate, NaCl polarity mesh, mesh consensus, Dictator–Transcriber ledger, Levy weighting, Nexus registration, and damped delta reconciliation) and recombined so that the observable outcome matches whole-system processing. A backward constraint-satisfaction inversion identifies an exact mesh condition S* (closed-loop real-time restabilization with hold weight \(W_{\rm hold}/J \ge 9\), rim-weave topology, Oasis gate fixed at 0.65) that is sufficient for zero colonization. Forward validation on a bio-grounded three-dimensional ecosystem (80,000 paired tanks) reduces the probability of an overt colony at month 120 from 18.73% (Wilson 95% CI 17.89–19.59) under baseline conditions to 0.00% (0.00–0.05). S* alone produces containment (hide/contain: overt elimination with dormant-reservoir expansion). Combination with nine candidate inputs yields true clearance (purge). Late-start ladders and a separate predator/carpet-damping stage quantify the cost of delay and confirm that S* remains a containment rather than clearance operator. All results are internal to the speculative computational model; no clinical claims are made. Code, data tables, charts, and provenance hashes are publicly available.

## 1. Introduction

**1.1 Clinical and biological context.** Metastasis accounts for the majority of solid-tumor mortality. Somatic mutation, non-genetic plasticity, immune evasion, and stromal/vascular niches generate evolutionary trajectories that escape fixed regimens.

**1.2 Limits of prior models.** Reductionist molecular models, coarse population ordinary differential equations, and conventional agent-based simulations typically lack simultaneous multi-scale relational consistency, closed-loop mesh control, and exact identifiability of containment conditions.

**1.3 Thesis and contributions.** We show that a state-reduction architecture with real-time mesh restabilization unifies molecular-to-tissue dynamics sufficiently to identify an exact condition (S*) that guarantees zero colonization inside the model and, when combined with additional candidate operators, produces clearance. The work supplies (i) an exact bound obtained by backward constraint satisfaction, (ii) large-scale paired forward validation, (iii) a hide-versus-purge classification that distinguishes containment from clearance, and (iv) a fully reproducible public codebase.

## 2. Model Architecture and Mathematical Formulation

**2.1 Multi-scale state representation.**
- Intracellular/relational scale: NaCl polarity mesh (locked versus frustrated edges), odd-cycle rim weave, Levy-weighted hold field \(h_e = W_{\rm hold} \times\) occupants.
- Cellular scale: circulating, arrested, dormant, and overt states; Oasis salience gate (threshold 0.65); PrinciplesGate.
- Tissue scale: 24³ voxel tanks with seven organ compartments, shared bloodstream, cilia-carpet tethers, optional absorbent “sponge” intermediary.

**2.2 Dynamical equations and stochasticity.** Discrete-time monthly updates combine Poisson shocks, joint parameter sampling, and deterministic mesh restabilization. Transition predicates are abstracted for backward reachability. Treatment/candidate operators enter as multiplicative or additive perturbations to shedding, establishment, or clearance rates. The variable \(s\) is defined as an arbitrary random variable that may be substituted into any stochastic process feeding the mesh; the S* condition remains a deterministic overlay.

**2.3 Control and optimization engine.** Objective: zero overt colonies at month 120 subject to accounting identity (whole-system ≡ sum of parts). Method: backward constraint satisfaction over occupancy patterns yielding the exact bound \(W_{\rm hold}/J = 9\), followed by forward model-predictive imposition of the closed-loop reconcile. Uncertainty is propagated by paired seed design and Wilson/Clopper–Pearson intervals.

## 3. Data Ingestion, Calibration and Identifiability

Publicly available aggregate datasets (MSK-MET primary, MetMap 500, metsDB, TCGA via cBioPortal, SEER) were used for earlier parameter fits (1.21-million-run cascade study). The present work operates on the resulting calibrated schematic model; no patient-specific multi-omics or imaging streams are ingested. Structural identifiability of the hold-weight bound was established by exhaustive enumeration of occupancy patterns. Practical identifiability is demonstrated by the tightness ladder (zero breaches only at \(W_{\rm hold}/J = 9\)) and by seed-half stability of all reported effects. A companion comparison against public MSK-MET records is available but remains outside the core S* claim.

## 4. In Silico Experiments and Mechanism of Containment

**4.1 Baseline and resistance benchmarks.** Untreated and open-loop arms reproduce overt colonization rates of 9–19% (native and ecosystem scales).

**4.2 Counterfactual and adaptive regimens.** S* imposed from month 1 eliminates open-path colonization checks. Late-start ladders (months 12, 60, 108) produce a monotonic rise in residual overt probability. Candidate-input arms (STUCK) alone reduce overt probability and elevate clearance; the combination S*+STUCK is super-additive for overt elimination while converting the outcome class from hide/contain to purge.

**4.3 Emergent mechanisms.** Containment arises because every occupied niche edge is forced into the frustrated state, blocking the colonization predicate. Clearance requires additional operators that reduce the dormant archive. Predator and carpet-damping stages confirm that an assumed engineered predator trims but does not convert S* containment into clearance of comparable magnitude.

## 5. Validation across Model Archetypes

Validation consists of (i) exact bound verification under native and stress parameters, (ii) 80,000-tank paired forward ecosystem runs with adaptive precision stopping (final Wilson half-width ≤ 0.0094), (iii) whole-versus-parts bit-identity checks, and (iv) inversion-symmetry and monthly reconciliation audits (zero failures). No held-out clinical cohorts or in-vitro/in-vivo concordance studies are claimed. Stress tests under elevated shedding, exit probability, and delayed loop activation are reported.

## 6. Clinical Translation, Safety and Governance

No clinical translation is asserted. Safety considerations internal to the model include the explicit distinction between containment and clearance, the documented cost of delayed intervention, and the observation that global signal damping can worsen outcomes. All code, parameter files, analysis tables, charts, and provenance hashes are public. Dataset representation is limited to publicly available aggregate statistics; no equity or regulatory claims are made.

## 7. Limitations and Future Work

The models are schematic. Candidate, predator, and damping parameters are assumed priors, not measured biology. Organ-level predator resolution is a documented simplification. Host-wide physiology, microbiome, and rare structural variants are unmodeled. Runtime scales to tens of thousands of tanks on modest hardware but is not real-time clinical decision support. Roadmap items that remain inside the speculative framework include additional mesh topologies, variable hold weights under stress, multi-agent interactions, and further comparison against public aggregate datasets.

## 8. Appendices (Technical and Reproducibility Package)

**Appendix A.** Complete notation for the conjunctive pipeline, mesh energy functional \(E = \sum J_e F_e - \sum h_e F_e\), and the exact bound \(W_{\rm hold}/J = 9\).

**Appendix B.** Arm definitions, seed design, Wilson and Clopper–Pearson intervals, hide-versus-purge classification rules, and interaction-test results.

**Appendix C. Public repositories:**
- https://github.com/caitlynrandels-del/oroboro-inverse-backwards-run
- https://github.com/caitlynrandels-del/oroboro-forward-combined-run
- https://github.com/caitlynrandels-del/Oroboro-Unified-System
- https://github.com/caitlynrandels-del/metastatic-cascade-analysis
- https://github.com/caitlynrandels-del/Oroboro/tree/main/research/metastasis-native

All materials are released under the standing disclaimer: speculative computational modeling only; no clinical claims.

---

*Prepared 4 December 2026. Speculative computational modeling only.*
