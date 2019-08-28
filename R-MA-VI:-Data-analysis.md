### Course: Gene expression analysis using R (F19H0049)
<hr>

Now the data is loaded and annotated. It’s time to start analyzing the
data\!

1.  First we need to create a design matrix. We will only compare the
    absent and present samples (see the targets file) even though there
    are more possible analyses to do here.
    1.  Use the `model.matrix()` function to create a design matrix with
        two groups, giving it the estrogen vector from the target. Start
        with the example code below and fill in the correct group
        vector.
    <!-- end list -->
        design <- model.matrix(~ 0 + ... )
    2.  Change the column names of the design matrix to Absent and
        Present:
    <!-- end list -->
        colnames(design) <- c( ... )
2.  Create a contrast matrix with the `makeContrasts()` function. You
    only need to create one contrast, Present-Absent, in this case.
3.  Fit the linear models with the `lmFit()` functions using your
    normalized data and the design matrix as input. Save the result in a
    variable.
4.  Compute coefficients and errors with `contrasts.fit()`. Use your
    linear fit and the contrast matrix as input. Store the results in a
    variable.
5.  Finally use the `eBayes()` function to calculate moderated
    t-statistics for each of the linear models and store the results in
    a variable.

***
### Next: [Results](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VII:-Results)  
### Previous: [Annotation](https://github.com/bcfgothenburg/HT19/wiki/R-MA-V:-Annotation)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
***

_Developed by Arvid Sondén 2016_

_Revised by Maria Nethander 2017_

_Revised by Malin Östensson 2019_