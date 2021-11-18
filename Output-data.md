supeRbaits provides an output with the bait number and the bait type, that will let you know if the designed sequence is a “random”, “target” or “region” bait. For now, all the baits we have generated are under the category "random", because we have not used the other arguments for exclusion or desired areas. The output of supeRbaits is a summary of the elements of the bait, e.g start and end position (in base pairs; i.e. bait_start and bait_stop); the length of the bait (bait_seq_size); counts of each nucleotide type (no_A; no_T; no_G; no_C), unknown bases (no_UNK), counts of AT (no_AT) or GC (no_GC) and percentage of GC content (pGC).

To visualize the output, you can first store the output from supeRbaits under a specific name, and then you can manipulate it and see the different parts: baits, excluded_baits and input.summary:

# we store the output under the name "hello_baits"
```
hello_baits <- do_baits(n.per.seq=100, database = "ICSASG_v2_tutorial.fa")

# the output consists on different parts:
hello_baits$baits
hello_baits$excluded_baits
hello_baits$input.summary
```
The output stored under "$baits" contains the characteristics of each bait per sequence/chromosome/scaffold. Under "$excluded_baits" one can find a list of the baits that have been discarded (due to the thresholds we have set, e.g. GC content, see below). Under "$input.summary" it is possible to recall the information from the run and datasets (i.e. a summary of the sequence/chromosome/scaffold lengths, the different input files, and the size of desired bait).