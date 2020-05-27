Now that you've finished running Trycycler, you should have a cluster directory for each replicon in your genome, each containing a `7_final_consensus.fasta` file.

You could at this point combine their consensus sequences into a single FASTA file like this:
```bash
cat trycycler/cluster_*/7_final_consensus.fasta > trycycler/consensus.fasta
```

## Medaka

Assuming your long reads are from an Oxford Nanopore sequencer, you can run [Medaka](https://github.com/nanoporetech/medaka) on Trycycler's consensus sequences to further increase their accuracy. Medaka uses fastq reads as input (as opposed to raw-signal fast5 reads) which makes it easy to run on Trycycler's clusters with partitioned reads. And [last time I checked](https://github.com/rrwick/August-2019-consensus-accuracy-update), Medaka gave the highest-identity results for Nanopore-only assemblies.

The commands could look something like this:
```bash
for cluster in trycycler/cluster_*; do
    medaka_consensus -i "$cluster"/4_reads.fastq -d "$cluster"/7_final_consensus.fasta -o "$cluster"/medaka -m r941_min_high_g360
    mv "$cluster"/medaka/consensus.fasta "$cluster"/8_medaka.fasta
    rm -r "$cluster"/medaka "$cluster"/*.fai "$cluster"/*.mmi
done
```
Note that you need to change the model parameter to whatever is most appropriate for your basecalling.

You can then combine the Medaka-polished sequences into a single FASTA file:
```bash
cat trycycler/cluster_*/8_medaka.fasta > trycycler/consensus.fasta
```


## Pilon

If you also have Illumina reads, then you could use [Pilon](https://github.com/broadinstitute/pilon) to polish more.

The following instructions show how I do Pilon-polishing of a Trycycler assembly. In addition to Pilon, you'll need [fastp](https://github.com/OpenGene/fastp) for Illumina read QC and [Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) for Illumina read alignment.

I assume your inputs are called:
* `consensus.fasta`: the Trycycler assembly (post-Medaka, if possible) to be polished
* `reads_1.fastq.gz`, `reads_2.fastq.gz`: paired Illumina reads


#### Step 1: read QC

```bash
fastp --in1 reads_1.fastq.gz --in2 reads_2.fastq.gz --out1 1.fastq.gz --out2 2.fastq.gz --unpaired1 u.fastq.gz --unpaired2 u.fastq.gz
```
This produces three output Illumina read files: `1.fastq.gz` and `2.fastq.gz` (the paired reads) and `u.fastq.gz` (the unpaired reads that were orphaned by the QC process, will be small).


#### Step 2: determine insert size distribution

Pilon likes to know whether reads aligned in a proper pair or not, so it's important to give Bowtie2 appropriate [fragment length parameters](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#bowtie2-options-I).

Paired-end insert sizes (a.k.a. fragment lengths) vary between read sets, so we can do an initial alignment to get an estimate of the typical insert range:
```bash
bowtie2-build consensus.fasta consensus.fasta
bowtie2 -1 1.fastq.gz -2 2.fastq.gz -x consensus.fasta --fast --threads 8 -I 0 -X 5000 -S insert_size_test.sam
```

Then open a Python3 interpreter (run `python3`) and paste in this code to get the 1st and 99th percentiles of the insert size:
```python
import math

def get_percentile(sorted_list, percentile):
    rank = int(math.ceil(percentile / 100.0 * len(sorted_list)))
    if rank == 0:
        return sorted_list[0]
    return sorted_list[rank - 1]

insert_sizes = []
with open('insert_size_test.sam', 'rt') as sam:
    for sam_line in sam:
        try:
            sam_parts = sam_line.split('\t')
            sam_flags = int(sam_parts[1])
            if sam_flags & 2:  # read mapped in proper pair
                insert_size = int(sam_parts[8])
                if insert_size > 0.0:
                    insert_sizes.append(insert_size)
        except (ValueError, IndexError):
            pass

insert_sizes = sorted(insert_sizes)
insert_size_1st = get_percentile(insert_sizes, 1.0)
insert_size_99th = get_percentile(insert_sizes, 99.0)
print(insert_size_1st, insert_size_99th)
```

If you're impatient, you can run this Python code before Bowtie2 finishes, and then kill Bowtie2. I.e. you don't need to align _all_ the reads to get a good estimate of the insert size range.
