## RNA mapping

RNA reads were mapped against bins using bwa v0.7.17 and the bam files were merged using samtools v1.14 (see script 03R). Once again, to avoid duplicated contigs, the prokka-generated .fna files were used.

The .bam files from bwa and the .gff files from eggNOGmapper were used to count the number of reads for every annotated gene through htseq-count 0.12.4. To be able to combine expression from all bins (and to compare one sample to the other), the IDs given to the annotated genes were replaced with their names (script gff_ids_fix.sh). The counts were aggregated for each bin (paired and unpaired reads) and each sample using the script combPS.sh and comb_sample.sh, respectively. The counts were visualized using the script countgraph.R with R version 4.1.1, where 4 genes with good support for differential expression were marked:  
 - 436308.Nmar_1650: uncharacterized transmembrane protein from Nitrosopumilus maritimus (Archaeon) co-occuring with a copper-binding electron shuttle protein  
 - 754436.JCM19237_3093: uncharacterized protein (67 aa) from Photobacterium aphoticum (Vibrionales)  
 - 1229909.NSED_08500: uncharacterized protein (1700 aa) from Nitrosopumilus sediminis, presumably exported  
 - 436308.Nmar_1308: Enoyl-CoA hydratase/isomerase from Nitrosopumilus maritimus involved in fatty acid oxidation  
