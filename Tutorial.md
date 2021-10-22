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

Before we proceed, some clarifications. With the _n_ option, you can specify the overall number of total baits you would like to generate in your bait set. Your reference (the input to database) is usually a reference genome or transcriptome, or any other type of genomic information in FASTA format. Every two rows in the reference make reference to a contig or chromosome, or in supeRbaits terms, a sequence (the first line is usually the name of the sequence/contig/chromosome, that is introduced by '>', and the second line is the sequence). Within the dataset example (the reference genome of the Atlantic cod), the database consists on 23 linkage groups (LG). With the _n_ option, the baits will be distributed around the sequences proportionally to the sequences’ size.

```
do_baits(n=10000, database = "name_reference_genome")
```
In our example, those 23 LG will thus be supeRbaits' sequences over which _supeRbaits_ will distribute the 10000 baits we want to create. 

If we want to establish the minimum number of baits to be placed per each of those sequences we can use the _min.per.seq_ argument. The default is 1. 
```
do_baits(n=10000, min.per.seq=50, database = "name_reference_genome")
```

You can also specify a number of baits to generate per sequence (_n.per.seq_). You cannot use _n_ and _n.per.seq_ simultanously. When possible, the _n.per.seq_ argument will generate the same number of baits to all sequences. This is done by:
```
do_baits(n.per.seq=100, database = "name_reference_genome")
```

Note that if you plan to design more than 100000, we recommend that you divide the sequences in various sets for memory reasons (otherwise, _supeRbaits_ could complain (or more importantly, your computer may crash!).

## First look at the output

_supeRbaits_ provides an output with the bait number and the bait type, that will let you know if the designed sequence is a “random”, “target” or “region” bait. For now, all the baits we have generated are under the category "random", because we have not used the other arguments for exclusion or desired areas. The output of _supeRbaits_ is a summary of the elements of the bait, e.g start and end position (in base pairs; i.e. bait_start and bait_stop); the length of the bait (_bait_seq_size_); counts of each nucleotide type (_no_A_; _no_T_; _no_G_; _no_C_), unknown bases (_no_UNK_), counts of AT (_no_AT_) or GC (_no_GC_) and percentage of GC content (_pGC_).

## Generating different bait sets

## Playing with the tiling and the proportion of baits
Tiling allows you to include more coverage on a specific region, as you can add design more than 1 bait in one specific area. For specific regions or targets that you are interested in (_i.e._ regions: specific areas of the genome that we really want to include in our bait set because of their high interest for the study; targets: typically one base-pair or nucleotide that contain a Single Nucleotide Polymorphisms (SNP) where you know their position at the genomic database), you have the opportunity to include tiling using the argument _regions.tiling_ (for the regions: areas of interest) and _targets.tiling_ (for the targets: SNPs or single nucleotides of interest). You can also define the proportion of baits from the total baits (_n_) that you want to be designed in these regions/targets, using the argument _regions.prop_ (for regions) and _targets.prop_ (for targets). If the percentage of each type of regions and targets of interest does not amount to 100%, _supeRbaits_ will fill the remaining baits with randomly-placed baits along the genome (always avoiding the exclusion zones). 

If you want to use this option, you need to provide an input file for the argument regions. The input file corresponds to three columns of a BED file, i.e. Chromosome_name \t start_bp \t end_bp\n

## Filtering for GC content

## Final set of baits