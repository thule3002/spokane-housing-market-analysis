<div align="center">

![Spokane Housing Market Analysis](assets/header.svg)

### A little research project about homes, communities, and the numbers behind them ✨

![R](https://img.shields.io/badge/R%20Programming-DDEDF5?style=for-the-badge&logo=r&logoColor=32536B)
![Econometrics](https://img.shields.io/badge/Econometrics-E4F1DF?style=for-the-badge)
![OLS](https://img.shields.io/badge/OLS%20Regression-F7E6D5?style=for-the-badge)
![NHGIS](https://img.shields.io/badge/NHGIS%20Data-EAE2F5?style=for-the-badge)

**Gonzaga University · Fall 2025**

[📊 See charts](#-a-peek-at-the-data) · [📑 Research notes](RESEARCH_NOTES.md) · [📝 Regression report (PDF)](Spokane-Housing-Regression-Report.pdf) · [📂 Explore dataset](data/spokane_nhgis_tracts.csv)

</div>

---

## 🌿 A little about the project

Why do some neighborhoods have much higher housing prices than others?

I explored this question using **Spokane County census-tract data** from NHGIS, combining economic indicators and housing characteristics to understand how **income, newer housing, and population** relate to local property values.

This project was originally completed in **R** for my econometrics course. I recovered the original data, written regression results, and presentation after losing the R script, and organized the project here as an **analytics case study**.

## ✨ Project at a glance

| 🏘️ Census tracts analyzed | 🧮 OLS models | 📅 Study period |
| :---: | :---: | :---: |
| **128** | **2** | **2019–2023** |

**Research question:** How do income, population, and the share of homes built since 2010 relate to housing values in Spokane County?

## 📊 A peek at the data

<div align="center">

![New chart based on the recovered NHGIS data: income versus median housing value](assets/housing-scatter.svg)

*Newly generated chart using the recovered dataset. The line shows a descriptive two-variable trend, not the multivariate model.*

</div>

## 📈 The regression results

<div align="center">

![Comparison of income elasticities and adjusted R-squared across the two academic models](assets/model-results.svg)

*Visual summary of the original 2025 regression results.*

</div>

| Predictor | All tracts | Tracts with newer homes |
| --- | ---: | ---: |
| Share of newer homes | **0.654*** | — |
| ln(per capita income) | **0.725*** | **0.775*** |
| Population | 0.00001 | 0.00003** |
| Adjusted R² | 0.6349 | 0.5784 |
| Observations | 128 | 119 |

<sub>*** p &lt; 0.01; ** p &lt; 0.05. Values are from my original ECON 355 report.</sub>

### 💡 What I found

- 💵 **Income matters:** neighborhoods with higher per capita incomes tend to have higher median housing values.
- 🏠 **New-home share matters:** in the full sample, tracts with a greater proportion of homes built since 2010 tend to have higher housing values.
- 👥 **Population is more nuanced:** the coefficient is small, and it reaches statistical significance only in the second model.

These are relationships in **observational census-tract data**, not proof that one variable causes another.

## 🧩 How I approached it

| Stage | What I did |
| --- | --- |
| 📥 Data collection | Used NHGIS data for Spokane County census tracts |
| 🧹 Preparation | Prepared housing, income, population, and newer-home-share variables |
| 📐 Modeling | Estimated two log-linear OLS specifications in R |
| 🔎 Interpretation | Compared coefficients and model fit across samples |
| 🎨 Communication | Presented findings and implications for housing affordability |

The **full sample contains 128 tracts** after excluding two records with zero median housing value. The **second model contains 119 tracts with at least one housing unit built in 2010 or later**—it is not an individual home-sale dataset.

## 📁 Explore the materials

| File | What's inside |
| --- | --- |
| [📂 Original census-tract dataset](data/spokane_nhgis_tracts.csv) | Original 130-row NHGIS CSV, with 50 columns |
| [📑 Research notes](RESEARCH_NOTES.md) | Original model specifications, results, and important limitations |
| [🖼️ Housing-price visualization](assets/housing-scatter.svg) | Chart newly generated from the recovered data |
| [📊 Model comparison graphic](assets/model-results.svg) | Visualization of original regression results |
| [📝 2025 regression report (PDF)](Spokane-Housing-Regression-Report.pdf) | Original academic write-up with the full regression table |

> **Code availability:** The original R script was not retained, so I have not included or presented a replacement as the original. The dataset, model specifications, and reported statistical results are documented for review.

## 🌱 What I learned

This project helped me connect **econometrics, data analysis, and a real community issue**. Beyond running regression models, I learned how important it is to ask the right question, interpret coefficients carefully, and turn technical findings into a clear story.

---

<div align="center">

**Made with curiosity, data, and a little Spokane pride. 🏡💚**

[Personal Finance Health Checker](https://github.com/thule3002/personal-finance-health-checker) · [Enigma 2.0 Portfolio](https://github.com/thule3002/enigma-portfolio-optimization) · [Costco WACC](https://github.com/thule3002/costco-wacc-analysis) · [Coffee Shop Customer Analysis](https://github.com/thule3002/coffee-shop-customer-analysis) · [Charles Book Club](https://github.com/thule3002/charles-book-club-classification) · [Back to my GitHub](https://github.com/thule3002)

</div>
