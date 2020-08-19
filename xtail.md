# Xtail

```sh
R
library(xtail)
setwd('/home/test')
data=read.table('/home/test/merge.counter',sep="\t",row.names=c(1),header=T)
# rpf and rna
mrna=data[,c(1,2,3,4)]
rpf=data[,c(5,6,7,8)]

condition <- c("control","control","treat","treat")
test.results <- xtail(mrna,rpf,condition,bins=100)

summary(test.results)

test.tab <- resultsTable(test.results) 
head(test.tab,5)

write.table(test.tab,"test_results.txt",quote=F,sep="\t")

write.xtail(test.results,"test_results.txt",quote=F,sep="\t")
# 转录组和翻译组
plotFCs(test.results)
# 翻译效率图
plotRs(test.results)
# 火山图
volcanoPlot(test.results)

```