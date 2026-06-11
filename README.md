# LFD Project Page

Project website for **LFD: Lensless Face Detection and Recognition**, served at
<https://lfd-lensless-face-recog.github.io/>.

Built on the [Nerfies](https://github.com/nerfies/nerfies.github.io) project
page template (Bulma + FontAwesome), which is licensed CC BY-SA 4.0.

## Local preview

It is a static site — just open `index.html`, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Customizing

Everything to edit lives in `index.html`, marked with `TODO` / `CHANGE_ME`:

- **Title / authors / affiliations** — top hero section
- **Links** — Paper, arXiv, Code, Data buttons (set the GitHub code repo URL)
- **Teaser** — replace `static/images/teaser_placeholder.svg` with a figure or
  swap the `<img>` for a `<video>` (drop the file in `static/videos/`)
- **Abstract / Method** — section text and `static/images/method_placeholder.svg`
- **Video** — uncomment the Video section and set the YouTube embed URL
- **BibTeX** — the `#BibTeX` section

Framework assets under `static/css/` and `static/js/` (Bulma, FontAwesome,
carousel, slider) come from the template and normally need no changes.

## Deployment

Hosted with GitHub Pages from the `main` branch root of this repository. The
repo must be named `lfd-lensless-face-recog.github.io` and live under a GitHub
user or organization named `lfd-lensless-face-recog` for the bare
`https://lfd-lensless-face-recog.github.io/` URL.
