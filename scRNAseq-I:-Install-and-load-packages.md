### Course: Gene expression analysis using R (F19H0049)
<hr>

The aim of this exercise is for you to get an understanding of and practice in analyzing scRNA seq data. 

Write a short report on what you did in this exercise. Briefly describe and motivate every step including what parameters you used for filtering, clustering etc. Include figures to explain your arguments and conclusions. You do not need to answer and include the questions from exercise in the report. However, they might give you a better understanding of the analysis.          

There are many software packages for analyzing single cell RNA data; Monocle, Scanpy, SLICER, slingshot, and many others. The software we will use today is one of the most common one, Seurat. Seurat takes a count matrix as input and uses several statistical methods to perform clustering and differential expression on the data. This practical is partly based on the Satija Lab tuturial [Seurat Vignette](https://satijalab.org/seurat/vignettes.html).

1. First you have to load the packages `dplyr` and `Seurat` using the `library()` function.    

2. Of you don't have them go ahead and install them using `install.packages()`. 

3. Check that you have the correct version of Seurat, should be 3.something. To do this you can run `sessionInfo()`

***
### Next: [Load dataset](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-II:-Load-dataset)   
### Home: [Go back](https://github.com/bcfgothenburg/HT19/wiki/R-scRNAseq)

***
_Developed by Vanja Börjesson, 2019._