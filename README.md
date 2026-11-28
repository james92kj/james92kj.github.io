# Bellman Bytes

Personal portfolio and ML experiment log, built with [Jekyll](https://jekyllrb.com) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, hosted free on GitHub Pages at <https://bellmanbytes.dev>.

## Write a new experiment post

1. Copy `_templates/experiment-log.md` to `_posts/YYYY-MM-DD-short-title.md`.
2. Put plots in `assets/img/posts/YYYY-MM-DD-short-title/`.
3. Commit and push to `main`. GitHub Actions builds and deploys in about 2 minutes.

Math: set `math: true` in the post's front matter, then use `$inline$` or `$$ display $$` LaTeX.

## Preview locally

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

## Edit the About page

`_tabs/about.md`. Site title, tagline and links are in `_config.yml`.
