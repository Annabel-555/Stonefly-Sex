Installed RADSex through conda in its own environment

```
radsex process --input-dir ./samples --output-file markers_table.tsv --threads 16 --min-depth 1
radsex distrib --markers-table markers_table.tsv --output-file distribution.tsv --popmap popmap.tsv --min-depth 5 --groups M,F``
radsex signif --markers-table markers_table.tsv --output-file markers.tsv --popmap popmap.tsv --min-depth 5 --groups M,F
```
