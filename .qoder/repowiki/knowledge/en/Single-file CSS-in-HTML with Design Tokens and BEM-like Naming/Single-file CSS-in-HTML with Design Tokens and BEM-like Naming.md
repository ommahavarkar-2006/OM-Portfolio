---
kind: frontend_style
name: Single-file CSS-in-HTML with Design Tokens and BEM-like Naming
category: frontend_style
scope:
    - '**'
source_files:
    - index.html
---

The portfolio uses a single-page, zero-build approach: all styling lives in one <style> block inside index.html. There is no CSS framework, SCSS pipeline, Tailwind, or component library — the entire visual system is hand-authored vanilla CSS.

Design tokens are centralized in a :root block that defines a warm, nature-inspired palette (--primary: #3E5C4A, --accent: #A67C52, --bg: #F8F4EC) plus semantic spacing, radius, shadow, and font variables. Every color, size, and typeface reference goes through these tokens, making theme changes a single-edit operation.

CSS methodology follows a BEM-ish convention without a preprocessor: top-level sections use section-scoped classes (hero, about, skills-grid, project-card, cert-card, contact-form, etc.), while shared UI primitives live at the root level (btn, btn-primary, btn-outline, btn-ghost, eyebrow, section-title, section-sub, container). This keeps the file flat but still readable.

Typography pulls two Google Fonts via <link> — Poppins for display headings and Inter for body text — and exposes them as --ff-display / --ff-body tokens. Headings use tight letter-spacing and clamp-based fluid sizing; body text defaults to 1.02rem with 1.6 line-height.

Layout strategy is modern CSS Grid + Flexbox throughout. The page is organized into full-width <section> blocks with a centered .container (max-width 1180px). Cards, grids, and hero layouts rely on grid-template-columns with fractional units rather than floats or frameworks.

Responsive behavior is handled by two breakpoints (980px and 600px) that collapse multi-column grids to single columns, hide the desktop nav in favor of a slide-in .mobile-panel, and tighten padding/spacing. A prefers-reduced-motion media query disables animations for accessibility.

Visual style emphasizes glassmorphism (backdrop-filter blur, semi-transparent backgrounds), soft layered shadows (--shadow-sm/md/lg), rounded corners (--radius: 16px, --radius-lg: 24px), and subtle gradient accents on avatar rings, project visuals, and buttons. Floating decorative blobs and a scroll progress bar add motion without heavy libraries.

Icons and assets come from Font Awesome 6.5.1 loaded via CDN; there are no local icon fonts or SVG sprites. Images (GitHub stats, contribution graph) are hotlinked from third-party services.

Interactivity (scroll progress, navbar shrink, reveal-on-scroll via IntersectionObserver, typing animation, mobile menu toggle, back-to-top button, mailto form handler) is implemented in an inline <script> at the bottom of the same file — no JS build step or module bundler.