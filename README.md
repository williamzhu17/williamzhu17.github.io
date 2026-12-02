# williamzhu17.github.io

Personal website. Plain HTML/CSS/JS, no build step — GitHub Pages serves it directly.

## Files
- `index.html` — all content
- `style.css` — styles and light/dark theme tokens (top of file)
- `script.js` — theme toggle
- `assets/img/` — `headshot.jpg` (square photo), `favicon.svg`
- `assets/docs/william-zhu-resume.pdf` — resume (overwrite to update; the Resume button opens it in a new tab)
- `assets/papers/` — papers and posters, named `<project>-<venue><yy>-<type>.pdf`

## Filling in placeholders
Anything still to fill in is wrapped in `class="placeholder"` (styled like normal text; see `style.css` to highlight).
Search `placeholder` in `index.html`, replace the text, and remove the class.

## Local preview
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.
