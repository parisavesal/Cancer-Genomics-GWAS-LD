# Genetic Association & Linkage Disequilibrium

A computational genomics coursework analysis of a chromosome 10 case-control dataset, using single-marker association tests and population-specific linkage disequilibrium (LD) analysis in R.

## Dataset and scope

The course dataset contains 1,000 participants and 28,501 SNPs before quality control, as documented in the original project. This is a chromosome-specific educational example, not a genome-wide clinical discovery study.

## Analytical workflow

1. Verify genotype, phenotype and SNP annotation alignment.
2. Exclude samples with zero or undefined heterozygosity and report call rates.
3. Perform single-SNP association testing, with a stratified sensitivity analysis.
4. Apply Bonferroni correction and visualize association signals using Manhattan plots.
5. Select 200 markers surrounding the lead association and compare LD using |D′| and r² across CEU and JPT/CHB groups.

## Run locally

Requires R, BiocManager, snpStats and hexbin. Obtain the authorized course dataset and place `snps_10.dat` in `data/`.

```bash
Rscript analysis.R
```

The script installs missing dependencies. Execute from the repository root; outputs are written to `R_outputs/`.

## Expected outputs

- `sample_qc.csv` — sample-level QC.
- `gwas_results.csv`, `top20_gwas_snps.csv` — association statistics.
- `manhattan_chr10.pdf`, `manhattan_chr10_hexbin.pdf` — association visualization.
- Population-specific LD heatmaps and `ld_summary.csv`.

## Limitations and validation

This is a limited educational analysis. For a full GWAS, additional variant/sample QC, ancestry and relatedness checks, and appropriate covariate adjustment may be required. Validate population labels and SNP ordering. The original preparation used Python numerical pre-checks; the R script has not been independently executed in that environment. No significant loci or effect estimates are claimed here.

## Skills demonstrated

R · snpStats · genetic association testing · genotype QC · multiple testing · linkage disequilibrium · statistical visualization

Coursework: Computational Biomedicine, University of Göttingen. The course data are not included; verify permission before sharing.
