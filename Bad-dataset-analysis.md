## Trycycler cluster

To begin, I ran Trycycler cluster on the assemblies:
```bash
trycycler cluster --reads reads.fastq.gz --assemblies assemblies/*.fasta --out_dir trycycler
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/bad_dataset/cluster.txt).

A whopping 69 clusters were made, and the tree looks hideous:
<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/demo_outputs/bad_dataset/tree.png" alt="Bad dataset tree" width="60%"></p>




## Final thoughts

This dataset was a bit of a trick – it's unusable rubbish.