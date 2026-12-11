# SQL Mistakes

Every wrong attempt at a SQL problem: what was written, why it failed, the fix, and the rule to remember. Each problem keeps the screenshots of its attempts.

**Site:** https://joelraj18.github.io/sql-mistakes/

## How it's organized

| Path | What it holds |
|------|---------------|
| `_problems/` | One file per problem, named by its number, like `0181-employees-earning-more-than-their-managers.md`. The front matter holds the attempts (query, verdict, error, screenshot, mistakes) and the solution. The body holds the problem statement. |
| `assets/images/problems/NNNN/` | Screenshots for problem NNNN: `attempt-N.webp` for each attempt, plus any extra shots of an attempt. |
| `_data/mistake_types.yml` | The kinds of mistake, each with the rule that prevents it. Every mistake in a problem points at one of these, which is how the site counts repeats. |
| `_data/references.yml`, `_data/joins.yml` | Reference material problems can show, like the join diagram. |
| `_layouts/`, `_includes/` | Templates: the page shell, the problem page, an attempt card, the join diagram. |
| `index.html`, `mistakes.html` | The home page (problems, most frequent mistakes) and the mistake patterns page. |
| `assets/css/site.css` | All styles, light and dark. |

GitHub Pages builds the site with Jekyll from `main`, so there's no build step to run.

## Adding a problem

1. Copy `_templates/problem.md` to `_problems/NNNN-problem-slug.md`.
2. Save the screenshots as `assets/images/problems/NNNN/attempt-1.webp`, `attempt-2.webp`, and so on, at 2000 × 1293 pixels. Extra shots of one attempt, like a second run of the same query, get a name such as `attempt-2-run-again.webp` and go under that attempt's `more_screenshots`.
3. Fill in the front matter. Give each mistake a `type` from `_data/mistake_types.yml`, and add a new type there if none fits.

## Previewing locally

With Ruby installed:

```bash
bundle install
```

```bash
bundle exec jekyll serve
```

Then open http://localhost:4000/sql-mistakes/.
