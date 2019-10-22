### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Now let's look at some general metrics, cell quality and cell classification. 

## General metrics

These will be useful when we want to plot certain features since they will be already calculated:

```r

# calculating general metrics
sce <- calculateQCMetrics(sce, feature_controls=list(ERCC=isSpike(sce, "ERCC"), MT=isSpike(sce, "MT")))
sce

```

>Q16. How many metrics were calculated? Hint: Look under the ``colData`` attribute 

To display these metrics run:

```r

colnames(colData(sce))

```

## Cell quality

Now let's identify poor quality cells so we can clean out the dataset. Some useful metrics include:

* Library size: This is defined as the total sum of counts across all genes. Cells with small amount of reads are a signal of failure during the capture step in the library preparation. 

* Number of detected genes: Cells with very few expressed genes/High amount of dropouts indicate a lack of transcript diversity and therefore a poor capture. 

* Proportion of spike-in: High proportions of spike-in indicate that endogenous RNA has been lost during processing (e.g., due to cell lysis or RNA degradation).

* Proportion of MT genes: High proportions of  mitochondrial genes indicate the loss of cytoplasmic RNA (e.g., perforated cells).


```r

# Four plots in the same window
par(mfrow=c(2,2))

# plotting library size
hist(sce$total_counts, breaks=20, xlab="Library sizes", ylab="Number of cells", col="chartreuse4", main="", border=FALSE ,xlim=c(0,3.5e6))

# ploting number of detected genes
hist(colSums(counts(sce)>0), breaks=10,xlim=c(1000,60000),  col="skyblue", main="", border=FALSE, xlab ="Number of genes", ylab="Number of cells")
hist(colSums(counts(sce)==0), breaks=10, col="pink", main="", border=FALSE, xlab ="Number of dropouts", ylab="Number of cells", add=TRUE)
legend("center", cex=0.7, legend=c("Detected","Drop-outs"), fill=c("skyblue","pink"), border=FALSE, box.col=FALSE)

# plotting % of ERCC
hist(sce$pct_counts_ERCC, breaks=10, xlab="Spike-in prop. (%)", ylab="Number of cells",  col="darkorange2", main="", xlim=c(0,10), border=F)

# plotting % of MT genes
hist(sce$pct_counts_MT, breaks=10, xlab="Mitochondrial prop. (%)", ylab="Number of cells", col="darkorange2", main="", xlim=c(0,10), border=F)

```

>Q17. What can you conclude from these metrics?

Now if we compare these metrics wih respect to the detected genes, we could identify discrepancies that may be due to technical differences, like difference between batches:

```r

par(mfrow=c(2,2))

# setting colors according to phase
my.palette=c("blue", "red", "green") 
my.color=rep(my.palette, summary(factor(Cycle)))

# plotting expressed genes vs library size 
plot(sce$total_features_by_counts, sce$total_counts/1e6, xlab="Number of expressed genes", ylab="Library size (millions)", pch=19, col=my.color)

# plotting expressed genes vs ERRC
plot(sce$total_features_by_counts, sce$pct_counts_ERCC, xlab="Number of expressed genes", ylab="ERCC proportion (%)", pch=19, col=my.color)

# ploting expressed genes vs MT
plot(sce$total_features_by_counts, sce$pct_counts_MT, xlab="Number of expressed genes", ylab="Mitochondrial proportion (%)", pch=19, col=my.color)
    
# adding a legend
plot(0, type='n', axes=FALSE, ann=FALSE)
legend("center", legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, box.col=FALSE)
    
```

Our data was sequenced in one single run, so it is difficult to assess any batch effect. However if you would have this dataset instead: <img src="https://github.com/bcfgothenburg/HT18/blob/master/batch.png" width="50%">

>Q18. What are your conclusions on the sample ``A.r2``?


### Cell classification

Before filtering our datset, we can use ``scran`` to classify our cells into the different cell cycle phases based on the gene expression data. In general terms, the package contains a pre-trained dataset of marker pairs that is used to predict the cell cycle phase.

Let's see how our cells are classified:

```r

# setting seed to get same results every time
set.seed(100)

# loading the pre-trained dataset
pairs <- readRDS(system.file("exdata", "human_cycle_markers.rds", package="scran"))

# classifying the cells
assignments <- cyclone(sce, pairs, gene.names=rownames(sce))
head(assignments$scores)

# adding the classification to our object
sce$phases <- assignments$phases

# plotting theG1 and G2/M scores
par(mfrow=c(1,1))
plot(assignments$score$G1, assignments$score$G2M,xlab="G1 score", ylab="G2M score", pch=19)

```
Cells are classified into the different phases as follows:

* G1 phase: if the G1 score is above 0.5 and the G2/M score is below 0.5
* G2/M phase: if the G2/M score is above 0.5 and the G1 score is below 0.5
* S phase: if both scores are below 0.5
* Unknown: if both scores are above 0.5

>Q19. How many cells were classified to each phase? Hint: use ``table(sce$phases)``

To assess the classification let's add some color:

```r

# plotting G1 vs G2M scores
plot(assignments$score$G1, assignments$score$G2M, xlab="G1 score", ylab="G2M score", pch=19 ,col=my.color)

# coloring the different sections
rect(0.5,-0.1,1.1,0.5, col= rgb(0,0,1,alpha=0.1),border=FALSE)
rect(-0.1,0.5,0.5,1.1, col= rgb(1,0,0,alpha=0.1),border=FALSE)
rect(-0.1,-0.1,0.5,0.5, col= rgb(0,1,0,alpha=0.1),border=FALSE)

# adding a legend
legend(0.1,0.2, legend=c("G1","G2.M","S"), fill=my.palette, border=FALSE, box.col="white", cex=0.6)

```

>Q20. How did the classifier performed?

_NOTE:The classifier may not be accurate for data that are substantially different from those used in the training set, e.g., due to the use of a different protocol. In such cases, we should construct a custom classifier from our own training data!_



***
### Next: [Smart-seq2-VI: Outliers detection](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VI:-Outliers-detection)

### Previous: [Smart-seq2 IV: Data pre-processing](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-IV:-Data-pre-processing)
***
_Created by Marcela Dávila_