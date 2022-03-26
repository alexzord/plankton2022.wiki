# Project plan
This project is based on the paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" by <a href=https://doi.org/10.1128/mBio.01017-17>Thrash et al., 2017</a>. The work is based on a metagenomic and a metatranscriptomic analysis of samples from oxic and hypoxic zones, caused by annual algal blooms and water column stratification in the Northern Gulf of Mexico. The goal of the project is to identify differences in the composition of the prokaryotic flora and active metabolic pathways.

## Analysis pipeline
![plankton_plan_v2](https://user-images.githubusercontent.com/98015009/160254953-96e2c741-427e-4bf2-8bbb-bcb4a85225ee.png)

## Program running times
|Program     |Cores |Time  |
|------------|------|------|
|FastQC      |?     |15 min|
|Megahit     |2     |6h    |
|metaQUAST   |2     |45 min|
|bwa         |2     |4-6 h |
|SAMtools    |?     |?     |
|Metabat     |2     |30 min|
|CheckM      |2     |2 h   |
|Prokka      |2     |1 h   |
|eggNOGmapper|?     |?     |
|phylophlan  |2     |6 h   |
|trimmomatic |?     |?     |
|HtSeq       |?     |?     |
|DeSeq2      |?     |?     |


 

