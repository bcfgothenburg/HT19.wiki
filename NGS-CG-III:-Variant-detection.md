### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

``MuTect2`` is a somatic SNP and indel caller that combines the somatic genotyping engine of the original [``MuTect``](https://www.nature.com/articles/nbt.2514) with the assembly-based machinery of ``HaplotypeCaller``. To get help and learn about input options, type:

```
java -jar $GATK_HOME/GenomeAnalysisTK.jar -T MuTect2 --help
```

You should run ``MuTect2`` with the following options, and use ``nohup`` to run it in the background:

```
nohup java -jar $GATK_HOME/GenomeAnalysisTK.jar \
   -T MuTect2 \
   -R $bundle/human_g1k_v37.fasta \
   -I:tumor sampleid.tumor.RG.realignedtogether.bam \
   -I:normal sampleid.normal.RG.realignedtogether.bam \
   --dbsnp $bundle/dbsnp_138.b37.vcf \
   --cosmic $bundle/b37_cosmic_v54_120711.vcf  \
   --intervals 17:1000000-9000000  \
   -o sampleid.mutect.vcf
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* ``sampleid.normal.RG.realignedtogether.bam`` and ``sampleid.normal.RG.realignedtogether.bam`` are the output files of ``IndelRealigned``.

The output file ``sampleid.mutect.vcf`` will contain all potential SNVs in ``vcf`` format. Have a look and check the different ``FILTERS`` that ``Mutect2`` applies when detecting SNVs (you will be referring to them later). Remember that a ``vcf`` file contains meta information in lines starting with ``##``, a header line starting with ``#CHROM``, and data lines containing the genetic variants. A detailed description of the VCF format can be found [here](http://samtools.github.io/hts-specs/VCFv4.2.pdf).

>Q1. What columns do the header line of your ``sampleid.mutect.vcf`` file contain?

>Q2. What does it mean that an SNV is part of the dbSNP? How would you identify these SNVs within your VCF file?

>Q3. Where in the ``sampleid.mutect.vcf`` file can you find information about the number of reads supporting each allele of specific SNV in a specific sample?

### Filter the detected mutations

``MuTect2`` has in-built filters (as seen earlier) to remove false positives such as likely sequencing errors, and the germline variants of the sample. Potential SNVs will be detected and annotated as ``PASS``.

Extract the likely somatic variants from ``sample.mutect.vcf`` calls and save them in a file (``sampleid.mutect.somatic.vcf``):

>Q4. How many unfiltered SNVs were detected by ``MuTect2``?

>Q5. How many SNVs were judged to be somatic?

>Q6. Are there any INDELS detected to be somatic? If so, how many? If not, why were they filtered out?

***
### Next: [NGS CG IV: Visualization](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-IV:-Visualization)

### Previous: [NGS CG II: Alignment preprocessing](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-II:-Alignment-preprocessing)
***
_Revised by Marcela Dávila and Katarina Truvé, 2019._

