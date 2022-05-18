This project is based on the paper "Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico 'Dead Zone'" by <a href=https://doi.org/10.1128/mBio.01017-17>Thrash et al., 2017</a>. The work is based on a metagenomic and a metatranscriptomic analysis of samples from oxic and hypoxic zones, caused by annual algal blooms and water column stratification in the Northern Gulf of Mexico. The goal of the project is to identify differences in the composition of the prokaryotic flora and active metabolic pathways.

## Analysis pipeline
![plankton_plan_v4 (1)](https://user-images.githubusercontent.com/98015009/160688900-335762ea-f276-42aa-9b87-2330814d1c2a.png)



## Program running times
|Program     |Cores |Time  |
|------------|------|------|
|FastQC      |2     |15 min|
|Megahit     |2     |6h    |
|metaQUAST   |2     |45 min|
|bwa*        |2     |2 h |
|SAMtools*   |?     |?     |
|Metabat     |2     |30 min|
|CheckM      |2     |2 h   |
|Prokka      |2     |1 h   |
|eggNOGmapper|6     |8 h   |
|phylophlan  |2     |6 h   |
|trimmomatic |2     |5 min |
|HtSeq       |2     |1 h   |
|DeSeq2      |?     |?     | 

* - bwa and samtools piped together, ca 2h total running time
## Data handling and organization
The data in this project is stored in three main folders: 
* Data --> raw data (fastq files) as soft links
* Code --> code files for pipeline steps
* Results --> Program output data in individual folders for each step

Space required? No clue.  
My final project directory turned out to be 20GB, + 2GB on external 'nobackup' storage.

## Checkpoints

|Checkpoint         |Date     |Done|
|-------------------|---------|----|
|Project plan       |29/3-2022|29/3-2022|
|Data retrieval     |31/3-2022|29/3-2022|
|DNA assembly       |5/4-2022 |1/4-2022|
|Binning            |8/4-2022 |13/4-2022|
|Annotation         |15/4-2022|3/5-2022|
|Phylogeny          |19/4-2022|19/5-2022|
|RNA mapping        |22/4-2022|3/5-2022|
|Expression analysis|29/4-2022|19/5-2022|
|Extra stuff        |13/5-2022|a little everywhere|
|Final presentation |18/5-2022||

 

