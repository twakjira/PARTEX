<div align="center">

# PARTEX

---

### Confidence-based seismic reliability of a scoured bridge pier under partial exchangeability with multi-source validation tests

<a href="https://twakjira.github.io/PARTEX/" target="_blank" rel="noopener noreferrer"><img alt="Project page" src="https://img.shields.io/badge/PROJECT-PAGE-blue?style=for-the-badge"></a>
<img alt="Paper under review" src="https://img.shields.io/badge/PAPER-UNDER%20REVIEW-red?style=for-the-badge">
<a href="#data"><img alt="Data sources" src="https://img.shields.io/badge/DATA-SOURCES-brightgreen?style=for-the-badge"></a>

<a href="https://www.ai4riselab.com" target="_blank" rel="noopener noreferrer">Tadesse G. Wakjira</a>

*Under Review*

</div>

---

## Overview

Numerical models of safety critical systems are validated against tests of components and subsystems, and the complete system is rarely tested. PARTEX relates the untested system to the subsystem tests in location and to all tests in variation. The resulting bound of the failure probability has a proved coverage probability without a prior distribution. For a reinforced concrete bridge pier on a pile group, the confidence level that pile yielding satisfies the performance objective decreases from 0.93 to 0.76 when pile group tests provide the location of the soil factor.

<p align="center"><img src="docs/assets/fig01_overview.jpg" width="820" alt="Overview of the method"></p>

Under a shift of 1.0 between the test levels, the proposed bound has a coverage probability of 0.954, compared with 0.694 for the exchangeable bound. A Bayesian model with the same formulation reaches this coverage probability only under a uniform prior.

The result tables and an interactive figure viewer are on the <a href="https://twakjira.github.io/PARTEX/" target="_blank" rel="noopener noreferrer">project page</a>.

## Status

The code and the simulation results will be released on acceptance.

## Contributions

| | Element |
|---|---|
| M1 | Model factors. The ratio of the measured to the calculated response is quantified for the column, the soil, and the scour depth from 19 validation tests. |
| M2 | Partial exchangeability. The model factor of the untested system has the mean of the subsystem tests and the variance of all tests. |
| M3 | Prediction interval. A Student interval with a proved coverage probability, without a prior distribution. |
| M4 | Departure of the system. The coverage probability under a shift or a larger variance of the system is given in closed form. |
| M5 | Simultaneous statement. The intervals are propagated through 19,680 time history analyses to the confidence level of satisfying a performance objective at every scour depth. |
| M6 | Record uncertainty. The finite number of ground motion records is included through a calibrated likelihood bound. |

## Results

Smallest coverage probability for pile yielding at a nominal level of 0.90.

| Method | No shift | Shift of 0.57 | Shift of 1.0 |
|---|---:|---:|---:|
| **Proposed bound, tests grouped by level** | **0.972** | **0.960** | **0.954** |
| Bayesian, level means, uniform prior | 0.982 | 0.968 | 0.964 |
| Bayesian, level means, half normal prior | 0.977 | 0.924 | 0.876 |
| Exchangeable bound, all tests pooled | 0.962 | 0.895 | 0.837 |
| Bayesian, all tests pooled, uniform prior | 0.980 | 0.914 | 0.858 |
| Bayesian, all tests pooled, half normal prior | 0.969 | 0.890 | 0.798 |
| Exchangeable bound, single piles only | 0.969 | 0.870 | 0.694 |
| Bayesian, single piles only, uniform prior | 0.982 | 0.898 | 0.737 |
| Bayesian, single piles only, half normal prior | 0.973 | 0.864 | 0.673 |

Confidence level that pile yielding satisfies the objective, by scour depth in pile diameters.

| Formulation | 0 | 0.5 | 1 | 2 |
|---|---:|---:|---:|---:|
| Exchangeable | 0.93 | 0.89 | 0.83 | 0.57 |
| **Partially exchangeable** | **0.76** | **0.70** | **0.60** | **0.08** |
| Exchangeable, record uncertainty included | 0.83 | 0.73 | 0.59 | 0.23 |
| **Partially exchangeable, record uncertainty included** | **0.52** | **0.34** | **0.16** | **0.00** |

## Data

| Source | Use |
|---|---|
| Column and bridge shake table tests (<a href="https://doi.org/10.1061/(asce)1084-0702(2008)13:2(173)" target="_blank" rel="noopener noreferrer">Johnson et al. 2008</a>, <a href="https://doi.org/10.1061/(asce)st.1943-541x.0000790" target="_blank" rel="noopener noreferrer">Saiidi et al. 2013</a>, <a href="https://doi.org/10.2208/jsceja.65.196" target="_blank" rel="noopener noreferrer">Matsumoto et al. 2009</a>) | Column model factor |
| Pile and pile group tests (<a href="https://doi.org/10.1007/s11440-024-02521-7" target="_blank" rel="noopener noreferrer">Wang et al. 2025</a>, <a href="https://doi.org/10.1061/(asce)be.1943-5592.0001799" target="_blank" rel="noopener noreferrer">Zhou et al. 2021</a>, <a href="https://doi.org/10.1016/j.oceaneng.2024.118886" target="_blank" rel="noopener noreferrer">He et al. 2024</a>) | Soil model factor |
| Tests with scour (<a href="https://doi.org/10.1002/eqe.2489" target="_blank" rel="noopener noreferrer">Wang et al. 2015</a>, <a href="https://doi.org/10.1016/j.oceaneng.2024.118886" target="_blank" rel="noopener noreferrer">He et al. 2024</a>) | Scour model factor |
| <a href="https://www.jackwbaker.com/PEER_gms.html" target="_blank" rel="noopener noreferrer">PEER Transportation Research Program ground motion sets (Baker et al. 2011)</a> | Earthquake records and hazard |

## Citation

```bibtex
@article{wakjira2026partex,
  title   = {Confidence-based seismic reliability of a scoured bridge
             pier under partial exchangeability with multi-source
             validation tests},
  author  = {Wakjira, Tadesse G.},
  journal = {Under Review},
  year    = {2026}
}
```

## Authors

<a href="https://www.ai4riselab.com" target="_blank" rel="noopener noreferrer">Tadesse G. Wakjira</a> (<a href="https://github.com/twakjira" target="_blank" rel="noopener noreferrer">@twakjira</a>), AI4RISE Lab

## Development

Developed by the <a href="https://www.ai4riselab.com" target="_blank" rel="noopener noreferrer">AI4RISE Lab</a>.
