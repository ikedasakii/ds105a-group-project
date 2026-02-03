---
layout: default
title: Main findings
---

<style>
/* Section styling for clear visual separation */
.findings-section {
  background: #f8f9fa;
  padding: 40px;
  margin: 40px 0;
  border-radius: 10px;
  border-left: 5px solid #0066cc;
}

.regression-section {
  background: #fff9e6;
  padding: 40px;
  margin: 40px 0;
  border-radius: 10px;
  border-left: 5px solid #f39c12;
}

.visualization-section {
  background: #e8f4f8;
  padding: 40px;
  margin: 40px 0;
  border-radius: 10px;
  border-left: 5px solid #6BB8B7;
}

.section-divider {
  border: none;
  height: 3px;
  background: linear-gradient(to right, #0066cc, transparent);
  margin: 50px 0;
}

.section-header {
  font-size: 1.8em;
  color: #2c3e50;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 3px solid #0066cc;
}
</style>

# Our key findings:

<div class="findings-section">
<div class="slider-container">
  <div class="slider-content">
    <div class="slide active">
      <h2> 1: No practically significant association between population density and Gini coefficient</h2>
      <p>Population density is statistically significant (β = 8.87e-06, p = 0.002) but practically negligible—moving from a typical rural to urban county increases the Gini coefficient by only 0.001 (0.2% of the mean).</p>
      <p>This "urbanization effect" accounts for just 1.1% of Wisconsin's total Gini range, with substantial noise in the relationship as shown in Visualization 1 below.</p>
    </div>
    
    <div class="slide">
      <h2> 2: Professional services employment strongly associated with inequality</h2>
      <p>Professional services employment is the strongest predictor in our model (β = 0.0011, p < 0.001). A 1 percentage point increase in professional services employment is associated with a 0.0011 increase in Gini coefficient, representing 1.22% of Wisconsin's total Gini range.</p>
      <p>A 10 percentage point difference accounts for 12.2% of the total range, with visually less noise than the population density relationship.</p>
    </div>
    
    <div class="slide">
      <h2> 3: Retail employment shows modest positive association with inequality</h2>
      <p>Retail trade employment is positively associated with inequality at the 5% significance level (β = 0.0003, p = 0.021), though this effect is roughly one-quarter the magnitude of professional services (β = 0.0011) and not practically significant.</p>
      <p>A 1 percentage point increase in retail employment share represents only 0.33% of Wisconsin's total Gini range, suggesting retail employment is not a primary driver of county-level inequality patterns.</p>
    </div>
    
    <div class="slide">
      <h2> 4: Other regressors show no robust statistically significant effect</h2>
      <p>Several variables including median income, unemployment rate, manufacturing, and agriculture showed no robust significant effects on inequality when using heteroscedasticity-corrected standard errors.</p>
      <p>These null results help rule out alternative explanations and focus attention on professional services employment as the primary predictor. Importantly, our cross-sectional observational design establishes associations rather than causal effects—establishing causality would require panel data or instrumental variables beyond the scope of this analysis.</p>
    </div>
  </div>
  
  <div class="slider-arrows">
    <button class="slider-arrow prev" onclick="changeSlide(-1)">‹</button>
    <button class="slider-arrow next" onclick="changeSlide(1)">›</button>
  </div>
  
  <div class="slider-nav">
    <button class="slider-dot active" onclick="goToSlide(0)"></button>
    <button class="slider-dot" onclick="goToSlide(1)"></button>
    <button class="slider-dot" onclick="goToSlide(2)"></button>
    <button class="slider-dot" onclick="goToSlide(3)"></button>
  </div>
</div>

[*Read full analysis here*](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/blob/main/PLAN%20B%3A%20NB03-Data-Analysis-and-Visualisation%20Final.ipynb)
</div>

<hr class="section-divider">

<div class="regression-section">
<h2 class="section-header">📊 Regression Analysis</h2>

## OLS regression output heteroskedastic-robust standard errors (HC1) 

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

**Notes**: 
- Standard errors are heteroscedasticity-robust (HC1) using White's method
- Large condition number indicates multicollinearity, primarily from median_income (VIF = 47.30)
- z-statistics reported (not t-statistics) due to robust standard error estimation
</div>

<hr class="section-divider">

<div class="visualization-section">
<h2 class="section-header">🗺️ Visualization 1: Geographic & Regression Analysis</h2>

![Visualisation 1](wisconsin_density_gini_sidebyside.png)
</div>

<hr class="section-divider">

<div class="visualization-section">
<h2 class="section-header">📈 Visualization 2: Comparative Analysis</h2>

![Visualisation 3](main_findings_publication.png)
</div>

<script>
let currentSlide = 0;
const slides = document.querySelectorAll('.slide');
const dots = document.querySelectorAll('.slider-dot');

function showSlide(n) {
  slides.forEach(slide => slide.classList.remove('active'));
  dots.forEach(dot => dot.classList.remove('active'));
  
  if (n >= slides.length) currentSlide = 0;
  if (n < 0) currentSlide = slides.length - 1;
  
  slides[currentSlide].classList.add('active');
  dots[currentSlide].classList.add('active');
}

function changeSlide(direction) {
  currentSlide += direction;
  showSlide(currentSlide);
}

function goToSlide(n) {
  currentSlide = n;
  showSlide(currentSlide);
}
</script>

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
