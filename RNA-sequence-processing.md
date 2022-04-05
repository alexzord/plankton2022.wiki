## FastQC analysis of unprocessed RNA reads
All reads were 101bp exactly. There were no undetermined bases (N) in any read. The peak of average quality per read (highest number of reads) was at Q = 37 (see figure 1A).

For forward reads (index 1), most reads had good quality (average Q > 30) across all bases for the first 70 nucleotides. For reverse reads (index 2), an equal level of quality was maintained for the first 50-60 bases (see figure 1B).
![fastqc_rna_untrimmed_merged](https://user-images.githubusercontent.com/98015009/160681252-a0d324e2-8f9a-4f2b-87a6-432ac24dce01.png)
_Figure 1. Representative FastQC analysis graphs for untrimmed RNA. (A) Frequency of reads by average quality for whole read. (B) Position-specific quality distribution._

For trimming of adapters, BBMerge (from BBMap) was used to find adapter sequences for each pair of fastq files.

For trimming of low-quality bases, a sliding window of 5 nucleotides was used, with a threshold set to Q = 30. Additionally, trailing bases of very low quality (Q < 20) were removed afterwards. Leading bases were not removed for increased efficiency since no reads showed low quality at the 5' end.

Trimming removed ca 50% of the paired reads, with another 4-20% left as unpaired reads. In general, all reads maintain high quality (Q >= 30) and sufficient numbers of them remain for future analysis. Some reads were, however, shortened to as few as 20 nt (figure 2).

![rna_trimmed_combined_qc_graphs](https://user-images.githubusercontent.com/98015009/161735935-a1d51554-2b3c-4838-aa61-b3a577dd5ca5.png)
_Figure 2. QC analysis graphs for the same representative sample as in figure 1. (A) Frequency of reads by average read quality for whole read, span 30 <= Q <= 40. (B) Position specific quality distribution. (C) Distributions of trimmed read lengths._
