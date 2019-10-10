### Course: Gene expression analysis using R (F19H0049)
<hr>

This is a very important step in the analysis. It is here you remove most of the cells and genes that can create biases due to cell duplicates, cell lysis and cells with very few reads in total. The best way of getting to know your data is by plotting. 

1. Calculate the percentage of mitochondrial gene expression for every cell by using `PercentageFeatureSet()`. Make sure to use the correct pattern `"^mt-"`, ``, in some datasets it can be uppercase and in some lowercase. Assign the new data as metadata in the object `object[["percent.mt"]] <-`. If you are unsure you used the correct pattern, one way to check is to use the `sum()` function, if the sum is 0 then it's probably not correct.

Now do the plotting

2. Look at the meta data using `head(object[[]])`. Use the column names when plotting.  

3. Plot the 1) number of genes (nFeature_RNA), 2) number of counts (nCount_RNA) per cell and 3) mt-percentage (percent.mt) per cell using `VlnPlot()`. If you want to plot all in the same plot then specify the column names as a list `features = c('colname','colname','colname')` and add `ncol = 3` in the end.

Now we will try to decide which cells that might be duplicates or destroyed and needs to be filtered out. Make two new plots:

4. Use `FeatureScatter()` to plot the percentage mt on y-axis and counts on x-axis 

5. Do the same but with number of Genes on y-axis.

Have a good look at the scatter plots and try to decide on where you want to put the threshold for filtering. Remember that we want to get rid of the cells with high and low unique feature count, and also cells with high mt-expression.

# scRNAseq IV: Filtering

1. Filter out the cells using the thresholds you decided on based on the plots. Use the Seurat function `subset()` to do this. 

Q. How many cells and genes do we have left in our dataset?

***
### Next: [Normalization and scaling](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-V:-Normalize-and-scale-the-data)
### Previous: [Load dataset](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-II:-Load-dataset)

***
_Developed by Vanja Börjesson, 2019._