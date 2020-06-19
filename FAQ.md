## Why isn't Trycycler a fully automated process?

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.



## Can Trycycler help me to assemble my difficult genome?

You should think of Trycycler as a tool that helps you take a genome which is reasonably easy to assemble and make it as perfect as possible. It's _not_ a tool that helps you to take a very difficult genome and get it assembled.

So if your read set is particularly challenging to assemble (e.g. it has lots of big repeats) and you're getting poor assemblies (e.g. inconsistent or fragmented contigs), then Trycycler will probably _not_ help you. If you're in this situation, you'll probably need a better long-read set: longer, deeper and more accurate.




## How do I run Trycycler on linear replicons?

While Trycycler was built to work with circular replicons, it should work fine with linear replicons too! Just use the `--linear` option when running `trycycler reconcile` and `trycycler consensus`. However, if your replicon is linear, you'll probably want to ensure consistent start and end sequences after running `trycycler cluster` and before running `trycycler reconcile`. This will ensure that none of the contig-to-contig alignments start or end with a large indel.



## Will Trycycler work on eukaryote genomes?

The short answer is: probably not. This is because Trycycler assumes that long-read assemblers can at least somewhat reliably assemble your genome to completion, i.e. one contig per replicon without any major misassemblies. In my limited experience with eukaryote genomes, this isn't usually the case, due to genome complexity and/or diploidy.

However, if you have very long, very deep read sets and you _can_ reliably get chromosome-scale contigs, then by all means, give Trycycler a try!



## What's with the name?

Trycycler is something of a sequel to [Unicycler](https://github.com/rrwick/Unicycler), a tool I made for hybrid bacterial genome assembly. Before I started development, [Torsten Seemann](https://github.com/tseemann) and I were discussing the possibility of combining multiple separate long-read assemblies into a more confident consensus, and he suggested the name 'Trycycler' for such a tool.



## Should I use Unicycler or Trycycler to assemble my bacterial genome?

Assuming you have both long and short reads, then [Unicycler](https://github.com/rrwick/Unicycler) and [[Trycycler+polish|Polishing after Trycycler]] are both viable options for assembly. Which should you use?

If you have lots of long reads (100× depth or more), use Trycycler+polish. If you have sparse long reads (20× or less) use Unicycler. If your long reads fall between those values, it might be worth trying both approaches.

Unicycler works best when the short-read set is very good (deep and complete coverage) which yields a nice short-read assembly graph for scaffolding. Conversely, when Unicycler fails, it's usually due to problems with the short-read assembly graph. The Trycycler+polish approach is much less dependent on the quality of the short-read set. However, Trycycler requires a deep long-read set while Unicycler does not.

I have also seen occasions where small misassemblies occur _within_ short-read contigs in Unicycler (made by [SPAdes](http://cab.spbu.ru/software/spades/)). This usually happens in repetitive regions of the genome. Since Unicycler builds its final assembly by scaffolding the short-read contigs, any misassemblies they contain will persist in the final assembly. Trycycler seems to do much better in such regions.

Unicycler was built in a different time (2016) when long-read sets could be sparse, so it was necessary to rely more on short-read sets. Since then, improvements in Oxford Nanopore yield have largely fixed that problem. So as I write this in 2020, I view Trycycler+polish as the primary way to do a hybrid bacterial genome assembly, with Unicycler as a fall-back option for cases where your short-read set is good but your long-read set is weak.



## Do I need to use multiple different assemblers for Trycycler's input?

In the [[Generating assemblies for Trycycler]] instructions, I use multiple different assemblers to generate the input assemblies for Trycycler. You might wonder if instead you could just use one assembler, e.g. a favourite like [Flye](https://github.com/fenderglass/Flye).

This could definitely work, so you are welcome to try this approach if you want. However, I have noticed cases where one assembler tends to make the same mistake, even on different read subsets. Using multiple assemblers helps to guard against this possibility.



## What about Canu?

You might have noticed that in [[Generating assemblies for Trycycler]], I didn't include Canu as one of the assemblers. This is for two reasons. The first is that Canu is usually slower than other options, and so I often avoid it due to impatience.

The second reason is that Canu often produces more start-end overlap than other assemblers. [Read more about this here](https://f1000research.com/articles/8-2138). This is especially true when your read N50 is large, sometimes resulting in start-end overlaps in excess of 50 kbp. And sometimes the overlapping regions of a contig (the start and end) can be of lower sequence quality.

This means that contigs from Canu assemblies often need some sequence trimmed from their start/end in order to make Trycycler reconcile complete successfully. So if your Canu contig isn't working with Trycycler reconcile, you can try deleting some sequence (e.g. a couple kbp) from its start and end, and then try again.