In brief, the steps involved in getting a Trycycler consensus assembly are:
* Create multiple independent assemblies of the same isolate from a long-read set:
  * Save these as `assembles/*.fasta`.
* Run Trycycler cluster to group similar contigs together:
  * `trycycler cluster --assemblies assemblies/*.fasta --out_dir trycycler`