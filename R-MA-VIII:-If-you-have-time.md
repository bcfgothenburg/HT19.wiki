## If you have time I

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
