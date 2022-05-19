## RNA read processing
### Untrimmed reads QC
QC for both RNA and DNA reads was done using scrit `00_fastqc.job`. All RNA reads were 101bp exactly. There were no undetermined bases (N) in any read. The peak of average quality per read (highest number of reads) was at Q = 37 (see figure 1A).

For forward reads (index 1), most reads had good quality (average Q > 30) across all bases for the first 70 nucleotides. For reverse reads (index 2), an equal level of quality was maintained for the first 50-60 bases (see figure 1B).
![fastqc_rna_untrimmed_merged](https://user-images.githubusercontent.com/98015009/160681252-a0d324e2-8f9a-4f2b-87a6-432ac24dce01.png)
_Figure 1. Representative FastQC analysis graphs for untrimmed RNA. (A) Frequency of reads by average quality for whole read. (B) Position-specific quality distribution._

### Trimming
For trimming of adapters, BBMerge (from BBMap) was used to find adapter sequences for each pair of fastq files.

For trimming of low-quality bases, a sliding window of 5 nucleotides was used, with a threshold set to Q = 30. Additionally, trailing bases of very low quality (Q < 20) were removed afterwards. Leading bases were not removed for increased efficiency since no reads showed low quality at the 5' end.

### Trimmed reads QC

Trimming removed ca 50% of the paired reads, with another 2-16% left as unpaired reads (see table 2). In general, all reads maintain high quality (Q >= 30) and sufficient numbers of them remain for future analysis. Some reads were, however, shortened to as few as 20 nt (figure 2).  

**Table 2. Read numbers for untrimmed and trimmed RNA samples.**
|Sample name| Environment| Untrimmed reads| Trimmed paired| Trimmed unpaired forward| Trimmed unpaired reverse|
|-----------|------------|----------------|---------------|-------------------------|-------------------------|
|SRR4342137|Oxic|1,304,686|685,579|208,894|37,778|
|SRR4342139|Hypoxic|1,213,040|585,534|190,170|31,096|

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
Assembly into contigs was done using Megahit v1.2.9 (script `01D_megahit_multiplex.job`). Asssembly evaluation was done using metaquast (quast v5.0.2, script `02D_metaquast.job`), a summary of which is presented in table 3.  
**Table 3. Megahit assembly results for the two samples.**

| Sample name | Environment | Total contigs | Total (bp) | min (bp) | max (bp) | Average (bp) | N50 (bp) |
|-------------|-------------|---------------|------------|----------|----------|--------------|----------|
|SRR4342129|Oxic| 161,952 |123,859,441 |200 |131,335 |764 |824 |
|SRR4342133|Hypoxic|166,148 |150,487,838 |200 |266,140 |905 |1,156 |

## Answers to student manual questions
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

The reduction of quality at the end of the read can be caused by missed bases when sequencing by synthesis, i.e. if the polymerase misses to incorporate a fluorescent base at one point, that particular strand will be out of sync with the other strands in the local cluster on the chip. This will mix other colours into the readout from the cluster, making the base calling less certain. The more bases are incorporated, the higher the risk that one is missed, which is why quality generally tapers off towards the end of the read. Trimming the uncertain bases off the reads will ensure that they do not cause issues downstream. Nonetheless, a Phred score of 40 implies a 0.01% risk that the base is incorrect. Given that the contigs in e.g. the oxic sample consist of 120 million bases, even "perfect" quality for every one of them would imply that 12,000 bases are called incorrectly. This could cause issues when calling gene variants. This could be solved by deeper coverage and creating a consensus, but is not necessary for our project since we are not interested in particular variants but more of what species are present and what genes they express. If one or a few bases are incorrect, the RNA reads will still align to the contigs.  
Another issue in already trimmed data is read length. Some of the trimmed reads are as short as 20 bases, meaning that they could possibly overlap with reads from separate contigs/organisms. The assembler would thus not know where to place them. A solution is to increase the minimum read length after trimming, in which case these short reads would be removed entirely.

### Trimmomatic
- How many reads have been discarded after trimming?
  
  See table 2. Around half of the paired reads remain after trimming. Around 16% remain as unpaired forward reads, and around 2.5% remain as unpaired reverse reads. In total, for the oxic sample, 1,617,830 single reads remain (1,371,158 [2x685,579] paired and 246,672 unpaired) from a starting 2,609,372 reads (2x1,304,686), and for the hypoxic sample, 1,392,334 single reads remain (1,171,068 [2x585,534] paired and 221,266 unpaired) from a starting 2,426,080 reads (2x1,213,040), i.e. 991,542 reads were removed from the oxic sample and 1,033,746 reads were removed from the hypoxic sample.

- How can this affect your future analyses and results?  

  Removing almost half of the reads will impact the discovery of rare organisms and lowly expressed genes, since little data may remain to support their existence. However, removing low quality reads is essential for trusting the conclusions drawn from the data.
  
- How is the quality of your data after trimming?  
  
  I believe this question has extensively been answered on this page already. The trimmed reads all maintain high quality and all bases are within the 'green' zone of the graph (figure 2B).

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?  
  
  LEADING: Takes a integer (Phred score) as an argument and trims off all bases from the beginning of the read if it finds a base that falls below the specified threshold, starting from that base.  
  TRAILING: Same, as LEADING, but for the tail of the read (i.e. trims off all bases from the end of the read).  
  SLIDINGWINDOW: Takes two arguments - the size of the window and the threshold, both integers. Will check the quality of the sequence in a sliding window starting from the beginning of the read, and, if the average quality of the bases falls below a certain threshold, it will trim away all bases after and including the window.

### Megahit
- What information can you get from the plots and reports given by the assembler (if you get any)?  

  No graphs or reports given by Megahit, only a log.
- What intermediate steps generate informative output about the assembly?  

  None? An intermediate contig folder is created, which is poorly informative. A 'checkpoints.txt' file contains nothing but integers 0-20 and whether the checkpoint is done or not. The log records the construction of de Bruijn graphs with different K values (65, 75, 85, 95, and 105) and k-mer sizes (20, 20, 24, 24, 24) and their solving.
- How many contigs do you expect? How many do you obtain?  
  
  It is hard to expect a number of contigs if you do not know how many species you have in your sample, nor the coverage (which, additionally, varies per species). Data on the obtained contigs is shown in table 3.  

- What is the difference between a ‘contig’ and a ‘unitig’?  
Unitigs are contigs that have a high level of confidence, i.e. they are very consistent with the rest of the data, such as mate pairs, overlaps, etc., that make you very certain that this is indeed what the DNA originally looked like, before it was sheared.
  
- What is the difference between a ‘contig’ and a ‘scaffold’?  
A contig is a continuous piece of assembled DNA. A scaffold is a collection of contigs that you sort of know the order of, but do not know what bases are in between contigs and how many of these bases there are.  
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?  
  
K-mers are pieces of sequence with length k. A small k-mer will allow you to find many sequences that belong together since a small k-mer will allow you to find more 'overlaps'. The de Bruijn graph you have to solve becomes, however, more complex. Choosing a big k-mer will result in an simpler graph, but you might miss reads that belong together, even though the ones that you do assemble are more likely to be assembled correctly. Which one you should use depends mostly on the error rate - small k-mers are better fit for high error rate since a 100% k-mer match is required for assembly and a high error rate will make it harder to find 100% matches using a longer k-mer, even though the sequences might indeed belong together.  
  
- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?  
  
If you have a good coverage, you can correct reads via consensus by looking at other reads covering the same are of the genome.   
  
- How different do different assemblers perform for the same data?  
  
The two main principles for assembly are consensus overlap and de Bruijn graphs. Consensus overlap works better for long reads with, presumably, long overlaps. de Bruijn graphs work better for short reads, also because these are generally more accurate than long reads. Since de Bruijn graphs are based on k-mers, long reads with many k-mers produce large graphs which are hard to solve. Additionally, due to the lower accuracy, the solution might not be correct since the k-mers that the graphs are based on could be incorrect themselves.
