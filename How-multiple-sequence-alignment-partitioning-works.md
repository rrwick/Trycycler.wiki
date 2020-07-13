Since MUSCLE [cannot handle very long input sequences](http://www.drive5.com/muscle/muscle.html#_Toc81224836), [[Trycycler msa|Multiple sequence alignment]] first partitions the sequence into pieces, then it conducts a multiple sequence alignment on each, and finally it stitches the alignments together:
```
Input sequences:
  GGCAGAGCGACGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
  GGCAGAGCGCGACGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
  GGCAGAGCGCGACTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG

Partitioned sequences:
  GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAGAGCATTAAGCATGC    CTAAACTG
  GGCAGAGCGCGA  CGTAAATTAC  GAGTAAAAGGAGGGAGGAGCATTAAGCCATGC  CTACTG
  GGCAGAGCGCGA  CTAAATTTAC  GAGTAAAGGAGGGAGGAGCATAGCCATGC     CTAAACTG

Aligned partitions:
  GGCAGAG--CGA  CGTAAA-TTAC  GAGT-AAAGGAGGGGA-GAGCATTAAG-CATGC  CTAAACTG
  GGCAGAGCGCGA  CGTAAA-TTAC  GAGTAAAAGGA-GGGAGGAGCATTAAGCCATGC  CT--ACTG
  GGCAGAGCGCGA  C-TAAATTTAC  GAGT-AAAGGA-GGGAGGAGCAT--AGCCATGC  CTAAACTG

Merged alignments:
  GGCAGAG--CGACGTAAA-TTACGAGT-AAAGGAGGGGA-GAGCATTAAG-CATGCCTAAACTG
  GGCAGAGCGCGACGTAAA-TTACGAGTAAAAGGA-GGGAGGAGCATTAAGCCATGCCT--ACTG
  GGCAGAGCGCGAC-TAAATTTACGAGT-AAAGGA-GGGAGGAGCAT--AGCCATGCCTAAACTG
```

The sequence partitioning is done by grabbing a _k_-mer (size determined by `--kmer`) in the first sequence and finding it each of the other sequences (looking in a chunk of each sequence with size determined by `--lookahead`). If the _k_-mer is found once and only once in each sequence, then it forms the boundary of a partition. Then the position jumps ahead (determined by `--step`) and the process repeats.

This means that the sequence will partitioned into chunks that are typically `--step` bp in size, though sometimes longer in repetitive or low-complexity sequence regions.


#### Example partitioning

To work through an example, imagine we had these input sequences:
```
GGCAGAGCGACGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGACGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGCGCGACTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
```
and parameters of `--kmer 4 --step 10 --lookahead 20` (unrealistically small but appropriate for this toy example).

The first _k_-mer (`GCGA`)is taken 10 bp (from `--step`) into the first sequence:
<pre>GGCAGA<b>GCGA</b>CGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG</pre>
And then that _k_-mer is searched for in each of the sequences (only looking in the part of each sequence defined by the lookahead margin):
<pre>
GGCAGA<b>GCGA</b>CGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGC<b>GCGA</b>CGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGC<b>GCGA</b>CTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
--------------------
     lookahead
</pre>
Since that _k_-mer was found once and only once in each sequence, it is considered a safe place to divide the sequences:
```
GGCAGAGCGA    CGTAAATTACGAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGA  CGTAAATTACGAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGCGCGA  CTAAATTTACGAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
```
We then repeat the process, grabbing a _k_-mer 10 bp further on in the first sequence:
<pre>GGCAGAGCGA    CGTAAA<b>TTAC</b>GAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG</pre>
And searching for it in all sequences:
<pre>
GGCAGAGCGA    CGTAAA<b>TTAC</b>GAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGA  CGTAAA<b>TTAC</b>GAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGCGCGA  CTAAAT<b>TTAC</b>GAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
              --------------------
                   lookahead
</pre>
Once again, it was found once and only once, so it is a safe division point:
```
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGA  CGTAAATTAC  GAGTAAAAGGAGGGAGGAGCATTAAGCCATGCCTACTG
GGCAGAGCGCGA  CTAAATTTAC  GAGTAAAGGAGGGAGGAGCATAGCCATGCCTAAACTG
```
We then again grab a _k_-mer from the first sequence:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAA<b>AGGA</b>GGGGAGAGCATTAAGCATGCCTAAACTG
</pre>
And search for it in all sequences:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAA<b>AGGA</b>GGGGAGAGCATTAAGCATGCCTAAACTG
GGCAGAGCGCGA  CGTAAATTAC  GAGTAAA<b>AGGA</b>GGG<b>AGGA</b>GCATTAAGCCATGCCTACTG
GGCAGAGCGCGA  CTAAATTTAC  GAGTAA<b>AGGA</b>GGG<b>AGGA</b>GCATAGCCATGCCTAAACTG
                          --------------------
                               lookahead
</pre>
But this time the _k_-mer was not found once and only once in each sequence, so it's _not_ a safe division point. We jump ahead 10 bp and try again with a new _k_-mer:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAG<b>AGCA</b>TTAAGCATGCCTAAACTG
</pre>
And search for it in all sequences:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAG<b>AGCA</b>TTA<b>AGCA</b>TGCCTAAACTG
GGCAGAGCGCGA  CGTAAATTAC  GAGTAAAAGGAGGGAGG<b>AGCA</b>TTAAGCCATGCCTACTG
GGCAGAGCGCGA  CTAAATTTAC  GAGTAAAGGAGGGAGG<b>AGCA</b>TAGCCATGCCTAAACTG
                          ------------------------------
                                    lookahead
</pre>
Once again we failed to find a unique hit, so we do another 10 bp jump to get a new _k_-mer:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAGAGCATTAAGC<b>ATGC</b>CTAAACTG
</pre>
And search:
<pre>
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAGAGCATTAAGC<b>ATGC</b>CTAAACTG
GGCAGAGCGCGA  CGTAAATTAC  GAGTAAAAGGAGGGAGGAGCATTAAGCC<b>ATGC</b>CTACTG
GGCAGAGCGCGA  CTAAATTTAC  GAGTAAAGGAGGGAGGAGCATAGCC<b>ATGC</b>CTAAACTG
                          --------------------------------------
                                        lookahead
</pre>
And now we've finally found a once-in-each-sequence hit so we have a safe division point:
```
GGCAGAGCGA    CGTAAATTAC  GAGTAAAGGAGGGGAGAGCATTAAGCATGC    CTAAACTG
GGCAGAGCGCGA  CGTAAATTAC  GAGTAAAAGGAGGGAGGAGCATTAAGCCATGC  CTACTG
GGCAGAGCGCGA  CTAAATTTAC  GAGTAAAGGAGGGAGGAGCATAGCCATGC     CTAAACTG
```

In this way, Trycycler msa partitions the sequence into separate chunks while avoiding putting chunk boundaries in ambiguous or repetitive parts of the sequence.