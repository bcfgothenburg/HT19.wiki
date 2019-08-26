_Course: HT19 Unix with applications to next generation sequencing data (SC00025)_

***

**Let's practice some commands**


First copy files used for exercises:

```
cp /home/marcela/unix/files/day2.tar .
```
extract the files in the archive

```
tar -xvf day2.tar
```

## cat and redirection

Q1. What is the command to use if you were to combine the contents of the file **``S1.vcf``** and the file **``S2.vcf``** into one new file with the name **``all.txt``** ?

Q2. What is the command to use if you want to append to the file **``all.txt``** the contents of the file **``S3.vcf``**?

## grep

Q3. You want to know if the SNP ``rs17098198`` is in the file **``ADK.snp.vcf``**. What is the command to use?

Q4. How many header lines (those starting with #) are there in the file **``ADK.snp.vcf``**?

Q5. In how many lines does the word ``PASS`` (which means the variant passed a set quality filter) occur in the file **``S1.vcf``**?

Q6. What files in your directory contains the position ``862389``? How do you write the command? 

## cut

Q7. Extract the 4th and 5th fields of the file **``S2.vcf``** and save these in a new file. What is the command used?

Q8. Suggest a command to extract the first column from the comma-separated file **``dat2.txt``**

## sort

Q9. What is the command to sort the file **``Fly_B.counts``** numerically by the positions in column 2?

Q10. What is the command to sort the lines of the **``Homo_sapiens.chr10.gtf``** file, based on the information in the column showing strand +/- ? Save the sorted lines in a new file.

## uniq

Q11. See exercise 10. For the exons in the file created, extract the strand column and use it to answer the question: how many exons are on the plus and minus strands, respectively?

## find

Q12. Suggest a command to find all files in your directory with the extension **``.txt``**, using **find**.

Q13. When would you prefer to use the above **find** command instead of the command  **``ls *.txt``**?

## comm

Q14. Write a command that outputs the gene-names that are found in both the files **``genelist.txt``** and **``genelist2.txt``**

Q15. Write a command that outputs the gene-names that are unique to **``genelist2.txt``**

## sed

Q16. What is the command to change all ``+`` to ``pos`` and ``-`` to ``neg`` from **``Fly_B.counts``**?

Q17. What is the command to change all ``science`` instances in **``science.txt``**, regardless of its case, to ``SCIENCE``?

## A combination of commands and piping

Q18. Examine again the file **``Homo_sapiens.chr10.gtf``**. How many different types of transcripts are there (field 2)? How many lines are annotated ``lincRNA``?

Q19. What is the command to extract the accession codes _(like AY156735.1 in the line ">gi|24209941|gb|AY156735.1| HIV-1 clone P2.BCM.RT from USA reverse transcriptase (pol) gene, partial cds")_ from the file **``rt.fa``**?

Q20. Change all mutations in chrX and chrY in **``S1.vcf``** to chr23 and chr24, saving it to a new file, what command line did you use?

Q21. Add a "#" to every empty line in **``rt.fa``**. How many did you added? 

Q22. Select all ``UTR`` regions from the ``ADK`` gene that are in **``Homo_sapiens.chr10.gtf``**. Modify the output so you only display the chromosome, start, end, gene_id and transcript_name. Append the output to the file you created under Q18

Q23. What is the most used word in **``science.txt``**?

***
### Next: [Unix III: Warm up exercises](https://github.com/bcfgothenburg/HT19/wiki/Unix-III:-Warm-up-exercises) 
### Previous: [Unix I: Command line first steps](https://github.com/bcfgothenburg/HT19/wiki/Unix-I:-Command-line-first-steps) 
***

_Developed by Katarina Truvé, 2018._
_Modified by Marcela Dávila, 2019._