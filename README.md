# novaera-teaser<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>æ.</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&family=Montserrat:wght@200;300&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
–noir: #0A0A0A;
–blanc: #F5F5F5;
–rouge: #B91C1C;
}

html, body {
width: 100%;
height: 100%;
overflow: hidden;
background: var(–noir);
color: var(–blanc);
font-family: ‘Montserrat’, sans-serif;
cursor: none;
}

/* CURSEUR CUSTOM */
.cursor {
position: fixed;
width: 8px;
height: 8px;
background: var(–rouge);
border-radius: 50%;
pointer-events: none;
z-index: 9999;
transform: translate(-50%, -50%);
transition: transform 0.1s ease, width 0.3s ease, height 0.3s ease;
}

.cursor-ring {
position: fixed;
width: 36px;
height: 36px;
border: 1px solid rgba(185,28,28,0.4);
border-radius: 50%;
pointer-events: none;
z-index: 9998;
transform: translate(-50%, -50%);
transition: transform 0.15s ease, width 0.4s ease, height 0.4s ease, border-color 0.3s;
}

/* GRAIN */
body::before {
content: ‘’;
position: fixed;
inset: 0;
background-image: url(“data:image/svg+xml,%3Csvg viewBox=‘0 0 512 512’ xmlns=‘http://www.w3.org/2000/svg’%3E%3Cfilter id=‘n’%3E%3CfeTurbulence type=‘fractalNoise’ baseFrequency=‘0.75’ numOctaves=‘4’ stitchTiles=‘stitch’/%3E%3C/filter%3E%3Crect width=‘100%25’ height=‘100%25’ filter=‘url(%23n)’ opacity=‘0.05’/%3E%3C/svg%3E”);
pointer-events: none;
z-index: 100;
opacity: 0.5;
}

/* SCÈNES */
.scene {
position: fixed;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
opacity: 0;
transition: opacity 1.2s ease;
pointer-events: none;
}

.scene.active {
opacity: 1;
pointer-events: all;
}

/* ========================
SCÈNE 0 — LE POINT
======================== */
#scene0 {
background: var(–noir);
}

.dot-seul {
width: 10px;
height: 10px;
background: var(–rouge);
border-radius: 50%;
animation: breathe 3s ease-in-out infinite;
}

@keyframes breathe {
0%, 100% { transform: scale(1); opacity: 1; }
50% { transform: scale(1.6); opacity: 0.7; }
}

/* ========================
SCÈNE 1 — MAIN
======================== */
#scene1 {
background: var(–noir);
padding: 3rem;
text-align: center;
}

.main-logo {
position: relative;
display: inline-block;
margin-bottom: 4rem;
}

.ae-grand {
font-family: ‘Cormorant Garamond’, serif;
font-size: clamp(7rem, 18vw, 14rem);
font-weight: 300;
line-height: 1;
color: var(–blanc);
letter-spacing: -0.02em;
position: relative;
display: inline-block;
}

.point-rouge-logo {
display: inline-block;
width: clamp(0.8rem, 2vw, 1.4rem);
height: clamp(0.8rem, 2vw, 1.4rem);
background: var(–rouge);
border-radius: 50%;
vertical-align: super;
margin-left: 0.1em;
animation: pulse-logo 2s ease-in-out infinite;
position: relative;
top: clamp(1rem, 3vw, 2rem);
}

@keyframes pulse-logo {
0%, 100% { transform: scale(1); }
50% { transform: scale(1.3); }
}

.tagline-container {
position: relative;
height: 2.5rem;
overflow: hidden;
margin-bottom: 1rem;
}

.tagline {
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: clamp(1rem, 2.5vw, 1.5rem);
font-weight: 300;
color: rgba(245,245,245,0.9);
position: absolute;
width: 100%;
text-align: center;
transform: translateY(100%);
transition: transform 0.8s cubic-bezier(0.76, 0, 0.24, 1), opacity 0.8s ease;
opacity: 0;
}

.tagline.visible {
transform: translateY(0);
opacity: 1;
}

.tagline.exit {
transform: translateY(-100%);
opacity: 0;
}

/* COMPTE À REBOURS */
.countdown-wrap {
margin: 3rem 0 2rem;
}

