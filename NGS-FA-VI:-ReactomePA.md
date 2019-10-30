### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## ReactomePA

[ReacomePA](https://bioconductor.org/packages/release/bioc/html/ReactomePA.html) provides functions for pathway analysis based on the REACTOME pathway database. It implements enrichment analysis, gene set enrichment analysis and several functions for visualization.

### Enrichment Analysis

Let's start with the enrichment analysis. 

```r
library("ReactomePA")

res_sig_ePA <- enrichPathway(gene     = as.vector(rownames(res_sig_ann)), 
                             readable = TRUE)
```

Have a look at the ``res_sig_ePA`` object under the ``Environment`` tab or by typing ``View(res_sig_ePA)``.

>Q. What statistical correction was carried out? Which other could be used? Hint: check the documentation at ``?enrichPathway``


Display the first lines of the results, and get familiar with the different columns:

```r 
head(res_sig_ePA)
```

>Q. How many enriched pathways were found? Hint: use the following expression, since it's a little tricky to get this info:

```r
table(res_sig_ePA@result[["p.adjust"]]<0.01)
```

Now some visualization. Here we will generate several types of graphs that have been re implemented within ``ReactomePA``, documentation [here](https://bioconductor.org/packages/devel/bioc/manuals/enrichplot/man/enrichplot.pdf). Feel free to play with the different arguments we use in the practical.

### Some visualization

Let's start with the ``barplot``:

```r
library("DOSE")

barplot(res_sig_ePA)
```
You can control the amount of categories to show by adding ``showCategory`` argument. Give it a try:

```r
barplot(res_sig_ePA, showCategory=20)
```

The x-axis shows the ``Count`` field from the result, you can show the ``GeneRatio`` instead, by adding the ``x`` argument:

```r
barplot(res_sig_ePA, showCategory=20, x="GeneRatio")
```

And also change the coloring to either show the ``pvalue``, or ``qvalue`` with the ``color`` argument:

```r
barplot(res_sig_ePA, showCategory=20, color="qvalue")
```

A similar plot is the ``dotplot``, it accepts all the arguments from the ``barplot``:

```r
dotplot(res_sig_ePA, showCategory=20)
```

The ``emapplot`` shows the enrichmet plot from the over-representation test:

```r
emapplot(res_sig_ePA)
```


The ``cnetplot`` is a gene-concept network that show potentially biological complexities (when a gene may belong to multiple annotation categories). The ``foldChange`` argument will add coloring of expression to our genes, while the ``showCategory`` argument will show you the number of enriched terms to display:

```r
cnetplot(res_sig_ePA, 
         foldChange   = res_sig2_fc, 
         showCategory = 2)
```

Adding the ``colorEdge`` argument will color the lines (gene-category) of the same category with the same color, for easier interpretation:

```r
cnetplot(res_sig_ePA,
         foldChange   = res_sig2_fc,
         showCategory = 2,
         colorEdge    = TRUE)
```


And we can also change the layout:

```r
cnetplot(res_sig_ePA,
         foldChange   = res_sig2_fc, 
         showCategory = 2,
         colorEdge    = TRUE,
         circular     = TRUE)
```

When we have several categories, the ``emapplot`` can get quite busy. An alternative to this is the ``heatplot``, a heatmap plot showing the different functional classifications:

```r
heatplot(res_sig_ePA,
         foldChange   = res_sig2_fc,
         showCategory = 10)
```

>Q. Why are there some genes in gray? How could you color them?

### GSEA

Now let's try the gene set enrichment, looking at coordinated changes rather than single gene changes.

First we need to select our data based on a sorting measure, in our case we can use the ``padj``:

```r
res_padj <- res[res$padj<=0.1,]
head(res_padj)
```

then we add the ``entrezID``:

```r
res_padj_ann <- as.data.frame(mol.sum(mol.data   = res_padj,
                                      id.map     = id.map,
                                      sum.method = "mean"))
```

And we then create a ranked list based on the ``padj``:

```r
res_padj2 <- res_padj_ann$padj
names(res_padj2)<-rownames(res_padj_ann)
res_padj2_sort <- sort(res_padj2, decreasing = TRUE)
head(res_padj2_sort)
```

Once we have the list we can run the ``gsePathway()`` function which will perform the GSE analysis:

```r
res_padj2_gseP <- gsePathway(res_padj2_sort,
                          nPerm         = 10000,
                          pvalueCutoff  = 0.3,
                          pAdjustMethod = "BH",
                          verbose       = TRUE)

res_padj2_gseP@result

```


Use the ``dotplot``, ``cnetplot`` and ``heatplot`` to visualize the results.

We can generate an extra visualization with ``gseaplot()``, which will show us the enrichment score for a gene set:

```r
gseaplot(res_padj2_gseP, geneSetID = "R-HSA-6798695", title="R-HSA-6798695")
```


***
### Next: [NGS FA VII: clusterProfiler](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-VII:-clusterProfiler)
### Previous: [NGS FA V: pathwview](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-V:-pathview)
***


_Developed by Marcela Dávila, 2019._