### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

## Paired DE analysis (DESeq2)

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

You have created a count matrix that contains only ``chr21``. For this part of the analysis you will use the entire dataset. Copy the files ``all_counts.txt`` and ``sample_description.txt`` from ``/home/teacher5/rnaseq/DE`` to your local computer. Remember you can use ``scp <origin> <target>``.

Start ``R`` in your local computer.

Select your working directory (where you have the ``all_counts.txt`` file) by clicking:

 ``Session -> Set Working Directory -> Choose directory``

**_Copy/paste the following code but try to understand what each line is doing_**

Let's load the program ``DESeq2`` and read the count data (``all_counts.txt``) and information about the samples (``sample_description.txt``):

```r
library(DESeq2)
counts <- read.delim("all_counts.txt", row.names=1)
head(counts)                                             # look at the data

samples <-read.delim("sample_description.txt")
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

Now let's transform the data using ``vst`` (variance stabilizing transformation) in a form that makes it more suitable for clustering and visualization. Then plot the results of the Principal Component Analysis:

```r
vsd <- vst(dst, blind = FALSE)                           # blind means the dispersion will not be recalculated
plotPCA( vsd, intgroup = c( "patient", "treatment"))
```
>Q1. What does the PCA plot tell you? What type of data cluster together?

You can customize the PCA plot, to better visualize the different samples:

```r
library(ggplot2)
pcaData <- plotPCA(vsd, intgroup=c("treatment", "patient"), returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))
ggplot(pcaData, aes(PC1, PC2, color=treatment, shape=patient)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed()
```
Another way to visualize the clustering of the samples is by applying the ``dist()`` function to the transpose of the transformed count matrix to get sample-to-sample distances, and then provide a hierarchical clustering hc to the heatmap function based on the sample distances:

```r
sampleDists <- dist(t(assay(vsd)))
library("RColorBrewer")
sampleDistMatrix <- as.matrix(sampleDists)
rownames(sampleDistMatrix) <- paste(dst$treatment, dst$patient, sep="-")
colnames(sampleDistMatrix) <- rownames(sampleDistMatrix)
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
library(pheatmap)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
```
>Q2. Is the hierarchical clustering in accordance with the PCA?

Let's have a look at the results from the DE analysis:

```r
resultsNames(dst)                                         # results generated ruding the DE analysis
res_DPN <-results(dst,name="treatment_DPN_vs_Control")    # extracting DPN_vs_Control
head(res_DPN[order(res_DPN$padj),], 10)                   # look at 10 most associated for DPN treatment
```

>Q3. Do you find any significantly (padj < 0.05) differentially expressed genes?

Another way to visualize the amount of significant genes is by plotting a histogram of the adjusted pvalues:

```r
hist(res_DPN$padj, breaks=100, col="skyblue", border="slateblue", main="res_DPN", xlab="padj", xlim=c(0,1))
```

### Multifactor design

Now we will try to do a paired analysis instead, since we have information for the same patient for different treatments.

```r
dsp <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~patient + treatment)
dsp <- DESeq(dsp)
resultsNames(dsp)                                        
res_DPN_paired <-results(dsp,name="treatment_DPN_vs_Control")   # extracting results
head(res_DPN_paired[order(res_DPN_paired$padj),], 10)
```

>Q4. Do you find any significant DEG now when using this paired design instead? 

>Q5. Generate a histogram of the adjusted values for this paired design and compare it to the one from the previous design. Why are they different?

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
>Q6. How many genes have a adjusted p-value < 0.01?

You can also generate an ``MA plot`` to visualize the log2 fold changes vs the mean normalized counts of all genes (dots in the plot), where a red dot shows statistically significant genes:

```r
plotMA(res_DPN_OHT_paired, main="res_DPN_OTH_paired",cex=0.8, ylim=c(-3,3))
```
>Q7. What does the triangles in the graph mean?

Now let's make a list ordered by ``padj`` and then select top 20:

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

And add some annotation for an easier interpretation:

```r
# Defining the annotation
annotation_col <- data.frame(
  Treatment = rep(c("Ctrl", "DPN", "OHT"),4),
  Patient = rep(c("A", "B", "C","D"),3)
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Treatment = c(Ctrl="cadetblue2", DPN ="deeppink3", OHT = "purple"),
  Patient = c(A="palegreen", B ="olivedrab2", C= "olivedrab3", D="olivedrab4")
)

rownames(annotation_col) = samples$sample

pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, main="res_DPN_OHT_paired top 20 genes (padj)",annotation_col=annotation_col, annotation_colors=annotation_colors, cluster_cols=FALSE)
```

You could also visualize the counts of a specific gene grouped by treatment. In this case we are visualizing the gene with smallest ``padj``:

```r
d<-plotCounts (dsp, gene=which.min(res_DPN_OHT_paired$padj), intgroup=c("treatment","patient"), returnData=TRUE)
ggplot(d, aes(x=treatment, y=count, color=patient, shape=treatment)) +
  geom_point(position=position_jitter(w=0.1,h=0)) + 
  scale_y_log10(breaks=c(25,100,400))
```

Remember that you can save these results for processing outside R:

```r
write.table(res_DPN_OHT_paired, file="res_DPN_OHT_paired.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```
***
### Next: [RNAseq VI: Time course DE analysis](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-VI:-Time-course-DE-analysis)
### Previous: [RNAseq IV: Gene quantification](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-IV:-Gene-quantification)

***
_Developed by Katarina Truvé, 2018_