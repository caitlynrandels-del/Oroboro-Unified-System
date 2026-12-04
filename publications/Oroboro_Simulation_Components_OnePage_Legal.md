# Oroboro Metastatic Cascade Simulation — Component Breakdown

**Single-page reference · Computational model components only · 4 December 2026 · Caitlyn Connor Randels**

## 1. Oroboro Conjunctive Pipeline (core loop)

| Component | Role |
|-----------|------|
| Genesis | Origin identity; all histories mirror back to primary |
| Oasis gate | Salience threshold (pinned at 0.65 under S*) |
| NaCl polarity mesh | Locked vs frustrated edges; hold field h_e = W_hold × occupants |
| Mesh consensus + rim-weave | Odd-cycle topology; restabilization to min-energy frustrated state |
| Dictator–Transcriber | Ledger of events and transcripts |
| Levy weighting | Hold weight applied to occupied edges |
| Nexus | Registers, archives, and telemeters state |
| Delta reconciliation | Damped monthly accounting; whole ≡ sum of parts |
| PrinciplesGate | Constraint enforcement |

## 2. S* Containment Condition (exact bound)

Closed-loop real-time reconcile from month 1 · W_hold/J ≥ 9 (exact minimum) · rim-weave topology · Oasis gate fixed at 0.65. Sufficient for zero open-path colonization when active from start. Late start restores colonization proportional to delay.

## 3. Spatial Engine

| Element | Specification |
|---------|---------------|
| Tank | 24³ voxels |
| Organs | 7 (liver, lung, bone, brain, peritoneum, skin, lymph) |
| Circulation | Shared bloodstream |
| Tethers | Cilia-carpet phase-locked organ-to-organ links |
| Sponge | Optional absorbent intermediary compartment (OFF/ON) |
| Update | Simultaneous monthly; Poisson shocks; joint parameter sampling |

## 4. Cancer Types and Primary Arms

| Item | Description |
|------|-------------|
| Cancer types | Colorectal · ER+ Breast · Lung · Melanoma · Prostate |
| BASE | Open-loop wall baseline |
| SSTAR | S* closed loop from month 1 |
| STUCK | Nine candidate inputs at full dose (no S*) |
| SSTAR_STUCK | S* + nine candidates (clearance arm) |
| Late-start | S* loop from month 12 / 60 / 108 |
| Predator stage | Assumed engineered predator + carpet damping (separate ledger-on run) |

## 5. Nine Candidate Inputs (clearance set)

| Input | Primary channels acted on |
|-------|---------------------------|
| ginsenoside Rg3 | detachment − · colonization − · circ. clearance + · permeability − |
| artemisinin (DHA) | wake − · circ. clearance + · detachment − · colonization − · immune + |
| curcumin | detachment − · colonization − · immune + · wake − |
| astragalus APS | immune + · circ. clearance + |
| EGCG | circ. clearance + · wake − · colonization − · detachment − |
| mistletoe VA | immune + |
| Manganese (Mn) | immune + |
| Selenium (Se) | immune + |
| Magnesium (Mg) | immune + |

## 6. Outcome Definitions and Key Results

| Metric | Definition / Result under S* + candidates |
|--------|-------------------------------------------|
| Overt colony | Visible colony at month 120 → 0% (all types) |
| Fully cleared | No overt, dormant, or sponge-held cell → 75.30% pooled |
| Dormant reservoir | At least one dormant/sponge-held cell → reduced (purge) |
| Hide/contain | Overt down, archive flat or up (S* alone) |
| Purge / clearance | Overt down + archive down + clearance up (S* + candidates) |
| Scale | 80,000 paired tanks (forward) · 10,000 (inverse verification) |

Public repositories: oroboro-inverse-backwards-run · oroboro-forward-combined-run · Oroboro-Unified-System · Oroboro/research/metastasis-native
