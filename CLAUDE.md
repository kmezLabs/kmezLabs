# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

A static page that describes kmezLabs and links to the GitHub Pages sites of the other kmezLabs repos. The whole site is `index.html`, with its CSS inline. There's no build, lint or test step. To preview it, open the file in a browser. Each sibling gets one `<section>` with a paragraph and a link, so adding a project means adding a section.

## Sibling projects (the page links to these)

Their repos are checked out next to this one, in `../`:

- **kmezBooks** (`../kmezBooks`): double-entry bookkeeping for small US businesses, as a standalone Chrome PWA. Each company's books are an encrypted folder on the user's own disk. Site: https://kmezlabs.github.io/kmezBooks/
- **kmezCAM** (`../kmezCAM`): free, open-source CAM for CNC routers that runs in the browser. It does 2D design, toolpaths, 3D simulation and G-code export, with no install and no account. It will live at https://kmezlabs.github.io/kmezCAM/ (the user guide at `/guide/` and the reference manual at `/reference/`). That site isn't live yet: the repo is private and is deployed only when a release is published. Until then the page shows "Coming soon" instead of a link. Once the site loads, swap the badge back for a link.

To describe these projects on the page, take the wording and status from each sibling's README.md, and keep the page in step when those READMEs change.

## Hosting

- Remote: `https://github.com/kmezLabs/kmezLabs.git`. The default branch is `develop`.
- With this repo name, GitHub Pages serves the site at `https://kmezlabs.github.io/kmezLabs/`, so it is a project site and not the org root. Links and asset paths must work under that `/kmezLabs/` base path. Serving the site at `https://kmezlabs.github.io/` would mean renaming the repo to `kmezLabs.github.io`.
