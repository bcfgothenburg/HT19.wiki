_Course: HT19 Unix with applications to next generation sequencing data (SC00025)_
***
**In this exercise, we are going to inspect some NGS raw data to determine if the data is of good quality**

***
![Example of FastQC output](https://github.com/bcfgothenburg/HT17/blob/master/qc.PNG)
***

Copy ``Fly_R1.fastq.gz`` and ``Fly_R2.fastq.gz`` from ``/home/marcela/unix/files``

Have a look at the files.

As a quick reminder, fastq files look like this (a more thorough description [here](https://en.wikipedia.org/wiki/FASTQ_format)).

        @ERR030882.1 HWI-BRUNOP16X_0001:3:1:3055:1085#0/1
        NNTCAAGTTTCCGTTTTAAACACCTCTTCCTGTGTGGCTCGCTTGTTTTC
        +
        ##(('(((''1,-.-33348FFFFFFFFFF,8/1/77777FFFFFFFF<<

>**Q1. How many sequences are there in Read1 and Read2?**

Let's look at the quality. 

Remember that the fourth row indicates the quality of the sequence read.
``#`` indicates a low nucleotide quality (=2).

>**Q2. How many sequences are there where all the nucleotides in a read are ``#``? In other words, how many sequences we will be discarding because we can not trust that sequence due to its really low quality?**

If we say that sequences with more than 20 consecutive ``#``'s are bad quality reads,

>**Q3. Which is the percentage of bad quality reads, for Read1 and Read2?**

To inspect the overall quality of the sequences,
we will use [FastQC]( http://www.bioinformatics.babraham.ac.uk/projects/fastqc/), which is already installed in the server. To know how to use the tool run:

```
fastqc -h 
```

Once you have run the program, open the ``html`` reports and have a quick look:

```
firefox name_of_the_file.html &
```

Now filter the sequences with ``fastq_quality_filter``, a program from the
[FASTX-Toolkit](http://hannonlab.cshl.edu/fastx_toolkit/commandline.html). Again, use  ``fastq_quality_filter -h`` to known how to run the tool. Use the following settings:

```
  * Minimum quality score to keep: 30
  * Minimum percent of bases that must have 30 qualtiy: 80
  * -Q 33
```

>**Q4. How many reads do you have now?**

Run ``fastQC`` on the filtered files and compare their quality to the quality of the raw files.

>**Q5. What do you think about the quality of the data?**

***
### Next: [Unix V: Comparing two quantification methods](https://github.com/bcfgothenburg/HT19/wiki/Unix-V:-Comparing-two-quantification-methods) 
### Previous: [Unix III: Warm up exercises](https://github.com/bcfgothenburg/HT19/wiki/Unix-III:-Warm-up-exercises) 

***

_Developed by Marcela Dávila, 2018._