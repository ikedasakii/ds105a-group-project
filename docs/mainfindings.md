---
layout: default
title: Main Findings
---

<style>
/* Page header background */
.page-header {
  background-image: url('mainfindings.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-repeat: no-repeat !important;
}

/* Make main findings title visible */
.page-header h1,
.page-header .project-name {
  color: white !important;
  font-weight: bold !important;
  text-shadow: 3px 3px 8px rgba(0, 0, 0, 0.9), 
               0 0 20px rgba(0, 0, 0, 0.7) !important;
  background: rgba(0, 0, 0, 0.4) !important;
  padding: 20px 40px !important;
  border-radius: 10px !important;
  display: block !important;
  margin: 0 auto 20px auto !important;
  width: fit-content !important;
}

.page-header .project-tagline {
  color: white !important;
  font-weight: 600 !important;
  text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.8) !important;
  background: rgba(0, 0, 0, 0.3) !important;
  padding: 10px 30px !important;
  border-radius: 8px !important;
  display: block !important;
  margin: 0 auto !important;
  width: fit-content !important;
}

/* Add light blue background to regression table */
.main-content table {
  background: linear-gradient(135deg, #f0f7ff 0%, #e6f2ff 100%) !important;
  border-radius: 8px !important;
  padding: 15px !important;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1) !important;
}

.main-content table thead {
  background: rgba(0, 102, 204, 0.12) !important;
}

.main-content table tbody tr:nth-child(even) {
  background: rgba(255, 255, 255, 0.4) !important;
}

.main-content table tbody tr:hover {
  background: rgba(0, 102, 204, 0.08) !important;
}

/* Don't apply to sticky nav */
.sticky-nav table {
  background: white !important;
  padding: 0 !important;
  box-shadow: none !important;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.15); }
}

.comment-marker:hover .marker-icon {
  background: #004499 !important;
}
</style>

## Visualisation 1: Heatmaps comparing population density and Gini Coefficients 

![Visualisation 1](wisconsin_density_gini_sidebyside.png)


---- 

## Visualisation 2: OLS regression table heteroskedastic-robust standard errors (HC1) 

Using OLS regression with heteroscedasticity-robust standard errors (HC1), we obtain linear parameter estimates of the relationships between the Gini coefficient and the various regressors across Wisconsin's 72 counties. Our model has an R² = 0.429 but the adjusted R² = 0.313, i.e. after accounting for the fact that R² increases mathematically with the amount of regressors included, our model explains 31.3% of variation in Gini coefficients across Wisconsin counties.

Essentially, nearly a third of county-level inequality (Gini coefficient) variation can be explained by population density and sectoral composition (specifically pct_retail and pct_professional). We also control for median_income, unemployment_rate and average employees per business, but they do not appear statistically significant. The remaining variation reflects the countless unobserved or omitted factors such as, for example, historical development patterns of each Wisconsin county, local state politics and institutional development, migration dynamics and measurement error in inequality estimates (Alder et al., 2018).

OLS is a linear estimate, with population level data given we have all 72 counties. The underlying data has been randomly sampled, per the US census Bureau. To read more about the underlying assumptions, check our NB03, where we have carried out checks to ensure errors are approximately normally distributed. Most importantly, we cannot claim exogeneity, so we cannot establish causality, but only associations.

```
Our regression model:

gini = β₀ + β₁(pop_density) + β₂(median_income) + β₃(unemployment_rate) +
       β₄(pct_agriculture) + β₅(pct_construction) + β₆(pct_manufacturing) +
       β₇(pct_retail) + β₈(pct_finance) + β₉(pct_professional) +
       β₁₀(pct_healthcare) + β₁₁(pct_accommodation) + β₁₂(avg_emp_per_business) + ε
```

**Method**: OLS with heteroscedasticity-robust standard errors (HC1) | **n** = 72 Wisconsin counties | **Date**: 02 Feb 2026

**Model Fit**: R² = 0.429 | Adj. R² = 0.313 | F-statistic = 12.01 (p < 0.001) | Log-Likelihood = 198.98 | AIC = -372.0 | BIC = -342.4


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

*Significance levels: \* p < 0.05, \*\* p < 0.01, \*\*\* p < 0.001*

**Notes**: 
-  If the p-value is strictly smaller than 5% (0.05), we reject the null hypothesis that β = 0 for a given regressor. (Wooldridge, 2015.) 
- Standard errors are heteroscedasticity-robust (HC1) using White's method
- Large condition number indicates multicollinearity, primarily from median_income (VIF = 47.30)
- z-statistics reported (not t-statistics) due to robust standard error estimation


