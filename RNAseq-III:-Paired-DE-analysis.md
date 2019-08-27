### Course: HT19 Analysis-of-next-generation-sequencing-data (SC00024)
<hr>

## Paired DE analysis (DESeq2)

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

We will first use a publicly available dataset from the article by [Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, Sep 2012](https://www.ncbi.nlm.nih.gov/pubmed/23024189). The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control.

Copy the files ``Para_samples.txt`` and ``counts_para.txt`` from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq/DE`` to your local computer.

```
scp username@rudy.biomedicine.gu.se:/home/teacher11/Analysis_of_NGS_data_RNA_seq/DE/Para_samples.txt .
scp username@rudy.biomedicine.gu.se:/home/teacher11/Analysis_of_NGS_data_RNA_seq/DE/counts_para.txt .
```
Start ``R`` in your local computer.

Select your working directory (where you have the ``counts_para.txt`` file) by clicking:

 ``Session -> Set Working Directory -> Choose directory``

_Copy/paste the following code but try to understand what each line is doing_

Let's load the program ``DESeq2`` and read the count data (``counts_para.txt``) and information about the samples (``Para_samples.txt``):

```r
library(DESeq2)
counts <- read.delim("counts_para.txt")
head(counts)                                             # look at the data
samples <-read.delim("Para_samples.txt")
samples                                                  # check what information you have about the samples 
samples$patient <-as.factor(samples$patient)             # make sure patient number is not numeric
```

### Single factor design

Run the following design, where we are only taking into account the treatment for comparing the samples:

```r
ds <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~treatment)                                       
data.frame(colData(ds))                                  # check data
dst <- DESeq(ds)                                         # run the DE analysis
dst
```

Now let's transform the data using ``varianceStabilizingTransformation`` in a form that makes it more suitable for clustering and visualization. Then we plot the results of the Principal Component Analysis:

```r
vsd <- vst(dst, blind = FALSE)                           # blind means the dispersion will not be recalculated
plotPCA( vsd, intgroup = c( "patient", "treatment"))
```

>Q15. What does the PCA plot tell you? What type of data cluster together?

Let's have a look at the results from the DE analysis:

```r
resultsNames(dst)                                         # results generated ruding the DE analysis
res_DPN <-results(dst,name="treatment_DPN_vs_Control")    # extracting DPN_vs_Control
head(res_DPN[order(res_DPN$padj),], 10)                   # look at 10 most associated for DPN treatment
```

>Q16. Do you find any significantly (padj < 0.05) differentially expressed genes?

Another way to visualize the amount of significant genes is by plotting a histogram of the adjusted pvalues:

```r
hist(res_DPN$padj, breaks=100, col="skyblue", border="slateblue", main="res_DPN", xlab="padj", xlim=c(0,1))
```

### Multifactor design

Now we will try to do a paired analysis instead, since we have information for the same patient for different treatments (and in fact from two timepoints).

```r
dsp <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~patient + treatment)
dsp <- DESeq(dsp)
resultsNames(dsp)                                        
res_DPN_paired <-results(dsp,name="treatment_DPN_vs_Control")
head(res_DPN_paired[order(res_DPN_paired$padj),], 10)
```

>Q17. Do you find any significant DEG now when using this paired design instead? 

>Q18. Generate a histogram of the adjusted values for this paired design and compare it to the one from the previous design. Why are they different?

You can also check differences between the two treatments **DPN** and **OHT** using the contrast argument:

```r
res_DPN_OHT_paired<-results(dsp,contrast=c("treatment","DPN","OHT"))
head(res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),], 10)
```
And check statistically significant genes:

```r
res_DPN_OHT_paired_sig <- res_DPN_OHT_paired[ which(res_DPN_OHT_paired$padj < 0.01), ]
res_DPN_OHT_paired_sig
```
>Q19. How many genes have a adjusted p-value < 0.01?

You can also generate an ``MA plot`` to visualize the log2 fold changes vs the mean normalized counts of all genes (dots in the plot), where a red dot shows statistically significant genes:

```r
plotMA(res_DPN_OHT_paired, main="res_DPN_OTH_paired",cex=0.8, ylim=c(-3,3))
```

Now let's make a list ordered by padj and then select top 20:

```r
res_DPN_OHT_paired_order <- res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),]
res_DPN_OHT_paired_top <- res_DPN_OHT_paired_order[1:20,]
res_DPN_OHT_paired_top
```

You can also generate a heatmap of the normalized counts:

```r
vsd <- vst(dsp, blind = FALSE)
res_DPN_OHT_paired_top2heatmap <- assay(vsd)[rownames(assay(vsd))%in%rownames(res_DPN_OHT_paired_top),]
res_DPN_OHT_paired_top2heatmap_Mean <- res_DPN_OHT_paired_top2heatmap - rowMeans(res_DPN_OHT_paired_top2heatmap)
library(pheatmap)
pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, main="res_DPN_OHT_paired top 20 genes (padj)", cluster_cols=FALSE)
```

And add some annotation for a easier interpretation:

```r
# Defining the annotation
annotation_col <- data.frame(
  Treatment = c("Ctrl", "Ctrl", "DPN", "DPN", "OHT","OHT","Ctrl", "Ctrl", "DPN", "DPN", "OHT","OHT","Ctrl", "Ctrl", "DPN", "DPN", "OHT","Ctrl", "Ctrl", "DPN", "DPN", "OHT", "OHT"),
  Patient = c("A","A","A","A","A","A","B","B","B","B","B","B","C","C","C","C","C","C","D","D","D","D","D")
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Treatment = c(Ctrl="cadetblue2", DPN ="deeppink3", OHT = "purple"),
  Patient = c(A="palegreen", B ="olivedrab2", C= "olivedrab3", D="olivedrab4")
)

rownames(annotation_col) = samples$sample

pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, main="res_DPN_paired top 20 genes (padj)",annotation_col=annotation_col, annotation_colors=annotation_colors, cluster_cols=FALSE)
```

Remember that you can save these results for processing outside R:

```r
write.table(res_DPN_OHT_paired, file="res_DPN_OHT_paired.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```

## Time course analysis

We will now look at a another dataset, that you can download from bioconductor. In the R terminal type:

```r
source("https://bioconductor.org/biocLite.R")
biocLite("fission")
```

In this example yeast was exposed to oxidative stress, and half of the samples contained a deletion of a locus that affects expression levels of the *_atf21_* gene. 

Load the data ``fission`` into R and look at the data:

```r
library("fission")
data("fission")                                          #load specified dataset
fission
```
>Q20. What information do you have in the columns of the dataset fission?

>Q21. How many genes are there in the dataset?

And then find out some more about the column data:

```r
data.frame(colData(fission))
```
>Q22. At how many time-points was the expression measured?

Remember it is important that the samples IDs are in the same order in colData and in the dataset. Look at all colnames and compare to colData rows.

```r
colnames(fission)
rownames(colData(fission))
all(colnames(fission) == rownames(colData(fission)))
```

>Q23. Are the IDs in the same order?

We will first use a simple design where we just compare mutants and wild type not taken into account differences at specific time points:

```r
dds <- DESeqDataSet(fission, design=~ strain)
dds = DESeq(dds)
resultsNames(dds)
res <-results(dds,name="strain_mut_vs_wt")
```

This dataset has metadata (mcols) that you can use. Add symbol name to results table and sort by adjusted p-value (adjusted for multiple tests). Look at the 10 most differentially expressed genes:

```r
res$symbol <- mcols(dds)$symbol
head(res[order(res$padj),], 10)
```

>Q24. Is the *_atf21_* gene, known to be affected, among the differentially expressed? 

Now we will transform data in a form that make it more suitable for clustering and visualisation:

```r
vsd <- varianceStabilizingTransformation(dds, blind = FALSE)
```

Then let's make a PCA in three different ways:

```r
plotPCA( vsd, intgroup = c( "strain"))
plotPCA( vsd, intgroup = c( "strain", "minute"))
plotPCA( vsd, intgroup = c( "strain","replicate"))

```
If you want to look at the plots together, try these commands:

```r
library(lattice)
library(gridExtra)
plotPCA( vsd, intgroup = c( "strain", "minute")) -> p1
p2 <- plotPCA( vsd, intgroup = c( "strain","replicate"))
plotPCA( vsd, intgroup = c( "strain")) -> p3
grid.arrange(p1,p2,p3)
```

>Q25. Try to analyze the plots. What can you conclude about the data? 

Now we will try another design formula that models the strain difference at time 0, the difference over time, and any strain-specific differences over time (the interaction term strain:minute ).

```r
ddsTC <- DESeqDataSet(fission, ~ strain + minute + strain:minute)
```

Then perform a likelihood ratio test (LRT), where we remove the strain-specific
differences over time. Genes with small p values from this test are those which at one or more timepoints after time 0 showed a strain-specific effect. Note therefore that this will not give small p values to genes that moved up or down over time in the same way in both strains.

```r
ddsTC <- DESeq(ddsTC, test="LRT", reduced = ~ strain + minute)
resTC <- results(ddsTC)
```

Add information about gene symbol to the results table:

```r
resTC$symbol <- mcols(ddsTC)$symbol
```

Sort the data by the last column "padj" and look at the 10 most significant genes

```r
head(resTC[order(resTC$padj),], 10)
```

We can make a plot looking at differences between groups for a certain gene over the time course.

```r
library(ggplot2)
fiss <- plotCounts(ddsTC, which(resTC$symbol=="atf21"),
intgroup = c("minute","strain"), returnData = TRUE)
ggplot(fiss,
aes(x = as.numeric(minute), y = count, color = strain, group = strain)) +
geom_point() + geom_smooth(se = FALSE, method = "loess") + scale_y_log10()
```

>Q26. From this plot can you explain why you didn't see "atf21" among your most differentially expressed in your previous design?

If you want to look at differences for the specific time points you can a Wald test using the test argument:

```r
res30 <- results(ddsTC, name="strainmut.minute30", test="Wald")
res30[which.min(resTC$padj),]
```

We are now going to make a heat map with the log2 values from the Waldtest for the most significant genes found with the LRT test.

```r
library(pheatmap)
betas <- coef(ddsTC)
colnames(betas)
topGenes <- head(order(resTC$padj),20)
mat <- betas[topGenes, -c(1,2)]
thr <- 3
mat[mat < -thr] <- -thr 
mat[mat > thr] <- thr
pheatmap(mat, breaks=seq(from=-thr, to=thr, length=101),cluster_col=FALSE)
```

>Q27. Look at foldchanges between 0 and 15 min in the heatmap. Which 4 genes have the highest difference in foldchange at this timepoint between mutants and wild type?


*NOTE: If want to perform a simple design (control vs disease, for instance), you can use the _Leishmania_ dataset and follow [this copy/paste](https://github.com/bcfgothenburg/VT18/wiki/RNAseq-III:-Differential-expression-analysis) instructions or [these more open](https://github.com/bcfgothenburg/HT18/wiki/R-RNAseq-III-:Install-and-load-packages) instructions. THIS IS OPTIONAL*


***
### Previous: [RNAseq II: Preprocessing](https://github.com/bcfgothenburg/HT19/wiki/RNAseq-II%3A-Preprocessing)

### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT19/wiki/Analysis-of-next-generation-sequencing-data)
***
_Created by Katarina Truvé, 2018_