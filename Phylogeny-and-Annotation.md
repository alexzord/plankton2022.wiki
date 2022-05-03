## Annotation
### Prokka
Structural annotation was done using Prokka v.145 (script 07D). Summary of annotation was retrieved using the script ... At the beginning, some bins failed to be annotated due to duplicated contigs, only producing an .fna file as prokka output. These .fna files, one for each bin, served as input to run prokka a second time since these lacked the problematic duplications (copied to a new folder using cp_from_backup.sh).


### eggNOGmapper
Functional annotation was done using eggNOGmapper v 2.1.5 with prodigal, see script 08D. Number of annotated sequences was recovered using script `get_eggnog_numbers.sh`. For the oxic sample (-129), the number of annotated genes ranged from 993 to 3121, and for the anoxic sample (-133), the number of annotated genes ranged from 889 to 2730.

## Phylogeny with phylophlan
Phylogenetic placement of bins was done with phylophlan v3.0.2, included in the BioBakery 3.0 module. Before a tree was constructed, phylophlan was used to identify bin taxa (phylophlan_metagenomic, see 06D). This placement was attempted using two databases - SGB.Jul19 and CMG2122. Although CMG2122 gave more precise and better matching placements, these were not in agreement with the CheckM placements (and the top match was in most cases a 100% match to a Clostridium species). Therefore, the best matching taxon from the SGB.Jul19 databases was used to obtain appropriate references (using the Python script cart.py, self-authored but using phylophlan reference lists). In total, 55 reference genomes from 18 taxa were obtained.


The reference genomes were used to construct a phylogenetic tree using phylophlan, see script 09D. Prior to this, bin extensions were changed from .fa to .fna using the script fa_to_fna.sh to make phylophlan recognize them. Additionally, `sed "s/-//g"` was run on all to remove "--", present in the file from an unknown source (script remove_--.sh).

// Due to duplications of contigs present in the .fna files, alternative .fna files created by prokka were used.
