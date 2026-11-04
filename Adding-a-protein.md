# Adding a protein

Add one row per variant to `assets/targets.csv`:

```
protein,chrom,label,rsid,pos,ref,alt
TREM2,6,R47H,rs75932628,41161514,C,T
```

| Column | Meaning |
|---|---|
| `protein` | the name used with `--protein` |
| `chrom` | chromosome number; must have a published panel (2, 6 or 19) |
| `label` | short name used for the result columns (`R47H_hap0_allele`, ...) |
| `rsid` | dbSNP identifier (for the reports) |
| `pos` | position on GRCh38 |
| `ref`, `alt` | alleles on the **forward (+) strand** of GRCh38, ALT being the allele of interest |

**Careful with genes on the minus strand** (TREM2 is one): gene-centred sources give the
complementary bases. R62H, for example, is listed as G>A in some sources but is C>T on the
forward strand.

All variants of one protein must be on the same chromosome. If `ref`/`alt` disagree with the
reference panel, the sanity check stops the run and says so.
