# Luxe Cultura

Independent editorial on luxury style, thoughtful gifting and the culture of well-made things. Published at <https://luxecultura.com>.

## Stack

- Jekyll 3.10 on GitHub Pages
- **Minima 2.5.2** (the GitHub Pages default theme) with a custom editorial layer
- Plugins: `jekyll-seo-tag`, `jekyll-sitemap`, `jekyll-feed`

Minima is used as the structural base. The design is replaced in `assets/main.scss` and `_sass/_luxe.scss`, with small overrides in `_includes/head.html`, `_includes/header.html` and `_includes/footer.html`. No gem is vendored and no remote theme is required, so GitHub Pages can build the site with its default toolchain.

## Local development

Ruby 3.x and Bundler are required.

```bash
bundle install
bundle exec jekyll serve
```

The site runs at <http://localhost:4000>.

## Site structure

| Path | Purpose |
| --- | --- |
| `/` | Home: hero, topic cards and latest posts |
| `/blog/` | All posts |
| `/style/` | Style guides |
| `/gifts/` | Gift guides |
| `/culture/` | Culture essays |
| `/about/` | About the site and author |
| `/contact/` | Contact form |
| `/disclosure/` | Affiliate disclosure |
| `/privacy/` | Privacy policy |
| `/terms/` | Terms of use |
| `/404.html` | Not found page |

## Writing a post

Create a file in `_posts` named `YYYY-MM-DD-slug.md`:

```yaml
---
layout: post
title: "Your title"
date: 2026-12-03 09:00:00 +0530
author: Arvind Sharma
description: "Used for search results and social previews."
---

Your content in Markdown.
```

`layout: post` and `author: Arvind Sharma` are already set as defaults in `_config.yml`. Posts are published at `/blog/<slug>/`.

## Contact form

The contact page uses [Formspree](https://formspree.io) and needs no server code. To turn it on:

1. Create a free Formspree account and a new form.
2. Copy the endpoint, which looks like `https://formspree.io/f/abcdwxyz`.
3. Paste it into `contact_form_endpoint` in `_config.yml`.
4. Submit a test message and confirm it arrives.

Until the endpoint is set, the contact page shows a short “form is being set up” notice instead of a broken form. No email address is published on the site.

## Images

- `assets/img/og-default.png` — 1200×630 social preview used by `jekyll-seo-tag`.
- `assets/img/favicon.svg` — LC monogram favicon.

The site uses typography and colour instead of stock photography of specific products, so it never implies the author has handled an item he has not.

## Design notes

- Type: Fraunces (headings) and Inter (body), loaded from Google Fonts.
- Palette: warm paper `#faf7f2`, ink `#1d1a17`, accent `#9a7746`.
- To change the palette or type, edit the variables at the top of `assets/main.scss` and `_sass/_luxe.scss`.

## Deployment

Push to the `main` (or `master`) branch. In the repository settings, set **Pages → Source** to the branch and root folder. `CNAME` already points to `luxecultura.com`.

## Editorial rules

- No fake credentials, author names or “expert” titles.
- No authentication or valuation claims.
- Affiliate links are disclosed on every post and on `/disclosure/`.
- Prices and policies change; guides say so and point readers to the seller for current details.
