# TRACE-AD local ancestry pipeline

Install, test and run: see the [README](https://github.com/KahinaBch/TRACE-AD_pipeline#readme).

Cohorts are asked for the **APOE** run (chr19, rs429358 and rs7412) for now. The pipeline also
runs TREM2 (chr6), and other proteins can be added.

This wiki has the details:

- [Running the pipeline](Running-the-pipeline): all parameters, and your cluster's settings (queue, account...)
- [Results and figures](Results-and-figures): the tables, the PCA, and how each figure is made
- [Adding a protein](Adding-a-protein)
- [Input on GRCh37](Input-on-GRCh37): converting your file to GRCh38

## Citations

- **FLARE**: Browning SR, Waples RK, Browning BL (2023). Fast, accurate local ancestry
  inference with FLARE. *Am J Hum Genet* 110(2):326-335.
- **Beagle**: Browning BL, Tian X, Zhou Y, Browning SR (2021). Fast two-stage phasing of
  large-scale sequence data. *Am J Hum Genet* 108(10):1880-1890.
- **Reference panel**: Koenig Z et al. (2024). A harmonized public resource of deeply
  sequenced diverse human genomes. *Genome Res* 34(5):796-809.
