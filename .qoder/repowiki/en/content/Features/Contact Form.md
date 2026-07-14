# Contact Form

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
This document explains the contact form functionality and contact information display on the portfolio site. It covers client-side validation, mailto-based email submission, success feedback, responsive layout, visual styling with focus indicators, and accessibility features such as ARIA labels and keyboard navigation.

## Project Structure
The contact section is implemented within a single-page HTML file that includes:
- Inline CSS for layout, responsiveness, and focus styles
- Inline JavaScript for scroll effects, mobile menu, typing animation, visitor counter, resume placeholder, and contact form handling
- Semantic HTML structure for the contact area including an info card and a form

```mermaid
graph TB
A["Contact Section<br/>HTML + CSS"] --> B["Form Fields<br/>Name, Email, Subject, Message"]
A --> C["Success Message<br/>Hidden by default"]
D["Inline JS<br/>Submit Handler"] --> E["Build mailto URL<br/>with subject/body"]
D --> F["Show Success Feedback"]
D --> G["Open Default Mail Client<br/>window.location.href = mailto:..."]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [index.html:975-1034](file://index.html#L975-L1034)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Core Components
- Contact information card: displays email, phone, location, LinkedIn, and GitHub links
- Contact form: fields for name, email, subject, and message; submit button; success banner
- Success message system: hidden by default, shown after successful validation and before opening the mail client
- Validation: uses native HTML required attributes and input types for basic validation
- Submission: constructs a mailto link and opens the user’s default email client
- Styling: custom borders, focus rings, and responsive grid behavior
- Accessibility: labeled inputs, aria-labels on icons/links, visible focus indicators

**Section sources**
- [index.html:982-1034](file://index.html#L982-L1034)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Architecture Overview
The contact feature is a client-only flow:
- User fills out the form
- On submit, the handler prevents default, validates via HTML constraints, builds a mailto URL, shows a success banner, and navigates to the mailto link
- The browser opens the configured email client with pre-filled subject and body

```mermaid
sequenceDiagram
participant U as "User"
participant F as "contact-form"
participant H as "submit handler (JS)"
participant S as "Success Banner"
participant M as "Mail Client"
U->>F : Fill Name, Email, Subject, Message
U->>F : Click "Send Message"
F->>H : submit event
H->>H : Prevent default
H->>H : Read field values and trim
H->>S : Add 'show' class to success banner
H->>M : window.location.href = mailto : ...
Note over H,M : Browser opens default email app with subject/body
```

**Diagram sources**
- [index.html:1009-1031](file://index.html#L1009-L1031)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Detailed Component Analysis

### Contact Information Card
- Displays primary contact methods with clear labels and semantic links:
  - Email using mailto:
  - Phone using tel:
  - Location text
  - External links to LinkedIn and GitHub with target="_blank" and rel="noopener"
- Each row pairs an icon with a label and value/link for clarity

Accessibility highlights:
- Icons are decorative; meaningful content is conveyed through adjacent text
- Links include descriptive aria-labels where appropriate

Styling highlights:
- Gradient background card with high contrast text
- Consistent spacing and alignment across rows

**Section sources**
- [index.html:982-1007](file://index.html#L982-L1007)

### Form Field Structure and Labels
- Fields:
  - Name: type text, required
  - Email: type email, required
  - Subject: type text, required
  - Message: textarea, required
- Each field has a corresponding label element linked via for/id
- Layout:
  - Two-column grid for Name and Email
  - Full-width fields for Subject and Message
- Placeholder text provides guidance for each field

Focus states:
- Inputs and textarea show a distinct border color and soft shadow ring when focused

Validation:
- Native HTML validation via required and type="email"
- No custom error messages are displayed; the browser’s built-in validation UI is used

**Section sources**
- [index.html:1009-1031](file://index.html#L1009-L1031)

### Client-Side Validation Logic
- Uses HTML constraint validation:
  - required attributes enforce non-empty values
  - type="email" enforces email format
- The submit handler reads trimmed values from each field
- If any required field is empty or invalid, the browser will prevent submission and highlight the offending field

Note: There is no custom validation logic beyond HTML constraints.

**Section sources**
- [index.html:1009-1031](file://index.html#L1009-L1031)
- [index.html:1148-1161](file://index.html#L1148-L1161)

### Mailto Protocol Integration
- On valid submission:
  - The handler constructs a body string with Name, Email, and Message separated by line breaks
  - The subject is URL-encoded
  - A mailto URL is created with recipient address, subject, and body
  - The page navigates to the mailto URL, which opens the default email client
- The recipient address is embedded directly in the script

Behavioral notes:
- The success banner is shown before navigating to the mailto link
- The user must send the email from their own client; no server-side processing occurs

**Section sources**
- [index.html:1148-1161](file://index.html#L1148-L1161)

### Success Message System
- A success banner is present above the form but hidden by default
- On successful validation and before opening the mail client, the handler adds a class to make it visible
- The banner informs the user that their email app will open to send the message

Implementation details:
- Visibility toggled via a CSS class
- Content describes expected next step

**Section sources**
- [index.html:1009-1010](file://index.html#L1009-L1010)
- [index.html:1159-1160](file://index.html#L1159-L1160)

### Responsive Design
- The contact grid switches from two columns to one column on smaller screens
- The form’s two-column row collapses to a single column on mobile
- Spacing and typography adapt via media queries

Key breakpoints:
- At a medium breakpoint, the contact grid becomes single-column and the form row stacks vertically
- At a small breakpoint, container padding and section spacing reduce for compact screens

**Section sources**
- [index.html:627-654](file://index.html#L627-L654)
- [index.html:982-1034](file://index.html#L982-L1034)

### Visual Styling and Focus Indicators
- Custom borders and subtle shadows define the form container and fields
- Focus state applies a distinct accent border color and a soft glow ring around inputs and textarea
- Buttons use consistent sizing, rounded corners, and hover transitions

Keyboard navigation:
- Standard tab order follows DOM order
- Visible focus outlines ensure keyboard users can track current focus

**Section sources**
- [index.html:558-581](file://index.html#L558-L581)
- [index.html:63-67](file://index.html#L63-L67)

### Accessibility Features
- Proper labeling:
  - Each input has a matching label via for/id
- ARIA labels:
  - Decorative icons and social links include aria-labels for screen readers
- Keyboard support:
  - All interactive elements are natively focusable and operable
- Reduced motion:
  - Respects prefers-reduced-motion to minimize animations

**Section sources**
- [index.html:1009-1031](file://index.html#L1009-L1031)
- [index.html:63-67](file://index.html#L63-L67)
- [index.html:656-658](file://index.html#L656-L658)

### Practical Examples from the Codebase
- Form markup and labels: see the contact form block with fields and submit button
- Success banner element and initial hidden state
- Submit handler that:
  - Prevents default form submission
  - Reads and trims field values
  - Builds a mailto URL with encoded subject and formatted body
  - Shows the success banner
  - Navigates to the mailto URL

These examples demonstrate end-to-end behavior without requiring a backend.

**Section sources**
- [index.html:1009-1031](file://index.html#L1009-L1031)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Dependency Analysis
The contact feature depends on:
- HTML semantics for form controls and labels
- CSS classes for layout, focus states, and visibility toggling
- Inline JavaScript for event handling and URL construction
- Browser capabilities for mailto protocol and default email client integration

There are no external libraries or frameworks involved in the contact flow.

```mermaid
graph LR
HTML["HTML Form & Info Card"] --> CSS["CSS Styles<br/>Layout, Focus, Visibility"]
HTML --> JS["Inline JS<br/>Submit Handler"]
JS --> URL["mailto URL Builder"]
URL --> Browser["Browser / Mail Client"]
```

[No sources needed since this diagram shows conceptual relationships, not specific code structures]

**Section sources**
- [index.html:975-1034](file://index.html#L975-L1034)
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Performance Considerations
- Zero network requests for form submission; entirely client-side
- Minimal DOM manipulation: only toggling a class and changing window.location
- No heavy computations or large payloads
- Using native HTML validation avoids extra JS overhead

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Email client does not open:
  - Ensure a mail client is configured on the device
  - Try clicking a direct mailto link elsewhere to verify configuration
- Incorrect or missing data in the email:
  - Verify that all required fields are filled and the email field contains a valid format
  - Check that the recipient address in the script matches the intended destination
- Success banner not appearing:
  - Confirm the success element exists and the class toggle is applied on submit
- Mobile usability:
  - On small screens, ensure the form stacks correctly and touch targets are large enough

Operational checks:
- Inspect the console for unexpected errors
- Validate the constructed mailto URL by logging it before navigation if needed

**Section sources**
- [index.html:1148-1161](file://index.html#L1148-L1161)

## Conclusion
The contact feature provides a simple, accessible, and responsive way for visitors to initiate contact via their own email client. It leverages native HTML validation, a straightforward mailto integration, and clear success feedback. The design emphasizes readability, focus visibility, and mobile-friendly layouts while keeping dependencies minimal.

[No sources needed since this section summarizes without analyzing specific files]