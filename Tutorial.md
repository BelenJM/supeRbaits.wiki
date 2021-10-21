## Introduction

This is the tutorial describing how to work with _supeRbaits_ and create your bait sets. 

## Getting help

With the following command, you can get access to the main links where to find information about the functionalities of _supeRbaits_:
```
help("supeRbaits")
```
More comprehensive documentation is available here in this GitHub wiki. Further information and the background/guidelines to design the baits can be found in the manuscript describing the pipeline ([Jimenez-Mena et al., 2021](https://www.authorea.com/users/425076/articles/529987-fishing-for-dna-designing-baits-for-population-genetics-in-target-enrichment-experiments-guidelines-considerations-and-the-new-tool-superbaits)).

If you have further questions about the use of _supeRbaits_ or you want to report a bug, please contact us via GitHub, or post your questions in Issues in the GitHub. This way more users will benefit from the answers and discussion posted there.

## Preparing your input files

Check that you have the input files in the right format (see [here](https://github.com/BelenJM/supeRbaits/wiki/Types-of-Input-data) to check this).

## Giving a first try

_do_baits()_ is the main function of _supeRbaits_. This function has a set of different arguments that the user can use to create the set of baits. To start off, let's exemplify how to generate a sample of 10000 baits from the reference. To do this, we will make use of the arguments _n_ (number of total baits) and _n.per.seq_ (number of baits per sequence). For this tutorial, we will be using one of the examples of datasets described in the [manuscript](https://www.authorea.com/users/425076/articles/529987-fishing-for-dna-designing-baits-for-population-genetics-in-target-enrichment-experiments-guidelines-considerations-and-the-new-tool-superbaits). You can download these dataset examples from here. We will use the reference genome of the Atlantic cod ([Tørresen et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-3448-x#Sec40)) to design our baits.

Before we proceed, some clarifications. With the _n_ option, you can specify the overall number of total baits you would like to generate in your bait set. Your reference (the input to database) is usually a reference genome or transcriptome, or any other type of genomic information in FASTA format. Every two rows in the reference make reference to a contig or chromosome, or in supeRbaits terms, a sequence (the first line is usually the name of the sequence/contig/chromosome, that is introduced by '>', and the second line is the sequence). Within the dataset example (the reference genome of the Atlantic cod), the database consists on 23 linkage groups (LG). Note that when you assign _n.per.seq_, you are telling supeRbaits to generate _n_ number of baits that will be distributed around the sequences proportionally to the sequences’ size. In our example, those 23 LG will thus be supeRbaits' sequences over which supeRbaits will distribute the 10000 baits we want to create. 

This is done by:
```
do_baits(n=10000, n.per.seq=100, database = "name_reference_genome")

```


Note that if you plan to design more than 100000, we recommend that you divide the sequences in various sets for memory reasons (otherwise, supeRbaits could complain (or more importantly, your computer may crash!).

The argument n.per.seq indicates the number of baits that the user wants to include in each of the sequences of the FASTA input file, i.e. chromosome or alike. When possible, this argument will generate the same number of baits to all sequences. The argument min.per.seq will establish the minimum number of baits to be placed per each of those sequences. The default is 1.

Note: You cannot use n and n.per.seq simultaneously.
 
## Making different bait sets

## Playing with the tiling

## Filtering for GC content

## Final set of baits