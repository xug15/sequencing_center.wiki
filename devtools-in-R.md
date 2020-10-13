```R
if(!require(devtools)) install.packages("devtools")

devtools::install_github("kassambara/factoextra")

remove.packages(c("curl","httr"))

# Restart R

install.packages(c("curl", "httr"))

devtools::install_github("kassambara/factoextra", host = "https://api.github.com")

```