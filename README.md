# Javier Muinelo Monteagudo

Source for [Javier Muinelo Monteagudo’s blog](https://javiermuinelo.github.io/). Astro builds static HTML from Markdown. The table of contents and section links work without client-side JavaScript.

## Local development

Use Node.js 24 and npm.

```sh
npm install
npm run dev
```

Run `npm run build` and `npm run preview` to check the production site.

## Editing

- Edit the author and bio in [src/site.ts](src/site.ts). Profile links and publications live in [src/pages/index.astro](src/pages/index.astro).
- Keep unfinished work in the ignored `drafts/` directory at the project root. Every Markdown file directly under `src/content/blog/` becomes a post, including future-dated entries. Astro copies everything in `public/` into the site.
- Add each new post as `src/content/blog/your-slug.md`. Its URL will be `/your-slug/`. Use the following front matter, then start the article below it.

```markdown
---
title: My next post
description: A short introduction for the homepage.
pubDate: 2027-01-01
---

Opening paragraph.

## First section
```

The homepage sorts posts by date. Second- and third-level headings appear in the contents list. Put images in `public/your-slug/` and reference them from Markdown with `![Description](/your-slug/figure.svg)`.

## GitHub Pages

The [workflow](.github/workflows/pages.yml) publishes `dist/` from `javiermuinelo/javiermuinelo.github.io` on pushes to `main` or a manual run. The Pages source is **GitHub Actions**.
