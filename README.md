# Graph Paper Notebook

A Hugo blog theme that looks like a spiral-bound notebook with 5mm graph paper:
light-blue squares on white, plus a dark variant (dim blue grid on a navy sheet).
No external font or JS dependencies — just one stylesheet and a tiny inline
script for the dark-mode toggle.

Based on [Notebook](https://github.com/its-ammu/hugo-notebook) by Amuthavarsni Rajkumar.

**Live demo:** <https://beamzer.github.io/hugo-graph-paper-notebook/>

![Graph Paper Notebook screenshot](https://raw.githubusercontent.com/beamzer/hugo-graph-paper-notebook/main/images/screenshot.png)

## Features

- **5mm graph paper** (real `5mm` CSS units) on a notebook sheet lying on a desk
- **Spiral binding** — punched holes and a metal coil every two squares
- **Margin spine navigation** — a sticky vertical nav along a colored margin line
- **Highlighter accents** — links and titles fill with a marker swipe on hover; nav
and tags use a sweeping underline
- **Dark mode** with a toggle, persisted in `localStorage` and applied before paint
(no flash). Honors a configurable default theme.
- **Intro note** on the home page: a square yellow post-it with your name, bio and social links
- **Post cards** with summaries, reading time, tags, and a turned-up page corner
- **System font stack** (matches the OS UI) — no web fonts to download
- **Pagination** on the home page and post/tag lists (Newer / Older)
- **Optional logo** in place of the text title, stuck on the page like a sticker
- Responsive; the spine nav collapses to a top bar on small screens

## How this differs from Notebook

Notebook puts the site on a dotted page with a yellow margin line. Graph Paper
Notebook keeps Notebook's layout and markup but changes the look and adds features:

- **A different page design.** The page is a separate white sheet lying on a desk
  background, instead of a dot grid across the whole window. The sheet has
  light-blue 5mm graph paper, punched holes and a drawn metal spiral binding.
- **A matching dark variant.** A navy sheet with a dim blue grid on a near-black
  desk, with the holes and coil adapted to it.
- **Pagination.** The home page and all list pages are paginated (Notebook lists
  every post on one page), configurable with `pagination.pagerSize`.
- **A post-it intro.** The intro on the home page is a square, canary-yellow
  sticky note instead of a wide white index card.
- **A logo option.** Set `params.logo` to show your logo (PNG, SVG, ...) instead
  of the text site title, slightly tilted like a sticker on the page. Notebook
  only shows the site title as text.
- **A menu fix.** A menu entry for the home page is no longer marked active on
  every page.

## Requirements

Hugo `0.146.0` or newer. The standard edition is enough; the extended edition is
not needed (the stylesheet only goes through `resources.Get | minify | fingerprint`).

## Installation

### As a Hugo Module (recommended)

```sh
hugo mod init github.com/you/your-site
```

```toml
# hugo.toml
[module]
  [[module.imports]]
    path = "github.com/beamzer/hugo-graph-paper-notebook"
```

```sh
hugo mod get -u
```

### As a Git submodule

```sh
git submodule add https://github.com/beamzer/hugo-graph-paper-notebook.git themes/hugo-graph-paper-notebook
```

Then set the theme in your site config:

```toml
theme = "hugo-graph-paper-notebook"
```

## Configuration

A minimal `hugo.toml`:

```toml
baseURL = "https://example.com/"
languageCode = "en"
title = "My Notebook"
theme = "hugo-graph-paper-notebook"

[params]
  description = "Notes on whatever I'm building."
  author = "Your Name"
  defaultTheme = "light"   # "light" or "dark"
  ShowReadingTime = true
  DateFormat = "January 2, 2006"
  favicon = "favicon.ico"
  logo = "images/logo.png"   # optional: shown instead of the site title in the nav

  # Shown on the home intro card
  [params.profileMode]
    subtitle = "Engineer & writer"

  # Social buttons on the home intro card (icon-only: github, linkedin)
  [[params.socialIcons]]
    name = "github"
    url = "https://github.com/your-handle"
  [[params.socialIcons]]
    name = "linkedin"
    url = "https://www.linkedin.com/in/your-handle/"

# Spine navigation. Mark external links with params.external = true.
[[menu.main]]
  identifier = "posts"
  name = "Posts"
  url = "/posts/"
  weight = 15
[[menu.main]]
  identifier = "tags"
  name = "Tags"
  url = "/tags/"
  weight = 20

[markup.goldmark.renderer]
  unsafe = true   # allow inline SVG/HTML illustrations in posts

# Posts per page on the home page and lists (Hugo's default is 10)
[pagination]
  pagerSize = 10
```

### Customizing colors

All colors are CSS variables at the top of `assets/css/notebook.css` (light theme in
`:root`, dark theme in `:root[data-theme="dark"]`). The key knobs:

- `--accent` / `--hl` / `--hl-strong` — highlighter color
- `--margin` — the spine / margin line
- `--paper`, `--ink`, `--card` — surfaces and text
- `--grid` (graph-paper line color) and `--sq` (square size, default `5mm`)
- `--desk` — the background around the notebook (also the color seen through the holes)
- `--rule` (vertical rhythm)

## Writing posts

Posts live under `content/posts/`. Front matter:

```toml
---
title = "My first post"
date = 2026-01-01
tags = ["hugo", "notebook"]
---
```

Tags and reading time appear automatically on cards and the post header.

## License

[MIT](LICENSE) © Amuthavarsni Rajkumar (original Notebook theme), beamzer (Graph Paper Notebook)