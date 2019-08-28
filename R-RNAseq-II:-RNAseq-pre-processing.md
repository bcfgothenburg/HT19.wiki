### Course: Gene expression analysis using R (F19H0049)
<hr>

Next generation sequencing data needs to be processed in order to be used and analyzed. These are the general steps the data needs to go through once you get the raw data (fastq files) from the sequencer center:

* Quality Check: Here we evaluate that the sequencing of our samples is of good quality.
<p align="center">
   <img src="https://github.com/bcfgothenburg/HT17/blob/master/qc.PNG" width="50%" align="middle">
</p>

* Quality Filter: Here we remove low quality sequences (or part of a sequence) based on certain criteria.
<p align="center">
 <img src="https://github.com/bcfgothenburg/HT18/blob/master/QC_filter.JPG" width="50%" align="middle">
</p>

* Mapping towards a reference genome: Here we compare each read to our reference genome in order to identify the location from where the piece of RNA came from.
<p align="center">
 <img src="https://github.com/bcfgothenburg/HT18/blob/master/rnaseq_aln.JPG" width="20%" align="middle">
</p>

* Feature counting: Here we count the amount of reads that have been assigned to the genes. This will give us an idea of the expression level of the genes. The more reads (or more counts) the more expressed the gene is.
<p align="center">
 <img src="https://github.com/bcfgothenburg/HT18/blob/master/counts.JPG" width="50%" align="middle">
</p>

After this point, we can do different types of analysis, like differential expression, pathway analysis, etc. The data you will be analyzing was already per-processed following this steps. If you have any questions just ask!

So now it is your turn to analyze the data ...


***
### Next: [R RNAseq III: Install and load packages](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-III-:Install-and-load-packages)
### Previous: [R RNAseq I: Instructions](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-I:-Instructions)
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_