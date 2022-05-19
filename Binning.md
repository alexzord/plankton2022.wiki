The three tools used for binning of assemblies - bwa, samtools, and metabat, were piped together (see `04D_bwa_metabat.job` in `~/code`).

## Read coverage
Reads were aligned to contigs using bwa, producing a .sam file. This was piped directly into `samtools sort` to compress the .sam file to a .bam file. The .bam files were ca 3.8GB in size for the oxic sample and 4.5GB in size for the anoxic sample. The bam file was fed to `jgi_summarize_bam_contig_depths`, included in the metabat package, to create a file specifying the coverage depth for each contig. Most contigs had between 5x and 20x coverage. Additionally, paired-end data was used to make a paired.txt file, recording read pairs that spanned over two contigs.

## Binning
Binning was done with metabat (`04D_bwa_metabat.job`) using specific mode and including paired read information. Bin names were changed to not contain '.' using the script `03D_binmove.sh`. 18 bins were created for the sample taken from the oxic environment, 31 bins were created for the sample from the anoxic environment.

## Binning quality evaluation
Binning QC was done using CheckM (`05D_checkm.job`) to check for completeness, contamination, and to what taxa the bins likely belong (output in results folder, e.g. [for the oxic sample](https://github.com/alexzord/plankton2022/blob/main/results/checkm/SRR4342129/qa.out)). From this point, only bins with >50% completeness and <14% contamination were chosen for later analysis, i.e. 6 bins from the oxic sample (SRR4342129) and 12 bins from the anoxic sample (SRR4342133).
Which bins:
> ! SRR4342129: bin_10.fna  bin_11.fna  bin_12.fna  bin_2.fna  bin_3.fna  bin_8.fna   
> ! SRR4342133: bin_10.fna  bin_13.fna  bin_17.fna  bin_19.fna  bin_22.fna  bin_29.fna  bin_30.fna  bin_4.fna  bin_5.fna  bin_6.fna  bin_7.fna  bin_9.fna

As the bins in .fasta format would be often required in later steps, the bins were re-constructed from the 'final.contigs.fa' and contig IDs an saved, similarly to what has previously been done at runtime (see `04D_bwa_metabat.job`).

## Questions from manual
### metabat

 - Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?   
Contig coverage is an estimate of how much of a given organism you had in your metagenomic data. Assuming that DNA-seq data is represented equally across the genome (as opposed to RNA-seq that has inherently uneven coverage), you would expect to see a similar representation of all parts of an organism's genome in your metagenomic data. This means that contigs coming from the same organism will have similar coverages, which helps grouping contigs.  
Tetranucleotide frequency is a characteristic that can help distinguish the genomes of different organisms. Three nucleotides would simply tell one of the codon frequency (which could also be used to distinguish species, to some extent). Five nucleotides should technically work as well, but imply a wider space of possible sequences, which would require more data and more calculations.  
 - Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.  
Do the numbers add up? Is this expected? What does it mean?  
Contigs in bins: `tot=0; for bin in bin*; do list=($(wc -l $bin)); more=${list[0]}; tot=$(( tot + more )); echo $tot; done`  
(Because my metabat output printed only the contig name in the 'bin' file, i.e. no sequence, no headers, only the contigs that belong in that bin).  
3364 binned contigs total in SRR4342129, 6043 binned in SRR4342133. Contigs total: 161,952 in SRR4342129, 166,148 in SRR4342133. There are by far more contigs that what have been binned. This is expected, since we have a lot of viruses (mainly phages) in our reads and their short and variable genomes are not easy to bin (but neither are we interested in them in this project).  
This means that most of the reads we have, we can either not place them in a bin, or they belong to an OTU that we have so little reads from, that it cannot form its own bin. This will bias us towards analysing only the most abundant organisms with the largest genomes.




### CheckM
**How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**  
CheckM uses a set of marker genes that it searches for in my bins. If it finds more copies that expected, this is telling of contamination. If it finds fewer copies than expected, this is telling of an incomplete assembly. The reliability of these generated values depends on the set of marker genes. Bacteria tend to duplicate their genes under certain (often stressful) conditions, so trusting the number of marker gene copies to be telling of completeness/contamination assumes that the set is selected so that these genes are never duplicated nor lost. The bins could be missing genes (or be contaminated with genes) outside of the marker gene set, so these values are decent approximations but are not conclusive.  
**What is the difference between the estimates of “contamination” and “heterogeneity”?**  
Contamination is the presence of excess marker genes, not expected in a pure sample. Heterogeneity is the fraction of the contaminating marker genes that are from a similar organism, e.g. a substrain of the species.  
**How precise are the taxonomic ID’s you initially got?**  
They provide a rough estimate, but CheckM mostly shows higher order taxa, e.g. domain or phylum, which is far from identifying the organism.  
**Is it useful to have a rough ID of your assembled genome? Why?**  
Yes, the approximate ID has helped me twice. First, it helped improve structural gene annotation by letting me specify which phylum the organism comes from when running prokka. Second, it helped me discard the placements of my bins done by phylophlan when using the CMG2122 database, as these were very much not in agreement with CheckM IDs. Instead, I chose the database that produced more coherent results, albeit with lower MASH distances.  


