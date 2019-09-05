### Course: Analysis of next generation sequencing data (F19H0079)
<hr>

This practical is based on NBIS' expert [Malin Larsson's material](https://scilifelab.github.io/courses/ngsgu/cancergenomics/1710/labs/cancer_exercise) 

**The purpose of this exercise for you to become familiar with the workflow used to analyze somatic mutations in cancer data.**

>A complete analysis of the genomic aberrations in a tumor sample would include analysis of somatic single nucleotide variants (SNVs), structural variants (SVs) and copy number variants (CNVs). Your task for today is to identify the somatic mutations that have occurred during the development of tumor cells.
 <br><br>Hand in the answers to the all the questions.

## The Data

Our data involves whole genome sequencing data from two cancer cell lines (HCC1143 and HCC1954) and cell lines derived from normal tissue from the same donors. The data is part of a publicly available data set that has been used for benchmarking mutation detection algorithms (http://www.nature.com/nmeth/journal/v12/n7/full/nmeth.3407.html). Both cancer cell line samples originated from ductal carcinoma of the breast, while the corresponding normal samples are from blood from the same individuals.


| Samples   | 
| --------- | 
| HCC1143.tumor    | 
| HCC1954.tumor    | 
| HCC1143.normal   | 
| HCC1954.normal   | 

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@remote_server
```

Set the environment by adding the following paths to your ``.bashrc`` (located in your home directory). You can open the file with any word editor and copy/paste the paths:

```
PICARD_HOME=/home/erik/bin/picard-tools-1.65
GATK_HOME=/home/marcela/bin/GATK
ANNOVAR_HOME=/home/teacher2/cancer_genomics/annovar
bundle=/home/teacher2/cancer_genomics/bundle
data=/home/teacher2/cancer_genomics/data
scripts_dir=/home/teacher2/cancer_genomics/scripts
```

When you have modified your ``.bashrc`` file, reload it with this command (this neads to be done in every open terminal window):

```
source .bashrc
```
   
Create a working directory for today's exercise and go there:

```
mkdir cancer_dir
cd cancer_dir
```

Create symbolic links to data files, we don't want to have multiple copies of the data:

```
ln -s $data/chr17/HCC1143.normal.bam HCC1143.normal.bam
ln -s $data/chr17/HCC1143.tumor.bam HCC1143.tumor.bam
ln -s $data/chr17/HCC1954.normal.bam HCC1954.normal.bam
ln -s $data/chr17/HCC1954.tumor.bam HCC1954.tumor.bam
```

List the content of your ``cancer_dir`` and inspect what you have there before continuing.


***
### Next: [NGS CG II: Alignment preprocessing](https://github.com/bcfgothenburg/HT19/wiki/NGS-CG-II:-Alignment-preprocessing)

### Home: [Analysis of next generation sequencing data (F19H0079)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***

_Revised by Marcela Dávila and Katarina Truvé, 2019._

