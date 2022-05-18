## RNA mapping

RNA reads were mapped against bins using bwa v0.7.17 and the bam files were merged using samtools v1.14 (see script `03RX_bwa.job`). Once again, to avoid duplicated contigs, the prokka-generated .fna files were used.

## Read counting
The .bam files from bwa and the .gff files from eggNOGmapper were used to count the number of reads for every annotated gene through htseq-count 0.12.4 (script `04RX_htseq-count.job`). To be able to combine expression from all bins (and to compare one sample to the other), the IDs given to the annotated genes were replaced with their names (script `gff_ids_fix.sh`). The counts were aggregated for each bin (paired and unpaired reads) and for each sample using the script `combPS.sh` and `comb_sample.sh`, respectively. If a gene was detected but no annotation could be provided by eggNOGmapper, the ID could not be replaced, and thus the aggregate read count would be a mix of several different genes that could not be annotated, but, by chance, shared the same generic ID given to them by eggNOGmapper (e.g. 1_4). Curiously, these unidentified mixtures of gene counts were the 'most expressed' among genes present in both samples, some of them reaching counts in the thousands, but they are ignored in further analyses as their counts cannot be linked to a protein nor to a bin.

### Genes present in both samples
A total 2263 genes were found in both samples, and 822 of these were expressed (count > 0) in either of the samples.  

The counts were visualized using the script `countgraph.R` (to run from shell: `05R_countplot.sh`) with R v4.1.1, where 4 genes with good support for differential expression were marked in red:  
 - 436308.Nmar_1650: uncharacterized transmembrane protein from _Nitrosopumilus maritimus_ (Archaeon) co-occuring with a copper-binding electron shuttle protein [UniProt: A9A1N1]  
 - 754436.JCM19237_3093: uncharacterized protein (67 aa) from `Photobacterium aphoticum` (Vibrionales) [UniProt: A0A090QXV1]   
 - 1229909.NSED_08500: uncharacterized protein (1700 aa) from `Nitrosopumilus sediminis`, presumably exported [UniProt: K0BEM8]  
 - 436308.Nmar_1308: Enoyl-CoA hydratase/isomerase from N`itrosopumilus maritimus` involved in fatty acid oxidation [UniProt: A9A2G5]  
Protein functions were found by searching for the latter part of the gene ID (e.g. Nmar_1650) in UniProt.  

Two genes that are highly expressed in one sample but not expressed (although annotated) in the other were marked in blue:  
 - 436308.Nmar_0479: Phosphate ABC transporter, periplasmic phosphate-binding protein from _Nitrosopumilus maritimus_, expressed only in the oxic sample
 - 388739.RSK20926_006554: Cystathionine beta-lyase/cystathionine gamma-synthase from `Roseobacter sp.` SK209-2-6, expressed only in the anoxic sample

