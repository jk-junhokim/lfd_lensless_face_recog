# LFD Project Page

Project website for **LFD: Lensless Face Detection and Recognition**, served at
<https://jk-junhokim.github.io/lfd_lensless_face_recog/>.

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
- **Links** — arXiv, Code, Request Data, Hugging Face buttons
- **Teaser** — replace `static/images/teaser_placeholder.svg` with a figure or
  swap the `<img>` for a `<video>` (drop the file in `static/videos/`)
- **Abstract / Method** — section text and `static/images/method_placeholder.svg`
- **Figure sections** — Lensless Imaging, Experimental Setup, Dataset
  Characteristics, and the Results ROC rows all pull from
  `static/images/project_page/`. Side-by-side rows use the `.roc-row` /
  `.setup-row` classes in `static/css/index.css`.
- **Video** — uncomment the Video section and set the YouTube embed URL
- **BibTeX** — the `#BibTeX` section

Framework assets under `static/css/` and `static/js/` (Bulma, FontAwesome,
carousel, slider) come from the template and normally need no changes.

## Deployment

Hosted with GitHub Pages. The repo is named `lfd_lensless_face_recog` and lives
under the personal account `jk-junhokim`, which produces the URL
`https://jk-junhokim.github.io/lfd_lensless_face_recog/`.

Enable Pages via: **Settings → Pages → Source: Deploy from a branch →
Branch: `main` / `/ (root)` → Save**.

The companion code repo is `jk-junhokim/lfd-face-recog` (private until release).

The dataset is hosted on Hugging Face at
<https://huggingface.co/datasets/jk-junhokim/lfd-dataset-iccp2026> as a **gated**
dataset — requests are reviewed manually under **Settings → Gated access** on the
dataset page.
