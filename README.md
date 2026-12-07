# Did the Partisan Happiness Gap Change Around the COVID-19 Pandemic?

**Survey-weighted analysis of the General Social Survey (GSS), 2010–2024**
Ting-Yu Chang · Department of Statistics, University of Michigan

📄 **Report:** [`Final_Project.pdf`](Final_Project.pdf) (3-page report + appendix)

## Question

Republicans have historically reported higher happiness than Democrats in the
GSS. Did that gap widen or narrow during and after the COVID-19 pandemic?

## Approach

- **Data:** GSS cumulative cross-sectional file, eight survey years
  (2010–2018, 2021, 2022, 2024); 20,889 respondents after cleaning.
  The 2020 panel was excluded because it is not a cross-section.
- **Design:** accounted for the GSS complex survey design (strata, clusters,
  post-stratification weights) with the R `survey` package.
- **Model:** survey-weighted logistic regression of "very happy" on party ×
  year, adjusting for age, sex, race, education, marital status, region, and
  within-year income quartiles.
- **Inference:** adjusted Republican − Democrat gaps via average marginal
  effects (`marginaleffects`), joint Wald tests of party × year, and
  pre-pandemic / pandemic-era / later period comparisons.
- **Robustness:** alternative weight, income complete cases, a stricter party
  definition, missing-value categories for age and race, and an ordinal logit.

## Main findings

- The adjusted gap was about **5 percentage points before the pandemic**,
  **7 points in 2021–2022**, and **4.5 points in 2024**.
- The pandemic-era increase was **not statistically significant** in the
  primary comparison under any specification (p ≥ 0.27); it became significant
  only in a post hoc check that excludes 2012, an unusually large pre-pandemic
  outlier (16.6 points). The evidence for a pandemic-era widening is
  suggestive, not conclusive.
- The analysis cannot identify causal effects: the GSS interviews different
  people each year, and the pandemic overlaps with presidential transitions
  and a shift to web-based data collection.

## Skills demonstrated

R (`survey`, `marginaleffects`, `dplyr`, `ggplot2`) · complex survey design and
weighting · logistic and ordinal regression · marginal effects · hypothesis
testing and multiple-comparison awareness · Quarto · LaTeX · reproducible
workflow with Git

## Files

| File | Description |
|---|---|
| `Final_Project.pdf` | Final report |
| `report_final.tex` | LaTeX source of the report |
| `analysis.qmd` / `analysis.pdf` | Full analysis (cleaning, design, models, robustness) and its rendered output |
| `make_figures.R` | Creates the report figures from `results.rds` |
| `results.rds` | Saved model results |
| `fig1_gap.pdf`, `figA1_unadjusted.pdf`, `figA2_predicted.pdf`, `figA3_robustness.pdf` | Report figures |

## Reproduce

1. Download the **GSS 1972–2024 Cross-Sectional Cumulative Data (Release 3a)**,
   Stata format, from <https://gss.norc.org>, and place `gss7224_r3a.dta` in
   `data/` (not included because of its size).
2. Install the packages: `haven`, `dplyr`, `tidyr`, `ggplot2`, `survey`,
   `marginaleffects`, `knitr`, `forcats`, `scales`.
3. Render `analysis.qmd`, then run `source("make_figures.R")`.
4. Compile `report_final.tex` with pdflatex (the four figure PDFs must be in the
   same folder).

## Notes

Claude (Anthropic) assisted with coding, debugging, and drafting; all code,
output, and reported numbers were reviewed and verified by the author.
