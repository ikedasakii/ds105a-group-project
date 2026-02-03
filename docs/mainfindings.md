---
layout: default
title: Main findings
---

# Main findings

## Main Findings: Regression Results

### Model Performance

Using OLS regression with heteroscedasticity-robust standard errors (HC1), we analyze the determinants of income inequality across Wisconsin's 72 counties. Our model achieves an **Adjusted R² = 0.313**, explaining 31.3% of the variation in Gini coefficients. The overall model is highly significant (F-statistic = 12.01, p < 0.001).

---

### Key Finding 1: Professional Services Employment Strongly Predicts Inequality

**Professional services employment is the strongest and most statistically significant predictor** in our model (β = 0.0011, p < 0.001***). 

- A **1 percentage point increase** in professional services employment share is associated with a **0.0011 increase** in the Gini coefficient
- Relative to Wisconsin's county-level Gini range of 0.09, this represents **1.22% of the total range**
- A **10 percentage point difference** in professional services employment is associated with a 0.011 change in Gini, amounting to **12.2% of Wisconsin's total inequality range**

This finding supports economic theory suggesting that high-wage professional sectors concentrate income at the top of the distribution (Glaeser & Resseger, 2010).

---

### Key Finding 2: Population Density Shows Statistical but Not Practical Significance

Population density emerges as statistically significant (β = 8.64×10⁻⁶, p = 0.002**), but the **practical magnitude is negligible**.

- Comparing typical rural (25th percentile: 28.6 people/sq mi) to urban counties (75th percentile: 139.5 people/sq mi):
  - Density difference: 110.9 people per square mile
  - Associated Gini increase: **0.001** (0.0096 to be precise)
  - This represents only **0.2% increase in inequality** relative to Wisconsin's mean Gini of 0.423
  - This accounts for only **1.1% of Wisconsin's total county-level Gini range** (0.09)

**Interpretation**: After controlling for sectoral composition, the direct effect of urbanization on inequality is statistically detectable but economically trivial. This suggests that **urbanization affects inequality primarily through the types of jobs that cluster in cities**, not through urban density itself.

---

### Key Finding 3: Retail Employment Also Increases Inequality

Retail employment shows a significant positive association with inequality (β = 0.0003, p = 0.021*), consistent with the presence of lower-wage service sector jobs (Autor & Dorn, 2013).

---

### Full Regression Results

| Variable | Coefficient (β) | Std Error | p-value | 95% Confidence Interval |
|----------|---------------:|----------:|--------:|------------------------|
| **Intercept** | **0.4100** | 0.023 | **< 0.001***  | [0.365, 0.455] |
| **Professional Services (%)** | **0.0011** | 0.000 | **< 0.001*** | [0.001, 0.002] |
| **Population Density** | **8.64×10⁻⁶** | 2.79×10⁻⁶ | **0.002** | [3.17×10⁻⁶, 1.41×10⁻⁵] |
| **Retail Employment (%)** | **0.0003** | 0.000 | **0.021*** | [4.57×10⁻⁵, 0.001] |
| Median Income | -6.17×10⁻⁷ | 3.55×10⁻⁷ | 0.083 | [-1.31×10⁻⁶, 7.97×10⁻⁸] |
| Unemployment Rate | 0.0033 | 0.002 | 0.114 | [-0.001, 0.007] |
| Agriculture Employment (%) | 0.0003 | 0.001 | 0.587 | [-0.001, 0.002] |
| Construction Employment (%) | 0.0002 | 0.000 | 0.423 | [-0.000, 0.001] |
| Manufacturing Employment (%) | -4.56×10⁻⁵ | 5.86×10⁻⁵ | 0.436 | [-0.000, 6.93×10⁻⁵] |
| Finance Employment (%) | 9.55×10⁻⁵ | 0.000 | 0.537 | [-0.000, 0.000] |
| Healthcare Employment (%) | -5.26×10⁻⁶ | 0.000 | 0.963 | [-0.000, 0.000] |
| Accommodation/Food Services (%) | 5.30×10⁻⁵ | 0.000 | 0.629 | [-0.000, 0.000] |
| Avg Employees per Business | 0.0004 | 0.001 | 0.490 | [-0.001, 0.001] |

*Significance levels: * p < 0.05, ** p < 0.01, *** p < 0.001*

---

### Robustness: Standard vs Robust Standard Errors

We verify our findings using heteroscedasticity-robust standard errors (HC1). Three variables maintain statistical significance, confirming results are **not artifacts of heteroscedasticity**:

| Variable | p-value (Standard SE) | p-value (HC1 Robust) | Status |
|----------|---------------------:|--------------------:|--------|
| Professional Services | 0.002 | **< 0.001** | ✅ **Robust** (strengthens) |
| Population Density | 0.098 | **0.002** | ✅ **Robust** (gains significance) |
| Retail Employment | 0.029 | **0.021** | ✅ **Robust** |
| Median Income | 0.037 | 0.083 | ⚠️ **Fragile** (loses significance) |

The fact that population density **gains significance** with robust standard errors and professional services becomes **even more significant** provides strong evidence these relationships are real, not statistical artifacts.

---

### Interpretation Summary

Our multivariate analysis reveals that **sectoral composition, particularly professional services employment, is the primary driver of income inequality** across Wisconsin counties. After controlling for industrial composition and economic characteristics:

1. **Professional services employment** shows both statistical and practical significance—a 10 percentage point increase explains 12.2% of Wisconsin's inequality range

2. **Population density** (urbanization), while statistically significant, has minimal practical impact—the rural-to-urban density difference accounts for only 1.1% of inequality variation

3. **Retail employment** also contributes to inequality, consistent with service sector polarization theory

These findings support the theoretical mechanism that urbanization affects inequality **primarily through the types of jobs that concentrate in cities** rather than through urban density itself. The negligible direct effect of population density after controlling for sectoral composition suggests that economic structure, not geography per se, drives inequality patterns.

---

### Technical Notes

- **Method**: OLS regression with HC1 heteroscedasticity-robust standard errors
- **Sample**: 72 Wisconsin counties (2021-2022 data)
- **Model diagnostics**: 
  - Durbin-Watson = 1.781 (no serious autocorrelation)
  - Residual skewness = 0.840 (slight positive skew, acceptable)
  - Condition number = 9.02×10⁵ (moderate multicollinearity, primarily from median_income VIF = 47.30)
- **Multicollinearity**: Accepted trade-off between precision and bias; key variables maintained despite VIF concerns given theoretical importance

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
