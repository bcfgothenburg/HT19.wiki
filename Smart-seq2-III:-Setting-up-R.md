### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

Now that you have generated the counts let's work with them using R. There are a lot of packages that can deal with single cell data and [this](https://github.com/seandavi/awesome-single-cell) is just one of many compilations.

> Copy/paste the following code but try to understand what each line is doing

For this practical we will be using the following packages:

* [SingleCellExperiment](https://bioconductor.org/packages/release/bioc/html/SingleCellExperiment.html): Methods to store data from single-cell experiments.

* [Scater](https://bioconductor.org/packages/release/bioc/html/scater.html): Collection of tools for quality control and visualization of single-cell RNAseq.

* [scran](http://bioconductor.org/packages/release/bioc/html/scran.html): Collection of tools for normalization, cell cycle phase assignment, batch effect correction marker gene identifacion for single-cel RNAseq.

## Loading packages

Start R in your local computer.

Select your working directory (where you have the ``all.counts`` file) by clicking: ``Session -> Set Working Directory -> Choose directory``

Load the libraries with the following code:

```r 

require("SingleCellExperiment")
require("scater")
library("scales")
library("scran")
library("destiny")
library("Rtsne")

# In case you need to install them

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("SingleCellExperiment", version = "3.8")

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("scater", version = "3.8")

#if (!requireNamespace("BiocManager", quietly = TRUE))
#    install.packages("BiocManager")
#BiocManager::install("scran", version = "3.8")

```

## Loading data

Read the data into R:

```r 

# read the file into a variable
counts <- read.delim("all.counts", header=TRUE, row.names=1, as.is=TRUE)

# display some lines of the variable to check the data
head(counts[1:10,1:5])

# calculating the dimensions of the variable
dim(counts)

```

>Q13. Do the dimensions of this matrix correspond to the numbers you got earlier, when you looked at the ``all.counts`` file?




***
### Next: [Smart-seq2-IV: Data pre-processing](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-IV:-Data-pre-processing)

### Previous: [Smart-seq2-II: From QC to gene counts](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-II:-From-QC-to-gene-counts)
***
_Created by Marcela Dávila_