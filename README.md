# Exploratory Gene Expression Mini-Project: GSE89116 (Breast Cancer vs. Normal)

A beginner bioinformatics learning project built in Google Colab using public microarray data from **GSE89116** (38 samples: 29 Tumor vs. 9 Normal across early- and late-onset breast cancer / normal samples, platform `GPL6884`).

## Overview
- **Data & Preprocessing:** Pulled `GSE89116` via `GEOparse`, grouped samples into Tumor vs. Normal, mapped probe IDs to gene symbols via `GPL6884`, and averaged duplicate probes per gene (`25,439` genes × `38` samples).
- **Differential Expression:** Computed `log2` fold change, Welch's t-test p-values, and Benjamini-Hochberg FDR to inspect upregulated and downregulated genes.
- **Visualizations:** Saved a volcano plot (`volcano_plot.png`) highlighting top upregulated genes and a row-z-scored clustered heatmap (`top20_heatmap.png`) of the top 20 differentially expressed genes.
- **Pathway Exploration:** Submitted the top 10 upregulated genes (`COPA`, `PPAPDC1A`, `PKMYT1`, `NUP50`, `TPI1`, `ATAD2`, `PARP1`, `GBA`, `CDC2L5`, `C1orf155`) to **Enrichr** to explore associated biological pathways and processes (such as metabolism, cell-cycle/DNA-damage checkpoints, and vesicle transport).

## Limitations & Learning Notes
- Built as a quick exploratory learning exercise on a small dataset (`n = 38`, unequal Tumor vs. Normal sample counts, and combined early/late-onset groups); results show statistical association in this cohort rather than causal proof or clinical biomarker validation.
