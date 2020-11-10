
```R
fahrenheit_to_celsius <- function(temp_F) {
  temp_C <- (temp_F - 32) * 5 / 9
  return(temp_C)
}

fahrenheit_to_celsius(32)

```

# 

```R
library(survcomp)
data=read.table('/home/xugang/data/htseq_count/gfold/b1-fold-pvale/c3.up.p.tsv',header=T,row.name=1)
pvtable=data[,c(2,4,6,8,10)]

combine_z_table <- function(pvtable){
library(survcomp)
a=rownames(pvtable)
pcvector=c()
for(n in 1:nrow(pvtable)){
    pc=combine.test(p=pvtable[n,], method="z.transform")
    pcvector[n]=pc
}
pvtable$com_pvalue=pcvector
return (pvtable)
}

combine_z_table(pvtable)
```
