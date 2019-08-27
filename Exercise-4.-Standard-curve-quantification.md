## Calculate standard amounts and error when not 100% PCR efficiency
When using the `ct3` dataset we saw that the slope and intercept deviated from the 100% PCR efficiency slope we learned at the lectures. Now we are going to recalculate Exercise 1 with the slope and intercept we got in exercise 2.  
1.	Save the output of exercise 2 to an object and use `str()` to see how you extract the slopes and intercept. Save them to slope and intersect, respectively.

2.	Redo exercise 1 with the extra options `method = “relative_curve” `, to use the real values for the PCR efficiency and not the assumed 100% efficiency.  Hint use `?pcr_analyze` to figure out how.

3.	**Does the result differ from Exercise 1? If so how?**

***
### Next: [Statistical significance](https://github.com/bcfgothenburg/HT19/wiki/Exercise-5.-Statistical-significance) 
### Previous: [PCR efficiency visually](https://github.com/bcfgothenburg/HT19/wiki/Exercise-3.-PCR-efficiency-visually)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R)
