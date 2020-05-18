## Requirements

Before running this step, you'll need to have completed the previous one ([[reconciling contigs]]). I.e. you should have a Trycycler output directory (which I'll assume is called `trycycler`) with subdirectories for each of your good clusters, each of which contains a `1_contigs` subdirectory and a `2_all_seqs.fasta` file.


## Concept

This step takes the reconciled contig sequences (`2_all_seqs.fasta`) and runs a [multiple sequence alignment](https://en.wikipedia.org/wiki/Multiple_sequence_alignment).

For example, it would take sequences like this:
```
>A
GGCAGAGCGACGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
>B
GGCAGAGCGCGACGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
>C
GGCAGAGCGCGACTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
```
And produce an alignment like this:
```
>A
GGCAGAG--CGACGTAAA-TTACGAGT-AAAGGAGGGGA-GAGCATTAAG-CATGCCTAAACTG
>B
GGCAGAGCGCGACGTAAA-TTACGAGTAAAAGGA-GGGAGGAGCATTAAGCCATGCCT--ACTG
>C
GGCAGAGCGCGAC-TAAATTTACGAGT-AAAGGA-GGGAGGAGCAT--AGCCATGCCTAAACTG
```



## Running Trycycler msa

The Trycycler msa command must be run separately for each of your good clusters. Assuming your good clusters are numbers 1, 7 and 8, these are the commands you would run:
```
trycycler msa --cluster_dir trycycler/cluster_001
trycycler msa --cluster_dir trycycler/cluster_007
trycycler msa --cluster_dir trycycler/cluster_008
```

Trycycler msa will typically take a few minutes to complete. Longer sequences and larger numbers of sequences will be slower.



## Settings



## Output
