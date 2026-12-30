---
layout: page
title: Manual
permalink: /manual/
lead: How to drive the roadmap day to day, and how to change it.
---

## The idea

The roadmap has three levels.

- A **subject** is something you're learning or building, such as KV cache or Kaggle programming.
- A **section** is a part of a subject. Sections appear in the order you list them.
- A **step** is one thing to do: a reading, an exercise, an experiment or a work contribution. Each step is its own page, and that page holds everything for it: the question, the material, your attempts and the final solution.

Everything on the roadmap is drawn from the steps. You never edit the roadmap page directly.

The roadmap isn't linked from the menu, which shows only About and Blog, or from the front page. Open it by typing its address: `james92kj.github.io/roadmap/`. Bookmark it. Search engines are asked not to list it, but anyone who has the address can still open it.

| What you see | Where it comes from |
| --- | --- |
| A card under Current tracks | A subject with `current: true` |
| "Left off at" on a card | The step in that subject with `status: doing` |
| "Up next" on a card | When no step is in progress, the first step that isn't done |
| The blue Next note | That step's `next_action` line |
| A row under Pending | A step with `status: doing`, or an `owes` item with `done: false` |
| A tick on a roadmap | A step with `status: done` |

## Each time you sit down

1. Open `james92kj.github.io/roadmap/` and pick a card.
2. Press **Continue** (or **Start**). You land on the exact step.
3. Read the Next note and your "Where I stopped" lines, then work.
4. Before you stop, update the step. The next section says how.

## Before you stop

This habit is what makes the next session start quickly. It takes two minutes.

On the step's page, press **Edit on GitHub** and change three things:

- **`status:`** set it to `doing` if you started, or `done` if you finished.
- **`next_action:`** one line saying the first thing to do next time.
- **The notes:** add what you tried under Attempts, and update "Where I stopped".

Press **Commit changes**. The site updates in about a minute.

When you finish a step, write the final solution or explanation into its notes before you set `status: done`. A done step with nothing attached is not evidence of anything.

## Once a week

The weekly question is: what did I do, and how do I turn it into results?

1. **Look at Pending.** For each step in progress, either finish it or rewrite its `next_action` so it is still true.
2. **Look at what you finished this week.** For each done step, decide whether it should become something you can show: an article, or a résumé bullet. If so, add it under `owes` on that step. It now stays in Pending.
3. **Clear one owed item.** Write the article as a blog post, or add the bullet to your résumé. Then set `done: true` on that `owes` item.
4. **Choose next week's tracks.** Set `current: true` on the subjects you will work on, and `current: false` on the rest.

## Three ways to make a change

- **In the browser.** Every step page has an Edit on GitHub link. This works from a phone. To change a subject, or to add a file, open the repository on GitHub.
- **On your Mac.** Edit the files in your local copy of the repository, commit, and push to `main`.
- **Through Claude Code.** Say what changed in plain words, such as "mark the KV cache reading done and add two exercises", and it edits the files and pushes.

Every change goes live about a minute after it reaches `main`. If a page looks unchanged, hard refresh it.

## Recipes

### Add a step

Create a file at `_roadmap/<subject>/<short-name>.md`. The quickest start is to copy `_templates/roadmap-step.md`.

On GitHub, choose Add file, then Create new file, and type the whole path, folder included. GitHub creates the folder if it doesn't exist yet.

```yaml
---
title: "Exercise: add a KV cache to a small decoder"
subject: kv-cache
stage: "Basics"
order: 1
kind: exercise
status: later
next_action:
---

## What to do

## Material

## Attempts

## Final solution
```

`subject` must match the `subject:` line in the subject's file, and `stage` must match one of its sections exactly. Otherwise the step will not appear on the roadmap.

### Add a section to a subject

Open `roadmap/<subject>.md` and add the name under `stages:`. The order here is the order on the page.

```yaml
stages:
  - "Basics"
  - "Paged caches"
```

### Add a subject

Copy `roadmap/kaggle.md` to `roadmap/<new-subject>.md`. Change `title`, `subject`, `order`, `permalink` and `stages`. Its steps then go in `_roadmap/<new-subject>/`.

### Add a research paper

The Research papers page is a list of papers. Click a paper to open its own page. That page holds the notes for the paper, then every question and exercise for it.

