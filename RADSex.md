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

I think use https://samtools.github.io/bcftools/bcftools.html#merge to merge them again into male and female

#### VCFtools depth
https://www.htslib.org/doc/samtools-depth.html
or actually I think https://vcftools.sourceforge.net/man_latest.html can't remember why
