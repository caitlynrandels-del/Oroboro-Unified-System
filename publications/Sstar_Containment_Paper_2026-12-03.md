# Computational Identification and Forward Validation of Mesh Containment Condition S* for Zero Colonization in a Speculative Metastatic Cascade Model

**Combined Forward Ecosystem and Inverse Constraint-Satisfaction Runs Conducted 3 December 2026**

Caitlyn Connor Randels  
Independent Researcher  
caitlynrandels@gmail.com  

3 December 2026

> **SPECULATIVE COMPUTATIONAL MODELING ONLY. NO CLINICAL CLAIMS. NO MEDICAL ADVICE.**  
> All results are model outputs under assumed parameters. Traditional-medicine and mineral entries are model inputs with an assumed prior, not recommendations or evidence of benefit.

## Abstract

A backward constraint-satisfaction analysis of a native Oroboro metastatic cascade model identified a non-trivial mesh condition S* (closed-loop real-time reconcile with hold weight \(W_{\rm hold}/J \ge 9\), rim-weave topology, and Oasis gate pinned at 0.65) that is sufficient for zero colonization in the model. Forward validation on a bio-grounded 3D ecosystem tank (80,000 paired tanks across 10 arms) confirmed that imposing S* from month 1 reduced the probability of an overt colony at month 120 from 18.73% (baseline) to 0.00% (Wilson 95% CI [0.00%, 0.05%]). However, S* alone produced a hide/contain pattern (overt eliminated, dormant reservoir increased). Combination with nine wall-run candidate inputs (STUCK arm) converted the outcome to real clearance (purge: overt down, archive down, clearance up), elevating fully cleared probability by +22.54 percentage points versus baseline. Late-start ladders showed progressive loss of containment as the closed loop was delayed. A separate predator/carpet-damping stage on a ledger-on baseline confirmed that S* remains a containment (not clearance) mechanism even when an assumed engineered predator is added. All findings are internal to the speculative computational model.

**New assignment (3 December 2026 evening):** \(s\) is defined as any random variable. It may be drawn from any distribution required by the stage. The S* mesh condition remains a deterministic overlay; the random variable only affects the stochastic processes that feed the mesh.

## 1. Introduction

Prior forward parameter sweeps of the Oroboro metastatic cascade model (including a 1.21-million-run study across organotropism configurations) identified establishment-stage control and onset dependence as dominant determinants of dissemination, dormancy, and colonization outcomes within the model. Those studies left open the question of whether an exact, non-trivial condition exists that guarantees zero colonization under the model's rules. The present work, conducted 3 December 2026, addresses this by (i) a backward constraint-satisfaction inversion that solves for settings sufficient for a required end state of no colonies at month 120, and (ii) a large-scale forward combined run that imposes the resulting S* condition on a 3D ecosystem tank together with previously identified candidate inputs. A separate predator stage explores whether an assumed engineered predator can convert S* containment into clearance. The native Oroboro conjunctive pipeline remains the core loop; the new closed-loop reconcile is a labelled schematic addition in the inverse copy.

## 2. Methods

### 2.1 Inverse Constraint-Satisfaction Run

The inverse run copied the native model (Oroboro/research/metastasis-native) and earlier forward models without editing originals (provenance hashes recorded). A real-time closed-loop reconcile() was added that, each month and instantly after any seating event, streams hold entries, applies Levy-weighted containment field \(h_e = W_{\rm hold} \times\) occupants, and restabilizes the niche to the minimum-energy configuration that frustrates every occupied edge. Exhaustive search over occupancy patterns established the exact minimum \(W_{\rm hold}/J = 9\) (\(W_{\rm hold} \ge 8.991\)). Forward verification arms (paired seeds, Clopper-Pearson 95% CIs) tested native baseline, S*, stress settings, static rim weave, parameter cuts, and late-start timing. Whole-versus-parts decomposition and monthly accounting checks were required to pass.

### 2.2 Forward Combined Ecosystem Run

The bio-grounded 3D ecosystem engine (24³ tank, 7 organs, shared bloodstream, simultaneous monthly update, joint parameter sampling, Poisson shocks, cilia carpet) was used unchanged from the prior wall run. Paired design: identical seeds, base parameters, and shock schedules across arms; sponge OFF/ON; 5 cancer types. Adaptive stop at precision (Wilson 95% half-width ≤ 0.01 after ≥ 600 seeds/type; final 800 seeds/type). Ten arms: BASE (wall baseline), SSTAR (S* from month 1, \(W_{\rm hold}/J = 9.0\), Oasis 0.65), SSTAR_W8.9 (tightness check), GATE_ONLY, RIM_STATIC, STUCK (nine candidate inputs at full dose), SSTAR_STUCK, and three late-start ladders (loop from month 12, 60, 108). Total: 80,000 tanks. Hide-versus-purge classification and interaction tests were applied to paired differences.

