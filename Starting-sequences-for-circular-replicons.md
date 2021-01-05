A circular replicon doesn't have a first base, so a contig for this replicon could really start anywhere. However, it's nice to have consistent conventions for starting points, as it makes it easier to compare different genomes. The [starting_genes.fasta](https://github.com/rrwick/Trycycler/blob/master/trycycler/data/starting_genes.fasta) file contains the sequences Trycycler will preferentially use to start a circular replicon, and this page describes how I made that file.



## Finding the most common starting genes

I took an empirical approach to starting sequences: whatever genes tend to be used to start assemblies are the ones I want Trycycler to use.

I used the [ncbi-genome-download](https://github.com/kblin/ncbi-genome-download) tool to download all completed RefSeq prokaryotic genomes in GenBank format:
```
ncbi-genome-download -p 4 --assembly-level complete bacteria,archaea
```

For each contig in each of these genomes, if there was an annotated coding sequence that began in the first 50 bases of the contig, I noted its name. Sorting these names from most-common to least-common revealed this:
* chromosomal replication initiator protein dnaa (4820 instances)
* hypothetical protein (2291 instances)
* trna uridine-5-carboxymethylaminomethyl(34) synthesis enzyme mnmg (706 instances)
* replication initiation protein (430 instances)
* repb family plasmid replication initiator protein (404 instances)
* aaa family atpase (236 instances)
* incfii family plasmid replication initiator repa (200 instances)
* plasmid partitioning protein repa (170 instances)

The words 'replication initiator/initiation' are clearly common in starting genes, along with related terms like 'repa'. So I manually curated the list of common gene names to include anything that fit this mould and extracted all corresponding gene sequences. This gave me 24512 sequences which would make a good place to start a circular contig.

I perhaps could have stopped here and simply provided Trycycler with this file to use as starting sequences. However, I saw two downsides. First, there would be a lot of redundancy in that file, with many of those 24512 sequences being nearly identical to others. Second, I wanted to sort these sequences from most-common to least-common, so if Trycycler found two potential starting genes in a contig it could use the more common choice.




## Generating clusters and consensus sequences
