# High-resolution figures — ref-coreRegIVA (ICASSP 2027 submission)

Supplementary figures for "Coreset-Based Subset Regression for Improved
Sensitivity in Multi-Subject fMRI Analyses".

## Fig. 1 — Overview of ref-coreRegIVA
A coreset of subjects is selected by weighted kernel herding (WKH), and reference-guided
regIVA-G is applied within this coreset using the Neuromark references. The resulting
sources are added to the references to form an enlarged regressor set, used to regress
the remaining subjects with either the Rayleigh quotient (ref-coreRegIVA-Ray) or the
difference-based objective (ref-coreRegIVA-D).

![](fig1/fig1_pipeline-overview.png)

## Fig. 2 — Temporal functional network connectivity (HC vs. SZ)
For each pair of the 53 components (ordered by domain: SC, AU, SM, VI, CC, DMN, CB),
the correlation between their time courses is computed for every subject. A two-sample
t-test then compares healthy controls (HC) and schizophrenia patients (SZ) for each pair,
on pooled data from four sites after site-effect correction. Color shows the t-statistic.
Upper triangle: all t-statistics. Lower triangle: significant t-statistics only
(p < 0.05, FDR-corrected).

| (a) Reference-guided regIVA-G — 97 tests | (b) ref-coreRegIVA-Ray — 127 tests | (c) ref-coreRegIVA-D — 126 tests |
|---|---|---|
| ![](fig2/fig2a_fnc_ref-regIVA-G.png) | ![](fig2/fig2b_fnc_ref-coreRegIVA-Ray.png) | ![](fig2/fig2c_fnc_ref-coreRegIVA-D.png) |

## Fig. 3 — Correlation with references (HC vs. SZ)
For each component (x-axis, grouped by domain), distribution across subjects of the
correlation between the estimated source and its Neuromark reference (y-axis), shown
separately for healthy controls (HC, green) and schizophrenia patients (SZ, red).
Blue star: significant two-sample t-test (p < 0.05). Red star: significant two-sample
KS test (α = 0.05). All tests are FDR-corrected.

(a) Reference-guided regIVA-G
![](fig3/fig3a_violin_ref-regIVA-G.png)

(b) ref-coreRegIVA-Ray
![](fig3/fig3b_violin_ref-coreRegIVA-Ray.png)

(c) ref-coreRegIVA-D
![](fig3/fig3c_violin_ref-coreRegIVA-D.png)
