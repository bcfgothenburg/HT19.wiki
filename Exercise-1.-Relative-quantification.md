## Relative quantification using the ΔΔCT method
In this exercise we are going to analyze expression of a target gene c-myc, normalized by a control GAPDH, in Kidney samples relative to the brain samples to get the relative quantification using the using the ΔΔCT method. The example data contains the CT values of two genes from 12 different samples.

1.	Open RStudio (or RGui), create and save a new script.

2.	Install and load the package `pcr` from CRAN with the code
`install.packages(“pcr”) `

3.	Load the installed package with the function `library()`

4.	Locate and save the filepath to a variable for the raw ct data using the `system.file()` function 

`fl <- system.file(“extdata”, “ct1.csv”, package = “pcr”) `

5.	Read in the data

`ct1 <- readr::read_csv(fl) # or use ct1<-read.csv(fl) `


6.	Add a grouping variable for the brain and kidney samples (required for the following analyze).

`group_var <- rep(c(“brain”, “kidney”), each = 6) `

7.	Use the pcr_analyze function from the `pcr` package to calculate the relative expression. Use `?pcr_analyze ` for more info. The input includes the CT value of c-myc in kidney and brain samples, which will be normalized to the control GAPDH. 

` pcr_analyze(ct1,
                   group_var = group_var,
                   reference_gene = “GAPDH”,
                   reference_group = “brain”) `
  
8.	**Look at the result table. What is the relative expression of c-myc in the kidney relative to the brain? What assumption about the PCR efficiency have been made for these calculations? Add the answers to your report.**
***
### Next: [PCR efficiency](https://github.com/bcfgothenburg/HT19/wiki/Exercise-2.-PCR-efficiency) 
### Previous: [Getting Started](https://github.com/bcfgothenburg/HT19/wiki/qPCR-Exercises:-Getting-Started)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
