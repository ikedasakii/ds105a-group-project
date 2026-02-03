---
layout: default
title: Main findings
---

# Population density heatmap across Wisconsin counties

![Wisconsin County Population Density Heatmap](wisconsin_choropleth_with_numbers.png)

## OLS Regression Results with Robust Standard Errors (HC1)

**Method**: OLS with heteroscedasticity-robust standard errors (HC1) | **n** = 72 Wisconsin counties | **Date**: 02 Feb 2026

**Model Fit**: R² = 0.429 | Adj. R² = 0.313 | F-statistic = 12.01 (p < 0.001) | Log-Likelihood = 198.98 | AIC = -372.0 | BIC = -342.4

---

| Variable | Coefficient (β) | Robust Std Error | z-statistic | p-value | [0.025 | 0.975] | Significance |
|----------|----------------:|-----------------:|------------:|--------:|-------:|-------:|:------------:|
| **Intercept** | **0.4100** | 0.023 | 17.92 | **< 0.001** | 0.365 | 0.455 | *** |
| Population Density | 8.64×10⁻⁶ | 2.79×10⁻⁶ | 3.10 | 0.002 | 3.17×10⁻⁶ | 1.41×10⁻⁵ | ** |
| Median Income | -6.17×10⁻⁷ | 3.55×10⁻⁷ | -1.74 | 0.083 | -1.31×10⁻⁶ | 7.97×10⁻⁸ | |
| Unemployment Rate | 0.0033 | 0.002 | 1.58 | 0.114 | -0.001 | 0.007 | |
| Agriculture Employment (%) | 0.0003 | 0.001 | 0.54 | 0.587 | -0.001 | 0.002 | |
| Construction Employment (%) | 0.0002 | 0.000 | 0.80 | 0.423 | -0.000 | 0.001 | |
| Manufacturing Employment (%) | -4.56×10⁻⁵ | 5.86×10⁻⁵ | -0.78 | 0.436 | -0.000 | 6.93×10⁻⁵ | |
| Retail Employment (%) | 0.0003 | 0.000 | 2.31 | 0.021 | 4.57×10⁻⁵ | 0.001 | * |
| Finance Employment (%) | 9.55×10⁻⁵ | 0.000 | 0.62 | 0.537 | -0.000 | 0.000 | |
| **Professional Services (%)** | **0.0011** | 0.000 | 3.77 | **< 0.001** | 0.001 | 0.002 | *** |
| Healthcare Employment (%) | -5.26×10⁻⁶ | 0.000 | -0.05 | 0.963 | -0.000 | 0.000 | |
| Accommodation/Food Services (%) | 5.30×10⁻⁵ | 0.000 | 0.48 | 0.629 | -0.000 | 0.000 | |
| Avg Employees per Business | 0.0004 | 0.001 | 0.69 | 0.490 | -0.001 | 0.001 | |

*Significance levels: * p < 0.05, ** p < 0.01, *** p < 0.001*

---

### Model Diagnostics

| Statistic | Value | Interpretation |
|-----------|------:|----------------|
| **Omnibus** | 10.54 (p = 0.005) | Residuals show non-normality |
| **Durbin-Watson** | 1.781 | No serious autocorrelation |
| **Jarque-Bera** | 10.48 (p = 0.005) | Residuals non-normal (slight positive skew) |
| **Skewness** | 0.840 | Mild positive skew |
| **Kurtosis** | 3.819 | Near normal |
| **Condition Number** | 9.02×10⁵ | Strong multicollinearity warning |

---

**Notes**: 
- Standard errors are heteroscedasticity-robust (HC1) using White's method
- Large condition number indicates multicollinearity, primarily from median_income (VIF = 47.30)
- z-statistics reported (not t-statistics) due to robust standard error estimation

<div class="sticky-nav">
  <table>
    <tr>
      <td><a href="/group-project-ds105a-2025-codingcats/">Home</a></td>
      <td><a href="/group-project-ds105a-2025-codingcats/rationale.html">Rationale</a></td>
      <td><a href="/group-project-ds105a-2025-codingcats/methodology.html">Methodology</a></td>
      <td><a href="/group-project-ds105a-2025-codingcats/mainfindings.html">Main findings</a></td>
      <td><a href="/group-project-ds105a-2025-codingcats/aboutus.html">About Us</a></td>
      <td><a href="/group-project-ds105a-2025-codingcats/references.html">References</a></td>
    </tr>
  </table>
</div>
