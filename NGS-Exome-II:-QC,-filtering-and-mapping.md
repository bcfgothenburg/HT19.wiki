### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

Due to limit in time, we will be working with chr11. The control sample has already been analyzed from top to toe, 
while the patient sample was only mapped as shown below. You will be in charge of running the last steps of the analysis for the 
patient sample. 

The data was trimmed using ``trim_galore`` **(DON'T RUN!)**:

```
time $TRIMGALORE_HOME/trim_galore -q 20 --phred33 --fastqc --gzip --length 20 \
--paired Fastq/AS_2.chr11.R1.fastq.gz Fastq/AS_2.chr11.R2.fastq.gz  
```

>Q. How does the quality look like, before and after trimming? How many reads were trimmed for both the control and the patient sample? Have a look under the ``FastQC`` folder for the raw fastq files, and under the ``TrimGalore`` for the filtered fastq files.

Then, the trimmed data was mapped towards ``$chr11_ref`` using ``bwa-mem2`` **(DON'T RUN!)**:

```
time $BWAMEME2_HOME/bwa_mem2 $chr11_ref \
TrimGalore/AS_2.chr11.R1_val_1.fq.gz TrimGalore/AS_2.chr11.R2_val_2.fq.gz | \
$SAMTOOLS_HOME/samtools view -Sb -o Alignment/AS_2.bwa.bam - &
```
Metadata was added with ``picard`` and then sorted and indexed with ``samtools`` **(DON'T RUN!)**.

```
time $SAMTOOLS_HOME/samtools sort -o Alignment/AS_2.bwa.sort.bam Alignment/AS_2.bwa.bam 

time java -jar $PICARD_HOME/picard.jar AddOrReplaceReadGroups \
   I=Alignment/AS_2.bwa.sort.bam \
   O=Alignment/AS_2.bwa.sort.fix.bam \
   SO=coordinate \
   RGID=AS_2 \
   RGLB=AS_2 \
   RGPL=Illumina \
   RGPU=AS_2 \
   RGSM=AS_2 & 

$SAMTOOLS_HOME/samtools index Alignment/AS_2.bwa.sort.fix.bam
```
>Q. What is the mapping rate in the sample? Is it really sequencing data from chr11?. Use ``$SAMTOOLS_HOME/samtools`` or ``$PICARD_HOME/picard.jar`` 



***
### Next: [Exome III: Alignment processing and variant discovery](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-III:-Alignment-processing-and-variant-discovery)

### Previous: [Exome I: Intro](https://github.com/bcfgothenburg/HT19/wiki/NGS-Exome-I:-Intro)

***

_Developed by Marcela Dávila, 2017._