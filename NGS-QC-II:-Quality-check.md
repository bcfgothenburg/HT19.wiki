### Course: Analysis-of-next-generation-sequencing-data (F19H0079)
<hr>

The first thing to do when you receive data is to check its quality and the composition of the sample. There are different tools for doing so, so let's try a couple.

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program
that generates general statistics from high throughput data (and pipelines). It creates an HTML 
report.

Create a directory called ``Fastq``

Within this directory, create a soft link to the samples you will be analyzing. Soft links are a special type of files that serve as a reference to another file or directory, this will avoid having several copies of the same data, saving space. Just have in mind that some programs do not work with soft links:

```
ln -s file1 link1
```

Create a directory called ``FastQC``

Run ``fastqc`` on your samples. (Remember that you can run any tool using ``-h`` to check how to run it):

```
$FASTQC_HOME/fastqc -h
```
Once you are done, inspect the ``html`` files and fill in this [table](https://docs.google.com/spreadsheets/d/14fhvwTuoLlJ3kkyyTQUgOBhed9Ugzh8COOuXxisKGu8/edit?usp=sharing).

As you noticed, it is a little tedious to inspect every output file one by one. [MultiQC](http://multiqc.info/) is a tool that summarizes different types of analysis into a single report.

Run ``$MULTIQC_HOME/multiqc -h`` to know how to run the tool. Run it and inspect the output file.


***
### Next: [QC III: Library composition](https://github.com/bcfgothenburg/HT19/wiki/NGS-QC-III:-Library-composition)
### Previous: [QC I: Intro](https://github.com/bcfgothenburg/HT19/wiki/NGS-QC-I:-Intro)

***

_Developed by Marcela Dávila, 2017._