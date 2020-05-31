_Course: Gene expression analysis using R (SC00034)_
<hr>

For this analysis we will be using the 9K brain-cells [dataset](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k) (download needs registration so we have prepared it below) from the E18 Mouse. The data was created by 10X.     
Get the folder filtered_gene_bc_matrices.tar.gz from the server under GenExp or from the [GU-box](https://gubox.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca). Put it in your folder of choice and then `tar xvzf` or `unzip` the folder.     

1. Read in the count data into R using the Seurat function `Read10X()`.     

2. Look at the data to see the structure and dimensions.

3. Create a Seurat object where counts and all metadata will be stored using `createSeuratObject()`. When creating the object, remove genes that are expressed in fewer than 3. cell, and remove cells that have less then 200 genes expressed. You can change the numbers if you want.   

4. Take a look at the object again. 

Q. How many genes and cells where removed?

***
### Next: [Quality control and filtering](https://github.com/bcfgothenburg/HT20/wiki/GEx-scRNAseq-III:-QC---quality-control-and-filtering)
### Previous: [Install and load packages](https://github.com/bcfgothenburg/HT20/wiki/GEx-scRNAseq-I:-Install-and-load-packages)
***
_Developed by Vanja Börjesson, 2019._