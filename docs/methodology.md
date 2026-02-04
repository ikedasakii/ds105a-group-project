---
layout: default
title: Methodology
---

<style>
/* Page header background */
.page-header {
  background-image: url('methodology.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-repeat: no-repeat !important;
}

/* Make methodology title visible with purple background */
.page-header h1,
.page-header .project-name {
  color: white !important;
  font-weight: bold !important;
  text-shadow: 2px 2px 6px rgba(0, 0, 0, 0.7) !important;
  background: rgba(102, 126, 234, 0.85) !important;
  padding: 20px 40px !important;
  border-radius: 10px !important;
  display: block !important;
  margin: 0 auto 20px auto !important;
  width: fit-content !important;
}

.page-header .project-tagline {
  color: white !important;
  font-weight: 600 !important;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7) !important;
  background: rgba(102, 126, 234, 0.7) !important;
  padding: 10px 30px !important;
  border-radius: 8px !important;
  display: block !important;
  margin: 0 auto !important;
  width: fit-content !important;
}

/* Flowchart styles */
.flowchart-container {
  max-width: 1100px;
  margin: 50px auto;
  padding: 40px;
  background: white;
  border-radius: 20px;
  box-shadow: none;
  position: relative;
}

/* Methodology header banner - matches the accordion style */
.methodology-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 25px 40px;
  text-align: center;
  font-size: 1.8em;
  font-weight: bold;
  border-radius: 10px;
  margin: 40px auto 50px auto;
  max-width: 1100px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.methodology-header::before {
  content: "📊 ";
  margin-right: 10px;
}

.flow-row {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 30px;
  margin: 20px 0;
}

.flowchart-box {
  background: white;
  padding: 20px 30px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  cursor: pointer;
  transition: all 0.3s;
  min-width: 200px;
  text-align: center;
}

.flowchart-box:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.box-start {
  background: #e8eaf6;
  border: 3px solid #673ab7;
}

.box-failed {
  background: #ffebee;
  border: 3px dashed #f44336;
  position: relative;
  flex: 1;
  max-width: 400px;
}

.box-failed::after {
  content: "❌ FAILED";
  position: absolute;
  top: -15px;
  right: -15px;
  background: #f44336;
  color: white;
  padding: 5px 10px;
  border-radius: 20px;
  font-size: 0.7em;
  font-weight: bold;
}

.box-pivot {
  background: #fff3e0;
  border: 3px solid #ff9800;
  font-weight: bold;
  flex: 1;
  max-width: 400px;
}

.box-collect {
  background: #e3f2fd;
  border-left: 5px solid #2196F3;
}

.box-prepare {
  background: #f3e5f5;
  border-left: 5px solid #9c27b0;
}

.box-explore {
  background: #fff3e0;
  border-left: 5px solid #ff9800;
}

.box-communicate {
  background: #e0f2f1;
  border-left: 5px solid #009688;
}

.box-title {
  font-size: 1.2em;
  font-weight: bold;
  margin-bottom: 8px;
  color: #333;
}

.box-subtitle {
  font-size: 0.85em;
  color: #666;
  font-style: italic;
}

.box-content {
  display: none;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 2px solid #ddd;
  line-height: 1.6;
  text-align: left;
  font-size: 0.9em;
}

.box-content.show {
  display: block;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.arrow-down {
  text-align: center;
  font-size: 2.5em;
  color: #333333;
  margin: 10px 0;
}

.arrow-right {
  font-size: 2.5em;
  color: #333333;
}

.click-hint {
  text-align: center;
  color: #666666;
  font-style: italic;
  margin-top: 30px;
  opacity: 0.8;
  font-size: 1.1em;
}

/* Accordion styles */
.accordion-section {
  max-width: 1000px;
  margin: 50px auto;
}

.accordion-item {
  background: white;
  margin: 15px 0;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  overflow: hidden;
}

.accordion-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px 30px;
  cursor: pointer;
  font-size: 1.3em;
  font-weight: bold;
  transition: all 0.3s;
}

