### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Gene counts

The next step is to count the amount of reads aligned towards the genes in the reference genome so we can assess gene expression. 
There are multiple tools to extract the gene counts, here we will be using [featureCounts](http://subread.sourceforge.net/), one program from the ``Subread`` package which comprises a suite of software programs for processing next-gen sequencing read data.

Run ``$SUBREADFC_HOME/featureCounts`` on your ``bam`` files. Use ``Homo_sapiens.GRCh37.75_chr21.gtf`` as the reference ``gtf`` file, which contains the feature (exon/genes) coordinates in the reference genome. Save the results in your ``Counts`` directory and go to that location.

Familiarize yourself with the ``*.count`` output files and answer the following:

>Q8. How many genes have no expression at all, in each sample?. Try to use a _for loop_ 
 
>Q9. If you inspect the 5 top genes (those with the most amount of reads) are they the same across all samples? 

Now, let's normalize our counts. There are different methods to normalize our counts: PKM, RPFK, FPKM and TPM. [This](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) is a nice blog that discusses their calculation, pro and cons. Here we will use ``TPMs``. 

Run ``/home/teacher5/rnaseq/tpm.pl`` on each sample. And answer questions ``Q8`` and ``Q9`` with the newly created files.

>Q10. Are the same top genes in the raw counts and in the normalized ones? Why/Why not?


``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix of the raw counts as input, meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. 

Create such matrix. Hint: you can use a combination of ``paste`` and ``cut`` can help you to merge data files horizontally and select the corresponding columns. Before you start, you need to know that the gene tables are in the same order and contains the same amount of data.

>Q11. What are the dimensions of your matrix? 


**NOTE: If you want to perform the analysis of this dataset (using a simple design: control vs disease, for instance), you can follow [this copy/paste](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-III:-Differential-expression-analysis) instructions or [these more open](https://github.com/bcfgothenburg/HT18/wiki/R-RNAseq-III-:Install-and-load-packages) instructions. Do this as an _OPTIONAL task at the end of the session._**

Now let's explore paired data and time series analysis.

***
### Next: [RNAseq V: Paired DE analysis](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-V:-Paired-DE-analysis)
### Previous: [RNAseq III: Alignment QC](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-III:-Alignment-QC)
***

_Developed by Sanna Abrahamsson, 2018._
