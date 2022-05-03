The three tools used for binning of assemblies - bwa, samtools, and metabat, were piped together (see `04D_bwa_metabat.job` in `~/code`).

## Read coverage
Reads were aligned to contigs using bwa, producing a .sam file. This was piped directly into `samtools sort` to compress the .sam file to a .bam file. The .bam files were ca 3.8GB in size for the oxic sample and 4.5GB in size for the anoxic sample. The bam file was fed to `jgi_summarize_bam_contig_depths`, included in the metabat package, to create a file specifying the coverage depth for each contig. Most contigs had between 5x and 20x coverage. Additionally, paired-end data was used to make a paired.txt file, recording read pairs that spanned over two contigs.

## Binning
Binning was done with metabat (04D) using specific mode and including paired read information. Bin names were changed to not contain '.' using the script 03D. 18 bins were created for the sample taken from the oxic environment, 31 bins were created for the sample from the anoxic environment.

## Binning quality evaluation
Binning QC was done using CheckM (05D) to check for completeness, contamination, and to what taxa the bins likely belong (output in results folder, e.g. [for the oxic sample](https://github.com/alexzord/plankton2022/blob/main/results/checkm/SRR4342129/qa.out)). From this point, only bins with >50% completeness and <14% contamination were chosen for later analysis, i.e. 6 bins from the oxic sample (SRR4342129) and 12 bins from the anoxic sample (SRR4342133).
Which bins:
> ! SRR4342129: bin_10.fna  bin_11.fna  bin_12.fna  bin_2.fna  bin_3.fna  bin_8.fna   
> ! SRR4342133: bin_10.fna  bin_13.fna  bin_17.fna  bin_19.fna  bin_22.fna  bin_29.fna  bin_30.fna  bin_4.fna  bin_5.fna  bin_6.fna  bin_7.fna  bin_9.fna

As the bins in .fasta format would be often required in later steps, the bins were re-constructed from the 'final.contigs.fa' and contig IDs an saved, similarly to what has previously been done at runtime (see 04D).