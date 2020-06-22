under construction
# parseInterPro
This script can parse the `.csv` output of **InterProScan** and create `.xml` input files for **FAS**. By default, all member databases of InterPro get their own xml file:

```
parseInterPro -i INPUT.csv -o OUTPUTFOLDER
```

or as a single file:

```
parseInterPro -i INPUT.csv -o OUTPUTFOLDER -s
```