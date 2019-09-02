### Course: Gene expression analysis using R (F19H0049)
<hr>

When you are satisfied with the clusters you have, then it's time to do differential expression. You can find marker genes for one cluster compared to another, but also for one clusters compared to all the other clusters. 

1. Perform differential expression analysis using the function `FindMarkers()`. Start by comparing two clusters, then do it for all clusters at the same time using `FindAllMarkers()` and assign it to `neuron.markers`. Add `only.pos = TRUE, min.pct = 0.25, logfc.threshold = 0.001` to speed up the analysis. 

2. take a look at the 2 top markers for every cluster `top10 <- neuron.markers %>% group_by(cluster) %>% top_n(n = 10, wt = avg_logFC)`

3. Visualize the expression of some of these genes using `VlnPlot()`, `FeaturePlot()` and `DotPlot()`.

4. Do a heat map using `DoHeatMap()` describing the expression for the top10 genes of each cluster. The features will be `top10$gene`

Q1 Do any of your cluster correspond to a specific cell type? 


Well done everyone! Now you have a good understanding about what information you can get from singe-cell RNA-seq.

***
### Home: [scRNAseq](https://github.com/bcfgothenburg/HT19/wiki/R-scRNAseq)
### Previous: [Clustering](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-VII:-Clustering)

***
_Developed by Vanja Börjesson, 2019._