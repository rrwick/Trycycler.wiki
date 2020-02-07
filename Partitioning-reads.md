Now that you have reconciled sequences for each cluster, the next step is to partition your reads between these clusters. I.e. each read will be assigned to whichever cluster it best aligns and saved into a file for that cluster.

This step is run once for your entire isolate (i.e. not on a per-cluster basis).

Note that if you have only one cluster (e.g. you're working on a genome that only contains a chromosome but no plasmids) this step is not necessary (but harmless).


## Requirements


## Run Trycycler partition

This step takes your cluster directories as input, each of which must have the `02_all_seqs.fasta` file made by the previous step (Trycycler align).

Assuming you are operating on clusters 1, 7 and 8, this command would do the trick:
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_0[178] --reads reads.fastq
```

Note that the brackets in that command are a [glob](https://en.wikipedia.org/wiki/Glob_(programming)) which will expand to the three different directories for the three clusters, so the command is equivalent to this:
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_01 trycycler/cluster_07 trycycler/cluster_08 --reads reads.fastq
```