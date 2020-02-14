Install mini conda:  
https://docs.conda.io/en/latest/miniconda.html

Create and activate new conda env
```
conda create -n gms7930 python=3.5
source activate gms7930
```

Software sources:  
FASTQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/  
SAMTOOLS: http://www.htslib.org/  
STAR: https://github.com/alexdobin/STAR  
RNASEQC: https://github.com/broadinstitute/rnaseqc/releases  
Picard: https://broadinstitute.github.io/picard/  

Install packages (https://anaconda.org/)
```
conda install -c bioconda star
conda install -c bioconda samtools
conda install -c bioconda picard
conda install -c bioconda fastqc
conda install -c bioconda rna-seqc

OR

conda install -c bioconda star samtools picard fastqc rna-seqc
```