# R install packages.

```sh
sudo apt-get install libxmu-dev libxmu-headers freeglut3-dev libxext-dev libxi-dev
sudo apt-get install gfortran
sudo apt install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
sudo apt-get install r-cran-jpeg
sudo apt install -y libudunits2-0 libudunits2-dev

```

```R
install.packages('package_name', dependencies=TRUE, repos='http://cran.rstudio.com/')
install.packages('ggplot2', dependencies=TRUE, repos='http://cran.rstudio.com/')
install.packages('BiocManage', dependencies=TRUE, repos='http://cran.rstudio.com/')
BiocManager::install("edgeR")
BiocManager::install("ggbio")
BiocManager::install("DEseq2")


```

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

dpkg --purge microsoft-r-open-mro-4.0.2
sudo dpkg --purge microsoft-r-open-mro-3.5.3

sudo dpkg --remove --force-remove-reinstreq microsoft-r-open-mkl-3.3
sudo dpkg --remove --purge --force-remove-reinstreq microsoft-r-open-mro-3.5.3

```

# R install from repos.
```r
install.packages("ggplot2",
             repos = c("http://rstudio.org/_packages",
                       "http://cran.rstudio.com"))

cat("Setting Seattle repository")
r = getOption("repos") 
r["CRAN"] = "http://rstudio.org/_package"
options(repos = r)
rm(r)

```
```sh
$ sudo apt update 
$ sudo apt upgrade

Install annocanda3

$ sudo apt install python3-pip python3-dev
$ sudo -H pip3 install --upgrade pip

打开端口8888

sudo ufw enable 
sudo ufw allow 8888 
sudo ufw statue

Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
8888                       ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
8888 (v6)                  ALLOW       Anywhere (v6)


ss -plnt

安装 jupyter.

python -m 
pip install --upgrade
pip python -m 
pip install jupyter 
pip uninstall jupyter

下载安装R
https://mran.microsoft.com/download

在R中安装这些包。

install.packages('IRkernel') 
IRkernel::installspec(user = FALSE) 

设置jupyter 密码

jupyter notebook password

启动jupyter.
cd /home/xugang
jupyter notebook --ip 0.0.0.0 --port 8888 


#
pip uninstall jupyter
sudo rm -rf /usr/local/share/jupyter
pip install jupyter



# Can I suggest that you use

jupyter --data-dir
# find the file
/home/xugang/.local/share/jupyter/kernels/ir/kernel.json

{
  "argv": ["/usr/bin/R", "--slave", "-e", "IRkernel::main()", "--args", "{connection_file}"],
  "display_name": "R",
  "language": "R"
}
# edit R
```


