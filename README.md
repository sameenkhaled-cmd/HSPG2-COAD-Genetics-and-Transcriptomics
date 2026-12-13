# HSPG2 Case-Control Genetics and Colorectal Cancer Transcriptomics (GSE39582)

**Author:** Sameen Khalid, MPhil in Biotechnology

## Overview

This repository contains two analyses on colorectal cancer, written in Python (Google Colab):

1. **HSPG2 BamHI case-control association** (`01_hspg2_cohort_association.ipynb`)
   - Evaluates the *HSPG2* BamHI restriction-site polymorphism (genotypes `TT`, `TG`, `GG`) in a Pakistani case-control cohort (n = 149: 89 colorectal cancer cases and 60 non-CRC controls), genotyped by PCR-RFLP.
   - Performs Hardy-Weinberg equilibrium (HWE) testing, Fisher's exact tests and odds ratios (95% CI) across genetic models, and draws an odds-ratio forest plot.

2. **Public transcriptomic machine learning and pathway analysis** (`02_coad_random_forest_gsea.ipynb`)
   - Uses the 585-sample colorectal cancer expression dataset **GEO GSE39582** to train a class-balanced random forest (`scikit-learn`, 5-fold cross-validation) separating tumour from non-tumoural samples.
   - Reports the random-forest importance of *HSPG2* and *VDR*, and runs pre-ranked KEGG pathway enrichment (`gseapy`) to examine extracellular-matrix and signalling pathways.

## Key Findings

### 1. HSPG2 BamHI case-control association (G allele as effect allele)

Genotype counts:

| Group | TT | TG | GG |
|---|---|---|---|
| Cases (n = 89) | 29 | 23 | 37 |
| Controls (n = 60) | 15 | 15 | 30 |

| Model | Comparison | OR (95% CI) | p |
|---|---|---|---|
| Dominant | GG+TG vs TT | 0.69 (0.33-1.44) | 0.3631 |
| Recessive | GG vs TT+TG | 0.71 (0.37-1.37) | 0.3198 |
| Allelic | G vs T | 0.72 (0.45-1.15) | 0.1893 |

- **No statistically significant association** was observed (all p > 0.05). The full table is in `hspg2_bamhi_association_results.csv`.
- **Quality control:** genotype counts deviate from Hardy-Weinberg equilibrium in controls (p = 0.0003) and in cases (p ≈ 6 × 10⁻⁶), with fewer heterozygotes than expected (controls: 15 observed vs about 28 expected; cases: 23 observed vs about 44 expected). This may reflect genotyping misclassification (for example incomplete restriction digestion), population structure or the small sample, so the association results should be interpreted cautiously.

### 2. Transcriptomic analysis (GSE39582)

- A class-balanced random forest separated **566 tumours from 19 non-tumoural samples** (5-fold CV ROC-AUC 1.000 ± 0.000). This is an easy, well-separated task, used here to benchmark the pipeline rather than as a biomarker claim.
- *HSPG2* and *VDR* had random-forest importance of 0.0, so the classifier did not use them.
- Pre-ranked KEGG enrichment (`gseapy`, `KEGG_2021_Human`) is shown in `coad_kegg_pathways.png`. No claim is made about whether *HSPG2* or *VDR* belong to the enriched pathways.

## Limitations

- Small case-control sample (limited by COVID-19 restrictions), unadjusted for covariates such as age and sex.
- Hardy-Weinberg deviation in both groups (see above), which undermines confidence in the genotype data.
- The transcriptomic classifier addresses an easy task (tumour vs non-tumoural, 566 vs 19 samples), uses a single cohort and platform, and has no external validation.
- Results show association, not mechanism.

## Repository Structure

```text
HSPG2-COAD-Genetics-and-Transcriptomics/
├── README.md
├── 01_hspg2_cohort_association.ipynb       # HSPG2 BamHI statistics and forest plot
├── 02_coad_random_forest_gsea.ipynb        # GSE39582 random forest and KEGG enrichment
├── hspg2_bamhi_association_results.csv     # ORs, 95% CIs and p-values
├── hspg2_forest_plot.png                   # Odds-ratio forest plot
├── top15_coad_genes.png                    # Top random-forest genes
└── coad_kegg_pathways.png                  # Enriched KEGG pathways
```

## How to Run

1. Open either notebook in Google Colab.
2. Choose Runtime → Run all. Notebook 02 needs an internet connection to download GSE39582 from GEO.

## Tools

Python 3 (Google Colab); pandas, numpy, scipy.stats, scikit-learn (`RandomForestClassifier`), GEOparse, gseapy (`KEGG_2021_Human`), matplotlib, seaborn.

## Reference

-Marisa, Laetitia, et al. "Gene expression classification of colon cancer into molecular subtypes: characterization, validation, and prognostic value." PLoS medicine 10.5 (2013): e1001453.
## Acknowledgements

The analysis code was developed with the assistance of an AI assistant (Claude). The author ran the analysis, checked the outputs and is responsible for the work.