.countdown-label {
font-size: 0.55rem;
letter-spacing: 0.6em;
font-weight: 200;
color: var(–rouge);
text-transform: uppercase;
margin-bottom: 1.5rem;
}

.countdown {
display: flex;
gap: clamp(1.5rem, 4vw, 4rem);
align-items: flex-end;
justify-content: center;
}

.countdown-unit {
display: flex;
flex-direction: column;
align-items: center;
gap: 0.5rem;
}

.countdown-num {
font-family: ‘Cormorant Garamond’, serif;
font-size: clamp(2.5rem, 6vw, 5rem);
font-weight: 300;
line-height: 1;
color: var(–blanc);
min-width: 2ch;
text-align: center;
transition: all 0.3s ease;
}

.countdown-sep {
font-family: ‘Cormorant Garamond’, serif;
font-size: clamp(2rem, 5vw, 4rem);
font-weight: 300;
color: var(–rouge);
padding-bottom: 0.3rem;
animation: blink 1s ease-in-out infinite;
}

@keyframes blink {
0%, 100% { opacity: 1; }
50% { opacity: 0.2; }
}

.countdown-label-unit {
font-size: 0.45rem;
letter-spacing: 0.4em;
font-weight: 200;
color: rgba(245,245,245,0.55);
text-transform: uppercase;
}

/* LIGNE ROUGE */
.ligne-rouge {
width: 0;
height: 1px;
background: var(–rouge);
margin: 0 auto 2rem;
animation: expand-line 2s ease 1.5s forwards;
}

@keyframes expand-line {
to { width: 80px; }
}

/* MOTS QUI CHANGENT */
.mot-mystere {
font-size: 0.6rem;
letter-spacing: 0.5em;
font-weight: 200;
color: rgba(245,245,245,0.6);
text-transform: uppercase;
margin-top: 2rem;
}

.mot-rouge {
color: var(–rouge);
font-weight: 300;
}

/* SCROLL HINT */
.scroll-hint {
position: fixed;
bottom: 3rem;
left: 50%;
transform: translateX(-50%);
display: flex;
flex-direction: column;
align-items: center;
gap: 0.8rem;
z-index: 50;
animation: fadeIn 1s ease 3s both;
}

.scroll-text {
font-size: 0.5rem;
letter-spacing: 0.5em;
font-weight: 200;
color: rgba(245,245,245,0.5);
width: 1px;
height: 40px;
background: linear-gradient(to bottom, rgba(185,28,28,0.6), transparent);
animation: scroll-anim 2s ease-in-out infinite;
}

@keyframes scroll-anim {
0%, 100% { transform: scaleY(1); opacity: 1; }
50% { transform: scaleY(0.5); opacity: 0.3; }
}

/* POINTS FLOTTANTS */
.floating-dot {
position: fixed;
width: 4px;
height: 4px;
background: var(–rouge);
border-radius: 50%;
pointer-events: none;
opacity: 0;
animation: float-dot linear infinite;
}

@keyframes float-dot {
0% { transform: translateY(0) scale(1); opacity: 0; }
10% { opacity: 0.6; }
90% { opacity: 0.2; }
100% { transform: translateY(-100vh) scale(0.3); opacity: 0; }
}

/* INSTAGRAM LINK */
.insta-link {
position: fixed;
bottom: 3rem;
right: 3rem;
font-size: 0.5rem;
letter-spacing: 0.4em;
font-weight: 200;
color: rgba(245,245,245,0.45);
text-transform: lowercase;
text-decoration: none;
transition: color 0.3s;
z-index: 50;
writing-mode: vertical-rl;
animation: fadeIn 1s ease 3s both;
}

.insta-link:hover { color: var(–rouge); }

/* ABIDJAN TAG */
.abidjan-tag {
position: fixed;
bottom: 3rem;
left: 3rem;
font-size: 0.5rem;
letter-spacing: 0.4em;
font-weight: 200;
color: rgba(245,245,245,0.4);
text-transform: uppercase;
z-index: 50;
writing-mode: vertical-rl;
transform: rotate(180deg);
animation: fadeIn 1s ease 3s both;
}

/* EASTER EGG — SURVOL */
.easter-egg {
position: fixed;
top: 2rem;
right: 3rem;
font-family: ‘Cormorant Garamond’, serif;
font-style: italic;
font-size: 0.8rem;
color: transparent;
transition: color 0.5s ease;
z-index: 50;
cursor: default;
}

