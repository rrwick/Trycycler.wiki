## Introduction

This page shows the results of a mini-study I did examining the effect of Nanopore read depth on sequence accuracy. It should help with the common question of 'How deep should I sequence?'

The inspiration for this mini-study was a particularly deep whole-genome Nanopore sequencing run we ([the Holt Lab](https://holtlab.net/), in particular [Louise](https://twitter.com/JuddLmj) and [Kelly](https://twitter.com/KelWyres)) did on a _Klebsiella_ isolate. The resulting reads were long (N50 of ~40 kbp) and deep (about 800×), and therefore provided a nice opportunity to experiment with assemblies of varying depth.







## Methods and results

### Flye and Flye+Medaka
I first produced a polished reference assembly for this genome using all available Nanopore and Illumina reads. This went well (with one complication, see [the appendix](#appendix-sequence-heterogeneity)), and I treated this reference assembly as 100% accurate.

I then produced 400 random subsamples of my reads with [seqtk](https://github.com/lh3/seqtk), ranging from 0× to 400× depth. I spaced these subsamples evenly on a square-root scale (looks nice when plotted on a square-root scale in the results below). Each read subset was assembled with [Flye](https://github.com/fenderglass/Flye), the chromosome was extracted and rotated to a consistent starting position, and then the assembly was polished with [Medaka](https://github.com/nanoporetech/medaka). I then did a global alignment to my reference chromosome and quantified the accuracy using [BLAST identity](https://lh3.github.io/2018/11/25/on-the-definition-of-sequence-identity).

Here are the results, with accuracy plotted as [Phred qscores](https://en.wikipedia.org/wiki/Phred_quality_score):

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/accuracy_qscore_flye.png" alt="Qscore results: Flye" width="80%"></p>

Lots of interesting things to note:
* Flye was an incredibly reliable assembler! It only failed to produce a complete chromosomal contig when read depth was ~10× or less. I'm sure this was helped by the big read N50 and the relative simplicity of the genome (it had no large repeats), but it reinforces my opinion that Flye is the best assembler for bacterial genomes.
* The accuracy of Flye assemblies maxed out at ~Q35.5, and it reached this accuracy at a depth of ~50×. I.e. very high read depths did not improve Flye assembly accuracy.
* The accuracy of Flye+Medaka assemblies maxed out at ~Q46, and it reached this accuracy at a depth of ~250×. So very high depths _are_ beneficial when polishing with Medaka.
* I was impressed by Medaka's performance: given sufficient read depth, it could fix about 90% of the errors in a Flye assembly. Also, Medaka only ever made an assembly better, never worse, even at low read depths.
* Some of the assemblies fell considerably below the main curve. This occurred in about 5–10% of the assemblies, depending on where you draw the line. These were cases with a medium-scale misassembly, e.g. a 500 bp mistake, large enough to significantly impact the overall qscore.

Another way I like to look at accuracy is the worst-100-bp identity, i.e. the minimum identity from a 100-bp sliding window over the assembly-to-reference alignment. This shows how bad an assembly is at its worst point, allowing one to distinguish assemblies which are uniformly good from those with local problems/misassemblies. Here are those values plotted:

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/accuracy_worst_100bp_flye.png" alt="Worst-100-bp results: Flye" width="80%"></p>

Things to note:
* Assemblies with a worst-100-bp identity over 90% are pretty good. Those from 80–90% are mediocre. And anything below 80% is pretty bad.
* Flye assemblies span the entire range of worst-100-bp identities. Medaka assemblies, in contrast, tend to cluster at the top or the bottom.
* This shows that Medaka can reliably fix not-too-big errors in a Flye assembly. E.g. Medaka can probably fix a 15-bp deletion (which would result in worst-100-bp identity of 85%). But if the error is too large (e.g. a 500-bp deletion), then Medaka cannot fix it.
* High depth assemblies seem to suffer from low worst-100-bp identities at about the same rate as lower depth assemblies. I.e. increased read depth does not protect against medium-to-large scale assembly errors.


### Trycycler and Trycycler+Medaka

I also wanted to test Trycycler in a similar manner, but Trycycler assemblies take a bit more work – unlike Flye assemblies, they can't be fully automated. I therefore did not assemble all 400 read subsets with Trycycler! Instead, I only performed 15 Trycycler assemblies (following the [[How to run Trycycler]] instructions), ranging from 36× to 400× depth. These were then polished with Medaka and assessed the same way as the Flye assemblies.

Here are the same plots shown above, now with Trycycler and Trycycler+Medaka points added:

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/accuracy_qscore_all.png" alt="Qscore results: all" width="80%"></p>

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/accuracy_worst_100bp_all.png" alt="Worst-100-bp results: all" width="80%"></p>

Interesting things:
* Trycycler gave a huge accuracy boost over Flye: about ~Q39 vs ~Q35.5. This equates to about half the total number of errors. This is because of the multi-assembler input of Trycycler. If I produce Trycycler assemblies using only Flye as input (instead of the Flye, Miniasm+Minipolish and Raven mix that I used), this boost goes away.
* Trycycler+Medaka assemblies don't have much of an accuracy advantage over a good Flye+Medaka assembly. I.e. assuming there isn't a big error which Medaka can't fix, a Medaka-polished assembly is equivalently good whether the input was from Flye or Trycycler.
* Trycycler assemblies reliably have a very good worst-100-bp identity. This is one of the main things Trycycler was designed to do, so I was happy to see this result!



## Conclusions

Here are the main conclusions I draw from this mini-study:
* Anything less than 10× Nanopore read depth will probably not assemble well.
* From 10× to 25× depth, a completed assembly may be possible, provided your read length is good enough. But the accuracy won't be great.
* 25× or more depth is probably enough to give you a decent assembly, but 50× is better.
* Running Medaka on a Nanopore assembly is always a good idea!
* If you want to maximise the accuracy of your Nanopore assembly, then up to 250× depth might be beneficial. You'll need to run Medaka to see these benefits.
* Flye assemblies are usually pretty good, but they can suffer from medium-to-large scale errors, even when read depth is high. Medaka can fix these errors if they aren't too big, but larger errors are not fixed by Medaka.
* Trycycler reduces the chance that there will be a medium-to-large scale error in the assembly. Flye assemblies seem to have a 5–10% chance of producing an error too large for Medaka to fix, but this chance is much lower in a Trycycler assembly (it occurred in none of the 15 Trycycler assemblies I did).

This mini-study only looked at sequence accuracy in a bacterial chromosome, but there are other reasons Trycycler can be beneficial. It can help guard against the inclusion of spurious contigs and the exclusion of genuine replicons. It can also let you subjectively see how assemblable your read set is, i.e. whether or not you need longer/deeper/better reads. So I recommend that for long-read bacterial genome assembly, you should use Flye when you need an automated assembly and Trycycler when you need the best possible assembly.



## Appendix: sequence heterogeneity

This mini-study also ended up demonstrating a frustrating challenge that sometimes interferes with bacterial whole-genome assembly: heterogeneity. Sometimes there is not _one_ correct underlying genome but rather a mixture of multiple underlying genomes. When this happens, the 'correct' assembly becomes ambiguous.

The genome I used here suffered from this problem. It had a 297 bp region which was flipped around! Sometimes the genome looked like this:
```
leading-sequence -> flippy-297-bp-sequence -> trailing-sequence
```
And sometimes it looked like this:
```
leading-sequence -> reverse-complement-of-flippy-297-bp-sequence -> trailing-sequence
```
I'm not sure if this sequence flipped once early in the growth of the colony or whether it was actively switching back and forth. There is no doubt some interesting underlying biology!

Since the long reads contained a mixture of these two variants, assemblers understandably got confused. They usually produced an assembly with either one version or the other, but sometimes produced an assembly that was a muddled mixture of the two. Trycycler does not necessarily fix problems like this, as it assumes you are assembling a single unambiguous genome.

For this mini-study, I dodged the problem by ignoring any sequencing errors in a 1 kbp window centred on this flippy sequence. But I'm haunted by the fact that complications of this type are difficult to spot. I only caught it in this genome because I was doing an in-depth analysis and noticed that errors tended to cluster in one particular region.

I'm not sure what the 'real' solution is for problems like these, but I suspect it will come from metagenomics. Metagenome assembly is hard because it has to deal with the possibility of strain mixtures, and you can think of sequence heterogeneity in an isolate as being a type of strain mixture. So perhaps we should be treating _every_ genome as if it's a metagenome. I look forward to seeing what the future holds for long-read metagenome assembly.