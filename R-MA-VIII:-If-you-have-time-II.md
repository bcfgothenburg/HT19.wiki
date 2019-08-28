### Course: Gene expression analysis using R (F19H0049)
<hr>

This dataset has repeated measurements on the same samples which need to
taken care of in the analysis

1.  Start by downloading the dataset from
    <http://bioinf.wehi.edu.au/marray/IlluminaCaseStudy/>, you need the
    3 files `probe profile.txt.gz`, `control probe profile.txt.gz` and
    `Targets.txt`. Preferably put these files in a separate folder.

2.  Start with loading the targets file using `readTargets()`. Remember
    to specify the path where you saved the files, if it is not in your
    working directory.

<!-- end list -->


3.  Next, read the expression data using the function `read.ilmn()`,
    save the data in a variable called `x`.

4.  Take a look at the raw data using `boxplot`. Color the samples by
    Donor or Celltype.


5.  Now do background correction and normalization using `neqc`, that
    performs normexp background correction using the negative controls,
    followed by quantile normalization and log2 transformation.

6.  Next, filter out the probes that are not expressed. We want to keep
    probes that are expressed in at least three arrays according to a
    detection p-values of 5%. How many probes are remaining?
<!-- end list -->

``` r
expressed <- rowSums(y$other$Detection < 0.05) >= 3
y <- y[expressed,]
dim(y)
```

7.  Make an MDS plot to show how the cell types cluster/separate.

8.  In this dataset we have samples from multiple issue types from the
    same patient. This means that arrays from the same patient are not
    independent. So we need to estimate within-donor correlation. First
    define the design matrix, comparing the cell types, fill in the `...` below:

<!-- end list -->
    
    ct <- factor(...)
    design <- model.matrix(~0+ct)
    colnames(design) <- levels(ct)
    

``` r
dupcor <- duplicateCorrelation(y, design, block=targetsI$Donor)
dupcor$consensus.correlation
```

9.  Use `lmFit()` to fit the linear models, here you will also need to
    use the arguments
    `lmFit(..,block=targetsI$Donor,correlation=dupcor$consensus.correlation)`.
    We will look at all possible pairwise combinations between the
    epithelial cell types (ML, MS, LP). Create the contrast matrix for
    these comparisons, and then run `eBayes`.

10. Next we will define LP as the reference group and compare the
    expression of LP to the others.

<!-- end list -->

``` r
ct <- relevel(ct, ref="LP")
```

11. Venn diagram: make a venn diagram displaying the number of up- and down-regulated genes

12. Make Volcano plots of the coefficients `ctML` and `ctMS` using your
    preferred volcano plot function.

_Developed by Malin Östensson 2019_

***
### Previous: [If you have time II](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VIII:-If-you-have-time-I) 
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
***