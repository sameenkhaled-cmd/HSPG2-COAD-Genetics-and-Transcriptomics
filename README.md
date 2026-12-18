# HSPG2 BamHI Case-Control Association in Colorectal Cancer

**Author:** Sameen Khalid, MPhil in Biotechnology

## Overview

This repository reanalyses genotype data from the author's MPhil thesis (2019-2021) on the *HSPG2* BamHI restriction-site polymorphism in colorectal cancer, using Python (Google Colab).

- **Cohort:** Pakistani case-control study, n = 149 (89 colorectal cancer cases and 60 non-CRC controls), genotyped by PCR-RFLP (genotypes `TT`, `TG`, `GG`).
- **Analysis** (`01_hspg2_cohort_association.ipynb`): Hardy-Weinberg equilibrium (HWE) testing in cases and controls, Fisher's exact tests and odds ratios (95% CI) under codominant, dominant, recessive and allelic models, and an odds-ratio forest plot.

## Results (G allele as effect allele, TT as reference)

Genotype counts:

| Group | TT | TG | GG |
|---|---|---|---|
| Cases (n = 89) | 29 | 23 | 37 |
| Controls (n = 60) | 15 | 15 | 30 |

| Model | Comparison | OR (95% CI) | p (Fisher) |
|---|---|---|---|
| Codominant | GG vs TT | 0.64 (0.29-1.39) | 0.3243 |
| Codominant | TG vs TT | 0.79 (0.33-1.93) | 0.6514 |
| Dominant | GG+TG vs TT | 0.69 (0.33-1.42) | 0.3631 |
| Recessive | GG vs TG+TT | 0.71 (0.37-1.37) | 0.3198 |
| Allelic | G vs T | 0.72 (0.45-1.15) | 0.1893 |

95% confidence intervals use the log odds ratio with 0.5 added to each cell in the standard error. The full table is in `hspg2_bamhi_association_results.csv`.

![Odds-ratio forest plot](hspg2_forest_plot.png)

**No statistically significant association** was observed under any model (all p > 0.05).

### Quality control: Hardy-Weinberg equilibrium

Genotype counts deviate from Hardy-Weinberg equilibrium in controls (p = 0.0003) and in cases (p = 6.2 x 10^-6), with fewer heterozygotes than expected (controls: 15 observed vs about 28 expected; cases: 23 observed vs about 44 expected). This may reflect genotyping misclassification (for example incomplete restriction digestion), population structure or the small sample. The cause was not investigated, so the association results should be interpreted cautiously.

## Limitations

- Small sample (limited by COVID-19 restrictions), with no adjustment for covariates such as age and sex.
- Hardy-Weinberg deviation in both groups (above), which lowers confidence in the genotype data. The allelic model additionally assumes Hardy-Weinberg equilibrium.
- Results show association, not mechanism, and are descriptive.

## Repository Structure

```text
HSPG2-COAD-Genetics-and-Transcriptomics/
├── README.md
├── 01_hspg2_cohort_association.ipynb       # HWE, Fisher's exact tests, odds ratios and forest plot
├── hspg2_bamhi_association_results.csv     # ORs, 95% CIs and p-values
└── hspg2_forest_plot.png                   # Odds-ratio forest plot
```

## How to Run

Open `01_hspg2_cohort_association.ipynb` in Google Colab and choose Runtime, then Run all. The genotype counts are entered in the notebook, so no external data are needed.

## Tools

Python 3 (Google Colab); numpy, pandas, scipy.stats, matplotlib.

## Related Projects

- [Predicting mismatch-repair status in colorectal cancer from gene expression (GSE39582)](https://github.com/sameenkhaled-cmd/mmr_prediction_gse39582), archived at [10.5281/zenodo.25368718](https://doi.org/10.5281/zenodo.25368718)
- [TCGA-COAD tumour vs normal classifier](https://github.com/sameenkhaled-cmd/tcga-coad-tumour-classifier)

## Acknowledgements

The analysis code was developed with the assistance of an AI assistant (Claude). The author ran the analysis, checked the outputs and is responsible for the work.
