# Input on GRCh37 (hg19)

The pipeline needs GRCh38 and stops if your file is on GRCh37. Two options:

**a) Re-impute on a GRCh38 reference** (best option, if available): the TOPMed Imputation
Server accepts GRCh37 input and returns GRCh38 results.

**b) Convert ("lift over") the file to GRCh38**, for example with Picard:

```
# GRCh38 genome and the UCSC GRCh37 -> GRCh38 chain file
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
gunzip hg38.fa.gz
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg19/liftOver/hg19ToHg38.over.chain.gz
samtools faidx hg38.fa
picard CreateSequenceDictionary R=hg38.fa O=hg38.dict

# UCSC files name chromosomes "chr19": rename yours first if they are "19"
for i in $(seq 1 22); do echo -e "$i\tchr$i"; done > to_chr.txt
bcftools annotate --rename-chrs to_chr.txt cohort_hg19.vcf.gz -Oz -o cohort_hg19.chr.vcf.gz

picard -Xmx16g LiftoverVcf I=cohort_hg19.chr.vcf.gz O=cohort_hg38.vcf.gz \
    CHAIN=hg19ToHg38.over.chain.gz R=hg38.fa REJECT=rejected.vcf.gz \
    RECOVER_SWAPPED_REF_ALT=true
```

Then run the pipeline on `cohort_hg38.vcf.gz`. Sites that could not be converted are in
`rejected.vcf.gz`.

No samtools, bcftools or picard installed? Run them through a container, e.g.:

```
apptainer exec docker://quay.io/biocontainers/picard:3.4.0--hdfd78af_0 picard ...
```
