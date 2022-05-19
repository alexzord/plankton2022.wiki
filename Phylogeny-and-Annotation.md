## Annotation
### Prokka
Structural annotation was done using Prokka v.145 (script `07D_prokka.job`). At the beginning, some bins failed to be annotated due to duplicated contigs, only producing an .fna file as prokka output. These .fna files, one for each bin, served as input to run prokka a second time since these lacked the problematic duplications (copied to a new folder using `cp_from_backup.sh`).


### eggNOGmapper
Functional annotation was done using eggNOGmapper v 2.1.5 with prodigal, see script `08D_eggnog-simple.sh`. Number of annotated sequences was recovered using script `get_eggnog_numbers.sh`. For the oxic sample (SRR4342129), the number of annotated genes ranged from 993 to 3121, and for the anoxic sample (SRR4342133), the number of annotated genes ranged from 889 to 2730.

## Phylogeny
### PhyloPhlAn v3.0.2
Phylogenetic placement of bins was done with phylophlan v3.0.2, included in the BioBakery 3.0 module. Before a tree was constructed, phylophlan was used to identify bin taxa (phylophlan_metagenomic, see `06D_phylophlan1.job`). This placement was attempted using two databases - SGB.Jul19 and CMG2122 (`06D_phylophlan1_CMG.job`). Although CMG2122 gave more precise and better matching placements, these were not in agreement with the CheckM placements (and the top match was in most cases a 100% match to a Clostridium species). Therefore, the best matching taxon from the SGB.Jul19 databases was used to obtain appropriate references (using the Python script `cart.py` with the input `request.txt`, self-authored but using phylophlan reference lists). In total, 55 reference genomes from 18 taxa were obtained.


The reference genomes were used to construct a phylogenetic tree using phylophlan, see script `09D_phylophlan_tree_comb.job`. Prior to this, bin extensions were changed from .fa to .fna using the script `fa_to_fna.sh` to make phylophlan recognize them. Additionally, `sed "s/-//g"` was run on all to remove "--", present in the file from an unknown source (script `remove_--.sh`).  

Unfortunately, PhyloPhlAn3 did not work despite repeated attempts, quoting an error in the Python code of the program when trying to map the (translated) input genomes via Diamond (Error - `KeyError: 'map_aa'`), after having spent ca 18 CPU hours translating and cleaning the input genomes.

### ezTree

Phylogenetic placement was instead attempted using the ezTree pipeline (script `10D_ezTree.job`) using the same downloaded genomes and with the software:  
 > Prodigal v2.6.3: determine protein-coding regions in the genomes  >  
 > HMMER v3.2.1: find genes in contigs through a Pfam HMM  >  
 > muscle v5.1: do multiple sequence alignment  >  
 > Gblocks v 0.91b: eliminate poorly aligned sequences  >  
 > FastTree v2.1.10: build a tree

