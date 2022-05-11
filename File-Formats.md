## featuretypes file template
The featuretypes file contains information on which feature-types are used for calculation and if they should get linearized. Note that for non-core feature types, you need provide the annotation 

`#linearized`

`Pfam`

`SMART`

`#normal`

`fLPS`

`COILS2`

`SEG`

`TMHMM`

`SignalP`

`#checked`

## weight constraints file template

`#class`

`pfam 0.3`

`fLPS 0.1`

`#type`

`pfam_WASH_WAHD 0.1`

## pairwise file template

The pairwise file is a simple tab-separated file with:

seed_id_1 query_id_1

seed_id_2 query_id_2

for each pair that you want to calculate the score for. All, protein ids must be present in the seed/query input files