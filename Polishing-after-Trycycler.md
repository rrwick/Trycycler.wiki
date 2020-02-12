Now that you've finished running Trycycler, you should have a cluster directory for each replicon in your genome, each containing a `5_consensus.fasta` file.

You could at this point combine their consensus sequences into a single FASTA file like this:
```
cat trycycler/cluster_*/5_consensus.fasta > trycycler/consensus.fasta
```

### Medaka

If you were assembling Oxford Nanopore reads, you could run [Medaka](https://github.com/nanoporetech/medaka) on your sequences before combining them, to further increase their accuracy. Medaka uses fastq reads as input (as opposed to raw signal fast5 reads) which makes it easy to run on Trycycler's clusters with partitioned reads. And [last time I checked](https://github.com/rrwick/August-2019-consensus-accuracy-update), Medaka gave the highest-identity results for Nanopore-only assemblies.

The commands could look something like this:
```
for d in trycycler/cluster_*; do
    medaka_consensus -i "$d"/4_reads.fastq -d "$d"/5_consensus.fasta -o "$d"/medaka -m r941_min_high_g344
    mv "$d"/medaka/consensus.fasta "$d"/6_medaka.fasta
    rm -r "$d"/medaka "$d"/*.fai "$d"/*.mmi
done
```
Note that you need to change the model parameter to whatever is most appropriate for your basecalling.

You can then combine the Medaka-polished sequences into a single FASTA file:
```
cat trycycler/cluster_*/6_medaka.fasta > trycycler/consensus.fasta
```


### Pilon

If you also have Illumina reads, then you could use [Pilon](https://github.com/broadinstitute/pilon) to polish more.

The commands could look something like this:
```
for d in trycycler/cluster_*; do
    # TBD
    # TBD
    # TBD
    # TBD
done
```

You can then combine the Pilon-polished sequences into a single FASTA file:
```
cat trycycler/cluster_*/7_pilon.fasta > trycycler/consensus.fasta
```
