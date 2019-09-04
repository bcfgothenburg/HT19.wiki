### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## The Data

For this part we will be using samples that investigates Leishmaniasis, which is a disease caused by protozoan parasites of the genus Leishmania. The raw data (``fastq`` files) were downloaded from [ENA](http://www.ebi.ac.uk/ena) (European Nucleotide Archive) under the project ``E-MTAB-4902``. 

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

You can find the article [here](https://academic.oup.com/jid/article-lookup/doi/10.1093/infdis/jiw446)

## The server 

Create an ``RNAseq`` folder in your home directory. Within it create the folders ``db``, ``Alignment`` and ``Counts``.

Create links to:

1. Alignment files from ``/home/teacher11/rnaseq/Alignment`` to your ``Alignment`` directory. You can use a _**for loop**_ for this:

```
for i in /home/teacher11/rnaseq/Alignment/*; do ln -s $i Alignment/; done
```
2. Database files from ``/home/teacher11/rnaseq/db`` to your ``db`` directory. You an also use a _**for loop**_ if you want


As you have already performed the quality filtering and alignment steps in previous exercises, we are taking on the analysis from the alignment files. So, just to refresh our minds:

>Q1. What are the typical steps you perform to obtain the alignment file? 

***
### Next: [RNAseq III: Alignment QC](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-III:-Alignment-QC)
### Previous: [RNAseq I: Introduction](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-I:-Intro)
***
_Developed by Sanna Abrahamsson, 2018._

