### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

You should now use ``IGV`` to visualize a few of the somatic mutations. To make the visualization in IGV faster, please copy the data files to your local computer and run IGV there. From your a terminal in your local computer, use ``scp <origin> <destination>``, for the following files:

* sampleid.mutect.somatic.vcf 
* sampleid.normal.RG.realignedtogether.bam 
* sampleid.normal.RG.realignedtogether.bai 
* sampleid.tumor.RG.realignedtogether.bam 
* sampleid.tumor.RG.realignedtogether.bai 

Open the ``vcf`` file and the tumor and normal ``bam`` files in your local ``IGV``. 

Zoom in and look at the region on ``chr17`` that we have data for. This can be done by pasting ``17:1000000-9000000`` into the ``IGV`` search window and press ``Go``.

Browse around and zoom into one or a few of the somatic mutations. By hoovering the mouse over a mutation you can see the number of alternative alleles in the normal and tumor samples respectively (this is done by hoovering on the row that corresponds to the sampleid.normal and sampleid.tumor respectively). Note down one mutated position and look at the corresponding mutation in the vcf file using this command:

```
grep 'position' sampleid.mutect.somatic.vcf
```
>Q7. Does the information in the VCF file correspond to what you see in IGV?

Zoom in one or some of the filtered mutations

>Q8. Do you agree with MuTect2 in not flagging the mutation(s) as PASS?


***
### Next: [NGS CG V: Variant annotation and filtering](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-V:-Variant-annotation-and-filtering)
### Previous: [NGS CG III: Variant detection](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-III:-Variant-detection)
***

_Revised by Marcela Dávila and Katarina Truvé, 2019._

