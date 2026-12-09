# HSPG2 & VDR in Colorectal Adenocarcinoma (COAD): Case-Control Genetics and Transcriptomic Pathway Analysis

A translational bioinformatics workflow combining primary wet-lab PCR-RFLP genotyping data with machine learning feature selection and Gene Set Enrichment Analysis (GSEA) to evaluate **HSPG2 (Perlecan)** and **VDR (Vitamin D Receptor)** in Colorectal Adenocarcinoma (COAD).

---

## Project Overview

1. **Primary Wet-Lab Case-Control Cohort (`01_hspg2_cohort_association.ipynb`):**
   - Evaluates the *HSPG2* *BamHI* restriction site polymorphism (`TT`, `TG`, `GG` genotypes) in a Pakistani case-control cohort (`n = 149`: 89 COAD cases, 60 healthy controls).
   - Performs automated Hardy-Weinberg Equilibrium (HWE) testing, Fisher's exact tests, and Odds Ratio (95% CI) calculations across codominant, dominant, recessive, and allelic genetic models, generating an Odds Ratio forest plot (`hspg2_forest_plot.png`).

2. **Public Transcriptomic AI/ML & Pathway Discovery (`02_coad_random_forest_gsea.ipynb`):**
   - Evaluates genome-wide expression in a 585-sample human Colorectal Adenocarcinoma cohort (**NCBI GEO: `GSE39582`**) using a balanced **Random Forest** classifier (`scikit-learn`) with 5-fold cross-validation.
   - Ranks global gene importance, tracks the predictive ranking of **HSPG2** and **VDR**, and performs pre-ranked **KEGG Pathway Enrichment (`gseapy`)** to identify dysregulated extracellular matrix and signaling networks.

---

## Repository Structure

```text
HSPG2-COAD-Genetics-and-Transcriptomics/
├── README.md                                  # Project overview, methods, and key findings
├── 01_hspg2_cohort_association.ipynb          # Wet-lab HSPG2 BamHI statistics & forest plot
├── 02_coad_random_forest_gsea.ipynb           # GSE39582 Random Forest & KEGG GSEA pipeline
├── hspg2_bamhi_association_results.csv        # Summary table of ORs, 95% CIs, and p-values
├── hspg2_forest_plot.png                      # Odds Ratio forest plot across genetic models
├── top15_coad_genes.png                       # Top predictive genes from Random Forest
└── coad_kegg_pathways.png                 # Enriched KEGG pathways dot plot
```

Key Findings
1. HSPG2 BamHI Case-Control Association
Hardy-Weinberg Equilibrium (Controls): p = 0.0003

Dominant Model (TT+TG vs. GG): OR = 0.69 (95% CI: 0.33–1.42), p = 0.3631

Recessive Model (TT vs. TG+GG): OR = 0.71 (95% CI: 0.37–1.37), p = 0.3198

Allelic Model (T vs. G): OR = 0.72 (95% CI: 0.45–1.15), p = 0.1893

Interpretation: No statistically significant single-SNP association was observed in this preliminary cohort (p > 0.05), underscoring the need for larger sample sizes and transcriptomic pathway-level evaluation.

2. COAD Transcriptomic Feature Ranking & KEGG GSEA (GSE39582)
- **Classification Performance (5-Fold CV):** Achieved a **ROC-AUC of 1.000 ± 0.000** separating **566 COAD tumors** from **19 non-tumoral controls** in `GSE39582` using a class-balanced Random Forest classifier (`top15_coad_genes.png`).
- **HSPG2 & VDR Gene-Level vs. Pathway-Level Context:** Individual Random Forest feature weights ranked **VDR** at `#7,732` (`importance = 0.0`) and **HSPG2** at `#20,658` (`importance = 0.0`) due to tree-splitting dominance by canonical tumor drivers across ~21,000 genes. Pre-ranked **KEGG Pathway Enrichment (`gseapy`, `KEGG_2021_Human`)** (`coad_kegg_pathways.png`) captures broader extracellular matrix (ECM) and colorectal cancer signaling networks beyond single-gene variance.


Tools & Libraries
Language: Python 3 (Google Colab)

Bioinformatics & Data: GEOparse, gseapy (KEGG_2021_Human), pandas, numpy

Statistics & Machine Learning: scipy.stats, scikit-learn (RandomForestClassifier)

Visualization: matplotlib, seaborn

Author
Sameen Khalid — MPhil in Biotechnology | Computational Biology & Bioinformatics
