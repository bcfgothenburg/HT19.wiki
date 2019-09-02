### Course: Gene expression analysis using R (F19H0049)
<hr>

New its time to reduce the dimensions on the scaled data and visualize the data.  

1. Use `RunPCA()` with default settings to reduce the dimensions. 

2. Print the top 2 genes for the first 8 PCs. Fill in code below. 

`print(neuron[["..."]], dims = 1:..., nfeatures = ...)`

3. Make a Dim-Plot using `DimPlot()` and specify `redutcion` method. 

You can also visualize the PCs by plotting a heat map for every PC. 

4. Make a heat map by using `DimHeatmap()`. Plot the first 9 PCs and set `cells = 500` to speed up the analysis.  


Now its time to determine how many PCs to use for downstream analysis. To many PCs ads more noise to the data, and to few do not give as enough information. One way of deciding how many PCs to use is by making an elbow plot which shows the how many standard variations that is explained in every PC. 

5. Plot an elbow plot using function `ElbowPlot()`.

Q. How many PCs would you decide to continue with?


***
### Next: [Clustering](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-VII:-Clustering)
### Previous: [Normalization and scaling](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-V:-Normalize-and-scale-the-data)

***
_Developed by Vanja Börjesson, 2019._