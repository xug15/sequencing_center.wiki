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
test.results <- xtail(mrna,rpf,condition,bins=1000,threads=10)


#
test.tab=resultsTable(test.results);
head(test.tab,5)

write.table(test.tab,"lbx_results.txt",quote=F,sep="\t");

# Visualization
# 转录组 和翻译组
pdf('lbxFC.pdf',width=6,height=4,paper='special')
lbxfc=plotFCs(test.results)
dev.off()
write.table(lbxfc$resultsTable,"lbxfc_results.txt",quote=F,sep="\t");
# 翻译效率图
pdf('lbxRs.pdf',width=6,height=4,paper='special')
lbxrs=plotRs(test.results)
dev.off()
write.table(lbxrs$resultsTable,"lbxrs_results.txt",quote=F,sep="\t");

# 火山图
pdf('lbxvolcano.pdf',width=6,height=4,paper='special')
volcanoPlot(test.results)
dev.off()


```