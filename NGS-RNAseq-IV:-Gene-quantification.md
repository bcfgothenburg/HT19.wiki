### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Gene counts

The next step is to count the amount of reads aligned towards the genes in the reference genome. To save time we only focus on chromosome 21. 

Extract all the reads that maps towards **chromsome 21** for one sample and save them in SAM format. 

There are multiple tools to extract the gene counts, here we are focusing on [HTseq](https://htseq.readthedocs.io/en/release_0.10.0/). 

Run ``htseq-count`` on your sam file. Use ``Homo_sapiens.GRCh37.75_chr21.gtf`` as the reference gtf file, which contains the feature (exon/genes) coordinates in the reference genome.  

_Obs! Please ignore the warnings from htseq that tells you about missing pairs. This is because you only extracted reads towards chromosome 21. The missing pairs are mapping towards other chromosomes_

>Q6. How many genes do you have in the count file that have no expression? 
 
>Q7. Which gene has the highest amount of count? 

Have a look at end of the count file. Here we have statistics about the alignment and how many reads that were mapped towards annotated features. After assessing these statistics, always remove them before the differential expression (DE) analysis so these numbers won't affect the following steps. 

``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix as input meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. Go to the count folder and create such matrix. Hint: you can use ``paste``, which helps you to merge data files horizontally. Before using ``paste`` you need to know that the gene tables are in the same order and contains the same amount of data.

>Q8. What are the dimensions of your matrix? 

The next step is to analyze the data in DEseq2. 
 
**NOTE: If you want to perform the analysis of this dataset (using a simple design: control vs disease, for instance), you can follow [this copy/paste](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-III:-Differential-expression-analysis) instructions or [these more open](https://github.com/bcfgothenburg/HT18/wiki/R-RNAseq-III-:Install-and-load-packages) instructions. Do this as an _OPTIONAL task at the end of the session._**

Now let's explore paired data and time series analysis.

***
### Next: [RNAseq V: Paired DE analysis](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-V:-Paired-DE-analysis)
### Previous: [RNAseq III: Alignment QC](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-III:-Alignment-QC)
***

_Developed by Sanna Abrahamsson, 2018._
