### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

Remember that depending on the type of data, there will be a better suited mapper. For instance, for DNA sequencing, **bowtie2** and **bwa** are two of the most used short read aligners. While bowtie2 is faster, bwa is more sensitive.

Copy ``chr21_dna_R1.fastq.gz``, ``chr21_dna_R2.fastq.gz``, ``chr21_rna_R1.fastq.gz``, ``chr21_rna_R2.fastq.gz`` to your ``Fastq`` directoy, from  ``/home/teacher3/Fastq``, if you don't have them already.

Create a directory called ``Mappers`` and  save all the results of this practical there.

We could use the human genome as our reference, but since we are only working with chr21, let's just use this chromosome. This way we can practice generating the needed files for the different tools. 

Create a directory called ``db`` (if you don't already have it) and  copy the nucleotide sequence ``chr21.fasta``  and its annotation ``genes.chr21.gtf``, from  ``/home/teacher3/db``. 

_Note: Add the ``time`` command at the beginning of your cmds, to track the time each process takes._

Let's start by looking at the DNA data.

## [BWA](http://bio-bwa.sourceforge.net/)

This is a software package for mapping low-divergent sequences against a large reference genome. BWA-MEM, one of the three algorithms, is generally recommended for its higher speed and accuracy.

The first step is to create the index for our reference. This has to be done only once for each new reference genome and sometimes it is just a matter of downloading it from iGenomes, for example. 

Run ``$BWAMEM2_HOME/bwa_mem2 index`` to create the index of our reference:``chr21.fasta``

Then use ``$BWAMEM2_HOME/$bwa_mem2 mem`` to do the mapping, using the flags you consider important. 

You will get a BAM file as an output. Once you have the BAM file we need to sort it and index it. To do these manipulations we can use [``samtools``](http://samtools.sourceforge.net/). To have an overview of the different tools you can use, type:

```
$SAMTOOLS_HOME/samtools 
```

Run the commands to ``sort`` and ``index`` an alignment and generate some statistics using ``flagstat`` and ``idxstats``. Save the output files so you can come back to them later.

## [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)

This is an ultrafast and memory-efficient tool for aligning sequencing reads to long reference sequences. It keeps its memory footprint small and supports gapped, local, and paired-end alignment modes. 

Create the index for our reference by using ``$BOWTIE2_HOME/bowtie2-build``

Then run ``$BOWTIE2_HOME/bowtie2`` to map the reads.

Use ``$SAMTOOLS_HOME/samtools`` again to ``sort`` and ``index`` your alignment. Generate ``flagstat`` and ``idxstats`` statistics.

>Q. What are your conclusions when comparing these 2 algorithms? 

Now let's map the RNA data.

## [Tophat](http://ccb.jhu.edu/software/tophat/index.shtml)

This is a fast splice junction mapper for RNA-Seq reads, that uses Bowtie as a read aligner, then analyzes the mapping results to identify splice junctions between exons. 

Here we don't need to create the genome index, since it uses Bowtie2, and we have already created it. So go ahead and run ``$TOPHAT2_HOME/tophat2`` using the GTF file with known transcripts: ``genes.chr21.gtf`` . Have a look at the newly created files.

Let's use the [``picard tools``](http://broadinstitute.github.io/picard/) for sorting and indexing (``SortSam`` and ``BuildBamIndex``) the alignment file. But before, there is an extra step when using ``picard``, and that is to add some metadata to the alignment (``AddOrReplaceReadGroups``). Nowadays more tools are requiring this annotation to assure correct merging, processing and splitting of the data. So it is a good practice to have your data correctly annotated.

To run ``picard``:

```
java -jar $PICARD_HOME/picard.jar program_name
```
To see the list of subprograms, run without the ``program_name``.

Now that you have an annotated BAM file that has been sorted and indexed, use ``CollectAlignmentSummaryMetrics`` and ``BamIndexStats`` to collect some metrics.


## [STAR](https://github.com/alexdobin/STAR)
 
This tool uses a novel strategy for spliced alignments that detects novel splice junctions, thus it makes it more accurate. It is faster than other algorithms but it requires more RAM.

Generate the index files with the following cmd line (change the paths to your files accordingly):

```
mkdir Star
$STAR_HOME/STAR --runMode genomeGenerate --genomeDir Star --genomeFastaFiles chr21.fasta --sjdbGTFfile genes.chr21.gtf --sjdbOverhang 124
```

Run the mapping using the GTF file with annotations. Several files will be created, the alignment metrics are stored in ``Log.final.out``. Besides, there are several flags within ``STAR`` that can help with the post processing of the alignment file (sort and index) on the fly. But you can also use ``picard`` for that, so you choose.

Collect some metrics using ``picard tools``. 

Remember that you can use ``$MULTIQC_HOME/multiqc`` if you want to compile all the results.

>Q. What are your conclusions when comparing these 2 algorithms? 

>Q. Are the metrics from the samtools and picard similar? 

>Q. What are some differences between DNA and RNA mappers




***
### Next: [Mapping III: Visualization](https://github.com/bcfgothenburg/HT19/wiki/NGS-Mapping-III:-Visualization)
### Previous: [Mapping I: Intro](https://github.com/bcfgothenburg/HT19/wiki/NGs-Mapping-I:-Intro)
***
_Developed by Marcela Dávila, 2017._