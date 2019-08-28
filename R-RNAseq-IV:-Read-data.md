### Course: Gene expression analysis using R (F19H0049)
<hr>

Have a look at the ``geneCounts.txt`` file. You will notice that the columns are the different samples (Ctrl = control group and VL = samples infected with Leishmania) and every row is a different gene. So we have the expression of each gene for each sample.

**Let's load the gene counts in R**

1. Use the ``read.table()`` function and save the table in an object called _``counts``_. Note that the file is tab separated with column names in the first row. Make sure to add ``as.is`` argument.

2. Check how the data looks like using the function ``head()``

**Add the group information**

3. Read the ``Sample_info.txt``. Assign the ``Group`` column to a vector called _``condition``_. 

**and read in the data**

4. Use the ``DESeqDataSetFromMatrix()`` function to store the _``counts``_ data in an object called _``dds``_. There are several parameters you can use, but to keep it "simple", follow the example of the help pages. 

5. Explore the _``dds``_ object. You will see that this is a DESeqDataSet class where the rownames are the genes and the colnames are the samples. To access the actual data use the ``assay()`` function on the _``dds``_ object.



***
### Next: [R RNAseq V: QC control](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-V:-QC-control)
### Previous: [R RNAseq III: Install and load packages](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-III-:Install-and-load-packages)
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_