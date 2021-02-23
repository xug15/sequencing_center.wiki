# Content

* [args](#args)

----
```r
library(edgeR)

outname='output/a13-ORFcount/merge'

data=read.table('output/a13-ORFcount/merge.tsv',sep="\t",row.names=c(1),header=T)
datacpm=cpm(data)

write.csv(datacpm,paste(outname, "_cpm.csv",sep=''),quote=F);
```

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
> label=unlist(strsplit(args[4],","))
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

```r
library(xtail)
lbxd=read.table('/WORK/teaching/project/xuzhiyu/b4-count/heat.counter',header=T,row.name=1)
mrna=lbxd[,c(4,6,2)]
rpf=lbxd[,c(3,5,1)]
condition=c("control","control","heat")
test.results=xtail(mrna,rpf,condition,bins=1000,threads=2)
summary(test.results)

#
test.tab=resultsTable(test.results);
head(test.tab,5)

write.table(test.tab,"/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heat_results.txt",quote=F,sep="\t");

# Visualization
pdf('/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heatFC.pdf',width=6,height=4,paper='special')
lbxfc=plotFCs(test.results)
dev.off()
write.table(lbxfc$resultsTable,"/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heatfc_results.txt",quote=F,sep="\t");

pdf('/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heatRs.pdf',width=6,height=4,paper='special')
lbxrs=plotRs(test.results)
dev.off()
write.table(lbxrs$resultsTable,"/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heatrs_results.txt",quote=F,sep="\t");

pdf('/WORK/teaching/project/xuzhiyu/b6_xtail/conrol_heatvolcano.pdf',width=6,height=4,paper='special')
volcanoPlot(test.results)
dev.off()
```

# if
```R
x <- c("what","is","truth")

if("Truth" %in% x) {
   print("Truth is found the first time")
} else if ("truth" %in% x) {
   print("truth is found the second time")
} else {
   print("No truth found")
}//原文出自【易百教程】，商业转载请联系作者获得授权，非商业请保留原文链接：https://www.yiibai.com/r/r_if_else_statement.html
```

# split 
```R
#Rscript extract.R dnvsctrl_fc.csv.2.csv
args=commandArgs(trailingOnly=T)
print(args)
#"dnvsctrl_fc.csv.2.csv"
namearray=strsplit(args[1],'\\.')[[1]]
print(namearray)
#[1] "dnvsctrl_fc" "csv"         "2"           "csv"
print(length(namearray))
[1] 4
print(namearray[1])
# "dnvsctrl_fc"

strValue <- "Hello World Henry"
strsplit(strValue, " ")
 #results
[[1]]
[1] "Hello" "World" "Henry"

strValue <- "Rose,Lily,Bob,Max,David;Amy"
strsplit(strValue, "[,;]")
[[1]]
[1] "Rose"  "Lily"  "Bob"   "Max"   "David" "Amy"  

strValue <- "Rose78Lily23Bob34Max23David45Amy56"
strsplit(strValue, "[0123456789]+")
[[1]]
[1] "Rose"  "Lily"  "Bob"   "Max"   "David" "Amy" 

str1 <- "word1.word2"

strsplit(str1, ".", fixed = TRUE)  ## Add fixed = TRUE
strsplit(str1, "[.]")              ## Make use of character classes
strsplit(str1, "\\.")              ## Escape special characters

```

## paste
```R
# Example R program to concatenate two strings
 
str1 = 'Hello'
str2 = 'World!'
 
# concatenate two strings using paste function
result = paste(str1,str2,sep=" ")
 
print (result)

[1] "Hello World!"
```






