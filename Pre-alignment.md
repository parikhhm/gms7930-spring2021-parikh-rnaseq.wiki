# Get RNAseq raw files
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

### 2. Create data dir and copy over fastq files from shares dir
```
mkdir data
cp /shares/gms7930.003s20.vu/data/*.fastq data/
```

### 3. View fastq file
```
vim UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq

#In vim
#Quit without saving
:q
```

**fastq format:**

![](https://www.researchgate.net/profile/Reinhard_Schneider2/publication/256095540/figure/fig7/AS:298005665206280@1448061495472/FASTQ-file-1st-line-always-starts-with-the-symbol-followed-by-the-sequence.png)
