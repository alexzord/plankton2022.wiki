## RNA mapping

RNA reads were mapped against bins using bwa v0.7.17 and the bam files were merged using samtools v1.14 (see script `03RX_bwa.job`). Once again, to avoid duplicated contigs, the prokka-generated .fna files were used.

## Read counting
The .bam files from bwa and the .gff files from eggNOGmapper were used to count the number of reads for every annotated gene through htseq-count 0.12.4 (script `04RX_htseq-count.job`). To be able to combine expression from all bins (and to compare one sample to the other), the IDs given to the annotated genes were replaced with their names (script `gff_ids_fix.sh`). The counts were aggregated for each bin (paired and unpaired reads) and for each sample using the script `combPS.sh` and `comb_sample.sh`, respectively. If a gene was detected but no annotation could be provided by eggNOGmapper, the ID could not be replaced, and thus the aggregate read count would be a mix of several different genes that could not be annotated, but, by chance, shared the same generic ID given to them by eggNOGmapper (e.g. 1_4). Curiously, these unidentified mixtures of gene counts were the 'most expressed' among genes present in both samples, some of them reaching counts in the thousands, but they are ignored in further analyses as their counts cannot be linked to a protein nor to a bin.

### Genes present in both samples
A total 2263 genes were found in both samples, and 822 of these were expressed (count > 0) in either of the samples.  

The counts were visualized using the script `countgraph.R` (to run from shell: `05R_countplot.sh`) with R v4.1.1, where 4 genes with good support for differential expression were marked in red:  
 - 436308.Nmar_1650: uncharacterized transmembrane protein from _Nitrosopumilus maritimus_ (Archaeon) co-occuring with a copper-binding electron shuttle protein [UniProt: A9A1N1]  
 - 754436.JCM19237_3093: uncharacterized protein (67 aa) from _Photobacterium aphoticum_ (Vibrionales) [UniProt: A0A090QXV1]   
 - 1229909.NSED_08500: uncharacterized protein (1700 aa) from _Nitrosopumilus sediminis_, presumably exported [UniProt: K0BEM8]  
 - 436308.Nmar_1308: Enoyl-CoA hydratase/isomerase from _Nitrosopumilus maritimus_ involved in fatty acid oxidation [UniProt: A9A2G5]  
Protein functions were found by searching for the latter part of the gene ID (e.g. Nmar_1650) in UniProt.  

Two genes that are highly expressed in one sample but not expressed (although annotated) in the other were marked in blue:  
 - 436308.Nmar_0479: Phosphate ABC transporter, periplasmic phosphate-binding protein from _Nitrosopumilus maritimus_, expressed only in the oxic sample
 - 388739.RSK20926_006554: Cystathionine beta-lyase/cystathionine gamma-synthase from _Roseobacter sp._ SK209-2-6, expressed only in the anoxic sample

![Rplot01](https://user-images.githubusercontent.com/98015009/169050996-66e00f81-f4ba-4dca-81ea-db1560b7b9b8.png)  
Figure 1. R plot of genes identified in both samples and expressed in at least one of the samples.  
Table 1. The top 10 expressed genes in each sample that were annotated were the same for both samples.
|Oxic sample| Counts | Anoxic sample |Counts| Species|
|---|---|---|---|---|
|1028803.GG9_0575 | 538| 1028803.GG9_0575 |404|_Haemophilus haemolyticus_|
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

## Student manual questions
### RNA expression

 - If your expression results differ from those in the published article, why could it be?  
We cannot really compare our results to the article since we did not do a proper gene expression analysis. Additionally, our most expressed genes were often poorly characterized and the names we got are eggNOG-style (for which I do not know of any tools to do 'massively parallel' determination of metabolic pathway), so I only looked at a few select genes manually. However, we do find some proteins whose function is similar to what has been discussed in the published article, e.g. nitrite reductases. Given more time (and knowledge), we could have probably compared the activities in metabolic pathways between the oxic and anoxic samples.  
- How do the different samples and replicates cluster together?  
No replicates.   
- What effect and implications has the p-value selection in the expression results?  
The higher the p-value, the more risk of a false positive. Too low of a p-value will make it hard to draw conclusions about your results. Additionally, because many, many genes are compared, the p-value must be adjusted for the number of genes (number of tests) performed.   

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

### Read mapping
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
These numbers are sample totals, and the same reads have been mapped once for each bin. The numbers per se are therefore incorrect as they are a sum of all mappings for a sample (so the same reads are counted several times - we don't have as many reads as the table says), but the percentage should still be correct.  
  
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
Based on the different counts, I postulate that some regions are much more expressed than others. Additionally, looking at % mapped reads bin by bin, it seems that bins do not contribute equally to the expression analysis, e.g. bin3 in sample SRR4342129 contributes to the greater part of all mapped reads. However, I have not managed to investigate the read coverage across the contigs of the bins.
(I almost managed to plot the read coverage across the bins, see scripts 07R_coverage.job and coverage_view.R, but have trouble interpreting the results. The .bed file used for approximating coverage counts mapped reads as features, so the graphs below likely show how much overlap there is when reads are mapped, and where the overlap is along the alignment (e.g. most often toward the end of the read). Interestingly, these graphs show that some bins have vastly more coverage than others, at least in areas where there are mapped reads.)  
![all129](https://user-images.githubusercontent.com/98015009/169377743-646df8c3-d022-44c0-91f5-b0068b59c79c.png)  
Sample SRR4342129^^  
![all133](https://user-images.githubusercontent.com/98015009/169377917-d06a4284-e4e0-4adf-a5f7-2cec240158a6.png)  
Sample SRR4342133^^.  
- Do you see big differences between replicates?  
We do not have any replicates since we only have one sample per oxygen zone.