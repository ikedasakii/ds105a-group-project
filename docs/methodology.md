---
layout: default
title: Our data Science Workflow
---

<style>

.flowchart-container {
  max-width: 1100px;
  margin: 50px auto;
  padding: 40px;
  background: white;
  border-radius: 20px;
  box-shadow: none;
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

ul {
  margin: 10px 0;
  padding-left: 20px;
}

li {
  margin: 8px 0;
}
</style>

  <!-- START -->
  <div class="flow-row">
    <div class="flowchart-box box-start">
      <div class="box-title">Curiosity-driven start</div>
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
        <strong>Method:</strong> Ordinary Least Squares (OLS) Regression<br>
        <strong>Model:</strong> Gini = β₀ + β₁(pop_density) + β₂(median_income) + β₃(unemployment) + β₄(education) + β₅(manufacturing) + ε
        <br><br>
        <strong>Main findings:</strong>
        <ul>
          <li>❌ No significant association between population density and Gini coefficient (p > 0.05)</li>
          <li>✅ Strong association between professional services employment and inequality (p < 0.01)</li>
        </ul>
        <strong>Visualisations:</strong> Heatmaps to show population density, scatter plots to show correlation
      </div>
    </div>
  </div>

  <div class="arrow-down">↓</div>

  <!-- COMMUNICATE -->
  <div class="flow-row">
    <div class="flowchart-box box-communicate">
      <div class="box-title">COMMUNICATE</div>
      <div class="box-subtitle">Document & present findings through GitHub website</div>
    </div>
  </div>

  <div class="click-hint">😼Click on coloured boxes to see details😼</div>
</div>

<script>
function toggleBox(element) {
  const content = element.querySelector('.box-content');
  
  if (!content) return;
  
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

<!-- ADD ACCORDION SECTION HERE -->
<style>
.accordion-section {
  max-width: 1000px;
  margin: 50px auto;
}
/* ... rest of accordion CSS ... */
</style>

<div class="accordion-section">
  
  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      📊 Data Sources & Temporal Alignment
    </div>
    <div class="accordion-content">
      <!-- content here -->
    </div>
  </div>

  <div class="accordion-item">
    <div class="accordion-header" onclick="toggleAccordion(this)">
      🎯 Variable Selection & Theoretical Framework
    </div>
    <div class="accordion-content">
      <!-- content here -->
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
