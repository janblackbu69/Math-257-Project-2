# Canonical Correlation Analysis: A Tutorial

Susan Peck and Jan Blackburn

Math 257, Multivariate Analysis, San José State University, Fall 2026

## Overview

Canonical correlation analysis (CCA) measures how strongly two sets of variables are related by maximizing the correlation between a linear combination of each set. This project is a tutorial on classical CCA. The paper explains how CCA works with a small worked example and the eigenvalue solution, applies it to body size and heart health measurements from NHANES, and uses a simulation to show where CCA helps and where it can mislead.

## Repository Contents

| File | Description |
|---|---|
| `Math257_Project2_CCA_Analysis_v3.9.Rmd` | R Markdown source for the paper, with the code for every analysis, table, and figure |
| `Math257_Project2_CCA_Analysis_v3.9.pdf` | The knitted paper |
| `references.bib` | BibTeX references cited in the paper |
| `.gitignore` | Keeps R, RStudio, and knitting byproducts out of the repository |

## Data

**NHANES.** The real data come from the `NHANES` R package (Pruim), a teaching version of the 2009 to 2010 and 2011 to 2012 cycles of the National Health and Nutrition Examination Survey. The data load directly in R, so nothing needs to be downloaded. The package authors adapted the data for teaching, so the results illustrate the method rather than make health claims.

The analysis sample keeps adults (age 18 or older) and one row per participant, since the package resamples the survey with replacement. A diastolic blood pressure of 0 is treated as missing, and only complete cases are used, which leaves 4,325 adults.

| Set | Variables |
|---|---|
| Body size (p = 3) | Height, weight, and BMI |
| Heart health (q = 5) | Systolic blood pressure, diastolic blood pressure, pulse, HDL cholesterol, and total cholesterol |

**Simulation.** The simulated data are generated inside the R Markdown file with a fixed seed (`set.seed(257)`), so every knit gives the same results. Two sets of m variables each (m = 2, 5, 10, and 20) are simulated at sample sizes of 50, 200, and 1,000, with 500 replicates per setting. In the related scenario, every pair of variables has correlation 0.1. In the unrelated scenario, the two sets are independent.

## How to Reproduce the Paper

1. Install R and RStudio.
2. Install the R packages used in the paper.

   ```r
   install.packages(c("NHANES", "dplyr", "tidyr", "knitr", "rmarkdown"))
   ```

3. Install LaTeX if it is not already installed, since the paper knits to PDF. The `tinytex` package is the simplest option.

   ```r
   install.packages("tinytex")
   tinytex::install_tinytex()
   ```

4. Keep `Math257_Project2_CCA_Analysis_v3.9.Rmd` and `references.bib` in the same folder, open the Rmd in RStudio, and click Knit.

In a test run, the R code (including the simulation and the 1,000-shuffle permutation test) took about 20 seconds, and building the PDF adds a little more time.

## Main Results

- **NHANES.** The sample canonical correlations are 0.417, 0.212, and 0.021. Bartlett's tests find the first two pairs significant, and a permutation test agrees for the first pair. The first pair links larger body size with lower HDL cholesterol and somewhat higher blood pressure. The second pair links a short, heavy-for-height build with a higher pulse and higher total cholesterol. Both relationships are modest, with the first pair sharing only about 17% of its variance.
- **Weights and loadings.** BMI is almost a linear function of height and weight, so the canonical weights are unstable. The loadings are stable, so each pair is interpreted through its loadings.
- **Simulation.** CCA pools many weak correlations into one stronger canonical correlation. Small samples overstate the first canonical correlation, especially with many variables, and large samples make even weak relationships statistically significant.

## Paper Outline

1. **Introduction.** The question and the goals of the tutorial.
2. **Canonical Correlation Analysis Theory.** Notation, canonical variates and correlations, weights and loadings, a simple example, and the eigenvalue solution.
3. **Data.** NHANES, the analysis sample, and the eight variables.
4. **Methods.** Estimation from a sample, Bartlett's tests, the permutation test, the NHANES analysis, and the simulation design.
5. **NHANES Results.** Testing and interpreting the canonical correlations, and a comparison with all resampled rows.
6. **Simulation Results.** Pooling, upward bias, power, and Type I error.
7. **Discussion.** Strengths and limitations of CCA.
8. **Appendix.** Mathematical details, the direct eigenvalue computation for NHANES, the simulation formulas, and a scatterplot matrix.

## References

The main sources are Hotelling (1936), who introduced canonical correlation analysis, Johnson and Wichern (2007), *Applied Multivariate Statistical Analysis*, and the `NHANES` R package. The full list is in `references.bib`.
