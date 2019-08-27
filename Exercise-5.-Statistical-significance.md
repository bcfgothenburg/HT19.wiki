## Testing for statistical significance
Here we will be testing for statistical significance between conditions using the `pcr_test` function from the `pcr` package.  Use `?pcr_test` for more info.
In this exercise the `ct4` data set consisting of 48 samples will be used. It has two gene columns ref and target. The samples came from two groups as indicated in the grouping variable. The arguments reference_gene and reference_control are used to construct the comparison in a similar way they when the relative expression was calculated.
1.	Locate and save the filepath to ct4.csv from the pcr package using the `system.file()` function 

2.	Make grouping variable for the statistical tests between groups control and treatment, 12 of each.

3.	Run an initial analyze using the `pcr_test` function from the `pcr package` to find out the relative expression for the controls and treated samples, respectively. What is the relative expression of the controls and treated samples?

4.	**Now run the analyses with firstly the options t.test and secondly wilcox.test and note the difference in your report. Include in your report at least two examples of factors that affect when to use a t-test and when to use a Wilcox test.**  


5.	When using the t.test what does the estimate represent? 


6.	If you haven’t already done it, save your script for future use. Also check if you have enough comments that will help you understand the code later.

***
### Previous: [Standard curve & not 100% efficiency](https://github.com/bcfgothenburg/HT19/wiki/Exercise-4.-Standard-curve-quantification)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
