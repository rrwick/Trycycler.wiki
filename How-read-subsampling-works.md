The Trycycler subsample command exists to turn a single long-read set into multiple read subsets that can be used to [[generate input assemblies for Trycycler|Generating assemblies]]. Here are the steps in its operation:



## Step 1: shuffling

The first thing Trycycler subsample does is randomly shuffle the reads. This is to account for any trends in the read set. For example, some Oxford Nanopore sequencing runs suffer from a drop in read quality as the run progresses, so if your reads are in temporal order, the first _n_ reads could be better than the last _n_ reads. Randomly shuffling the reads protects against this.



## Step 2: determining the subset depth

Trycycler subsample then decides what read depth each subset will be. This involves balancing two somewhat contradictory goals:
* Maximising the independence of the read subsets.
* Ensuring sufficient read depth in each subset for a good assembly.

This goals can be contradictory because higher subset read depths can help with assembly but decrease independence (due to more overlap between subsets). Conversely, lower subset read depths can make assembly harder but increase independence.

Trycycler subsample uses this function to find a read subset depth: <em>y</em> = <em>m</em>log<sub>2</sub>(4<em>x</em>/<em>m</em>)/2
* _x_ is the full read set depth, _y_ is the subsampled read depth and _m_ is the minimum subset read depth
* The deeper your input reads, the deeper your read subsets will be (but only with logarithmic growth).
* [Explore this function interactively on Desmos!](https://www.desmos.com/calculator/ueuqtfrebs)

In plain language, this function says that an input read set of 25× depth will result in subsets of 25× depth (i.e. they'll be the same as the input set). It then requires a quadrupling of the input depth to add another 25× depth to the subsets. So 100× input depth gives 50× subset depth, 400x input depth gives 75× subset depth, 1600× input depth gives 100× subset depth, etc. The `--min_read_depth` option lets you change the value of _m_.

I chose these values because 25× is a good lower bound (i.e. a read set of these depth might assemble well but it might not), 50× is a good target (all assemblers seem to work well in this range) and anything over 100× is unlikely to improve assemblies.



## Step 3: assigning reads to subsets

Trycycler cluster puts the same number of reads in each subset, calculated (using the mean read length) to give the target subset read depth. So the different subsets won't have the exact same depth, but they will be close.

To maximise the independence of the subsets, the starting index is offset by <em>r</em>/<em>c</em>, where _r_ is the read count and _c_ is the subset count. The value of _c_ is controlled by the `--count` option.

Furthermore, the subsets are not save consecutively, as this would make adjacent subsets more likely to overlap. In the [[Generating assemblies]] instructions, I use one assembler for subsets 1-3, another for 4-6, etc. So to ensure that adjacent subsets (which are likely to be given to the same assembler) are more independent, they are saved in an interleaving fashion: e.g. 0, 6, 1, 7, 2, 8, 3, 9, 4, 10, 5, 11.



## Illustrated examples

In each of these examples, the shuffled input reads are shown as a horizontal black bar at the top. The subsets coloured bars, with their position indicating how much they overlap with each other.



### Example 1

This example is for a typical scenario: the input read set is 150× depth, we're making 12 subsets (the default) and we're using a minimum read depth of 25 (the default). The subset depth in this case is 57.3×, a little over 1/3 of the input depth.

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/read_subsets_1.png" alt="Read subset example 1" width="60%"></p>

In this example, each read set is completely independent from a couple others but has some shared reads with most other sets. For example, read set 1 has no overlap with sets 2, 4 and 1, but it does overlap somewhat with the other sets.



### Example 2

This example represents a case where the reads are on the sparse side: the input read set is only 60× depth (again using the defaults of subsets = 12 and min depth = 25×). Since we have input read depth, Trycycler has made the subset depth lower as well: 40.8×.

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/read_subsets_2.png" alt="Read subset example 2" width="60%"></p>

In this case, none of the subsets are completely independent from each other. That's unfortunate, but with only 60× depth, it's hard to avoid!



### Example 3

This example shows a case with a delightful 800× depth (again using the defaults of subsets = 12 and min depth = 25×). The subset depth in this case is calculated to be 87.5×, about 1/9 of the input depth.

<p align="center"><img src="https://github.com/rrwick/Trycycler/wiki/images/read_subsets_3.png" alt="Read subset example 3" width="60%"></p>

The large input depth in this example has given us an ideal result. The subsets are deeper than in the the previous two examples, which might help them to assemble better. And they are quite independent, with each subset only sharing some overlap with two others.
