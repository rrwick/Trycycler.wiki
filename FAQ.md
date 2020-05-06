### How do I run Trycycler on linear replicons?

While Trycycler was built to work with circular replicons, it should work fine with linear replicons too! Just use the `--linear` option when running `trycycler reconcile` and `trycycler consensus`. However, if your replicon is linear, you'll probably want to ensure consistent start and end sequences after running `trycycler cluster` and before running `trycycler reconcile`. This will ensure that none of the contig-to-contig alignments start or end with a large indel.



### Will Trycycler work on large/diploid genomes?

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.



### What's with the name?

Trycycler is something of a sequel to [Unicycler](https://github.com/rrwick/Unicycler), a tool I made for hybrid bacterial genome assembly. Before I started development, [Torsten Seemann](https://github.com/tseemann) and I were discussing the possibility of combining multiple separate long-read assemblies into a more confident consensus, and he suggested the name 'Trycycler' for such a tool.