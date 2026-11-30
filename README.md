# Bellman Bytes

James's portfolio and ML experiment log. A small custom Jekyll site (no theme), hosted free on GitHub Pages. GitHub builds it automatically from the `main` branch.

## Add an experiment

1. Copy `_templates/experiment-log.md` to `_posts/YYYY-MM-DD-short-title.md` and fill it in.
2. Put plots in `assets/img/posts/YYYY-MM-DD-short-title/`.
3. Commit and push to `main`. It's live in about a minute at `/experiments/short-title/`.

Math: keep `math: true` in the front matter and write LaTeX between `$$ ... $$` (inline or on their own lines).

## Update the roadmap

The roadmap at `/roadmap/` is built from one Markdown file per step. It isn't linked from the menu or front page; open it by typing the address. The full manual, with the daily and weekly routine, is at `/manual/` (source: `manual.md`).

- **Add a step:** copy `_templates/roadmap-step.md` to `_roadmap/<subject>/<short-name>.md` and fill it in.
- **Move a step along:** change `status:` in its file to `later`, `doing` or `done`, and update `next_action:` before you stop.
- **Keep an article or résumé bullet visible:** list it under `owes:` with `done: false`. It stays in "pending" until you set `done: true`.
- **Add a subject:** copy `roadmap/kaggle.md`, change `title`, `subject`, `permalink` and `stages`, then add steps in `_roadmap/<subject>/`.

## Where things live

| What | File |
| --- | --- |
| Front page and blog list | `_includes/post-list.html` |
| `/roadmap/` overview | `_includes/roadmap-overview.html` |
| Roadmap subjects and steps | `roadmap/<subject>.md`, `_roadmap/<subject>/` |
| Name, links, site URL | `_config.yml` |
| Menu and page shell, shared by every page | `_layouts/default.html` |
| Colours and fonts | `assets/css/style.css` (variables at the top) |

## Preview locally

```bash
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

Older versions of the site are kept on the `chirpy` and `al-folio` branches.
