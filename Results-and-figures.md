# Results and figures

The list of result files is in the [README](https://github.com/KahinaBch/TRACE-AD_pipeline#5-results).
This page explains how the tables, the PCA and the figures are made.

## What is in the results

Counts, percentages and figures only: no result file has one row per participant, and the
work folder, which holds the participant-level intermediate files, is deleted when the run
succeeds. Counts are exact, small ones included (a cell can be 1 or 2 participants): check
your data-access rules before sharing them.

## Participant numbers

Before phasing, the participants' IDs are replaced by the numbers 1 to N, in the order of
the input VCF. No original ID is in any file, and no key file is written.

With `--individual_files`, the files with one row per participant (FLARE's global ancestry,
the local ancestry table, the PCA coordinates) are also written, in `individual_level/`,
with these numbers. To link a number back to your own IDs, list the samples of your input:
participant 5 is the 5th line of `bcftools query -l cohort.vcf.gz`. If your input came from
plink files (`--mode plink_to_vcf`), it is also the 5th line of the `.fam` file.

## PCA

One PCA per run, on the cohort only (the reference panel is not included), using the
protein's chromosome:

- SNPs with an allele frequency below `--pca_maf` (default 1%) are removed.
- The remaining SNPs are pruned for linkage disequilibrium (plink2 `--indep-pairwise 50 5 0.2`).
- `--n_pcs` components are computed (default 10). Above 5,000 participants, plink2's fast
  approximate method is used.

Results: `<cohort>_<chr>_pca.eigenval`, and with `--individual_files` the coordinates of
each participant (`individual_level/<cohort>_<chr>_pca.eigenvec`). The run report gives the
number of SNPs used. In the figures, "PC1 (x% variance)" is the share of
PC1 in the total of the computed components.

PCAs from different cohorts are not on the same axes and should not be compared point by
point. They are meant to check each cohort on its own.

## Ancestry used in the tables and figures

- **Global ancestry proportions** of a participant: FLARE's average over the protein's
  chromosome only, not a genome-wide estimate. FLARE's proportions add up to 0.997-1.002;
  they are rescaled to add up to exactly 1.
- **Dominant global ancestry**: the ancestry with the highest proportion.
- **Local ancestry** of a haplotype: FLARE's call at the target variant (or at the nearest
  FLARE marker, see `--max_proxy_distance`).
- Haplotypes without a local ancestry call (`NA`) are left out of the confusion matrix, and
  participants with an `NA` haplotype are left out of the local and pair PCAs and of the
  agreement counts. The tables and the run report give their number.
- The reference panel's MID group (Middle East and North Africa) is written **MENA**.

## Tables

In `tables/`, tab-separated:

| Table | Shows |
|---|---|
| `<cohort>_<chr>.global_ancestry` | one row per ancestry. **Dominant ancestry**: number and % of participants whose dominant global ancestry it is. **Share**: mean, SD, median, minimum and maximum of that ancestry's proportion across participants, and person-equivalents (the sum of all participants' proportions: the columns add up to N). |
| `<cohort>_<protein>.local_pairs_<variant>` | every possible pair of haplotype ancestries at the variant, zeros included: same ancestry on both haplotypes (EUR/EUR...) and two different ones (EUR/MENA, MENA/OCE...), with the number and % of participants. No pair is grouped. Participants with an `NA` haplotype are on a separate row. |
| `<cohort>_<protein>.agreement_<variant>` | how the local ancestry of a participant's two haplotypes compares with their dominant global ancestry: both agree, one differs, both differ, at least one differs (n and %), and the share of haplotypes that agree. First for all participants, then by dominant global ancestry. |
| `<cohort>_<protein>.confusion_<variant>` | the numbers behind the confusion matrix figure: haplotypes by local ancestry (rows) and global ancestry of the participant carrying them (columns), with totals and the overall agreement |
| `<cohort>_<protein>.allele_by_local_ancestry_<variant>` | haplotypes carrying each allele of the variant, by local ancestry, and the allele frequency on each ancestry background (for APOE rs429358: the ε4 allele C) |

Every total is checked before the tables are written (for example, the pairs and the `NA`
row add up to N); if one check fails, the run stops.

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
EUR/EUR, AFR/AFR, AMR/EUR, AFR/EUR, AMR/AMR, AFR/AMR, EUR/MENA and CSA/EUR. Every other pair is
grouped as **Other** in the figure; the `local_pairs` table gives every pair with its number
of participants, and the run report lists the pairs in Other.

**Colours and markers** are fixed per ancestry and per pair, so they are the same in every
cohort. The most numerous groups are drawn first, so that smaller groups stay visible on top.
Common groups are drawn lighter: in the global PCA AFR, AMR and EUR; in the local and pair
PCAs any group of 150 participants or more.

Two variants close together (such as rs429358 and rs7412 in APOE, 138 bp apart) usually fall
in the same FLARE ancestry segment and then give identical figures and tables; a few
participants can differ (one in ADNI).