This required a manual download of both the ezTree script ([ezTree git](https://github.com/yuwwu/ezTree)) and [Gblocks](http://molevol.cmima.csic.es/castresana/Gblocks.html).  

According to ezTree output, there was not a single common Pfam family present in all of the genomes/bins supplied. The ezTree pipeline was re-ran (script `10DS_ezTree.job`), excluding bins that were less than 80% complete according to CheckM (placed in a separate folder). This time, the pipeline successfully found one gene that is shared across all the supplied genomes - Ribosomal protein L5 (PFAM accession number: PF00673). However, ezTree returned an empty tree file, and thus a tree could not be recovered despite the pipeline reporting completion.

### PhyloPhlAn v0.99
As neither PhyloPhlAn v3.x nor ezTree were delivering results (and the deadlines are approaching!), PhyloPhlAn v0.99 was also used to generate a tree using the script `13D_phylophlan99.job`. The bins were integrated into the PhyloPhlAn tree, containing over 3000 bacterial and archaeal organisms. Snapshots of where some of the most highly confident placements are shown below, as well as a 'full size' tree. Bin labels were added manually to the annotation file afterwards. The tree was visualized and annotated locally using FigTree v1.4.4 for Windows.  

![129_bin2+133_bin29](https://user-images.githubusercontent.com/98015009/168990625-75982413-69c6-4afc-aee8-91df3b894b14.PNG)
Figure 1a. Placement of oxic sample (SRR4342129) bin 2 (75% complete, 8% contaminated) and anoxic sample (SRR4342133) bin 29 (97% complete, 4% contaminated).  

![129_bin3+129_bin8+133_bin4](https://user-images.githubusercontent.com/98015009/168991138-1546ed25-6dd6-40e0-b69a-105c9895f21f.PNG)
Figure 1b. Placement of oxic sample (SRR4342129) bin 3 (88% complete, 17% contaminated) and bin 8 (73% complete, 9% contaminated) and anoxic sample (SRR4342133) bin 4 (71% complete, 6% contaminated).  

![133_bin19](https://user-images.githubusercontent.com/98015009/168991630-e348b604-236b-4db8-9ab2-ccbe0bf50840.PNG)
Figure 1c. Placement of anoxic sample (SRR4342133) bin 19 (99% complete, 1% contaminated). The best compiled bin according to CheckM.  

![133_bin9+129_bin12](https://user-images.githubusercontent.com/98015009/168991950-281e5eb9-75bf-4955-abe8-56969efea0f0.PNG)
Figure 1a. Placement of oxic sample (SRR4342129) bin 12 (81% complete, 1% contaminated) and anoxic sample (SRR4342133) bin 9 (68% complete, 1% contaminated). The phylogenetic placement of these was poorly determined, but the most expressed gene (biotin carboxylase) in both samples originated from these two bins (see [RNA expression](https://github.com/alexzord/plankton2022/wiki/RNA-expression) chapter of Wiki).

![plankton tree int nwk](https://user-images.githubusercontent.com/98015009/169166411-ec343e74-398e-4c17-bf52-69883eb3f649.png)
Figure 2. Full tree produced by integrating the bins into the phylophlan tree. Bins are highlighted, as best as possible.

PhyloPhlAn v0.99 was also used to make a tree with proteomes downloaded using the same `request.txt` file for `cart.py` with the `--aminoacid` option, similar to what has previously been attempted with PhyloPhlAn3 and ezTree. The download and tree construction was done using the script `14D_phyloOriginal.job`. The annotation file was created from the `cart.py` summary file using the script `tree_annot.sh` (bins added manually). To make the tree slightly more readable, annotation was terminated at the 6th level of annotation (levels vary between taxonomy entries, 6th level stretching from order to species). If given more time, I would fix this issue which lies in how `cart.py` summarizes the data.
  
![smalltree nwk](https://user-images.githubusercontent.com/98015009/169166587-81f14946-1667-4f33-ba56-4c9ce0e0ca3d.png)  

Figure 3. A more spacious tree constructed from sample genomes downloaded from NCBI and visualized using FigTree v1.4.4. Bins are highlighted.  
  
Bin 12 from SRR4342129 (oxic) and bin 9 from SRR4342133 (anoxic) seem to, once again, be the same species, but their placement is does not evoke much confidence as to what species they might be. Overall, this placement is in perfect agreement with the CheckM placement ([SRR4342129](https://github.com/alexzord/plankton2022/blob/main/results/checkm/SRR4342129/qa.out), [SRR4342133](https://github.com/alexzord/plankton2022/blob/main/results/checkm/SRR4342133/qa.out)), i.e. all bins that CheckM claimed to be bacteria are bacteria, and all archaea are archaea. Furthermore, bins given a more precise phylogenetic placement still share it, e.g. bin 11 from SRR4342129 and bin 30 from SRR4342133, both from the order Actinomycetales, are placed together and among other orders from the same class (Actinomycetia). Interestingly, bins 10, 13, and 19 from SRR4342133, determined by CheckM to be Gammaproteobacteria, are monophyletic with bin 6 (which was not given a placement more precise than it being a bacterium) and the families Chromatiaceae and Marinobacteraceae, which are also Gammaproteobacteria. Therefore, we can infer that bin 6 also belongs to the same clade - Gammaproteobacteria.

## MetaPhlAn
To determine the abundance of different organisms in the samples, MetaPhlAn 3.0.8 was used (script `11D_metaphlan.job`).  

Table 1. Most abuntant taxa in the oxic (SRR4342129) and the anoxic (SRR4342133) samples.  

|Taxon| TaxID | % abundance in oxic sample | % abundance in anoxic sample| comment |
|---|---|---|---|---|
|Viruses    |  10239   |54.11478 |50.50512||
|Bacteria    | 2      | 34.62693| 25.76211||
|Archaea      |2157    |11.2583  |23.73277||
|Cyprinid herpesvirus 3 (KHV)|180230 | 17.14815 |16.54698 |most abundant species in both samples|
|_Candidatus Heimdallarchaeota archaeon_|2026747| 6.35703| 10.06412 | most abundant archaeon in both samples|
|_Synechococcus sp_ RCC307|316278 | 10.47547| 9.75622 | most abundant bacterium in both samples|

MetaPhlAn output (.biom format) was later used in GraPhlAn v1.1.3 (script `12D_exporttographlan.job`) to create the phylogenetic trees below. Running the script requires a manual download of export2graphlan.py ([GitHub](https://github.com/SegataLab/export2graphlan))
![graphlan_comb](https://user-images.githubusercontent.com/98015009/168288448-58d96335-fe2a-469b-83da-7a9bd24eead7.png)
From these trees, one can see that the diversity of viruses is greater in the oxic sample, perhaps due to the greater diversity of bacteria as most detected viral taxa were some kind of phage. Interestingly, archaea are more abundant in the anoxic environment, perhaps to their generally better adaptations to inhospitable conditions.

## Student manual questions

### SAM and BAM files

- What is the structure of a SAM file, and how does it relate to a BAM file?  
The SAM file has an optional header, followed by lines of alignment information (for mapping reads to a reference). Every line has 11 fields, which include (among others and not in order): the name of the read, the name of the reference, a flag (which contains valuable information about the alignment, e.g. first/second read in pair, mapped to forward or reverse strand, etc...), where the read starts to map in the reference, for how long it maps, its sequence, where it's mate maps (for paired-end), and the Phred score. The BAM file contains the same information but is compressed to about 1/4 of the size of the SAM file, which makes it easier to handle.  
- What is the structure of vcf and bcf files?  
Theoretical answer as we have not worked with vcf and bcf files. The vcf file contains a header with some metadata, and then lines for each SNP detected in a comparison between a reference and a sample sequence. Each line has 8 fields specifying the SNP: the chromosome, the position, an identifier, the reference base, the alternative (sample) base, the quality of the base in the sample sequence, the filter status (if it passed a set filter), and a long column containing additional info in the format [key]=[value], e.g. the total number of alleles in called genotypes. A BCF, like BAM, contains the same information as a VCF but is compressed (and thus not readable like a text file).  
  
The rest of the question for this topic are not relevant for us.

 - What percentage of your reads map back to your contigs? Why do you think that is?  

Table 2. RNA read mapping statistics for the two samples (see script `06R_flagstat.job`)

|Sample_Bin     | Paired end mapped| Single end mapped |
|---|---|---|
|SR129_bin2|  0.21% | 0.28% |
|SR129_bin3 | 2.01% | 2.22% |
|SR129_bin8 | 0.71% | 0.68% |
|SR129_bin10| 0.17% | 0.24%|
|SR129_bin11| 0.15% | 0.30%|
|SR129_bin12| 0.17% | 0.20%|
|SR133_bin4| 1.01% | 1.09%|
|SR133_bin5| 0.35% | 0.38%|
|SR133_bin6| 1.13% | 0.95%|
|SR133_bin7| 0.49% | 0.52%|
|SR133_bin9| 0.43%| 0.61%|
|SR133_bin10| 0.13% | 0.16%|
|SR133_bin13| 0.16%| 0.19%|
|SR133_bin17|0.12%| 0.13%|
|SR133_bin19|0.33%| 0.38%|
|SR133_bin22|0.63%|0.60%|
|SR133_bin29|0.43%| 0.74%|
|SR133_bin30|0.23%|0.26%|
  
Only a very small percentage of RNA reads map back to the contigs. There are four main reasons for this: 1) the same set of reads is being mapped against several bins, meaning that the bins have to share the reads; 2) there are bins that are not included in the analysis, so some of the reads might be mapping back to those; 3) not all genes are expressed, so there will not be reads to cover the whole bin; 4) some reads may come from organisms that did not have enough DNA-reads to even be considered a bin.  
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?  
Assuming good accuracy in sequencing (we trimmed away the parts with low quality), the main problem for eukaryotes is that mRNAs are often transcribed from several exons that can be 'miles' apart, meaning that if an RNA read covers the splice site, parts of it will map to distant areas of the genome and the software might not consider it as mapped at all. As prokaryotes to not have exons, this is not a problem for us. However, we have a different problem, which that our bins are made from numerous contigs and we do not have a scaffold for placing them. This means that if a read maps across two contigs, perhaps with some bases missing in between, it will not be seen as mapped either. With the settings we used for htseq, even partial mapping will be regarded as a 'count', but it may not be mapped at all under default bwa settings.  
- What percentage of reads map to genes?  
These numbers are sample totals, and the same reads have been mapped once for each bin. The numbers per se are therefore incorrect as they are a sum of all mappings for a sample, but the proportion should still be correct.  
  
|Stat | SRR4342129| SRR4342133|
|---|---|---|
|Aligned to a feature*|73,036|82,948|
|Not aligned**|11,115,530|19,267,158|
|% aligned to feature| 0.66% | 0.43%|
  
'*' - sum of all counts for all genes in the sample (from `SRR43421XX.counts.tsv`, generated by script `comb_sample.sh`)  
'**' - taken directly from the summed count file for all bins in the sample (`SRR43421XX.counts.tsv`)  
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?  
For sample SRR4342129, 21,406 reads (0.19%) mapped to something which was not a feature. The same number for sample SRR4342133 was 49,568 reads (0.26%). This means that even though eggNOGmapper didn't find any gene in that region, the read is still mapped. Considering the generally poor characterization of marine bacteria and archaea, it is possible that there is indeed a gene present there that does not have a known, high identity homolog in another species. It could also be genes from poorly characterized marine bacterial and archaeal viruses inserted into the genomes of our OTUs, or simply (incorrectly) binned into our OTUs. It could also be caused by a poor assembly with chimeric contigs, producing regions that have low identity to known genes, something we may have encountered previously (see RNA expression in wiki).  
- What do you interpret from your read coverage differences across the genome?  

- Do you see big differences between replicates?
We do not have any replicates since we only have one sample per oxygen zone.
