---
kind: configuration_system
name: No configuration system — single static HTML file
category: configuration_system
scope:
    - '**'
source_files:
    - index.html
---

This repository contains a single-file, static portfolio website (`index.html`) with no build pipeline, no server-side runtime, and no external configuration files. There is no `config/` directory, no `.env`, YAML/TOML/JSON config files, no application properties, and no code that loads or layers configuration at runtime.

All site content (contact info, project descriptions, social links), styling (CSS custom properties in `:root`), and behavior (typing animation, scroll progress, mobile menu, mailto form) are hardcoded directly into the single HTML document. The only "runtime" values are browser-based session storage used for a local visitor counter simulation, which is not a configuration mechanism.