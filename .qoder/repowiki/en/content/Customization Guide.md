# Customization Guide

<cite>
**Referenced Files in This Document**
- [index.html](file://index.html)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This guide explains how to customize a single-file portfolio website. You will learn how to:
- Modify the CSS custom properties system (colors, fonts, spacing, shadows) for new themes
- Update personal information (name, title, bio, contact details)
- Add skill categories, update project descriptions, and modify certifications
- Integrate additional social media links
- Apply practical examples for common scenarios like changing color schemes, adding sections, updating images, and modifying typography
- Maintain performance and best practices while editing a single-file site

## Project Structure
The site is implemented as a single HTML file with embedded styles and scripts. Key areas include:
- Head section with metadata, Open Graph tags, favicon, external fonts, and icons
- Embedded CSS including a :root theme block and responsive rules
- Body content organized into semantic sections (hero, about, skills, projects, certifications, education, achievements, GitHub stats, contact, footer)
- Inline JavaScript for scroll progress, mobile menu, typing animation, reveal-on-scroll, visitor counter, resume button behavior, and mailto form handling

```mermaid
graph TB
A["index.html"] --> B["Head<br/>Metadata, Fonts, Icons"]
A --> C["Styles<br/>CSS + :root variables"]
A --> D["Body Sections<br/>Hero, About, Skills, Projects,<br/>Certs, Education, Achievements,<br/>GitHub, Contact, Footer"]
A --> E["Scripts<br/>Scroll, Menu, Typing, Reveal,<br/>Counter, Resume, Mailto"]
```

**Diagram sources**
- [index.html:1-24](file://index.html#L1-L24)
- [index.html:25-659](file://index.html#L25-L659)
- [index.html:660-1166](file://index.html#L660-L1166)

**Section sources**
- [index.html:1-24](file://index.html#L1-L24)
- [index.html:25-659](file://index.html#L25-L659)
- [index.html:660-1166](file://index.html#L660-L1166)

## Core Components
- Theme system via CSS custom properties in :root
- Section-based layout using semantic HTML elements
- Responsive design with media queries
- Interactive behaviors via lightweight JavaScript

Key customization entry points:
- Colors, fonts, spacing, and shadows are centralized in :root
- Personal info appears in multiple places: page title, hero text, about section, contact card, and footer
- Social links appear in hero, contact, and footer
- Dynamic content includes typing roles, GitHub stats URLs, and visitor counter baseline

**Section sources**
- [index.html:25-44](file://index.html#L25-L44)
- [index.html:660-734](file://index.html#L660-L734)
- [index.html:736-765](file://index.html#L736-L765)
- [index.html:975-1034](file://index.html#L975-L1034)
- [index.html:1036-1052](file://index.html#L1036-L1052)
- [index.html:1056-1162](file://index.html#L1056-L1162)

## Architecture Overview
The site follows a simple, flat architecture:
- Single HTML document
- Internal CSS for styling and theming
- Minimal inline JS for UI interactions
- External resources for fonts and icons

```mermaid
graph TB
subgraph "External Resources"
F["Google Fonts"]
I["Font Awesome"]
end
subgraph "Single File App"
H["HTML Structure"]
S["Embedded CSS<br/>+ :root theme"]
J["Inline Scripts"]
end
F --> H
I --> H
H --> S
H --> J
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### CSS Custom Properties System (:root)
The :root selector defines all theme tokens used across the site. Change these values to create custom themes without touching individual component styles.

What you can customize:
- Backgrounds: --bg, --bg-secondary, --card
- Brand colors: --primary, --primary-dark, --accent, --accent-soft
- Text: --text, --text-secondary
- Borders and shadows: --border, --shadow-sm, --shadow-md, --shadow-lg
- Radius: --radius, --radius-lg
- Typography: --ff-display, --ff-body

How it affects the site:
- Body background and text colors use --bg and --text
- Buttons, badges, and accents use --primary and --accent
- Cards and containers use --card and borders/shadows
- Headings and body fonts use --ff-display and --ff-body

Practical example: Create a dark theme
- Set --bg to a dark value
- Set --bg-secondary and --card to slightly lighter dark values
- Adjust --text and --text-secondary for contrast
- Choose a light accent for visibility
- Keep shadow colors low-opacity to avoid harsh glows on dark backgrounds

Practical example: Change brand palette
- Swap --primary and --accent to your brand colors
- Ensure sufficient contrast between --text and --bg
- Verify buttons and links remain readable

Typography updates:
- Replace font families by updating --ff-display and --ff-body
- Ensure the chosen fonts are loaded in the head

Spacing and radius:
- Increase/decrease --radius or --radius-lg to change card corner roundness
- Adjust global padding in section rules if needed

Shadows:
- Tune shadow opacity and spread to match your brand feel

**Section sources**
- [index.html:25-44](file://index.html#L25-L44)
- [index.html:46-106](file://index.html#L46-L106)
- [index.html:177-200](file://index.html#L177-L200)
- [index.html:370-401](file://index.html#L370-L401)
- [index.html:402-428](file://index.html#L402-L428)
- [index.html:473-494](file://index.html#L473-L494)

### Updating Personal Information
Where to edit:
- Page title and meta description in the head
- Hero headline and lede paragraph
- About section paragraphs and tags
- Contact card email, phone, location, LinkedIn, GitHub
- Footer logo and copyright year
- Resume download button link

Step-by-step:
1. Update the page title and meta description near the top of the file
2. Edit the hero headline and introductory paragraph
3. Revise the About section paragraphs and tag list
4. Update contact details in the contact card
5. Update footer logo text and copyright year
6. Link the resume button to your PDF path

Example references:
- Title and meta: [index.html:6-9](file://index.html#L6-L9)
- Hero copy: [index.html:700-734](file://index.html#L700-L734)
- About section: [index.html:736-765](file://index.html#L736-L765)
- Contact card: [index.html:975-1034](file://index.html#L975-L1034)
- Footer: [index.html:1036-1052](file://index.html#L1036-L1052)
- Resume button: [index.html:709-713](file://index.html#L709-L713)

**Section sources**
- [index.html:6-9](file://index.html#L6-L9)
- [index.html:700-734](file://index.html#L700-L734)
- [index.html:736-765](file://index.html#L736-L765)
- [index.html:975-1034](file://index.html#L975-L1034)
- [index.html:1036-1052](file://index.html#L1036-L1052)
- [index.html:709-713](file://index.html#L709-L713)

### Adding New Skill Categories
Skills are structured as cards with an icon, heading, and list items. To add a category:
1. Duplicate an existing skill-card block
2. Change the icon class, heading, and list items
3. Keep the same classes for consistent styling

Where to edit:
- Skills grid container and cards: [index.html:767-830](file://index.html#L767-L830)

Tips:
- Use Font Awesome icon classes for consistency
- Keep lists concise and scannable

**Section sources**
- [index.html:767-830](file://index.html#L767-L830)

### Updating Project Descriptions
Projects are presented as cards with a visual area and a body containing title, description, feature list, tech pills, and action buttons.

To update:
1. Edit the project title and description
2. Modify feature list items
3. Update tech pills
4. Change live demo and repository links

Where to edit:
- Projects section and cards: [index.html:832-882](file://index.html#L832-L882)

Adding a new project:
- Copy an existing project-card block
- Adjust the reverse class if you want the image on the right
- Update content and links accordingly

**Section sources**
- [index.html:832-882](file://index.html#L832-L882)

### Modifying Certification Entries
Certifications are displayed as cards with an icon, title, and issuer.

To update:
1. Edit existing certification entries
2. Add a new cert-card block inside the grid

Where to edit:
- Certifications section and grid: [index.html:884-908](file://index.html#L884-L908)

**Section sources**
- [index.html:884-908](file://index.html#L884-L908)

### Integrating Additional Social Media Links
Social links appear in:
- Hero social row
- Contact card
- Footer socials

To add a new platform:
1. Insert a new anchor element with the appropriate Font Awesome icon class
2. Provide the correct href and aria-label
3. Place it within the existing social groups

Where to edit:
- Hero socials: [index.html:715-719](file://index.html#L715-L719)
- Contact card social rows: [index.html:999-1006](file://index.html#L999-L1006)
- Footer socials: [index.html:1041-1045](file://index.html#L1041-L1045)

**Section sources**
- [index.html:715-719](file://index.html#L715-L719)
- [index.html:999-1006](file://index.html#L999-L1006)
- [index.html:1041-1045](file://index.html#L1041-L1045)

### Practical Examples

#### Changing the Color Scheme
- Update --primary, --accent, and related tokens in :root
- Verify contrast for text and interactive elements
- Test hover states and focus outlines

References:
- :root variables: [index.html:25-44](file://index.html#L25-L44)
- Button styles: [index.html:177-200](file://index.html#L177-L200)
- Focus outline: [index.html:63-67](file://index.html#L63-L67)

#### Adding a New Section
- Insert a new <section> after an existing one
- Use the same eyebrow/section-title/section-sub pattern for consistency
- Wrap content in .container and apply reveal classes where appropriate

References:
- Section patterns: [index.html:107-108](file://index.html#L107-L108), [index.html:96-106](file://index.html#L96-L106)
- Reveal utility: [index.html:366-368](file://index.html#L366-L368)

#### Updating Images
- Hero avatar: currently uses initials; replace with an <img> inside the avatar-inner container
- GitHub stats: update username in the image URLs
- Favicon: update the SVG data URI if desired

References:
- Avatar inner: [index.html:331-341](file://index.html#L331-L341)
- GitHub contribution graph URL: [index.html:965](file://index.html#L965)
- GitHub stats URL: [index.html:969](file://index.html#L969)
- Favicon: [index.html:18](file://index.html#L18)

#### Modifying Typography
- Change --ff-display and --ff-body in :root
- Ensure the new fonts are linked in the head
- Optionally adjust font sizes in section titles and body text

References:
- :root fonts: [index.html:42-43](file://index.html#L42-L43)
- Google Fonts link: [index.html:22](file://index.html#L22)
- Section titles and body: [index.html:75-106](file://index.html#L75-L106)

#### Updating the Typing Roles
- The typing animation cycles through roles defined in a small array
- Add or remove roles to reflect current interests

References:
- Roles array and typing logic: [index.html:1091-1115](file://index.html#L1091-L1115)

#### Editing the Contact Form Behavior
- The form constructs a mailto link from user inputs
- Update the recipient email address if needed

References:
- Form submission handler: [index.html:1148-1161](file://index.html#L1148-L1161)

**Section sources**
- [index.html:25-44](file://index.html#L25-L44)
- [index.html:177-200](file://index.html#L177-L200)
- [index.html:63-67](file://index.html#L63-L67)
- [index.html:107-108](file://index.html#L107-L108)
- [index.html:96-106](file://index.html#L96-L106)
- [index.html:366-368](file://index.html#L366-L368)
- [index.html:331-341](file://index.html#L331-L341)
- [index.html:965](file://index.html#L965)
- [index.html:969](file://index.html#L969)
- [index.html:18](file://index.html#L18)
- [index.html:42-43](file://index.html#L42-L43)
- [index.html:22](file://index.html#L22)
- [index.html:75-106](file://index.html#L75-L106)
- [index.html:1091-1115](file://index.html#L1091-L1115)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Dependency Analysis
External dependencies:
- Google Fonts for typography
- Font Awesome for icons

Internal relationships:
- :root variables drive most visual aspects
- Sections rely on shared utility classes (.eyebrow, .section-title, .section-sub, .reveal)
- Scripts depend on specific IDs for DOM elements

```mermaid
graph LR
R["CSS Variables (:root)"] --> V["Visual Styles"]
V --> B["Buttons & Cards"]
V --> T["Typography"]
V --> S["Shadows & Borders"]
X["External Fonts"] --> T
Y["Font Awesome"] --> Ico["Icons"]
Ico --> Btn["Buttons"]
Ico --> Soc["Social Links"]
```

**Diagram sources**
- [index.html:25-44](file://index.html#L25-L44)
- [index.html:22](file://index.html#L22)
- [index.html:23](file://index.html#L23)
- [index.html:177-200](file://index.html#L177-L200)
- [index.html:715-719](file://index.html#L715-L719)

**Section sources**
- [index.html:22-23](file://index.html#L22-L23)
- [index.html:25-44](file://index.html#L25-L44)
- [index.html:177-200](file://index.html#L177-L200)
- [index.html:715-719](file://index.html#L715-L719)

## Performance Considerations
- Prefer CSS variables for theme changes to avoid widespread edits and reflows
- Limit heavy animations; the site already respects reduced motion preferences
- Use lazy loading for images (already applied to GitHub stats)
- Keep the single-file size reasonable by avoiding large inline assets; prefer external links for fonts and icons
- Minimize script work in scroll handlers; the current implementation uses passive listeners and minimal DOM updates
- When adding images, provide appropriate dimensions and compress files

Best practices for maintaining a single-file architecture:
- Organize comments to separate sections clearly
- Keep related CSS grouped under logical headings
- Centralize content that repeats (e.g., social links) to reduce duplication
- Validate accessibility attributes (aria-labels, alt text) when adding new elements

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and fixes:
- Links not opening externally: ensure target="_blank" and rel="noopener" are present
- Social icons missing: verify Font Awesome CDN is still reachable and icon class names are correct
- Form does not open email client: check mailto construction and recipient email address
- Mobile menu not toggling: confirm hamburger and close button IDs exist and event listeners are attached
- Scroll progress bar not visible: ensure #scroll-progress exists and the scroll listener is active
- Back-to-top button not appearing: verify ID and scroll thresholds

Relevant references:
- Social links and icons: [index.html:715-719](file://index.html#L715-L719), [index.html:1041-1045](file://index.html#L1041-L1045)
- Form mailto: [index.html:1148-1161](file://index.html#L1148-L1161)
- Mobile menu: [index.html:1076-1088](file://index.html#L1076-L1088)
- Scroll progress and back-to-top: [index.html:1056-1074](file://index.html#L1056-L1074)

**Section sources**
- [index.html:715-719](file://index.html#L715-L719)
- [index.html:1041-1045](file://index.html#L1041-L1045)
- [index.html:1148-1161](file://index.html#L1148-L1161)
- [index.html:1076-1088](file://index.html#L1076-L1088)
- [index.html:1056-1074](file://index.html#L1056-L1074)

## Conclusion
You can fully personalize this portfolio by editing the :root theme variables, updating textual content across key sections, and extending components like skills, projects, and certifications. The single-file approach keeps customization straightforward while preserving performance and maintainability. Follow the step-by-step instructions and references above to implement changes confidently.