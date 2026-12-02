# williamzhu17.github.io

Personal website. Plain HTML/CSS/JS, no build step — GitHub Pages serves it directly.

## Files
- `index.html` — all content
- `style.css` — styles and light/dark theme tokens (top of file)
- `script.js` — theme toggle
- `assets/William_Zhu_Resume.pdf` — **placeholder**; overwrite with your real resume (keep the same filename)
- `assets/headshot.jpg` — your photo (square works best); then in `index.html` swap the `headshot-placeholder` `<div>` for the commented-out `<img>` right above it

## Filling in placeholders
Anything still to fill in is wrapped in `class="placeholder"` and shows highlighted in amber.
Search `placeholder` in `index.html`, replace the text, and remove the class.

## Local preview
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.
