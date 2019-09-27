### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

As you have already performed the quality filtering and alignment steps in previous exercises, we are taking on the analysis from the alignment files. So, just to refresh our minds:

>Q1. What are the typical steps you perform to obtain the alignment file? 

_Note: Due to time limit, we will be working with a subset of the data, that corresponds to ``chr21``. <br>Besides, we will be practicing using the **for loop** to automate tasks since we are dealing with 12 samples and it would be a lot of typing if you do one sample at the time!_


Create an ``RNAseq`` folder in your home directory. Within it create the folders ``db``, ``Alignment`` and ``Counts``.

Create links to:

1. Alignment files from ``/home/teacher5/rnaseq/Alignment`` to your ``Alignment`` directory. You can use a _**for loop**_ for this:

```
for i in /home/teacher5/rnaseq/Alignment/*; do ln -s $i Alignment/; done
```
2. Database files from ``/home/teacher5/rnaseq/db`` to your ``db`` directory. You can also use a _**for loop**_ if you want, follow the example above.



## Alignment QC with samtools

[samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statistics. 

Go into your ``Alignment`` directory. 
Create ``index`` files, ``flagstat`` files and ``idxstat`` files for each sample. Remember that we can use a _**loop**_ to run a command on multiple samples. See below how you can do it for the ``flagstat`` command and try loop the ``index`` and the ``idxstat`` commands as well. 

```
for i in  *.bam; do $SAMTOOLS_HOME/samtools flagstat $i > ${i%.bam}.flagstat; done
```
Run also ``$FASTQC_HOME/fastqc`` on each sample. 

When all these statistic reports are generated, merge them using ``$MULTIQC_HOME/multiqc``. Have a look at the multiqc output.

>Q2. Which sample has the largest amount of total reads? How many reads? 

>Q3. What is the overall sequencing quality? 

The header of the alignment file contains information of used chromosomes, as well as command lines used to generate the ``BAM`` file among others. This can be handy if you don't know how the alignment was created. Use ``$SAMTOOLS_HOME/samtools view`` with the ``-H`` flag to display the header. 

>Q4. Which aligner was used to map the reads? 

## Alignment QC using RSeQC 

[RSeQC](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script ``infer_experiment.py`` from ``RSeQC`` is really handy when you want information about what kind of library protocol has been used (paired end, single end, stranded, non stranded). 

Before you run the script ``$SUBREAD_HOME/infer_experiment.py`` on your alignments, prepare the reference gene model file (-r). ``hg38_RefSeq.bed`` has the annotation for all genes, but since we are just focusing on ``chr21``, it will be quicker to have a subset of the ``bed`` file. Create a new file with only genes belonging to ``chr21``, call it ``hg38_RefSeq_chr21.bed`` and use it as reference gene model. Run the script using a _for loop_ to automate your analysis.

>Q5. What RNA-seq experiment design did you infer?. You can check the documentation if you need help to interpret the results

Sometimes you can have problems with the RNA being fragmented (e.g degraded). You can detect this by having more coverage over the one end of the gene compared to the other. You can visualize this by using ``$SUBREAD_HOME/geneBody_coverage.py``. The fragmentation analysis is really slow (it will take around 30 mins to complete on our small dataset). To save time run the script in the background and return to have a look when it is done. 

_Note: To run in the background use the ``&`` at the end of you command, for instance if you would like to ``sort`` a ``bam`` file in the background_:

```
samtools sort my_sample.bam &
```
>Q6. Do you think we have a problem with fragmentation? Have a look at the ``curves.pdf`` plot

Another useful metric is to know where the reads have mapped. Since RNAseq data targets mRNA, we do not expect to have a lot of sequencing data in introns for instance. Use ``$SUBREAD_HOME/read_distribution.py`` on your ``bam`` files.

>Q7. Which feature has the most reads, does that correlate with the type of sequencing we have?



**_OPTIONAL: If you want to investigate further your BAM file, go for this [OPTIONAL](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-VII:-Optional) exercise at the end of the session_**

***
### Next: [RNAseq IV: Gene quantification](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-IV:-Gene-quantification)
### Previous: [RNAseq I: Intro](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-I:-Intro)
https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-I:-Intro***

_Developed by Sanna Abrahamsson, 2018._