### 2.3 Predator / Carpet-Damping Stage

A separate layer on the same engine introduced an assumed engineered predator, global or selective carpet signal damping, cubby containment, kill switch, alarm cascade, death-seeded spread, starvation, photothermal analog, and tropism decoy. All values are assumed analog parameters. Ledger coupling on (BASE_L baseline). Fixed size: 300 seeds/type × 5 types × sponge OFF/ON = 3,000 paired tanks per arm across 27 arms (81,000 tanks). Niche resolution simplified to organ level as documented in code. Reconciliation and mesh checks required to pass (0 failures).

## 3. Results

### 3.1 Inverse Run: Exact Bound and Verification

The exhaustive occupancy search established \(W^*/J = 9\) as the exact minimum for which every minimum-energy configuration frustrates every occupied edge. In forward verification, the native open-loop baseline produced 9.42% [8.85%, 10.01%] probability of any colony (10,000 runs). S* closed loop (\(W_{\rm hold} = 8.991\)) produced 0.00% [0.00%, 0.04%] with zero open-path colonization checks. The same zero result held under stress settings and with native Levy weights set to zero. Static rim weave with escapes closed also achieved zero colonization; reopening any escape route restored colonization. Late start of the closed loop restored colonization proportional to delay (0.10% at month 12 start; 7.54% at month 108 start). Parameter cuts such as barrier ≥ 0.55 or dormancy maintenance = 1.0 also achieved zero in the open loop, but the MILP under stated constraints returned the closed-loop S* solution.

### 3.2 Forward Ecosystem Run: S* Containment and Candidate Interaction

| Arm | P(overt) | P(fully cleared) | P(reservoir) | Class vs BASE |
|-----|----------|------------------|--------------|---------------|
| BASE | 18.73% [17.89, 19.59] | 52.76% [51.67, 53.85] | 43.43% [42.34, 44.51] | — |
| SSTAR | 0.00% [0.00, 0.05] | 53.77% [52.68, 54.87] | 46.23% [45.13, 47.32] | hide/contain |
| SSTAR_W8.9 | 0.00% [0.00, 0.05] | 53.77% [52.68, 54.87] | 46.23% [45.13, 47.32] | hide/contain |
| GATE_ONLY | 18.31% [17.48, 19.18] | 52.65% [51.55, 53.74] | 43.19% [42.11, 44.28] | n.s. overt |
| RIM_STATIC | 12.84% [12.12, 13.59] | 53.14% [52.04, 54.23] | 45.20% [44.11, 46.29] | hide/contain |
| STUCK | 4.04% [3.63, 4.49] | 73.60% [72.62, 74.55] | 24.77% [23.84, 25.73] | purge |
| SSTAR_STUCK | 0.00% [0.00, 0.05] | 75.30% [74.34, 76.23] | 24.70% [23.77, 25.66] | purge |
| LATE_12 | 0.60% [0.45, 0.79] | 53.67% [52.58, 54.77] | 46.25% [45.16, 47.34] | hide/contain |
| LATE_60 | 6.41% [5.90, 6.97] | 53.39% [52.29, 54.48] | 46.05% [44.96, 47.14] | hide/contain |
| LATE_108 | 11.44% [10.76, 12.15] | 53.16% [52.07, 54.25] | 45.51% [44.42, 46.61] | hide/contain |

Table 1. Main forward run outcomes (80,000 tanks; Wilson 95% CIs). Hide/contain = overt down with dormant archive up or flat; purge = overt down, archive down, clearance up.

Paired differences versus BASE (same seeds) showed SSTAR ΔP(overt) = −18.73 [−19.58, −17.87] points (stuck) but ΔP(fully cleared) only +1.01 points and dormant cells/tank +0.142. STUCK alone produced ΔP(overt) = −14.69 points and ΔP(fully cleared) = +20.84 points. SSTAR_STUCK matched SSTAR on overt (0%) while matching STUCK on clearance (+22.54 points fully cleared versus BASE). The interaction test (SSTAR_STUCK − SSTAR) − (STUCK − BASE) on overt was +14.69 points (stuck), confirming the combination is not purely additive for overt elimination. Late-start ladder: P(overt) rose monotonically with delay of the closed loop. Second-arrival establishment was 0% under SSTAR and SSTAR_STUCK. Mesh bookkeeping under SSTAR showed 0 open-path colonization tests and 0 occupied edges left locked after reconcile.

