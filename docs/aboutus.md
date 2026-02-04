---
layout: default
title: Who we are?
---

<style>
/* Page header background */
.page-header {
  background-image: url('aboutus.jpg') !important;
  background-size: cover !important;
  background-position: center !important;
  background-repeat: no-repeat !important;
}

/* Make about us title visible */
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

.team-container {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin: 60px 20px;
  max-width: 1400px;
  margin-left: auto;
  margin-right: auto;
}

.flip-card {
  background-color: transparent;
  width: 300px;
  height: 400px;
  perspective: 1000px;
  cursor: pointer;
  flex-shrink: 0;
}

.flip-card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  text-align: center;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.flip-card.flipped .flip-card-inner {
  transform: rotateY(180deg);
}

.flip-card-front, .flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 20px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.flip-card-front {
  color: white;
}

/* Different gradient colors for each person - SOFTER VERSION */
.card-saki .flip-card-front {
  background: linear-gradient(135deg, #7986cb 0%, #9575cd 100%);
}

.card-raquel .flip-card-front {
  background: linear-gradient(135deg, #e57373 0%, #f06292 100%);
}

.card-riccardo .flip-card-front {
  background: linear-gradient(135deg, #64b5f6 0%, #4fc3f7 100%);
}

.flip-card-back {
  background: white;
  transform: rotateY(180deg);
  overflow: hidden;
}

.cat-avatar {
  font-size: 120px;
  margin-bottom: 20px;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.member-name {
  font-size: 28px;
  font-weight: bold;
  margin-top: 20px;
}

.member-role {
  font-size: 16px;
  opacity: 0.9;
  margin-top: 10px;
}

.member-photo {
  width: 220px !important;
  height: 220px !important;
  min-width: 220px !important;
  min-height: 220px !important;
  max-width: 220px !important;
  max-height: 220px !important;
  border-radius: 50% !important;
  object-fit: cover !important;
  object-position: center !important;
  display: block !important;
  flex-shrink: 0 !important;
}

.card-saki .member-photo {
  border: 5px solid #7986cb;
}

.card-raquel .member-photo {
  border: 5px solid #e57373;
}

.card-riccardo .member-photo {
  border: 5px solid #64b5f6;
}

.click-hint {
  font-size: 14px;
  opacity: 0.7;
  margin-top: 10px;
  font-style: italic;
}

.back-name {
  font-size: 24px;
  font-weight: bold;
  color: #7986cb;
  margin-top: 10px;
}

.card-raquel .back-name {
  color: #e57373;
}

.card-riccardo .back-name {
  color: #64b5f6;
}

.back-info {
  font-size: 14px;
  color: #666;
  margin-top: 10px;
  line-height: 1.6;
  text-align: center;
}

h1 {
  text-align: center !important;
}
</style>

<div class="team-container">
  <!-- Saki -->
  <div class="flip-card card-saki" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">😺</div>
        <div class="member-name">Saki Ikeda</div>
        <div class="member-role">Contribution: NB01</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Saki-profile.jpg" alt="Saki Ikeda" class="member-photo">
        <div class="back-name">Saki Ikeda</div>
        <div class="back-info">Contribution: NB01<br>US Census API Data Collection and Website Creation</div>
      </div>
    </div>
  </div>

  <!-- Raquel -->
  <div class="flip-card card-raquel" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">😻</div>
        <div class="member-name">Raquel Berry</div>
        <div class="member-role">Contribution: NB02</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Raquel-profile.jpg" alt="Raquel Berry" class="member-photo">
        <div class="back-name">Raquel Berry</div>
        <div class="back-info">Contribution: NB02<br>Data Processing, Visualisations, and README</div>
      </div>
    </div>
  </div>

  <!-- Riccardo -->
  <div class="flip-card card-riccardo" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">😸</div>
        <div class="member-name">Riccardo Crocetta</div>
        <div class="member-role">Contribution: NB03</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Ric-profile.jpg" alt="Riccardo Crocetta" class="member-photo">
        <div class="back-name">Riccardo Crocetta</div>
        <div class="back-info">Contribution: NB03<br>Explanatory Data Analysis and Visualisations</div>
      </div>
    </div>
  </div>
</div>

<script>
// Optional: Add keyboard navigation
document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') {
    document.querySelectorAll('.flip-card.flipped').forEach(card => {
      card.classList.remove('flipped');
    });
  }
});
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
</document_content></document>
</documents>

this is my aboutus.md. fully updated code with aboutus.jpg added
