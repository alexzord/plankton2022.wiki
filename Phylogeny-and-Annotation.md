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
From these trees, one can see that the diversity of viruses is greater in the oxic sample, perhaps due to the greater diversity of bacteria as most detected viral taxa were some kind of phage. Interestingly, archaea are more abundant in the anoxic environment, perhaps to their generally better adaptations to inhospitable conditions, but they are not more diverse since we find an equal number of archaeal leaves in both trees.

## Student manual questions

### Phylophlan
- How precise are the taxonomic ID’s you got?  
Fairly unprecise. The bins could be pinpointed to a family at best, but we generally do not know where they belong.  
- How could you improve them?  
For the bins where we know something (as opposed to some where phylophlan was even doubtful about the kingdom), we could re-draw a tree with more members from that specific taxon, much like I did for my simpler tree but with more a narrower selection of species. That way, we could infer a more precise phylogenetic placement.  
- What are the implications of erroneous IDs to the analyses?  
Further downstream analyses may suffer when we try to do community profiling and metabolic pathway analysis to gauge the importance of the different taxa for the ecosystem as well as their abundance. We may also erroneously attribute gene acquisition to extensive horizontal gene transfer when we have simply misclassified the species.  

### SAM and BAM files

- What is the structure of a SAM file, and how does it relate to a BAM file?  
The SAM file has an optional header, followed by lines of alignment information (for mapping reads to a reference). Every line has 11 fields, which include (among others and not in order): the name of the read, the name of the reference, a flag (which contains valuable information about the alignment, e.g. first/second read in pair, mapped to forward or reverse strand, etc...), where the read starts to map in the reference, for how long it maps, its sequence, where it's mate maps (for paired-end), and the Phred score. The BAM file contains the same information but is compressed to about 1/4 of the size of the SAM file, which makes it easier to handle.  
- What is the structure of vcf and bcf files?  
Theoretical answer as we have not worked with vcf and bcf files. The vcf file contains a header with some metadata, and then lines for each SNP detected in a comparison between a reference and a sample sequence. Each line has 8 fields specifying the SNP: the chromosome, the position, an identifier, the reference base, the alternative (sample) base, the quality of the base in the sample sequence, the filter status (if it passed a set filter), and a long column containing additional info in the format [key]=[value], e.g. the total number of alleles in called genotypes. A BCF, like BAM, contains the same information as a VCF but is compressed (and thus not readable like a text file).  
  
The rest of the question for this topic are not relevant for us.

### eggNOGmapper and prokka
- What types of features are detected by the software? Which ones are more reliable a priori?    
Protein-coding genes (+ tRNAS, signal peptides, and transposons for Prokka). Both Prokka and eggNOGmapper use Prodigal to find ORFs and then annotate them. The key difference lies in prokka BLASTing the sequences to find functions in UniProt, as well as some HMM libraries, while eggNOGmapper uses orthology searches. The latter is claimed to be more accurate and avoids incorrectly annotating related but functionally divergent genes. tRNAs are probably the most reliable features to annotate, which is something that only Prokka does out of these two tools.  

- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
I have answered this question previously at the very top. The number of genes I detected with eggNOGmapper are within the same range as the numbers reported by the authors. Neither us nor the authors have concerned ourselves with anything other than protein-coding genes. The number of genes annotated by Prokka can be found using the script `count_prokka.sh`. Prokka found 1058 - 1618 genes in bins from sample SRR4342129, and 609 - 2847 genes in bins from sample SRR4342133, which is generally less than what eggNOGmapper found.  
- Why is it more difficult to do the functional annotation in eukaryotic genomes?  
Because there is not one ORF that will turn into one protein. Instead, you have to find an unknown number of exons spread over an unknown length of sequence.  

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?  
Ca half of all genes are 'hypothetical proteins', i.e. something that looks like a protein but does not have anything similar to it in any database, at least in Prokka annotation (can be found out via script `count_prokka.sh`). This is because we are finding a lot more ORFs than there are proteins characterized, especially in microorganisms that are of little medical, research, or agricultural importance. If I were really interested in some hypothetical protein, I would search for its sequence and parts of its sequence to maybe find a relative or a functional domain. I could potentially use a more specialised database than UniProt for Prokka to BLAST against, if it exists.  
- How can you evaluate the quality of the obtained functional annotation?  
By looking at what has been annotated in a single contig. I.e. we had a case (see RNA expression) where one contig had a mix of everything, from all sorts of organisms. There, I would doubt the annotation. You could also cross-check the extracted protein sequences with BLAST against NCBI to see if a different method of annotating (as opposed to HMMs) and a different database produces comparable results.  
- How comparable are the results obtained from two different structural annotation softwares?  
Just by eyeballing, they are different - also because they employ different annotation techniques and different databases. Prokka seems to find more functionality than eggNOGmapper, although this is likely linked to the cutoff values for which eggNOG or Prokka are certain in their predictions. eggNOG did find more genes in general, but more often than not, its database isn't very helpful in terms of function, especially for archaeal proteins. It would be really fun to make htseq work with prokka gffs to compare the two softwares better, but I do not have the time (and htseq, for some reason, didn't like prokka gffs, complaining about lines that look perfectly fine).

