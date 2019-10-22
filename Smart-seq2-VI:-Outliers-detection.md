### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Detecting outliers is not a trivial task, every experiment is different and therfore a lot of fine-tuning is needed. We should however, aim to remove clear outliers but still be conservative enough to avoid excluding cells/genes whose difference is due to the true biology. 

* Number of detected genes: If we plot the number of the detected genes vs its corresponding rank we often observe a point of sudden drop (a shoulder). Numbers below that point might indicate damaged cells:


```r

plot(rank(-colSums(counts(sce)>0)), colSums(counts(sce)>0), pch=19, xlab="Cell rank" ,col= my.color, ylab="Number of detected genes")

```

Draw a line where you think the ``shoulder`` happens. Hint: use ``abline(h=SHOULDER, col="red", lty=2)`` replace SHOULDER with the y-coordinate where you want to place the threshold.


* Fraction of MT reads: As we said before high fractions of mitochondrial reads might indicate damaged cells. Here we can set a threshold where the fraction of MT reads appear to rise sharply:


```r

plot(rank(sce$pct_counts_MT), sce$pct_counts_MT, col=my.color, pch=19, xlab="Cell rank",ylab="% of MT reads")

```

Draw a line where you consider the ``sudden rise`` happens. Hint: use ``abline(h=RISE, col="red", lty=2)`` replace RISE with the y-coordinate where you want to place the threshold. 


Now let's put the thresholds together. Remember to replace your thresholds accordingly:


```r

plot(colSums(counts(sce)>0), sce$pct_counts_MT, xlab="Number of detected genes", ylab="Mitochondrial proportion (%)", pch=19,col=my.color)
abline(h=RISE, col="red", lty=2)
abline(v=SHOULDER, col="red", lty=2)
text(6000, 3, "low genes detected")
text(8700, 6.5, "higg MT content")

```

>Q21. How many cells would you remove with your thresholds?

As you could experience setting thresholds is always tricky. Another method to do this is to use the median absolute deviation (MADs) which uses the median value of each metric across cells as a reference point. Usually, cells that are more than 3 MADs below the median of a certain metric should be removed.

```r

# identifying outliers due to the library size
libsize.drop <- isOutlier(sce$total_counts, nmads=3, type="lower", log=TRUE)

# identifying outliers due to the number of genes detected
feature.drop <- isOutlier(sce$total_features_by_counts, nmads=3, type="lower",log=TRUE)
    
# identifying outliers due to the % of spike-in
spike.drop <- isOutlier(sce$pct_counts_ERCC, nmads=3, type="higher")
    
# Selecting cells to keep
keep <- !(libsize.drop | feature.drop | spike.drop)

# annotating the cells to keep in our dataset
sce$PassQC <- keep

# subsetting only the cells to keep
sce <- sce[,keep]
sce

```

>Q22. How many cells were removed? Hint: You can run this code to know how many cells failed for each metric 

```
data.frame(ByLibSize=sum(libsize.drop), ByFeature=sum(feature.drop), BySpike=sum(spike.drop), Remaining=sum(keep))
```

>Q23. What differences do you see between both filtering strategies?


***
### Next: [Smart-seq2-VII: Gene level expression metrics](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VII:-Gene-level-expression-metrics)

### Previous: [Smart-seq2 V: QC metrics](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-V:-QC-metrics)
***
_Created by Marcela Dávila_