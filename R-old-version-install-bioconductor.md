# R old version install bioconductor

```sh
# To install core packages, type the following in an R command window:

source("https://bioconductor.org/biocLite.R")
# Install specific packages, e.g., “GenomicFeatures” and “AnnotationDbi”, with

BiocInstaller::biocLite(c("GenomicFeatures", "AnnotationDbi"))
BiocInstaller::biocLite(c("edgeR"))

```