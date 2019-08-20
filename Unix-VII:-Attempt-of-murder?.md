_Course: HT19 Unix with applications to next generation sequencing data (SC00025)_

***

**In this exercise you will do a phylogenetic analysis to determine if there is
enough evidence to support an attempt of murder. The data and the whole story can be
found in this [article](http://www.ncbi.nlm.nih.gov/pubmed/12388776). You will also practice how to install some software**

![tree](https://github.com/bcfgothenburg/HT17/blob/master/tree.PNG)

Copy the ``rt.fa`` file from ``/home/marcela/unix/files``, this contains HIV sequences from the RT gene (reverse
transcriptase). Each sequence reflects the origin of the clone:

```
 - P = patient
 - V = victim
 - LA = Lafayette area (a suburb somewhere in the USA)
```

The first thing we need to do is to install [Clustalw2](http://clustal.org/download/current/), a program that will help us
to align the sequences, so we can identify any differences. Google for it and download installation package ``clustalw-2.1.tar.gz``, you can manually download it to your computer or:

```
wget http://clustal.org/download/current/clustalw-2.1.tar.gz
```
Uncompress the file and go into the newly uncompressed directory:

```
tar xvzf clustalw-2.1.tar.gz
cd clustalw-2.1
```

Read the README file, where usually instructions for installing the program are saved.
(For some programs there is a INSTALL file):

```
more README
```

After having an idea of how the installation should be done, type the following::

```
./configure --prefix=/path_to_where_you_want_to_install_clustalw2/clustal-omega-1.2.1
  make
```

We use ``--prefix`` here because we don't have permissions in this server to make global installations, so we are installing the program in our directory.

If you inspect ``src/``, you will see that the ``clustalw2`` executable will be there ready to be used:

```
src/clustalw2 -help
```

It is convenient to have all the executables under the same roof (aka under ``bin``). But, since ``clustalw2``
is already installed in this server, you can go ahead and use the global installation by just typing:

```
clustalw2 -help
```

There are a lot of
flags you can use to fine tune your analysis. This is quite common for most of the
bioinformatics tools. For this exercise you can run the program using only the
``-INFILE`` flag. 

Once you have run the tool, you will get an alignment file: ``rt.aln``. 

Have a look at the file. You will notice that it is a little difficult to make any conclusions, so let's look at the data in a more graphic way. In this case, we will use ``figtree``:

```
java -jar /home/marcela/bin/figtree.jar &
```

Open the dendogram: ``rt.dnd`` within FigTree. Now you have a phylogenetic representation of the analyzed samples (how they are related genetically). 

However it is still a little difficult to interpret due to the sample names. Let's modify the name of the sequences in the original file (``rt.fa``), from:

```
>gi|24209939|gb|AY156734.1| HIV-1 clone P1.BCM.RT from USA reverse transcriptase (pol) gene, partial cds
```
to:

```
>P1.BCM.RT
```

Save the modified sequences into a file and run again ``clustalw2``. Open the corresponding dendogram
in ``FigTree``.

>**Q1. Is there any evidence that the defendant was guilty?**

***

### Previous: [Unix VI: Disease causing mutations](https://github.com/bcfgothenburg/HT19/wiki/Unix-VI:-Disease-causing-mutations) 
### Home: [Unix with applications to next generation sequencing data](https://github.com/bcfgothenburg/HT19/wiki/Unix-with-applications-to-next-generation-sequencing-data) 


***

Developed by Marcela Dávila, 2018.