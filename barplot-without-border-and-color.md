```r
mp <- barplot(data$number,axes=F,ylim=c(0,150),col= rainbow(3),border = NA)
axis(1,at=mp,labels=data$position)
axis(2,seq(0,150,3))
```