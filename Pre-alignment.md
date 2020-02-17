## Get raw sequence data

### 1. Copy over fastq files from shares dir
```
cp /shares/gms7930.003s20.vu/data/*.fastq data/
```


## View and QC raw sequence data
### 1. View fastq file 
```
vim UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1.fastq

#In vim
#Quit without saving
:q
```

**fastq format:**

![](https://www.researchgate.net/profile/Reinhard_Schneider2/publication/256095540/figure/fig7/AS:298005665206280@1448061495472/FASTQ-file-1st-line-always-starts-with-the-symbol-followed-by-the-sequence.png)

### 2. Run fastqc on both read files
```
fastqc data/UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read* -o output
```

### 3. View fastqc output
```
cd output

#To view fastqc report:


#To view raw output:

#Unzip both zipped fastqc output folders
unzip '*.zip'

vim UHR_Rep1_ERCC-Mix1_Build37-ErccTranscripts-chr22.read1_fastqc/fastqc_data.txt
```

