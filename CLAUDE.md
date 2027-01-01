# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Website of the SAMADHI Hub, a research group at Stockholm University led by Professor Robert Johansson. Built with [Hugo](https://gohugo.io/) and the [Hextra](https://github.com/imfing/hextra) theme.

- Live site: https://samadhihub.org (domain and DNS at Loopia, site on Netlify). https://samadhihub.netlify.app redirects there
- **This repository is public.** Do not commit unpublished research, drafts or personal details.
- Open tasks are in `TODO.local.md`, which exists only on Robert's Mac and is not in Git. Read it at the start of a session if it is there, and keep it up to date.

## Commands

```bash
# After a fresh clone: download the theme
git submodule update --init --recursive

# Local preview at http://localhost:1313/
hugo server -D

# Preview reachable from other devices over Tailscale (e.g. an iPad)
hugo server -D --bind $(tailscale ip -4) --baseURL http://$(tailscale ip -4)
```

## Structure

- **hugo.yaml**: site settings and menu
- **content/_index.md**: front page. Mixes text with Hextra shortcodes and HTML for the heading and the three research cards
- **content/research.md**, **content/people.md**, **content/collaborations.md**, **content/thesis-projects.md**: plain Markdown pages
- **assets/css/custom.css**: own styling on top of the theme
- **i18n/en.yaml**: footer text, with copyright and contact address
- **static/images/**: the logo as SVG. `logo.svg` is the full round logo (front page; CSS inverts it in dark mode). `logo-mark.svg` and `logo-mark-dark.svg` are the seated figure alone (menu bar, set in `hugo.yaml`)
- **SAMADHI logo with water.svg**: the original logo, for print, slides and new versions. **SAMADHI logo with water inverted.svg** is the same with black and white swapped, for dark backgrounds. Neither is used by the site; the files in `static/images/` were traced from a PNG of it
- **static/**: browser tab and home screen icons, made from the seated figure. They also replace Hextra's own icons, so do not delete them
- **netlify.toml**: build settings
- **themes/hextra/**: Git submodule locked to v0.13.1. Do not edit it directly, and update it only on purpose, since Hextra changes between versions

Site search is switched off in `hugo.yaml` (`params.search.enable`) until there are more pages.

## Publishing

Pushing to `main` publishes the site: Netlify builds it and it is live within a minute or two. Check the live site afterwards. If it has not updated, look at **Deploys** on https://app.netlify.com.

- Keep `HUGO_VERSION` in `netlify.toml`. Without it Netlify has no Hugo and the deploy fails with `hugo: command not found`. Keep it the same as the local version (`hugo version`), so the preview matches the live site.
- The build uses Netlify's `$URL` as the base address, so links follow the site's main address on Netlify. After changing the main domain, run **Trigger deploy** once.
- The repository must stay public: Netlify only builds private repositories owned by an organization on its Pro plan.
