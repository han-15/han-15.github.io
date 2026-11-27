# han-15.github.io

Personal academic homepage of Shu Han, served by GitHub Pages at <https://han-15.github.io>.

## Editing content

| What | Where |
|---|---|
| Name, email, Google Scholar, GitHub | `_config.yml` → `author` |
| Bio, research interests | `_pages/about.md` |
| Publications | `_data/publications.yml` |
| Research experience, education | `_data/timeline.yml` |
| Images (photo, paper figures, logos) | `images/` |
| Styles | `assets/css/home.css` |

To add a paper, copy an entry in `_data/publications.yml` and put its figure in `images/`.
Write your name as `Shu Han` in `authors` so it gets highlighted; append `*` for equal contribution.

## Running locally

```sh
bundle install
bundle exec jekyll serve --livereload
```

Then open <http://127.0.0.1:4000>.

## Deploying

Push to `main`. GitHub Pages builds the site automatically
(Settings → Pages → Deploy from a branch → `main` / root).
