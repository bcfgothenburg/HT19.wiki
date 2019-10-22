### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Our aim here is to remove genes that do not offer any information, such as lack of biological variance.

## Highly expressed genes

Now let's investigate the top expressed genes. We would expect to find ribosomal or mitochondrial proteins among these top genes as well as those genes related to the biology of our experiment. However we should not see spike-ins, which would indicate that too much spike-in was used during the library preparation. 

```r

# plotting top 20 most expressed genes
fontsize <- theme(axis.text=element_text(size=6), axis.title=element_text(size=12))
plotHighestExprs(sce, n=20) + fontsize

```

>Q24. Are there any mitochondrial or ribosomal genes in the top 20 expressed genes? Do you have any spike-ins? Hint: You can use [BioMart](https://www.ensembl.org/index.html) to convert the Ensembl IDs.

## Low abundance genes

Genes that have zero or near-zero counts do not conatin much information for reliable statistical testing and they increase the severity of the multiple testing correction.

There are different ways to define a low-abundant gene. Here we will use the average count. In this example we are removing genes with average count equal or less than 1:

```r

# calculating average counts
ave.counts <- calcAverage(sce, use_size_factors=FALSE)
head(ave.counts)

# plotting the average counts 
hist(log10(ave.counts), breaks=50, main="", col="skyblue", border=FALSE, xlab=expression(Log[10]~"average count"))

# selecting genes to keep
to.keep <- ave.counts >= 1
sce <- sce[to.keep,]
summary(to.keep)

```
>Q.25 How many genes were removed?

Also, genes that are expressed in very few samples are often not interesting as they may be driven by amplification artifacts. So we remove genes that are expressed in fewer than N cells:

```r

# extracting the number of cells with expressed genes
num.cells <- nexprs(sce, byrow=TRUE)
head(num.cells)

# visualizing the average counts across cells
ave.counts <- calcAverage(sce, use_size_factors=FALSE)
smoothScatter(log10(ave.counts), num.cells, ylab="Number of cells", xlab=expression(Log[10]~"average count"))

# removing genes that are not expressed in at least 5 cells
to.keep <- num.cells > 5
sce <- sce[to.keep,]
summary(to.keep)

```

>Q.26 With how many genes will we be analyzing?


***
### Next: [Smart-seq2-VIII: Normalization](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VIII:-Normalization)

### Previous: [Smart-seq2 VI: Outliers detection](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-VI:-Outliers-detection)

***
_Created by Marcela Dávila_