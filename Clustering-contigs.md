Subsequent steps of Trycycler will operate on one replicon at a time. The goal of this step is therefore to cluster the contigs of your multiple input assemblies into per-replicon groups. It also serves to exclude any spurious or terribly misassembled contigs.



## Requirements

Before this step, you'll need multiple separate assemblies for your isolate (see [[Generating assemblies for Trycycler]]).

You'll also need the long-read set for your isolate. I'd recommend using the entire long-read set here, not one of the subsampled sets you used for assembly. If you have a truly enormous number of reads, some light QC at this step might make sense, but don't do too much QC. I.e. err on the side of too many reads not too few.



## Concept

The goal of this step is to cluster the contigs of your multiple input assemblies into per-replicon groups. For example, let's assume you have eight input assemblies of a bacterial isolate, and this isolate's genome has one chromosome and two plasmids. Ideally, each of the assemblies has three contigs (one for each of the replicons), but it may not be so simple. Perhaps one of the assemblies is missing a plasmid. Perhaps one of the assemblies has a spurious extra contig. Or perhaps one of the assemblies has accidentally assembled the two plasmids together into a single contig.



## Running trycycler cluster

Assuming your assemblies are all `*.fasta` files in an `assemblies` directory, this is how you would run Trycycler cluster:
```
trycycler cluster --assemblies assemblies/*.fasta --out_dir trycycler
```

