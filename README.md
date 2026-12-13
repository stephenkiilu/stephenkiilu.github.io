# stephenkiilu.github.io

Personal academic website of Stephen Kiilu, Ph.D. student in Cognitive Neuroscience at The University of Texas at Austin.

Live at **https://stephenkiilu.github.io/**

## Structure

| File | What it is |
| --- | --- |
| `index.html` | All page content (about, news, research, publications, talks, teaching, honors, education, contact) |
| `style.css` | Styling (light and dark mode, mobile layout) |
| `images/` | Portrait and favicon |
| `files/Stephen_Kiilu_CV.pdf` | CV, exported from the Overleaf project `stephen_ut_2027` |

## Updating

- **Content:** edit `index.html` and push to `main`. The GitHub Actions workflow in `.github/workflows/publish.yaml` deploys it to GitHub Pages in about a minute.
- **CV:** recompile in Overleaf, download the PDF and replace `files/Stephen_Kiilu_CV.pdf`.
- **Preview locally:** `python3 -m http.server 8000`, then open http://localhost:8000.

There is no build step and no framework.
