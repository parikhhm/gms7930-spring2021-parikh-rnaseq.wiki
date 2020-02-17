## Download PUTTY
### 1. Download portable PuTTY [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
 ![](https://github.com/parikhhm/gms7930-spring2020-parikh-rnaseq/blob/master/images/putty_install.png)
### 2. Open putty and specify `Host Name: sc.rc.usf.edu` and `Port: 22`
 ![](https://github.com/parikhhm/gms7930-spring2020-parikh-rnaseq/blob/master/images/putty_connect.png)
### 3. Login with USF NetID username and password
 ![](https://github.com/parikhhm/gms7930-spring2020-parikh-rnaseq/blob/master/images/hpc_login.png)

## Install Miniconda:  
### 1. Copy link address for Miniconda Linux 64-bit for Python 3.7 [here](https://docs.conda.io/en/latest/miniconda.html).
    
![](https://github.com/parikhhm/gms7930-spring2020-parikh-rnaseq/blob/master/images/conda_download.png)

### 2. Download and install Miniconda3 to home directory on HPC
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
### 3. Add Miniconda to path

    vim ~/.bashrc
   
    #In vim
    i
    export PATH="$HOME/miniconda3/bin:$PATH"
    :wq

    source ~/.bashrc


## Create and activate new conda env
### Create conda env from pre-made yml file
```
conda env create -f /shares/gms7930.003s20.vu/gms7930_rnaseq.yml

#See available conda environments
conda env list

source activate gms7930

#See packages in current conda env
conda list
```

### OR create conda env from scratch
```
#Create new conda env
conda create -n gms7930 python=3.5
source activate gms7930

#Install packages individually (https://anaconda.org/)
conda install -c bioconda star
conda install -c bioconda samtools
conda install -c bioconda picard
conda install -c bioconda fastqc
conda install -c bioconda rna-seqc

OR

#Install packages at same time
conda install -c bioconda star samtools picard fastqc rna-seqc
```

Software sources:  
| Tool | Source |
|---|---|
| FASTQC | https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ |
| Flexbar | https://github.com/seqan/flexbar |
| SAMTOOLS | http://www.htslib.org/ |
| STAR | https://github.com/alexdobin/STAR |
| RNASEQC | https://github.com/broadinstitute/rnaseqc/releases |
| Picard | https://broadinstitute.github.io/picard/ |

## Set up project directory
### 1. Create and move into new project directory
```
#Create new project directory
mkdir gms7930_rnaseq

#Move into project directory
cd gms7930_rnaseq

#Print working directory (current location)
pwd

#List items in current directory
ls
```
### 2. Create sub-directories
```
mkdir data
mkdir output
ls
```