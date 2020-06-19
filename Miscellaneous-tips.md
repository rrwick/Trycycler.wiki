## Manually fixing overlap

Replicons sometimes suffer from too much start-end overlap for Trycycler reconcile to continue. E.g. an 18 kbp plasmid which has assembled into a 29 kbp contig (~11 kb of duplicated sequence). For smaller plasmids, a complete doubling of the plasmid is possible. This is most common in Canu and Flye assemblies, but it can happen in other assemblers as well.

This can result in Trycycler reconcile refusing to continue like this:
```
Input contigs:
  trycycler/cluster_006/1_contigs/A_tig00000004.fasta (29,356 bp)
  trycycler/cluster_006/1_contigs/B_contig_2.fasta (18,017 bp)
  trycycler/cluster_006/1_contigs/C_utg000002c.fasta (18,103 bp)
  trycycler/cluster_006/1_contigs/D_bctg00000001.fasta (18,186 bp)
  trycycler/cluster_006/1_contigs/E_Utg1.fasta (17,838 bp)

...

Relative sequence lengths:
  A_tig00000004:  1.000  1.629  1.622  1.614  1.646
  B_contig_2:     0.614  1.000  0.995  0.991  1.010
  C_utg000002c:   0.617  1.005  1.000  0.995  1.015
  D_bctg00000001: 0.619  1.009  1.005  1.000  1.020
  E_Utg1:         0.608  0.990  0.985  0.981  1.000

Error: there is too much length difference between contigs. You must either
exclude or repair the offending contig sequences and then try running trycycler
reconcile again. If one of the sequences is too long, it could be due to excessive
circularisation overlap, and trimming that overlap may allow trycycler reconcile
to continue.
```

In this case, it is clear that contig `A_tig00000004` has an abnormal length relative to the other contigs. I usually solve cases like this by manually finding and fixing the overlap:
* Ppen the `A_tig00000004.fasta` file in a text editor (like [Atom](https://atom.io/)).
* Select a small (~50 bp) sample of sequence from near the start of the contig.
* Search for that sequence in the whole contig.
* Ideally, I will find two instances of that sequence: the one I originally selected and another much further on.
* If the spacing between the two instances corresponds to the apparent true length of the contig (~18 kbp in this case), then I assume they represent a single and complete copy of the plasmid sequence.
* I then use the text editor to delete everything before the first instance and everything after (and including) the second instance. This will give a cleanly circularised contig that should be accepted by Trycycler reconcile:
```
Input contigs:
  trycycler/cluster_006/1_contigs/A_tig00000004.fasta (17,940 bp)
  trycycler/cluster_006/1_contigs/B_contig_2.fasta (18,017 bp)
  trycycler/cluster_006/1_contigs/C_utg000002c.fasta (18,103 bp)
  trycycler/cluster_006/1_contigs/D_bctg00000001.fasta (18,186 bp)
  trycycler/cluster_006/1_contigs/E_Utg1.fasta (17,838 bp)

...

Relative sequence lengths:
  A_tig00000004:  1.000  0.996  0.991  0.986  1.006
  B_contig_2:     1.004  1.000  0.995  0.991  1.010
  C_utg000002c:   1.009  1.005  1.000  0.995  1.015
  D_bctg00000001: 1.014  1.009  1.005  1.000  1.020
  E_Utg1:         0.994  0.990  0.985  0.981  1.000
```

