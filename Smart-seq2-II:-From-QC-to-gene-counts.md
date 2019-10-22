### Course: HT19 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

For this section you will be interpreting the results from a series of processes. Most of the tools mentioned here, run in a Unix environment and you will not be running them, however we are providing you with the code to process one sample as an example. If you want to know more on how to run these tools, you can have look [here](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-II:-QC-and-data-preprocessing). 

## Sequencing QC

A first step in any sequencing project is to check the quality of the sequencing data. 

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines), creating an HTML 
report per sample. To gather all the statistics from all the samples, we use [MultiQC](http://multiqc.info/), a tool that summarizes different types of analysis into a single report:

```
fastqc -o . G1_34.1.fastq
fastqc -o . G1_34.2.fastq
...
multiqc -i raw -n raw_multiqc .
```

Open the ``raw_multiqc.html`` report in a web browser and answer the following:

>Q1. Why are there 2 files from the same sample, for instance: S_99.1 and S_99.2? 

>Q2. Which sample has the higher amount of reads?

>Q3. Are there any samples labeled as "Failed" under the "Sequence Quality Histograms"? Would you keep those samples for further analysis?

>Q4. Why do all the samples "Failed" the "Per Base Sequence Content"? 

>Q5. Why do most of the samplers are labeled as "Warning" under the "Sequence Duplication Levels"?

>Q6. What does having "Adapter Content" mean?

## Filtering/trimming

The next step is to filter/trim our data based on its quality. There are different tools for doing this such as [FastX](http://hannonlab.cshl.edu/fastx_toolkit/), [Trim Galore!](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) and [PRINSEQ](http://prinseq.sourceforge.net/) among others. For this example, we used ``PRINSEQ``:

```
prinseq_lite -fastq G1_34.1.fastq -fastq2 G1_34.2.fastq \
     -min_len 20 \
     -min_qual_mean 20 \
     -ns_max_p 10 \
     -trim_qual_right 2 \
     -out_bad null \
     -out_good G1_34 
```
>Q7. Explain how we are filtering the data, according to the expression above

## Mapping

Once you have a really nice dataset, it is time to map our reads to the reference genome. When using ERCC controls, it is common to add all these sequences to the reference genome, so we can identify these reads and use them for normalization. 

There are different mappers for RNAseq data, the most common are: [Tophat](http://ccb.jhu.edu/software/tophat/index.shtml), [STAR](https://github.com/alexdobin/STAR) and [HISAT](https://ccb.jhu.edu/software/hisat2/index.shtml). For our example, ``STAR`` was used for the mapping and we used ``MultiQC`` again to compile the results:

```
STAR --genomeDir GRCh38.90_ECCR/StarIndex_2.5.2b \
     --readFilesIn G1_34.1.fastq G1_34.2.fastq \
     --outSAMtype BAM SortedByCoordinate \
     --outFileNamePrefix G1_34_ \
     --runThreadN 16  

multiqc -i alignment -n alignment_multiqc .
```

Open the ``alignment_multiqc.html`` report and answer the following:

>Q8. What is the range of "% Aligned" reads among your samples?

>Q9. What percentage of "Unmapped" reads do you have among your samples (approx)?  

## Feature counts

Now that we have our reads mapped to the reference genome, we need to count the amount of reads per gene. For that you can use [HTseq](http://htseq.readthedocs.io/en/master/count.html) or [featureCounts](http://bioinf.wehi.edu.au/featureCounts/), among others. These tools take a ``GTF`` file (a gene description text file) and counts the amount of reads on those regions. Here we used ``HTSeq`` and generated the ``all.counts`` file with a costume script:

```
htseq-count -f bam -r pos -s no -m union G1_34_Aligned.sortedByCoord.out.bam Homo_sapiens.GRCh38.90.ERCC.gtf
mergeCountsRNA.pl > all.counts
```
Open the ``all.counts`` file and inspect its content.

>Q10. What are the columns and rows? 

>Q11. How many samples(cells) we have? 

>Q12. How many genes and ERCC controls are quantified?



***
### Next: [Smart-seq2-III: Setting up R](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-III:-Setting-up-R)

### Previous: [Smart-seq2-I: Intro](https://github.com/bcfgothenburg/HT19/wiki/Smart-seq2-I:-Intro)
***
_Created by Marcela Dávila_