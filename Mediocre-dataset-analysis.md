## Trycycler cluster

To begin, I ran Trycycler cluster on the assemblies:
```bash
trycycler cluster --reads reads.fastq.gz --assemblies assemblies/*.fasta --out_dir trycycler
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/mediocre_dataset/cluster.txt).

There were nine clusters, but everything but the first two only contain a single contig. Here's the tree:
<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/demo_outputs/mediocre_dataset/tree.png" alt="Mediocre dataset tree" width="60%"></p>

I therefore conclude that cluster 1 is the chromosome and cluster 2 is the plasmid. All other clusters look like junk so I get rid of them:
```bash
mv trycycler/cluster_003 trycycler/bad_cluster_003
mv trycycler/cluster_004 trycycler/bad_cluster_004
mv trycycler/cluster_005 trycycler/bad_cluster_005
mv trycycler/cluster_006 trycycler/bad_cluster_006
mv trycycler/cluster_007 trycycler/bad_cluster_007
mv trycycler/cluster_008 trycycler/bad_cluster_008
mv trycycler/cluster_009 trycycler/bad_cluster_009
```
Prefixing the clusters with `bad_` will allow me to later glob for all good clusters with `trycycler/cluster_*`. Alternatively, you could just delete the directories.
