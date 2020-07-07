## Trycycler cluster

To begin, I ran Trycycler cluster on the assemblies:
```bash
trycycler cluster --reads reads.fastq.gz --assemblies assemblies/*.fasta --out_dir trycycler
```
Which produced [this output](https://github.com/rrwick/Trycycler/wiki/demo_outputs/bad_dataset/cluster.txt).

A whopping 69 clusters were made, and the tree looks hideous:
<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/demo_outputs/bad_dataset/tree.png" alt="Bad dataset tree" width="70%"></p>

There are no clear clusters here on which we can apply further stages of Trycycler.



## Final thoughts

This dataset was a bit of a trick – it's unusable rubbish. In a situation like this, it is necessary to go back to the assembly stage and see if better assemblies can be generated as Trycycler input. It might be necessary to resequence the genome, getting longer/deeper/better reads to work with.

It's worth reiterating here: Trycycler is _not_ a tool for coaxing a difficult read set into a decent assembly. Rather, it's a tool for taking a _good_ read set and making a _great_ assembly.