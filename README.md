# Bellman Bytes

Personal portfolio and ML experiment log, built with [Jekyll](https://jekyllrb.com) and the [al-folio](https://github.com/alshedivat/al-folio) theme, hosted free on GitHub Pages at <https://bellmanbytes.dev>.

## Write a new experiment post

1. Copy `_templates/experiment-log.md` to `_posts/YYYY-MM-DD-short-title.md`.
2. Put plots in `assets/img/posts/YYYY-MM-DD-short-title/`.
3. Commit and push to `main`. GitHub Actions builds and deploys in about 2 minutes.

Math: use `$$ ... $$` for both inline and display LaTeX.

## Preview locally

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

## Where things live

- About page (home): `_pages/about.md`. Add a photo by putting it in `assets/img/` and setting `profile.image`.
- Projects: one file per project in `_projects/`.
- CV: `_data/cv.yml` (optional PDF via `cv_pdf` in `_pages/cv.md`).
- Social links: `_data/socials.yml`. Site title and settings: `_config.yml`.

The previous Chirpy version of the site is kept on the `chirpy` branch.
