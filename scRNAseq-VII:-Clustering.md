### Course: Gene expression analysis using R (F19H0049)
<hr>

Now it's time to cluster our cells. Seurat uses a graph-based method to cluster the cells based on the PCs you choose to use. Here, you can always go back and try with different number of PCs to get slightly different results. Depends on the biological question you have. More PCs might find rare subtypes of cells, but might also add some noise to your analysis. 

1. Start clustering your cells by creating the graph using the function `FindNeighbors()`, define how many dimensions you would like to use. 

2. Cluster your cells using `FindClusters()`. Here you also have to decide on what resolution to use. Normally setting the resolution between 0.4-1.2 in a dataset around 3k cells gives a good result. Lower resolution gives you fewer clusters and a higher resolution give you more clusters. Try with different parameters and look at the UMAP!

Visualize the clusters using non-linear dimensional reduction techniques tSNE and UMAP. 

3. Run `RunUMAP` using the same number of PCs as before. 

4. Plot using `DimPlot()`. Don't forget to specify the reduction method.

Q. What resolution do you think was the best one? And why?

***
### Next: [Differential Expression](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-VIII:-Differential-Expression)
### Previous: [Dimensional reduction](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-VI:-Dimensional-Reduction-using-PCA)

***
_Developed by Vanja Börjesson, 2019._