--------

## Visualisation 3: Scatter plots comparing urbanisation and professional services 

<div class="visualization-container" style="position: relative; display: inline-block; width: 100%;">
  <img src="main_findings_publication.png" alt="Visualization 3" style="width: 100%; height: auto;">
  
  <!-- Clickable comment marker with pulse animation -->
  <div class="comment-marker" style="position: absolute; top: 82%; left: 3%; cursor: pointer; z-index: 10; animation: pulse 2s infinite;">
    <span class="marker-icon" style="display: inline-block; width: 55px; height: 55px; background: #0066cc; color: white; border-radius: 50%; text-align: center; line-height: 55px; font-size: 30px; box-shadow: 0 0 20px rgba(0,102,204,0.6), 0 4px 15px rgba(0,0,0,0.3); border: 3px solid white; transition: all 0.3s;">ℹ️</span>
  </div>
  
  <!-- Comment bubble (hidden by default) -->
  <div class="comment-bubble" style="display: none; position: absolute; background: white; border: 2px solid #0066cc; border-radius: 10px; padding: 20px; max-width: 450px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); z-index: 100; bottom: 120px; left: 70px;">
    <div class="bubble-close" style="position: absolute; top: 5px; right: 10px; font-size: 28px; cursor: pointer; color: #666; font-weight: bold; line-height: 1;">×</div>
    <p style="margin: 0; font-size: 14px; line-height: 1.6;"><strong style="color: #0066cc; font-size: 16px;">Note on Variable Transformation:</strong><br><br>
    Population density exhibits substantial skew towards low values, with few highly dense counties. Applying a natural logarithm transformation was done for visualization purposes to reduce the influence of extreme outliers and improve the interpretability of scatterplots.<br><br>
    The transformation compresses the scale while preserving the rank order of observations and the direction of relationships. And note that in our regression we instead used the untransformed pop_density, not logs, so levels, as is correct, are used in the regression, ensuring the regression represents population density units vs log density units.</p>
  </div>
</div>

<script>
(function() {
  const marker = document.querySelector('.comment-marker');
  const bubble = document.querySelector('.comment-bubble');
  const closeBtn = document.querySelector('.bubble-close');
  
  if (marker && bubble && closeBtn) {
    marker.addEventListener('click', function(e) {
      e.stopPropagation();
      if (bubble.style.display === 'none' || bubble.style.display === '') {
        bubble.style.display = 'block';
        bubble.style.animation = 'fadeIn 0.3s';
      } else {
        bubble.style.display = 'none';
      }
    });
    
    closeBtn.addEventListener('click', function(e) {
      e.stopPropagation();
      bubble.style.display = 'none';
    });
    
    document.addEventListener('click', function(e) {
      if (!e.target.closest('.comment-marker') && !e.target.closest('.comment-bubble')) {
        bubble.style.display = 'none';
      }
    });
  }
})();
</script>


-----


## Our key findings:

