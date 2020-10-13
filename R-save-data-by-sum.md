```R
# 保留行的总和大于1000，
data[rowSums(data)>=1000, ]
# 保留 行最小值大于10
data[apply(data, 1, FUN=min)>10,]

```