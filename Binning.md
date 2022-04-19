The three tools used for binning of assemblies - bwa, samtools, and metabat, were piped together (see `04D_bwa_metabat.job` in `~/code`).

## Read coverage
Reads were aligned to contigs using bwa, producing a .sam file. This was piped directly into `samtools sort` to compress the .sam file to a .bam file. The .bam files were ca 3.8GB in size for the oxic sample and 4.5GB in size for the anoxic sample. The bam file was fed to `jgi_summarize_bam_contig_depths`, included in the metabat package, to create a file specifying the coverage depth for each contig. Most contigs had between 5x and 20x coverage. Additionally, paired-end data was used to make a paired.txt file, recording read pairs that spanned over two contigs.

## Binning
Binning was done with metabat using specific mode and including paired read information. 18 bins were created for the sample taken from the oxic environment, 31 bins were created for the sample from the anoxic environment.

## Binning quality evaluation