<div class="slider-container">
  <div class="slider-content">
    <div class="slide active">
      <h3> 1: No Practically Significant Association between pop_density and Gini coefficient</h3>
      <p><strong>Population density emerges as a statistically significant predictor of income inequality at the 5% significance level (β = 8.87e-06, p = 0.002).</strong> Taking typical "rural" and "urban" counties as being the first and third quartiles:</p>
      <ul>
        <li><strong>Typical rural county</strong> (25th percentile density): 28.6 people per square mile</li>
        <li><strong>Typical urban county</strong> (75th percentile density): 139.5 people per square mile</li>
        <li><strong>Density difference</strong>: 110.9 people per square mile Moving from a rural to urban county is associated with a <strong>0.001 increase in the Gini coefficient</strong>, representing approximately a <strong>0.2% increase in inequality</strong> relative to the mean Gini of 0.423. Note that Wisconsin's county-level Gini range of 0.09 (from 0.39 to 0.48) so the "urbanization effect" accounts for 1.1% of the total Gini range.</li>
      </ul>
      <p>The scatter plot A in visualization 3 indicates that this relationship seems to be nearly insignificant in practical terms. At the very least there is substantial noise in the relationship. As explained in Section 1, the economic theory argues that Urbanization is associated with inequality mainly through the concentration of high-wage professional jobs, attraction of high-skilled workers and the development of low-wage service sectors to serve urban professionals (Glaeser et al., 2009). Therefore it is expected that, after controlling for the composition of employment for each main sector in each county, the relationship between population density and Gini coefficient is weak, with a 0.00000864 parameter coefficient.</p>
    </div>
    
    <div class="slide">
      <h3>2: Professional Services Employment Strongly Associated with Inequality</h3>
      <p><strong>Professional services employment is the strongest and most statistically significant predictor in our model at the 5% significance level (β = 0.0011, p < 0.001).</strong></p>
      <p>A 1 percentage point increase in professional services employment share is associated with a <strong>0.0011 increase in the Gini coefficient</strong>. Relative to Wisconsin's county-level Gini coefficient range of 0.09, the professional services coefficient of 0.0011 per percentage point is associated with a <strong>1.22%</strong> difference in total Gini range and a <strong>10 percentage point difference</strong> in professional services employment is associated with a 0.011 change in Gini, amounting to <strong>12.2%</strong> of the total Gini range. Clearly, the relationship has visually less noise as seen in scatter plot B in visualization 3, compared to the previous association discussed, plotted to its left.</p>
      <p><strong>For a Real-world comparison from the data</strong></p>
      <ul>
        <li><strong>Dane County</strong> (Madison): 18.4% professional services, Gini = 0.447</li>
        <li><strong>Shawano County</strong> (rural): 5.8% professional services, Gini = 0.405</li>
        <li><strong>Difference in professional services</strong>: 12.6 % points</li>
        <li><strong>Associated Gini difference</strong>: 12.6 × 0.0011 = 0.014, representing 15.6% of Wisconsin's total Gini range!</li>
      </ul>
    </div>
    
    <div class="slide">
      <h3> 3: Retail Employment Shows Modest Positive Association with Inequality</h3>
      <p><strong>Retail trade employment is positively associated with inequality at the 5% significance level (β = 0.0003, p = 0.021), though this effect is weaker than professional services and not practically significant.</strong> A 1 percentage point increase in retail employment share is associated with a <strong>0.0003 increase in Gini coefficient</strong>, representing approximately <strong>0.33% of Wisconsin's total Gini range</strong>.</p>
      <p><strong>Comparison to professional services:</strong> This effect is roughly <strong>one-quarter the magnitude</strong> of the professional services coefficient (β = 0.0011), and the statistical evidence is weaker (p = 0.021 vs p < 0.001). While retail employment shows a detectable positive association with inequality it is not practically significant.</p>
      <p><strong>Interpretation:</strong> Counties with higher retail employment shares exhibit modestly higher inequality levels. Retail sectors are characterized by compressed wage structures with predominantly low-wage frontline positions and a thin management layer (Autor & Dorn, 2013). The positive association between retail concentration and inequality is thus fairly consistent with our expectations, though perhaps we expected a practically significant relationship, aside from a positive, statistically significant one (Autor & Dorn, 2013). In other words, the relatively minimal coefficient suggests retail employment is not a primary explanatore of county-level inequality patterns in Wisconsin, much less than the % of professional "white-collar" sector jobs.</p>
    </div>
    
    <div class="slide">
      <h3>4: Other Regressors Show No Robust Statistically Significant Effect</h3>
      <p><strong>Several variables initially appeared significant at the 5% significance level but lost significance when using robust standard errors:</strong></p>
      <ul>
        <li><strong>Median income</strong> (p = 0.037 standard, p = 0.083 HC1): No robust effect after heteroscedasticity correction</li>
        <li><strong>Unemployment rate</strong> (p = 0.156 standard, p = 0.114 HC1): Not significant</li>
        <li><strong>Manufacturing, agriculture, and other sectors</strong>: Not significant predictors</li>
      </ul>
      <p><strong>Critical Note:</strong> Given ours is a cross-sectional observational study, our results merely show <strong>associations</strong>, not causal effects, and, consequently, we have not used causal language throughout. We cannot ultimately determine the <strong>driving causes</strong> behind inequality, but merely study its association with some potential candidates (i.e our regressors).</p>
      <p>Establishing causality would require "panel data" i.e. an addition of a time-series aspect to our data and/or instrumental variables, beyond the scope of this analysis.</p>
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

[*Read full analysis here*](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/blob/main/PLAN%20B%3A%20NB03-Data-Analysis-and-Visualisation%20Final.ipynb)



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
