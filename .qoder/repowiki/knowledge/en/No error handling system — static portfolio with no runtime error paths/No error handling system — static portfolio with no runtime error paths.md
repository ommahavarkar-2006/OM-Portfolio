---
kind: error_handling
name: No error handling system — static portfolio with no runtime error paths
category: error_handling
scope:
    - '**'
source_files:
    - index.html
---

This repository is a single-file, static HTML portfolio (index.html) with no backend, no server-side code, and no JavaScript framework. It contains no error-handling infrastructure: there are no error types, sentinel errors, panic/recover patterns, middleware, or centralized error utilities. The only user-facing error-adjacent behavior is a contact form that builds a mailto link and shows a success banner; if the browser cannot open the mail client, no fallback or error message is presented. There are no try/catch blocks, no unhandled-rejection listeners, no network request wrappers, and no logging or alerting. Consequently, this category does not apply to the project.