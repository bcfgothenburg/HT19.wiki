### Course: Gene expression analysis using R (F19H0049)
<hr>

Now let's normalize the data so that we can compare the cells to each other. 

1. Normalize the data using `normalizeData()` function, and specify to use the "Log Normalize" method. 

Next we will find a subset of Genes that exhibit the most cell-to-cell variation in the dataset. Default in seurat is to find 2000 genes, this can however be changed. This genes will then be used for downstream analysis only. This speeds up the analysis and highlights the most important signals in the dataset and reducing the noise. 

2. Use the function `FindVariableFeatures()` to find these genes. Select `vst` as `selection.method`.   

Save the top 10 genes by running this command `top10 <- head(VariableFeatures(object), 10)`

3. Plot all the features and highlight the variable features in red, this is automatically done using the function `VariableFeaturePlot()`. 

4. Try to add the top10 gene labels to the plot by using `LabelPoints()`. Fill in the code below:

`plot1 <- ...(...)`
`LabelPoints(plot = plot1, points = ...)`

Now its time to scale the data as an pre-process step before PCA. 

5. Scale the data using `ScaleData()`. It will by default scale all genes in the dataset. 

***
### Next: [Dimensional reduction](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-VI:-Dimensional-Reduction-using-PCA)
### Previous: [Quality control and filtering](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-III:-QC---quality-control-and-filtering)

***
_Developed by Vanja Börjesson, 2019._