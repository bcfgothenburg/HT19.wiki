### Course: Gene expression analysis using R (F19H0049)
<hr>

<!--Agilent rat data downloaded from 
http://www.ebi.ac.uk/arrayexpress/experiments/E-GEOD-33005/
-->

This part is for you to learn some more if you still have some time left
when you are done with the rest. We will analyze a different set of data
from another platform, which contains more groups and therefore more
comparisons.

1.  Go to <http://www.ebi.ac.uk/arrayexpress/experiments/E-GEOD-33005/>
    and read the description. Download the Raw data and the Sample and
    data relationship (sdrf) file.
2.  The names of all the raw data files can be found in a column called
    Array Data File in the sdrf-file. Rename this column to FileName (in
    a text editor or excel) and try to read the file with
    `readTargets()`.

<!-- end list -->

3.  Look at the targets data frame. There are a lot of missing values.
    Look at the last column where you have data. Is it complete? Can you
    see something strange there?

4.  Remember that everything written after a \# will be disregarded?
    It’s the same in data files. The column causing the problems is
    not needed in the analysis, so you can remove it (or only the
    symbols that are causing the problem) and try to load the targets
    file again.

5.  This is Agilent data, so we can use the `read.maimages()` function.
    Use it to read the data.

6.  Do background correction with `limma::backgroundCorrect()` using the
    normexp method. (Both limma and oligo has functions called `backgroundCorrect()`, to be sure you use the correct one type `package::function()`)

<!-- end list -->

7.  Do quantile normalization using the `normalizeBetweenArrays()`
    function.

<!-- end list -->

8.  If you have saved your data in a variable called y the following
    code calculates the 95th percentile of the negative probes, and only
    keep regular probes that are at least 10% higher than this 95th
    percentile on at least 4 arrays, and saves the remaining data in a
    variable called
y0:

<!-- end list -->

``` r
neg95 <- apply(y$E[y$genes$ControlType==-1,],2,function(x) quantile(x,p=0.95))
cutoff <- matrix(1.1*neg95,nrow(y),ncol(y),byrow=TRUE)
isexpr <- rowSums(y$E > cutoff) >= 4
y0 <- y[y$genes$ControlType==0 & isexpr,] 
```


The last row tells R to keep probes with control type 0 (that is, the
regular probes) and that are expressed above background (with a TRUE
value in the isexprs vector).

9.  In this study we have four different groups: the saline group and
    the three levels of corn oil. The following code creates a design
    matrix with saline as reference (intercept). Saline is put as a
    reference simply by putting it first when inputting the levels. Run
    one line at a time and try to figure out what happens in each step
    before doing the next one:

``` r
Treatment <- targets$Characteristics.treatment.
levels<-c("10 ml/kg saline","2 ml/kg corn oil","5 ml/kg corn oil","10 ml/kg corn oil")
Treatment <- factor(Treatment,levels=levels)

design <- model.matrix(~Treatment)
colnames(design) <- c("Intercept","corn2","corn5","corn10")
```

10. Use `lmFit()` to fit the linear models.
11. Since the experimental design is simple (we are only interested in
    comparing the reference to the other, one at a time) we don´t need
    to state a contrast matrix. So continue with the `eBayes()` function
    directly.
12. Run the `decideTests()` function on your fit to see how many
    comparisons were upregulated and downregulated (don’t mind the
    intercept). You will get a very long list (one row for each probe),
    but the `summary()` applied to this list will give the information
    you are looking for.
13. Here we only look at the probe level. If we instead want to look at
    gene level we can use the `avereps()` function to calculate the
    average of probes representing the same gene. The `avereps()`
    function needs your data `y0` together with the ID argument which
    should be a list of gene names. Look at the head of the genes data
    frame belonging to y0. In the column `SystematicName` you can find
    the gene names. Use this column as input to the ID argument in
    `avereps()`. Run the last three steps again with this new data (from
    lmFit and onwards). Did the results change?
14. Now create the top tables, one for each comparison, containing the
    complete results. The coef argument in `topTables()` tells which
    coefficient in the design matrix to look at. Remember that the
    intercept is included in the design matrix, so `coef=1` would give
    results for the intercept.
15. Look at the head of your different top tables. Do you see a trend in
    the top fold changes and p-values?
16. Last task:
    1.  Install (from Bioconductor) and load the R package `EnhancedVolcano`
    2.  Using the `data.frame` created above using `topTable()`, create
        a volcano plot with the function `EnhancedVolcano()`. Use p-values and logFC from the top table for 10 ml/kg corn oil.
    3. By default, `EnhancedVolcano` sets a cutoff on (unadjusted)
        p-values at 10<sup>-6</sup>. Find out which cutoff corresponds to
        adjusted p-value \< 0.05, and adjust the plot.
    4.  The default cutoff for logFC is &plusmn; \(\pm 1\). Now adjust this
        cutoff to 1.5 in the plot.
    5. Finally adjust the title and subtitle of the plot to be descriptive of which level/comparison is displayed in the plot.


***
### Next: [If you have time II](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VIII:-If-you-have-time-II) 
### Previous: [Results](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VII:-Results) 
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
***

_Developed by Arvid Sondén 2016_

_Revised by Maria Nethander 2017_

_Revised by Malin Östensson 2019_