### 3.3 Predator Stage

On the ledger-on baseline (BASE_L: 19.83% P(overt)), the strongest clearance signal among immediate-start predators was PRED_CUBBY (+2.50 points fully cleared). PRED_LATE (release at month 61) produced the largest effect in the stage: ΔP(overt) = −12.77 points, ΔP(fully cleared) = +8.97 points, dormant −0.507 (all stuck). Carpet damping alone was harmful (CARPET_GLOBAL: overt +1.20, fully cleared −2.33). SSTAR_L still drove overt to 0.00% but remained hide/contain (reservoir up). Adding the base predator under S* (PRED_SSTAR) produced only a small trim of the held archive (+0.47 points fully cleared versus SSTAR_L) and did not convert containment into the real clearance seen in the main-run STUCK / SSTAR_STUCK arms. Escape occurred in 90.13% of tanks for escape arms (median month 31); resistance barely materialized.

## 4. Discussion

The inverse analysis demonstrates that, within the model's transition predicates and mesh rules, a closed-loop restabilization at the exact hold weight \(W_{\rm hold}/J = 9\) is a sufficient condition for zero colonization. The forward ecosystem run confirms that this condition, when imposed from the first month on the 3D tank, eliminates overt colonies with high precision. Critically, the hide-versus-purge classification shows that S* alone holds cells in a dormant reservoir rather than clearing them. Real clearance (archive reduction plus elevated full clearance) appears only when the nine candidate inputs are added, and the combination is super-additive for overt elimination. This distinction is model-internal and does not imply any biological mechanism or therapeutic strategy.

Late-start results quantify the cost of delay: even a 12-month delay allows a small but detectable residual overt probability, and later delays produce progressive loss of the guarantee. The predator stage, operating under different assumptions (organ-level resolution, ledger on, different seed count), shows that an assumed engineered predator can produce modest real clearance on the baseline but does not convert S* containment into clearance of comparable magnitude to the candidate-input combination. Global signal damping is consistently harmful in the model. All accounting checks (reconciliation, inversion symmetry, whole-versus-parts) passed in the reported arms, supporting internal consistency of the pipeline under the added schematic loop.

Limitations are extensive and intentional. The models are schematic; parameters for candidates, predators, and damping are assumed priors, not measured biology. Organ-level predator resolution is a documented simplification. Results do not transfer to any clinical or experimental setting. The native Oroboro components remain the core; the real-time reconcile is a labelled addition in the inverse copy. Future work within the same speculative framework could explore additional mesh topologies, variable hold weights under stress, or multi-agent interactions, always under the same no-clinical-claims constraint.

With the new assignment, \(s\) = any random variable may be substituted into any stochastic process feeding the mesh without altering the deterministic S* containment guarantee when the closed loop is active from month 1.

## 5. Conclusion

Within the speculative Oroboro metastatic cascade and 3D ecosystem models, the mesh condition S* identified by backward constraint satisfaction is sufficient for zero overt colonization when the closed loop operates from the first month. Forward validation on 80,000 tanks confirms this, while distinguishing containment from clearance. Combination with candidate inputs produces real clearance in the model; late start of the loop and carpet damping degrade outcomes. These results are model outputs only and carry no clinical implications. Full data, code, charts, and provenance are available in the public repositories oroboro-inverse-backwards-run and oroboro-forward-combined-run.

## Data and Code Availability

- Inverse run: https://github.com/caitlynrandels-del/oroboro-inverse-backwards-run
- Forward combined run (including predator stage): https://github.com/caitlynrandels-del/oroboro-forward-combined-run
- Related prior work: metastatic-cascade-analysis, oroboro-metastasis-wall, Oroboro/research/metastasis-native
- This paper: publications/ in Oroboro-Unified-System

All repositories are public. Speculative modeling only; no clinical claims.

---

*Prepared 3 December 2026 as a structured summary of research conducted within the preceding 36 hours. Speculative computational modeling only. Updated with \(s\) = any random variable assignment.*
