### Course: Gene expression analysis using R (F19H0049)
<hr>

There are many software packages for differential expression analysis of RNA-seq data. Several tools, such as ``DESeq2`` and ``edgeR``, start from read counts per gene and use the discrete nature of the data to do statistical tests appropriate for this kind of data.

Here you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

1. Load the ``DESeq2``, ``pheatmap``, ``RColorBrewer`` and ``biomaRt`` packages using the function ``library()``.

2. If you don't have them go ahead and install them. Some can be installed from the CRAN repository via your R console and others using Bioconductor, so just google a little and find out how to install them.


***
### Next: [R RNAseq IV: Read data](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-IV:-Read-data)
### Previous: [R RNAseq II: RNAseq pre-processing](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-II:-RNAseq-pre-processing)
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_