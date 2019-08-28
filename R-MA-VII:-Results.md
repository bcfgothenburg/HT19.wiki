### Course: Gene expression analysis using R (F19H0049)
<hr>

1.  The `topTable()` function can be used to look at the top-ranked
    genes. You can use the number argument to extract more rows. The
    `nrow()` function usually gives the number of rows of a data frame
    or matrix, but can also be used on your linear fit to extract the
    number of probes.
    1.  Use the `nrow()` function to find out the number of probes in
        your data.
    2.  Use the number of probes together with your linear fit as
        arguments to the `topTable()` function to create a table with
        all probes.
    3.  **How many probes that have significant adjusted p-values on the
        0.05 level? Write this value in your report**

<!-- end list -->
2.  The `decideTests()` function returns a 0 for each non-significant
    test, a 1 if upregulated, and -1 if downregulated.
    1.  Use the `decideTests()` function on your model fit. Save it into
        a variable.
    2.  Use the results form `decideTests()` as argument in `table()`
        function, to learn how many probes are up- and down regulated.

<!-- end list -->
3.  The `volcanoplot()` function can be used to create a volcano plot.
    Significant genes can be highlighted in the plot by adding the
    number of genes to print with the highlight argument. The imported
    gene names have been saved in a data frame called genes which you
    can access through writing $genes after the name of your fitted
    models.
    1.  Do a volcano plot where you highlight all genes that are
        significant after adjusting for multiple tests. You should use
        the names arguments together with the Symbol vector from the
        genes data frame stored in your model fit.
    2.  **Save this plot and include it in your report**

<!-- end list -->


***
### Next: [If you have time I](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VIII:-If-you-have-time-I) 
### Previous: [Data analysis](https://github.com/bcfgothenburg/HT19/wiki/R-MA-VI:-Data-analysis) 
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
***

_Developed by Arvid Sondén 2016_

_Revised by Maria Nethander 2017_

_Revised by Malin Östensson 2019_