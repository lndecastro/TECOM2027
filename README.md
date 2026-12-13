# Theory of Computation (COT 4420): course book

Jupyter Book 2 (MyST) source for COT 4420 Theory of Computation at Florida Gulf Coast University, by Prof. Leandro Nunes de Castro. The book is built from the course slides and is published to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.

## Build locally

```bash
pip install "jupyter-book>=2"
jupyter-book start      # live preview
jupyter-book build --html
```

## Publishing

In the repository settings, under Pages, set the source to **GitHub Actions**. Every push to `main` then rebuilds and publishes the site.
