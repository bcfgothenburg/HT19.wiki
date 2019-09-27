### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze RNAseq expression sequencing data.**

>Your task is to run different tools for the analysis of RNAseq data (from raw data to count matrices) and perform differential expression analysis focusing on paired experiments and time series analysis. <br><br>Write a report where you shortly describe the different steps in this type of analyses, include details/visualizations you may consider important.

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report.

## The Data

You will be using 2 different datasets:

#### 1. Treatment comparison in parathyroid tumors, used to generate a matrix count from raw data (unix) which will be used for a DE paired analysis (in R).

This dataset is publicly available from the article by [Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, 2012](https://www.ncbi.nlm.nih.gov/pubmed/23024189). The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control. We will only focus on one time point (48 hrs).

| Treatment | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| Control  | SRS308866 | SRS308872 | SRS308878 | SRS308883 | 
| DPN  | SRS308868 | SRS308874 | SRS308880 | SRS308885 | 
| OHT  | SRS308870 | SRS308876 | SRS308882 | SRS308887 | 

#### 2. Expression patterns of 2 yeast strains over time when exposed to oxidative stress, used to explore time course analysis  (in R)

This dataset is publicly available an an R package derived from [Leong SH et al., “A global non-coding RNA system modulates fission yeast protein levels in response to stress.” Nat Commun, 2014](http://www.ncbi.nlm.nih.gov/pubmed/24853205).  Read counts are provided for a time course RNAseq experiment where the fission yeast _(Schizosaccharomyces pombe)_ was exposed to oxidative stress. Half of the samples contained a deletion of a locus that affects expression levels of the _atf21_.

| strain | minute | Samples |
|---|---|---|
| wt  |   0 | GSM1368273, GSM1368274, GSM1368275 | 
| wt  |  15 | GSM1368276, GSM1368277, GSM1368278 |
| wt  |  30 | GSM1368279, GSM1368280, GSM1368281 |  
| wt  |  60 | GSM1368282, GSM1368283, GSM1368284 |    
| wt  | 120 | GSM1368285, GSM1368286, GSM1368287 | 
| wt  | 180 | GSM1368288, GSM1368289, GSM1368290 |  
| mut |   0 | GSM1368291, GSM1368292, GSM1368293 |
| mut |  15 | GSM1368294, GSM1368295, GSM1368296 |
| mut |  30 | GSM1368297, GSM1368298, GSM1368299 |
| mut |  60 | GSM1368300, GSM1368301, GSM1368302 |
| mut | 120 | GSM1368303, GSM1368304, GSM1368305 |
| mut | 180 | GSM1368306, GSM1368307, GSM1368308 |

## The server 

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@rudy.biomedicine.gu.se
```

Set the environment by adding the following paths to your ``.bashrc`` file:

```
SAMTOOLS_HOME=$bin/samtools-1.9/bin
MULTIQC_HOME=$bin
SUBREAD_HOME=$bin/../.local/bin
SUBREADFC_HOME=$bin/subread-2.0.0-Linux-x86_64/bin
```
Reload your ``.bashrc`` with the ``source`` command.



***
### Next: [RNAseq III: Alignment QC](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-III:-Alignment-QC)
### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson and Katarina Truvé, 2018._
_Modified by Marcela Davila, 2019._