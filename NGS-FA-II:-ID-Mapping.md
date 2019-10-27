### Course: Analysis of next generation sequencing data (F19H0079)
<hr>


## Annotation using Biomart

It is quite usual that different programs require different identifiers. For instance, [DAVID](https://david-d.ncifcrf.gov/conversion.jsp) can work with Ensembl IDs however, [Enrichr](https://amp.pharm.mssm.edu/Enrichr/) only takes gene symbols. 

Let's try [``biomaRt``](https://bioconductor.org/packages/release/bioc/html/biomaRt.html). Here we specify which BioMart database (*ensembl*) and dataset (*hsapiens*) we want to use:

```r
library("biomaRt")

ensembl = useMart("ensembl")
ensembl = useDataset("hsapiens_gene_ensembl", mart=ensembl)
```

*Note: In case you are working with other organism than human, you can use ``listMarts()`` and ``listDatasets(ensembl)`` to see what is available.*

Since the annotation can take a while, let's create a subset of our data by using ``head()``, which will display the first 5 genes:

```r
tmp <- head(res)     
tmp
```

Now let's use ``getBM()``, the main function that will map our ensembl identifiers to the database:

```r
tmp_ann <- getBM(attributes = c("ensembl_gene_id","description"),  # annotations we want
                 filters    = "ensembl_gene_id",                   # type of IDs we have
                 values     = rownames(tmp),                       # IDs
                 mart       = ensembl)                             # database to use

tmp_ann
```

Rerun the code above but add ``external_gene_name`` as attribute.

>Q. What kind of identifier did you add?


One of the most common identifiers used across most of the R packages is the ``entrez ID``, 1 to 9 digits or special values. 

Add the ``entrez ID`` to your subset. You can use ``View(listAttributes(ensembl))`` to browse all the attributes available and select the correct syntax to add the ``entrez ID``. Your ``tmp`` object should look like:

```
  ensembl_gene_id entrezgene_id
1 ENSG00000000003          7105
2 ENSG00000000419          8813
3 ENSG00000000457         57147
4 ENSG00000000460         55732
5 ENSG00000000938          2268
6 ENSG00000000971          3075
```

Once you are happy with the output, re-run your code to annotate ``res`` (the entire dataset). Substitute ``tmp`` for ``res`` and ``tmp_ann`` for ``res_ann`` in your code. This can take several minutes, so be patient.


Once you are done, check the dimensions of your dataset. Remember that we need to make constant QC checks!. Use the ``dim()`` function or have a look under the ``Environment`` tab at the right up panel in your Rstudio window.

<p  align="center">
<img src="https://github.com/bcfgothenburg/HT19/blob/master/environment.PNG" width="40%"></p>

Let's investigate which genes were not successfully mapped to an ``ensembl ID``. For this we will be using the ``VennDiagram`` package. First we create a vector containing the ``ensembl IDs`` from the ``res`` and the ``res_ann`` objects so we can compare them:

```r
library(VennDiagram)

x = list("all"=rownames(res), "ann"=res_ann$ensembl_gene_id)
str(x)
```

Then we use ``venn.diagram()`` to plot the data, where ``fill`` is used to set up the colors and ``alpha`` sets the transparency of the color:

```r
vd <- venn.diagram(x, NULL,fill=c("red", "blue"), alpha=0.3)
grid.newpage()
grid.draw(vd)
```

>Q. What percentage of our genes lack entrez ID? 

Let's check a couple of those unmapped genes by extracting them with ``setdiff()``:

```r
setdiff(x$all, x$ann)
```

Select a couple and look for them at [Ensembl](https://www.ensembl.org/index.html), hopefully we will find out why they didn't map.

>Q. What are some reasons these genes weren't successfully mapped?

When mapping IDs among different databases, we will have 1-to-1 relationships, the ones that make our life easy, but we also have 1-to-many mappings. Let's investigate this.

First we need to identify if we have this 1-to-many relationships. Here we select the identifiers and save them in a data.frame, then we use ``duplicated()`` together with ``table()`` to identify how many 1-to-may IDs we have:

```r
df <- data.frame(res_ann$ensembl_gene_id)
str(df)

table(duplicated(df$res_ann.ensembl_gene_id))
```

Then we display the list of duplicated gene IDs to finally extract them from our original data ``res_ann``:

```r
df$res_ann.ensembl_gene_id[duplicated(df$res_ann.ensembl_gene_id)]

res_ann[df$res_ann.ensembl_gene_id %in% df$res_ann.ensembl_gene_id[duplicated(df$res_ann.ensembl_gene_id)],]
```

Select a case and try to figure out why we have double IDs.

>Q. How can this affect the results that we get?


***
### Next: [NGS FA III: goProfiles](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-III:-goProfiles)
### Previous: [NGS FA I: Intro](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-I:-Intro)
***


_Developed by Marcela Dávila, 2019._

