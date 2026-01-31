---
layout: default
title: Methodology
---

# Methodology

<style>
.flowchart-container {
  max-width: 1000px;
  margin: 50px auto;
  padding: 40px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

.flowchart-box {
  background: white;
  padding: 25px;
  margin: 20px auto;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  cursor: pointer;
  transition: all 0.3s;
  position: relative;
  max-width: 700px;
}

.flowchart-box:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
}

.flowchart-box.expanded {
  background: #f8f9fa;
}

.box-start {
  background: #4facfe;
  color: white;
  text-align: center;
  font-size: 1.3em;
  font-weight: bold;
}

.box-collection {
  background: #e3f2fd;
  border-left: 5px solid #2196F3;
}

.box-transform {
  background: #e8f5e9;
  border-left: 5px solid #4CAF50;
}

.box-analysis {
  background: #fff3e0;
  border-left: 5px solid #FF9800;
}

.box-end {
  background: #9c27b0;
  color: white;
  text-align: center;
  font-size: 1.3em;
  font-weight: bold;
}

.box-title {
  font-size: 1.4em;
  font-weight: bold;
  margin-bottom: 10px;
  color: #333;
}

.box-content {
  display: none;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 2px solid #ddd;
  line-height: 1.6;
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

.arrow {
  text-align: center;
  font-size: 2.5em;
  color: white;
  margin: 10px 0;
}

.backup-box {
  background: #ffebee;
  border: 3px dashed #f44336;
  padding: 20px;
  margin: 20px auto;
  max-width: 600px;
  border-radius: 10px;
  position: relative;
  left: -150px;
}

.decision-box {
  background: #fff9c4;
  border: 3px solid #FFC107;
  padding: 20px;
  margin: 20px auto;
  max-width: 300px;
  border-radius: 15px;
  text-align: center;
  transform: rotate(-2deg);
}

.click-hint {
  text-align: center;
  color: white;
  font-style: italic;
  margin-top: 20px;
  opacity: 0.8;
}

ul {
  margin: 10px 0;
  padding-left: 20px;
}

li {
  margin: 8px 0;
}
</style>

# Methodology

<div class="flowchart-container">
  <div class="flowchart-box box-start">
    🚀 Start: Wisconsin Inequality Project
  </div>

  <div class="arrow">↓</div>

  <div class="backup-box">
    <strong>⚠️ Original Plan Failed</strong><br>
    Plan A: EU Parliamentary Elections API<br>
    → API insufficient → Pivoted to Plan B
  </div>

  <div class="arrow">↓</div>

  <div class="flowchart-box box-collection" onclick="toggleBox(this)">
    <div class="box-title">📊 NB01: Data Collection</div>
    <div class="box-subtitle">Click to expand →</div>
    <div class="box-content">
      <strong>Data Sources:</strong>
      <ul>
        <li><strong>US Census Bureau API:</strong> American Community Survey (ACS) 5-Year Estimates</li>
        <li><strong>Geographic API:</strong> County boundaries and land area data</li>
        <li><strong>Business Patterns API:</strong> Employment and sector data</li>
      </ul>
      <strong>Variables Collected:</strong>
      <ul>
        <li>Demographics: Gini coefficient, median income, education, unemployment</li>
        <li>Geography: County shapefiles, land area for 72 Wisconsin counties</li>
        <li>Economic: Business counts, employees per business, manufacturing share</li>
      </ul>
      <strong>Output:</strong> Raw JSON files stored for transformation
    </div>
  </div>

  <div class="arrow">↓</div>

  <div class="flowchart-box box-transform" onclick="toggleBox(this)">
    <div class="box-title">🔧 NB02: Data Transformation</div>
    <div class="box-subtitle">Click to expand →</div>
    <div class="box-content">
      <strong>Process:</strong>
      <ul>
        <li><strong>Data Cleaning:</strong> Processed ACS demographic variables, converted land area measurements, aggregated business data</li>
        <li><strong>Database Design:</strong> Created normalized SQLite database with PRIMARY KEY and FOREIGN KEY constraints</li>
        <li><strong>Quality Assurance:</strong> Comprehensive verification queries to validate data integrity</li>
      </ul>
      <strong>Key Challenges:</strong>
      <ul>
        <li>Missing data for small counties → Implemented null-handling protocols</li>
        <li>Inconsistent FIPS codes → Created standardized mapping table</li>
      </ul>
      <strong>Output:</strong> Clean SQLite database ready for analysis
    </div>
  </div>

  <div class="arrow">↓</div>

  <div class="flowchart-box box-analysis" onclick="toggleBox(this)">
    <div class="box-title">📈 NB03: Analysis</div>
    <div class="box-subtitle">Click to expand →</div>
    <div class="box-content">
      <strong>Method:</strong> OLS Regression Analysis<br>
      <strong>Equation:</strong> Gini = β₀ + β₁(pop_density) + β₂(median_income) + β₃(unemployment) + β₄(education) + β₅(manufacturing) + ε
      
      <strong>Key Findings:</strong>
      <ul>
        <li>❌ <strong>No significant association</strong> between population density and Gini coefficient (p > 0.05)</li>
        <li>✅ <strong>Strong association</strong> between professional services employment and inequality (p < 0.01)</li>
      </ul>
      
      <strong>Visualizations:</strong>
      <ul>
        <li>Heatmaps: Geographic distribution of population density</li>
        <li>Scatter plots: Correlation between urbanization and inequality</li>
        <li>Choropleth maps: Income inequality patterns by county</li>
      </ul>
    </div>
  </div>

  <div class="arrow">↓</div>

  <div class="flowchart-box box-end">
    ✨ Results & Documentation
  </div>

  <div class="click-hint">💡 Click on any box to see details</div>
</div>

<script>
function toggleBox(element) {
  const content = element.querySelector('.box-content');
  const isExpanded = content.classList.contains('show');
  
  // Close all boxes
  document.querySelectorAll('.box-content').forEach(box => {
    box.classList.remove('show');
  });
  document.querySelectorAll('.flowchart-box').forEach(box => {
    box.classList.remove('expanded');
  });
  
  // Open clicked box if it wasn't already open
  if (!isExpanded) {
    content.classList.add('show');
    element.classList.add('expanded');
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
