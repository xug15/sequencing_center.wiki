# R code.

```r
data("mtcars")
my_data <- mtcars[, c(1,3,4,5,6,7)]
# print the first 6 rows
head(my_data, 6)
res <- cor(my_data)
cor(t(datat),method="spearman")
cor(t(datat),method="pearson")
round(res, 2)
cor(my_data, use = "complete.obs")

```
# excel 绘图

* 选择 heatmap 区域，选择条件格式。
* 选择色阶，其他规则，三色刻度，最小值，数字，设置最小值，颜色；中间值，数字，0；最大值，数字，1 颜色 
* 颜色：深红：#730c20，白色：#fefcfa，深蓝： #052c5c；
* 颜色：红色 E6716F，白色：FCFCFF；蓝色：6588C1
* 颜色：绿色 8BC593 ，白色 fff, 红色：E77170
* 选择区域，设置单元格格式，自定义，   ;;; 
* 选择1，0.8 两格，然后往下拖。
* 选择区域，格式刷，刷


