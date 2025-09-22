Overview

This R script processes raw count data from SNAhigh, SNAlow, and St6Gal1 knockout (KO) mouse samples. It performs:

1. Import and cleaning of raw count files.
2. Merging KO counts with SNAhigh/SNAlow counts.
3. Generation of a combined counts matrix.
4. Differential expression analysis using DESeq2.
5. Filtering, annotation, and export of results.
6. Validation of SNAhigh/SNAlow raw counts with featureCounts output.
7. Visualization (PCA, correlation heatmaps).
