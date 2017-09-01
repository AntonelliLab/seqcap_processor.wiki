# Outdated wiki!!
The information below is slightly outdated as the documentation and all example commands are written for an earlier version of `secapr` (seqcap_processor).
### Please check out our **new documentation** [here](https://github.com/AntonelliLab/seqcap_processor/blob/master/documentation.ipynb)!!!

However, you may find some useful tips and a very detailed explanation of many of the steps of the `secapr` pipeline in this wiki.

[![install with bioconda](https://img.shields.io/badge/install%20with-bioconda-brightgreen.svg?style=flat-square)](http://bioconda.github.io/recipes/secapr/README.html)


# _________________________________________

# From raw Illumina reads to phylogenetic inference
  
This document contains a detailed workflow for processing Illumina reads from sequence capture libraries, using the scripts from this github repository. The workflow is split into separate steps. Each step uses a different script, which is always listed in _italics_ at the beginning of the respective section. To prevent dependency and version-issues, it is strongly recommendable to use the [anaconda environment](https://www.continuum.io/why-anaconda) for running these scripts, which contains the correct versions of all implemented commands, python packages, etc. Click on this [link](https://3230d63b5fc54e62148e-c95ac804525aac4b6dba79b00b39d1d3.ssl.cf1.rackcdn.com/Anaconda-2.3.0-Linux-x86_64.sh) to download the anaconda package and install it on your machine/cluster. _Note: Anaconda is readily installed on the Gothenburg University server 'Albiorix'_  
  
After you installed the package please make sure to set the conda folder as your new default directory. You can do this by editing the .bashrc file in your home directory. To do this, follow the steps below:  
  
1. Enter your home directory:  
`cd ~`  
2. open the (hidden) .bashrc file:  
`nano .bashrc`  
3. Silence the following two lines by adding a # in front of them:  
     `#export PATH="/usr/local/bin:/usr/local/jar:$PATH:/usr/local/bin"`  
     `#export CONDA_DEFAULT_ENV=/usr/local/`  
4. Add the following two lines to the .bashrc file and save the changes. Make sure to give the correct path to the installation path of the anaconda repository. The below command is to be seen as an example which is specific for the computer-cluster Albiorix at Gothenburg University in Sweden:  
     `export PATH="/usr/local/anaconda/bin:/usr/local/anaconda/jar:$PATH:/usr/local/bin"`  
     `export CONDA_DEFAULT_ENV=/usr/local/anaconda`  
5. To exit the nano text-editor press CTRL+X, then press "Y" in order to save changes and hit ENTER to confirm.  
  
Important Note:  
Within this work-process you will be generating big amounts of data (>100GB per 48 samples). Please make sure you have enough free data storage available or check with your cluster-administrator where to perform this workflow.  