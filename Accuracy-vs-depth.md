This page shows the results of a mini study I did examining the effect of Nanopore read depth on sequence accuracy. It should help with the common question of 'How deep should I sequence?'


## Introduction and methods

The inspiration for this study was a particularly deep Nanopore sequencing run we ([the Holt Lab](https://holtlab.net/)) did on a _Klebsiella_ isolate. The resulting reads were long (N50 of ~40 kbp) and deep (about 800×), and therefore provided a nice opportunity to test the effect of sequencing depth on assembly accuracy. I first produced a polished reference assembly for this genome using all available Nanopore and Illumina reads. This went well (with one complication, see [the appendix](#appendix-sequence-heterogeneity)), and I treated this reference assembly as 100% accurate.







## Methods and results

### Flye and Flye+Medaka

I produced 400 random subsamples of my reads with [seqtk](https://github.com/lh3/seqtk), ranging from 0× to 400× depth. I spaced these subsamples evenly on a square-root scale (looks nice when plotted on a square-root scale in the results below). Each read subset was assembled with [Flye](https://github.com/fenderglass/Flye), the chromosome was extracted and rotated to a consistent starting position, and then the assembly was polished with [Medaka](https://github.com/nanoporetech/medaka). I then did a global alignment to my reference chromosome and quantified the accuracy using [BLAST identity](https://lh3.github.io/2018/11/25/on-the-definition-of-sequence-identity).

Here are the results, with accuracy plotted as [Phred qscores](https://en.wikipedia.org/wiki/Phred_quality_score):

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/accuracy_qscore_flye.png" alt="Qscore results: Flye" width="80%"></p>

Lots of interesting things to note:
* Flye was an incredibly reliable assembler! It only failed to produce a complete chromosomal contig when read depth was ~10× or less. I'm sure this was helped by the big read N50 and the relative simplicity of the genome (it had no large repeats), but it reinforces my opinion that Flye is the best assembler for bacterial genomes.
* The accuracy of Flye assemblies maxed out at ~Q35.5, and it reached this accuracy at a depth of ~50×. I.e. very high read depths did not improve Flye assembly accuracy.
* The accuracy of Flye+Medaka assemblies maxed out at ~Q46, and it reached this accuracy at a depth of ~250×. So very high depths _are_ beneficial when polishing with Medaka.
* I was impressed by Medaka's performance: given sufficient read depth, it could fix about 90% of the errors in a Flye assembly. Also, Medaka only ever made an assembly better, never worse, even at low read depths.
* Some of the assemblies (about 7% of the total) fell considerably below the main curve. These were cases where there was a medium-scale misassembly, e.g. a 500 bp mistake.




### Trycycler and Trycycler+Medaka


I also wanted to test Trycycler in a similar manner, but Trycycler assemblies take a bit more work – unlike Flye assemblies, they can't be fully automated. I therefore did not assemble all 400 read subsets with Trycycler! Instead, I only performed 15 Trycycler assemblies, ranging from 36× to 400× depth. These were then polished with Medaka and assessed the same way as the Flye assemblies.


## Conclusions



## Appendix: sequence heterogeneity