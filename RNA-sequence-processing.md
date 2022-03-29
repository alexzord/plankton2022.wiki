##FastQC analysis of unprocessed RNA reads
All reads were 101bp exactly. There were no undetermined bases (N) in any read. The peak of average quality per read (highest number of reads) was at Q = 37.

For forward reads (index 1), most reads had good quality (average Q > 30) across all bases for the first 70 nucleotides. For reverse reads (index 2), an equal level of quality was maintained for the first 50-60 bases.

For trimming of adapters, BBMerge (from BBMap) was used to find adapter sequences for each pair of fastq files.

For trimming of low-quality bases, a sliding window of 10 nucleotides was used. Additionally, trailing bases of very low quality (Q < 15) were removed afterwards. Leading bases were not removed for increased efficiency since no reads showed low quality at the 5' end.