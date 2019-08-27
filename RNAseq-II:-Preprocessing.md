### Course: HT19 Analysis-of-next-generation-sequencing-data (SC00024)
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

# RNAseq data Pre-pocessing 

As you have already performed the quality filtering and alignment steps we are taking on the analysis from the alignment files. But first,

>Q1. What are the typical steps you perform to obtain the alignment file? 

Create an ``RNAseq`` folder in your home directory. Within it create the folders ``db``, ``Alignment`` and ``Counts``.

Create links to:

1. Alignment files and their corresponding indexes from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq/Alignment`` to your ``Alignment`` directory
2. Database files from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq/db`` to your ``db`` directory
3. Count files from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq/Counts`` to your ``Counts`` directory

## Alignment QC with samtools

[samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statisics. Create ``flagstat`` files and ``idxstat`` files for all samples. Remember that we can use a loop to run a command on multiple samples. See below how you can do it for the ``flagstat`` command. Try this for the ``idxstat`` command as well. 

```
for i in  *sortedByCoord.out.bam; do samtools flagstat $i > ${i%.bam}.flagstat; done
```
Merge the reports using ``multiqc``. Have a look at the multiqc output.

>Q2. Which sample has the largest amount of total reads? How many reads? 

The header of the alignment file contains information of present chromosomes but also how the command line for the sample was run. This can be handy if you don't know how the alignment was created. Use ``samtools view`` with the ``-H`` flag to display the header. 

>Q3. Which aligner was used to map the reads? 

## Alignment QC using RseqC 

[RSeQC](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script ``infer_experiment.py`` from RSeQC is really handy when you want information about what kind of library protocol has been used (paired end, single end, stranded, non stranded). 

Run the script ``infer_experiment.py`` on one of the alignments. Use the ``hg19_RefSeq.bed`` as reference gene model. 

>Q4. What RNA-seq experiment design did you infer? 

Sometimes you can have problems with the RNA being fragmented (e.g degraded). You can detect this by having more coverage over the RNA at one end compared to the other. You can display this using ``geneBody_coverage.py``. The fragmentation analysis is really slow so to save time this has been already run. Copy the ``geneBodyCoverage.curves.pdf`` plot from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq`` 

>Q5. Do you think we have a problem with fragmentation? 

## Working with the bam file

We can also use [samtools](http://www.htslib.org/doc/samtools.html) to inspect and filter alignment files. So let's try it.

### Extracting reads

Use ``samtools view`` with the flag for filter ``-f`` to extract all the unmapped reads from the ``Ctrl1Aligned.sortedByCoord.out.bam`` and save to a new file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to find the correct value to ``-f``. The flag values are found in the second column in the alignment file and contains the properties of the different reads (mapped, unmapped, first in pair, mapping strain etc).  

Extract all mapped read from chr5 and save it as ``Ctrl1Aligned_chr5.sortedByCoord.out.bam``. Don't forget to create the corresponding index file.

>Q6. How many unmapped reads did you have? How many reads are mapped to chr5? 

### Investigating unmapped reads

From the unmapped file extract the sequence from the read ``ERR1523942.2270759``

>Q7. Why didn't this sequence mapped to our reference genome? Hint: Use [blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome) to identify the origin of this sequence. Select the ``nr`` database. 

### Understanding CIGAR string

Let's have a look at the CIGAR string, which contains information about how the read mapped. For instance, an ``M`` means a match while an ``N`` means that there has been a (large) skip in the alignment compared to the reference. The ``N`` is quite common in RNA-seq.

Extract the reads that match the ``ERR1523942.7025689`` identifier from ``Ctrl1Aligned_chr5.sortedByCoord.out.bam``. Have [this](https://broadinstitute.github.io/picard/explain-flags.html) page in mind.

Have a look at the CIGAR string (column 6). 

>Q8. Explain the CIGAR string

Now have a look at the reads that match the ``ERR1523942.19663997`` identifier. 

Here you can find an ``S``, which stands for soft clipping. Soft clipping happens when the first part of the read is clipped away while the second part of the read maps perfectly. This might be due to many things: there might be a drop in the sequencing quality or a problem in the alignment. However this might also be a clue about possible fusions (one part of the gene being inserted somewhere else in the genome). Have this in mind when we are going to the following section about IGV. 

## Visualization with IGV 

Load ``Ctrl1Aligned_chr5.sortedByCoord.out.bam`` into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alignment file and the indexed file in the same folder.

>Q9. Is the alignment stranded or not? Does it agree with what you found using the ``infer_experiment.py`` script? 

Zoom in so you can see the ``ERR1523942.7025689``

>Q10. To which region does the ``N`` of the CIGAR string corresponds to? Would you have a higher/lower proportion of ``Ns`` in your alignments if you would've mapped towards the transcriptome instead of the entire reference genome?

Now let's have a look a the soft clipped reads. Go to ``View -> Preferences -> Alignments -> Show soft-clipped bases`` if it is not already enabled. 

Zoom in to ``ERR1523942.19663997``.

>Q11.  What is the nucleotide sequence that has been soft-clipped? 

## Gene counts

The next step is to count the amount of reads aligned towards the genes in the reference genome. To save time we only focus on chromosome 21. 

Extract all the reads that maps towards **chromsome 21** for one sample and save them in SAM format. 

There are multiple tools to extract the gene counts, here we are focusing on [HTseq](https://htseq.readthedocs.io/en/release_0.10.0/). 

Run ``htseq-count`` on your sam file. Use ``Homo_sapiens.GRCh37.75_chr21.gtf`` as the reference gtf file, which contains the feature (exon/genes) coordinates in the reference genome.  

_Obs! Please ignore the warnings from htseq that tells you about missing pairs. This is because you only extracted reads towards chromosome 21. The missing pairs are mapping towards other chromosomes_

>Q12. How many genes do you have in the count file that have no expression? 
 
>Q13. Which gene has the highest amount of count? 

Have a look at end of the count file. Here we have statistics about the alignment and how many reads that were mapped towards annotated features. After assessing these statistics, always remove them before the differential expression (DE) analysis so these numbers won't affect the following steps. 

``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix as input meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. Go to the count folder and create such matrix. Hint: you can use ``paste``, which helps you to merge data files horizontally. Before using ``paste`` you need to know that the gene tables are in the same order and contains the same amount of data.

>Q14. What are the dimensions of your matrix? 


The next step is to analyze the data in DEseq2. For this analysis we will be using two other datasets, so we can explore paired data and time series analysis.


***
### Next: [RNAseq III: Differential expression analysis](https://github.com/bcfgothenburg/HT19/wiki/RNAseq-III:-Differential-expression-analysis)

### Previous: [RNAseq I: Introduction](https://github.com/bcfgothenburg/HT19/wiki/RNAseq-I:-Intro)
***
_Created by Sanna Abrahamsson, 2017._

