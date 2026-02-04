---
layout: default
title: Wisconsin Inequality Analysis
---

<style>
/* Homepage background image */
.page-header {
  background-image: url('homepage.jpg') !important;
  background-size: cover !important;
  background-position: center 35% !important;
  background-repeat: no-repeat !important;
  min-height: 400px !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
}

/* Make homepage title visible */
.page-header h1,
.page-header .project-name {
  color: white !important;
  font-weight: bold !important;
  font-size: 3.5em !important;
  text-shadow: 3px 3px 10px rgba(0, 0, 0, 0.9), 
               0 0 30px rgba(0, 0, 0, 0.8) !important;
  background: rgba(0, 0, 0, 0.5) !important;
  padding: 30px 50px !important;
  border-radius: 15px !important;
  display: block !important;
  margin: 0 auto 20px auto !important;
  width: fit-content !important;
}

.page-header .project-tagline {
  color: white !important;
  font-weight: 600 !important;
  font-size: 1.3em !important;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.9),
               0 0 20px rgba(0, 0, 0, 0.7) !important;
  background: rgba(0, 0, 0, 0.4) !important;
  padding: 15px 40px !important;
  border-radius: 10px !important;
  display: block !important;
  margin: 0 auto !important;
  width: fit-content !important;
}

.page-header .btn {
  background: rgba(255, 255, 255, 0.95) !important;
  color: #333 !important;
  font-weight: bold !important;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4) !important;
  margin-top: 25px !important;
  padding: 12px 30px !important;
  font-size: 1.1em !important;
  transition: all 0.3s !important;
}

.page-header .btn:hover {
  background: white !important;
  transform: translateY(-2px) !important;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.5) !important;
}

/* Research Question Section */
.research-section {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 60px 40px;
  margin: 60px 0;
  border-radius: 15px;
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
}

.research-section h2 {
  font-size: 2.5em !important;
  margin-bottom: 30px !important;
  text-align: center;
  color: white !important;
  background: none !important;
  padding: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.research-section p {
  font-size: 1.2em !important;
  line-height: 1.8;
  text-align: center;
  max-width: 900px;
  margin: 0 auto;
  color: white !important;
}

/* Navigation Cards */
.nav-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin: 80px auto;
  max-width: 1200px;
}

.nav-card {
  background: white;
  padding: 40px 30px;
  border-radius: 15px;
  text-align: center;
  text-decoration: none;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: all 0.3s;
  border-top: 5px solid #0066cc;
}

.nav-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.2);
}

.nav-card-icon {
  font-size: 3.5em;
  margin-bottom: 20px;
  display: block;
}

.nav-card h3 {
  font-size: 1.5em !important;
  color: #0066cc !important;
  margin-bottom: 15px !important;
  font-weight: 700 !important;
  background: none !important;
  padding: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.nav-card p {
  font-size: 1em !important;
  color: #666 !important;
  line-height: 1.6;
}

.nav-card-rationale {
  border-top-color: #ff9800;
}

.nav-card-rationale h3 {
  color: #ff9800 !important;
}

.nav-card-methodology {
  border-top-color: #9c27b0;
}

.nav-card-methodology h3 {
  color: #9c27b0 !important;
}

.nav-card-findings {
  border-top-color: #4caf50;
}

.nav-card-findings h3 {
  color: #4caf50 !important;
}

/* Team Section */
.team-section {
  background: #f8f9fa;
  padding: 60px 40px;
  margin: 80px 0 40px 0;
  border-radius: 15px;
  text-align: center;
}

.team-section h2 {
  font-size: 2.5em !important;
  margin-bottom: 30px !important;
  color: #333 !important;
  background: none !important;
  padding: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.team-members {
  font-size: 1.3em !important;
  color: #555 !important;
  margin-top: 20px;
}

@media (max-width: 768px) {
  .nav-cards {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="research-section">
  <h2>Research Question</h2>
  <p><strong>Is urbanization associated with income inequality in Wisconsin counties?</strong></p>
  <p style="margin-top: 30px;">This analysis examines whether more densely populated (urban) counties exhibit higher levels of income inequality compared to rural counties, while controlling for economic structure (sectoral composition), median income levels, and some demographic and labour market condition factors.</p>
</div>

<div class="nav-cards">
  <a href="/group-project-ds105a-2025-codingcats/rationale.html" class="nav-card nav-card-rationale">
    <span class="nav-card-icon">📌</span>
    <h3>Why Wisconsin?</h3>
    <p>Discover our rationale for choosing Wisconsin as our study area and the economic diversity it offers</p>
  </a>
  
  <a href="/group-project-ds105a-2025-codingcats/methodology.html" class="nav-card nav-card-methodology">
    <span class="nav-card-icon">🔬</span>
    <h3>Methodology</h3>
    <p>Explore our data science workflow from data collection to analysis and visualization</p>
  </a>
  
  <a href="/group-project-ds105a-2025-codingcats/mainfindings.html" class="nav-card nav-card-findings">
    <span class="nav-card-icon">📊</span>
    <h3>Key Findings</h3>
    <p>View our regression results and discover what drives inequality in Wisconsin counties</p>
  </a>
</div>

<div class="team-section">
  <h2>Team: Coding Cats</h2>
  <div class="team-members">
    🙀 <strong>Saki Ikeda</strong> · 😼 <strong>Raquel Berry</strong> · 😹 <strong>Riccardo Crocetta</strong> 😺
  </div>
</div>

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
