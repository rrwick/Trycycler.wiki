## Requirements

Before this step, you'll need to have completed the previous step ([[multiple sequence alignment]]) for each of your good clusters. You'll also need the same long-read set you used in the previous steps.



## Concept

Now that you have reconciled sequences for each cluster, the next step is to partition your reads between these clusters. I.e. each read will be assigned to whichever cluster it best aligns and saved into a file for that cluster.

This step is run once for your entire isolate (i.e. not on a per-cluster basis).

Note that if you have only one cluster (e.g. you're working on a genome that only contains a chromosome but no plasmids) this step is not necessary (but harmless).



## Running Trycycler partition

This step takes your cluster directories as input, each of which must have the `02_all_seqs.fasta` file made by the previous step (Trycycler reconcile).

Assuming you have deleted all of the bad cluster directories (i.e. the only cluster directories left are the good ones on which you've run Trycycler reconcile), this command would do the trick:
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_* --reads reads.fastq
```

Note that the star in that command is a [glob](https://en.wikipedia.org/wiki/Glob_(programming)) which will expand to all the cluster directories. You could also explicitly list the cluster directories like this (assuming your good clusters are numbers 1, 7 and 8):
```
trycycler-runner.py partition --cluster_dirs trycycler/cluster_001 trycycler/cluster_007 trycycler/cluster_008 --reads reads.fastq
```



## Settings

Trycycler partition has the following parameters you can adjust:
* `--min_aligned_len`: reads with less than this many bases aligned (default = 1000) will be ignored.
* `--min_read_cov`: reads with less than this percentages of their length covered by alignments (default = 90.0) will be ignored.
* `--threads`: this is how many threads Trycycler will use for read alignment. It will only affect the speed performance, so you'll probably want to use as many threads as you have available.



## Output

After Trycycler partition completes, each of the cluster directories should have a `4_reads.fastq` file which contains its share of the total reads.



## Subsampling reads

If any of your clusters have a particularly large number of reads, you may want to subsample them at this point. This is entirely optional and will only serve to save time in the next step (Trycycler consensus).

For example, imagine you have a cluster which contains 2.5 Mbp contigs and have 5 Gbp of reads. That equates to about 2000× coverage, a fairly excessive amount which will make Trycycler consensus take a long time to finish. You could use a long-read QC tool like [Filtlong](https://github.com/rrwick/Filtlong) to reduce this to 1 Gbp of reads (which is 400× coverage – still a lot). You can then replace the `4_reads.fastq` file in the cluster directory with your subsampled read set.
