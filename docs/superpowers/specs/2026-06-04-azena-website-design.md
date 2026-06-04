# Azena Kfz-Gutachten-Website – Design Spec

**Datum:** 2026-06-04  
**Status:** Genehmigt  

---

## Überblick

Vollständige, moderne, responsive Landing Page für das „Azena Kfz-Gutachten-Abonnement". Alles in einer einzigen `.html`-Datei mit eingebettetem CSS im `<style>`-Tag. Keine externen CSS-Dateien, kein JS-Framework.

---

## Technische Rahmenbedingungen

| Kriterium | Entscheidung |
|---|---|
| Dateiformat | Einzelne `.html`-Datei |
| CSS | Vollständig im `<style>`-Tag im `<head>` |
| Font | Google Font via `@import` – **Plus Jakarta Sans** |
| JS | Minimales Vanilla JS (nur für FAQ-Accordion, ~20 Zeilen) |
| Externe Abhängigkeiten | Nur Google Fonts CDN |
| Responsive | Flexbox + CSS Grid, Breakpoints bei 768px und 480px |
| Sprache | Vollständig Deutsch |

---

## Design-System

### Farben

| Token | Wert | Verwendung |
|---|---|---|
| `bg-base` | `#0a0a0f` | Haupt-Hintergrund |
| `bg-card` | `#11111e` | Cards, FAQ-Items |
| `bg-card-pro` | `linear-gradient(160deg, #13102a, #0f1a2e)` | Pro-Plan-Card |
| `gradient-primary` | `linear-gradient(135deg, #7c3aed, #3b82f6)` | Buttons, Badges, Logo |
| `gradient-text` | `linear-gradient(135deg, #a78bfa, #60a5fa)` | Hero-Headline Akzent |
| `border-default` | `rgba(255,255,255,0.07)` | Standard-Card-Border |
| `border-pro` | `rgba(124,58,237,0.45)` | Pro-Plan-Highlight-Border |
| `text-primary` | `#ffffff` | Überschriften |
| `text-secondary` | `rgba(255,255,255,0.5)` | Subtexte |
| `text-muted` | `rgba(255,255,255,0.25)` | deaktivierte Features |
| `accent-green` | `#4ade80` | Checkmarks |
| `accent-purple` | `#a78bfa` | Labels, Pro-Plan-Akzente |
| `glow-hero` | `rgba(124,58,237,0.28)` | Radial-Gradient Blob |

### Typografie

- **Font:** Plus Jakarta Sans (Google Fonts)
- **Hero-Headline:** 64px, weight 800, letter-spacing -2px
- **Section-Headline:** 34px, weight 800, letter-spacing -0.8px
- **Subtext:** 15–17px, weight 400, line-height 1.65
- **Card-Titel:** 14–16px, weight 700
- **Card-Body:** 12–13px, weight 400
- **Labels/Badges:** 11px, weight 600, letter-spacing 0.5px, uppercase

### Abstände

- **Container max-width:** 860px (Content), 1100px (Nav)
- **Section-Padding:** 80px oben/unten (Desktop), 48px (Tablet), 32px (Mobile)
- **Card-Padding:** 28px 24px
- **Card-Gap:** 16px

---

## Sektionen

### 1. Navigation

- Sticky, `backdrop-filter: blur(12px)`, Hintergrund `rgba(10,10,15,0.85)`
- Links: Azena-Logo (Gradient-Icon + Textname), Nav-Links (Funktionen, Preise, FAQ), CTA-Button „Jetzt starten"
- Auf Mobile: Hamburger-Menü (Nav-Links ausblenden)

### 2. Hero

