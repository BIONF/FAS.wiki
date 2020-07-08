## Set python3 as default
[For Ubuntu only]
As Python2 will soon not being supported anymore, we should move to Python3. To make Python3 as default Python for your system, just add this line at the beginning of your `~/.bashrc` file
```
alias python=python3
```
Together with Python3, pip3 should also be set as default to replace pip
```
sudo update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 1
```