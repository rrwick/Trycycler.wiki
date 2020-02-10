Now that you have reconciled sequences for each cluster, the next step is to partition your reads between these clusters. I.e. each read will be assigned to whichever cluster it best aligns and saved into a file for that cluster.

This step is run once for your entire isolate (i.e. not on a per-cluster basis).

Note that if you have only one cluster (e.g. you're working on a genome that only contains a chromosome but no plasmids) this step is not necessary (but harmless).


## Requirements


## Run Trycycler partition

This step takes your cluster directories as input, each of which must have the `02_all_seqs.fasta` file made by the previous step (Trycycler align).

Assuming you have deleted all of the bad cluster directories (i.e. the only cluster directories left are the good ones on which you've run Trycycler align), this command would do the trick:
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_* --reads reads.fastq
```

Note that the star in that command is a [glob](https://en.wikipedia.org/wiki/Glob_(programming)) which will expand to all the cluster directories. You could also explicitly list the cluster directories like this (assuming your good clusters are numbers 1, 7 and 8):
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_001 trycycler/cluster_007 trycycler/cluster_008 --reads reads.fastq
```

After it completes, each of the cluster directories should have a `4_reads.fastq` file which contains its share of the total reads.