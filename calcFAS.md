# calcFAS
* [Introductions](#introductions)
* [Getting Started](#getting-started)
* [Advanced Usage](#advanced-usage)
    * [General Options](#general-options)
    * [Weighting](#weighting)
    * [In/Output Options](#in/output-options)
    * [Threshold Options](#threshold-options)
    * [Additional Options](#additional-options)
    * [Output Formats](#output-formats)

## Introduction
calcFAS is the main script of FAS. It can be used directly with a seed and query input in fasta format. calcFAS calculates the Feature Architecture Similarity between protein pairs.

## Getting started
FAS can be run by using the following command:

```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT
```
The [-s|--seed] and [-q|--query] options designate the input files for the seed and the query. These file should be in fasta format and can contain any number sequences. The [-a|--annotation_dir] designates a directory where the feature annotations for the seed and query will be stored. These annotations will be of the same name as the fasta file (ortholog.json, seed.json) and are in json format If an annotation already exist in this directory FAS will use it by default and skip the annotation step. The [-o|--out_dir] option designates an output directory for FAS. By default, FAS creates two output files named seed#query.tsv and seed#query_forward.domains. 
You can also give calcFAS a so called reference proteome to allow for non uniform weighting of the features with [-r|ref_proteome]. We recommend using the proteome of the query species for this: 
```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -r PATH/proteome.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT
```
If you want FAS to directly calculate the score in both directions, you can use the [--bidirectional] option:
```
calcFAS -q PATH/ortholog.fasta -s PATH/seed.fasta -r PATH/proteome.fasta -a PATH/ANNOTATION -o PATH/FAS_OUT --bidirectional --ref_2 PATH/proteome2.fasta
```
The [--ref_2] options allows you to give a second proteome for the weighting for the reverse scores


## [Advanced Usage](https://github.com/BIONF/FAS/wiki/calcFAS-Advanced-Usage)

## [File Formats](https://github.com/BIONF/FAS/wiki/file-formats)
