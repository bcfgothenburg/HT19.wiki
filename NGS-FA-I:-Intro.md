### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

**The purpose of this exercise is to introduce you to a selection of R packages that aid in the analysis of functional annotation, focusing on gene ontology and kegg pathways.**

>Your task is to run different packages (goProfiles, topGO, pathview, gage, ReactomePA and clusterProfiler) and understand how the different algorithms work. <br><br>Write a report where you shortly describe the differences/advantages/drawbacks of each package/algorithm, including some visualization. Justify your preference towards any of the tools. 

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report.

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT19/blob/master/pathw_start.PNG" width="50%"></p>

***

## The Data

Leishmaniasis, is a disease caused by protozoan parasites of the genus *Leishmania* and spread by the bite of certain types of sandflies. The raw data (``fastq`` files) was downloaded from [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) under the project ``E-MTAB-4902`` and processed through a standard RNAseq workflow, generating a counts matrix. This matrix was analyzed with ``DESeq2`` and the resulting DE matrix will be our input data for this practical.

These are the samples used:
	
| Run Accession | Type                   | ID    |
|---------------|------------------------|-------|
| ERR1523942    | Normal                 | Ctrl1 |
| ERR1523943    | Normal                 | Ctrl2 |
| ERR1523944    | Normal                 | Ctrl3 |
| ERR1523945    | Normal                 | Ctrl4 |
| ERR1523946    | Normal                 | Ctrl5 |
| ERR1523947    | Visceral Leishmaniasis | VL1   |
| ERR1523948    | Visceral Leishmaniasis | VL2   |
| ERR1523949    | Visceral Leishmaniasis | VL3   |

You can find the article [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446).
	

Download ``VL_vs_Ctrl_deseq.txt`` (typical output from a DESeq2 analysis) from the server under ``/home/teacher5/rnaseq/DE/`` and save it to your local computer.

<!-- scp teacher11@rudy.biomedicine.gu.se:/home/teacher11/rnaseq/DE/* .-->

## Set up

Start ``Rstudio`` and set up your working directory: Go to ``Session -> Set Working Directory -> Choose Directory`` and choose the directory where you saved the deseq results file. 

These are some of the packages we will be using. Install them in case you haven't, we will be loading them whey they are required.

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("topGO")
BiocManager::install("Rgraphviz")
BiocManager::install("goProfiles")
BiocManager::install("org.Hs.eg.db")
BiocManager::install("pathview")
BiocManager::install("biomaRt")
BiocManager::install("gage")
BiocManager::install("gageData")
BiocManager::install("clusterProfiler")
BiocManager::install("DOSE")
BiocManager::install("ReactomePA")
install.packages("VennDiagram")
```

Before we start, remember you can check the documentation of a function by typing ``?`` before the function. In case you want to understand more about the syntaxis:

```r
?read.table
```

Now let's load the data. 

Here we are using the ``read.table()`` function to read the data, where the first row has the gene names and the first column the different statistics from the DE analysis.

```r
res <- read.table("VL_vs_Ctrl_deseq.txt", header=TRUE, row.names=1)
head(res)
```
>Q. Which type of identifier has been used to annotate our genes?

>Q. How many genes do we have? Hint: use ``dim(res)`` or ``str(res)``

>Q. What is the highest/lowest fold change? Hint: you can use the ``summary(res)`` function.


***
### Next: [NGS FA II: ID Mapping](https://github.com/bcfgothenburg/HT19/wiki/NGS-FA-II:-ID-Mapping)
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***
_Developed by Marcela Dávila, 2019._
