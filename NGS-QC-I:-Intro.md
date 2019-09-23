### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

**The purpose of this exercise is to introduce you to common tools to 
asses the quality of sequencing data and filter it according.**

>Your task is to run different tools for quality control (FastQC, FastQ Screen and multiQC) and filtering (FASTX Toolkit, Trim Galore! and PRINSEQ) of sequencing data . <br><br>Write a report where you shortly describe the differences/advantages/drawbacks of the different tools. Justify your preference towards any of the tools.

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report.

## The Data

Our data involves sequencing data from different sequencing applications:

* http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full
* https://www.encodeproject.org/: ENCFF121FBT, ENCFF931PQC, ENCFF836ILC, ENCFF263KEN, ENCFF831GJV, ENCFF017GWO
* http://www.ebi.ac.uk/ena: ERR1523947, ERR1523948, ERR1523949
* Other data courtesy of JBP and CJ

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users), using the credentials provided:
```
    ssh -Y your_account@remote_server
```

Set the environment by opening your ``.bashrc`` file in a text editor. Then copy the following paths (location of the programs we will be using):

```
FASTQC_HOME=$bin/FastQC
MULTIQC_HOME=$bin
BOWTIE2_HOME=$bin/bowtie2-2.3.5.1-linux-x86_64
FASTQSCREEN_HOME=$bin/fastq_screen_v0.14.0
FASTX_HOME=$bin/fastx_toolkit_0.0.13
CUTADAPT_HOME=$bin/../.local/bin
TRIMGALORE_HOME=$bin/TrimGalore-0.6.4
PRINSEQ_HOME=$bin/prinseq-lite-0.20.4
```

When you have modified your ``.bashrc`` file, reload it with this command (this needs to be done in every open terminal window):

```
source .bashrc
```

***
### Next: [QC II: Quality check](https://github.com/bcfgothenburg/HT19/wiki/NGS-QC-II:-Quality-check)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)

***

_Developed by Marcela Dávila, 2017._