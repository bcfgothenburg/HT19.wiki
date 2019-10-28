### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## topGO

[topGO](https://bioconductor.org/packages/release/bioc/html/topGO.html) works with various test statistics and various algorithms. Including list of genes (Fisher test), gene ranks (Kolmogorov-Smirnov) and gene expression (Goeman’s globaltest).


```r 
library("topGO")

res_GO <- new("topGOdata",                                     # object to be created
              description = "Leishmaniasis project",           # name of the project
              ontology    = "BP",                              # BP, MF, or CC
              allGenes    = setNames(res$padj, rownames(res)), # gene rank vector
              geneSel     = function(x) x<0.01,                # function to select genes from allGenes
              nodeSize    = 10,                                # remove GO-terms with less than this number of genes
              mapping     = "org.Hs.eg.db",                    # annotation database
              ID          = "ensembl",                         # gene ID used in allGenes
              annot       = annFUN.org)                        # GO terms db

res_GO
```

Let's run three different statistics (*Fisher, KS and t-test*) and compare them. For this we will be using ``runTest()``. [Here](https://bioconductor.org/packages/release/bioc/vignettes/topGO/inst/doc/topGO.pdf) under Chapter 6, you can find a nice explanation of the different tests that can be used.

```r
res_GO_Fisher <- runTest(res_GO,
                         statistic = "fisher",
                         algorithm = "classic")
str(res_GO_Fisher)

res_GO_KS <- runTest(res_GO, 
                     statistic = "ks",
                     algorithm = "classic")
str(res_GO_KS)

res_GO_T <- runTest(res_GO, 
                    statistic = "t",
                    algorithm = "classic")
str(res_GO_T)
```

Now we create pvalue histograms for each test to have an overview of the amount if significant GO's:

```r 
hist(score(res_GO_Fisher), breaks=50, xlab="p-values", col="skyblue", main="Fisher (classic)", ylim=c(0,900))

hist(score(res_GO_KS), breaks=50, xlab="p-values", col="skyblue", main="KS (classic)", ylim=c(0,900))

hist(score(res_GO_T), breaks=50, xlab="p-values", col="skyblue", main="t-test (classic)", ylim=c(0,900))
```

> Q. What can you conclude from the histograms? Which statistic do you think it is more suitable to analyze our data? Why?

Let's display the three statistics for the top 10 GOs, using ``GenTable()``:

```{r eval=FALSE, echo=TRUE}
res_GO_table <- GenTable(res_GO,
                     classicFisher = res_GO_Fisher,
                     classicKS     = res_GO_KS,
                     elimKS        = res_GO_T,  
                     orderBy       = "classicKS",
                     ranksOf       = "classicFisher",
                     topNodes      = 10)

res_GO_table
```

>Q. Is there any overlap among the top GOs when using different test statistics? 

The ``showSigOfNodes()`` function will help us to plot the subgraphs of the most significant GO terms. Use the statistic you chose as best and replace it in the following code: 

```r
showSigOfNodes(res_GO, score(res_GO_??), firstSigNode=1, useInfo ='all')
```

> Q. What does the square mean? Hint: read the documentation at ``?showSigOfNodes``

Change the ```firstSigNode`` to 2, 3, 4 ,5 and see the graph grow!



***
### Next: [NGS FA V: pathview](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-V:-pathview)
### Previous: [NGS FA III: goProfiles](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-III:-goProfiles)
***


_Developed by Marcela Dávila, 2019._