- Hintergrund: `#0a0a0f` + zentrierter Radial-Gradient-Blob (`rgba(124,58,237,0.28)`)
- Badge: „NEU – Kfz-Schutz als smarter Abo-Service"
- **Headline:** „Ihr Kfz-Gutachten –" + Gradient-Akzent „immer zur Stelle." (64px, 860px breit)
- **Subtext:** 17px, max-width 740px
- **CTAs:** Primär „Abo abschließen →" (Gradient-Button), Sekundär „Leistungen entdecken" (Ghost-Button)
- **Trust-Badges:** TÜV-gelistete Gutachter · DSGVO-konform · Kündigung jederzeit (grüne Dots)

### 3. Features

- Label: „LEISTUNGEN"
- Headline: „Alles im Griff – von Anfang bis Ende."
- **Layout:** 3×2 CSS Grid, max-width 860px
- **6 Cards** (je Icon-Box + Titel + Beschreibung):
  1. 📋 Digitale Schadensakte
  2. ⚡ Express-Bearbeitung
  3. ⚖️ Rechtshilfe-Erstberatung
  4. 🔍 Zertifizierte Gutachter
  5. 🚗 Vor-Ort-Besichtigung
  6. 📞 24/7 Notfall-Hotline
- Auf Tablet: 2 Spalten; auf Mobile: 1 Spalte

### 4. Pricing

- Label: „PREISE"
- Headline: „Der richtige Plan für jede Situation."
- **Layout:** 3 Spalten nebeneinander (Desktop), 1 Spalte gestapelt (Mobile)
- **Toggle:** Monatlich / Jährlich (visuell, Jahres-Preis = 10 Monate)

| Plan | Preis | Highlight |
|---|---|---|
| Basic | €49/Monat | Standard-Card |
| Pro | €89/Monat | „⭐ BELIEBTESTE WAHL" Badge, lila Border + Glow, Gradient-CTA |
| Ultimate | €139/Monat | Standard-Card |

**Feature-Zeilen je Plan:**

| Feature | Basic | Pro | Ultimate |
|---|---|---|---|
| Gutachten pro Jahr | 2 | 6 | Unbegrenzt |
| Digitale Schadensakte | ✓ | ✓ | ✓ |
| Support | E-Mail | Priorität | Dedizierter Manager |
| Express-Bearbeitung | ✗ | ✓ (48h) | ✓ (24h) |
| Rechtshilfe-Erstberatung | ✗ | ✓ | ✓ |
| 24/7 Notfall-Hotline | ✗ | ✗ | ✓ |

### 5. FAQ

- Label: „FAQ"
- Headline: „Häufige Fragen."
- **Layout:** Accordion, max-width 680px, zentriert
- Geöffnetes Item: lila Border + sichtbarer Antworttext
- Geschlossenes Item: Standard-Border + `+`-Icon
- **5 Fragen:**
  1. Wie schnell bekomme ich mein Gutachten?
  2. Kann ich meinen Plan jederzeit wechseln?
  3. Sind die Gutachter wirklich unabhängig?
  4. Was passiert, wenn ich mehr Gutachten brauche?
  5. Wie kündige ich mein Abo?

### 6. Footer

- **Layout:** 4-spaltig (Brand, Produkt, Unternehmen, Rechtliches)
- **Brand-Spalte:** Azena-Logo + Kurzbeschreibung
- **Links:** Produkt (Funktionen, Preise, FAQ) · Unternehmen (Über uns, Karriere, Kontakt) · Rechtliches (Datenschutz, Impressum, AGB)
- **Bottom-Bar:** Copyright „© 2026 Azena GmbH" + „Made with ♥ in Deutschland"
- Auf Mobile: 2×2-Grid, dann 1 Spalte

---

## Responsive Breakpoints

| Breakpoint | Verhalten |
|---|---|
| ≥ 1024px | Vollständiges Desktop-Layout |
| 768px–1023px | Features 2 Spalten, Pricing gestapelt, Footer 2×2 |
| < 768px | Alles 1 Spalte, Nav als Hamburger, Hero-Font 38px |

---

## Dateistruktur (Ziel)

```
azena-website.html   ← einzige Output-Datei
```

Alle Assets sind inline (keine Bilder, SVG-Icons als Emoji oder inline SVG).
