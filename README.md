# Alternative RNA Splicing Across Pathologic Stages in TCGA Breast Cancer

**Project 4 | Computational Biology · Cancer Genomics · Transcriptomics**  
**Author:** N. Hamsa Nandini Reddy  
**Analysis environment:** Google Colab / Python  

## Research question
Which alternative RNA-splicing events show differences in Percent Spliced In (PSI) distributions across pathologic tumour stages I–IV in the TCGA-BRCA cohort, after applying minimum stage-specific sample requirements and controlling the false-discovery rate?

## Overview
This project analyses event-level PSI values from TCGA SpliceSeq for the TCGA breast invasive carcinoma (TCGA-BRCA) cohort. It performs data validation and quality control, describes seven alternative-splicing event categories, and tests for stage-associated differences in PSI distributions using the Kruskal–Wallis H test followed by Benjamini–Hochberg false-discovery-rate (FDR) correction.

The analysis is **observational and exploratory**. It does not establish causality, clinical utility, or a mechanism of tumour progression.

## Main results
- **28,744** splicing event records were retained across **1,207** TCGA sample columns.
- **33,440,685** valid PSI measurements were available; **3.61%** of possible PSI cells were missing. Missing values were not imputed.
- Seven event classes were represented: exon skipping (ES), alternate terminator (AT), alternate promoter (AP), alternate acceptor (AA), retained intron (RI), alternate donor (AD), and mutually exclusive exons (ME).
- **28,734** events met the stage-association test eligibility criteria; **10** were not tested.
- **73** events had Benjamini–Hochberg adjusted *p* < 0.05.
- The strongest statistical candidates included **MAST2** (RI; event 2774; FDR = 7.43 × 10⁻⁷), **MAP4** (ES; event 64563; FDR = 8.76 × 10⁻⁷), and **EIF2A** (AA; event 67282; FDR = 7.74 × 10⁻⁵).
- Among the 73 FDR-significant events, the median exploratory epsilon-squared effect estimate was approximately **0.0198** (maximum approximately **0.0464**). Statistical significance should therefore not be confused with a large effect.

## Study design and methods
1. Import and validate the source archive and tabular matrix.
2. Separate the 13 embedded clinical annotation rows from the splicing-event records.
3. Identify TCGA sample columns and retain event annotations.
4. Parse PSI values numerically; blank, null, non-numeric, and out-of-range values are treated as missing. PSI values outside [0, 1] are invalid.
5. Do not impute missing PSI values.
6. Describe event coverage and the seven event categories.
7. Compare PSI distributions across Stage I, II, III, and IV using the Kruskal–Wallis H test. An event must have at least 10 valid observations in each stage and at least 40 observations overall.
8. Apply Benjamini–Hochberg correction across all tested events; use FDR < 0.05 as the significance threshold.
9. Report stage-specific sample counts, medians, interquartile ranges, and exploratory epsilon-squared effect estimates.

## Important interpretation and limitations
- **Stage IV is sparsely represented:** 20 samples are annotated Stage IV in the cohort summary. Event-level Stage IV sample counts can be lower because of missing PSI values. This limits precision and power for comparisons involving Stage IV.
- **Omnibus test only:** Kruskal–Wallis identifies whether at least one stage distribution differs; it does not identify which stage pairs differ. Pairwise post-hoc testing was not part of this analysis.
- **Small effects:** The FDR-significant events generally have small exploratory effect-size estimates. Some events also show similar stage medians despite statistically different rank distributions.
- **No independent validation cohort** was analysed.
- **No tumour-versus-normal comparison was performed.** The downloaded export did not provide unambiguous tissue-type classification for this purpose. The `Tumor_Status` annotation was not interpreted as tissue type; 113 `_Norm`-suffix columns had missing stage and were excluded from stage tests.
- Results are candidate associations, not validated biomarkers or causal drivers.

## Repository contents
```text
.
├── README.md
├── references.md
├── research_summary.pdf
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   └── Breast_Cancer_Alternative_RNA_Splicing_Analysis.ipynb
└── results/
    ├── analysis_summary.txt
    ├── methods_summary.txt
    ├── tables/
    └── figures/
```

## Reproducing the analysis
1. Open the notebook in Google Colab.
2. Download the TCGA-BRCA PSI archive from the [TCGA SpliceSeq PSI download page](https://bioinformatics.mdanderson.org/TCGASpliceSeq/PSIdownload.jsp).
3. Upload the downloaded `PSI_download_BRCA.zip` when prompted by the notebook.
4. Run the notebook from top to bottom. It validates the embedded annotation rows and generates tables, figures, metadata, methods notes, and a results archive.

The source data archive is not redistributed in this repository. See [`data/README.md`](data/README.md) for acquisition and provenance details.

## Software
The notebook uses Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, and Seaborn. Versions recorded during the executed analysis are available in `results/tables/analysis_metadata.csv`.

## Citation
Please cite the TCGA SpliceSeq resource and its primary publication when reusing the underlying PSI data. See [`references.md`](references.md).

---
*This repository documents an educational computational research project. It is not intended for diagnosis, treatment decisions, or clinical use.*
