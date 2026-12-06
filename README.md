# c-dickens.github.io

A small Jekyll site. GitHub Pages builds it from the `master` branch. There is no workflow and no `Gemfile`.

## Change the content

- **About page:** edit `index.md`.
- **Publications:** edit the list in `publications.md`.
- **CV:** replace `assets/pdf/cv.pdf`.
- **New post:** add `_posts/YYYY-MM-DD-title.md` with this header:

  ```yaml
  ---
  title: The title
  date: 2026-01-31 12:00:00
  description: One line that shows below the title.
  math: true   # only if the post has mathematics
  ---
  ```

  With `math: true`, write inline mathematics as `$x$` and display mathematics as `$$x$$` on separate lines.

A post in `_drafts/` is not published. To publish it, move it to `_posts/`.

## Change the design

- `_layouts/default.html` is the one page template.
- `assets/css/main.css` is the one style sheet. The colours are the variables at the top.

## Preview on your computer

Jekyll needs Ruby 3.0 or later. The Ruby 2.6 that macOS supplies cannot install it.

```bash
gem install github-pages
```

```bash
jekyll serve
```
