# References and data provenance

1. Ryan M, Wong WC, Brown R, Akbani R, Su X, Broom B, Melott J, Weinstein J. **TCGASpliceSeq: a compendium of alternative mRNA splicing in cancer.** *Nucleic Acids Research*. 2016;44(D1):D1018–D1022. https://doi.org/10.1093/nar/gkv1288.  
   Primary description of TCGA SpliceSeq and its event-level Percent Spliced In (PSI) resource.

2. TCGA SpliceSeq. MD Anderson Cancer Center. **PSI download page.** https://bioinformatics.mdanderson.org/TCGASpliceSeq/PSIdownload.jsp. Accessed 14 December 2026.  
   Source page for the TCGA-BRCA PSI matrix used in this analysis. The exact input archive checksum is recorded in `results/tables/analysis_metadata.csv`.

3. Zhang et al. **Profiles of alternative splicing landscape in breast cancer and their clinical significance: an integrative analysis based on large-sequencing data.** *Annals of Translational Medicine*. 2021. https://pmc.ncbi.nlm.nih.gov/articles/PMC7859793/.  
   Related TCGA-BRCA alternative-splicing landscape analysis using seven event classes and PSI-based measurements. This is background literature, not an external validation of the present results.

4. Kruskal WH, Wallis WA. **Use of ranks in one-criterion variance analysis.** *Journal of the American Statistical Association*. 1952;47(260):583–621. https://doi.org/10.1080/01621459.1952.10483441.

5. Benjamini Y, Hochberg Y. **Controlling the false discovery rate: a practical and powerful approach to multiple testing.** *Journal of the Royal Statistical Society: Series B*. 1995;57(1):289–300. https://doi.org/10.1111/j.2517-6161.1995.tb02031.x.

## Data attribution and scope
The input PSI archive was downloaded from TCGA SpliceSeq for the TCGA-BRCA cohort. The archive itself is not included here; users should retrieve the relevant data from the official source and follow its current terms and attribution guidance. The source metadata and SHA-256 checksum for the analysed archive are recorded in `results/tables/analysis_metadata.csv`.

The present analysis uses PSI values and embedded clinical annotations as supplied. It does not independently reconstruct splice junctions from raw sequencing reads. It also does not perform a tumour-versus-normal analysis or claim independent cohort validation.
