Here you can find the references where to download the datasets where we found the resources to create the regions/areas of interest/exclusion for the three species used in [our study](https://www.authorea.com/users/425076/articles/529987-fishing-for-dna-designing-baits-for-population-genetics-in-target-enrichment-experiments-guidelines-considerations-and-the-new-tool-superbaits?commit=2a87565550bd33cf57781798e19ae5b83dcfa1af):

## Atlantic salmon

* Reference genome can be found at [Lien et al., 2016](https://www.nature.com/articles/nature17164) and downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/assembly/GCF_000233375.1/). 

* Areas of exclusion: the RepeatMasker file can be downloaded from [NCBI](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/233/375/GCA_000233375.4_ICSASG_v2/), file name "GCA_000233375.4_ICSASG_v2_rm.out.gz". We downloaded it on November 2016. From this file we extracted the chromosome name (column 6), position_Begin and position_End (columns 7 and 8) within the chromosome and saved it for further use. 

* Regions of interest: these were genes of interest or regions with known Quantitative Trait Loci (QTL): 
> -Related to growth ([Baranski, Moen, & Våge, 2010](https://pubmed.ncbi.nlm.nih.gov/20525320/) and [Tsai et al., 2015](https://bmcgenomdata.biomedcentral.com/articles/10.1186/s12863-015-0215-y)

> -Susceptibility to pancreatic disease ([Gonen et al., 2015](https://pubmed.ncbi.nlm.nih.gov/25990876/)); or infectious pancreatic necrosis ([Houston et al., 2010](https://pubmed.ncbi.nlm.nih.gov/19935825/); [Houston et al., 2012](https://pubmed.ncbi.nlm.nih.gov/22702806/); [Moen, Baranski, Sonesson, & Kjøglum, 2009](https://pubmed.ncbi.nlm.nih.gov/19664221/); [Moen et al., 2015](https://pubmed.ncbi.nlm.nih.gov/26041276/))

> -Genes related to survival in the wild ([Besnier et al., 2015](https://www.nature.com/articles/hdy201515))

* Points of interest: mainly Single Nucleotide Polymorphisms of interest (SNPs) from: 
> -SNP chip can be downloaded from [Karlsson et al.(2011)](https://onlinelibrary.wiley.com/doi/10.1111/j.1755-0998.2010.02959.x)

> -List of SNPs identified as related to parasite-driven evolution in Atlantic salmon ([Zueva et al., 2014](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0091672));

> -Growth-related traits([Gutierrez, Yáñez, Fukui, Swift, & Davidson, 2015](https://pubmed.ncbi.nlm.nih.gov/25757012/); [Vasemägi, Kahar, & Ozerov, 2016](https://besjournals.onlinelibrary.wiley.com/doi/10.1111/1365-2435.12635)); 

> -Inmune-related areas [Kjærner-Semb et al., 2016](https://pubmed.ncbi.nlm.nih.gov/27515098/);

> -Hatchery-related environment or differentiation between wild/hatchery individuals ([Karlsson et al., 2011](https://pubmed.ncbi.nlm.nih.gov/21429178/); [Pritchard et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4999531/)).

> -Specific SNPs from SNP chips (e.g. [Karlsson et al., 2011](https://pubmed.ncbi.nlm.nih.gov/21429178/)), included the ones known to be linked to age of maturation at sea ([Barson et al., 2015](https://www.nature.com/articles/nature16062))

* Random areas: baits on this category were designed using the whole-genome excluding the masked regions.

## Atlantic cod

* Reference genome: we downloaded the latest reference genome of the species from [Tørresen et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-3448-x#)

* Areas of exclusion: we used the repeat dataset published as part of [Tørresen et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-3448-x#) and downloaded from [here](https://figshare.com/articles/dataset/Transcript_and_genome_assemblies_of_Atlantic_cod/3408247). In particular, we used the "gadMor2_annotation_complete.gff" file, where we selected all with "repeatmasker" and "repeatrunner" to identify all the repeats masked by MAKER based on a RepeatModeler library, plus all sequences in RepBase. 

* Regions of interest: 
> -Inversions: We extracted the positions (beginning and end) of the four known inversions in Atlantic cod that characterize the different ecotypes. We found this information in [Barney et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-3660-3) and [Kirubakaran et al., 2016](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.13592). [Barth et al., 2019](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.15010) provides a summary of the location of the four inversions (_i.e._ extracted from the paper: "LG01: positions 9,114,741–26,192,386; LG02: positions 18,609,260–23,660,985; LG07: positions 13,622,710–23,019,113; LG12 positions: 426,531–13,445,150"). 

> -Genes: gene regions within the inversions in Linkage Groups (LG) 01 ([Kirubakaran et al., 2016](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.13592)) and LG02, LG07 and LG12 (published in [Barney et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-3660-3)).


* Points of interest: 
> - We downloaded the SNP datasets e.g. from [Moen et al., 2008](https://bmcgenomdata.biomedcentral.com/articles/10.1186/1471-2156-9-18) and [Hubert et al.](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-11-191). We filtered the datasets following [Hemmer-Hansen et al., 2013](https://onlinelibrary.wiley.com/doi/full/10.1111/mec.12284). We also included SNPs from [Therkildsen et al., 2013](https://onlinelibrary.wiley.com/doi/full/10.1111/eva.12055).  

> - SNPs related to salinity which can be found in [Berg et al., 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4494048/) 

> - Sex-related locus SNPs described in [Star et al., 2016](https://www.nature.com/articles/srep31235).

* Random areas: these were designed using the inversion areas (see above) and the rest of the genome excluding the masked areas referred before.

## Tiger shark

* Transcriptome: we used the transcriptome kindly provided by the authors of [Swift et al., 2016](https://pubmed.ncbi.nlm.nih.gov/27296413/).

* Areas of interest: 
> - Regions containing genes of interest, selected based on the annotation of the transcriptome in Blast2Go ([Conesa et al. 2005](https://pubmed.ncbi.nlm.nih.gov/16081474/)); 

> - Regions with previously designed baits ([Manuzzi et al., 2021](https://assets.researchsquare.com/files/rs-334053/v1/dcb9de23-7377-42b6-a56a-abed5d0dcfd8.pdf?c=1631879705)).

* Points of interest: 
> - Regions containing previously identified SNPs in [Manuzzi et al., 2021](https://assets.researchsquare.com/files/rs-334053/v1/dcb9de23-7377-42b6-a56a-abed5d0dcfd8.pdf?c=1631879705); 

* Random areas: baits falling on these areas were designed using contigs larger than 200 bp.