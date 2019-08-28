### Course: Gene expression analysis using R (F19H0049)
<hr>

Now that we have the data in place, as a quality control step, we need to assess the overall similarity between the groups of samples. This can be done with a PCA plot or plotting the euclidean distances.

**PCA plot using DESeq**

There are two main data transformation functions within DESeq, one is the ``rlog`` (which tranforms the count data to the log2 scale) and the other is ``vst`` (which calculates the variance stabilizing transformation from the fitted dispersion-mean relation). 

1. Let's use the ``rlogTransformation()`` on the _``dds``_ object and store it in an object called _``rld``_. Feel free to use ``varianceStabilizingTransformation()`` as well, just keep track of it by naming the resulting object as _``vsd``_

2. Explore your transformed data. Use the ``assay()`` function.

3. Use the ``plotPCA()`` function on the transformed object

>Q. What can you conclude from the graph?

>Q. How many genes are used to produce this graph?


**Distance plot using ``pheatmap()``**

Here we will evaluate how similar or different the samples are based on the overall difference on gene expression.

1. Calculate the euclidean distance of the transformed data using the ``dist()`` function. Remember that you would need to transpose the data since we want to calculate the distance between samples rather than among genes. So we need the samples as rows rather than columns

2. Create the corresponding matrix with the ``as.matrix()`` function
 
3. Use ``pheatmap()`` to plot your distance matrix

>Q. What can you conclude from this plot?

We can prettify our plot, by adding colors according to the sample group. This is quite handy when you have a lot of samples and it is hard to see the labels (for instance).

3. The following code will define the Ctrl and VL group annotation. Don't forget to inspect the object!

```{r}
annotation_col<-data.frame(
     Group=condition
)
```
4. Set the rownames of the _``annotation_col``_ object to the sample names

5. And then we define the colors we want to use depending on the condition

```{r}
annotation_colors <- list(
     Group = c(Ctrl="cadetblue2",VL="deeppink3")
)

```

6. Now plot again your distance matrix, but now add the ``annotation_col`` and ``annotation_colors`` arguments


_OPTIONAL_

If you had more metadata that you would like to add as annotation to your graph, you can just add the annotation and the corresponding colors using these commands. Let's assume you have the sex of the samples:

```
Sample  Sex
Ctrl1   F
Ctrl2   M
Ctrl3   F
Ctrl4   M
Ctrl5   F
VL1     M
VL2     F
VL3     M
```
Modify the commands accordingly and plot the distance matrix. You should end up with a graph like this one:

<img src="https://github.com/bcfgothenburg/HT18/blob/master/pheatmap.JPG" width="50%" align="middle">
<br><br>
 




***
### Next: [R RNAseq VI: Data analysis](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-VI:-Data-analysis) 
### Previous: [R RNAseq IV: Read data](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-IV:-Read-data)
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_