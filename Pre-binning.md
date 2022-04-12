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

## Answers to manual questions
### FastQC
 - What is the structure of a FASTQ file?  

[read name and metadata]  
[...SEQUENCE...]  
+  
[...QUALITY...]  

 - How is the quality of the data stored in the FASTQ files? How are paired reads identified?  
  
The quality is stored in the last line, where ASCII+33 characters represent the quality of each base, determined and recorded directly on the sequencing machine. For paired reads identification, see the examples below:  
  
Forward read name/metadata:  
`@SRR4342137.1/1 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101`  
Reverse read name/metadata:  
`@SRR4342137.1/2 MADRID:252:C5PKHACXX:7:1101:1450:2229 length=101`  

  The library name (SRR4342137) is followed by [read number] / 1 (forward) or 2 (reverse), i.e. all forward reads have names like SRR4342137.x/1, and all reverse reads have names like SRR4342137.x/2. They are identified as a pair if their `x`-number is the same.

 - How is the quality of your data?  

I believe I have extensively answered this question on this page already. Trimmed data is generally of very high quality, untrimmed data loses quality towards the end of the read.

 - What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?  

The reduction of quality at the end of the read can be caused by missed bases when sequencing by synthesis, i.e. if the polymerase misses to incorporate a fluorescent base at one point, that particular strand will be out of sync with the other strands in the local cluster on the chip. This will mix other colours into the readout from the cluster, making the base calling less certain. Trimming the uncertain bases off the reads will ensure that they do not cause issues downstream. Nonetheless, a Phred score of 40 implies a 0.01% risk that the base is incorrect. Given that the contigs in e.g. the oxic sample consist of 95 million bases, even "perfect" quality for every one of them would imply that 9,500 bases are called incorrectly. This could cause issues when calling gene variants. This could be solved by deeper coverage and creating a consensus, but is not necessary for our project since we are not interested in particular variants but more of what species are present and what genes they express. If one or a few bases are incorrect, the RNA reads will still align to the contigs.  
Another issue in already trimmed data is read length. Some of the trimmed reads are as short as 20 bases, meaning that they could possibly overlap with reads from separate contigs/organisms. The assembler would thus not know where to place them. A solution is to increase the minimum read length after trimming, in which case these short reads would be removed entirely.

