Now that you have contig clusters to work on, we need to reconcile the cluster sequences. This step is done per-cluster, so if your assemblies yielded three good contig clusters (e.g. one chromosome and two plasmids) then you will carry out this step on each of them.


## Requirements



## Run trycycler align

```
trycycler align --contigs trycycler/cluster_01/01_contigs/*.fasta --reads reads.fastq --out_dir trycycler/cluster_01
```

This command will:
* check that the sequences look similar to each other
* if the replicon is circular:
  * identify a starting sequence
  * fix any circularisation issues
  * flip/rotate the sequences to a common strand and starting sequence
* do all pairwise global alignments

If all goes well, it will produce two files in the output directory:
* `02_all_seqs.fasta`: a multi-FASTA file containing each of the contigs after fixing circularisation and starting positions
* `03_pairwise_alignments`: all pairwise global alignments between the contigs in the form of [CIGAR strings](https://samtools.github.io/hts-specs/SAMv1.pdf)


## Manual intervention

Trycycler align may not complete successfully, in which case you may have to intervene and run it again. There are a few different reasons it might fail:

#### Excessive length difference

Ideally all the contig sequences will be approximately the same length. There may be some length variation, due to the accumulation of small indels and/or circularisation problems (missing or duplicated sequence at the starts/ends). Trycycler align will tolerate a bit of length difference, but if there is too much, it will refuse to continue.

One common source of length problems comes from small plasmids: some assemblers will occasionally duplicate an entire small plasmid sequence in a single contig, making it twice as long as it should be.

If you encounter contig length problems, you have two options:
* Exclude the offending contig(s). E.g. if you have eight input contigs for a cluster and one has a bad length, you can just exclude it and run `trycycler align` with the remaining seven contigs.
* Manually fix the offending contig(s). E.g. recognising that a plasmid sequence has been duplicated and deleting the spurious half.


#### Excessive Mash distances

This is unlikely to be a problem unless you ran `trycycler cluster` with a higher-than-default value for the `--distance` parameter.

If there is a contig with too much Mash distance from the others, your best bet is to simply exclude it and run `trycycler align` again with the remaining contigs.


#### Unable to circularise

