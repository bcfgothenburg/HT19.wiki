### Course: Gene expression analysis using R (F19H0049)
<hr>

We can now explore our data a little bit more. We can focus on genes that are significant according to some criteria: false discovery rate (FDR) or log fold change. For example, we can filter the results so that 1% are expected to be false positives (genes with no actual difference in expression).

1. Use the ``which()`` function to identify genes that meets with the following: padj < 0.01. Store the result as an object

2. Use this object as index to display the selected genes. Store the results in an object named _``res_sig``_

>Q. How many significant genes do you have?

Let's sort our data

3. Sort your significant genes based on their fold change using the ``order()`` function. Store the results as an object

4. Use this object as index to display the ordered genes. Store the results in an object named _``res_sig_sorted``_

>Q. Is the most significant gene, up or down regulated? 

>Q. What are the most upregulated and downregulated genes? Sort your data based on their ``log2FoldChange``

At this point, you can save your results into a file. You could use the ``write.table()`` function for instance.

Now let's do some plotting. The code is a little tricky, so let's do this together.

Since we want to plot the actual counts of each one of the genes for each sample. We need to somehow connect the gene names from the significant gene table (_``res_sig``_) to the transformed count data (_``rld``_). This is done by using the ``%in%`` function.

```{r}
rownames(assay(rld))%in%rownames(res_sig)
```
Now that we know which genes to pick in the transformed count data, we can store these info in an object and use it as index to extract the counts

```{r}
sel <- rownames(assay(rld))%in%rownames(res_sig)
sig2heatmap<-assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]
```

Then we can calculate the difference of the counts to the mean
```{r}
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)
```

Use the ``pheatmap()`` function to plot this object. Remember to use the color scheme we set at the beginning. Besides, to make it prettier try the ``show_rownames`` argument.
 
>Q. What does the heatmap tell you?

DESeq has a useful function, ``plotCounts()``, that plots the counts of individual genes across samples. Use the genes you 
found to be the most up and downregulated ones.



_OPTIONAL_

Plot the top 20 most significant genes:

* Select the top 20 genes based on adjusted pvalue
* Select the rlog transformed counts that match to those 20 genes
* Calculate the difference of the counts to the mean value
* Generate the heatmap



***
### Next: [R RNAseq VIII: Annotation](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-VIII:-Annotation) 
### Previous: [R RNAseq VI: Data analysis](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-VI:-Data-analysis) 
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_