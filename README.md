# cfdna-tf

**Goal:** Compute ctDNA fraction (tumor purity) from cfDNA **panel/WES** data (human blood) using **CNVkit + PureCN**, with an optional **MSAF-style VAF cross-check** via `ctDNAtools`.

- Primary estimate: **PureCN** (tumor-only OK with Panel-of-Normals) using coverage + SNV VCF, aided by CNVkit segments.
- Optional QC: **MSAF-style** from VCF VAFs (top clonal SNVs).

## Quickstart (Apple Silicon friendly)

```bash
# 1) Create conda env (arm64-friendly)
conda env create -f env/conda-environment.yml
conda activate cfdna-purity

# 2) Install the Python CLI
pip install -e .

# 3) Run
cfdna-tf estimate   --bam tumor.bam   --vcf tumor.vcf.gz   --bed targets.bed   --fasta hg38.fa   --out outdir   --msaf-check   --normals-dir normals   # optional: folder with *.bam for PoN (recommended)
```

**Output:** `outdir/ctdna_fraction.txt` with a single number (0-1), plus logs and PureCN/CNVkit artifacts.

## Inputs
- `--bam`: tumor cfDNA BAM (deduped, recalibrated if possible)
- `--vcf`: tumor SNV/indel VCF (`.vcf.gz` + `.tbi`)
- `--bed`: capture BED (pad 50–100 bp recommended)
- `--fasta`: reference FASTA (hg38 or hg19) with matching indices
- `--normals-dir` (optional): directory of normal cfDNA BAMs to build PureCN PoN

## What this tool does

1. **CNVkit** to compute coverage and segments from panel/WES using target+antitarget.
2. **PureCN** to estimate tumor purity using coverage + (optional) PoN + SNVs.
3. (Optional) **MSAF** cross-check using `ctDNAtools`.
4. Writes final purity as **ctDNA fraction** in `outdir/ctdna_fraction.txt`.

> For shallow WGS (0.1–1×), prefer **ichorCNA**. This repo focuses on **panel/WES cfDNA**.
