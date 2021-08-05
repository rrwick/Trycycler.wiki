This page shows the results of a mini study I did examining the effect of Nanopore read depth on sequence accuracy. It should help with the common question of 'How deep should I sequence?'


## Introduction and methods

The inspiration for this study was a particularly deep Nanopore sequencing run we ([the Holt Lab](https://holtlab.net/)) did on a _Klebsiella_ isolate. The resulting reads were long (N50 of ~40 kbp) and deep (about 800×), and therefore provided a nice opportunity to test the effect of sequencing depth on assembly accuracy.

I first produced a polished reference assembly for this isolate using all available Nanopore and Illumina reads. This went well (with one complication, see [the appendix](#appendix-sequence-heterogeneity)), and I treat this reference assembly as 100% accurate.

I then produced 400 random subsamples of my reads with [seqtk](https://github.com/lh3/seqtk), ranging from 0 to 400× depth. I spaced these subsamples evenly on a square-root scale (looks nice when plotted on a square-root scale in the results below). Each read subset was assembled with [Flye](https://github.com/fenderglass/Flye), the chromosome was extracted and rotated to a consistent starting position, and then the assembly was polished with [Medaka](https://github.com/nanoporetech/medaka).






## Results



## Conclusions



## Appendix: sequence heterogeneity