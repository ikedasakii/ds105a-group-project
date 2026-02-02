---
layout: default
title: Rationale
---

 <style>
   .page-header {
     background-image: url('/group-project-ds105a-2025-codingcats/manufacturing.jpg') !important;
     background-size: cover !important;
     background-position: center !important;
     background-repeat: no-repeat !important;
   }
   </style>

# Why Wisconsin?

<div class="slider-container">
  <div class="slider-content">
    <div class="slide active">
      <h2>1. Economic Diversity and Long-term Trends</h2>
      <p>Wisconsin's economy has a great variety of activities belonging to several of the main economic sectors of the United States of America, including manufacturing, agriculture, retail, construction (University of Wisconsin Extension, 2019). The state supports multiple economic clusters including advanced manufacturing, food and beverage processing, and forest products (University of Wisconsin Extension, 2019).</p>
      <p>Recent economic impact studies confirm that Wisconsin agriculture contributed $116.3 billion (14.3% of state GDP) in 2022, amongst the top 8 US states by largest contribution (Deller, 2024). This economic diversity provides meaningful variation in business structure across counties to control for when examining the inequality-urbanization relationship.</p>
      <p>Another important reason is our interest for Wisconsin as one of the key "rust belt" states which underwent a drastic economic transformation from the 1980s onwards (Alder et al., 2018). After a push to liberalize trade, the state lost a substantial portion of its manufacturing base to international competitive pressures whilst inequality steadily increased since then, not dissimilar to the rest of the USA (Thiede et al., 2020).</p>
    </div>
    
    <div class="slide">
      <h2>2. Geographic Variation</h2>
      <p>Wisconsin encompasses 72 counties ranging from dense urban centers such as Milwaukee and Madison to rural agricultural regions, providing natural variation in population density and economic structure necessary for cross-sectional analysis.</p>
      <p>Previous research has demonstrated that county-level analysis effectively captures regional economic disparities and their relationship to inequality (Park & Shin, 2024). Additionally, whilst population density across countries or US states is moderately reliable proxy for urbanization, when it is analysed at the county level, its accuracy as a measure of urbanization strengthens substantially (Thiede et al., 2020).</p>
    </div>
    
    <div class="slide">
      <h2>3. Data Availability</h2>
      <p>All 72 Wisconsin counties have complete data coverage across Census Bureau APIs (ACS, GEOINFO, CBP). Having complete county coverage is key for our regression analysis because, even though we are not confident in giving causal interpretations, it still allows our approximate linear relationship to discuss the whole state, and not have a key county missing, for example.</p>
    </div>
    
    <div class="slide">
      <h2>4. Policy Relevance</h2>
      <p>With 72 observations for each of the counties, Wisconsin provides sufficient statistical power for multivariate regression analysis while remaining computationally feasible. County-level analysis has been established as an appropriate scale for examining regional income inequality patterns, having strong data reliability whilst also balancing the level of geographic "specificity" (Sommeiller & Price, 2018, Thiede et al., 2020).</p>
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
