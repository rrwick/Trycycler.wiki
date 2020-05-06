

## Requirements

Before running this step, you'll need to have completed the previous one ([[Clustering contigs]]). I.e. you should have a Trycycler output directory with subdirectories for each of your good clusters.

You'll also need the long-read set for your isolate. I'd recommend using the entire long-read set here, not one of the subsampled sets you used for assembly. If you have a truly enormous number of reads, some light QC at this step might make sense, but don't do too much QC. I.e. err on the side of too many reads not too few.


## Concept

Now that you have contig clusters to work on, we need to reconcile the cluster contigs. This step is done per-cluster, so if your assemblies yielded three good contig clusters (e.g. one chromosome and two plasmids) then you will carry out this step on each of them.



## Run trycycler align

The Trycycler align command must be run separately for each of your good clusters.

Assuming your reads are in `reads.fastq`, your trycycler output directory is `trycycler` and your good clusters are numbers 1, 7 and 8, these are the commands you would run:
```
trycycler align --reads reads.fastq --cluster_dir trycycler/cluster_001
trycycler align --reads reads.fastq --cluster_dir trycycler/cluster_007
trycycler align --reads reads.fastq --cluster_dir trycycler/cluster_008
```

This command will:
* check that the contig sequences look similar to each other:
  * relatives lengths must be fairly close (e.g. one contig can't be twice as a long as another)
  * Mash distances must be quite small
* if the replicon is circular:
  * identify a starting sequence
  * fix any circularisation issues
  * flip/rotate the sequences to a common strand and starting sequence
* do all pairwise global alignments

If all goes well, it will produce two files in the cluster directory:
* `02_all_seqs.fasta`: a multi-FASTA file containing each of the contigs after fixing circularisation and starting positions
* `03_pairwise_alignments`: all pairwise global alignments between the contigs in the form of [CIGAR strings](https://samtools.github.io/hts-specs/SAMv1.pdf)



## Manual intervention

Trycycler align may not complete successfully, in which case you may have to intervene and run it again. Usually this means simply excluding whichever contig is causing the problem (by deleting its FASTA file) and running `trycycler align` again with the remaining contigs. E.g. if you have eight input contigs for a cluster and one is preventing `trycycler align` from completing (for one of the reasons listed below) you can just delete it and run `trycycler align` with the remaining seven contigs.

Don't let this worry you – throwing out troublesome contigs at this step is normal. One of the reasons we prepared so many redundant assemblies was so we could have enough contigs in our clusters that losing one or two is okay.

There are a number of reasons Trycycler align might fail listed below:


#### Excessive length difference

Ideally all the contig sequences will be approximately the same length. There may be some length variation, due to the accumulation of small indels and/or circularisation problems (missing or duplicated sequence at the starts/ends). Trycycler align will tolerate a bit of length difference, but if there is too much, it will refuse to continue.

One common source of length problems comes from small plasmids: some assemblers will occasionally duplicate an entire small plasmid sequence in a single contig, making it twice as long as it should be. If you recognise that this has happened, you can manually repair the duplicated contig (by deleting the spurious half) and try again. 


#### Excessive Mash distances

If any of the pairwise Mash distances between contigs is too large, Trycycler align will refuse to continue. The previous step (Trycycler cluster) defined clusters using Mash distance, so this is unlikely to be a problem unless you ran `trycycler cluster` with a higher-than-default value for the `--distance` parameter.


#### Unable to circularise

Trycycler align will try to circularise each contig using the other contigs as a reference. It does this by looking for the contig's start and end sequences in the other contig and then deciding if it needs to add or remove sequence to make it circular. If Trycycler align cannot find the start/end sequences in other contigs or if it find multiple instances of those sequences, it will not be able to continue.


#### Low pairwise global alignment identity

The pairwise global alignment identity of any pair of contigs cannot be too large. This is similar to but not quite the same thing as Mash distance. A large-scale rearrangement will not have a large effect on Mash distances (which only considers k-mer content) but will affect global alignment identity.