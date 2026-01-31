---
layout: default
title: Methodology
---

<style>
.flowchart-container {
  max-width: 1100px;
  margin: 50px auto;
  padding: 40px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
  position: relative;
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
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  cursor: pointer;
  transition: all 0.3s;
  min-width: 200px;
  text-align: center;
}

.flowchart-box:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.3);
}

.box-start {
  background: #e8eaf6;
  border: 3px solid #673ab7;
}

.box-failed {
  background: #ffebee;
  border: 3px dashed #f44336;
  position: relative;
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
}

.box-collect {
  background: #e3f2fd;
  border-left: 5px solid #2196F3;
}

.box-store {
  background: #e8f5e9;
  border-left: 5px solid #4CAF50;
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
  color: white;
  margin: 10px 0;
}

.arrow-right {
  font-size: 2.5em;
  color: white;
}

.feedback-arrow {
  position: absolute;
  color: rgba(255,255,255,0.6);
  font-size: 1.2em;
}

.click-hint {
  text-align: center;
  color: white;
  font-style: italic;
  margin-top: 30px;
  opacity: 0.9;
  font-size: 1.1em;
}

ul {
  margin: 10px 0;
  padding-left: 20px;
}

li {
  margin: 8px 0;
}
</style>

# Methodology: Our Data Science Workflow

<div class="flowchart-container">
  
  <!-- START ROW -->
  <div class="flow-row">
    <div class="flowchart-box box-start">
      <div class="box-title">🎯 Research Question</div>
      <div class="box-subtitle">Question-driven start</div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- ORIGINAL PLAN FAILED -->
  <div class="flow-row">
    <div class="flowchart-box box-failed" onclick="toggleBox(this)">
      <div class="box-title">Plan A: EU Elections</div>
      <div class="box-subtitle">Click to expand →</div>
      <div class="box-content">
        <strong>Original Research Question:</strong><br>
        Analyze European Parliamentary election results (2019-2024)
        <br><br>
        <strong>Why it failed:</strong><br>
        ❌ IFES API insufficient data coverage<br>
        ❌ Missing historical election results<br>
        ❌ Limited country availability
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- PIVOT TO BACKUP -->
  <div class="flow-row">
    <div class="flowchart-box box-pivot">
      <div class="box-title">🔄 PIVOT TO PLAN B</div>
      <div class="box-subtitle">Wisconsin Inequality Analysis</div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- COLLECT DATA -->
  <div class="flow-row">
    <div class="flowchart-box box-collect" onclick="toggleBox(this)">
      <div class="box-title">📊 COLLECT (NB01)</div>
      <div class="box-subtitle">US Census Bureau APIs</div>
      <div class="box-content">
        <strong>Data Sources:</strong>
        <ul>
          <li>American Community Survey (ACS) 5-Year Estimates</li>
          <li>Geographic Boundaries API (county shapefiles)</li>
          <li>County Business Patterns API</li>
        </ul>
        <strong>Variables:</strong> Gini coefficient, median income, education, unemployment, land area, business counts, employment by sector
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- STORE FILES -->
  <div class="flow-row">
    <div class="flowchart-box box-store" onclick="toggleBox(this)">
      <div class="box-title">💾 STORE</div>
      <div class="box-subtitle">Raw data saved</div>
      <div class="box-content">
        <strong>Format:</strong> JSON files<br>
        <strong>Output:</strong> Raw API responses saved for reproducibility and transformation
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- PREPARE TABLES -->
  <div class="flow-row">
    <div class="flowchart-box box-prepare" onclick="toggleBox(this)">
      <div class="box-title">🔧 PREPARE (NB02)</div>
      <div class="box-subtitle">Transform & clean</div>
      <div class="box-content">
        <strong>Process:</strong>
        <ul>
          <li>Clean demographic variables (Gini, income, education, unemployment)</li>
          <li>Convert geographic measurements (land area)</li>
          <li>Aggregate business data (employees per business, manufacturing %)</li>
          <li>Create normalized SQLite database with PRIMARY/FOREIGN keys</li>
        </ul>
        <strong>Challenges:</strong> Missing data for small counties, inconsistent FIPS codes
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- EXPLORE & ANALYZE -->
  <div class="flow-row">
    <div class="flowchart-box box-explore" onclick="toggleBox(this)">
      <div class="box-title">📈 EXPLORE & ANALYZE (NB03)</div>
      <div class="box-subtitle">OLS Regression + Visualizations</div>
      <div class="box-content">
        <strong>Method:</strong> Ordinary Least Squares (OLS) Regression<br>
        <strong>Model:</strong> Gini = β₀ + β₁(pop_density) + β₂(median_income) + β₃(unemployment) + β₄(education) + β₅(manufacturing) + ε
        <br><br>
        <strong>Findings:</strong>
        <ul>
          <li>❌ No significant association: population density ↔ inequality (p > 0.05)</li>
          <li>✅ Strong association: professional services ↔ inequality (p < 0.01)</li>
        </ul>
        <strong>Visualizations:</strong> Heatmaps, scatter plots, choropleth maps
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- COMMUNICATE -->
  <div class="flow-row">
    <div class="flowchart-box box-communicate">
      <div class="box-title">📢 COMMUNICATE</div>
      <div class="box-subtitle">Document & present findings</div>
    </div>
  </div>

  <div class="click-hint">💡 Click on colored boxes to see details</div>
</div>

<script>
function toggleBox(element) {
  const content = element.querySelector('.box-content');
  
  if (!content) return; // Skip boxes without expandable content
  
  const isExpanded = content.classList.contains('show');
  
  // Close all boxes
  document.querySelectorAll('.box-content').forEach(box => {
    box.classList.remove('show');
  });
  
  // Open clicked box if it wasn't already open
  if (!isExpanded) {
    content.classList.add('show');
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
