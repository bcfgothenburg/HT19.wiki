### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Normalization is required to eliminate cell-specific biases (capture efficiency, sequencing depth) prior to downstream quantitative analyses. We assume that most genes are not differentially expressed and any systematic difference should be removed. For this we use ``size factors`` which need to be calculated for the cells and spike-in separately.

```r

# computing size factors for cells
sce <- computeSumFactors(sce)
head(sizeFactors(sce))

# plotting the size factors
plot(sce$total_counts/1e6, sizeFactors(sce), log="xy", xlab="Library size (millions)", ylab="Size factor", col=my.color, pch=19)
legend("topleft", legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, cex=0.9)

# computing size factors for spike-in
sce <- computeSpikeFactors(sce, type="ERCC", general.use=FALSE)

```

>Q27. What does a factor of 0.5932101 mean?

Then we use these size factors to normalize our counts:

```r

# normalizing step
sce <- normalize(sce)
sce

# comparing counts vs logcounts
counts(sce)[1:5,1:3]
logcounts(sce)[1:5,1:3]

```

Note that the ``logcounts`` are now under the ``assays`` attribute.


To remove the technical noise, we need first to model it. We use the spike-ins which should not show any biological variability. Here we fit a mean-dependent trend to the spike-ins and use this as an estimate for the noise, which then is substracted from the total variance of each gene:

```r

# Fitting the mean dependent trend
var.fit <- trendVar(sce, parametric=TRUE, loess.args=list(span=0.3))

# Substracting the noise
var.out <- decomposeVar(sce, var.fit)
head(var.out)

# plotting the mean log-expresion vs the variance
plot(var.out$mean, var.out$total, pch=16, cex=0.6, xlab="Mean log-expression", ylab="Variance of log-expression")

# adding the trend
curve(var.fit$trend(x), col="dodgerblue", lwd=2, add=TRUE)

# identifying the spike-ins
cur.spike <- isSpike(sce)
points(var.out$mean[cur.spike], var.out$total[cur.spike], col="red", pch=16)

```

The blue line represents the mean-dependent trend fitted to the variances of the spike-in transcripts (red). Endogenous genes are in black.
 
>Q28. Does the trend corresponds to the spike-in variances?

Once the technical noise is modeled, we can use principal components analysis (PCA) to remove random technical noise:

```r

# removing teachnical noise
sce <- denoisePCA(sce, technical=var.out)
sce

```
Note that ``PCA`` is no under the ``reducedDimNames`` attribute.

The removal of batch effects is another importan step. This can be done by applying the ``removeBatchEffect()`` function from the [limma package](https://bioconductor.org/packages/release/bioc/html/limma.html), however for our example, we are not removing the batch effect since our samples were all sequenced in the same run.


***
### Next: [Smart-seq2-IX: Visualization](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-IX:-Visualization)

### Previous: [Smart-seq2 VII: Gene level expression metrics](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VII:-Gene-level-expression-metrics)

***
_Created by Marcela Dávila_