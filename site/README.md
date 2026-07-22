# Muslimah Web Design — site rebuild

A static HTML/CSS/JS rebuild of the archived Muslimah Web Design site, using the
scraped copy (tagline, founder bio, services, testimonials) and the real brand
assets (logo, business card, portfolio images).

## Structure

```
index.html          Page markup
css/style.css        All styling (design tokens at the top of the file)
js/script.js         Mobile nav toggle + footer year
assets/               Logo, business card, portfolio images
```

## Running it in VS Code

1. Open this folder in VS Code (`File > Open Folder…`).
2. Install the **Live Server** extension (by Ritwick Dey) if you don't have it.
3. Right-click `index.html` → **Open with Live Server**.

No build step, no dependencies — it's plain HTML/CSS/JS.

## Notes / next steps

- The contact button currently points to a placeholder `mailto:` link — swap in
  the real inbox or a contact form.
- Portfolio and logo images were pulled from the archived site at low/medium
  resolution (they were scraped, not original files) — swap in source files if
  you have higher-res versions.
- One testimonial in the original scraped copy names "Sarah" while it's signed
  "Bev" — kept as-is since that's what the source site had; worth checking
  against the real client quote if you have it.
- Colors were sampled directly from the logo file (`--rose: #c64372`), so
  branding matches what's on the actual business card.
