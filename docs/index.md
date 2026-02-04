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
  flex-direction: column !important;
  align-items: center !important;
  justify-content: center !important;
}

/* Make homepage title visible - stacked vertically */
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
  text-align: center !important;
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
  text-align: center !important;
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

/* Research Question Section - smaller and static color */
.research-section {
  background: #8ba3c7;
  color: white;
  padding: 50px 40px;
  margin: 50px auto;
  max-width: 1000px;
  border-radius: 15px;
  box-shadow: 0 6px 20px rgba(139, 163, 199, 0.3);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.research-section h2 {
  font-size: 2em !important;
  margin-bottom: 25px !important;
  text-align: center;
  color: white !important;
  background: none !important;
  padding: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

.research-section p {
  font-size: 1.15em !important;
  line-height: 1.7;
  text-align: center;
  max-width: 850px;
  margin: 0 auto;
  color: white !important;
}

.research-section p:first-of-type {
  font-size: 1.4em !important;
  font-weight: 600;
  margin-bottom: 30px !important;
}

/* Navigation Cards - back to original size with longer descriptions */
.nav-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin: 70px auto;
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
  border-top-color: #d4a574;
}

.nav-card-rationale h3 {
  color: #d4a574 !important;
}

.nav-card-methodology {
  border-top-color: #8ba3c7;
}

.nav-card-methodology h3 {
  color: #8ba3c7 !important;
}

.nav-card-findings {
  border-top-color: #6b9b7f;
}

.nav-card-findings h3 {
  color: #6b9b7f !important;
}

.nav-card-about {
  border-top-color: #c7a08b;
}

.nav-card-about h3 {
  color: #c7a08b !important;
}

.nav-card-references {
  border-top-color: #7a8b99;
}

.nav-card-references h3 {
  color: #7a8b99 !important;
}

/* Team Section - static color */
.team-section {
  background: #e8f0e8;
  padding: 50px 40px;
  margin: 70px 0 40px 0;
  border-radius: 15px;
  text-align: center;
}

.team-section h2 {
  font-size: 2.3em !important;
  margin-bottom: 25px !important;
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

@media (max-width: 1024px) {
  .nav-cards {
    grid-template-columns: repeat(2, 1fr);
  }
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

<div class="nav-cards" style="grid-template-columns: repeat(2, 1fr); max-width: 820px;">
  <a href="/group-project-ds105a-2025-codingcats/aboutus.html" class="nav-card nav-card-about">
    <span class="nav-card-icon">👥</span>
    <h3>About Us</h3>
    <p>Meet the Coding Cats team behind this project</p>
  </a>
  
  <a href="/group-project-ds105a-2025-codingcats/references.html" class="nav-card nav-card-references">
    <span class="nav-card-icon">📚</span>
    <h3>References</h3>
    <p>Academic sources and research literature cited</p>
  </a>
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
