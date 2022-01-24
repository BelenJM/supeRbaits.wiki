supeRbaits provides an output with different information stores in different objects. To visualize the output, you can first store the output from supeRbaits under a specific name, and then you can manipulate it and see the different parts: baits, excluded_baits and input.summary:

Let's give an example by running a simple run in _supeRbaits_:
```
# we store the output under the name "hello_baits"
hello_baits <- do_baits(n.per.seq=100, database = "ICSASG_v2_tutorial.fa")

# the output consists on different parts:
hello_baits$baits
hello_baits$excluded_baits
hello_baits$input.summary
```

The output stored under '$baits' contains the characteristics of each bait per sequence/chromosome/scaffold. Under '$excluded_baits' one can find a list of the baits that have been discarded (due to the thresholds we have set, e.g. GC content, see below). Under '$baits' one can access the baits that have been generated under each sequence/chromosome/scaffold. If regions or targets have been specified, we would be able to see the type of bait for each bait (e.g. if it is a 'random', 'target' or 'region' bait); otherwise, all the baits will appear under the category 'random'. The output of '$baits' also contains a summary of the elements of the bait, e.g start and end position (in base pairs; i.e. bait_start and bait_stop); the length of the bait (bait_seq_size); counts of each nucleotide type (no_A; no_T; no_G; no_C), unknown bases (no_UNK), counts of AT (no_AT) or GC (no_GC) and percentage of GC content (pGC).

Under '$input.summary' it is possible to recall the information from the run and datasets (i.e. a summary of the sequence/chromosome/scaffold lengths, the different input files, and the size of desired bait).

If running the _blast_baits()_ function, an extra column ('n_matches') will be generated to the supeRbaits output under '$baits'. This column refers to the number of times that each bait has blasted the reference indicated in the function. Through the output of this column, the user can decide which baits they want to keep depending on their filtering criteria or research question.