Most bacterial replicons are circular, which is relevant for Trycycler in two ways: getting a clean circularisation (no gap or overlap) and getting a consistent starting point.


## Clean circularisation




## Starting point

A circular sequence can potentially start at any point on either strand and still be a valid assembly. However, when reconciling multiple alternative contigs (in [[Trycycler align|Aligning contigs]]), it is necessary to make all sequences consistent with each other – i.e. start at the same point and on the same strand.

By convention, Trycycler will try to start the contigs at a replication initiator protein gene sequence like [_dnaA_](https://www.uniprot.org/uniprot/P03004). To be a suitable starting point, the starting sequence must be in each of the contigs and only occur once in each contig.

If a replication initiator protein gene sequence can't be found, Trycycler will randomly select a subsequence which is present in each of the contigs only once and use that as the starting sequence.