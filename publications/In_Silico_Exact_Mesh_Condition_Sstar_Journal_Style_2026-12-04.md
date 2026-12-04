# In Silico Identification of an Exact Mesh Condition for Zero Colonization in a Metastatic Cascade Model

Caitlyn Connor Randels  
Independent Researcher  
caitlynrandels@gmail.com  

4 December 2026

## Abstract

Metastatic colonization emerges from interacting cellular and niche processes that are difficult to control with static interventions. We treat the cascade as a controllable dynamical system inside the Oroboro state-reduction framework and ask whether an exact condition exists that prevents colonization. A backward constraint-satisfaction search identifies a closed-loop mesh restabilization condition S* (hold weight \(W_{\rm hold}/J \ge 9\), rim-weave topology, Oasis gate fixed at 0.65). In paired forward simulations of a three-dimensional ecosystem (80,000 tanks), imposing S* from month 1 reduces the probability of an overt colony at month 120 from 18.73% (Wilson 95% CI 17.89–19.59) to 0.00% (0.00–0.05). S* alone produces containment (overt colonies eliminated, dormant reservoir increased). Adding nine candidate inputs converts the outcome to clearance. Late-start schedules restore colonization in proportion to delay. All results are internal to the model.

## 1. Introduction

Metastatic progression is shaped by clonal heterogeneity, phenotypic plasticity, and microenvironmental adaptation. Most computational models either remain reductionist or lack closed-loop control that can be inverted for exact conditions.

We use a state-reduction architecture in which independent parts are processed and recombined so the observable matches whole-system behavior. Within this model we identify an exact mesh condition sufficient for zero colonization and test it at scale. The contribution is the exact bound, the distinction between containment and clearance, and the large-scale paired validation.

## 2. Methods

The native Oroboro conjunctive pipeline (Genesis, Oasis gate, NaCl polarity mesh, mesh consensus, Dictator–Transcriber ledger, Levy weighting, Nexus, and damped reconciliation) was retained. A real-time closed-loop reconcile was added that, after every seating event, applies a Levy-weighted hold field and restabilizes each niche to the minimum-energy configuration that frustrates every occupied edge. Exhaustive search over occupancy patterns established the bound \(W_{\rm hold}/J = 9\).

Forward tests used a 24³ voxel ecosystem (seven organs, shared bloodstream, cilia-carpet tethers). Arms were paired on identical seeds, parameters, and shock schedules. Primary arms: baseline, S* from month 1, S* plus nine candidate inputs, and late-start ladders (months 12, 60, 108). A separate predator/carpet-damping stage was run on a ledger-on baseline. Statistics used Wilson and Clopper–Pearson intervals; accounting checks required whole-versus-parts identity and zero reconciliation failures. Five cancer types were simulated: colorectal, ER+ breast, lung, melanoma, and prostate.

## 3. Results

In the inverse verification (10,000 runs) the open-loop baseline produced 9.42% colonization; S* produced 0.00% with zero open-path checks.

In the 80,000-tank ecosystem:

| Arm | P(overt) | P(fully cleared) | Outcome class |
|-----|----------|------------------|---------------|
| Baseline | 18.73% [17.89, 19.59] | 52.76% | — |
| S* | 0.00% [0.00, 0.05] | 53.77% | Containment |
| Candidates only | 4.04% [3.63, 4.49] | 73.60% | Clearance |
| S* + candidates | 0.00% [0.00, 0.05] | 75.30% | Clearance |
| S* from month 12 | 0.60% | 53.67% | Containment |
| S* from month 60 | 6.41% | 53.39% | Containment |
| S* from month 108 | 11.44% | 53.16% | Containment |

*Table 1. Selected outcomes from the 80,000-tank forward run (Wilson 95% CIs where shown). Results are pooled across five cancer types.*

S* eliminated overt colonies but increased the dormant reservoir (containment). Adding the nine candidate inputs reduced both overt colonies and the reservoir (clearance). Residual overt probability rose monotonically with delayed activation of the closed loop.

The nine inputs applied at full dose in the clearance arms act on model channels (detachment −, colonization −, circulation clearance +, immune +, wake −). Combined with S* they convert containment into clearance across all five cancer types.

| Input | Channels acted on | Result when added to S* |
|-------|-------------------|-------------------------|
| ginsenoside Rg3 | detachment −, colonization −, circulation clearance +, permeability − | Contributes to clearance |
| artemisinin (DHA) | wake −, circulation clearance +, detachment −, colonization −, immune + | Contributes to clearance |
| curcumin | detachment −, colonization −, immune +, wake − | Contributes to clearance |
| astragalus APS | immune +, circulation clearance + | Contributes to clearance |
| EGCG | circulation clearance +, wake −, colonization −, detachment − | Contributes to clearance |
| mistletoe VA | immune + | Contributes to clearance |
| Manganese (Mn) | immune + | Contributes to clearance |
| Selenium (Se) | immune + | Contributes to clearance |
| Magnesium (Mg) | immune + | Contributes to clearance |

*Table 2. Nine inputs applied in the clearance arms and the model channels they affect.*

Clearance results by cancer type (S* + candidates arm, paired differences versus baseline):

| Cancer type | P(overt) baseline → S*+cand. | Δ P(fully cleared) | Δ dormant cells/tank |
|-------------|-------------------------------|---------------------|------------------------|
| Colorectal | 26.1% → 0% | +24.6 points | −0.80 |
| ER+ Breast | 14.8% → 0% | +20.8 points | −0.82 |
| Lung | 29.7% → 0% | +22.3 points | −0.41 |
| Melanoma | 18.7% → 0% | +23.1 points | −0.68 |
| Prostate | 4.4% → 0% | +21.9 points | −1.17 |

*Table 3. Clearance outcomes by cancer type under S* + the nine inputs. Overt colonies reach 0% in every type; fully-cleared probability rises and dormant-cell counts fall in every type.*

## 4. Discussion

The exact bound \(W_{\rm hold}/J = 9\) is a model-internal sufficiency condition for zero colonization when the closed loop operates from the first month. The distinction between containment and clearance shows that eliminating overt colonies is not equivalent to reducing the dormant reservoir; the latter requires the additional inputs. The clearance pattern holds across all five cancer types. Late-start results quantify the temporal window. The native pipeline remains the core; the real-time reconcile is an added control layer.

## 5. Conclusion

Inside the Oroboro metastatic cascade model, the mesh condition S* is sufficient for zero overt colonization. Forward validation on 80,000 tanks confirms the bound and separates containment from clearance. The clearance result is consistent across colorectal, ER+ breast, lung, melanoma, and prostate. Results are computational only.

## Data and code availability

All code, tables, charts, and provenance hashes:  
https://github.com/caitlynrandels-del/oroboro-inverse-backwards-run  
https://github.com/caitlynrandels-del/oroboro-forward-combined-run  
https://github.com/caitlynrandels-del/Oroboro-Unified-System  
