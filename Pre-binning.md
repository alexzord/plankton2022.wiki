## RNA read processing
### Untrimmed reads QC
All reads were 101bp exactly. There were no undetermined bases (N) in any read. The peak of average quality per read (highest number of reads) was at Q = 37 (see figure 1A).

For forward reads (index 1), most reads had good quality (average Q > 30) across all bases for the first 70 nucleotides. For reverse reads (index 2), an equal level of quality was maintained for the first 50-60 bases (see figure 1B).
![fastqc_rna_untrimmed_merged](https://user-images.githubusercontent.com/98015009/160681252-a0d324e2-8f9a-4f2b-87a6-432ac24dce01.png)
_Figure 1. Representative FastQC analysis graphs for untrimmed RNA. (A) Frequency of reads by average quality for whole read. (B) Position-specific quality distribution._

### Trimming
For trimming of adapters, BBMerge (from BBMap) was used to find adapter sequences for each pair of fastq files.

For trimming of low-quality bases, a sliding window of 5 nucleotides was used, with a threshold set to Q = 30. Additionally, trailing bases of very low quality (Q < 20) were removed afterwards. Leading bases were not removed for increased efficiency since no reads showed low quality at the 5' end.

### Trimmed reads QC

Trimming removed ca 50% of the paired reads, with another 4-20% left as unpaired reads. In general, all reads maintain high quality (Q >= 30) and sufficient numbers of them remain for future analysis. Some reads were, however, shortened to as few as 20 nt (figure 2).

![rna_trimmed_combined_qc_graphs](https://user-images.githubusercontent.com/98015009/161735935-a1d51554-2b3c-4838-aa61-b3a577dd5ca5.png)
_Figure 2. QC analysis graphs for the same representative sample as in figure 1. (A) Frequency of reads by average read quality for whole read, span 30 <= Q <= 40. (B) Position specific quality distribution. (C) Distributions of trimmed read lengths._

## DNA assembly
### DNA reads QC and GC content
Pre-processed DNA reads were tested with FastQC, results summarized in figure 3. In general, all reads maintain a high quality, rarely dropping below Q = 30. 
![133_DNA_qc_mix](https://user-images.githubusercontent.com/98015009/161742936-44b37a25-aed1-41a4-b322-e380a51402f6.png)
_Figure 3. QC analysis of DNA reads for the same sample as in figures 1 and 2. (A) Frequency of reads by average quality for whole read. (B) Position-specific quality distribution._

Interestingly, there are two clear peaks in mean GC content in DNA reads at 36% and 59% GC (figure 4). No such peaks are seen in the trimmed RNA reads; instead, one main peak is seen at 44% GC and a small 'bump' is seen at 53% GC.
![DNA-RNA_trimmed_gc_mix](https://user-images.githubusercontent.com/98015009/161743142-9beb4f05-ca27-4ca3-9b68-3830b7e199f9.png)
_Figure 4. Comparison of GC content in paired RNA and DNA reads from the oxic and hypoxic samples._

### DNA assembly
Assembly into contigs was done using Megahit v1.2.9. Results are presented in table 2.
**Table 2. Megahit assembly results for the two samples.**

| Sample | Total contigs | Total (bp) | min (bp) | max (bp) | Average (bp) | N50 (bp) |
|--------|---------------|------------|----------|----------|--------------|----------|
|Oxic| 161952 |123859441 |200 |131335 |764 |824 |
|Hypoxic|166148 |150487838 |200 |266140 |905 |1156 |
