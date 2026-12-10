### FASTA or FASTQ files

https://sexgenomicstoolkit.github.io/html/radsex/getting_started.html
https://github.com/SexGenomicsToolkit/sgtr

Installed RADSex through conda in its own environment

Inputs for RADSex are fasta or fastq files.

```
radsex process --input-dir ./samples --output-file markers_table.tsv --threads 16 --min-depth 1
radsex distrib --markers-table markers_table.tsv --output-file distribution.tsv --popmap popmap.tsv --min-depth 5 --groups M,F``
radsex signif --markers-table markers_table.tsv --output-file markers.tsv --popmap popmap.tsv --min-depth 5 --groups M,F

radsex process --input-dir . --output-file C1coverage_table.tsv --threads 8 --min-depth 1
```

sgtr
```
radsex_distrib(distribution.tsv)
radsex_marker_depths(markers.tsv)
```

#### If we have a genome:
```
radsex map --markers-file markers_table.tsv --output-file alignment_results.tsv --popmap popmap.tsv --genome-file genome.fasta --min-quality 20 --min-frequency 0.1 --min-depth 5 --groups M,F
```

sgtr
```
radsex_map_circos()
radsex_map_manhattan()
```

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