.accordion-header:hover {
  background: linear-gradient(135deg, #764ba2 0%, #667eea 100%);
}

.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
  padding: 0 30px;
  background: #f8f9fa;
}

.accordion-content.active {
  max-height: 2000px;
  padding: 30px;
}

.accordion-content h3 {
  margin-top: 20px;
  color: #667eea;
}

.accordion-content ul,
.accordion-content ol {
  line-height: 1.8;
  margin: 10px 0;
  padding-left: 20px;
}

.accordion-content li {
  margin: 8px 0;
}

.accordion-content strong {
  color: #333;
}

.accordion-content p {
  margin: 15px 0;
  line-height: 1.7;
}
</style>

<div class="methodology-header">
  Our Data Science Workflow
</div>

<div class="flowchart-container">

  <!-- START -->
  <div class="flow-row">
    <div class="flowchart-box box-start">
      <div class="box-title">Curiosity-driven start</div>
      <div class="box-subtitle">Using our Econometrics background</div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- FAILED PLAN AND PIVOT - SIDE BY SIDE -->
  <div class="flow-row">
    <div class="flowchart-box box-failed" onclick="toggleBox(this)">
      <div class="box-title">Plan A: EU Elections🇪🇺</div>
      <div class="box-subtitle">Click to expand →</div>
      <div class="box-content">
        <strong>Original Research Question:</strong><br>
        Analyse European Parliamentary election results (2019-2024)
        <br><br>
        <strong>Why it failed:</strong><br>
        API request returned 404 error, couldn't access data😿
      </div>
    </div>

    <div class="arrow-right">→</div>

    <div class="flowchart-box box-pivot" onclick="toggleBox(this)">
      <div class="box-title">🙀 PIVOT TO PLAN B</div>
      <div class="box-subtitle">Wisconsin Inequality Analysis</div>
      <div class="box-content">
        <strong>New Research Question:</strong><br>
        "Is urbanization associated with income inequality in Wisconsin counties?"
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- COLLECT & STORE COMBINED -->
  <div class="flow-row">
    <div class="flowchart-box box-collect" onclick="toggleBox(this)">
      <div class="box-title">COLLECT & STORE (NB01)</div>
      <div class="box-subtitle">US Census Bureau APIs🇺🇸</div>
      <div class="box-content">
        <strong>Data Sources:</strong>
        <ul>
          <li>American Community Survey (ACS) 5-Year Estimates</li>
          <li>Geographic Boundaries API</li>
          <li>County Business Patterns API</li>
        </ul>
        <strong>Output:</strong> Raw JSON files saved to repository
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- PREPARE TABLES -->
  <div class="flow-row">
    <div class="flowchart-box box-prepare" onclick="toggleBox(this)">
      <div class="box-title">PREPARE (NB02)</div>
      <div class="box-subtitle">Transform & clean data</div>
      <div class="box-content">
        <strong>Process:</strong>
        <ul>
          <li>Clean demographic variables (Gini, income, education, unemployment)</li>
          <li>Process geographic data (land area conversions)</li>
          <li>Aggregate business data (employees per business, manufacturing share)</li>
          <li>Create normalised SQLite database with PRIMARY/FOREIGN key constraints</li>
          <li>Comprehensive verification queries for data integrity</li>
        </ul>
        <strong>Output:</strong> Clean SQLite database ready for analysis
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- EXPLORE & ANALYSE -->
  <div class="flow-row">
    <div class="flowchart-box box-explore" onclick="toggleBox(this)">
      <div class="box-title">EXPLORE & ANALYSE (NB03)</div>
      <div class="box-subtitle">Statistical analysis + visualisations</div>
      <div class="box-content">
        <strong>Method:</strong> Ordinary Least Squares (OLS) Regression<br><br>
        <strong>Model:</strong><br>
        <code style="display: block; background: #f5f5f5; padding: 10px; border-radius: 5px; margin: 10px 0; font-size: 0.85em; overflow-x: auto;">
