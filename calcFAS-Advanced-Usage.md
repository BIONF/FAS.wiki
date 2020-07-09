* [General Options](#general-options)
* [In/Output Options]()
* [Weighting Options]()
* [Threshold Options]()

## General Options
FAS comes with multitude of options. The first group of options, the general arguments, contains 4 arguments.

[--bidirectional] if this option is used, FAS will calculate the score in both directions (seed -> query, query -> seed). This will create a second .domains file

[--cpus] With this option you can define how many cpus calcFAS is allowed to use

## Input Options
(1) There are several options that have an influence on the input of FAS. The first three options deal with which protein pairs should be scored:

[--seed_id] / [--query_id] These two options allow you to give a number of protein from either the seed or query fasta file. FAS will only calculated scores for the chosen ids in an all against all manner:

```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT --seed_id ID_1 ID_2 ... query_id ID_A
```

[--pairwise] With this option you can give FAS a file containing pairs of protein ids. Instead of doing an all against all calculation FAS will only calculate scores for these pairs. Each line in the file should contain one tab separated pair with the seed protein first and query second. The proteins need to be present in the seed and query input files.

(2) The other two input option allow you to use different feature sets:

[-d|--feature_types] With this option you can give FAS an input file that controls which feature groups should be used for the calculations. You can also define which features should be linearized.

```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT  -d PATH/featuretypes
```

This needs a file that looks like this:

```
 #linearized
 pfam
 smart
 #normal
 coils
 flps
 seg
 signalp
 tmhmm
 newfeatures
```

All features under #linearized will be linearized together all other feature groups should be under #normal. If you use features other than the standard feature groups that come with FAS you need to supply additional annotation files in the annotation directory with the next option.

[--extra_annotation] This option allows you to give additional annotations to FAS in the following way:


```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT  --extra_annotation new ...
```
The additional annotation file should be place in the annotation directory. If the file name for the seed is someseed.fasta than the extra annotation files should be named someseed_[EXTRA_ANNOTATION].json (eg someseed_new.json for the example), these extra files need to exist for seed, query and the references (if given). Multiple names for extra annotations can be given. 

You can create these .json files from tsv formatted files by using the annoParserFAS script that comes with FAS


## Weighting
Above we used FAS at its very basic with no more options given then the bare necessities. However, there are a lot of options that can be changed. Remember that you can always use the help option (-h) to display a description of all options.
In the first example we used a uniform weighting, so that all features would be weighted equally. To use a different weighting we need give a reference protein set [-r|]:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -r PATH/reference
```

The reference set is there give FAS information on the abundance of the features so that it can create a weighting based on that. It should have the same format as the two input sets (seed&ortholog). If you are not sure what set to use you should go with the proteome of the species the ortholog protein came from.

You can use the weight correction option (-g) to change the correction function on the feature counts (default: loge):

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -r PATH/reference -g linear
```

This sets the weighting to the original from FACT.

Finally you can give FAS a file with weight constraints (-x):

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -r PATH/reference -x PATH/weight_constraints
```

This file should look like this:

```
 #tool_constraints (this line must be kept)
 coils N
 flps N
 pfam 0.5
 seg 0.1
 signalp N
 smart N
 tmhmm N
 #feature_constraints (this line must be kept)
 tmhmm_transmembrane 0.1
 pfam_HlyD 0.25
```

The sum of all constraint values under #tool_constraints as well as #feature_constraints should not exceed 1.0.
Finally you can also change the weighting of the individual scores themselves with the weights option (-w):

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -w (0.6, 0.1, 0.3)
```

This would set the weight of the MS to 0.6, the CS to 0.1 and the PS to 0.3. The CS will only be calculated if its weight is higher than 0. (Not recommended to change this)

## In/Output Options
You can use the extendedout option (-e) to deactivate the _architecture output:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -e
```

The --query_id and --seed_id allow you to choose proteins (either option takes a variable number of arguments) from the query and seed input by their id and only make the calculation for them
```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -e --query_id q_protein_1 q_protein_2 --seed_protein s_protein_967
```

You can use the raw_output option (-a) to make FAS output its score to STDOUT by setting it to 1 or 2. 1 also suppresses the normal xml output:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -a 1
```

Using the feature_info (-y) will give you a file with information on the abundance of all seed and query features in the reference

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -y
```

FAS can write the output as the [PhyloProfile](https://github.com/BIONF/PhyloProfile) input format by using --phyloprofile. This option needs a mapping file that maps all query proteins to their species ncbi id. If the architecture output is deactivated, FAS will not create the .domains outputs.

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME --phyloprofile PATH/mapping_file
```

The mapping file is a table seperated by tabs:

```
protein_id_1    ncbi_id
protein_id_2    ncbi_id
protein_id_3    ncbi_id
```

Finally you can use the featuretypes option (-d) to change what feature file FAS will use and which will be linearized:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -d PATH/featuretypes
```

This needs a file that looks like this:

```
 #linearized
 pfam
 smart
 #normal
 coils
 flps
 seg
 signalp
 tmhmm
 newfeatures
```

The features under #linearized will get linearized while the ones under #normal are allowed to overlap. Note, that FAS will search for files with the names given here (pfam.xml, smart.xml, cast.xml,…, newfeatures.xml). All these files need to be in one of the xml input formats of FAS:
```
<?xml version="1.0"?>
<tool name="newfeatures">
 <protein id="EXAMPLE" length="439">
     <feature type="cd00012" instance="1">
         <start start="106"/>
         <end end="270"/>
     </feature>
 </protein>
</tool>
```

OR

```
<?xml version="1.0"?>
<tool name="PfamDB">
    <protein id="EXAMPLE" length="439">
        <feature type="Guanylate_cyc" instance="1" clan="CL0276" evalue="2.8e-10">
            <start inst_eval="1.8e-14" start="1" end="48"/>
        </feature>
    </protein>
</tool>
```

## Threshold Options

You can change the e-value filter for features with the efilter option (-f) and for feature instances with the inst_efilter (-i):

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -f 0.002 -i 0.02
```

You can also change the thresholds for priority mode with the priority_threshold option (-t) for the total number of feature instances and the max_cardinality option (-m) for the number of paths:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -t 40 -m 4000
```

There is also the possibility of allowing small overlaps in the path. This can be done by setting max_overlap (-c) to an overlap size (in amino acids) of your choice:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -c 10
```

By default overlaps are allowed to take up at maximum 40% of the size of either feature. This can be changed by using the max_overlap_percentage (set by using a value between 0.0 and 1.0).

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME -c 10 --max_overlap_percentage 0.5
```

This would set the threshold to 50%.

## Additional Options

The prior checks using the priority thresholds can be deactivated using the no_priority_check option (not recommended):

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME --no_priority_check
```

This opens up two more options: First the timelimit option. This option allows you to set(in seconds)/deactivate(set to 0) the timelimit the calculation for each pair is allowed to take before priority mode takes over (default 7200s). Secondly, the cores option which allows you to run the calculation on multiple cores:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME --no_priority_check --cores 4 --timelimit 600
```

You can switch to the classic MS calculation using the classicMS option:

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME --classicMS
```

Finally, the bidirectional option tells FAS to run the scoring in both directions. You can give a second reference for the reverse run using --ref_2 otherwise FAS will use the first reference for both calculations.

```
greedyFAS -q PATH/ortholog -s PATH/seed -j JOBNAME --bidirectional (-r PATH/reference_1 --ref_2 PATH/reference_2)
```

This will generate two normal output-files. One for each scoring direction. Additionally, it creates a csv file that gives a short overview over all scores or, if activated, the phyloprofile output.

## Output Formats
The standart FAS output contains the fas score for each protein pairing as well as the paths through both architectures taken during linearization. Below you can see an example:
```
<?xml version="1.0"?>
<out FAS_version="1.6.0" weighting="uniform" constraints="none" MS="new" priority="50/5000" overlap="0/0.4" efilters="0.001/0.01" timelimit="off" scoreweights="(0.7, 0.0, 0.3)" cores="1" linearized="pfam/smart" normal="cast/flps/seg/signalp/tmhmm">
    <query id="EXAMPLE" length="439">
        <template id="EXAMPLE" score="1.0" MS="1.0" PS="1.0" CS="0.0" LS="1.0" length="439" mode="exhaustive/exhaustive">
            <template_path>
                <feature type="Pfam_PF00349">
                    <instance start="98" end="238"/>
                </feature>
            </template_path>
            <query_path>
                <feature type="Pfam_PF00349">
                    <instance start="98" end="238"/>
                </feature>
            </query_path>
        </template>
    </query>
</out>

```

The root node (out) contains information about the run: First the FAS version used, then the weighting that was used (if a reference was given the correction function will be added, for example: /loge), the name of the constraint file if given, the MS (multiplicity score) scheme used, the two priority thresholds (feature number/cardinality), the overlap thresholds (size/percentage), the two e-filters (type/instance), the timelimit, the weights of the three scores (MS, CS, PS), the number of cores used, the linearized features and finally the normal features.

The root node has one type of child node (query) which is the proteins from the ortholog set (one node for each protein). It contains the id of the protein and the sequence length. Each query node has one type of child node, the template which is the proteins from the seed set. This node also contains the id and length of the protein together with all scores and the mode with which the path was chosen for the seed (1.) and query (2.). There are two possibilities for mode: exhaustive will always give the best path, priority might give a non optimal solution. The template node always has exactly two child nodes, the template path and the query path, which contain the chosen paths for both proteins for the score calculation. They have one type of child node (feature) which contains the feature id/name (not that the inputfile name is added at the front, like: Pfam_) and, if a reference was given, its weight in the score. If no reference was given, all features are weighted equally. Each feature node has a number of instance child nodes which list all occurrences of the feature in the path with their start and stop position.

The second file (JOBNAME_architecture) contains the full architecture of each protein from both sets:

```
<?xml version="1.0"?>
<architectures>
    <template id="EXAMPLE" length="439">
        <architecture>
            <feature type="Pfam_PF00349" evalue="NULL">
                <instance inst_eval="NULL" start="98" end="238"/>
            </feature>
        </architecture>
    </template>
    <query id="EXAMPLE" length="439">
        <architecture>
            <feature type="Pfam_PF00349" evalue="NULL">
                <instance inst_eval="NULL" start="98" end="238"/>
            </feature>
        </architecture>
    </query>
</architectures>
```
