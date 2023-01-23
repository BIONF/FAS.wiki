* [Obscure Options](#obscure-options)
## Weighting

There are several options to adjust the feature weighting. However, the major differences are between the uniform and the statistical weighting. The uniform weighting gives every feature the same weight for the scoring. This is the default weighting if no reference protein set is given. We also recommend using this weighting when working with features of interest that are very abundant. For example, features such as Transmembrane domains are very common in a the protein set of a taxon which leads to lower weights in the statistical weighting. 

We generally recommend the statistical weighting in standard analysis as this assigns weights based on the feature abundance. Here rare features will have more impact. This does not necessarily reflect the biological importance of the feature. However, it reduces the impact of highly abundant features such as low complexity regions where the importance to the function is hard discern.

We do not recommend changing the weight correction function in standard analysis. This option is mainly for fine tuning the weighting. It might be of interest when setting up a standard reference protein set (We usually recommend using the protein set of the seed or ortholog taxa as reference. However, this may not always be feasible). There is no definite way to recommend settings here. We suggest testing out the different functions and decide based on the results.

Lastly, the minimal weight constraints option is of interest when there is interest in a specific feature. Again, this option has no recommended settings as it depends highly on the research question. For example, if one is interested in proteins that contain Transmembrane domains, it might be interest to set the minimal weight to 0.5 to make sure that even in architectures with many features this domain will drive the scoring. Note, that this option is only available when using the statistical, reference based weighting.


## Score weighting

The score weighting decides how much the individual scores (Multiplicity Score, Positional Score) contribute to the combined FAS score. As the .tsv output of FAS also provides the individual scores it is not recommended to change these weightings.
However, as the linearization is driven by the combined FAS score it might be interest when working with proteins where large differences in the position of features is expected. This might be relevant when using FAS to find similar feature architectures independent of gene orthology as was done in [FACT](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-417)