This command will carry out complete-linkage clustering of all contig sequences based on their [Mash distance](https://mash.readthedocs.io/en/latest/distances.html). You can adjust the clustering distance threshold with the `--distance` option. The default threshold is 0.01. Smaller thresholds (e.g. 0.005) can result in a larger number of tighter clusters. Larger thresholds (e.g. 0.02) can result in a smaller number of looser clusters.

For brevity, this step also assigns letters to each of the input assemblies. This is mainly for brevity, so something like `e_coli_sample_45_flye_assembly_1_read_subset_1.fasta` can be subsequently referred to as `A` in Trycycler's output.



## Output

Trycycler cluster will create an output directory (`trycycler` in the example above) which contains the following:
* `contigs.phylip`: a matrix of the Mash distances between all contigs in [PHYLIP format].(https://www.mothur.org/wiki/Phylip-formatted_distance_matrix)
* `contigs.newick`: a [FastME](https://academic.oup.com/mbe/article/32/10/2798/1212138) of the contigs built from the distance matrix.
* One directory for each of the clusters. These directories each contain a subdirectory names `1_contigs` which contains the FASTA file(s) for the contig(s) in the cluster.



## Choose your clusters

It is now up to you to choose which of the clusters are good/real and which are bad/spurious. This can be somewhat subjective, so there is not an exact procedure for you to follow.

Generally speaking, a good cluster contains many contigs (ideally one from each assembly) which are all very close to each other. A poor cluster contains a small number of contigs (maybe just one). The Newick tree file may be useful in making these decisions, though interpret it with a grain of salt, as the contig sequences are not necessarily related in a clean tree-like manner.

If you have prior knowledge about what your genome should look like, that information might be useful in deciding which clusters are good. E.g. if you happened to know that your genome contains a 150 kbp plasmid, then you can expect one of your good clusters to contain contigs of about that size.

If and when you decide that a particular cluster is bad, you can delete its entire directory (e.g. `cluster_002`) at this point. You can also delete individual contigs from a cluster (e.g. `trycycler/cluster_002/1_contigs/A_contig_3.fasta`) that you do not want to use. You should be left with only the good clusters before proceeding to the next step (Trycycler align).



## Clustering examples

I'll show a few examples below so you know what kind of things to expect.

#### Example 1

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_1.png?token=ABV2B4ZTTDDQ34BHCWY57VK6IYDQC" alt="Clustering example 1" width="400">
            This is a tidy clustering example. Every contig falls into one of three tight clusters. Cluster 1 contains long sequences and so probably contains the chromosome. Clusters 2 and 3 have shorter sequences and probably contain plasmids.<br><br>
            You might have noticed that there are some odd contig lengths in cluster 3: two are ~6 kbp, two ~12 kbp and one ~9 kbp. Despite these length differences, they have clustered together reasonably well (i.e. they have very similar k-mer sets according to Mash). The most likely explanation is that there were some circularisation issues with this plasmid – an unfortunately common problem with small plasmids in long-read assemblies. E.g. perhaps the real plasmid size is ~6 kbp, but some assemblies have duplicated it entirely (to ~12 kbp) and one assembly partially duplicated it (to ~9 kbp). This cluster is okay for now, but the length differences will need to be rectified at a later step (Trycycler align).
        </td>
    </tr>
</table>



#### Example 2

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_2.png?token=ABV2B44LQQRR3APNICKK6MC6IYESE" alt="Clustering example 2" width="400">
            Clusters 1 and 3 look pretty solid in this example. However, one of the contigs in cluster 3 (G_ctg3) has a bizarre length compared to the rest of the cluster and will need to be fixed/excluded before running Trycycler align.<br><br>
            Cluster 2 looks okay, though there are two closely-related singleton clusters: 4 and 6. Since clusters 4 and 6 only have one sequence each, my best guess is that they represent fragments or misassemblies of the cluster 2 plasmid and should therefore be excluded. Clusters 5 and 7 are completely distant from everything else and should almost certainly be excluded.<br><br>
            I would therefore consider clusters 1, 2 and 3 to the be the 'real' clusters in this case. Clusters 4, 5, 6 and 7 could be deleted/ignored.
        </td>
    </tr>
</table>



#### Example 3

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_3.png?token=ABV2B44WCMHNNU7JRFEBGCC6IYESK" alt="Clustering example 3" width="400">
            Cluster 1 in this example looks like the chromosome and is straightforward and solid.<br><br>
            Cluster 2 has a couple oddities: two of its contigs (E_Utg1 and F_Utg0) didn't group with the others as nicely in the tree, and two others (G_ctg2 and H_ctg2) seem a bit shorter than the rest. You could delete the strange contigs now and reduce the cluster to the four other contigs (A_contig_2, B_contig_3, C_utg000003c and D_utg000003c). Or you could just proceed and see if they cause problems later when running Trycycler align (and delete them then if they do).<br><br>
            Cluster 3 looks good. Its closeness to cluster 2 on the tree probably indicates that the cluster 2 plasmid and cluster 3 plasmid share some sequence in common.<br><br>
            Cluster 4 only has two contigs, but it looks like there are two other contigs (A_contig_6 and B_contig_6) which are close but didn't quite make it into the same cluster. It might be worth trying a slightly larger <code>--distance</code> value so those combine into a single cluster of four contigs.<br><br>
            Clusters 5 and 6 look good, though it's a shame that they don't have more contigs. This isn't too surprising – small plasmids are sometimes tough for long-read assemblers. Finally, cluster 7 looks to be spurious junk and can be thrown out.
        </td>
    </tr>
</table>



#### Example 4

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_4.png?token=ABV2B46ZPWJYUE7BJ6PDTHK6IYESO" alt="Clustering example 4" width="400">
            Cluster 1 in this example looks good. Cluster 2 is close to cluster 1 but contains a shorter contig (probably an incomplete assembly of the chromosome) and can be thrown out.<br><br>
            A similar situation has happened with clusters 3 and 7: cluster 3 looks good and cluster 7 is an outgroup with a single shorter contig. I would toss out cluster 7.<br><br>
            Cluster 4 looks good except that the small plasmid length problem has shown up again: two of the contigs are double the length of the other two. These probably contain duplicated plasmid sequences and will need to be manually fixed up before running Trycycler align.<br><br>
            Clusters 5 and 6 are interesting. My first guess is that they represent the same plasmid but were just a bit too divergent to cluster together (and again had a length duplication). It would be worth investigating a bit to see if this is indeed the case. If it is, I would try running Trycycler cluster again with a slightly larger <code>--distance</code> value to get those two clusters to combine into one.
        </td>
    </tr>
</table>



#### Example 5

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_5.png?token=ABV2B4YHBCGHHEEW7OVOVQC6IYETY" alt="Clustering example 5" width="400">
            At first glance this example seems to be a total mess! So many isolated clusters. However, a closer look reveals that most of these come from assemblies G and H. So it's not actually that bad – just two of our eight input assemblies generated a lot of spurious contigs that we can ignore.<br><br>
            Clusters 1, 2 and 3 all look nice to me and can be kept as is.<br><br>
            Cluster 5 also looks good – it's just that clusters 34 and 35 (probably incomplete assemblies of the cluster 5 plasmid) make it look odd in the tree. Also, one of the cluster 5 contigs (F_Utg3) is about three times longer than the rest, so this small plasmid may have been tripled in that contig.
        </td>
    </tr>
</table>



#### Example 6

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_6.png?token=ABV2B43MPJMQ7OCQ6V7EQHC6IYETM" alt="Clustering example 6" width="400">
            Most of the clusters here look clean: 1, 2, 3, 4, 5 and 6 all look pretty good. Cluster 8 looks spurious and I would thrown it out. Clusters 7, 9 and 10 look like not-quite-right assemblies of the cluster 6 
 plasmid, and I'd throw them out as well.<br><br>
            Cluster 11 is a tricky one. It could be a very small plasmid which only showed up in two of the eight input assemblies, in which case it would be legit. Or it could be that assemblies A and B both created the same spurious nonsense. A closer look at those sequences would probably be warranted to decide which is the case.
        </td>
    </tr>
</table>



#### Example 7

<table>
    <tr>
        <td>
            <img align="right" src="https://raw.githubusercontent.com/wiki/rrwick/Trycycler/images/clustering_example_7.png?token=ABV2B4ZK2BPL357V2ZEPEIK6IYEUE" alt="Clustering example 7" width="400">
            This is a particularly messy example! The chromosome looks to be in cluster 1, though it's odd that only four of the eight assemblies managed to get in that cluster – the rest being in clusters 2 and 3. Clusters 5, 6 and 22 don't look too bad either.<br><br>
            Cluster 7 is very weird. It has tons of representatives, often multiple ones from the same assembly (especially D). It's not clear what's going on here, but I don't like it.<br><br>
            A case like this raises a lot of questions, so I would probably back up and see if I can't get cleaner assemblies, perhaps by tweaking the assembler parameters or by QCing the input reads. Hopefully some strategy would lead to cleaner looking clusters that would give me more confidence to continue.
        </td>
    </tr>
</table>
