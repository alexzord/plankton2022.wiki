## RNA mapping

RNA reads were mapped against bins using bwa v0.7.17 and the bam files were merged using samtools v1.14 (see script `03RX_bwa.job`). Once again, to avoid duplicated contigs, the prokka-generated .fna files were used.

The .bam files from bwa and the .gff files from eggNOGmapper were used to count the number of reads for every annotated gene through htseq-count 0.12.4 (script `04RX_htseq-count.job`). To be able to combine expression from all bins (and to compare one sample to the other), the IDs given to the annotated genes were replaced with their names (script `gff_ids_fix.sh`). The counts were aggregated for each bin (paired and unpaired reads) and each sample using the script `combPS.sh` and `comb_sample.sh`, respectively. The counts were visualized using the script `countgraph.R` with R v4.1.1, where 4 genes with good support for differential expression were marked:  
 - 436308.Nmar_1650: uncharacterized transmembrane protein from Nitrosopumilus maritimus (Archaeon) co-occuring with a copper-binding electron shuttle protein  
 - 754436.JCM19237_3093: uncharacterized protein (67 aa) from Photobacterium aphoticum (Vibrionales)  
 - 1229909.NSED_08500: uncharacterized protein (1700 aa) from Nitrosopumilus sediminis, presumably exported  
 - 436308.Nmar_1308: Enoyl-CoA hydratase/isomerase from Nitrosopumilus maritimus involved in fatty acid oxidation  

![plot](https://user-images.githubusercontent.com/98015009/168308038-842ce321-11bc-4ed3-9011-bf0b9c68fce7.png)  
The top 10 expressed genes in each sample that were annotated were the same for both samples:  
  
|Oxic sample| Counts | Anoxic sample |Counts|
|---|---|---|---|
|1028803.GG9_05750 | 538| 1028803.GG9_05750 |404|
|1033806.HTIA_0595  |364| 1033806.HTIA_0595| 214|
|1045009.AFXQ01000028_gene1856 |360| 1045009.AFXQ01000028_gene1856 |198|
|1048339.KB913029_gene3572 |298| 1048339.KB913029_gene3572|  190|
|1054217.TALC_00198  |242| 1054217.TALC_00198| 124|
|1054217.TALC_00212  |222| 1054217.TALC_00212 | 116|
|1054217.TALC_00233  |218| 1054217.TALC_00233 |110|
|1054217.TALC_00297 | 202| 1054217.TALC_00297| 102|
|1054217.TALC_01128 | 198| 1054217.TALC_01128| 96|
|1054217.TALC_01157|  184| 1054217.TALC_01157| 80|