gini = β₀ + β₁(pop_density) + β₂(median_income) + β₃(unemployment_rate) +
       β₄(pct_agriculture) + β₅(pct_construction) + β₆(pct_manufacturing) +
       β₇(pct_retail) + β₈(pct_finance) + β₉(pct_professional) +
       β₁₀(pct_healthcare) + β₁₁(pct_accommodation) + β₁₂(avg_emp_per_business) + ε
        </code>
        <br>
        <strong>Main findings:</strong>
        <ul>
          <li>No practically significant association between population density and Gini coefficient</li>
          <li>✅ Stronger association between professional services employment and inequality (p < 0.001)</li>
        </ul>
        <strong>Visualisations:</strong> Heatmaps and scatter plots
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- COMMUNICATE -->
  <div class="flow-row">
    <div class="flowchart-box box-communicate">
      <div class="box-title">COMMUNICATE</div>
      <div class="box-subtitle">Document findings by creating our GitHub website</div>
    </div>
  </div>

  <div class="click-hint">😸Click on coloured boxes to see details😸</div>
</div>

<script>
function toggleBox(element) {
  const content = element.querySelector('.box-content');
  
  if (!content) return;
  
  const isExpanded = content.classList.contains('show');
  
  document.querySelectorAll('.box-content').forEach(box => {
    box.classList.remove('show');
  });
  
  if (!isExpanded) {
    content.classList.add('show');
  }
}
</script>

