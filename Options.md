Quick overview and description of the options that can be used within the toolbox of _supeRbaits_ (see Table 1 in [Jimenez-Mena et al., 2021](https://www.authorea.com/users/425076/articles/529987-fishing-for-dna-designing-baits-for-population-genetics-in-target-enrichment-experiments-guidelines-considerations-and-the-new-tool-superbaits)):

_supeRbaits_ contain two functions: _do_baits()_ and _blast_baits()_

## Function _do_baits()_

The arguments for _do_baits()_ are:
| Argument     | Description |
| ----------- | ----------- |
| _n_    | Total number of desired baits      |
| _size_  | Length (in bp) of each bait       |
| _database_ | Genomic reference     |
| _n_per_seq_  | Number of baits per each sequence in the database (e.g. chromosome, scaffold, etc.)       |
| _min_per_seq_  | Minimum number of baits per each sequence in the database (e.g. chromosome, scaffold, etc.)       |
| _exclusions_  | Areas of the database to exclude     |
| _regions_  | Specific areas of the database to include        |
| _targets_ | Specific points of the database to include (e.g. SNPs)      |
| _regions.tiling_ | Choice of tiling for baits allocated in regions      |
| _targets.tiling_ | Choice of tiling for baits allocated in targets      |
| _regions.prop_ | Proportion of baits allocated in regions      |
| _targets.prop_ | Proportion of baits allocated in targets      |
| _seed_ | Seed to be set for a repeatable set of baits    |
| _restrict_ | Areas of the database to restrict the baits to     |
| _gc_ | Wished range of the proportion of the nucleotides G and C within the bait area     |
| _force_ | Option to request a very large number of baits to be generated     |

## Function _blast_baits()_

The arguments for _blast_baits()_ are:
| Argument     | Description |
| ----------- | ----------- |
| _x_    | The input of _blast_baits(), which corresponds to the output from _do_baits()_      |
| _db_  | The database to blast the baits to       |
| _blastn_args_ | Additional parameters to pass to the blastn call     |
