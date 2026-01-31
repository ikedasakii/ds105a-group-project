---
layout: default
title: About us
---

# About us

[Home](index.html) | [Rationale](rationale.html) | [Methodology](methodology.html) | [Findings](findings.html) | [About Us](aboutus.html) | [References](references.html)


<style>
.team-container {
  display: flex;
  justify-content: center;
  gap: 50px;
  flex-wrap: wrap;
  margin: 60px 0;
}

.flip-card {
  background-color: transparent;
  width: 300px;
  height: 400px;
  perspective: 1000px;
  cursor: pointer;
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
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.flip-card-back {
  background: white;
  transform: rotateY(180deg);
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
  width: 250px;
  height: 250px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid #667eea;
  margin-bottom: 20px;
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
  color: #667eea;
  margin-top: 10px;
}

.back-info {
  font-size: 14px;
  color: #666;
  margin-top: 10px;
  line-height: 1.6;
}
</style>

# Meet the Coding Cats 🐱

<div class="team-container">
  <!-- Saki -->
  <div class="flip-card" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">🐱</div>
        <div class="member-name">Saki Ikeda</div>
        <div class="member-role">Contribution: NB01</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Saki-profile.jpg" alt="Saki Ikeda" class="member-photo">
        <div class="back-name">Saki Ikeda</div>
        <div class="back-info">Contribution: NB01<br>Final-year BSc Economics student at LSE<br>President of LSE Japan Society</div>
      </div>
    </div>
  </div>

  <!-- Raquel -->
  <div class="flip-card" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">🐱</div>
        <div class="member-name">Raquel Berry</div>
        <div class="member-role">Contribution: NB02</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Raquel-profile.jpg" alt="Raquel Berry" class="member-photo">
        <div class="back-name">Raquel Berry</div>
        <div class="back-info">Contribution: NB02</div>
      </div>
    </div>
  </div>

  <!-- Riccardo -->
  <div class="flip-card" onclick="this.classList.toggle('flipped')">
    <div class="flip-card-inner">
      <div class="flip-card-front">
        <div class="cat-avatar">🐱</div>
        <div class="member-name">Riccardo Crocetta</div>
        <div class="member-role">Contribution: NB03</div>
        <div class="click-hint">Click to reveal!</div>
      </div>
      <div class="flip-card-back">
        <img src="Ric-profile.jpg" alt="Riccardo Crocetta" class="member-photo">
        <div class="back-name">Riccardo Crocetta</div>
        <div class="back-info">Contribution: NB03</div>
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

| [Home](index.md) | [Rationale](rationale.md) | [Methodology](methodology.md) | [Main findings](mainfindings.md) | [About Us](aboutus.md) | [References](references.md) |
