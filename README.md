# Genetic Association & Linkage Disequilibrium

A computational genomics coursework analysis of a chromosome 10 case-control dataset, using single-marker association tests and population-specific linkage disequilibrium (LD) analysis in R.

## Dataset and scope

The bundled `snpStats::for.exercise` dataset contains 1,000 simulated case/control observations and 28,501 SNPs on chromosome 10. It was generated from public HapMap genotype data. It is not a real cancer patient cohort or a genome-wide clinical discovery study. A local course dataset can optionally be used; its exact equivalence to the bundled data has not been verified. See the [snpStats dataset documentation](https://rdrr.io/bioc/snpStats/man/for.exercise.html).

## Analytical workflow

1. Verify genotype, phenotype and SNP annotation alignment.
2. Exclude samples with zero or undefined heterozygosity and report call rates.
3. Perform single-SNP association testing, with a stratified sensitivity analysis.
4. Apply Bonferroni correction and visualize association signals using Manhattan plots.
5. Select 200 markers surrounding the lead association and compare LD using |D′| and r² across CEU and JPT/CHB groups.

## Run locally

Requires R, BiocManager, snpStats and hexbin. No separate download is required for the bundled example. To use an authorized course dataset instead, place `snps_10.dat` in `data/`.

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

This is a limited educational analysis. For a full GWAS, additional variant/sample QC, ancestry and relatedness checks, and appropriate covariate adjustment may be required. Validate population labels and SNP ordering. The original preparation used Python numerical pre-checks. The updated CI is configured to run the bundled example and validate output ranges; full execution and numerical reproduction remain pending. The output directory records the data source and R session information. No significant loci or effect estimates are claimed here.

## Skills demonstrated

R · snpStats · genetic association testing · genotype QC · multiple testing · linkage disequilibrium · statistical visualization

Coursework: Computational Biomedicine, University of Göttingen. Local course data are not included; verify permission before sharing.
