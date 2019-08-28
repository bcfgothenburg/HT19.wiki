### Course: Gene expression analysis using R (F19H0049)
<hr>


All installed packages are saved in the same place, each one in a
separate folder. In the estrogen package folder there is a folder called
`extdata` where the Affymetrix data that we will use is stored. This is
where we will read our data, but not work with it.

1.  Use the function `system.file()` to locate this folder and save the
    path into a variable that you call `readdir`

<!-- end list -->

``` r
readdir <- system.file("extdata", package = "estrogen")
```

2.  Here you can choose one of 2 options:
    
    1.  In Rstudio create a new project with the option “new directory”,
        name the folder/project e.g. *Microarray*
    2.  Create a new folder on your computer where you will save this
        exercise. Use `setwd()` to set this folder to your current
        working directory.

3.  Open a new R-script file in R and save it in this directory.

4.  You can use the `dir()` function to look at what is in the current
    working directory. Also, you can use another file path as argument
    in `dir()` to look at another directory.
    
      - Use `dir()` to take a look at what files are in your current
        working directory.
      - Use `dir()` to see what files are in the “extdata” folder.

5.  All files with a .cel ending are data files, and the `targLimma.txt`
    file is our targets file.
    
      - Go to this directory in Windows Explorer/Finder (or a similar
        file manager on other operating systems) and open targLimma.txt
        in a text editor to see how it looks.

6.  Now use the `readTargets()` function to read the targets file, and
    save it as a variable called targets. The file is already in a nice
    format, so all you need to input is the path to the file (which you
    stored in the variable `readdir`) and the name of the targets file.
    Use the help file for `readTargets()` if you don’t know how to write
    the arguments.

<!-- end list -->

``` r
targets<-readTargets("targLimma.txt", path=readdir)
```

7.  Take a look your targets object to learn what information is
    included.

<!-- end list -->

``` r
targets
```

    ##            Name     FileName Target estrogen time.h
    ## low10-1  low10A  low10-1.cel neg10h   absent     10
    ## low10-2  low10B  low10-2.cel neg10h   absent     10
    ## high10-1  hi10A high10-1.cel est10h  present     10
    ## high10-2  hi10B high10-2.cel est10h  present     10
    ## low48-1  low48A  low48-1.cel neg48h   absent     48
    ## low48-2  low48B  low48-2.cel neg48h   absent     48
    ## high48-1  hi48A high48-1.cel est48h  present     48
    ## high48-2  hi48B high48-2.cel est48h  present     48

8.  We will now read all the data into R. Since we work with Affymetrix
    data we use
    <!--the `ReadAffy()` function from the `affy` package or-->
    `read.celfiles()` in the `oligo` package.
      - Read in the data using the <!-- `affy::ReadAffy()` or -->
        `read.celfiles()` function, and store it in an object called
        `rawData`. You will need to input a vector of filenames (using
        the `filenames` argument), the filenames vector need to be the
        full path to the files, to get this you can use
        `file.path(readdir,vector_of_filenames)` (replace
        `vector_of_filenames` with the correct
        vector)<!--and a path to the data files (using the celfile.path argument)-->.
      - By default the samples get the same names as the data files, but
        since you have a sample name vector in the targets data frame
        you can use this together with the `sampleNames` argument to
        give the samples proper names.

<!-- end list -->


***
### Next: [Quality control](https://github.com/bcfgothenburg/HT19/wiki/R-MA-IV:-Quality-control)  
### Previous: [Install and load packages](https://github.com/bcfgothenburg/HT19/wiki/R-MA-II:-Install-and-load-packages)
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT19/wiki/Gene-expression-using-R) 
***

_Developed by Arvid Sondén 2016_

_Revised by Maria Nethander 2017_

_Revised by Malin Östensson 2019_