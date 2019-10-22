### Course: HT18 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

The aim with this practical is to introduce you to some R packages for the analysis of single cell RNAseq data (scRNAseq). In this section we will work with Smart-Seq2 data derived from single cells progressing through the cell cycle without prior syncrhonization. You can find more information about this study [here](https://www.sciencedirect.com/science/article/pii/S002228361730493X).

**Please have in mind that every scRNAseq project is different and since there are no golden standards yet, most of the analyses are tailored made. This is just an introduction of some of the data characteristics, principles and analyses that are general to many single cell sequencing applications.**

## The Data

The scRNA-seq data can be found at the ArrayExpress database at EMBL-EBI under accession number [E-MTAB-6142](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-6142/).
In total, we have 96 samples (cells), these were sorted according to cell cycle phases G1, S and G2/M obtaining 32 cells for each phase.

The Smart-seq2 protocol was used to generate the libraries and they were sequenced in an Illumina NextSeq500. ERCC  spike-in controls were used.

You can download the required files from the [GU-box](https://gubox.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca):
* raw_multiqc.html
* alignment_multiqc.html
* all.counts

During this exercise we will cover:

* [From QC to gene counts](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-II:-From-QC-to-gene-counts)
* [Setting up R](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-III:-Setting-up-R)
* [Data pre processing](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-IV:-Data-pre-processing)
* [QC metrics](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-V:-QC-metrics)
* [Outliers detection](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-VI:-Outliers-detection)
* [Gene level expression metrics](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-VII:-Gene-level-expression-metrics)
* [Normalization](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-VIII:-Normalization)
* [Visualization](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-IX:-Visualization)



***
### Next: [Smart-seq2-II: From QC to gene counts](https://github.com/bcfgothenburg/HT18/wiki/Smart-seq2-II:-From-QC-to-gene-counts)

### Home: [Single-cell tumor biology and tumor heterogeneity (SB00027)](https://github.com/bcfgothenburg/HT18/wiki/scRNAseq)
