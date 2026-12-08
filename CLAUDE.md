# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Website of Making Moon Machines, hosted on GitHub Pages at makingmoonmachines.com. Every push to `main` deploys `public/` through `.github/workflows/deploy.yml`. The custom domain is set in the repository's Pages settings, so no `CNAME` file is needed.

## Commands

Serve locally at http://localhost:8000 (`.claude/launch.json` defines the same server as `site`):

```bash
python3 -m http.server 8000 --directory public
```

There is no build step, linter or test suite.

## Constraints

- HTML and CSS only; add JavaScript only when something can't be done without it.
- The design is basic, simple and elegant.
- The owner supplies the content. Don't invent copy, projects or contact details to fill space.

## Structure

- `public/` is the web root and is deployed as is. Anything that shouldn't be public stays outside it.
- Colors, font stack, gutter, text width and logo size are custom properties on `:root` in `public/styles.css`. Dark mode only redefines the colors, through `prefers-color-scheme`.
- There is no logo yet. The empty `.logo` div in the header reserves its space on purpose; the logo goes inside it. Until then the name is set as text on two lines: "Making" / "Moon Machines".
- The favicon is an empty `data:,` placeholder until there is a logo.
- Each project has its own folder, `public/<project>/index.html`, linked from the "Projects" list on the main page. Links between pages are relative. The header and footer are repeated by hand in every page.
- Main page sections are `<section>` elements starting with an `<h2>`; the CSS indents everything else in them under the title. New sections should follow this.
- `public/charsheet/privacy-policy/` is a copy of `docs/privacy_policy.md` in the separate `char_dashboard` repository, with one deliberate difference: here the app is "by Making Moon Machines". Keep that when copying over changes.
