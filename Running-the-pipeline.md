# Running the pipeline

```
./nextflow run KahinaBch/TRACE-AD_pipeline -r main -profile slurm,apptainer \
    --vcf cohort.vcf.gz --cohort ADNI --protein TREM2
```

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `--vcf` | required | the input file: bgzipped VCF (`.vcf.gz`), GRCh38, with genotypes (`GT`), containing the protein's chromosome |
| `--cohort` | required | a short name used to name the results, e.g. `ADNI` |
| `--protein` | required | `APOE` (chr19) or `TREM2` (chr6), or one you [add](Adding-a-protein) |
| `--outdir` | current folder | where `results_<cohort>_<protein>/` is created |
| `--ref_dir` | `./trace_ad_references` | where the reference panel is downloaded and kept. Use the same folder for every run so it is downloaded only once. |
| `--threads` | `8` | CPUs for FLARE and the PCA. Phasing always runs on 1 thread: with several threads, Beagle phases slightly differently on each run, and the ancestry results change with it. On 1 thread, the same input always gives the same results (it takes longer: about 2.5 hours for 2,500 participants on chromosome 19). |
| `--beagle_mem_gb` | `24` | memory for phasing, in GB |
| `--flare_mem_gb` | `48` | memory for FLARE, in GB. Increase both for large cohorts if a step fails with "out of memory". |
| `--individual_files` | off | also write the files with one row per participant (global and local ancestry, PCA coordinates) in `individual_level/`. Without it, the results hold only tables, figures and reports. |
| `--ignore_flips` | off | continue even if strand flips or REF/ALT swaps are found (those sites are then lost) |
| `--max_proxy_distance` | `20000` | FLARE skips rare variants, so a rare target's local ancestry is read from the nearest FLARE marker. This is the furthest distance (bp) accepted; beyond it, the result is `NA`. |
| `--n_pcs` | `10` | principal components computed by the PCA of the cohort |
| `--pca_maf` | `0.01` | minimum allele frequency of the SNPs kept for the PCA |
| `--flare_jar`, `--beagle_jar` | downloaded | paths to local copies of the programs |
| `--help` | | print all options |

**The work folder** (`work/`, in the folder where you start `nextflow`) is deleted when a run
succeeds, because it holds participant-level intermediate files (phased genotypes, FLARE's
per-haplotype output). A failed or interrupted run keeps it, so that `-resume` can continue
from where it stopped.

**Helper modes**, run before the main run when needed:

| Command | What it does |
|---|---|
| `--mode plink_to_vcf --bfile PREFIX` | converts plink files (`PREFIX.bed/.bim/.fam`) to `PREFIX.vcf.gz`. Optional: `--chrom 19` exports only that chromosome, `--out NAME` sets the output name. |
| `--mode fix_strands --vcf FILE --protein P` | corrects strand flips and REF/ALT swaps against the reference panel. The pipeline prints this command when it is needed. |

**No internet on the machine running `nextflow`?** Download these on another machine from the
[releases page](https://github.com/KahinaBch/TRACE-AD_pipeline/releases): put
`ref_<chr>_phased.vcf.gz` in a folder passed as `--ref_dir`, and pass the two programs with
`--flare_jar` and `--beagle_jar`.

## SURF Snellius

`-profile snellius` sets the scheduler (SLURM, partition `genoa`) and Apptainer.

Since Snellius updated Apptainer in December 2026, containers can fail there with
"Failed to create user namespace: maximum number of user namespaces exceeded". If that
happens, use **`-profile snellius_modules`**: the same steps, with Snellius's own software
modules instead of containers (BCFtools 1.22, Java 21, PLINK 2.00a3.7, Pysam 0.22.1,
matplotlib 3.10.3). Beagle and FLARE are the same programs either way, so the ancestry
results are the same.

## Your cluster's settings (queue, account...)

Write them in a small file, e.g. `mysite.config`, and add `-c mysite.config` to the command.
Examples:

```
// SLURM
process.queue          = 'normal'
process.clusterOptions = '--account=my_project'
```

```
// PBS Pro / PBS/Torque
process.queue          = 'workq'
process.clusterOptions = '-A my_project'
```

```
// Grid Engine: multi-CPU steps (FLARE, PCA) need your cluster's parallel
// environment, otherwise they get one CPU. List them with: qconf -spl
process.penv  = 'smp'
process.queue = 'all.q'
```

```
// LSF
process.queue = 'normal'
```

Ask your HPC support if you don't know your queue, account or parallel environment names.
