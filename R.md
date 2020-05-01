# Content

* [args](#args)

----
# args
```R
MacBook-Pro:Downloads xugang$ Rscript rscript file 1,2 3,4 case,control
> args <- commandArgs(trailingOnly = TRUE)
> print(args)
[1] "file"         "1,2"          "3,4"          "case,control"
> # trailingOnly=TRUE means that only your arguments are returned, check:
> # print(commandArgs(trailingOnly=FALSE))
> print("filename ribovector rnavector label")
[1] "filename ribovector rnavector label"
> # file name
> filename=args[1]
> # ribo vector
> ribovector=as.integer(unlist(strsplit(args[2],",")))
> # rna vector
> rnavector=as.integer(unlist(strsplit(args[3],",")))
> # label
> label=args[4]
>
> print(filename)
[1] "file"
> print(ribovector)
[1] 1 2
> print(rnavector)
[1] 3 4
> print(label)
[1] "case,control"
```
```r
args<-commandArgs(TRUE)
Then you can refer to the arguments passed as args[1], args[2] etc.
```
Then run
```sh
Rscript rscript file 1,2 3,4 case,control
```