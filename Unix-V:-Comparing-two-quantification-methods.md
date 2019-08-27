_Course: HT18 Unix with applications to next generation sequencing data (SC00025)_

***

**Here we will compare two ways of generating expression gene levels from RNAseq data. For this exercise you need to know that the sequencing was _paired-end_ and _directional_. The organism is _Drosophila melanogaster_, the fruit fly.**

***
![Alignment ](https://github.com/bcfgothenburg/HT17/blob/master/Alignment.PNG)
***

First, we need to map our reads (``Fly_R1.fastq.gz`` and ``Fly_R2.fastq.gz``) to the fly genome. **No need to copy them since we won't be actually running the following command line.**

[Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) is one of many mappers that can be used to align sequencing reads to long reference sequences. If you type ``bowtie2`` you will get a pretty big list of different parameters!. 

>**Q1. What would be a minimum command line to run bowtie2 using ``Fly_R1.fastq.gz`` and ``Fly_R2.fastq.gz`` as input read files? You can use ``Bowtie2Index/genome`` as the Index filename prefix**

### Please don't run! Since it can take a long time! 

Instead, copy the alignment file ``Fly.sam.gz`` from ``/home/marcela/unix/files/``. If you don't have it already.

The ``SAM`` format harbors information on where and how each read is mapped in relation to the genome. [Here](https://genome.sph.umich.edu/wiki/SAM) is more complete explanation of the SAM format. Have look at it!

>**Q2. How many reads are mapped to the chromosome `3R`?**

The next step is to compress this data type into a BAM file, the binary format of SAM. For that we will be using [samtools](http://www.htslib.org/doc/samtools.html), a set of tools to manipulate alignments:

```
samtools view -Sb --threads 8 Fly.sam | samtools sort -o Fly.sort.bam - --threads 8
```

>**Q3. What does this cmd line mean?**

Now we need to count how many reads lie within each gene, so we can quantify their expression level. There are of course, several ways/algorithms that count the number of reads mapped to a specific gene. In this exercise we compare two different counting approaches: ``A`` and ``B`` (How these algorithms work is out of the scope of this course, but ask if you want to know more!).

Would the different algorithms give similar results? Let's look at the top 50 most expressed genes.

Copy the output files from the two approaches: ``Fly_A.counts`` and ``Fly_B.counts`` from ``/home/marcela/unix/files/``, if you don't have them already. You will see they are in different formats. The last column in both files are the counts. 

``Fly_A.counts``:

```
128up           1300
14-3-3epsilon   69038
Buffy           2
Burs            0
C15             0
C1GalTA         558
```

``Fly_B.counts``:

```
chr2L   8387891    8388804 + CG13384      24
chr2L   16776850  16777439 + Mhc          25
chr2L   3145528    3145848 - CG12400       7
chr2L   6291245    6291684 + Ddr           0
chr2L   9436929    9437227 + RpS28-like    0
chr2L   10485538  10485790 - CG7456      102
```

One way to compare the lists is to have them in the same format. Reformat ``Fly_B.counts`` so you have it in the same format as ``Fly_A.counts``.

Select the top 50 most expressed genes for each approach.

>**Q4. How many highly covered genes are shared by the two methods? Hint: use ``comm``**


 
***
### Next: [Unix VI: Disease causing mutations](https://github.com/bcfgothenburg/HT19/wiki/Unix-VI:-Disease-causing-mutations) 
### Previous: [Unix IV: NGS data quality](https://github.com/bcfgothenburg/HT19/wiki/Unix-IV:-NGS-data-quality) 




***

_Developed by Marcela Dávila, 2018._