### Course: Analysis of next generation sequencing data (F19H0079)
<hr>


## Pathview and GAGE

[Pathview](https://bioconductor.org/packages/release/bioc/html/pathview.html) is a tool set for pathway based data integration and visualization and it has it's own auxiliary routines to connect different gene IDs. 

Let's map our significant ``Ensembl IDs`` to ``Entrez Gene IDs``. First we use ``id2eg()`` to create a ENSEMBLE -> ENTREZ dictionary:

```r
library("pathview")

id.map <- id2eg(ids      = rownames(res),
                category = "ENSEMBL", 
                org      = "Hs")
head(id.map)
```

Then ``mol.sum()`` will help us to summarize the data, changing one identifier to another:

```r
res_sig2 <- as.data.frame(mol.sum(mol.data       = res_sig,
                                      id.map     = id.map,
                                      sum.method = "mean"))
head(res_sig2)
```

> Q. What is ``sum.method``? What other options are there to merge the data? Which one do you think is the best? Hint: you can check the documentation at ``?mol.sum``. 

When we created the dictionary of identifiers, you got a message:

```
'select()' returned 1:many mapping between keys and columns. 
```

These 1-to-many are represented with a semicolon ``;``, let's identify them to check which are those doubled annotations:

```r 
res_sig2[grep(";",rownames(res_sig2)),]
```
Check a couple of them to understand why they were assigned two identifiers.

To go on with the analysis, we select the foldchanges that will be the coloring shade in the visualization:

```r
res_sig2_fc = res_sig2$log2FoldChange
names(res_sig2_fc) = rownames(res_sig2)
head(res_sig2_fc)
```
Then we run the [GAGE](https://bioconductor.org/packages/release/bioc/html/gage.html) analysis, a method for gene set (enrichment or GSEA) or pathway analysis. 

```r
library("gage")
data(kegg.gs)

res_sig2_gageK <- gage(res_sig2_fc,        # ranked gene list
                      gsets = kegg.gs)     # database
```

Have a look at the content of the created object by either typing ``View(res_sig2_gageK)`` or just clicking the object in your Rstudio sessions Environment tab (Window to your right).

>Q. What are the list components? What do they mean? Hint: you can read the documentation at ``?gage``

Once the tests are done, we just need to select those statistically significant KEGG pathways (from both sides of the distribution):

```r
# upper limit
sel_greater <- res_sig2_gageK$greater[,"p.val"] < 0.1 & !is.na(res_sig2_gageK$greater[,"p.val"])

pid_greater <- rownames(res_sig2_gageK$greater)[sel_greater]
pid_greater

#lower limit
sel_less <- res_sig2_gageK$less[,"p.val"] < 0.1 & !is.na(res_sig2_gageK$less[,"p.val"])

pid_less <- rownames(res_sig2_gageK$less)[sel_less]
pid_less
```
Finally, we visualize them. Let's first play with some graphical options. Run the following code and compare the resulting graphs.

_Note: The resulting graphs will be directly saved under your working directory, no visualization will be prompted as a plot in R._

```r
pv_out1 <- pathview(gene.data  = res_sig2_fc,
                    pathway.id = "hsa04110", 
                    species    = "hsa",
                    out.suffix = "1")

pv_out2 <- pathview(gene.data   = res_sig2_fc,
                    pathway.id  = "hsa04110", 
                    species     = "hsa", 
                    out.suffix  = "2" , 
                    kegg.native = F)

pv_out3 <- pathview(gene.data   = res_sig2_fc, 
                    pathway.id  = "hsa04110",
                    species     = "hsa", 
                    out.suffix  = "3", 
                    kegg.native = F, 
                    split.group = T)
```

We can also automate the process by using ``sapply()``, so we can plot all the significant pathways:

```r
pid <- substr(c(pid_greater, pid_less), 1, 8)
pid

pv_out <- sapply(pid, function(pid) pathview(gene.data  =  res_sig2_fc,
                                             pathway.id = pid,
                                             species    = "hsa",
                                             out.suffix = "sig"))
```
Have a look a the created files.

***
### Next: [NGS FA VI: ReactomePA](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-VI:-ReactomePA)
### Previous: [NGS FA IV: topGO](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-IV:-topGO)
***


_Developed by Marcela Dávila, 2019._

