### Course: HT19 Analysis-of-next-generation-sequencing-data (SC00024)
<hr>

## Time course analysis

We will now look at a another dataset, that you can download from bioconductor. In the R terminal type:

```r
source("https://bioconductor.org/biocLite.R")
biocLite("fission")
```

In this example yeast was exposed to oxidative stress, and half of the samples contained a deletion of a locus that affects expression levels of the *_atf21_* gene. 

Load the data ``fission`` into R and look at the data:

```r
library("fission")
data("fission")                                          #load specified dataset
fission
```
>Q20. What information do you have in the columns of the dataset fission?

>Q21. How many genes are there in the dataset?

And then find out some more about the column data:

```r
data.frame(colData(fission))
```
>Q22. At how many time-points was the expression measured?

Remember it is important that the samples IDs are in the same order in colData and in the dataset. Look at all colnames and compare to colData rows.

```r
colnames(fission)
rownames(colData(fission))
all(colnames(fission) == rownames(colData(fission)))
```

>Q23. Are the IDs in the same order?

We will first use a simple design where we just compare mutants and wild type not taken into account differences at specific time points:

```r
dds <- DESeqDataSet(fission, design=~ strain)
dds = DESeq(dds)
resultsNames(dds)
res <-results(dds,name="strain_mut_vs_wt")
```

This dataset has metadata (mcols) that you can use. Add symbol name to results table and sort by adjusted p-value (adjusted for multiple tests). Look at the 10 most differentially expressed genes:

```r
res$symbol <- mcols(dds)$symbol
head(res[order(res$padj),], 10)
```

>Q24. Is the *_atf21_* gene, known to be affected, among the differentially expressed? 

Now we will transform data in a form that make it more suitable for clustering and visualisation:

```r
vsd <- varianceStabilizingTransformation(dds, blind = FALSE)
```

Then let's make a PCA in three different ways:

```r
plotPCA( vsd, intgroup = c( "strain"))
plotPCA( vsd, intgroup = c( "strain", "minute"))
plotPCA( vsd, intgroup = c( "strain","replicate"))

```
If you want to look at the plots together, try these commands:

```r
library(lattice)
library(gridExtra)
plotPCA( vsd, intgroup = c( "strain", "minute")) -> p1
p2 <- plotPCA( vsd, intgroup = c( "strain","replicate"))
plotPCA( vsd, intgroup = c( "strain")) -> p3
grid.arrange(p1,p2,p3)
```

>Q25. Try to analyze the plots. What can you conclude about the data? 

Now we will try another design formula that models the strain difference at time 0, the difference over time, and any strain-specific differences over time (the interaction term strain:minute ).

```r
ddsTC <- DESeqDataSet(fission, ~ strain + minute + strain:minute)
```

Then perform a likelihood ratio test (LRT), where we remove the strain-specific
differences over time. Genes with small p values from this test are those which at one or more timepoints after time 0 showed a strain-specific effect. Note therefore that this will not give small p values to genes that moved up or down over time in the same way in both strains.

```r
ddsTC <- DESeq(ddsTC, test="LRT", reduced = ~ strain + minute)
resTC <- results(ddsTC)
```

Add information about gene symbol to the results table:

```r
resTC$symbol <- mcols(ddsTC)$symbol
```

Sort the data by the last column "padj" and look at the 10 most significant genes

```r
head(resTC[order(resTC$padj),], 10)
```

We can make a plot looking at differences between groups for a certain gene over the time course.

```r
library(ggplot2)
fiss <- plotCounts(ddsTC, which(resTC$symbol=="atf21"),
intgroup = c("minute","strain"), returnData = TRUE)
ggplot(fiss,
aes(x = as.numeric(minute), y = count, color = strain, group = strain)) +
geom_point() + geom_smooth(se = FALSE, method = "loess") + scale_y_log10()
```

>Q26. From this plot can you explain why you didn't see "atf21" among your most differentially expressed in your previous design?

If you want to look at differences for the specific time points you can a Wald test using the test argument:

```r
res30 <- results(ddsTC, name="strainmut.minute30", test="Wald")
res30[which.min(resTC$padj),]
```

We are now going to make a heat map with the log2 values from the Waldtest for the most significant genes found with the LRT test.

```r
library(pheatmap)
betas <- coef(ddsTC)
colnames(betas)
topGenes <- head(order(resTC$padj),20)
mat <- betas[topGenes, -c(1,2)]
thr <- 3
mat[mat < -thr] <- -thr 
mat[mat > thr] <- thr
pheatmap(mat, breaks=seq(from=-thr, to=thr, length=101),cluster_col=FALSE)
```

>Q27. Look at foldchanges between 0 and 15 min in the heatmap. Which 4 genes have the highest difference in foldchange at this timepoint between mutants and wild type?


*NOTE: If want to perform a simple design (control vs disease, for instance), you can use the _Leishmania_ dataset and follow [this copy/paste](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-III:-Differential-expression-analysis) instructions or [these more open](https://github.com/bcfgothenburg/HT18/wiki/R-RNAseq-III-:Install-and-load-packages) instructions. THIS IS OPTIONAL*


***
### Previous: [RNAseq III: Paired DE analysis](https://github.com/bcfgothenburg/HT19/wiki/RNAseq-III%3A-Paired-DE-analysis)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT18/wiki/Analysis-of-next-generation-sequencing-data)
***
_Created by Katarina Truvé, 2018_