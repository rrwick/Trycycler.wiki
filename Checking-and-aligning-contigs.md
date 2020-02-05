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

#### Excessively different sequence lengths

#### Excessively different Mash distances

#### Unable to circularise

