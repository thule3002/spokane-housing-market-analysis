# Research Notes — Spokane Housing Market Analysis (ECON 355)

**Original project:** Fall 2025, Gonzaga University — Regression Analysis (ECON 355).  
**Author:** Anna Le  
**Data source:** NHGIS census-tract data for Spokane County, Washington (2019–2023, as indicated in the original presentation).

> This is a documented summary of the original academic analysis, not a recovered R script.

## Research question

Does the association between per capita income, population, housing age / new-home share, and median housing value differ between all Spokane County census tracts and census tracts containing homes built since 2010?

## Variables

- Dependent variable: log of median housing value (dollars).
- Per capita income: natural log of income in 2023 inflation-adjusted dollars.
- Population: total residents in the census tract.
- New-home share: homes built in 2010–2019 **plus** homes built in 2020 or later, divided by total housing units.

## Sample

The original CSV contains 130 rows. Two rows have zero median housing value and are excluded from log regressions, leaving **128** census tracts. **119** of these have a positive new-home share.

The original presentation describes the second sample as *new houses built after 2010*. Technically, the dataset is **census tract–level**: the subset means tracts with at least some newer homes, not individual new-home transactions.

## Original model specifications

1. All eligible census tracts:

   ln(median housing value) = β₀ + β₁(new-home share) + β₂ ln(per capita income) + β₃(population) + ε

2. Tracts with at least one home built 2010 or later:

   ln(median housing value) = α₀ + α₁ ln(per capita income) + α₂(population) + ε

## Original reported results (rounded)

| Measure | All tracts | Tracts with newer homes |
| --- | ---: | ---: |
| Observations | 128 | 119 |
| New-home share | 0.654*** (0.161) | — |
| ln(per capita income) | 0.725*** (0.059) | 0.775*** (0.061) |
| Population | 0.00001 (0.00001) | 0.00003** (0.00001) |
| Adjusted R² | 0.6349 | 0.5784 |
| F statistic | 74.62*** | 81.94*** |

Standard errors in parentheses. *** p < 0.01; ** p < 0.05; * p < 0.1.

### Findings

- Per capita income shows a **positive association** with median housing value in both models, with approximate income elasticities of 0.725 and 0.775.
- Higher shares of recently built homes are associated with higher median values in the all-tract model.
- Population is not statistically significant in the full sample, but has a small positive estimated coefficient in the newer-home subset.
- Adjusted R² is approximately 0.635 in the full sample and 0.578 in the subset.

### Important interpretation notes

These are **observational correlations, not causal effects**. The housing-value variable is census-tract **median value**, not an individual home sale price. The data alone do not identify new construction as causing a price increase; income, neighborhood amenities, and local composition may confound the relationships.

### Materials recovered

- Original raw data: [spokane_nhgis_tracts.csv](data/spokane_nhgis_tracts.csv)
- Original written regression report: [Google Drive document](https://docs.google.com/document/d/1I-hH_N9HxyDB_dLKyzXG8BLry7Kwh47ZyPmXHAI8xFc/edit)
- Original PDF report and slide deck were supplied for reference, but their PDF binaries are not included in this repository.
- Original R script is unavailable. The charts in the repository were newly generated from the recovered CSV and are labeled as such.

## Chart information

[Housing scatter](assets/housing-scatter.svg) plots each eligible tract's income against its median housing value. The overlaid straight line is a **simple descriptive bivariate fit**, not the OLS multivariate regression from the academic report.

[Model summary](assets/model-results.svg) visualizes statistics reported in the original academic report.
