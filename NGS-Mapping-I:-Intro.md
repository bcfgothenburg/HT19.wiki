### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

**The purpose of this exercise is to introduce you to some common aligners and understand that you should be familiar with the data to be analyzed in order to pick the right tool.**

>Your task is to run different tools for mapping sequencing data (BWA, Bowtie2, TopHat and STAR) generate some statistics (samtools, picard) and visualize the alignments using IGV. <br><br>Write a report where you shortly describe the differences/advantages/drawbacks of the different tools. Justify any preference towards any of the tools.

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report

## The Data

For these exercises, we will be using data from samples AS_2 (exome) from this [paper](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full) and Ctrl1 (RNAseq) that target chr21 from [ENA](https://www.encodeproject.org/) (ERR1523942)

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):

    ssh -X your_account@remote_server

Set the environment by opening your .bashrc file in a text editor. Then copy the following paths (location of the programs we will be using):

```
chr11_ref=$bin/../db/chr11.fa
BWAMEM2_HOME=$bin/bwa-mem2-2.0pre1_x64-linux/
SAMTOOLS_HOME=$bin/samtools-1.9/bin/
BOWTIE2_HOME=$bin/bowtie2-2.3.5.1-linux-x86_64
TOPHAT2_HOME=$bin/tophat-2.1.1.Linux_x86_64
STAR_HOME=$bin/STAR-2.7.2b/source
PICARD_HOME=$bin/picard.2.20.8.jar
MULTIQC_HOME=$bin
```

When you have modified your ``.bashrc`` file, reload it with this command (this needs to be done in every open terminal window):

```
source .bashrc
```

***
### Next: [Mapping II: Aligners](https://github.com/bcfgothenburg/HT19/wiki/NGS-Mapping-II:-Aligners)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._