### Course: HT19 Analysis-of-next-generation-sequencing-data (SC00024)
<hr>

## Paired DE analysis (DESeq2)

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

### The Data

We will first use a publicly available dataset from the article by [Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, Sep 2012](https://www.ncbi.nlm.nih.gov/pubmed/23024189). The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control.

Control:

| time | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| 24h  | SRS308865 | SRS308871 | SRS308877 | | 
| 48h  | SRS308866 | SRS308872 | SRS308878 | SRS308883 | 

DPN:

| time | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| 24h  | SRS308867 | SRS308873 | SRS308879 | SRS308884 | 
| 48h  | SRS308868 | SRS308874 | SRS308880 | SRS308885 | 

OHT:

| time | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| 24h  | SRS308869 | SRS308875 | SRS308881 | SRS308886 | 
| 48h  | SRS308870 | SRS308876 | SRS308882 | SRS308887 | 

Copy the files ``Para_samples.txt`` and ``counts_para.txt`` from ``/home/teacher11/Analysis_of_NGS_data_RNA_seq/DE`` to your local computer. Remember you can use ``scp <origin> <target>``.

Start ``R`` in your local computer.

Select your working directory (where you have the ``counts_para.txt`` file) by clicking:

 ``Session -> Set Working Directory -> Choose directory``

**_Copy/paste the following code but try to understand what each line is doing_**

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

>Q9. What does the PCA plot tell you? What type of data cluster together?

Let's have a look at the results from the DE analysis:

```r
resultsNames(dst)                                         # results generated ruding the DE analysis
res_DPN <-results(dst,name="treatment_DPN_vs_Control")    # extracting DPN_vs_Control
head(res_DPN[order(res_DPN$padj),], 10)                   # look at 10 most associated for DPN treatment
```

>Q10. Do you find any significantly (padj < 0.05) differentially expressed genes?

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

>Q11. Do you find any significant DEG now when using this paired design instead? 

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
>Q12. How many genes have a adjusted p-value < 0.01?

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
***
### Next: [RNAseq VI: Time course DE analysis](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-VI-Time-course-DE-analysis)
### Previous: [RNAseq IV: Gene quantification](https://github.com/bcfgothenburg/HT19/wiki/NGS-RNAseq-IV:-Gene-quantification)

***
_Developed by Katarina Truvé, 2018_