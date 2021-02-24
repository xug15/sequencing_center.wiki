```r
# read table
data=read.csv('/home/xugang/data/huxiaoyu/output/a11-xtail/metovctrl_fc.csv.2.csv',header=T)
# calculate -log10 FDR
data$log10FDR=-log10(data$pvalue.adjust)
#head(data)
# set dot color
data$color="#8e9289"
# x axis bigger color
data$color[data$log2FC_TE_final > 1 & data$pvalue_final <0.01]='#BA2121'
# x axis smaller than -1 color
data$color[data$log2FC_TE_final < -1 & data$pvalue_final <0.01]='#1a89e4'
#head(data)
plot(log10FDR~log2FC_TE_final, data = data, col=data$color, pch = 16, cex = .4, main = "Translation efficiency (TE)",xlab = "logFC meto over ctrl",ylab = "-log10 FDR")

# Visualization
pdf('/home/xugang/data/huxiaoyu/output/a11-xtail/mevsctrl.pdf',width=6,height=4,paper='special')
plot(log10FDR~log2FC_TE_final, data = data, col=data$color, pch = 16, cex = .4, main = "Translation efficiency (TE)",xlab = "logFC meto over ctrl",ylab = "-log10 FDR")
dev.off()

print('me bigger 1')
sum(data$log2FC_TE_final > 1 & data$pvalue_final <0.01)

print('me smaller -1')
sum(data$log2FC_TE_final < -1 & data$pvalue_final <0.01)

```