### FASTA or FASTQ files

https://sexgenomicstoolkit.github.io/html/radsex/getting_started.html
https://github.com/SexGenomicsToolkit/sgtr

Installed RADSex through conda in its own environment

Inputs for RADSex are fasta or fastq files.

```
radsex process --input-dir ./C2/forward --output-file FOR_C2_markers_table.tsv --threads 4 --min-depth 1

radsex distrib --markers-table FOR_C2_markers_table.tsv --output-file FOR_C2_distribution.tsv --popmap FOR_C2_popmap.tsv --mi
n-depth 5 --groups M,F

radsex signif --markers-table markers_table.tsv --output-file markers.tsv --popmap popmap.tsv --min-depth 5 --groups M,F

radsex process --input-dir . --output-file C1coverage_table.tsv --threads 8 --min-depth 1
```

sgtr
```
radsex_distrib(distribution.tsv)
```
C1
<img width="1863" height="1158" alt="image" src="https://github.com/user-attachments/assets/2096e043-ca26-4a2c-82f1-64c3cc58bec5" />


C2
<img width="1863" height="1158" alt="image" src="https://github.com/user-attachments/assets/922c97b9-a610-4cbe-9a3b-b452c90285f5" />


```
radsex_marker_depths(markers.tsv)
```


#### If we have a genome:
```
radsex map --markers-file markers_table.tsv --output-file alignment_results.tsv --popmap popmap.tsv --genome-file genome.fasta --min-quality 20 --min-frequency 0.1 --min-depth 5 --groups M,F
```

sgtr
```
radsex_map_circos()
```
C1
<img width="2062" height="1481" alt="image" src="https://github.com/user-attachments/assets/ee27809c-a869-4ee7-b472-29a6ea5a8657" />



C2
<img width="2062" height="1481" alt="image" src="https://github.com/user-attachments/assets/d1ce2990-74c2-46c7-aaef-f4b51fdb2318" />



```
radsex_map_manhattan()
```
C1
<img width="1729" height="1062" alt="image" src="https://github.com/user-attachments/assets/c2f452de-0bc4-452e-ad43-88b996b92a55" />

C2
<img width="1729" height="1062" alt="image" src="https://github.com/user-attachments/assets/530488bb-a3f5-4d74-b80c-b14bc3028213" />



### VCF Files

https://samtools.github.io/bcftools/bcftools.html#merge

```
#!/bin/bash -e
#SBATCH--job-name=C2Mmerge
#SBATCH--cpus-per-task=1
#SBATCH--time=2:00:00
#SBATCH--mem=4G

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/stoneflies/env

bcftools merge M/_nesi*.vcf.gz -o C2_M.vcf.gz
```

#### VCFtools depth
https://vcftools.sourceforge.net/man_latest.html

```
vcftools --gzvcf C1_F.vcf.gz --site-mean-depth --out C1F_depth
```
runs quickly in terminal


# R time!
```
F_C1<- read.table("C1F_depth.ldepth.mean", header=T)
head(F_C1)

M_C1 <- read.table("C1M_depth.ldepth.mean", header=T)
head(M_C1)

names(F_C1)[3]="F_MEAN_DEPTH"
names(M_C1)[3]="M_MEAN_DEPTH"
names(F_C1)[4]="F_VAR_DEPTH"
names(M_C1)[4]="M_VAR_DEPTH"

library(dplyr)
full_join(F_C1, M_C1, by=c("CHROM" = "CHROM", "POS"="POS")) -> C1

head(C1)
C1[,7]<-C1[,3]/C1[,5]

library(ggplot2)
ggplot(data=C1, aes(x=POS, y=V7))+geom_point()
```
