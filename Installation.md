# Table of Contents
* [NOTE](#note)
* [Install with Anaconda](#install-with-anaconda)
* [Install without Anaconda](#install-without-anaconda)

# NOTE: FAS works only with **Python3**

Check [FAQ](https://github.com/BIONF/FAS/wiki/FAQ) for setting python3 as default in Ubuntu.

# Install using pip

You can install FAS with pip:
```
python3 -m pip install greedyFAS
```

(\*) In case you **do not have admin rights**, and don't use package systems like Anaconda to manage environments you need to use the **--user** option (NOT recommended):
```
python3 -m pip install --user greedyFAS
```

and then add the following line to the end of your `.bashrc` or `.bash_profile` file, restart the current terminal to apply the change:
```
export PATH=$HOME/.local/bin:$PATH
```
After installing, please run **[prepareFAS](https://github.com/BIONF/FAS/wiki/prepareFAS)** to configure FAS before using.