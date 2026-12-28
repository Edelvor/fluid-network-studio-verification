# Fluid Network Studio verification benchmark set

Fifty-three benchmark cases for pipe network solvers. Forty-seven have a cited reference value, the
value computed by [Fluid Network Studio](https://www.fluidnetworkstudio.com), the deviation and a pre-declared acceptance band.
The other six compare the software with published measurements: one its settling-slurry screen, and five its steam solver.
Version 1.2, 29 December 2026, solved on Fluid Network Studio engine 1.1.3.

This repository holds data only: the case table and this description. It is maintained by Haimi
Jordaan, the developer of Fluid Network Studio, so the computed values come from the software's
own solver. The solver itself is not open source. The full report, with the method and the
discussion of every deviation, is on Zenodo.

- **Report and data on Zenodo:** https://doi.org/10.5281/zenodo.22080506 (all versions)
- **Interactive version, solved live:** https://www.fluidnetworkstudio.com/verification

The Zenodo record still holds version 1.0, with 31 cases. Version 1.2 follows there.

## The case table

`fluid-network-studio-verification-cases.csv` has one row per case:

| Column | Meaning |
|---|---|
| `case_id` | Stable identifier |
| `title` | What the case is |
| `group` | The section it sits in on the verification page |
| `reference_class` | Where the reference value comes from (below) |
| `comparison_leg` | `same-family`, `cross-code` or `measured` (below) |
| `unit` | Unit of both values |
| `reference_value` | The reference (empty for the measured-data cases) |
| `computed_value` | What Fluid Network Studio computes (for a measured-data case, the median ratio) |
| `abs_deviation` | The absolute difference |
| `rel_deviation_pct` | The difference as a percentage of the reference |
| `acceptance_band_pct` | The band the case must stay inside, declared in advance |
| `within_band` | `yes` when it does, `n/a` for a measured-data case, which has no band |
| `description` | The problem, in a sentence or two |

## Where the reference values come from

| Class | Cases | Leg |
|---|---|---|
| Published worked example | 3 | same-family |
| Published table | 1 | cross-code |
| Closed-form analytical solution | 24 | same-family |
| Separate reference implementation | 5 | same-family |
| Independent engine (OWA-EPANET 2.2) | 2 | same-family |
| Independent engine (NASA GFSSP, published example) | 4 | cross-code |
| Independent engine (US DOE Steam System Modeler, published test values) | 1 | cross-code |
| Published worked example (another method) | 1 | cross-code |
| Published element coefficient | 4 | cross-code |
| Published textbook network benchmark | 1 | same-family |
| Published limiting correlation (von Karman fully rough limit) | 1 | cross-code |
| Published measurements | 6 | measured |

The OWA-EPANET 2.2, NASA GFSSP and Steam System Modeler comparisons are independent checks, and the published classes
are as good as their publications.

The separate reference implementation, and the code that evaluates the closed-form references,
were written by the same author as the solver. They catch coding errors, but they are not
third-party checks.

## Two legs, never pooled

- **Same-family** (35 cases): the reference shares the solver's formulation. Largest deviation
  0.32%.
- **Cross-code** (12 cases): a different numerical method or an independently published
  correlation or table. Largest deviation 2.61%.

Each row also names who produced its reference value (`source_label`: a published worked example, other
software, a closed form, an element coefficient, the author's separate implementation or measured data)
and the engine version it was solved on (`engine_version`).

Every compared case is inside its band. These are verification: they check that the software solves
its equations correctly. The measured-data cases are validation, in neither leg and in neither
maximum. The software's value over the measured one, as a median and a range with no pass mark:
steam-measured-steelworks 1.074 (1.002 to 1.076), steam-measured-well-line 1.667 (1.667 to 1.667), steam-measured-tanker-coil 0.984 (0.709 to 1.135), steam-measured-small-pipes 1.052 (0.734 to 2.095), steam-measured-large-main 1.286, slurry-measured-deposition 0.800 (0.658 to 0.953).

## Citing it

See `CITATION.cff`, or cite the Zenodo record: Jordaan, H. (2026). *Verification of Fluid Network Studio: 53 benchmark cases against closed-form solutions, published data, OWA-EPANET 2.2 and NASA GFSSP*
(Version 1.2). Zenodo. https://doi.org/10.5281/zenodo.22080506

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.
