# Getting Started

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
This portfolio website is a single-file, zero-dependency project designed to be viewed and customized with minimal effort. You can view it locally by simply opening index.html in any modern web browser. No build tools or package managers are required. All styles and scripts are embedded directly within the file for simplicity.

You will learn how to:
- View the site locally
- Update personal information
- Change colors via CSS custom properties
- Modify project descriptions
- Add new sections
- Replace placeholder content
- Customize the color scheme

## Project Structure
The repository contains a single HTML file that includes:
- Embedded CSS (styles and responsive layout)
- Embedded JavaScript (scroll progress, mobile menu, typing animation, reveal-on-scroll, visitor counter, contact form behavior)
- External resources loaded at runtime (Google Fonts and Font Awesome icons)

```mermaid
graph TB
A["index.html"] --> B["Embedded CSS<br/>Styles and layout"]
A --> C["Embedded JS<br/>Interactions and animations"]
A --> D["External Fonts<br/>(Google Fonts)"]
A --> E["External Icons<br/>(Font Awesome CDN)"]
```

**Diagram sources**
- [index.html:20-23](file://index.html#L20-L23)
- [index.html:25-659](file://index.html#L25-L659)
- [index.html:1056-1162](file://index.html#L1056-L1162)

**Section sources**
- [index.html:1-24](file://index.html#L1-L24)
- [index.html:25-659](file://index.html#L25-L659)
- [index.html:1056-1162](file://index.html#L1056-L1162)

## Core Components
Key areas you will customize most often:
- Personal identity and metadata (title, description, author, Open Graph tags)
- Color theme and typography variables
- Hero section text and links
- About section narrative and stats
- Skills list items
- Projects cards (titles, descriptions, features, tech pills, links)
- Certifications, Education, Achievements
- Contact info and social links
- Footer branding and year

Where to find them:
- Metadata and title: lines 6–16
- Theme variables: lines 26–44
- Hero section: lines 695–734
- About section: lines 737–765
- Skills section: lines 768–830
- Projects section: lines 833–882
- Certifications: lines 885–908
- Education: lines 911–931
- Achievements: lines 934–954
- GitHub activity images: lines 957–973
- Contact section: lines 976–1034
- Footer: lines 1037–1052

**Section sources**
- [index.html:6-16](file://index.html#L6-L16)
- [index.html:26-44](file://index.html#L26-L44)
- [index.html:695-734](file://index.html#L695-L734)
- [index.html:737-765](file://index.html#L737-L765)
- [index.html:768-830](file://index.html#L768-L830)
- [index.html:833-882](file://index.html#L833-L882)
- [index.html:885-908](file://index.html#L885-L908)
- [index.html:911-931](file://index.html#L911-L931)
- [index.html:934-954](file://index.html#L934-L954)
- [index.html:957-973](file://index.html#L957-L973)
- [index.html:976-1034](file://index.html#L976-L1034)
- [index.html:1037-1052](file://index.html#L1037-L1052)

## Architecture Overview
At a high level, the page is structured as a series of semantic sections. The embedded CSS defines a cohesive design system using CSS custom properties. The embedded JavaScript adds interactivity such as scroll progress, mobile navigation, typing animation, reveal-on-scroll, and a mailto-based contact flow.

```mermaid
graph TB
subgraph "Page Sections"
H["Hero"]
AB["About"]
SK["Skills"]
PR["Projects"]
CE["Certifications"]
ED["Education"]
AC["Achievements"]
GH["GitHub Activity"]
CT["Contact"]
FT["Footer"]
end
H --> AB --> SK --> PR --> CE --> ED --> AC --> GH --> CT --> FT
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### How to View Locally
- Ensure index.html is saved in your working directory.
- Double-click index.html or open it from your browser’s File > Open File dialog.
- The site should render immediately without any server or build step.

Notes:
- External fonts and icons load over the internet; ensure you have an active connection when viewing locally.
- If you prefer fully offline usage, download the font files and replace the Google Fonts link, and host the icon library locally.

**Section sources**
- [index.html:20-23](file://index.html#L20-L23)

### Updating Personal Information
What to change:
- Page title and meta description
- Author name and keywords
- Open Graph title/description/image
- Social links in hero and footer
- Contact email and phone

Where to edit:
- Title and meta: lines 6–16
- Social links in hero: lines 715–719
- Contact info: lines 987–1006
- Footer socials: lines 1041–1045

Before and after examples (paths only):
- Before: [index.html:6-16](file://index.html#L6-L16)
- After: update the same lines with your own values

**Section sources**
- [index.html:6-16](file://index.html#L6-L16)
- [index.html:715-719](file://index.html#L715-L719)
- [index.html:987-1006](file://index.html#L987-L1006)
- [index.html:1041-1045](file://index.html#L1041-L1045)

### Changing Colors Through CSS Custom Properties
The entire color palette is controlled by variables defined in one place. To re-theme the site, modify these variables:
- Backgrounds, cards, borders
- Primary and accent colors
- Text and secondary text
- Shadows and radius tokens
- Typography families

Where to edit:
- Variables block: lines 26–44

Before and after examples (paths only):
- Before: [index.html:26-44](file://index.html#L26-L44)
- After: adjust variable values to match your brand

Tip: Keep contrast ratios accessible by ensuring text remains readable against backgrounds.

**Section sources**
- [index.html:26-44](file://index.html#L26-L44)

### Modifying Project Descriptions
Each project card contains:
- Visual area with tag and icon
- Body with title, description, feature list, tech pills, and action buttons

Where to edit:
- First project: lines 839–863
- Second project: lines 865–880

Before and after examples (paths only):
- Before: [index.html:839-863](file://index.html#L839-L863)
- After: update titles, descriptions, features, tech pills, and links

To add a new project:
- Duplicate an existing .project-card block
- Update its content and links
- Optionally toggle reverse layout by adding/removing the reverse class on the card container

**Section sources**
- [index.html:839-863](file://index.html#L839-L863)
- [index.html:865-880](file://index.html#L865-L880)

### Adding New Sections
To add a new section:
- Insert a new <section> element after an existing section
- Use the same container and heading pattern
- Apply reveal classes where appropriate
- Link to it from the navbar and mobile panel

Where to look for patterns:
- Section wrapper and headings: [index.html:737-765](file://index.html#L737-L765)
- Reveal class usage: [index.html:367-368](file://index.html#L367-L368)
- Navbar links: [index.html:669-676](file://index.html#L669-L676)
- Mobile panel links: [index.html:686-692](file://index.html#L686-L692)

Before and after examples (paths only):
- Before: [index.html:737-765](file://index.html#L737-L765)
- After: insert a similar <section> block and update nav links

**Section sources**
- [index.html:367-368](file://index.html#L367-L368)
- [index.html:669-676](file://index.html#L669-L676)
- [index.html:686-692](file://index.html#L686-L692)
- [index.html:737-765](file://index.html#L737-L765)

### Updating the Hero Section Text
The hero includes:
- Typing chip with role text
- Headline and lede paragraph
- Action buttons
- Social links
- Avatar initials and floating badges

Where to edit:
- Typing roles array: [index.html:1091](file://index.html#L1091)
- Hero copy and actions: [index.html:701-720](file://index.html#L701-L720)
- Initials and badges: [index.html:722-730](file://index.html#L722-L730)

Before and after examples (paths only):
- Before: [index.html:701-720](file://index.html#L701-L720), [index.html:1091](file://index.html#L1091)
- After: update text and roles accordingly

**Section sources**
- [index.html:701-720](file://index.html#L701-L720)
- [index.html:722-730](file://index.html#L722-L730)
- [index.html:1091](file://index.html#L1091)

### Replacing Placeholder Content
Common placeholders to replace:
- Resume button behavior (currently shows an alert)
- Visitor counter baseline number
- GitHub username references in images and links
- Social profile URLs

Where to edit:
- Resume button handler: [index.html:1143-1146](file://index.html#L1143-L1146)
- Visitor counter baseline: [index.html:1138](file://index.html#L1138)
- GitHub images and links: [index.html:965-970](file://index.html#L965-L970)
- Social links: [index.html:715-719](file://index.html#L715-L719), [index.html:1041-1045](file://index.html#L1041-L1045)

Before and after examples (paths only):
- Before: [index.html:1143-1146](file://index.html#L1143-L1146)
- After: point resumeBtn href to your PDF and remove the alert listener if desired

**Section sources**
- [index.html:1138](file://index.html#L1138)
- [index.html:1143-1146](file://index.html#L1143-L1146)
- [index.html:965-970](file://index.html#L965-L970)
- [index.html:715-719](file://index.html#L715-L719)
- [index.html:1041-1045](file://index.html#L1041-L1045)

### Customizing the Color Scheme
Steps:
1. Open index.html and locate the :root variables block.
2. Adjust --primary, --accent, --bg, --card, --text, and related tokens.
3. Save and refresh the browser to see changes across the site.

Where to edit:
- Variables: [index.html:26-44](file://index.html#L26-L44)

Before and after examples (paths only):
- Before: [index.html:26-44](file://index.html#L26-L44)
- After: set new hex values for your preferred palette

**Section sources**
- [index.html:26-44](file://index.html#L26-L44)

### Contact Form Behavior
The form uses a client-side mailto approach:
- On submit, it builds a mailto URL with subject and body
- It opens the user’s default email client
- A success message is shown before redirect

Where to edit:
- Form submission handler: [index.html:1149-1161](file://index.html#L1149-L1161)
- Success message element: [index.html:1010](file://index.html#L1010)

Before and after examples (paths only):
- Before: [index.html:1149-1161](file://index.html#L1149-L1161)
- After: update recipient address and message format as needed

**Section sources**
- [index.html:1010](file://index.html#L1010)
- [index.html:1149-1161](file://index.html#L1149-L1161)

## Dependency Analysis
External dependencies are limited to:
- Google Fonts for typography
- Font Awesome for icons

These are loaded via CDN links in the head.

```mermaid
graph TB
HTML["index.html"] --> GF["Google Fonts"]
HTML --> FA["Font Awesome CDN"]
```

**Diagram sources**
- [index.html:20-23](file://index.html#L20-L23)

**Section sources**
- [index.html:20-23](file://index.html#L20-L23)

## Performance Considerations
- Single-file architecture avoids extra HTTP requests for local assets.
- Images use lazy loading attributes where applicable.
- Animations respect reduced motion preferences.
- Scroll listeners are passive for smoother scrolling.

Practical tips:
- Prefer SVG or optimized images for visuals.
- Limit heavy animations on low-power devices.
- Keep external CDN links optional for fully offline use.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and fixes:
- Fonts or icons not loading: check internet connectivity or replace CDN links with local files.
- Links not opening: verify href values and target attributes.
- Contact form does not open email client: ensure the mailto URL is correctly constructed and your default email app is configured.
- Mobile menu not toggling: confirm event listeners are present and IDs match elements.

Where to inspect:
- External resource links: [index.html:20-23](file://index.html#L20-L23)
- Social/contact links: [index.html:715-719](file://index.html#L715-L719), [index.html:987-1006](file://index.html#L987-L1006), [index.html:1041-1045](file://index.html#L1041-L1045)
- Contact form handler: [index.html:1149-1161](file://index.html#L1149-L1161)
- Mobile menu logic: [index.html:1076-1088](file://index.html#L1076-L1088)

**Section sources**
- [index.html:20-23](file://index.html#L20-L23)
- [index.html:715-719](file://index.html#L715-L719)
- [index.html:987-1006](file://index.html#L987-L1006)
- [index.html:1041-1045](file://index.html#L1041-L1045)
- [index.html:1076-1088](file://index.html#L1076-L1088)
- [index.html:1149-1161](file://index.html#L1149-L1161)

## Conclusion
You now have everything you need to run and customize this portfolio locally with no build tools. Start by updating your personal details and theme variables, then tailor the hero, projects, and other sections to reflect your work. For advanced customization, extend the existing patterns and keep the single-file simplicity intact.

[No sources needed since this section summarizes without analyzing specific files]