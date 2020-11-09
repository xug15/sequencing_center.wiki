
```R
library(edgeR)
x <- read.delim("/home/xugang/data/yangyiyi/b1-data/b4-gfold/merge.tsv",sep="\t",row.names=c(1),header=T) 
#x <- read.delim("/home/xugang/data/yangyiyi/b1-data/b4-gfold/merge.gene.tsv",sep="\t",row.names=c(1),header=T) 
x=x[,c(5,6,7,8,9,10,11,12,14,15,16,17,18,19,20,21,22,23,24)]
x_cpm=cpm(x)
group <- factor(c(2,2,2,2,2,2,2,2,2,2,2,1,1,1,1,1,1,1,1))
y <- DGEList(counts=x,group=group)
keep <- filterByExpr(y)
y <- y[keep,,keep.lib.sizes=FALSE]
y <- calcNormFactors(y)
design <- model.matrix(~group)
y <- estimateDisp(y,design)
fit <- glmQLFit(y,design)
qlf <- glmQLFTest(fit,coef=2)
topTags(qlf)
 fit <- glmFit(y,design)
lrt <- glmLRT(fit,coef=2)
result=topTags(lrt,n=1000000)
resultt=result$table
#head(resultt)
up=resultt[resultt$logFC>1 & resultt$PValue<0.05,]
do=resultt[resultt$logFC<-1 & resultt$PValue<0.05,]
write.table(up,"/home/xugang/data/yangyiyi/b1-data/b4-gfold/df.up.tsv",quote=F,sep="\t");
write.table(do,"/home/xugang/data/yangyiyi/b1-data/b4-gfold/df.down.tsv",quote=F,sep="\t");
write.table(x_cpm,"/home/xugang/data/yangyiyi/b1-data/b4-gfold/cpm.tsv",quote=F,sep="\t");

```