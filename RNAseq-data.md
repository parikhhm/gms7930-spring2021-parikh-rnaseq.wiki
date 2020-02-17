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