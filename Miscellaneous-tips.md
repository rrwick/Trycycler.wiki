## Canu assembly overlap

Canu usually makes good quality assemblies, but it often produces more start-end overlap than other assemblers. [Read more about this here](https://f1000research.com/articles/8-2138). This is especially true when your read N50 is large, sometimes resulting in start-end overlaps in excess of 50 kbp. And sometimes the overlapping regions of a contig (the start and end) can be of lower sequence quality.

This means that contigs from Canu assemblies often need some sequence trimmed from their start/end in order to make Trycycler reconcile complete successfully. So if your Canu contig isn't working with Trycycler reconcile, you can try deleting some sequence (e.g. a couple kbp) from its start and end, and then try again.