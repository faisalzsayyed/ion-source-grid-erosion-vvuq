# Ion Source Grid Erosion VVUQ
### Quantifying Facility Effects on Grid Service Life for Ground-to-Flight Correlation

**Colorado State University — M.Eng Aerospace Engineering — Independent Study — April 2026**

## Project Overview

Ground-test life predictions for electric propulsion (EP) systems can diverge from in-space performance because of **facility effects**: background neutral gas in the vacuum chamber causes charge-exchange (CEX) collisions that send low-energy ions back into the accelerator grid, producing erosion that does not happen in flight.

This project builds a three-phase Verification, Validation, and Uncertainty Quantification (VVUQ) pipeline for CEX back-sputtering of a molybdenum (Mo) grid in a xenon (Xe) broad-beam ion source. The goal is to put trust bounds on predicted grid service life and to separate **facility measurement uncertainty** from **physics model uncertainty**.

| Parameter | Value |
|---|---|
| System | Mo grid, Xe propellant, broad-beam ion source |
| Quantity of interest | Grid service life t_life |
| Uncertain inputs | Chamber pressure, wall temperature (facility); CEX cross-section, sputter coefficient (physics) |
| Phase I | Latin Hypercube Sampling, N = 1,000 |
| Phase II | One-at-a-time (OAT) tornado analysis |
| Phase III | Sobol global sensitivity, 10,240 Saltelli evaluations |
| Mean grid life | **17,304 hr**, 90% interval [12,896, 22,730] hr |
| Variance split | **Physics 86.1% · Facility 13.1%** |
| Additivity | ΣS₁ = 0.992 (near-additive) |
| Implementation | Python (SciPy `qmc.LatinHypercube`, Sobol/Saltelli) |

## Physics Chain

A fully traceable chain with no surrogates:

$$P_{ch} \rightarrow n_n \rightarrow R_{CEX} \rightarrow J_{back} \rightarrow \dot{m} \rightarrow t_{life}$$

- **Neutral density** from the ideal gas law: n_n = P / (k_B T_w)
- **Beam current** from Child-Langmuir space-charge-limited extraction (V_b = 1200 V, d = 1.0 mm)
- **CEX rate and back-current:** R_CEX = n_i · n_n · σ_CEX · v_b, J_back = e · R_CEX · L_CEX
- **Sputter yield** from a linear Yamamura approximation for Mo: Y(ε) = C₁(ε − ε_th)
- **Service life:** t_life = t_grid / ṙ, with t_grid = 0.5 mm erosion-to-failure thickness

Analytic sensitivities (∂t_life/∂n_n = −t_life/n_n, and likewise for C₁) serve as verification benchmarks for the sampled results.

## Stochastic Inputs

| Symbol | Nominal | Distribution | Category |
|---|---|---|---|
| P_ch | 5×10⁻⁵ Torr | Uniform ±10% | Facility |
| T_w | 300 K | Uniform ±5% | Facility |
| σ_CEX | 5×10⁻¹⁹ m² | Normal, 5% | Physics |
| C₁ | 1.33×10⁻³ atoms/ion/eV | Normal, 8% | Physics |

## Results

**Phase I: LHS baseline (N = 1,000)**

| Statistic | Hours |
|---|---|
| Mean | 17,304 |
| Std. dev. | 3,049 |
| Coefficient of variation | 17.6% |
| P05 / P50 / P95 | 12,896 / 16,971 / 22,730 |

**Phase II: OAT tornado (baseline 16,791 hr)**

| Rank | Input | Category | Swing (hr) | Share |
|---|---|---|---|---|
| 1 | C₁ | Physics | 8,552 | 45.6% |
| 2 | σ_CEX | Physics | 5,153 | 27.5% |
| 3 | P_ch | Facility | 3,392 | 18.1% |
| 4 | T_w | Facility | 1,679 | 9.0% |

**Phase III: Sobol indices (95% CI)**

| Input | S₁ | S_T |
|---|---|---|
| C₁ | 0.624 ± 0.066 | 0.632 |
| σ_CEX | 0.237 ± 0.039 | 0.243 |
| P_ch | 0.104 ± 0.027 | 0.107 |
| T_w | 0.026 ± 0.013 | 0.027 |
| Σ | 0.992 | 1.008 |

## Key Findings

- **Physics, not facility, dominates the uncertainty.** C₁ and σ_CEX together explain 86.1% of life-prediction variance, so dedicated Mo–Xe sputter-yield measurements at 200–500 eV are the highest-leverage experiment. Halving C₁ uncertainty would cut variance by about 47%.
- **Facility uncertainty is controllable.** Tightening chamber-pressure gauge calibration from ±10% to ±2% drops the facility contribution below 0.5% of variance.
- **The model is near-additive (ΣS₁ = 0.992).** OAT and Sobol rankings agree exactly, and a low-order polynomial chaos surrogate is justified for real-time life monitoring.

## Files

| File | Description |
|---|---|
| `ion-source-vvuq_report.pdf` | Full technical memorandum with figures and references |

## Tools

Python · SciPy · Latin Hypercube Sampling · Sobol sensitivity analysis · VVUQ · Electric propulsion
