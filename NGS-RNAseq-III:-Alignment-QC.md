### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Alignment QC with samtools

[samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statistics. Create ``flagstat`` files and ``idxstat`` files for all samples. Remember that we can use a loop to run a command on multiple samples. See below how you can do it for the ``flagstat`` command. Try this for the ``idxstat`` command as well. 

```
for i in  *sortedByCoord.out.bam; do samtools flagstat $i > ${i%.bam}.flagstat; done
```
Merge the reports using ``multiqc``. Have a look at the multiqc output.

>Q2. Which sample has the largest amount of total reads? How many reads? 

The header of the alignment file contains information of present chromosomes but also how the command line for the sample was run. This can be handy if you don't know how the alignment was created. Use ``samtools view`` with the ``-H`` flag to display the header. 

>Q3. Which aligner was used to map the reads? 

## Alignment QC using RSeQC 

[RSeQC](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script ``infer_experiment.py`` from RSeQC is really handy when you want information about what kind of library protocol has been used (paired end, single end, stranded, non stranded). 

Run the script ``infer_experiment.py`` on one of the alignments. Use the ``hg19_RefSeq.bed`` as reference gene model. 

>Q4. What RNA-seq experiment design did you infer? 

Sometimes you can have problems with the RNA being fragmented (e.g degraded). You can detect this by having more coverage over the RNA at one end compared to the other. You can display this using ``geneBody_coverage.py``. The fragmentation analysis is really slow so to save time this has been already run. Copy the ``geneBodyCoverage.curves.pdf`` plot from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq`` 

>Q5. Do you think we have a problem with fragmentation? 

**_OPTIONAL: If you want to investigate further your BAM file, go for this [OPTIONAL](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-VII:-Optional) exercise at the end of the session_**

***
### Next: [RNAseq IV: Gene quantification](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-IV:-Gene-quantification)
### Previous: [RNAseq II: Gene counts data](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-II:-Gene-counts-data)
***

_Developed by Sanna Abrahamsson, 2018._

