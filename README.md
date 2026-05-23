# Owo Landing Page — Figma to Code Case Study

**Live site:** [your-username.github.io/owo-landing](https://your-username.github.io/owo-landing)
**Built by:** Nwabu-Nwosu Ngozi
**Time to build:** 4 days
**Stack:** HTML, CSS, vanilla JavaScript (no frameworks, no dependencies)

---

## What This Project Is

This is a coded implementation of a Figma design for Owo, a fictional bold Afrocentric Nigerian fintech brand. The design was created in Figma first, then translated into production-ready HTML and CSS by hand. The goal was to document the decisions made during the handoff — what translated cleanly, what had to be adapted, and why.

This is part of a larger Owo brand system case study. See also:
- [Owo Social Media Content System](../owo-content-system)
- [One Brief, Five Outputs — AI Workflow Case Study](../owo-ai-workflow)

---

## Design to Code: Key Decisions

### Typography
**Figma spec:** Playfair Display 900 for display headings, DM Sans 400/500 for body.
**Code decision:** Loaded both via Google Fonts. Used `clamp()` for fluid font sizes so the hero headline scales from 48px on mobile to 82px on large screens without breakpoints.

```css
font-size: clamp(48px, 7vw, 82px);
```

This was simpler than the Figma approach of setting fixed sizes per breakpoint and produced smoother results across all screen widths.

### Colour System
All five brand colours defined as CSS custom properties at `:root` level. This meant every component could reference `var(--gold)` rather than a hardcoded hex, making the whole palette swappable in one edit.

```css
:root {
  --midnight: #1A0A00;
  --gold:     #E8A838;
  --ember:    #C8791A;
  --cream:    #F5EDD8;
  --deep:     #2C1810;
}
```

### Animations
The hero section uses CSS `@keyframes` with staggered `animation-delay` values to create a top-to-bottom reveal on page load. No JavaScript required.

```css
.hero-title { opacity: 0; animation: fadeUp 0.7s 0.25s forwards; }
.hero-sub   { opacity: 0; animation: fadeUp 0.7s 0.40s forwards; }
```

Starting elements at `opacity: 0` in the stylesheet means there is no flash of unstyled content before the animation runs.

### Decorative Circles
In Figma these were grouped vector shapes with opacity settings. In CSS they became `::before` and `::after` pseudo-elements with `border-radius: 50%` and a thick `border` stroke, keeping the DOM clean with zero extra HTML elements.

### Layout
All major sections use `display: flex` or CSS Grid with `auto-fit` and `minmax()` so the layout is responsive without a single media query in the main flow. Media queries only handle padding/spacing adjustments at mobile widths.

```css
grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
```

### What Did Not Transfer Cleanly
The Figma design included a subtle noise texture overlay on the hero background. This was removed in the coded version because CSS noise filters (`filter: url(#noise)`) have inconsistent browser support and the visual cost was not worth the compatibility risk. The decorative circles provide enough visual texture without it.

---

## File Structure

```
owo-landing/
  index.html     - Full page (HTML + CSS + JS in one file)
  README.md      - This document
```

The entire page is one self-contained HTML file. This is intentional for a portfolio project: easier to share, easier to review, no build step required.

---

## How to Run Locally

```bash
# Clone the repo
git clone https://github.com/your-username/owo-landing.git

# Open in browser (no server needed)
open index.html
```

Or drag `index.html` directly into any browser.

---

## How to Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to Settings > Pages
3. Set source to `main` branch, root folder
4. Your site will be live at `https://your-username.github.io/owo-landing`

---

## Skills Demonstrated

- Figma design interpretation and handoff
- CSS custom properties for scalable design systems
- Fluid typography with `clamp()`
- CSS Grid and Flexbox responsive layout
- CSS animations without JavaScript
- Pseudo-element usage to keep HTML semantic and clean
- Mobile-first responsive design
- Performance-conscious decisions (no frameworks, single file, Google Fonts only)

---

## About the Designer

**Nwabu-Nwosu Ngozi** — Creative Prompt Engineer and Product Designer  
Covenant University, Computer Engineering (GPA 3.86)  
Abuja, Nigeria. Available for remote work worldwide.

ngozinwabunwosu@gmail.com | github.com/PrincessNgozi | linkedin.com/in/ngozi-nwabu-nwosu-047a2a261
