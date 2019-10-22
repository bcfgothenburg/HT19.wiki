### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Now it is time to visualize the relationships between cells. We will try PCA, tSNE, diffusion maps as dimensionality reduction techniques and we will detect and visualize marker genes between the our clusters. 

## PCA

We assume that cells with similar expression profiles should be located close together in a PCA plot, and far apart if they are dissimilar: 

```r

# plotting a PCA
plotReducedDim(sce, use_dimred="PCA", ncomponents=3, colour_by="cycle") + fontsize    
```

>Q29. Do you think there is a good separation among our cells?

## t-SNE

Another widely used approach for dimensionality reduction is the t-stochastic neighbour embedding (t-SNE) method. It tends to work better than PCA for separating cells in a more diverse populations due to its non-linear capture. However it requires more computional effort and the setting of random parameters such as the seed and the perplexity.

```r

# t-SNE with perplexity 5
set.seed(100)
out5 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=5), colour_by="cycle") + fontsize + ggtitle("Perplexity = 5")

# t-SNE with perplexity 10
set.seed(100)
out10 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=10),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 10")

# t-SNE with perplexity 20
set.seed(100)
out20 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=20),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 20")

# t-SNE with perplexity 30
set.seed(100)
out30 <- plotTSNE(sce, run_args=list(use_dimred="PCA", perplexity=30),
    colour_by="cycle") + fontsize + ggtitle("Perplexity = 30")

# gathering all graphs
multiplot(out5, out10, out20, out30, cols=2)

```
    
>Q30. Which perplexity value do you think gives the best representation of the data?

Let's save the best t-SNE. Remember to replace the PERPLEXITY for the value that you have chossen:

```r

# saving the t-SNE
set.seed(100)
sce <- runTSNE(sce, use_dimred="PCA", perplexity=PERPLEXITY)
reducedDimNames(sce)

```

## Difussion map

This dimensionality reduction technique places cells along a continuous trajectory and is suited for visualizing graduated processes like differentiation:

```r

# plotting the difussion map
set.seed(100)
plotDiffusionMap(sce, colour_by = "cycle")

# saving the difussion map
sce <- runDiffusionMap(sce, use_dimred="PCA")
reducedDimNames(sce)

```

## Detecting marker genes between clusters

We could identify clusters of cells based on their expression profiles, however we already have the cells clustered so we will skip this step. Just have in mind that it can be done.

So let's identify genes that could help us differentiate the clusters, or in our case, the phases. These genes are called markers and they are identified by using the Welch t-test on the expression values for every gene between clusters. Usually the top differentially expressed genes are good markers candidates:

```r

# checking our clusters
table(sce$cycle)

# defining our clusters
clusters<-rep(c("1","2","3"), table(sce$cycle))
sce$cluster <- factor(clusters)
sce

# finding gene markers according to our clusters
markers <- findMarkers(sce, clusters)

# extracting cluster 1 vs 2 and 3
markers.set <- markers[["1"]]
head(markers.set)

```

>Q31. How many markers are statistically significant? Hint: Run ``table(markers.set$FDR<0.01)``

Let's visualize the top 20 markers:

```r

# selecting the top 20 markers
top.markers <- rownames(markers.set)[markers.set$Top <= 20]
top.markers

# ploting a heatmap
plotHeatmap(sce, features=top.markers, columns=order(sce$cluster), colour_columns_by="cycle", fontsize_col=5, cluster_cols=FALSE, center=TRUE, symmetric=TRUE, zlim=c(-5, 5), main="Top marker genes") 

```

Rerun the plotting, but use ``cluster_cols=TRUE``

>Q32. Are the cells correctly clustered by phase? 

We can also visualize general gene expression patterns:

```r

# selecting the top 10 marker genes
top10= head(which(rownames(sce)%in%top.markers),10)

# plotting exp. profiles of the top 10 marker genes
plotExpression(sce, rownames(sce)[top10])

# plotting exp. profiles per phase
plotExpression(sce, rownames(sce)[top10], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes")
````
and overlay the expression of other genes:

```r

# plotting exp. profiles of ENSG00000144354 per phase
plotExpression(sce, rownames(sce)[head(which(rownames(sce)%in%top.markers),10)], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes", size_by = "ENSG00000144354")

# plotting exp. profiles of ENSG00000137135 per phase
plotExpression(sce, rownames(sce)[head(which(rownames(sce)%in%top.markers),10)], colour_by = "cycle", shape_by = "cycle", exprs_values="logcounts", log2_values = TRUE , xlab="Top genes", size_by = "ENSG00000137135")

```

>Q33. Visually, in which cell cycle phase do ENSG00000144354 seem to have a higher expression? What about ENSG00000137135 ?

Or just visualize gene expression versus the cell cycle phase:

```r

# plotting genen expression profiles per phase
plotExpression(sce, c("ENSG00000144354","ENSG00000137135","ENSG00000075218","ENSG00000105556"),  x = "cycle", exprs_values = "counts", colour = "cycle", show_median = TRUE, xlab = "cycle", log = TRUE)

```

>Q34. Which genes can be used to distinguish between the phases?

**Great work!**

**Now you have an idea of the basic steps towards analyzing single-cell data. Remember that there are no golden standards and this is an active area of development. Before working with your data be sure to check what is out there!**

******

NOTE: This practical was based on the content of the following great resources:

1. http://research.fhcrc.org/content/dam/stripe/sun/software/scRNAseq/scRNAseq.html

2. https://bioconductor.org/packages/devel/workflows/vignettes/simpleSingleCell/inst/doc/work-1-reads.html

3. http://hemberg-lab.github.io/scRNA.seq.course/biological-analysis.html

4. https://github.com/ppapasaikas/ECCB2018_SC




***
### Previous: [Smart-seq2 VIII: Normalization](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VIII:-Normalization)

### Home: [Single-cell tumor biology and tumor heterogeneity (SB00027)](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq)
***
_Created by Marcela Dávila_

