# Data acquisition

The original TCGA-BRCA PSI archive is not redistributed in this repository. Download the breast invasive carcinoma (BRCA) PSI matrix from the official [TCGA SpliceSeq PSI download page](https://bioinformatics.mdanderson.org/TCGASpliceSeq/PSIdownload.jsp). Upload the downloaded `PSI_download_BRCA.zip` to the notebook when prompted.

The executed input archive SHA-256 checksum and source metadata are recorded in `results/tables/analysis_metadata.csv`. Confirm that your downloaded file matches the recorded checksum before attempting an exact reproduction. The data are processed as event-level PSI values; missing PSI values are not imputed.