<div class="accordion-section">
  
  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      🎯 Scope
    </div>
    <div class="accordion-content">
      <p>We felt it was essential to be able to thoroughly explain any unique economic structures of the area analysed. Although we considered doing several US states, the whole of the USA is not only immense, but any two geographic/judicial/cultural/demographic areas can and often do have radically different economic structures.</p>
      
      <p>By focusing on Wisconsin exclusively, we hope to be able to provide greater insight with more confidence and ensure our group project has an appropriate scope (and given some of the group members have close family members or close friends who live in Wisconsin, it feels somewhat less unknown, for a place none of us have ever stepped foot in).</p>
    </div>
  </div>

  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      📊 Data Sources & Temporal Alignment
    </div>
    <div class="accordion-content">
      <p>This analysis combines three Census Bureau datasets collected in NB01 and processed in NB02:</p>
      
      <p><strong>American Community Survey (ACS) 5-Year Estimates (2018-2022):</strong> Provides county-level demographic and economic variables including the Gini coefficient, median income, education levels, and unemployment rates. The 5-year estimates represent averaged data from 2018-2022, offering more reliable estimates for small counties than 1-year data.</p>
      
      <p><strong>County Business Patterns (CBP) 2021:</strong> Provides establishment counts and employment by industry at the county level. This is the most recent CBP data available at the time of analysis.</p>
      
      <p><strong>Geographic Information (GEOINFO) 2023:</strong> Provides land area measurements, which are time-invariant for our purposes as Wisconsin county boundaries have not changed.</p>
      
      <p><strong>Temporal Alignment Note:</strong> The datasets span 2018-2022, but the ACS 2022 5-year estimates include 2021 data (overlapping with most recently measured CBP). We examine structural relationships across county characteristics as opposed to short-term fluctuations, and these measures tend to have gradual changes as opposed to year-to-year (Park & Shin, 2024). This approach follows standard practice in regional economic analysis where exact-year matches across all Census datasets are often unavailable and is legitimate for our cross-sectional analysis (Park & Shin, 2024).</p>
    </div>
  </div>

  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      🎯 Variable Selection & Theoretical Framework
    </div>
    <div class="accordion-content">
      <h3>Dependent Variable: Gini Index (Income Inequality)</h3>
      
      <p>We use the Gini coefficient as our measure of income inequality, given it uses the information from all the income distribution (Cowell & Flachaire, 2015). The Gini is calculated by the Census Bureau using household income data from the American Community Survey (ACS), which surveys a representative sample of households in each county. Unlike simpler inequality measures that only compare two points in the distribution (such as the ratio of high earners to low earners), the Gini incorporates information from across the entire income distribution (Cowell & Flachaire, 2015).</p>
      
      <p>Poverty rates only measure the bottom of the distribution at a certain poverty threshold, and median income, obviously, is not a measure of in-county inequality at the individual level but can only be a measure of county-level cross-county inequality. The Gini coefficient ranges from 0 (perfect equality, where all households have identical income) to 1 (maximum inequality, where one household has all income) (Cowell & Flachaire, 2015). In practice, Wisconsin counties in our dataset range from 0.39 to 0.48.</p>
      
      <h3>Independent Variable: Population Density (Urbanization)</h3>
      
      <p>Our research question examines whether urbanization (measured by pop_density = population per square mile at county level) is associated with income inequality. The "Urban Wage Premium" theory suggests employers in professional services, technology, or financial sectors concentrate in cities, offering higher-paying jobs (Glaeser & Resseger, 2010). This attracts high-skilled workers, concentrating human capital and income. Lower-wage jobs then follow, brought by economic activities catering to higher earners (retail, entertainment), amplifying wage inequality in urban settings (Glaeser & Resseger, 2010).</p>
      
      <h3>Control Variables:</h3>
      
      <ol>
        <li><strong>median_income:</strong> Controls for overall economic prosperity. Wealthier areas may have different inequality patterns independent of urbanization.</li>
        
        <li><strong>unemployment_rate:</strong> Labour market tightness affects wage distribution and economic security.</li>
        
        <li><strong>Average employees per business:</strong> Indirect measure of market centralization (Azar & Steinbaum, 2020).</li>
        
        <li><strong>Sector employment shares (9 sectors):</strong> Controls for industrial composition including agriculture, construction, manufacturing, retail, finance, professional services, healthcare, and accommodation/food services. This tests whether urbanization explains inequality aside from sectoral composition alone.</li>
      </ol>
      
      <h3>Note on OLS Methodology:</h3>
      
      <p>OLS provides linear parameter estimates using population-level data given we have all 72 Wisconsin counties. The underlying data has been randomly sampled by the US Census Bureau. To read more about the underlying assumptions, check our NB03, where we have carried out diagnostic checks to ensure errors are approximately normally distributed. Most importantly, we cannot claim exogeneity, so we cannot establish causality, but only associations between our variables.</p>
    </div>
  </div>
  
  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      🔍 Cross-Sectional Study Design
    </div>
    <div class="accordion-content">
      <h3>This is a cross-sectional observational study:</h3>
      <ul>
        <li><strong>Single time point:</strong> We observe counties once, not over time, with the caveat that some data refers to a 5-year average between 2018-2023.</li>
        <li><strong>Between-unit variation:</strong> We compare different counties to each other</li>
        <li><strong>No temporal dynamics:</strong> We do not account for changes in inequality over time.</li>
      </ul>
      
      <h3>Strengths of Cross-Sectional Data:</h3>
      <p>We have all 72 Wisconsin counties included, with a fairly manageable data cleaning and collection process as it is not computationally intensive. With caveats about accuracy, precision, and the inability to confidently attribute causal interpretations to our results, our relationships are still fairly intuitive: we compare measured characteristics between counties.</p>
      
      <h3>Limitations of Cross-Sectional Design:</h3>
      <ul>
        <li>Our analysis reveals associations rather than causal relationships between urbanization and inequality</li>
        <li>Unobserved factors such as historical development, institutions, and culture may confound our results</li>
        <li>Findings are specific to Wisconsin in 2021-2022 and may not apply to other states or time periods</li>
      </ul>
    </div>
  </div>

</div>

<script>
function toggleAccordion(header) {
  const content = header.nextElementSibling;
  const isActive = content.classList.contains('active');
  
  document.querySelectorAll('.accordion-content').forEach(item => {
    item.classList.remove('active');
  });
  
  if (!isActive) {
    content.classList.add('active');
  }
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
