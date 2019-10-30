### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## goProfiles

[goProfiles](http://bioconductor.org/packages/release/bioc/html/goProfiles.html) is an R package for the statistical analysis of functional profiles, providing with a basic distribution of GO terms within our dataset.

Let's select genes with a ``padj`` < 0.01:


```r
res_sig <- res[ which(res$padj < 0.01), ]
```
>Q. How many genes are we using? Hint: You can use ``nrow(res_sig)``

Then we annotate ``res_sig`` with an ``entrezgene_id``, creating an object called ``res_sig_ann``. Use the ``getBM()`` code from the previous section, having only the ``entrezgene_id`` as attribute. If you do ``head(res_sig_ann)``, you should see something like:

```
  entrezgene_id
1          2729
2         81887
3           952
4         10180
5          6521
6         55904
```

Now, let's create a GO profile considering only the Molecular Function (MF). ``basicProfile()`` is the function computing the basic functional profile; given a list of genes, ontology and level of the GO. ``printProfiles()`` will print the text information of the profile while  ``plotProfiles`` will plot such information:

```r
library("goProfiles")

profile_MF_1 <- basicProfile (res_sig_ann$entrezgene_id,      # list of idenfieres
                              onto       = "MF",              # GO level: MF, CC, BP, any
                              level      = 1,                 # level down the GO tree
                              orgPackage = "org.Hs.eg.db")    # database

printProfiles(profile_MF_1)

plotProfiles(profile_MF_1)
```

Quite general right?. Now rerun the code but change the ``level`` parameter to ``2`` and ``3``. Use ``printProfiles`` and ``plotProfiles`` as well. You will notice that some names are cropped, in order to see them, you can add ``Width=50`` in ``printProfiles`` and ``labelWidth=50`` in ``plotProfiles``. 

>Q. What do you consider the best level?

Rerun the code using the Biological Process (``BP``) and your favorite ontology level and then try the Cellular Component (``CC``) as well.

It is quite common to do comparisons between datasets, to illustrate this, let's compare upregulated and downregulated genes. First we create two separate lists, one with upregulated genes and the other with downregulated genes:

```r 
res_sig_up <- res_sig[(res_sig$log2FoldChange>=2),]
nrow(res_sig_up)

res_sig_down <- res_sig[(res_sig$log2FoldChange<=-2),]
nrow(res_sig_down)
```

Then, we map them to their corresponding ``entrezgene_id``:

```r
res_sig_down_ann <- getBM(attributes = "entrezgene_id",
                          filters    = "ensembl_gene_id",
                          values     = rownames(res_sig_down),
                          mart       = ensembl)

res_sig_up_ann <- getBM(attributes = "entrezgene_id",
                        filters    = "ensembl_gene_id",
                        values     = rownames(res_sig_up),
                        mart       = ensembl)
```

and then we create the goProfiles. Note we are using ``ANY`` as an ontology type:

```r
profile_down <- basicProfile(res_sig_down_ann$entrezgene_id,
                             onto       = "ANY",
                             level      = 2,
                             orgPackage = "org.Hs.eg.db") 

profile_up <- basicProfile(res_sig_up_ann$entrezgene_id,
                           onto       = "ANY", 
                           level      = 2,
                           orgPackage = "org.Hs.eg.db")

plotProfiles(profile_up, multiplePlots = FALSE, labelWidth=50)

plotProfiles(profile_down, multiplePlots = TRUE, labelWidth=50)
```

Note how we can have the three profiles in the same graph (``multiplePlots=TRUE``), however, it is still difficult to compare one set to the other. Let's merge the data and plot it. For this we make use of ``mergeProfilesList()``:

```r
profiles_merged <- mergeProfilesLists(profile_down,
                                      profile_up, 
                                      profNames = c("down","up"))

printProfiles(profiles_merged, percentage=TRUE)

plotProfiles(profiles_merged, percentage=TRUE, labelWidth=50, legendText=c("up","down"))
```

> Q. What does the ``percentage`` mean? Hint: read the documentation at ``?printProfiles``

***
### Next: [NGS FA IV: topGO](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-IV:-topGO)
### Previous: [NGS FA II: ID Mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-II%3A-ID-Mapping)
***


_Developed by Marcela Dávila, 2019._