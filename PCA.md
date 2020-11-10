# PCA

```R
# Load r module
library(edgeR)

data=read.table('/home/xugang/data/htseq_count/gfold/merge.counter',sep="\t",row.names=c(1),header=T)
head(data,3)
data_cpm=cpm(data)
data_cpm_table=as.data.frame(data_cpm)
head(data_cpm_table,2)

datat=as.data.frame(t(data[apply(data, 1, FUN=min)>5,])) 
datat

datat$Group <-c('Adjacent','Adjacent','Tumor','Tumor','Adjacent','Adjacent','Tumor','Tumor','Adjacent','Adjacent','Tumor','Tumor','Adjacent','Adjacent','Tumor','Tumor','Adjacent','Adjacent','Tumor','Tumor')
datat_rpf=datat[c(1,3,5,7,9,11,13,15,17,19),]
datat_rna=datat[c(2,4,6,8,10,12,14,16,18,20),]

#
rpf.pac=prcomp(datat_rpf[,1:4512])
rpf.pac
rna.pac=prcomp(datat_rna[,1:4512])
rna.pac

#
summary(rpf.pac)
summary(rna.pac)
#
library(ggfortify)
pca.plot <- autoplot(rpf.pac, data = datat_rpf, colour = 'Group')
pca.plot
pca.plot <- autoplot(rna.pac, data = datat_rna, colour = 'Group')
pca.plot



```