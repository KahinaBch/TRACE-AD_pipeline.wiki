# Results and figures

The list of result files is in the [README](https://github.com/KahinaBch/TRACE-AD_pipeline#5-results).
This page explains how the participant numbers, the PCA and the figures are made.

## Participant numbers

Before phasing, the participants' IDs are replaced by the numbers 1 to N, in the order of
the input VCF. The same numbers are used in every result file and figure. No original ID is
in the results, and no key file is written.

To link a number back to your own IDs, list the samples of your input: participant 5 is the
5th line of `bcftools query -l cohort.vcf.gz`. If your input came from plink files
(`--mode plink_to_vcf`), it is also the 5th line of the `.fam` file.

## PCA

One PCA per run, on the cohort only (the reference panel is not included), using the
protein's chromosome:

- SNPs with an allele frequency below `--pca_maf` (default 1%) are removed.
- The remaining SNPs are pruned for linkage disequilibrium (plink2 `--indep-pairwise 50 5 0.2`).
- `--n_pcs` components are computed (default 10). Above 5,000 participants, plink2's fast
  approximate method is used.

Results: `<cohort>_<chr>_pca.eigenvec` (one row per participant) and `.eigenval`. The run
report gives the number of SNPs used. In the figures, "PC1 (x% variance)" is the share of
PC1 in the total of the computed components.

PCAs from different cohorts are not on the same axes and should not be compared point by
point. They are meant to check each cohort on its own.

## Ancestry used in the figures

- **Global ancestry** of a participant: the ancestry with the highest proportion in
  `<cohort>_<chr>_flare.global.anc.gz`. This is FLARE's average over the protein's chromosome
  only, not a genome-wide estimate.
- **Local ancestry** of a haplotype: FLARE's call at the target variant (or at the nearest
  FLARE marker, see `--max_proxy_distance`).
- Haplotypes without a local ancestry call (`NA`) are left out of the confusion matrix, and
  participants with an `NA` haplotype are left out of the local and pair PCAs. The run report
  gives the number of `NA` haplotypes.

## Figures

In `figures/`, each as `.png` and `.pdf`:

| Figure | Shows |
|---|---|
| `<cohort>_<chr>.pca_global` | PC1 vs PC2, one point per participant, coloured by global ancestry |
| `<cohort>_<protein>.pca_local_<variant>` | PC1 vs PC2, coloured by local ancestry at the variant: the ancestry of both haplotypes if they agree, **Mixed** if they differ |
| `<cohort>_<protein>.pca_pair_<variant>` | PC1 vs PC2, coloured by the pair of haplotype ancestries at the variant (EUR/EUR, AFR/EUR...): Mixed in detail |
| `<cohort>_<protein>.confusion_<variant>` | local ancestry of each haplotype (rows) against the global ancestry of the participant carrying it (columns) |

**Confusion matrix.** One count per haplotype, so 2 per participant. Each row sums to 100%:
a cell is the share of the row's haplotypes with that global ancestry, with its count. The
diagonal is agreement between local and global ancestry, and the overall agreement is given
above the matrix and in the run report.

**Pair PCA.** The pairs with their own colour are a fixed list, the same for every cohort:
EUR/EUR, AFR/AFR, AMR/EUR, AFR/EUR, AMR/AMR, AFR/AMR, EUR/MID and CSA/EUR. Every other pair is
grouped as **Other**; the run report lists which pairs are in Other and how many
participants each has.

**Colours and markers** are fixed per ancestry and per pair, so they are the same in every
cohort. The most numerous groups are drawn first, so that smaller groups stay visible on top.
Common groups are drawn lighter: in the global PCA AFR, AMR and EUR; in the local and pair
PCAs any group of 150 participants or more.

Two variants close together (such as rs429358 and rs7412 in APOE, 138 bp apart) usually fall
in the same FLARE ancestry segment and then give identical figures.
