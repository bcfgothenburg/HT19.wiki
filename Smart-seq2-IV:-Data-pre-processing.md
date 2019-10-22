### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Let's add some information (metadata) to the counts, like the ``sample name`` and their corresponding ``phase``:

```r

# extracting the identifiers
cellIDs <- colnames(counts)
head(cellIDs)

# separating the sample_name from the cell_cycle annotation
cell_info <- strsplit(cellIDs, "_")
head(cell_info)

# assigning the sample name and the phase to variables that will be used later on
Cycle <- unlist(lapply(cell_info, function(x){x[1]}))
summary(factor(Cycle))

SampleNames <- unlist(lapply(cell_info, function(x){x[2]}))
head(SampleNames)

```

>Q14. How many cells do we have at each cycle phase?

Now we need to create an ``object`` with this data so it can be properly managed by the R packages we will be using:

```r

# adding the metadata
cell_annotation <- data.frame(cycle=Cycle, sample=SampleNames)

# adding the identifiers
rownames(cell_annotation) <- colnames(counts)

# creating the object
sce <- SingleCellExperiment(assays=list(counts=as.matrix(counts)), colData=cell_annotation)

# visualizing the object
sce

```

>Q15. What kind of information is it stored under the ``rownnames`` attribute? What metadata do we have (look under the ``ColData names`` attribute)

Remember that the dataset contains spike-ins, so let's track them and identify them as such:

```r

# Labelig spike-ins
isSpike(sce, "ERCC") <- grepl("ERCC-", rownames(sce))
sce

```

Note that the ``ERCC`` label is now under the ``spikeNames`` attribute.

An indicator of cell quality is the proportion of mitochondrial reads since they tell us about the integrity of the cells. Let's track them so we can look at them later on:

```r

# Labeling some mitochondrial genes
isSpike(sce, "MT") <- rownames(sce) %in% c("ENSG00000198899", "ENSG00000198727", "ENSG00000198888", "ENSG00000198886", "ENSG00000212907", "ENSG00000198786", "ENSG00000198695", "ENSG00000198712", "ENSG00000198804", "ENSG00000198763", "ENSG00000228253", "ENSG00000198938", "ENSG00000198840")
sce

```

As you can see, the mitochondrial annotation ``MT`` is also under the ``spikeNames`` attribute.





***
### Next: [Smart-seq2-V: QC metrics](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-V:-QC-metrics)

### Previous: [Smart-seq2-III: Setting up R](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-III:-Setting-up-R)
***
_Created by Marcela Dávila_