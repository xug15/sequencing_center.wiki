# R old version install bioconductor

```sh
# To install core packages, type the following in an R command window:

source("https://bioconductor.org/biocLite.R")
# Install specific packages, e.g., “GenomicFeatures” and “AnnotationDbi”, with

BiocInstaller::biocLite(c("GenomicFeatures", "AnnotationDbi"))
BiocInstaller::biocLite(c("edgeR"))

```
# uninstall microsoft
```sh
apt list \*microsoft-r\*

 yum erase microsoft-r-server-mro-x.x 		#(CentOS/RHEL systems))
 apt-get remove microsoft-r-server-mro-x.x	# (Ubuntu systems)
 zypper remove microsoft-r-server-mro-x.x	# (SLES systems)
```

# R install from repos.
```r
install.packages("ggplot2",
             repos = c("http://rstudio.org/_packages",
                       "http://cran.rstudio.com"))
```
