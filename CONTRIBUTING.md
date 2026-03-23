# Contributing to Stuff Everybody Knows

Thanks for your interest in contributing! This guide is opinionated by design, but it's also meant to be accurate and useful. Contributions that make it better are very welcome.

## What's helpful

- **Factual corrections** — If something is wrong, outdated, or misleading, please open an issue or PR. Include a source if you can.
- **Sourcing claims** — Many statements in the guide are based on research or industry data. If you can find a good source for an unsourced claim, that's a great contribution.
- **Typos and broken links** — Always welcome.
- **Accessibility improvements** — To the site itself, or to the content of the accessibility chapter.
- **New chapters** — The "stuff I totally skipped" list at the end of the original talk is a roadmap for future chapters. If you want to draft one, open an issue first to discuss scope and approach.

## What's less helpful

- **Style rewrites** — The guide is written in a specific voice. PRs that rewrite passages to sound more formal or more neutral will probably be declined. It's supposed to sound like a person talking to you.
- **Framework/tool advocacy** — The guide deliberately avoids recommending specific frameworks, libraries, or tools. It's about principles, not products.
- **Adding complexity to the site** — The site is intentionally simple (static Astro, vanilla CSS, Markdown content). PRs that add build dependencies, CSS frameworks, or client-side JavaScript will be declined unless there's a compelling reason.

## How to contribute

1. Fork the repo
2. Create a branch (`git checkout -b fix/typo-in-databases`)
3. Make your changes
4. Run `cd site && npm run build` to make sure it builds
5. Open a PR with a clear description of what you changed and why

## Running the site locally

```bash
cd site
npm install
npm run dev
```

The site runs at `http://localhost:4321` by default.

## Content structure

Chapters live in `site/src/content/chapters/` as Markdown files with YAML frontmatter:

```yaml
---
title: Chapter Title
subtitle: A short description shown under the title
order: 1
description: One-line description shown in the table of contents
---
```

Chapters are ordered by the `order` field. If you're adding a new chapter, pick an order number that puts it in the right place and we'll sort out the numbering in review.

## Code of conduct

Be kind. The guide has a whole chapter about not being an asshole — contributors should embody that.
