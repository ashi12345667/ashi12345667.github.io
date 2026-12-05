# Ayushi Vishwakarma — Personal Portfolio

A responsive, single-page portfolio built with HTML, CSS and vanilla JavaScript for GitHub Pages. The design uses a deep-navy panel inside an electric-blue frame, cyan accents, heavy display type and a script accent.

## Files

- `index.html` — page structure and content (icons and project glyphs are defined once in an SVG sprite at the top)
- `styles.css` — theme, layout and responsive rules
- `script.js` — mobile menu, active navigation link, scroll progress bar and footer year

## Page structure

Hero → About → Research interests → Fellowship experience → Selected projects → Technical skills → Academics & leadership → Contact

## Changing the look

All colours and fonts are set at the top of `styles.css` in the `:root` block:

- `--frame` is the blue border around the page and the contact band.
- `--ink-950` to `--ink-800` are the navy backgrounds.
- `--cyan` and `--blue` are the accent colours.
- `--display`, `--script` and `--body` are the fonts (Montserrat, Satisfy and Manrope, loaded from Google Fonts in `index.html`).

## Publish with GitHub Pages

1. Upload `index.html`, `styles.css`, `script.js` and `README.md` directly to the root of the existing `ashi12345667.github.io` repository.
2. Replace the existing files and commit the changes to the `main` branch.
3. In **Settings → Pages**, confirm deployment from `main` and `/ (root)`.
4. Check the repository's **Actions** tab for a successful Pages deployment.

The published site is `https://ashi12345667.github.io/`.

## Before publishing

- Confirm the current CGPA and academic details.
- Verify all contact details intended for public display.
- Add additional project repository links when they are public and ready.