![Rplot01](https://user-images.githubusercontent.com/98015009/169050996-66e00f81-f4ba-4dca-81ea-db1560b7b9b8.png)  
Figure 1. R plot of genes identified in both samples and expressed in at least one of the samples.  
Table 1. The top 10 expressed genes in each sample that were annotated were the same for both samples.
|Oxic sample| Counts | Anoxic sample |Counts| Species|
|---|---|---|---|---|
|1028803.GG9_0575 | 538| 1028803.GG9_0575 |404|H_aemophilus haemolyticus_|
|1033806.HTIA_0595  |364| 1033806.HTIA_0595| 214|_Halorhabdus tiamatea_|
|1045009.AFXQ01000028_gene1856 |360| 1045009.AFXQ01000028_gene1856 |198|_Citricoccus sp. CH26A_|
|1048339.KB913029_gene3572 |298| 1048339.KB913029_gene3572|  190| _Sporichthya polymorpha_ DSM 43042|
|1054217.TALC_00198  |242| 1054217.TALC_00198| 124|_Thermoplasmatales archaeon_ BRNA1|
|1054217.TALC_00212  |222| 1054217.TALC_00212 | 116|_Thermoplasmatales archaeon_ BRNA1|
|1054217.TALC_00233  |218| 1054217.TALC_00233 |110|_Thermoplasmatales archaeon_ BRNA1|
|1054217.TALC_00297 | 202| 1054217.TALC_00297| 102|_Thermoplasmatales archaeon_ BRNA1|
|1054217.TALC_01128 | 198| 1054217.TALC_01128| 96|_Thermoplasmatales archaeon_ BRNA1|
|1054217.TALC_01157|  184| 1054217.TALC_01157| 80|_Thermoplasmatales archaeon_ BRNA1|

The order of genes sorted by count was identical for the 100 most expressed genes.  

The most expressed gene(1028803.GG9_0575, biotin carboxylase; Uniprot: F9GNE6), belonged to _Haemophilus haemolyticus_ (based on the taxonomic ID [1028803] and gene name [GG9_0575] given to the CDS by eggNOGmapper, which is a commensal bacterium that colonizes the human respiratory tract. If the eggNOGmapper annotation was indeed correct, both samples might have been contaminated by the researchers. However, eggNOGmapper found genes not only from different bacterial phyla in the same contigs (k105_60624, bin 12, oxic sample; k105_22484, bin 9, anoxic sample), but also from different realms, both Bacteria and Archaea. This finding puts into question the quality of the assembly or annotation.
  
Blasting the protein sequence for the predicted gene produced several results with low identity (<=50%), the top hit being a biotin carboxylase from _Zooshikella ganghwensis_, a marine bacterium. Simultaneously, phylophlan placed both oxic bin 12 and anoxic bin 9 among archaea, with 'incomplete confidence', failing to even identify the domain of these bins. Taken together with the 'wild mix' of identified proteins in the contig and the high level of completeness and low contamination (see /results/Checkm/... or 'Phylogeny and Annotation' wiki), the error could still be both in the annotation, as the found coding sequences have low identity to previously identified sequences, and the assembly, due to the difficulty in placing the bins in a phylogeny.

### Genes present in only one sample
Some genes were identified in only one of the samples and the expression of these genes can thus not be compared between the two samples. Interestingly, these genes were the most highly expressed (table 3).   

Table 2. Total, unique, and unique expressed genes for each sample.  
|---|Oxic sample|Anoxic sample|
|---|---|---|
|Total|11865|21981|
|Unique|9602|19718|
|Expressed|1798|3553|

The numbers and gene IDs in tables 2 and 3 were obtained by running the commented code in `countgraph.R` by running it locally in RStudio build 485 and inspecting the produces data frames. A version for local usage of the R script, `countgraph_local.R`, is available in the code folder.

Table 3. Top three genes present in only one of the samples.  
|**OXIC SAMPLE** GeneID|Count|Organism|Protein|**ANOXIC SAMPLE** GeneID|Count|Organism|Protein|
|---|---|---|---|---|---|---|---|
|436308.Nmar_1259 |13602|_Nitrosopumilus maritimus_|Copper-containing nitrite reductase|436308.Nmar_1547|21062|_Nitrosopumilus maritimus_|uncharactarized|
|1122244.AUGF01000070_gene943 |3246|_Moraxella caprae_|uncharactarized*|1229909.NSED_07060|5542|_Candidatus Nitrosopumilus sediminis_| Copper-containing nitrite reductase|
|1131266.ARWQ01000004_gene1437 |1934|Marine Group I thaumarchaeote SCGC AB-629-I23| Multicopper oxidase|1229909.NSED_09340 |1574|_Candidatus Nitrosopumilus sediminis_| Aspartokinase|
  
'*'-> orthologous to a cell wall hydrolase in _Haemophilus haemolyticus_, according to the [eggNOG database](http://eggnog5.embl.de/#/app/results#ENOG502AU0F_datamenu).

In the original article (see Project Plan wiki), the researchers found widespread expression of nitrite reduction genes, which we also find here when doing our expression analysis.

### Note on count pipeline
Sometimes, there is an additional number (0-9) added to the end of the gene ID, used to group and identify expressed genes. I do not know where that number comes from, but if one can't find the gene by its gene ID, removing the last number is sometimes helpful. In the gff files, all gene IDs are written correctly, meaning that the extra number is added somewhere along the pipeline, presumably by the script `gff_ids_fix.sh`. I am afraid I do not have time to investigate this issue further before the deadline. This could have impacted the analysis by not aggregating the gene counts correctly, but in the few cases I have manually inspected, the numbers in 'sister' genes (containing a different number in the end of the ID) are too small to impact the overall picture.

## Student manual questions (relevant ones)
- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?  
Distribution (plot via `distro_plot.R`):  
![Rplot02](https://user-images.githubusercontent.com/98015009/169107574-4af871c4-d551-4d53-ac2a-b1b30b33408f.png)  
Genes for each sample have been ordered from most to least expressed. Data points end at around 1/6 of the length of the x-axis (which is slightly longer than the total number of genes because of R settings) since a 0 cannot be represented on a logarithmic scale. As seen in Table 2, only ca 1/5 of the annotated genes are expressed. A gene is technically expressed if the count is > 0.  
- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?  
A q-value is generated by adjusting the p-value for the false discovery rate. A p-value of 0.05 means that you expect 5% of all results to actually be false positives. A q-value of 0.05 means that 5% of your _significant_ results are false positives. The p-value will tell you if your results are statistically significant, but I would go for the q-value when drawing conclusions about my results.
- Do you need a normalization step? What would you normalize against? Does DESeq do it?  
Yes, for a proper analysis, you need a normalization step, e.g. converting the counts to RPKM. The way we have it now, we don't know if the biotin carboxylase is indeed the most expressed gene, or if it is the longest gene, or if we happened to have a lot of the organism that expresses biotin carboxylase in our sample. The expression analysis as we have done it is therefore fairly useless.  
- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?  
We could not do a proper expression analysis and calculate statistics since we only had one sample per environment. However, we can still say that some genes are expressed in one sample but not at all in the other, and some expressed genes are not even present in the other sample, even though they appear to come from the same organism.