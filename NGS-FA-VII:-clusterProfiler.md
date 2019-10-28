### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## clusterProfiler

[``clusterProfiler``](https://bioconductor.org/packages/release/bioc/html/clusterProfiler.html) implements methods to analyze and visualize functional profiles (GO and KEGG) of gene and gene clusters.

So let's revise all the different functional analysis with this package. To visualize the result you can use the same functions as for the ``ReactomePA`` package.

### Gene ontology


``groupGO()`` is designed for gene classification based on GO distribution at a specific level:

```r
library("clusterProfiler")

res_padj2_ggo <- groupGO(gene   = names(res_padj2),
                         OrgDb    = org.Hs.eg.db,
                         ont      = "BP",
                         level    = 2,
                         readable = TRUE)
```

``enrichGO()`` will return the enrichment GO categories after FDR control. In this case we are setting the ``universe`` to the entire set of genes we have from our data:

```r
res_padj2_ego <- enrichGO(gene         = names(res_padj2),
                          universe      = names(res_ann$entrezgene_id),
                          OrgDb         = org.Hs.eg.db,
                          ont           = "BP",
                          pAdjustMethod = "BH",
                          pvalueCutoff  = 0.01,
                          qvalueCutoff  = 0.05,
                          readable      = TRUE)
```

``gseGO()`` runs a gene set enrichment analysis using GO. Here we use the ranked list of genes, based on ``padj``:

```r
res_padj2_gseGO <- gseGO(geneList    = res_padj2_sort,
                         OrgDb        = org.Hs.eg.db,
                         ont          = "BP",
                         nPerm        = 1000,
                         minGSSize    = 100,
                         maxGSSize    = 500,
                         pvalueCutoff = 0.2,
                         verbose      = TRUE)
```


### KEGG

``enrichKEGG()`` runs the KEEG enrichment analysis of a gene set with FDR control:

```r
res_padj2_eK <- enrichKEGG(gene        = names(res_padj2),
                           organism     = 'hsa',
                           pvalueCutoff = 0.05)
```


``gseKEGG()`` runs the geneset enrichment for KEGG.

```r
res_padj2_gseK <- gseKEGG(geneList    = res_padj2_sort,
                          organism     = 'hsa',
                          nPerm        = 10000, 
                          minGSSize    = .6,
                          pvalueCutoff = 0.7,
                          verbose      = TRUE)
```


Remember that there are still a lot of different algorithms/implementations for functional analysis and you need to try different settings. Be aware of the pitfalls and weaknesses they have and more importantly, you need to back up your results with experiments and literature reviews.



***
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
### Previous: [NGS FA VI: ReactomePA](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-VI:-ReactomePA)
***


_Developed by Marcela Dávila, 2019._

