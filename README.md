# Saif Ali Khan – Cartoon-Style Portfolio

Modern, playful, minimal portfolio built with **Tailwind CSS v4 + daisyUI 5**. Uses a custom light theme (`saiftoon`) plus dark fallback (`synthwave`). No heavy JS framework – just semantic HTML, utility classes, and a sprinkle of progressive enhancement. Themes now persist using `localStorage` and are applied early to avoid a flash of the default light theme.

## Tech Stack

- Tailwind CSS v4 (via `@tailwindcss/cli`)
- daisyUI 5 (component classes & theming)
- Custom daisyUI theme defined in `src/input.css`
- Vanilla JavaScript (`scripts/main.js`) for navigation highlights, theme persistence & active nav state

## Project Structure

```text
index.html          # All portfolio sections + hero + theme toggle + FAB actions
src/input.css       # Tailwind + daisyUI plugin + custom theme + tiny utilities
src/output.css      # Generated stylesheet (do not edit manually)
asset/script.js     # Small enhancements (time, active nav, view transitions)
data.txt            # Raw content reference source
package.json        # Build script for Tailwind
```

## Getting Started

```bash
npm install
npm run build:css   # Watches and rebuilds src/output.css
```

Open `index.html` directly (VS Code Live Preview / any static server). The dark theme toggle uses a daisyUI `theme-controller` checkbox.

### Theme Persistence

The theme toggle stores the current theme (`light` or `dark`) in `localStorage`. An inline script in the `<head>` applies the saved theme **before CSS loads** to prevent a flash of the default theme. If you remove that inline script you'll still get persistence, but you may see a brief flicker on reload.

Relevant code:

`index.html` (inline `<script>` before stylesheet) and `scripts/main.js` (syncs checkbox + updates storage).

## Custom Theme

The theme lives inside `@plugin "daisyui/theme"` in `src/input.css`. Adjust OKLCH color variables or radii for a different feel.

Key variables:

- `--color-primary` (violet accent)
- `--color-secondary` (mint teal)
- `--color-accent` (sunny orange)
- `--radius-*` values for rounded cartoon edges

## Editing Content

- Hero text: inside `<section id="top">`
- Sections: `#about`, `#experience`, `#skills`, `#projects`, `#achievements`, `#contact`
- Add/remove project cards inside the `.carousel`
- Skills are simple `<span class="badge">` elements

## Accessibility & UX

- Semantic landmarks (header, sections, footer)
- Alt text for images
- Focus-friendly navigation & smooth scroll
- Color contrast via theme `*-content` variables

## Deployment

Any static host (GitHub Pages, Netlify, Vercel). Ensure `src/output.css` is built before pushing. Optional: add a GitHub Action to run `npm run build:css` on release.

## Future Enhancements (Ideas)

- Form backend (Formspree / API)
- Add real social/profile links
- Project filtering using daisyUI `filter` component
- Lazy-loaded images
- Add Open Graph + Twitter meta tags

## License

Content © 2025 Saif Ali Khan. Personal content is proprietary; structure & non-personal code may be reused with attribution.
