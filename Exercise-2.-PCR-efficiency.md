## PCR efficiency 
In this exercise we are going to look at the efficiency of the PCR reaction. Many calculations assume a 2-fold increase (100% efficiency) each cycle, but is it really 100%? 
First calculate it using the built in function and after that manually using the `lm() `function in R. Is there any differences? 
1.	Use the `pcr_assess` function from `pcr ` package. Type `?pcr_assess` for more info. 

2.	Locate and save the file path to a variable using the `system.file()` function 
`fl <- system.file(“extdata”, “ct3.csv”, package = “pcr”)`

3.	Read in the data to an object 

4.	Make a vector of RNA amounts for the standard curve, 3 each of the following values 1, .5, .2, .1, .05, .02, .01. 

5.	Calculate amplification efficiency using the standard curve option.

9.	**As you remember from the lectures the value of the amplification efficiency is given by E=10^(−1/slope) -1. What is the slope and the efficiency for c_myc? Include the values in your report.**

10.	Now use the `lm()` function in R and calculate the slope and the efficiency for c_myc. What are they? Hint! Something need to be transformed. 
***
### Next: [PCR efficiency visually](https://github.com/bcfgothenburg/HT19/wiki/Exercise-3.-PCR-efficiency-visually) 
### Previous: [Relative quantification](https://github.com/bcfgothenburg/HT19/wiki/Exercise-1.-Relative-quantification)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
