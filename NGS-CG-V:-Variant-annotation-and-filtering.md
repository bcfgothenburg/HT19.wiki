### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

``Annovar`` is distributed as a set of perl scripts and data files. Use ``table_annovar.pl`` to link the somatic variants detected in your sample to genes in the ``refGene`` database, mutations in the ``Cosmic70`` database and mutations in the ``Exac03`` database and some programs for prediction of effect of the variant. If you start the script without input parameters like this:

```
$ANNOVAR_HOME/table_annovar.pl 
```

you will be provided with help on how to use the script. Please use the following command to annotate your filtered ``vcf`` file:

```
$ANNOVAR_HOME/table_annovar.pl -buildver hg19 \
   -out sampleid \
   -protocol refGene,exac03,cosmic70,ljb26_all,1000g2015aug_all,clinvar_20180603 \
   -operation g,f,f,f,f \
   -nastring . \
   -vcfinput sampleid.mutect.somatic.vcf \
   $ANNOVAR_HOME/humandb/
```

Where:

* ``sampleid`` should be replaced with ``HCC1143`` or ``HCC1954``
* The path to ``$ANNOVAR_HOME/humandb/`` should be provided in the end of the command since that directory contains all data files used for annotation.

>Q9. How many of filtered somatic variants in your samples are located in exons?

>Q10. How many of the filtered somatic variants are present in the ``Exac03`` database?

>Q11. How many of the filtered somatic variants are present in the ``Cosmic70`` database?

>Q12. Is any of the filtered somatic variant present in both the ``Cosmic70`` and ``Exac03`` databases? In which genes?

>Q13. Both samples ``HCC1143`` and ``HCC1954`` should have a non-synonymous somatic mutation(s) in exon(s) of the ``TP53`` gene. Based on the different predictions, would you expect this change to be a damaging to the protein?

>Q14. How many reads of the ``TP53`` mutations supports the alternative and reference alleles respectively in your sample? Please visualize this by looking at the mutation in ``IGV``.

>Q15. Based on the allele frequencies of the ``TP53`` mutations, what fraction of the cells in the tumor sample appear to have this mutation?


Now, let's look at the effect of normal contamination.

***
### Next: [NGS CG VI: Tumor contamination](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-VI:-Tumor-contamination)

### Previous: [NGS CG IV: Visualization](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-IV:-Visualization)
***
_Revised by Marcela Dávila and Katarina Truvé, 2019._
