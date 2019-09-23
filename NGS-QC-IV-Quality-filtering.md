### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

Once we know how the quality of our samples is, we have an idea of what kind of filtering or trimming we need to do.
For this exercise, we will be using data from the ``AS_2`` sample (exome data). To make things faster we will focus only on chr21.

Copy ``chr21_dna_R1.fastq.gz`` and ``chr21_dna_R2.fastq`` from ``/home/teacher3/Fastq`` to your ``Fastq`` directory

There are several protocols to follow in order to leave only good quality reads. And it is recommended to perform this step even when the data looks fine. Again, there are different tools to do this, some are specific for certain types of data and some others are quite general. 

Let's run some of them trying to use the same options (whenever possible).

Fill in the [table](https://docs.google.com/spreadsheets/d/14fhvwTuoLlJ3kkyyTQUgOBhed9Ugzh8COOuXxisKGu8/edit#gid=0) so you can make a comparison of methods. And don't forget to create ``FastQC`` plots, to evaluate if the filtering had an impact on the quality of the sample.

## [FastX](http://hannonlab.cshl.edu/fastx_toolkit/) 

This a collection of command line tools that preprocess FASTA/FASTQ files. We can generate graphs, remove adapters, trim based on quality, etc. 

Create a directory called ``Filter_fastx`` and save the results from this section there. 
Make use of: ``$FASTX_HOME/fastx_clipper``, ``$FASTX_HOME/fastq_quality_filter`` and ``$FASTX_HOME/fastq_quality_trimmer`` to trim your data. You can use ``AGATCGGAAGAGC`` as an adapter sequence.

Have a look a the files created.


## [Trim Galore!](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)

This is a wrapper for quality and adapter trimming, and makes use of ``cutadapt`` and ``fastqc`` on the fly.

Create a directory called ``Filter_galore`` and save the results from this section there.
Run $TRIMGALORE_HOME/trim_galore with the following flags: ``--fastqc`` flag so you get the FastQC plots and ``--path_to_cutadapt`` which specifies the path to our ``cutadapt`` installation (defined in the ``.bashrc`` as ``$CUTADAPT_HOME``).

Have a look a the files created.

## [PRINSEQ](http://prinseq.sourceforge.net/)

This is a tool that generates summary statistics of sequence and quality data and is used to filter, reformat and trim next-generation sequence data. 

Create a directory called ``Filter_prinseq`` and save the results from this section there. 
Run ``$PRINSEQ_HOME/prinseq_lite``. 

Have a look a the files created.

>Q. Was there any improvement in the quality of the reads? Which tool do you think performed better? Remember that you can use ``$MULTIQC_HOME/multiqc`` if you want to compile all the results.

***
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
### Previous: [QC III: Library composition](https://github.com/bcfgothenburg/HT19/wiki/NGS-QC-III:-Library-composition)
***

_Created by Marcela Dávila, 2017._