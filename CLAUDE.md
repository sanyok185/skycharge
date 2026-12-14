# SkyCharge — training/portfolio website

Fictional company that sells and installs solar systems with battery backup. Based in Lviv, installs across Ukraine. Site language: **English**. Owner of the project: Санчо (talk to him in Ukrainian).

## Мова спілкування
- Спілкуватися з власником **тільки українською**. Російську мову не використовувати ніде: ні у відповідях, ні в назвах діалогів, комітів чи файлів.

## Current state
- `index.html` — the approved home page, exported 1:1 from the Claude Design canvas. Desktop layout, fixed width 1440 px. Inline styles only.
- `assets/` — photos. Hero states and the panel/Briukhovychi photos were generated in Higgsfield; the two small project photos (Zhovkva, Rivne) are colour-graded stock and should be replaced.
- Not done yet: responsive (tablet/mobile), separate pages (Projects, Thank you, Privacy policy), working form.

## Hero animation (CSS only, plays once on load)
Three stacked images with identical composition:
1. `hero-all-dark.jpg` — bottom layer.
2. `hero-all-lit.jpg` — masked by a radial gradient whose radius (`@property --r`) shrinks from the edges to the central house: the blackout spreads inward (~0.6–2.5 s).
3. `hero-ours-lit.jpg` — fades in with a flicker at ~3.1 s: only our house has light.
Then h1, subtitle and button rise in (3.7 / 3.95 / 4.2 s). `prefers-reduced-motion` shows the final frame. Images are positioned `top: -110px; width: 1408px` inside the hero card.

## Approved design decisions (do not change without asking)
- Font: **Manrope** (headings 800, body 400–600). Geist Mono only for tiny labels.
- Palette «Інженерна»: bg `#F8F9FA`, panels `#ECEFF2`, ink `#111418`, muted `#5E6670`, hairlines `#C7D3DE`, accent **warm yellow `#F5B82E`**.
- Accent only as a button fill with ink text (10:1). Never yellow text/icons on light backgrounds.
- Buttons: rectangles, radius 10 px, no arrow icons. Main CTA everywhere: «Get a free estimate».
- Hero headline: «When the power goes out, / yours stays on.» Subtitle ends «Designed and installed across Ukraine.»
- Brand words: calm, self-reliant, honest. One action: request a free estimate.

## Rules from the owner
- Every design decision (palette, fonts, layout changes) must be proposed and approved by him first.
- No stats/number blocks ("300+ homes", "12+ years").
- No orphans: never one word alone on the last line of a heading or paragraph.
- No mono-caps eyebrows above sections, no Lucide-style icon cards, no "pill + arrow" buttons, no dark sections with amber accents — the page must not look like a 2025 landing template.
- Copy: conversational, with contractions (That's, It's, we'll). Avoid triads and slogan-like filler.
- Photos must show all-black monocrystalline panels and Ukrainian-looking private houses, in the same dusk mood as the hero.
- White text on photos must keep contrast ≥ 4.5:1 (no grey overlay — darken the sky in the image instead).
