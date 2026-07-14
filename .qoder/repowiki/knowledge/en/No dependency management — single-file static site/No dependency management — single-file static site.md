---
kind: dependency_management
name: No dependency management — single-file static site
category: dependency_management
scope:
    - '**'
source_files:
    - index.html
---

This repository contains a single-file, static portfolio website (`index.html`) with no build tooling, package manager, or dependency manifest. All third-party assets are loaded at runtime via CDN links directly in the HTML:
- Google Fonts (Poppins, Inter) via `fonts.googleapis.com` and `fonts.gstatic.com`
- Font Awesome 6.5.1 icons via `cdnjs.cloudflare.com`
- GitHub contribution graph via `ghchart.rshah.org`
- GitHub stats image via `github-readme-stats.vercel.app`

There is no `package.json`, `go.mod`, `requirements.txt`, `vendor/` directory, lockfile, private registry configuration, or any other dependency-management artifact anywhere in the repository. The site has zero local dependencies and requires no installation or build step.