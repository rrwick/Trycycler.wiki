Subsequent steps of Trycycler will operate on one replicon at a time. The goal of this step is therefore to cluster the contigs of your multiple input assemblies into per-replicon groups. It also serves to exclude any spurious or terribly misassembled contigs.



## Requirements

Before this step, you'll need multiple separate assemblies for your isolate (see [[Generating assemblies for Trycycler]]).



## Concept

The goal of this step is to cluster the contigs of your multiple input assemblies into per-replicon groups.

For example, let's assume you have eight input assemblies of a bacterial isolate, and this isolate's genome has one chromosome and two plasmids. Ideally, each of the assemblies has three contigs (one for each of the replicons), but it may not be so simple. Perhaps one of the assemblies is missing a plasmid. Perhaps one of the assemblies has a spurious extra contig. Or perhaps one of the assemblies has accidentally assembled the two plasmids together into a single contig.



## Running trycycler cluster

Assuming your assemblies are all `*.fasta` files in an `assemblies` directory, this is how you would run Trycycler cluster:
```
trycycler cluster --assemblies assemblies/*.fasta --out_dir trycycler
```

This command will carry out complete-linkage clustering of all contig sequences based on their [Mash distance](https://mash.readthedocs.io/en/latest/distances.html). You can adjust the clustering distance threshold with the `--distance` option. The default threshold is 0.01. Smaller thresholds (e.g. 0.005) can result in a larger number of tighter clusters. Larger thresholds (e.g. 0.02) can result in a smaller number of looser clusters.

For brevity, this step also assigns letters to each of the input assemblies. This is mainly for brevity, so something like `e_coli_sample_45_flye_assembly_1_read_subset_1.fasta` can be subsequently referred to as `A` in Trycycler's output.



## Output

Trycycler cluster will create an output directory (`trycycler` in the example above) which contains the following:
* `contigs.phylip`: a matrix of the Mash distances between all contigs in [PHYLIP format].(https://www.mothur.org/wiki/Phylip-formatted_distance_matrix)
* `contigs.newick`: a [FastME](https://academic.oup.com/mbe/article/32/10/2798/1212138) of the contigs built from the distance matrix.
* One directory for each of the clusters. These directories each contain a subdirectory names `1_contigs` which contains the FASTA file(s) for the contig(s) in the cluster.



## Choose your clusters

It is now up to you to choose which of the clusters are good/real and which are bad/spurious.

### Good example

### Bad example
