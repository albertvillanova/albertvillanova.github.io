# albertvillanova.github.io

[![CI](https://github.com/albertvillanova/albertvillanova.github.io/actions/workflows/ci.yaml/badge.svg)](https://github.com/albertvillanova/albertvillanova.github.io/actions/workflows/ci.yaml)

Source of https://albertvillanova.github.io, built with [Jekyll](https://jekyllrb.com) and the [minima](https://github.com/jekyll/minima) theme.

## Build locally

With the Ruby version in `.ruby-version`:

```shell
bundle install
bundle exec jekyll serve
```

## Write a post

Add a Markdown file named `YYYY-MM-DD-<slug>.md`:

- TIL: in `_posts/til/`, with `category: til`. It is published at `/til/YYYY/MM/DD/<slug>.html`
- Blog post: in `_posts/`, with `category: blog`. It is published at `/blog/YYYY/MM/DD/<slug>.html`

```yaml
---
title: "Title"
description: "One-line summary"
category: til
tags: git github
---
```

The CV is in `_data/resume.yml`, and the other pages in `_pages/`.

## Deploy

CI builds the site in every pull request. Merging to `master` deploys it to the `gh-pages` branch, which GitHub Pages serves.
