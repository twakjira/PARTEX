<div align="center">

# PARTEX

---

### Confidence-based seismic reliability of scoured bridge piers under partial exchangeability with multi-source validation tests

<a href="https://twakjira.github.io/PARTEX/" target="_blank" rel="noopener noreferrer"><img alt="Project page" src="https://img.shields.io/badge/PROJECT-PAGE-blue?style=for-the-badge"></a>
<img alt="Paper under review" src="https://img.shields.io/badge/PAPER-UNDER%20REVIEW-red?style=for-the-badge">
<a href="#data"><img alt="Data sources" src="https://img.shields.io/badge/DATA-SOURCES-brightgreen?style=for-the-badge"></a>

<a href="https://www.ai4riselab.com" target="_blank" rel="noopener noreferrer">Tadesse G. Wakjira</a>

*Under Review*

</div>

---

## Overview

Numerical models of safety-critical systems are commonly validated against component-level and subsystem-level tests alone. PARTEX formulates the untested system as partially exchangeable with these tests, where its model error has the mean of the subsystem-level tests and the pooled variance of all tests. The prediction limits require no prior distribution and maintain their nominal level for any offset between the test levels when the estimation variances of the tests are equal. In contrast, when two subsystem-level tests are pooled with 20 component-level tests, an unfavorable offset of one between-test standard deviation reduces the coverage probability from 0.95 to 0.80. A closed-form critical offset shows when pooling the test levels is beneficial. For two reinforced concrete bridge piers on scoured pile groups, the confidence levels of satisfying the performance objective without scour are 0.50 and 0.80 with two small-scale pile group tests, compared with 0.83 and 0.89 under exchangeability. Five additional full-scale tests, including three pile groups, increase these levels to 0.86 and 0.94 under partial exchangeability. All five results are within the prediction intervals obtained before these tests were included.

<p align="center"><img src="docs/assets/fig01_overview.jpg" width="820" alt="Overview of the method"></p>

The result tables and an interactive figure viewer are on the <a href="https://twakjira.github.io/PARTEX/" target="_blank" rel="noopener noreferrer">project page</a>.

## Status

The code and the simulation results will be released on acceptance.

## Contributions

| | Element |
|---|---|
| M1 | Model factors. The ratio of the measured to the calculated response is quantified for the column, the soil, and the scour depth from 24 sources of test data, including full-scale pile group tests. |
| M2 | Partial exchangeability. The model factor of the untested system has the mean of the subsystem-level tests and the pooled variance of all tests. |
| M3 | Prediction interval. An interval based on the Student t distribution without a prior distribution. The nominal level is proved for equal estimation variances of the tests, and the coverage probability is computed exactly for known unequal variances. |
| M4 | Departure of the system. The coverage probability is obtained for a system that departs from the tests and for test levels pooled under an offset, based on the noncentral t distribution. A prediction limit for a bounded offset gives the critical offset in closed form, below which component-level tests improve the predicted mean. |
| M5 | Simultaneous confidence level. The intervals are propagated through 70,880 time history analyses of two piers to the confidence level of satisfying a performance objective at each scour depth. |
| M6 | Sampling uncertainty of the records. The finite number of ground motion records is included using a calibrated profile likelihood bound. |
| M7 | Additional tests. The value of an additional component-level or subsystem-level test is given in closed form. |

## Results

Coverage probability of the prediction limit at a nominal level of 0.95 when two subsystem-level tests are pooled with component-level tests, for an unfavorable offset between the test levels in between-test standard deviations.

| Tests | Offset of 0.5 | Offset of 1 | Offset of 2 |
|---|---:|---:|---:|
| **Proposed limit, any number of tests** | **0.950** | **0.950** | **0.950** |
| Pooled, 3 component-level tests | 0.928 | 0.914 | 0.922 |
| Pooled, 5 component-level tests | 0.917 | 0.887 | 0.857 |
| Pooled, 7 component-level tests | 0.910 | 0.866 | 0.794 |
| Pooled, 10 component-level tests | 0.903 | 0.843 | 0.717 |
| Pooled, 20 component-level tests | 0.891 | 0.803 | 0.574 |

Minimum coverage probability for pile yielding of the bounds at a confidence level of 0.90 and of the 0.95 quantiles of the Bayesian models.

| Method | No offset | Offset of 0.57 | Offset of 1.0 |
|---|---:|---:|---:|
| **Proposed bound, tests grouped by level** | **0.972** | **0.960** | **0.954** |
| Bayesian, level means, flat prior of the mean | 0.982 | 0.968 | 0.964 |
| Bayesian, level means, normal prior of the mean | 0.977 | 0.924 | 0.876 |
| Exchangeable bound, all tests pooled | 0.962 | 0.895 | 0.837 |
| Bayesian, all tests pooled, flat prior of the mean | 0.980 | 0.914 | 0.858 |
| Bayesian, all tests pooled, normal prior of the mean | 0.969 | 0.890 | 0.798 |
| Exchangeable bound, single piles only | 0.969 | 0.870 | 0.694 |
| Bayesian, single piles only, flat prior of the mean | 0.982 | 0.898 | 0.737 |
| Bayesian, single piles only, normal prior of the mean | 0.973 | 0.864 | 0.673 |

Confidence level that pile yielding satisfies the objective, by scour depth in pile diameters, with the critical scour depth at a confidence level of 0.89. The rows with sampling uncertainty include the finite number of ground motion records.

