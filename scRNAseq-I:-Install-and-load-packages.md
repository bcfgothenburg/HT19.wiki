### Course: Gene expression analysis using R (F19H0049)
<hr>


# scRNAseq I: Install and load packages

There are many software packages for analyzing single cell RNA data; Monocle, Scanpy, SLICER, slingshot, and many more. The software we will use today is the most common one, Seurat. Seurat takes a count matrix as input and uses several statistical methods to perform clustering and differential expression on the data.

1. First you have to load the packages `dplyr` and `Seurat` using the `library()` function.    

2. Of you don't have them go ahead and install them using `install.packages()`. 

3. Check that you have the correct version of Seurat, should be 3.something. To do this you can run `sessionInfo()`

***
### Next: [Load dataset](https://github.com/bcfgothenburg/HT19/wiki/scRNAseq-II:-Load-dataset)   
### Home: [Go back](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)

***
_Developed by Vanja Börjesson, 2019._