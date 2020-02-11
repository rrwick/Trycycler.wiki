There is no single prescribed way to prepare your assemblies. The goal is to have multiple assemblies (up to about 10 is nice) which are reasonably independent of each other. To achieve this independence, you can use different assemblers and/or different subsets of your reads.

This page describes how I prepare my assemblies, in case you want to copy me. It's not a prescription, but I hope it gives a decent starting point.



## Requirements

I'm assuming you have a long read set for your isolate which is of decent depth. Ideally at least 50× but more is better. If you have a read set that's more like 200× depth, that's wonderful!

I'm also assuming that your reads routinely get longer than the longest repeat in the genome, as this will allow most assemblies to reach a state of relative completion. For many bacterial genomes, the longest repeat will be the ribosomal RNA operon which is on the order of 5 kbp, in which case a read N50 of 10 kbp is great. However, some genomes have much longer repeats and assembly will require longer reads. Too-long reads rarely cause a problem (and could always be artificially chopped up if they did) so try to get the longest reads you reasonably can.

It will also be handy to know the approximate size of your genome. If you're assembling something novel (i.e. you don't know the genome size), you could do a quick initial assembly at this point to get an estimate.

Finally, you'll need a few tools installed:
* [Filtlong](https://github.com/rrwick/Filtlong) for read QC
* [seqtk](https://github.com/lh3/seqtk) for some basic FASTQ processing
* [any2fasta](https://github.com/tseemann/any2fasta) to convert GFA files to FASTA format



## Some light read QC

As I first step, I usually  do a bit of light QC of the reads. By 'light' I mean that I only want to toss out reads that are truly rubbish. I would rather keep mediocre reads, as a high read depth helps with the next step.

Something like this should work:
```
filtlong --min_length 1000 --keep_percent 95 reads.fastq.gz > filtered.fastq
```
This will toss out very short reads (less than 1 kbp) and very bad reads (the worst 5%).


## Random subsamples

Now we want to subsample the reads to make multiple different read sets. We'll make each random subsample about 50× deep, as this is a depth most assemblers handle well. If your input reads are sparse (<50× deep) you might need to reduce that value as appropriate.

First we figure out about how many reads equate to 50× depth:
```bash
target_depth=50
genome_size=4000000  # change as appropriate for your isolate
mean_length=$(seqtk comp filtered.fastq | awk '{count++; bases += $2} END{print int(bases/count)}')
read_count=$(echo $target_depth"*"$genome_size"/"$mean_length | bc)
```

Then this Bash loop will make 8 randomly-subsampled sets, each with the same number of reads:
```bash
for i in {0..7}; do
    seqtk sample -s "$i" filtered.fastq "$read_count" > sample_"$i".fastq
done
```

Since this used a random subsampling, these sets won't be completely independent (reads will be shared between them). But the deeper your original set was, the more independent the subsampled sets will be. This is why I've been encouraging deep read sets.


## Assemblies

There are a number of assemblers you can use, but I like to use [Flye](https://github.com/fenderglass/Flye), [Miniasm+Minipolish](https://github.com/rrwick/Minipolish), [Raven](https://github.com/lbcb-sci/raven) and [Redbean](https://github.com/ruanjue/wtdbg2). They all do well with bacterial genomes and are reasonably fast.

Since I have 8 subsampled read sets and 4 assemblers, it works to do 2 assemblies with each:
```bash
threads=16

flye --nano-raw sample_0.fastq --genome-size "$genome_size" --threads "$threads" --plasmids --out-dir assembly_0; cp assembly_0/assembly.fasta assembly_0.fasta; rm -r assembly_0
flye --nano-raw sample_1.fastq --genome-size "$genome_size" --threads "$threads" --plasmids --out-dir assembly_1; cp assembly_1/assembly.fasta assembly_1.fasta; rm -r assembly_1

miniasm_and_minipolish.sh sample_2.fastq "$threads" > assembly_2.gfa; any2fasta assembly_2.gfa > assembly_2.fasta; rm assembly_2.gfa
miniasm_and_minipolish.sh sample_3.fastq "$threads" > assembly_3.gfa; any2fasta assembly_3.gfa > assembly_3.fasta; rm assembly_3.gfa

raven --threads "$threads" sample_4.fastq > assembly_4.fasta
raven --threads "$threads" sample_5.fastq > assembly_5.fasta

wtdbg2.pl -o a6 -g "$genome_size" -t "$threads" -x ont sample_6.fastq; mv a6.cns.fa assembly_6.fasta; rm a6.*
wtdbg2.pl -o a7 -g "$genome_size" -t "$threads" -x ont sample_7.fastq; mv a7.cns.fa assembly_7.fasta; rm a7.*
```

If all went well, you will now have 8 assemblies in FASTA format: `assembly_0.fasta` to `assembly_7.fasta`. These should all be reasonably similar (they are of the same genome) and you're now ready to run Trycycler to make a consensus assembly!