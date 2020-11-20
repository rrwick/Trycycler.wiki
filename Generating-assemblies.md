There is no single prescribed way to prepare your assemblies. The goal is to have multiple assemblies (~10 is nice) which are reasonably independent of each other. To achieve this independence, you can use different assemblers and/or different subsets of your reads.

This page describes how I prepare my assemblies, in case you want to copy me. It's not the only way to do it, but I hope it gives you a good starting point.



## Requirements

I'm assuming you have long-read sequencing for your isolate which is of decent depth. In the commands below, I assume these are in a file named `input_reads.fastq.gz`. Ideally your reads are at least 100×, but more is better. If you have a read set that's 200× depth or more, that's wonderful! If you have only have 50× depth or less, running Trycycler may be more difficult – you've been warned!

I'm also assuming that your reads are sufficiently long. Practically, this means longer than the longest repeat in the genome, as this will allow most assemblies to reach completion. For many bacterial genomes, the longest repeat will be the ribosomal RNA operon which is ~5.5 kbp, in which case a read N50 of 10 kbp is sufficient. However, some genomes have much longer repeats and will require longer reads. Overly-long reads rarely cause a problem, so you should aim for the longest reads you reasonably can.

It will also be handy to know the approximate size of your genome. If you're assembling something novel (i.e. you don't know the genome size), you could do a quick initial assembly at this point to get an estimate.

Finally, you'll need a few tools installed:
* [Filtlong](https://github.com/rrwick/Filtlong) for read QC
* [seqtk](https://github.com/lh3/seqtk) for FASTQ processing
* [any2fasta](https://github.com/tseemann/any2fasta) to convert GFA files to FASTA format



## Some light read QC

As I first step, I usually do a bit of light QC of the reads. By "light" I mean that I only want to toss out very bad reads. I would rather keep mediocre reads because high read depth will help with the next step.

Something like this should work:
```bash
filtlong --min_length 1000 --keep_percent 95 input_reads.fastq.gz > reads.fastq
```
This will discard short reads (less than 1 kbp) and very bad reads (the worst 5%).

If you have a very deep read set, you might be able to do more aggressive QC here, but small plasmids can be a problem. Filtlong prefers longer reads to shorter reads, so if you filter aggressively with Filtlong, you might lose your small plasmid reads. I would therefore recommend that any aggressive QC filtering be done on read _quality_ more than read _length_.



## Random subsamples

Now we want to subsample the QC'd reads to make multiple different read sets. We'll make each random subsample about 50× deep, as this is a depth most assemblers handle well. If your input reads are sparse, you might need to reduce that value.

First we use some Bash to determine what number of reads roughly equates to 50× depth:
```bash
target_depth=50
genome_size=4000000  # change as appropriate for your isolate
mean_length=$(seqtk comp reads.fastq | awk '{count++; bases += $2} END{print bases/count}')
read_count=$(echo $target_depth"*"$genome_size"/"$mean_length | bc)
```

To check that this worked, try `echo "$mean_length"` and `echo "$read_count"` to make sure these variables have been set to sensible values.

Then this Bash loop will make 12 randomly-subsampled and shuffled sets, each with the same number of reads:
```bash
for i in {00..11}; do
    seqtk sample -s "$i" reads.fastq "$read_count" | paste - - - - | shuf | tr '\t' '\n' > sample_"$i".fastq
done
```

Since this used random subsampling, these sets won't be completely independent (i.e. reads will be shared between them). But the deeper your original set was, the more independent the subsampled sets will be (one reason I encourage deeper sequencing).


## Assemblies

There are [many different assemblers you can use](https://f1000research.com/articles/8-2138), but I like to use [Flye](https://github.com/fenderglass/Flye), [Miniasm+Minipolish](https://github.com/rrwick/Minipolish), [Raven](https://github.com/lbcb-sci/raven) and [Redbean](https://github.com/ruanjue/wtdbg2). They all do well with bacterial genomes and are reasonably fast. If you're working with PacBio reads, check out their [Microbial Assembly pipeline](https://www.youtube.com/watch?v=So5mgWGEDcQ) too.

Since I have 12 subsampled read sets and 4 assemblers, it works to do 3 assemblies with each:
```bash
threads=16  # change as appropriate for your system
mkdir assemblies

flye --nano-raw sample_00.fastq --threads "$threads" --plasmids --out-dir assembly_00; cp assembly_00/assembly.fasta assemblies/assembly_00.fasta; rm -r assembly_00
flye --nano-raw sample_01.fastq --threads "$threads" --plasmids --out-dir assembly_01; cp assembly_01/assembly.fasta assemblies/assembly_01.fasta; rm -r assembly_01
flye --nano-raw sample_02.fastq --threads "$threads" --plasmids --out-dir assembly_02; cp assembly_02/assembly.fasta assemblies/assembly_02.fasta; rm -r assembly_02

miniasm_and_minipolish.sh sample_03.fastq "$threads" > assembly_03.gfa; any2fasta assembly_03.gfa > assemblies/assembly_03.fasta; rm assembly_03.gfa
miniasm_and_minipolish.sh sample_04.fastq "$threads" > assembly_04.gfa; any2fasta assembly_04.gfa > assemblies/assembly_04.fasta; rm assembly_04.gfa
miniasm_and_minipolish.sh sample_05.fastq "$threads" > assembly_05.gfa; any2fasta assembly_05.gfa > assemblies/assembly_05.fasta; rm assembly_05.gfa

raven --threads "$threads" sample_06.fastq > assemblies/assembly_06.fasta; rm raven.cereal
raven --threads "$threads" sample_07.fastq > assemblies/assembly_07.fasta; rm raven.cereal
raven --threads "$threads" sample_08.fastq > assemblies/assembly_08.fasta; rm raven.cereal

wtdbg2.pl -o a09 -g "$genome_size" -t "$threads" -x ont sample_09.fastq; mv a09.cns.fa assemblies/assembly_09.fasta; rm a09.*
wtdbg2.pl -o a10 -g "$genome_size" -t "$threads" -x ont sample_10.fastq; mv a10.cns.fa assemblies/assembly_10.fasta; rm a10.*
wtdbg2.pl -o a11 -g "$genome_size" -t "$threads" -x ont sample_11.fastq; mv a11.cns.fa assemblies/assembly_11.fasta; rm a11.*
```

If all went well, you will now have 12 assemblies in FASTA format (`assembly_00.fasta` to `assembly_11.fasta`) in a directory named `assemblies`. These should all be reasonably similar (they are of the same genome) and you're now ready to run Trycycler to make a consensus assembly!

Now that you have your input assemblies, you no longer need the subsampled reads and can clean them up:
```bash
rm sample_*.fastq
```


## Optional: manual curation

Before continuing to the next step, you might want to manually curate your assemblies. I.e. look at them and judge which look good and which look bad, so you can throw out the bad ones before continuing. 'Bad' in this context means fragmented. My preference is to look at them in [Bandage](https://github.com/rrwick/Bandage). This is especially useful for assemblers that give you assemblies in graph-form, as contig circularity (obvious in Bandage) is a decent indicator of completeness.

This manual curation step can be especially useful if you've got a tough-to-assemble genome and a lot of your input assemblies are fragmented. Giving lots of bad assemblies to Trycycler will result in very messy clusters, so cleaning things up at this point can help!
