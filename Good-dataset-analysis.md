## Trycycler cluster

To begin, I ran Trycycler cluster on the assemblies:
```bash
trycycler cluster --reads reads.fastq.gz --assemblies assemblies/*.fasta --out_dir trycycler
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/good_dataset/cluster.txt).

Four clusters were made, the first of which seems to be the the chromosome (10 contigs, one from each input assembly) and the second cluster (six contigs) seems to be the plasmid. Clusters 3 and 4 are singletons with only one contig each, both from assembly B.

Looking at the tree helps to see what happened here. Clusters 3 and 4 are both near cluster 2, implying that they share a lot of _k_-mers in common with the plasmid. I would therefore conclude that they are fragmented/incomplete versions of the plasmid, i.e. assembly B botched the plasmid sequence.

I would like to keep clusters 1 and 2 but not 3 and 4, so I rename the bad ones to get them out of the way:
```bash
mv trycycler/cluster_003 trycycler/bad_cluster_003
mv trycycler/cluster_004 trycycler/bad_cluster_004
```
Prefixing the clusters with `bad_` will allow me to later glob for all good clusters with `trycycler/cluster_*`. Alternatively, you could just delete the directories.



## Trycycler reconcile – cluster 1

I then ran Trycycler reconcile on the first (chromosomal) cluster:
```bash
trycycler reconcile --reads reads.fastq.gz --cluster_dir trycycler/cluster_001
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/good_dataset/cluster_1_reconcile_1.txt).

The initial check and circularisation steps did well, but there was a problem with the final alignments. Contig `F_utg000001c` had a markedly lower identity to the other contigs, indicating that something is terribly wrong in its sequence. I can also see that the circularised version of `F_utg000001c` is about 25 kbp longer than the other sequences, so perhaps it contains some sort of erroneous duplication.

I then removed this bad sequence:
```bash
mv trycycler/cluster_001/1_contigs/F_utg000001c.fasta trycycler/cluster_001/1_contigs/F_utg000001c.fasta.bad
```
Adding `.bad` to the end of the sequence name excludes it, as Trycycler grabs all `*.fasta` files in the `1_contigs` directory. Alternatively, you could just delete the file.

I then ran Trycycler reconcile again:
```bash
trycycler reconcile --reads reads.fastq.gz --cluster_dir trycycler/cluster_001
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/good_dataset/cluster_1_reconcile_2.txt).

This time it completed without error and everything looks good!



## Trycycler reconcile – cluster 2

I then ran Trycycler reconcile on the first (chromosomal) cluster:
```bash
trycycler reconcile --reads reads.fastq.gz --cluster_dir trycycler/cluster_002
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/good_dataset/cluster_2_reconcile_1.txt).