.easter-egg:hover {
color: rgba(245,245,245,0.35);
}

@keyframes fadeIn {
from { opacity: 0; }
to { opacity: 1; }
}

/* MOBILE */
@media (max-width: 600px) {
.insta-link, .abidjan-tag { display: none; }
.scroll-hint { bottom: 2rem; }
}
</style>

</head>
<body>

<!-- CURSEUR -->

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- POINTS FLOTTANTS -->

<div id="floatingDots"></div>

<!-- EASTER EGG -->

<div class="easter-egg">tu cherches quelque chose ?</div>

<!-- ABIDJAN -->

<div class="abidjan-tag">Abidjan — 2026</div>

<!-- INSTAGRAM -->

<a href="https://instagram.com/novaera.officiel" target="_blank" class="insta-link">@novaera.officiel</a>

<!-- SCÈNE 0 — INTRO POINT -->

<div class="scene active" id="scene0">
  <div class="dot-seul"></div>
</div>

<!-- SCÈNE 1 — MAIN TEASER -->

<div class="scene" id="scene1">

  <!-- LOGO -->

  <div class="main-logo">
    <span class="ae-grand">æ</span><span class="point-rouge-logo"></span>
  </div>

  <!-- TAGLINES ROTATIVES -->

  <div class="tagline-container">
    <div class="tagline" id="tagline">Quelque chose arrive.</div>
  </div>

  <div class="ligne-rouge"></div>

  <!-- COMPTE À REBOURS -->

  <div class="countdown-wrap">
    <div class="countdown-label">Origine — Collection 01</div>
    <div class="countdown">
      <div class="countdown-unit">
        <div class="countdown-num" id="days">00</div>
        <div class="countdown-label-unit">Jours</div>
      </div>
      <div class="countdown-sep">·</div>
      <div class="countdown-unit">
        <div class="countdown-num" id="hours">00</div>
        <div class="countdown-label-unit">Heures</div>
      </div>
      <div class="countdown-sep">·</div>
      <div class="countdown-unit">
        <div class="countdown-num" id="minutes">00</div>
        <div class="countdown-label-unit">Minutes</div>
      </div>
      <div class="countdown-sep">·</div>
      <div class="countdown-unit">
        <div class="countdown-num" id="seconds">00</div>
        <div class="countdown-label-unit">Secondes</div>
      </div>
    </div>
  </div>

  <!-- MOT MYSTÈRE -->

  <div class="mot-mystere">
    Abidjan <span class="mot-rouge">·</span> <span id="motChange">Exigence</span> <span class="mot-rouge">·</span> 3 pièces
  </div>

</div>

<!-- SCROLL HINT -->

<div class="scroll-hint" id="scrollHint" style="display:none">
  <div class="scroll-text">Découvrir</div>
  <div class="scroll-line"></div>
</div>

