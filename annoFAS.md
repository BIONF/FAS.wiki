# annoFAS

This script is used to perform functional annotation for a list of input protein sequences in FASTA format.

Example usage
```
annoFAS --fasta input.fasta --path <output-directory> --name <output-folder-name>
```
To have the complete list of available options, read the help message of the annoFAS script
```
annoFAS -h
```

Currently we annotate the protein sequences with 7 annotation tools/databases: [cast](https://academic.oup.com/bioinformatics/article/16/10/915/223582), [THMHH](http://www.cbs.dtu.dk/services/TMHMM/), [COILS](https://embnet.vital-it.ch/software/COILS_form.html), [SignalP](http://www.cbs.dtu.dk/services/SignalP/), [SEG](http://www.biology.wustl.edu/gcg/seg.html), [PFAM](https://pfam.xfam.org/) and [SMART](http://smart.embl-heidelberg.de/).

_**(\*) NOTE: annoFAS function requires [hmmscan](http://hmmer.org/) to do the annotation. Please install it if needed!!!**_