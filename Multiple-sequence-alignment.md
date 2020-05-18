## Requirements

Before running this step, you'll need to have completed the previous one ([[reconciling contigs]]). I.e. you should have a Trycycler output directory (which I'll assume is called `trycycler`) with subdirectories for each of your good clusters, each of which contains a `1_contigs` subdirectory and a `2_all_seqs.fasta` file.

Trycycler msa uses [MUSCLE](https://www.drive5.com/muscle), so that will need to be installed before running (see [[Requirements]]).


## Concept

This step takes the reconciled contig sequences (`2_all_seqs.fasta`) and runs a [multiple sequence alignment](https://en.wikipedia.org/wiki/Multiple_sequence_alignment).

For example, it would take sequences like this:
```
GGCAGAGCGACGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGACGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGCGCGACTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
```
And produce an alignment like this:
```
GGCAGAG--CGACGTAAA-TTACGAGT-AAAGGAGGGGA-GAGCATTAAG-CATGCCTAAACTG
GGCAGAGCGCGACGTAAA-TTACGAGTAAAAGGA-GGGAGGAGCATTAAGCCATGCCT--ACTG
GGCAGAGCGCGAC-TAAATTTACGAGT-AAAGGA-GGGAGGAGCAT--AGCCATGCCTAAACTG
```

Since MUSCLE [cannot handle very long input sequences](http://www.drive5.com/muscle/muscle.html#_Toc81224836), Trycycler msa first partitions the sequence into pieces, then it conducts a multiple sequence alignment on each, and finally it stitches the alignments together, like this:
```
Input sequences:
  GGCAGAGCGACGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
  GGCAGAGCGCGACGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
  GGCAGAGCGCGACTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG

Partitioned sequences:
  GGCAGAGCGAC     GTAAATTACGAG   TAAAGGAGGGGA   GAGCATTAAGCATG     CCTAAACTG
  GGCAGAGCGCGAC   GTAAATTACGAG   TAAAAGGAGGGA   GGAGCATTAAGCCATG   CCTACTG
  GGCAGAGCGCGAC   TAAATTTACGAG   TAAAGGAGGGA    GGAGCATAGCCATG     CCTAAACTG

Aligned partitions:
  GGCAGAG--CGAC   GTAAA-TTACGAG   T-AAAGGAGGGGA   -GAGCATTAAG-CATG   CCTAAACTG
  GGCAGAGCGCGAC   GTAAA-TTACGAG   TAAAAGGA-GGGA   GGAGCATTAAGCCATG   CCT--ACTG
  GGCAGAGCGCGAC   -TAAATTTACGAG   T-AAAGGA-GGGA   GGAGCAT--AGCCATG   CCTAAACTG

Merged alignments:
  GGCAGAG--CGACGTAAA-TTACGAGT-AAAGGAGGGGA-GAGCATTAAG-CATGCCTAAACTG
  GGCAGAGCGCGACGTAAA-TTACGAGTAAAAGGA-GGGAGGAGCATTAAGCCATGCCT--ACTG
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

Trycycler msa's has the following parameters you can adjust:
* `--kmer`: the _k_-mer size used for sequence partitioning (default = 32).
* `--step`: the step size used for sequence partitioning (default = 1000).
* `--lookahead`: the look-ahead margin used for sequence partitioning (default = 10000).
* `--threads`: this is how many parallel instances of MUSCLE will be used when aligning the sequence partitions.  It will only affect the speed performance, so you'll probably want to use as many threads as you have available.
)
You probably won't need to adjust the partitioning parameters (`--kmer`, `--step` and `--lookahead) and can just leave them as the defaults. If you're curious exactly what they are used for, see [How it works](#how-it-works).



## Output

When finished, Trycycler reconcile will make `3_msa.fasta` in the cluster directory, a FASTA-formatted multiple sequence alignment of the contigs ready for use in [[generating a consensus]].



## How it works