1. In `roadmap/research-papers.md`, add the paper's title under `stages:`, in quotes. This puts the paper in the list.
2. Copy `_templates/paper-reading.md` to `_roadmap/research-papers/<short-name>-read.md`. Fill in the title, the section name and the link to the paper. This file is the paper's page.

To add notes for a paper, open its page, press **Edit on GitHub** and write under `## Notes`.

```yaml
stages:
  - "Attention Is All You Need"
```

### Add a question to a paper

Copy `_templates/paper-question.md` to `_roadmap/research-papers/<short-name>-q1.md`, then `-q2`, `-q3` and so on. Set `stage` to the paper's section name, and `order` to 2 for the first question, 3 for the next.

The question shows up on the paper's page by itself. Each question gets its own page, so you can open the next unanswered one, work on it, and keep the answer with it. For an exercise, name the file `<short-name>-ex1.md` and set `kind: exercise`; it is listed under Exercises on the paper's page. Set `status: doing` on the question you're working on, and its card on the roadmap page will take you straight back to it.

### Discuss an article

Discussions holds one page per article you've read, where you explain it in your own words.

Copy `_templates/discussion.md` to `_roadmap/discussions/<short-name>.md`. Fill in the title and link, and set `order` to the next number in the list.

Set `status: doing` while you're writing it, so it sits in Pending and on the Discussions card, and `status: done` once the write-up exists. If a discussion should later become a blog post, add it under `owes` with `kind: article`.

### Pause or resume a subject

In the subject's file, set `current: false` to take its card off Current tracks. It stays under All roadmaps. Set `current: true` to bring it back.

### Keep an article or résumé bullet visible

Add it to the step it came from. It stays in Pending until you set `done: true`, even after the step itself is done.

```yaml
owes:
  - kind: article
    title: KV cache explained
    done: false
```

### Log an experiment

Make one step per run, with `kind: experiment` and these headings in the notes:

```markdown
## Notebook

## Why this run

## What I checked myself

## Result

## Follow-up
```

Fill in "What I checked myself" before you trust a result, above all when AI ran the notebook for you.

### Log a work contribution

Make a step with `kind: contribution` and these headings: The problem, My contribution, What changed, Proof. Add an `owes` item with `kind: résumé bullet` so the bullet stays in Pending until it is on your résumé.

This site is public. Leave out internal names, figures and anything else your employer would not want published.

### Write a blog post

Copy `_templates/experiment-log.md` to `_posts/YYYY-MM-DD-short-title.md` and fill it in. It appears under Blog at `/experiments/short-title/`.

### Use math and code in notes

Add `math: true` to the step's fields and write LaTeX between double dollar signs. Put code in fenced blocks with the language name after the opening fence.

## Step fields

| Field | Values | What it does |
| --- | --- | --- |
| `title` | Text in quotes | The name shown everywhere |
| `subject` | A subject's id | Which roadmap the step belongs to |
| `stage` | A section name | Which section it sits in |
| `order` | A number | Its position inside the section |
| `kind` | `reading`, `exercise`, `question`, `discussion`, `experiment`, `contribution` | The label on the step and in Pending |
| `status` | `later`, `doing`, `done` | The mark on the roadmap; `doing` also puts it in Pending |
| `next_action` | One line | The blue Next note |
| `owes` | A list of `kind`, `title`, `done` | Outputs still owed from this step |
| `math` | `true` | Turns on math rendering for the page |
| `article` | `true` | Lays the step's notes out like a blog post: larger text, a contents list, figures and callouts |

## Rules that keep it working

- **One step in progress per subject.** A card shows a single "Left off at", so a second `doing` step in the same subject is hidden from the card.
- **Never name a field `next`.** The site builder reserves that word. Use `next_action`.
- **Put quotes around any title or section name that contains a colon.**
- **`subject` and `stage` must match exactly,** capital letters included.
- **Save the solution before marking a step done.**
- **Remember the site is public.**

## Where things live

| What | Where |
| --- | --- |
| Steps | `_roadmap/<subject>/` |
| Subjects and their sections | `roadmap/<subject>.md` |
| Blog posts | `_posts/` |
| Starter files to copy | `_templates/` |
| This manual | `manual.md` |
| Roadmap page content | `_includes/roadmap-overview.html` |
| Front page and blog list | `_includes/post-list.html` |
| Menu and page shell | `_layouts/default.html` |
| Colours and fonts | `assets/css/style.css` |
