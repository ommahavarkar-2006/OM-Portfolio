---
kind: logging_system
name: No logging system — static portfolio with no runtime logging
category: logging_system
scope:
    - '**'
source_files:
    - index.html
---

This repository is a single-file, static HTML portfolio (index.html) with embedded CSS and vanilla JavaScript. It contains no server-side code, no build tooling, and no logging framework or structured logging infrastructure. The only console output present would be the browser's developer console via `console.log`/`console.error`, but none of those calls exist in the source either. All interactivity (scroll progress, mobile menu, typing animation, form-to-mailto, visitor counter) runs purely client-side without emitting logs. Consequently, there are no log levels, no structured fields, no sinks, and no conventions to document.