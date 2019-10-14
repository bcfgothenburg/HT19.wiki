### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

## Investigating the BAM file

We can also use [samtools](http://www.htslib.org/doc/samtools.html) to inspect and filter alignment files. So let's try it.

### Extracting reads

Use ``samtools view`` with the flag for filter ``-f`` to extract all the unmapped reads from the ``SRS308866_Aligned.sortedByCoord.out.bam`` in /home/teacher5 and save to a new file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to find the correct value to ``-f``. The flag values are found in the second column in the alignment file and contains the properties of the different reads (mapped, unmapped, first in pair, mapping strain etc).  

Extract all mapped read from chr5 and save it as ``SRS308866_chr5_Aligned.sortedByCoord.out.bam``. Don't forget to create the corresponding index file.

>Q1. How many unmapped reads did you have? How many reads are mapped to chr5? 

### Investigating unmapped reads

From the unmapped file extract the sequence from the read ``ERR1523942.2270759``

>Q2. Why didn't this sequence mapped to our reference genome? Hint: Use blastn to identify the origin of this sequence. Full blastn database is found here ``/home/teacher5/db_nt_2019/nt``. You need to save the unmapped read as a fasta file and input it as a query in the search. Read more about blastn by typing ``blastn -h`` in the terminal.  

### Understanding CIGAR string

Let's have a look at the CIGAR string, which contains information about how the read mapped. For instance, an ``M`` means a match while an ``N`` means that there has been a (large) skip in the alignment compared to the reference. The ``N`` is quite common in RNA-seq.

Extract the reads that match the ``ERR1523942.7025689`` identifier from ``Ctrl1Aligned_chr5.sortedByCoord.out.bam``. Have [this](https://broadinstitute.github.io/picard/explain-flags.html) page in mind.

Have a look at the CIGAR string (column 6). 

>Q3. Explain the CIGAR string

Now have a look at the reads that match the ``ERR1523942.19663997`` identifier. 

Here you can find an ``S``, which stands for soft clipping. Soft clipping happens when the first part of the read is clipped away while the second part of the read maps perfectly. This might be due to many things: there might be a drop in the sequencing quality or a problem in the alignment. However this might also be a clue about possible fusions (one part of the gene being inserted somewhere else in the genome). Have this in mind when we are going to the following section about IGV. 

## Visualization with IGV 

Load ``Ctrl1Aligned_chr5.sortedByCoord.out.bam`` into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alignment file and the indexed file in the same folder.

>Q4. Is the alignment stranded or not? Does it agree with what you found using the ``infer_experiment.py`` script? 

Zoom in so you can see the ``ERR1523942.7025689``

>Q5. To which region does the ``N`` of the CIGAR string corresponds to? Would you have a higher/lower proportion of ``Ns`` in your alignments if you would've mapped towards the transcriptome instead of the entire reference genome?

Now let's have a look a the soft clipped reads. Go to ``View -> Preferences -> Alignments -> Show soft-clipped bases`` if it is not already enabled. 

Zoom in to ``ERR1523942.19663997``.

>Q6.  What is the nucleotide sequence that has been soft-clipped? 

***
### Previous: [RNAseq VI: Time course DE analysis](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-VI:-Time-course-DE-analysis)
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson, 2018._



