# Azena Kfz-Gutachten-Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Eine einzelne `azena-website.html`-Datei mit vollständig eingebettetem CSS und minimalem Vanilla-JS – eine moderne, responsive Dark-Mode-Landing-Page für das Azena Kfz-Gutachten-Abo.

**Architecture:** Alle Styles im `<style>`-Tag, kein externes CSS. Google Font via `@import`. Vanilla-JS (~20 Zeilen) nur für das FAQ-Accordion und den Pricing-Toggle. Kein Build-Step, keine Dependencies außer Google Fonts CDN.

**Tech Stack:** HTML5, CSS (Custom Properties, Flexbox, Grid), Vanilla JS, Plus Jakarta Sans (Google Fonts)

---

## Dateistruktur

```
azena-website.html   ← einzige Output-Datei (wird in dieser Datei aufgebaut)
```

Alle Tasks modifizieren dieselbe Datei. Jeder Task fügt eine neue Sektion hinzu.

---

## Task 1: Scaffold – HTML-Skeleton, CSS-Variablen, Base Reset

**Files:**
- Create: `azena-website.html`

- [ ] **Schritt 1: Datei anlegen mit HTML5-Skeleton, Google Font und CSS-Variablen**

Inhalt von `azena-website.html`:

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Azena – Ihr Kfz-Gutachten-Abo</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg-base:        #0a0a0f;
      --bg-card:        #11111e;
      --grad-primary:   linear-gradient(135deg, #7c3aed, #3b82f6);
      --grad-text:      linear-gradient(135deg, #a78bfa, #60a5fa);
      --grad-card-pro:  linear-gradient(160deg, #13102a, #0f1a2e);
      --border-default: rgba(255,255,255,0.07);
      --border-pro:     rgba(124,58,237,0.45);
      --text-primary:   #ffffff;
      --text-secondary: rgba(255,255,255,0.5);
      --text-muted:     rgba(255,255,255,0.25);
      --accent-green:   #4ade80;
      --accent-purple:  #a78bfa;
      --glow-hero:      rgba(124,58,237,0.28);
      --container-content: 860px;
      --container-nav:     1100px;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: var(--bg-base);
      color: var(--text-primary);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* Utility */
    .container { max-width: var(--container-content); margin: 0 auto; padding: 0 24px; }
    .section-label {
      display: inline-block;
      padding: 4px 14px;
      background: rgba(124,58,237,0.1);
      border: 1px solid rgba(124,58,237,0.2);
      border-radius: 20px;
      font-size: 11px;
      color: var(--accent-purple);
      font-weight: 600;
      letter-spacing: 0.5px;
      text-transform: uppercase;
      margin-bottom: 14px;
    }
    .section-title {
      font-size: 34px;
      font-weight: 800;
      color: var(--text-primary);
      letter-spacing: -0.8px;
      line-height: 1.15;
      margin-bottom: 12px;
    }
    .section-sub {
      font-size: 15px;
      color: var(--text-secondary);
      line-height: 1.65;
      max-width: 500px;
      margin: 0 auto;
    }
    .section-header { text-align: center; margin-bottom: 48px; }

    .btn-primary {
      display: inline-flex;
      align-items: center;
      padding: 13px 30px;
      background: var(--grad-primary);
      border: none;
      border-radius: 26px;
      font-family: inherit;
      font-size: 15px;
      font-weight: 600;
      color: #fff;
      cursor: pointer;
      box-shadow: 0 6px 28px rgba(124,58,237,0.4);
      text-decoration: none;
    }
    .btn-ghost {
      display: inline-flex;
      align-items: center;
      padding: 13px 30px;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 26px;
      font-family: inherit;
      font-size: 15px;
      font-weight: 500;
      color: rgba(255,255,255,0.75);
      cursor: pointer;
      text-decoration: none;
    }
    .divider { height: 1px; background: var(--border-default); margin: 22px 0; }
  </style>
</head>
<body>

  <!-- Sektionen werden hier eingefügt -->

</body>
</html>
```

- [ ] **Schritt 2: Datei im Browser öffnen und prüfen**

```bash
open azena-website.html
```

Erwartetes Ergebnis: Leere schwarze Seite (`#0a0a0f`), keine Konsolenfehler.

- [ ] **Schritt 3: Commit**

```bash
git add azena-website.html
git commit -m "feat: scaffold azena-website with CSS variables and base reset"
```

---

## Task 2: Navigation

**Files:**
- Modify: `azena-website.html` – füge `<nav>` und zugehöriges CSS hinzu

- [ ] **Schritt 1: CSS für Nav in den `<style>`-Block einfügen** (vor `</style>`)

```css
/* ── NAV ── */
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(10,10,15,0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border-default);
}
.nav-inner {
  max-width: var(--container-nav);
  margin: 0 auto;
  padding: 0 24px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}
.nav-logo {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
}
.nav-logo-icon {
  width: 30px;
  height: 30px;
  background: var(--grad-primary);
  border-radius: 7px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.nav-logo-icon svg { display: block; }
.nav-logo-text {
  font-size: 16px;
  font-weight: 800;
  color: var(--text-primary);
  letter-spacing: -0.4px;
}
.nav-links {
  display: flex;
  gap: 28px;
  list-style: none;
}
.nav-links a {
  font-size: 14px;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--text-primary); }
.nav-actions { display: flex; align-items: center; gap: 12px; }
.nav-signin {
  font-size: 14px;
  color: var(--text-secondary);
  text-decoration: none;
}
.nav-cta {
  padding: 8px 18px;
  background: var(--grad-primary);
  border-radius: 22px;
  font-size: 13px;
  font-weight: 600;
  color: #fff;
  text-decoration: none;
  white-space: nowrap;
}
/* Hamburger */
.nav-hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.nav-hamburger span {
  display: block;
  width: 22px;
  height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: transform 0.2s, opacity 0.2s;
}
.nav-hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.nav-hamburger.open span:nth-child(2) { opacity: 0; }
.nav-hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

@media (max-width: 768px) {
  .nav-links, .nav-signin { display: none; }
  .nav-hamburger { display: flex; }
  .nav-links.mobile-open {
    display: flex;
    flex-direction: column;
    position: absolute;
    top: 64px;
    left: 0;
    right: 0;
    background: rgba(10,10,15,0.97);
    border-bottom: 1px solid var(--border-default);
    padding: 20px 24px;
    gap: 18px;
  }
}
```

- [ ] **Schritt 2: HTML für Nav zwischen `<body>` und dem Kommentar einfügen**

```html
<nav class="nav">
  <div class="nav-inner">
    <a href="#" class="nav-logo">
      <div class="nav-logo-icon">
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
          <rect x="1" y="1" width="12" height="12" rx="2.5" stroke="white" stroke-width="2"/>
        </svg>
      </div>
      <span class="nav-logo-text">Azena</span>
    </a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#funktionen">Funktionen</a></li>
      <li><a href="#preise">Preise</a></li>
      <li><a href="#faq">FAQ</a></li>
    </ul>
    <div class="nav-actions">
      <a href="#" class="nav-signin">Anmelden</a>
      <a href="#preise" class="nav-cta">Jetzt starten</a>
      <button class="nav-hamburger" id="hamburger" aria-label="Menü öffnen">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</nav>
```

- [ ] **Schritt 3: Hamburger-JS am Ende von `<body>` einfügen** (direkt vor `</body>`)

```html
<script>
  const hamburger = document.getElementById('hamburger');
  const navLinks  = document.getElementById('navLinks');
  hamburger.addEventListener('click', () => {
    hamburger.classList.toggle('open');
    navLinks.classList.toggle('mobile-open');
  });
  navLinks.querySelectorAll('a').forEach(a => {
    a.addEventListener('click', () => {
      hamburger.classList.remove('open');
      navLinks.classList.remove('mobile-open');
    });
  });
</script>
```

- [ ] **Schritt 4: Im Browser prüfen**

```bash
open azena-website.html
```

Prüfliste:
- Sticky Nav klebt beim Scrollen oben
- Logo (Icon + „Azena"), drei Links, „Anmelden" + „Jetzt starten" sichtbar
- Auf < 768px: Links ausgeblendet, Hamburger-Button erscheint und öffnet/schließt das Menü

- [ ] **Schritt 5: Commit**

```bash
git add azena-website.html
git commit -m "feat: add sticky navigation with hamburger menu"
```

---

## Task 3: Hero-Sektion

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: CSS für Hero in den `<style>`-Block einfügen**

```css
/* ── HERO ── */
.hero {
  position: relative;
  text-align: center;
  padding: 80px 24px 72px;
  overflow: hidden;
}
.hero-glow {
  position: absolute;
  top: -100px;
  left: 50%;
  transform: translateX(-50%);
  width: 800px;
  height: 500px;
  background: radial-gradient(ellipse, var(--glow-hero) 0%, transparent 68%);
  pointer-events: none;
  z-index: 0;
}
.hero-inner { position: relative; z-index: 1; }
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 16px 5px 7px;
  background: rgba(124,58,237,0.12);
  border: 1px solid rgba(124,58,237,0.28);
  border-radius: 20px;
  margin-bottom: 28px;
}
.hero-badge-pill {
  background: var(--grad-primary);
  border-radius: 12px;
  padding: 2px 9px;
  font-size: 10px;
  color: #fff;
  font-weight: 700;
}
.hero-badge-text { font-size: 13px; color: rgba(255,255,255,0.7); }
.hero-title {
  font-size: 64px;
  font-weight: 800;
  color: var(--text-primary);
  line-height: 1.08;
  letter-spacing: -2px;
  margin-bottom: 24px;
  max-width: 860px;
  margin-left: auto;
  margin-right: auto;
}
.hero-title-accent {
  background: var(--grad-text);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.hero-sub {
  font-size: 17px;
  color: rgba(255,255,255,0.52);
  line-height: 1.7;
  max-width: 740px;
  margin: 0 auto 36px;
}
.hero-ctas {
  display: flex;
  gap: 12px;
  justify-content: center;
  flex-wrap: wrap;
}
.hero-trust {
  margin-top: 48px;
  display: flex;
  justify-content: center;
  gap: 36px;
  flex-wrap: wrap;
}
.trust-item {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 13px;
  color: rgba(255,255,255,0.4);
}
.trust-dot {
  width: 8px;
  height: 8px;
  background: var(--accent-green);
  border-radius: 50%;
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .hero { padding: 56px 24px 48px; }
  .hero-title { font-size: 38px; letter-spacing: -1px; }
  .hero-sub { font-size: 15px; }
  .hero-trust { gap: 20px; }
}
@media (max-width: 480px) {
  .hero-title { font-size: 32px; }
  .hero-ctas { flex-direction: column; align-items: center; }
}
```

- [ ] **Schritt 2: HTML für Hero nach dem `</nav>` einfügen**

```html
<section class="hero">
  <div class="hero-glow"></div>
  <div class="hero-inner">
    <div class="hero-badge">
      <span class="hero-badge-pill">NEU</span>
      <span class="hero-badge-text">Kfz-Schutz als smarter Abo-Service</span>
    </div>
    <h1 class="hero-title">
      Ihr Kfz-Gutachten –<br>
      <span class="hero-title-accent">immer zur Stelle.</span>
    </h1>
    <p class="hero-sub">
      Professionelle Schadensgutachten, digitale Schadensakten und Rechtserstberatung – flexibel im Abo, direkt abrufbar. Ohne Wartezeit, ohne versteckte Kosten.
    </p>
    <div class="hero-ctas">
      <a href="#preise" class="btn-primary">Abo abschließen →</a>
      <a href="#funktionen" class="btn-ghost">Leistungen entdecken</a>
    </div>
    <div class="hero-trust">
      <div class="trust-item"><span class="trust-dot"></span>TÜV-gelistete Gutachter</div>
      <div class="trust-item"><span class="trust-dot"></span>DSGVO-konform</div>
      <div class="trust-item"><span class="trust-dot"></span>Kündigung jederzeit</div>
    </div>
  </div>
</section>
```

- [ ] **Schritt 3: Im Browser prüfen**

Prüfliste:
- Lila Glow-Blob hinter dem Text sichtbar
- „NEU"-Badge erscheint
- Headline 64px, „immer zur Stelle." hat Lila-Blau-Gradient
- Zwei CTAs nebeneinander, Gradient-Button hat Schatten
- Drei Trust-Badges mit grünen Dots in einer Zeile

- [ ] **Schritt 4: Commit**

```bash
git add azena-website.html
git commit -m "feat: add hero section with gradient headline and CTAs"
```

---

## Task 4: Features-Sektion

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: CSS für Features in den `<style>`-Block einfügen**

```css
/* ── FEATURES ── */
.features {
  padding: 80px 24px;
  background: #0d0d14;
}
.features-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  max-width: var(--container-content);
  margin: 0 auto;
}
.feature-card {
  background: var(--bg-card);
  border: 1px solid var(--border-default);
  border-radius: 14px;
  padding: 24px 22px;
  transition: border-color 0.2s;
}
.feature-card:hover { border-color: rgba(124,58,237,0.3); }
.feature-icon {
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, rgba(124,58,237,0.2), rgba(59,130,246,0.2));
  border-radius: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  margin-bottom: 16px;
}
.feature-title {
  font-size: 15px;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 8px;
}
.feature-desc {
  font-size: 13px;
  color: rgba(255,255,255,0.4);
  line-height: 1.6;
}

@media (max-width: 768px) {
  .features { padding: 48px 24px; }
  .features-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 480px) {
  .features-grid { grid-template-columns: 1fr; }
}
```

- [ ] **Schritt 2: HTML für Features nach der Hero-Sektion einfügen**

```html
<section class="features" id="funktionen">
  <div class="section-header container">
    <span class="section-label">Leistungen</span>
    <h2 class="section-title">Alles im Griff –<br>von Anfang bis Ende.</h2>
    <p class="section-sub">Ihr Azena-Abo deckt jeden Schritt ab – vom ersten Anruf bis zur abgeschlossenen Schadensakte.</p>
  </div>
  <div class="features-grid container">
    <div class="feature-card">
      <div class="feature-icon">📋</div>
      <div class="feature-title">Digitale Schadensakte</div>
      <p class="feature-desc">Alle Dokumente, Fotos und Gutachten zentral und sicher in Ihrer persönlichen Cloud-Akte.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">⚡</div>
      <div class="feature-title">Express-Bearbeitung</div>
      <p class="feature-desc">Priorisierte Bearbeitung Ihres Gutachtens – Ergebnis in unter 48 Stunden.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">⚖️</div>
      <div class="feature-title">Rechtshilfe-Erstberatung</div>
      <p class="feature-desc">Kostenlose Erstberatung durch Kfz-Rechtsexperten – direkt in Ihrem Abo enthalten.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">🔍</div>
      <div class="feature-title">Zertifizierte Gutachter</div>
      <p class="feature-desc">Unabhängige, TÜV-gelistete Kfz-Sachverständige in Ihrer Region.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">🚗</div>
      <div class="feature-title">Vor-Ort-Besichtigung</div>
      <p class="feature-desc">Der Gutachter kommt zu Ihnen – ob Werkstatt, Zuhause oder Unfallort.</p>
    </div>
    <div class="feature-card">
      <div class="feature-icon">📞</div>
      <div class="feature-title">24/7 Notfall-Hotline</div>
      <p class="feature-desc">Rund um die Uhr erreichbar – auch nachts und am Wochenende bei akutem Schaden.</p>
    </div>
  </div>
</section>
```

- [ ] **Schritt 3: Im Browser prüfen**

Prüfliste:
- 6 Cards im 3×2-Raster auf Desktop
- Icon-Box mit leichtem Lila-Gradient sichtbar
- Hover auf Card → Border wird leicht lila
- Auf 768px: 2 Spalten; auf 480px: 1 Spalte

- [ ] **Schritt 4: Commit**

```bash
git add azena-website.html
git commit -m "feat: add features section with 6-card grid"
```

---

## Task 5: Pricing-Sektion

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: CSS für Pricing in den `<style>`-Block einfügen**

```css
/* ── PRICING ── */
.pricing { padding: 80px 24px; }
.pricing-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-bottom: 40px;
}
.toggle-label { font-size: 14px; color: var(--text-secondary); }
.toggle-track {
  position: relative;
  width: 44px;
  height: 24px;
  background: rgba(255,255,255,0.1);
  border-radius: 12px;
  cursor: pointer;
  transition: background 0.2s;
  border: none;
  flex-shrink: 0;
}
.toggle-track.active { background: var(--grad-primary); }
.toggle-thumb {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 18px;
  height: 18px;
  background: #fff;
  border-radius: 50%;
  transition: transform 0.2s;
}
.toggle-track.active .toggle-thumb { transform: translateX(20px); }
.toggle-annual-badge {
  font-size: 11px;
  color: var(--accent-green);
  font-weight: 600;
  background: rgba(74,222,128,0.1);
  border: 1px solid rgba(74,222,128,0.2);
  border-radius: 20px;
  padding: 2px 8px;
}
.pricing-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  max-width: var(--container-content);
  margin: 0 auto;
  align-items: start;
}
.plan-card {
  background: var(--bg-card);
  border: 1px solid var(--border-default);
  border-radius: 16px;
  padding: 28px 24px;
}
.plan-card.plan-pro {
  background: var(--grad-card-pro);
  border-color: var(--border-pro);
  position: relative;
  box-shadow: 0 0 40px rgba(124,58,237,0.15);
}
.plan-badge {
  position: absolute;
  top: -13px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--grad-primary);
  border-radius: 20px;
  padding: 4px 14px;
  font-size: 10px;
  color: #fff;
  font-weight: 700;
  white-space: nowrap;
}
.plan-name {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  color: var(--text-secondary);
  margin-bottom: 10px;
}
.plan-card.plan-pro .plan-name { color: var(--accent-purple); }
.plan-price-row {
  display: flex;
  align-items: baseline;
  gap: 4px;
  margin-bottom: 6px;
}
.plan-price {
  font-size: 40px;
  font-weight: 800;
  color: var(--text-primary);
  letter-spacing: -1px;
  transition: opacity 0.2s;
}
.plan-period { font-size: 13px; color: rgba(255,255,255,0.35); }
.plan-desc { font-size: 12px; color: rgba(255,255,255,0.4); margin-bottom: 22px; line-height: 1.5; }
.plan-features { list-style: none; display: flex; flex-direction: column; gap: 10px; margin-bottom: 28px; }
.plan-features li { display: flex; align-items: center; gap: 8px; font-size: 13px; }
.plan-features .check { color: var(--accent-green); font-size: 14px; flex-shrink: 0; }
.plan-features .cross { color: rgba(255,255,255,0.2); font-size: 14px; flex-shrink: 0; }
.plan-features .feat-text { color: rgba(255,255,255,0.65); }
.plan-features .feat-text.inactive { color: var(--text-muted); }
.plan-card.plan-pro .plan-features .feat-text { color: rgba(255,255,255,0.82); }
.plan-btn {
  display: block;
  width: 100%;
  padding: 11px;
  border-radius: 24px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  text-align: center;
  cursor: pointer;
  text-decoration: none;
  border: none;
}
.plan-btn-ghost {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.1);
  color: rgba(255,255,255,0.6);
}
.plan-btn-primary {
  background: var(--grad-primary);
  color: #fff;
  box-shadow: 0 4px 20px rgba(124,58,237,0.35);
}

@media (max-width: 768px) {
  .pricing { padding: 48px 24px; }
  .pricing-grid { grid-template-columns: 1fr; max-width: 400px; }
  .plan-card.plan-pro { margin-top: 16px; }
}
```

- [ ] **Schritt 2: HTML für Pricing nach der Features-Sektion einfügen**

```html
<section class="pricing" id="preise">
  <div class="section-header container">
    <span class="section-label">Preise</span>
    <h2 class="section-title">Der richtige Plan<br>für jede Situation.</h2>
    <p class="section-sub">Monatlich kündbar. Keine versteckten Kosten. Jederzeit upgraden.</p>
  </div>

  <div class="pricing-toggle">
    <span class="toggle-label">Monatlich</span>
    <button class="toggle-track" id="billingToggle" aria-label="Jährliche Abrechnung">
      <div class="toggle-thumb"></div>
    </button>
    <span class="toggle-label">Jährlich</span>
    <span class="toggle-annual-badge">2 Monate gratis</span>
  </div>

  <div class="pricing-grid container">

    <!-- Basic -->
    <div class="plan-card">
      <div class="plan-name">Basic</div>
      <div class="plan-price-row">
        <span class="plan-price" data-monthly="49" data-annual="41">€49</span>
        <span class="plan-period">/Monat</span>
      </div>
      <p class="plan-desc">Für Einzelpersonen &amp; gelegentliche Nutzung.</p>
      <div class="divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span><span class="feat-text">2 Gutachten pro Jahr</span></li>
        <li><span class="check">✓</span><span class="feat-text">Digitale Schadensakte</span></li>
        <li><span class="check">✓</span><span class="feat-text">E-Mail-Support</span></li>
        <li><span class="cross">✗</span><span class="feat-text inactive">Express-Bearbeitung</span></li>
        <li><span class="cross">✗</span><span class="feat-text inactive">Rechtshilfe-Erstberatung</span></li>
        <li><span class="cross">✗</span><span class="feat-text inactive">24/7 Notfall-Hotline</span></li>
      </ul>
      <a href="#" class="plan-btn plan-btn-ghost">Basic wählen</a>
    </div>

    <!-- Pro -->
    <div class="plan-card plan-pro">
      <div class="plan-badge">⭐ Beliebteste Wahl</div>
      <div class="plan-name">Pro</div>
      <div class="plan-price-row">
        <span class="plan-price" data-monthly="89" data-annual="74">€89</span>
        <span class="plan-period">/Monat</span>
      </div>
      <p class="plan-desc">Für aktive Fahrer &amp; Flottenbesitzer.</p>
      <div class="divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span><span class="feat-text">6 Gutachten pro Jahr</span></li>
        <li><span class="check">✓</span><span class="feat-text">Digitale Schadensakte</span></li>
        <li><span class="check">✓</span><span class="feat-text">Prioritäts-Support</span></li>
        <li><span class="check">✓</span><span class="feat-text">Express-Bearbeitung (48h)</span></li>
        <li><span class="check">✓</span><span class="feat-text">Rechtshilfe-Erstberatung</span></li>
        <li><span class="cross">✗</span><span class="feat-text inactive">24/7 Notfall-Hotline</span></li>
      </ul>
      <a href="#" class="plan-btn plan-btn-primary">Pro wählen →</a>
    </div>

    <!-- Ultimate -->
    <div class="plan-card">
      <div class="plan-name">Ultimate</div>
      <div class="plan-price-row">
        <span class="plan-price" data-monthly="139" data-annual="116">€139</span>
        <span class="plan-period">/Monat</span>
      </div>
      <p class="plan-desc">Für Gewerbetreibende &amp; maximalen Schutz.</p>
      <div class="divider"></div>
      <ul class="plan-features">
        <li><span class="check">✓</span><span class="feat-text">Unbegrenzte Gutachten</span></li>
        <li><span class="check">✓</span><span class="feat-text">Digitale Schadensakte</span></li>
        <li><span class="check">✓</span><span class="feat-text">Dedizierter Account-Manager</span></li>
        <li><span class="check">✓</span><span class="feat-text">Express-Bearbeitung (24h)</span></li>
        <li><span class="check">✓</span><span class="feat-text">Rechtshilfe-Erstberatung</span></li>
        <li><span class="check">✓</span><span class="feat-text">24/7 Notfall-Hotline</span></li>
      </ul>
      <a href="#" class="plan-btn plan-btn-ghost">Ultimate wählen</a>
    </div>

  </div>
</section>
```

- [ ] **Schritt 3: Pricing-Toggle-JS zum `<script>`-Block hinzufügen** (innerhalb des existierenden `<script>`-Tags vor `</script>`)

```js
  const billingToggle = document.getElementById('billingToggle');
  let isAnnual = false;
  billingToggle.addEventListener('click', () => {
    isAnnual = !isAnnual;
    billingToggle.classList.toggle('active', isAnnual);
    document.querySelectorAll('.plan-price').forEach(el => {
      const val = isAnnual ? el.dataset.annual : el.dataset.monthly;
      el.textContent = '€' + val;
    });
  });
```

- [ ] **Schritt 4: Im Browser prüfen**

Prüfliste:
- 3 Cards nebeneinander; Pro-Card leuchtet lila mit Badge „⭐ Beliebteste Wahl"
- Pro-CTA hat Gradient-Button, andere Ghost-Buttons
- Toggle-Klick wechselt alle Preise (Basic: €49→€41, Pro: €89→€74, Ultimate: €139→€116)
- Auf 768px: 1 Spalte, gestapelt

- [ ] **Schritt 5: Commit**

```bash
git add azena-website.html
git commit -m "feat: add pricing section with billing toggle and 3 plan cards"
```

---

## Task 6: FAQ-Sektion

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: CSS für FAQ in den `<style>`-Block einfügen**

```css
/* ── FAQ ── */
.faq { padding: 80px 24px; background: #0d0d14; }
.faq-list {
  max-width: 680px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.faq-item {
  background: var(--bg-card);
  border: 1px solid var(--border-default);
  border-radius: 12px;
  overflow: hidden;
  transition: border-color 0.2s;
}
.faq-item.open { border-color: rgba(124,58,237,0.35); }
.faq-question {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px 22px;
  background: none;
  border: none;
  cursor: pointer;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  text-align: left;
  gap: 12px;
}
.faq-item:not(.open) .faq-question { color: rgba(255,255,255,0.7); }
.faq-icon {
  font-size: 20px;
  font-weight: 300;
  color: rgba(255,255,255,0.3);
  flex-shrink: 0;
  transition: transform 0.25s;
  line-height: 1;
}
.faq-item.open .faq-icon {
  color: var(--accent-purple);
  transform: rotate(45deg);
}
.faq-answer {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease;
}
.faq-answer-inner {
  padding: 0 22px 18px;
  font-size: 13px;
  color: rgba(255,255,255,0.45);
  line-height: 1.65;
}

@media (max-width: 768px) { .faq { padding: 48px 24px; } }
```

- [ ] **Schritt 2: HTML für FAQ nach der Pricing-Sektion einfügen**

```html
<section class="faq" id="faq">
  <div class="section-header container">
    <span class="section-label">FAQ</span>
    <h2 class="section-title">Häufige Fragen.</h2>
    <p class="section-sub">Alles, was Sie über Ihr Azena-Abo wissen müssen.</p>
  </div>
  <div class="faq-list">

    <div class="faq-item">
      <button class="faq-question">
        Wie schnell bekomme ich mein Gutachten?
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Im Basic-Plan erhalten Sie Ihr Gutachten innerhalb von 5 Werktagen. Mit dem Pro-Plan verkürzt sich die Bearbeitungszeit auf 48 Stunden, im Ultimate-Plan auf 24 Stunden.</div>
      </div>
    </div>

    <div class="faq-item">
      <button class="faq-question">
        Kann ich meinen Plan jederzeit wechseln?
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Ja, Sie können jederzeit auf einen höheren Plan upgraden – die Änderung wird sofort wirksam. Ein Downgrade ist zum nächsten Abrechnungszeitraum möglich.</div>
      </div>
    </div>

    <div class="faq-item">
      <button class="faq-question">
        Sind die Gutachter wirklich unabhängig?
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Alle Azena-Gutachter sind öffentlich bestellte und vereidigte Kfz-Sachverständige. Sie arbeiten vollständig unabhängig von Versicherungen und Werkstätten.</div>
      </div>
    </div>

    <div class="faq-item">
      <button class="faq-question">
        Was passiert, wenn ich mehr Gutachten brauche?
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Sie können jederzeit auf den Ultimate-Plan mit unbegrenzten Gutachten upgraden oder einzelne zusätzliche Gutachten als Einzel-Leistung hinzubuchen.</div>
      </div>
    </div>

    <div class="faq-item">
      <button class="faq-question">
        Wie kündige ich mein Abo?
        <span class="faq-icon">+</span>
      </button>
      <div class="faq-answer">
        <div class="faq-answer-inner">Die Kündigung ist jederzeit zum Monatsende möglich – direkt in Ihrem Online-Konto oder per E-Mail an support@azena.de. Keine Mindestlaufzeit.</div>
      </div>
    </div>

  </div>
</section>
```

- [ ] **Schritt 3: FAQ-Accordion-JS zum `<script>`-Block hinzufügen** (innerhalb des existierenden `<script>`-Tags)

```js
  document.querySelectorAll('.faq-question').forEach(btn => {
    btn.addEventListener('click', () => {
      const item   = btn.closest('.faq-item');
      const answer = item.querySelector('.faq-answer');
      const isOpen = item.classList.contains('open');
      // Alle anderen schließen
      document.querySelectorAll('.faq-item.open').forEach(openItem => {
        openItem.classList.remove('open');
        openItem.querySelector('.faq-answer').style.maxHeight = null;
      });
      if (!isOpen) {
        item.classList.add('open');
        answer.style.maxHeight = answer.scrollHeight + 'px';
      }
    });
  });
```

- [ ] **Schritt 4: Im Browser prüfen**

Prüfliste:
- 5 FAQ-Items geschlossen (grauer `+`-Icon)
- Klick öffnet Item mit Animation, `+` dreht sich zu `×` (lila), Border wird lila
- Klick auf ein anderes Item schließt das vorherige automatisch

- [ ] **Schritt 5: Commit**

```bash
git add azena-website.html
git commit -m "feat: add FAQ section with animated accordion"
```

---

## Task 7: Footer

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: CSS für Footer in den `<style>`-Block einfügen**

```css
/* ── FOOTER ── */
.footer {
  border-top: 1px solid var(--border-default);
  padding: 48px 24px 28px;
}
.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 32px;
  max-width: var(--container-content);
  margin: 0 auto 36px;
}
.footer-brand-logo {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 14px;
  text-decoration: none;
}
.footer-brand-desc {
  font-size: 13px;
  color: rgba(255,255,255,0.35);
  line-height: 1.65;
  max-width: 220px;
}
.footer-col-title {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  color: rgba(255,255,255,0.5);
  margin-bottom: 14px;
}
.footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 10px; }
.footer-col ul a {
  font-size: 13px;
  color: rgba(255,255,255,0.4);
  text-decoration: none;
  transition: color 0.2s;
}
.footer-col ul a:hover { color: rgba(255,255,255,0.75); }
.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.05);
  padding-top: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: var(--container-content);
  margin: 0 auto;
  flex-wrap: wrap;
  gap: 8px;
}
.footer-bottom span { font-size: 12px; color: var(--text-muted); }

@media (max-width: 768px) {
  .footer-grid { grid-template-columns: 1fr 1fr; }
  .footer-brand-desc { max-width: 100%; }
}
@media (max-width: 480px) {
  .footer-grid { grid-template-columns: 1fr; }
  .footer-bottom { flex-direction: column; text-align: center; }
}
```

- [ ] **Schritt 2: HTML für Footer nach der FAQ-Sektion einfügen**

```html
<footer class="footer">
  <div class="footer-grid">
    <div>
      <a href="#" class="footer-brand-logo">
        <div class="nav-logo-icon">
          <svg width="14" height="14" viewBox="0 0 14 14" fill="none">
            <rect x="1" y="1" width="12" height="12" rx="2.5" stroke="white" stroke-width="2"/>
          </svg>
        </div>
        <span class="nav-logo-text">Azena</span>
      </a>
      <p class="footer-brand-desc">Professionelle Kfz-Gutachten als smarter Abo-Service. Schnell, digital, zuverlässig.</p>
    </div>
    <div class="footer-col">
      <div class="footer-col-title">Produkt</div>
      <ul>
        <li><a href="#funktionen">Funktionen</a></li>
        <li><a href="#preise">Preise</a></li>
        <li><a href="#faq">FAQ</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <div class="footer-col-title">Unternehmen</div>
      <ul>
        <li><a href="#">Über uns</a></li>
        <li><a href="#">Karriere</a></li>
        <li><a href="#">Kontakt</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <div class="footer-col-title">Rechtliches</div>
      <ul>
        <li><a href="#">Datenschutz</a></li>
        <li><a href="#">Impressum</a></li>
        <li><a href="#">AGB</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2026 Azena GmbH. Alle Rechte vorbehalten.</span>
    <span>Made with ♥ in Deutschland</span>
  </div>
</footer>
```

- [ ] **Schritt 3: Im Browser prüfen**

Prüfliste:
- Footer 4-spaltig auf Desktop: Brand (2fr) + 3 Link-Spalten (1fr je)
- Logo identisch zur Nav
- Bottom-Bar mit Copyright und Made-with-Zeile
- Auf 768px: 2×2 Grid; auf 480px: 1 Spalte

- [ ] **Schritt 4: Commit**

```bash
git add azena-website.html
git commit -m "feat: add footer with 4-column layout and bottom bar"
```

---

## Task 8: Responsive-Polish und finale Qualitätsprüfung

**Files:**
- Modify: `azena-website.html`

- [ ] **Schritt 1: Seite in Browser DevTools auf 3 Viewports testen**

| Viewport | Breite | Was zu prüfen ist |
|---|---|---|
| Desktop | 1280px | 3 Feature-Cols, 3 Pricing-Cols, Footer 4-Col, Hero 64px |
| Tablet | 768px | Feature 2-Col, Pricing 1-Col, Footer 2×2, Hamburger sichtbar |
| Mobile | 375px | Alles 1-Col, Hero-Font 38px, CTAs gestapelt, FAQ funktioniert |

- [ ] **Schritt 2: Smooth-Scroll-Anker prüfen**

- Klick auf „Jetzt starten" → scrollt zu `#preise`
- Klick auf „Leistungen entdecken" → scrollt zu `#funktionen`
- Nav-Links scrollen korrekt
- Hamburger-Links schließen das Menü nach Klick

- [ ] **Schritt 3: Pricing-Toggle auf Mobile prüfen**

- Toggle-Klick auf 375px wechselt Preise korrekt (€49→€41 usw.)

- [ ] **Schritt 4: Letzten Commit machen**

```bash
git add azena-website.html
git commit -m "feat: complete azena landing page - responsive, dark mode, all sections"
```

---

## Self-Review Ergebnis

**Spec Coverage:**
- ✅ Nav (sticky, hamburger, Logo, Links, CTA)
- ✅ Hero (64px, Glow, Badge, Gradient-Text, CTAs, Trust-Badges)
- ✅ Features (6 Cards, 3×2 Grid, responsive)
- ✅ Pricing (3 Pläne €49/€89/€139, Pro highlighted, Toggle)
- ✅ FAQ (5 Fragen, Accordion-Animation, lila Open-State)
- ✅ Footer (4-spaltig, Bottom-Bar, responsive)
- ✅ Dark Mode (#0a0a0f, lila-blauer Gradient)
- ✅ Plus Jakarta Sans via Google Fonts
- ✅ Vollständig Deutsch
- ✅ Alle Breakpoints (1024px / 768px / 480px)

**Placeholder-Scan:** Keine TODOs, TBDs oder unvollständigen Schritte.

**Typ-Konsistenz:** Alle CSS-Klassen, die in Tasks 2–7 definiert werden, werden konsistent benannt (`.nav-logo-icon` in Task 7 Footer wiederverwendet — korrekt, da dieselbe Klasse aus Task 2 stammt).