| Pier and formulation | 0 | 0.5 | 1 | 2 | Critical depth |
|---|---:|---:|---:|---:|---:|
| First pier, exchangeable | 0.91 | 0.87 | 0.81 | 0.55 | 0.42 |
| First pier, exchangeable, same tests pooled | 0.92 | 0.88 | 0.78 | 0.50 | 0.35 |
| **First pier, partially exchangeable** | **0.76** | **0.64** | **0.50** | **0.04** | **none** |
| First pier, exchangeable, with sampling uncertainty | 0.83 | 0.71 | 0.59 | 0.27 | none |
| First pier, exchangeable, same tests pooled, with sampling uncertainty | 0.82 | 0.68 | 0.54 | 0.18 | none |
| **First pier, partially exchangeable, with sampling uncertainty** | **0.50** | **0.40** | **0.14** | **0.00** | **none** |
| First pier, exchangeable, with full-scale tests | 0.96 | 0.92 | 0.86 | 0.66 | 0.82 |
| **First pier, partially exchangeable, with full-scale tests** | **0.96** | **0.90** | **0.82** | **0.54** | **0.54** |
| First pier, exchangeable, with full-scale tests and sampling uncertainty | 0.90 | 0.80 | 0.66 | 0.40 | 0.05 |
| **First pier, partially exchangeable, with full-scale tests and sampling uncertainty** | **0.86** | **0.74** | **0.60** | **0.24** | **none** |
| Second pier, exchangeable | 0.97 | 0.95 | 0.93 | 0.87 | 1.82 |
| Second pier, exchangeable, same tests pooled | 0.98 | 0.96 | 0.94 | 0.86 | 1.78 |
| **Second pier, partially exchangeable** | **≥0.96** | **0.92** | **0.88** | **0.72** | **0.84** |
| Second pier, exchangeable, with sampling uncertainty | 0.89 | 0.81 | 0.79 | 0.71 | 0.07 |
| Second pier, exchangeable, same tests pooled, with sampling uncertainty | 0.90 | 0.80 | 0.78 | 0.68 | 0.04 |
| **Second pier, partially exchangeable, with sampling uncertainty** | **0.80** | **0.76** | **0.60** | **0.28** | **none** |
| Second pier, exchangeable, with full-scale tests | 0.98 | 0.98 | 0.96 | 0.90 | 2.11 |
| **Second pier, partially exchangeable, with full-scale tests** | **0.98** | **0.96** | **0.94** | **0.86** | **1.69** |
| Second pier, exchangeable, with full-scale tests and sampling uncertainty | 0.94 | 0.88 | 0.86 | 0.76 | 0.41 |
| **Second pier, partially exchangeable, with full-scale tests and sampling uncertainty** | **0.94** | **0.84** | **0.82** | **0.72** | **0.22** |

## Data

| Source | Use |
|---|---|
| Column and bridge shake table tests (<a href="https://doi.org/10.7277/jmfv-y580" target="_blank" rel="noopener noreferrer">Schoettler et al. 2015</a>, <a href="https://doi.org/10.1061/(asce)1084-0702(2008)13:2(173)" target="_blank" rel="noopener noreferrer">Johnson et al. 2008</a>, <a href="https://doi.org/10.1061/(asce)st.1943-541x.0000790" target="_blank" rel="noopener noreferrer">Saiidi et al. 2013</a>, <a href="https://doi.org/10.2208/jsceja.65.196" target="_blank" rel="noopener noreferrer">Matsumoto et al. 2009</a>) | Column model factor |
| Pile and pile group tests (Reese 1986, FHWA/RD-85/106, <a href="https://doi.org/10.1007/s11440-024-02521-7" target="_blank" rel="noopener noreferrer">Wang et al. 2025</a>, <a href="https://doi.org/10.1061/(asce)be.1943-5592.0001799" target="_blank" rel="noopener noreferrer">Zhou et al. 2021</a>, <a href="https://doi.org/10.1016/j.oceaneng.2024.118886" target="_blank" rel="noopener noreferrer">He et al. 2024</a>, <a href="https://doi.org/10.1061/(asce)1090-0241(2005)131:1(103)" target="_blank" rel="noopener noreferrer">Rollins et al. 2005</a>, <a href="https://scholarsarchive.byu.edu/etd/605" target="_blank" rel="noopener noreferrer">Walsh 2005</a>, <a href="https://scholarsarchive.byu.edu/etd/405" target="_blank" rel="noopener noreferrer">Christensen 2006</a>) | Soil model factor |
| Tests with scour (<a href="https://doi.org/10.1007/s11440-024-02521-7" target="_blank" rel="noopener noreferrer">Wang et al. 2025</a>, <a href="https://doi.org/10.1002/eqe.2489" target="_blank" rel="noopener noreferrer">Wang et al. 2015</a>, <a href="https://doi.org/10.1016/j.oceaneng.2024.118886" target="_blank" rel="noopener noreferrer">He et al. 2024</a>) | Scour model factor |
| <a href="https://www.jackwbaker.com/PEER_gms.html" target="_blank" rel="noopener noreferrer">PEER Transportation Research Program ground motion sets (Baker et al. 2011)</a> | Earthquake records and hazard |

## Citation

```bibtex
@article{wakjira2026partex,
  title   = {Confidence-based seismic reliability of scoured bridge
             piers under partial exchangeability with multi-source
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