<script>
  // ========================
  // CURSEUR
  // ========================
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx = 0, my = 0, rx = 0, ry = 0;

  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    cursor.style.left = mx + 'px';
    cursor.style.top = my + 'px';
  });

  function animRing() {
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    ring.style.left = rx + 'px';
    ring.style.top = ry + 'px';
    requestAnimationFrame(animRing);
  }
  animRing();

  document.querySelectorAll('a, button, .easter-egg').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.width = '16px';
      cursor.style.height = '16px';
      ring.style.width = '60px';
      ring.style.height = '60px';
      ring.style.borderColor = 'rgba(185,28,28,0.8)';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.width = '8px';
      cursor.style.height = '8px';
      ring.style.width = '36px';
      ring.style.height = '36px';
      ring.style.borderColor = 'rgba(185,28,28,0.4)';
    });
  });

  // ========================
  // TRANSITION SCÈNE 0 → 1
  // ========================
  setTimeout(() => {
    document.getElementById('scene0').classList.remove('active');
    setTimeout(() => {
      document.getElementById('scene1').classList.add('active');
      document.getElementById('scrollHint').style.display = 'flex';
    }, 1200);
  }, 2500);

  // ========================
  // COMPTE À REBOURS — 14 JOURS
  // ========================
  const launchDate = new Date();
  launchDate.setDate(launchDate.getDate() + 14);
  launchDate.setHours(12, 0, 0, 0);

  function pad(n) { return String(n).padStart(2, '0'); }

  function updateCountdown() {
    const now = new Date();
    const diff = launchDate - now;
    if (diff <= 0) {
      document.getElementById('days').textContent = '00';
      document.getElementById('hours').textContent = '00';
      document.getElementById('minutes').textContent = '00';
      document.getElementById('seconds').textContent = '00';
      return;
    }
    const d = Math.floor(diff / 86400000);
    const h = Math.floor((diff % 86400000) / 3600000);
    const m = Math.floor((diff % 3600000) / 60000);
    const s = Math.floor((diff % 60000) / 1000);
    document.getElementById('days').textContent = pad(d);
    document.getElementById('hours').textContent = pad(h);
    document.getElementById('minutes').textContent = pad(m);
    document.getElementById('seconds').textContent = pad(s);
  }

  updateCountdown();
  setInterval(updateCountdown, 1000);

  // ========================
  // TAGLINES ROTATIVES
  // ========================
  const taglines = [
    "Quelque chose arrive.",
    "Abidjan ne vous a pas encore vu comme ça.",
    "3 pièces. Pas une de plus.",
    "Le vêtement qui parle avant vous.",
    "Bientôt. æ.",
    "Rien n'a été laissé au hasard.",
    "Ce n'est pas une collection. C'est une conviction.",
    "Vous avez attendu ça longtemps.",
  ];

  let tagIdx = 0;
  const tagEl = document.getElementById('tagline');
  tagEl.classList.add('visible');

  setInterval(() => {
    tagEl.classList.remove('visible');
    tagEl.classList.add('exit');
    setTimeout(() => {
      tagIdx = (tagIdx + 1) % taglines.length;
      tagEl.textContent = taglines[tagIdx];
      tagEl.classList.remove('exit');
      tagEl.classList.add('visible');
    }, 800);
  }, 4000);

  // ========================
  // MOTS QUI CHANGENT
  // ========================
  const mots = ['Exigence', 'Origine', 'Cocody', 'Silhouette', 'Précision', 'Noir', 'Blanc', 'Rare'];
  let motIdx = 0;
  const motEl = document.getElementById('motChange');

  setInterval(() => {
    motEl.style.opacity = '0';
    setTimeout(() => {
      motIdx = (motIdx + 1) % mots.length;
      motEl.textContent = mots[motIdx];
      motEl.style.opacity = '1';
    }, 400);
  }, 2500);

  motEl.style.transition = 'opacity 0.4s ease';

  // ========================
  // POINTS FLOTTANTS
  // ========================
  const container = document.getElementById('floatingDots');

  function createDot() {
    const dot = document.createElement('div');
    dot.className = 'floating-dot';
    const x = Math.random() * 100;
    const duration = 8 + Math.random() * 12;
    const delay = Math.random() * 5;
    const size = Math.random() > 0.7 ? 6 : 3;
    dot.style.cssText = `
      left: ${x}vw;
      bottom: -10px;
      width: ${size}px;
      height: ${size}px;
      animation-duration: ${duration}s;
      animation-delay: ${delay}s;
    `;
    container.appendChild(dot);
    setTimeout(() => dot.remove(), (duration + delay) * 1000);
  }

  setInterval(createDot, 1500);
  for (let i = 0; i < 5; i++) createDot();

  // ========================
  // KONAMI / SECRET
  // ========================
  let clickCount = 0;
  document.querySelector('.point-rouge-logo')?.addEventListener('click', () => {
    clickCount++;
    if (clickCount === 5) {
      const msg = document.createElement('div');
      msg.style.cssText = `
        position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
        font-family: 'Cormorant Garamond', serif; font-style: italic;
        font-size: 1.2rem; color: rgba(245,245,245,0.4);
        text-align: center; z-index: 500; pointer-events: none;
        animation: fadeIn 0.5s ease;
      `;
      msg.innerHTML = "tu es curieux.<br>c'est une bonne chose.";
      document.body.appendChild(msg);
      setTimeout(() => msg.remove(), 3000);
      clickCount = 0;
    }
  });
</script>

</body>
</html>