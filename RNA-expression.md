## RNA mapping

RNA reads were mapped against bins using bwa v0.7.17 and the bam files were merged using samtools v1.14 (see script `03RX_bwa.job`). Once again, to avoid duplicated contigs, the prokka-generated .fna files were used.

The .bam files from bwa and the .gff files from eggNOGmapper were used to count the number of reads for every annotated gene through htseq-count 0.12.4 (script `04RX_htseq-count.job`). To be able to combine expression from all bins (and to compare one sample to the other), the IDs given to the annotated genes were replaced with their names (script `gff_ids_fix.sh`). The counts were aggregated for each bin (paired and unpaired reads) and each sample using the script `combPS.sh` and `comb_sample.sh`, respectively. If a gene was detected but no annotation could be provided by eggNOGmapper, the ID could not be replaced, and thus the aggregate read count would be a mix of several different genes that could not be annotated, but, by chance, shared the same generic ID given to them by eggNOGmapper (e.g. 1_4). Curiously, these unidentified mixtures of gene counts were the 'most expressed', some of them reaching counts in the thousands, but they are ignored in further analyses as their counts cannot be linked to a protein nor to a bin.  

The counts were visualized using the script `countgraph.R` (to run from shell: `05R_countplot.sh`) with R v4.1.1, where 4 genes with good support for differential expression were marked:  
 - 436308.Nmar_1650: uncharacterized transmembrane protein from Nitrosopumilus maritimus (Archaeon) co-occuring with a copper-binding electron shuttle protein [UniProt: A9A1N1]  
 - 754436.JCM19237_3093: uncharacterized protein (67 aa) from Photobacterium aphoticum (Vibrionales) [UniProt: A0A090QXV1]   
 - 1229909.NSED_08500: uncharacterized protein (1700 aa) from Nitrosopumilus sediminis, presumably exported [UniProt: K0BEM8]  
 - 436308.Nmar_1308: Enoyl-CoA hydratase/isomerase from Nitrosopumilus maritimus involved in fatty acid oxidation [UniProt: A9A2G5]  
Protein functions were found by searching for the latter part of the gene ID (e.g. Nmar_1650) in UniProt.  

![plot](https://user-images.githubusercontent.com/98015009/168308038-842ce321-11bc-4ed3-9011-bf0b9c68fce7.png)  
  
Table 1. The top 10 expressed genes in each sample that were annotated were the same for both samples.
|Oxic sample| Counts | Anoxic sample |Counts| Species|
|---|---|---|---|---|
|1028803.GG9_0575 | 538| 1028803.GG9_0575 |404|Haemophilus haemolyticus|
|1033806.HTIA_0595  |364| 1033806.HTIA_0595| 214|Halorhabdus tiamatea|
|1045009.AFXQ01000028_gene1856 |360| 1045009.AFXQ01000028_gene1856 |198|Citricoccus sp. CH26A|
|1048339.KB913029_gene3572 |298| 1048339.KB913029_gene3572|  190| Sporichthya polymorpha DSM 43042|
|1054217.TALC_00198  |242| 1054217.TALC_00198| 124|Thermoplasmatales archaeon BRNA1|
|1054217.TALC_00212  |222| 1054217.TALC_00212 | 116|Thermoplasmatales archaeon BRNA1|
|1054217.TALC_00233  |218| 1054217.TALC_00233 |110|Thermoplasmatales archaeon BRNA1|
|1054217.TALC_00297 | 202| 1054217.TALC_00297| 102|Thermoplasmatales archaeon BRNA1|
|1054217.TALC_01128 | 198| 1054217.TALC_01128| 96|Thermoplasmatales archaeon BRNA1|
|1054217.TALC_01157|  184| 1054217.TALC_01157| 80|Thermoplasmatales archaeon BRNA1|

The order of genes sorted by count was identical for the 100 most expressed genes.  

The most expressed gene(1028803.GG9_0575, biotin carboxylase; Uniprot: F9GNE6), belonged to Haemophilus haemolyticus (based on the taxonomic ID [1028803] and gene name [GG9_0575] given to the CDS by eggNOGmapper, which is a commensal bacterium that colonizes the human respiratory tract. If the eggNOGmapper annotation was indeed correct, both samples might have been contaminated by the researchers. However, eggNOGmapper found genes not only from different bacterial phyla in the same contigs (k105_60624, bin 12, oxic sample; k105_22484, bin 9, anoxic sample), but also from different realms, both Bacteria and Archaea. This finding puts into question the quality of the assembly or annotation.

### Presence in only one sample
Some genes were identified in only one of the samples and the expression of these genes can thus not be compared between the two samples. Interestingly, these genes were the most highly expressed.  

Table 2. Top three genes present in only one of the samples.  
**Oxic sample **&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Anoxic sample**
|GeneID|Count|Organism|Protein|GeneID|Count|Organism|Protein|
|---|---|---|---|---|---|---|---|
|436308.Nmar_1259 |13602|Nitrosopumilus maritimus|Copper-containing nitrite reductase|436308.Nmar_1547|21062|Nitrosopumilus maritimus|uncharactarized|
|1122244.AUGF01000070_gene943 |3246|Moraxella caprae|uncharactarized*|1229909.NSED_07060|5542|Candidatus Nitrosopumilus sediminis| Copper-containing nitrite reductase|
|1131266.ARWQ01000004_gene1437 |1934|Marine Group I thaumarchaeote SCGC AB-629-I23| Multicopper oxidase|1229909.NSED_09340 |1574|Aspartokinase|
* - orthologous to a cell wall hydrolase in Haemophilus haemolyticus, according to the [eggNOG database](http://eggnog5.embl.de/#/app/results#ENOG502AU0F_datamenu).


15493
436308.Nmar_1547 
21062
5596
1229909.NSED_07060 
5542
5688
1229909.NSED_093401 
1574

Blasting the protein sequence for the predicted gene produced several results with low identity (<=50%), the top hit being a biotin carboxylase from Zooshikella ganghwensis, a marine bacterium. Simultaneously, phylophlan placed both oxic bin 12 and anoxic bin 9 among archaea, with 'incomplete confidence', failing to even identify the domain of these bins. Taken together with the 'wild mix' of identified proteins in the contig, the error likely lies in the assembly.

## Student manual questions (relevant ones)
- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?  
A q-value is generated by adjusting the p-value for the false discovery rate. A p-value of 0.05 means that you expect 5% of all results to actually be false positives. A q-value of 0.05 means that 5% of your _significant_ results are false positives. The p-value will tell you if your results are statistically significant, but I would go for the q-value when drawing conclusions about my results.
- Do you need a normalization step? What would you normalize against? Does DESeq do it?  
Yes, for a proper analysis, you need a normalization step, e.g. converting the counts to RPKM. The way we have it now, we don't know if the biotin carboxylase is indeed the most expressed gene, or if it is the longest gene, or if we happened to have a lot of the organism that expresses biotin carboxylase in our sample. The expression analysis as we have done it is therefore fairly useless.  
- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?  
We could not do a proper expression analysis and calculate statistics since we only had one sample per environment. However, we can still say that some genes are expressed in one sample but not at all in the other, and some expressed genes are not even present in the other sample, even though they appear to come from the same organism.