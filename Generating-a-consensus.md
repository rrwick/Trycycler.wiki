## Requirements

Before this step, you'll need to have run the previous ones. If your cluster directories contain `2_all_seqs.fasta`, `3_msa.fasta` and `4_reads.fastq` files, you should be ready!



## Concept

The final step of Trycycler is to generate a consensus contig sequence for each cluster. It does this by aligning the reads to each of the contig sequences and computing per-base scores across the contigs. It then makes a consensus sequence built from the highest-scoring sequences in the contigs.



## Running Trycycler consensus

The Trycycler consensus command must be run separately for each of your good clusters.

Assuming your trycycler output directory is `trycycler` and your good clusters are numbers 1, 7 and 8, these are the commands you would run:
```
trycycler consensus --cluster_dir trycycler/cluster_001
trycycler consensus --cluster_dir trycycler/cluster_007
trycycler consensus --cluster_dir trycycler/cluster_008
```

This `--plot_qual` option will make Trycycler save per-base quality plots to a `plots` subdirectory in the cluster. This is option and can be removed if you don't care to look at the plots.

When finished, you should have a `7_final_consensus.fasta` file in each of your cluster directories. If you have multiple clusters, you could combine their consensus sequences into a single FASTA file like this:
```
cat trycycler/cluster_*/7_final_consensus.fasta > trycycler/consensus.fasta
```