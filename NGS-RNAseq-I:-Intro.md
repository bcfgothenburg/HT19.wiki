### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze RNAseq expression sequencing data.**

>Your task is to hand-in the answers to all marked questions.


## The Data

You will be using 3 different datasets:

1. Leishmaniasis samples from healthy and affected individuals, used to generate a matrix count (in Unix)
2. Treatment comparison in parathyroid tumors, used for a DE paired analysis (in R)
3. Expression patterns of 2 yeast strains over time when exposed to oxidative stress, used for a Time course analysis  (in R)

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@rudy.biomedicine.gu.se
```

Set the environment by adding the following paths to your ``.bashrc`` file:

```
SAMTOOLS_HOME=$bin/samtools-1.9/bin
MULTIQC_HOME=$bin
SUBREAD_HOME=$bin/../.local/bin
SUBREADFC_HOME=$bin/subread-2.0.0-Linux-x86_64/bin
```
Reload your ``.bashrc`` with the ``source`` command.



***
### Next: [RNAseq II: Gene counts data](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-II:-Gene-counts-data)
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson and Katarina Truvé, 2018_