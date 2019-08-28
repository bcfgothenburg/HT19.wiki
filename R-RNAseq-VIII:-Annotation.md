### Course: Gene expression analysis using R (F19H0049)
<hr>

**_OPTIONAL_**

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). You could do this directly at BioMart's webpage, but let's use R this time!

[Here](https://bioconductor.org/packages/release/bioc/vignettes/biomaRt/inst/doc/biomaRt.html) you can find more information on how to use the ``biomaRt`` package.

1. First specify which _BioMart_ database we will be using with the ``useMArt()`` function. In our case select ``ensembl``.

2. Then set the _dataset_ with the ``useDataset()`` function. Specify the ``dataset`` to ``hsapiens_gene_ensembl`` and the ``mart`` to ``ensembl``.

3. Now let's map our Ensembl IDs to their corresponding gene symbol using the ``getBM()`` function. Use the attributes, filters, values and mart arguments. Store the results in an object.

4. Finally, add this information to the results object you used in the previous step. 

You could now save your annotated data!


***
### Home: [Gene expression analysis using R (F19H0049)](https://github.com/bcfgothenburg/HT19/wiki/R-programming-applied-to-genomic-data)
### Previous: [R RNAseq VII: Results](https://github.com/bcfgothenburg/HT19/wiki/R-RNAseq-VII:-Results) 


***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_