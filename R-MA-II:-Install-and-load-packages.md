### Course: Gene expression analysis using R (F19H0049)
<hr>

The first data that we will work with is from an experiment on MCF7
breast cancer cells using Affymetrix HGU95av2 arrays, where the aim is
to study which genes respond to estrogen (and also which ones respond
early and late, although we will not look at that aspect today).

1.  For this lab we need the packages `limma`, `affy`, `oligo`,
    `annotate`, `estrogen`, `gplots` and `hgu95av2.db`. They contain
    functions and data that we will use. All except `gplots` are
    [bioconductor](https://www.bioconductor.org/) packages. `gplots` is
    available on CRAN. Install the packages using the following code:

<!-- end list -->

``` r
install.packages("gplots")
```

For R versions from 3.5.0:

``` r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c("estrogen", "limma", "affy","oligo","annotate","hgu95av2.db"))
```

For older R versions Bioconductor packages are installed with:

``` r
source("https://bioconductor.org/biocLite.R")
biocLite(c("estrogen", "limma","affy", "oligo","annotate","hgu95av2.db"))
```

2.  Load all the packages using the function `library()`.

<!-- end list -->

***
### Next: [Read data](https://github.com/bcfgothenburg/HT19/wiki/R-MA-III:-Read-data) 
### Previous: [Instructions](https://github.com/bcfgothenburg/HT19/wiki/R-MA-I:-Instructions) 
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R) 
***

_Developed by Arvid Sondén 2016_

_Revised by Maria Nethander 2017_

_Revised by Malin Östensson 2019_