## Trycycler cluster

To begin, I ran Trycycler cluster on the assemblies:
```bash
trycycler cluster --reads reads.fastq.gz --assemblies assemblies/*.fasta --out_dir trycycler
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster.txt).

This is an extremely clean result: every input assembly had two contigs with one going into cluster 1 and the other going into cluster 2. The two resulting clusters both look legit!



## Trycycler reconcile

I then ran Trycycler reconcile on each cluster:
```bash
trycycler reconcile --reads reads.fastq.gz --cluster_dir trycycler/cluster_001
trycycler reconcile --reads reads.fastq.gz --cluster_dir trycycler/cluster_002
```
Which produced [this output for cluster 1](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_1_reconcile.txt) and [this output for cluster 2](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_2_reconcile.txt).

Once again, a very clean result. Some contigs needed a little bit of sequence added/removed to circular them and others were already circular. The final checks (pairwise identities and maximum indels) look very clean for both clusters. This tells me that every contig sequence is solid – I didn't need to exclude any contigs and re-run Trycycler reconcile.



## Trycycler MSA, partition and consensus

The remaining steps are more hands-off. First running Trycycler MSA for each cluster:
```bash
trycycler msa --cluster_dir trycycler/cluster_001
trycycler msa --cluster_dir trycycler/cluster_002
```
([cluster 1 MSA output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_1_msa.txt) and [cluster 2 MSA output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_2_msa.txt))

Then Trycycler partition:
```bash
trycycler partition --reads reads.fastq.gz --cluster_dirs trycycler/cluster_*
```
([partition output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/partition.txt))

Then Trycycler consensus on each cluster:
```bash
trycycler consensus --cluster_dir trycycler/cluster_001
trycycler consensus --cluster_dir trycycler/cluster_002
```
([cluster 1 consensus output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_1_consensus.txt) and [cluster 2 consensus output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/great_dataset/cluster_2_consensus.txt))

All of these steps ran without any problem!

I then concatenated each cluster's consensus into a single FASTA for the genome:
```bash
cat trycycler/cluster_*/7_final_consensus.fasta > assembly.fasta
```



## Final thoughts

This dataset required no manual intervention needed and thus represents the easiest possible case for running Trycycler. The high quality of the input reads also meant that the final assembly was quite accurate: no errors in the plasmid and only a few homopolymer-length errors in the chromosome.