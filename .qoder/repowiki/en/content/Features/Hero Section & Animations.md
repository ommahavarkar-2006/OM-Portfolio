# Hero Section & Animations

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
This document explains the hero section and its interactive animations, focusing on:
- Typing animation for role titles
- Floating technology badges with staggered timing
- Animated background shapes with blur effects
- Avatar ring with spinning border animation
- CSS keyframes: float, blink, fadeUp, spin
- JavaScript typing logic and how it cycles roles
- CSS custom properties that influence visual timing and feel
- Accessibility via reduced motion preferences

The implementation is contained within a single HTML file with embedded styles and scripts.

## Project Structure
The project consists of one file: index.html. All styling and behavior are defined inline using <style> and <script>. The hero section includes:
- Background gradient blobs (animated)
- A two-column grid layout with copy and visual
- A typing chip with animated cursor
- An avatar ring with dashed spinning border
- Floating tech badges around the avatar

```mermaid
graph TB
A["Hero Container (.hero)"] --> B["Background Shapes (.hero-bg-shape)"]
A --> C["Grid (.hero-grid)"]
C --> D["Copy Column (.hero-copy)"]
C --> E["Visual Column (.hero-visual)"]
D --> F["Typing Chip (.typing-chip)"]
F --> G["Text (#typingText)"]
F --> H["Cursor (.cursor)"]
E --> I["Avatar Ring (.avatar-ring)"]
I --> J["Inner Circle (.avatar-inner)"]
E --> K["Floating Badges (.float-badge)"]
```

**Diagram sources**
- [index.html:203-364](file://index.html#L203-L364)
- [index.html:695-734](file://index.html#L695-L334)

**Section sources**
- [index.html:203-364](file://index.html#L203-L364)
- [index.html:695-734](file://index.html#L695-L734)

## Core Components
- Typing chip and text: Displays a rotating role title with a blinking cursor.
- Avatar ring: Gradient circle with a dashed border that rotates continuously.
- Floating badges: Glassmorphic cards positioned around the avatar with floating animation and staggered delays.
- Background shapes: Large blurred radial gradients that gently float to create depth.
- Fade-up entrance: Staggered fade-up animations for hero elements.

Key behaviors:
- Typing loops through an array of roles, types each character, pauses at the end, deletes, then moves to the next role.
- CSS keyframes drive float, blink, fadeUp, and spin.
- Reduced motion preference disables or shortens animations for accessibility.

**Section sources**
- [index.html:258-331](file://index.html#L258-L331)
- [index.html:342-356](file://index.html#L342-L356)
- [index.html:209-221](file://index.html#L209-L221)
- [index.html:308-311](file://index.html#L308-L311)
- [index.html:656-658](file://index.html#L656-L658)

## Architecture Overview
The hero section composes layered visuals and interactions:
- Visual layering: Background shapes behind content; avatar and badges above; UI controls on top.
- Animation layers: Keyframe-driven motion (CSS) plus stateful typing loop (JavaScript).
- Accessibility: Global reduced-motion rule overrides durations and iteration counts.

```mermaid
sequenceDiagram
participant DOM as "DOM"
participant JS as "JS typeLoop()"
participant CSS as "CSS Animations"
Note over DOM,CSS : Page loads and applies initial classes and keyframes
JS->>JS : Initialize roles, indices, flags
loop For each role
JS->>DOM : Update #typingText with next character
JS->>JS : Wait based on typing/deleting speed
alt End of role
JS->>JS : Pause before deleting
JS->>JS : Delete characters until empty
JS->>JS : Advance to next role
end
end
CSS-->>DOM : Apply float/blink/fadeUp/spin via classes
```

**Diagram sources**
- [index.html:1090-1115](file://index.html#L1090-L1115)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:308-311](file://index.html#L308-L311)
- [index.html:325-330](file://index.html#L325-L330)

## Detailed Component Analysis

### Typing Animation for Role Titles
Behavior:
- The element with id typingText cycles through an array of roles.
- It types each character, pauses at the end, deletes all characters, then proceeds to the next role.
- A blinking cursor indicates active typing.

Implementation highlights:
- Roles array defines the set of titles to cycle.
- State variables track current role index, character index, and whether currently deleting.
- setTimeout-based recursion drives the typing and deleting phases with different speeds.

```mermaid
flowchart TD
Start(["Start typeLoop"]) --> ReadRole["Read current role from roles[roleIndex]"]
ReadRole --> Deleting{"deleting?"}
Deleting --> |No| TypeChar["charIndex++<br/>Update text to slice(0, charIndex)"]
TypeChar --> AtEnd{"charIndex == length?"}
AtEnd --> |Yes| SetDelete["Set deleting = true<br/>Pause before delete"]
AtEnd --> |No| ScheduleType["Schedule next type step"]
SetDelete --> ScheduleType
Deleting --> |Yes| Backspace["charIndex--<br/>Update text to slice(0, charIndex)"]
Backspace --> Empty{"charIndex == 0?"}
Empty --> |Yes| NextRole["roleIndex = (roleIndex + 1) % roles.length"]
Empty --> |No| ScheduleDelete["Schedule next delete step"]
NextRole --> ScheduleDelete
ScheduleType --> End(["Return and wait"])
ScheduleDelete --> End
```

Concrete example references:
- Roles list and typing loop: [index.html:1090-1115](file://index.html#L1090-L1115)
- Cursor blinking keyframe: [index.html:277-282](file://index.html#L277-L282)

Accessibility:
- Reduced motion setting shortens animation durations globally, which also affects perceived typing cadence by minimizing other motion. See [index.html:656-658](file://index.html#L656-L658).

**Section sources**
- [index.html:1090-1115](file://index.html#L1090-L1115)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:656-658](file://index.html#L656-L658)

### Floating Technology Badges Around the Avatar
Behavior:
- Two glassmorphic badges float around the avatar with gentle vertical/horizontal drift.
- Each badge has a staggered animation delay so they do not move in sync.

Implementation highlights:
- Base floating animation uses a keyframe that translates Y and X.
- Staggered delays are applied via separate classes for each badge.
- Backdrop blur and semi-transparent backgrounds give a frosted look.

Concrete example references:
- Float keyframe: [index.html:218-221](file://index.html#L218-L221)
- Badge base style and animation: [index.html:342-356](file://index.html#L342-L356)
- Staggered delays: [index.html:353-355](file://index.html#L353-L355)

```mermaid
classDiagram
class AvatarRing {
+gradient background
+spinning dashed border
}
class FloatBadge {
+glassmorphism
+floating animation
+staggered delay
}
AvatarRing <.. FloatBadge : "positioned around"
```

**Diagram sources**
- [index.html:318-331](file://index.html#L318-L331)
- [index.html:342-356](file://index.html#L342-L356)

**Section sources**
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:342-356](file://index.html#L342-L356)
- [index.html:353-355](file://index.html#L353-L355)

### Animated Background Shapes with Blur Effects
Behavior:
- Three large circular shapes with radial gradients float slowly behind the hero content.
- They use blur filters and varying sizes/opacities to create depth.

Implementation highlights:
- Shared class .hero-bg-shape applies blur and opacity.
- Individual shape classes define size, position, gradient colors, and staggered animation-delay.
- The same float keyframe used for badges is reused here for consistent motion.

Concrete example references:
- Shape container and keyframe: [index.html:209-221](file://index.html#L209-L221)
- Shape-specific classes and delays: [index.html:215-217](file://index.html#L215-L217)

```mermaid
flowchart TD
S1[".shape-1<br/>top-right, largest"] --> Float["Apply float keyframe"]
S2[".shape-2<br/>bottom-left, medium"] --> Float
S3[".shape-3<br/>mid-right, small"] --> Float
Float --> Depth["Blur + opacity create depth"]
```

**Diagram sources**
- [index.html:209-221](file://index.html#L209-L221)
- [index.html:215-217](file://index.html#L215-L217)

**Section sources**
- [index.html:209-221](file://index.html#L209-L221)
- [index.html:215-217](file://index.html#L215-L217)

### Avatar Ring with Spinning Border Animation
Behavior:
- A gradient ring surrounds the avatar area.
- A dashed pseudo-element border rotates continuously around the ring.

Implementation highlights:
- Pseudo-element ::before creates an outer dashed ring.
- Spin keyframe rotates 360 degrees linearly and infinitely.

Concrete example references:
- Ring structure and pseudo-element: [index.html:318-331](file://index.html#L318-L331)
- Spin keyframe: [index.html:328-330](file://index.html#L328-L330)

```mermaid
classDiagram
class AvatarRing {
+width/height
+border-radius : 50%
+linear-gradient background
+box-shadow
+ : : before dashed border
}
class SpinAnimation {
+rotate 360deg
+linear infinite
}
AvatarRing --> SpinAnimation : "applies to : : before"
```

**Diagram sources**
- [index.html:318-331](file://index.html#L318-L331)
- [index.html:328-330](file://index.html#L328-L330)

**Section sources**
- [index.html:318-331](file://index.html#L318-L331)
- [index.html:328-330](file://index.html#L328-L330)

### CSS Keyframes Reference
- float: Gentle translateY and translateX movement for depth and liveliness.
  - Definition: [index.html:218-221](file://index.html#L218-L221)
- blink: Opacity toggle for the typing cursor.
  - Definition: [index.html:277-282](file://index.html#L277-L282)
- fadeUp: Entrance animation for hero elements with staggered delays.
  - Definition: [index.html:308-311](file://index.html#L308-L311)
- spin: Continuous rotation for the avatar’s dashed border.
  - Definition: [index.html:328-330](file://index.html#L328-L330)

**Section sources**
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:308-311](file://index.html#L308-L311)
- [index.html:328-330](file://index.html#L328-L330)

### CSS Custom Properties Influencing Timing and Feel
While there are no explicit custom properties dedicated to animation durations, the design system uses CSS variables for colors, shadows, radii, and fonts. These indirectly affect perceived timing and motion quality by shaping contrast, depth, and focus. Examples include:
- Colors and accents that define emphasis during animations.
- Shadow tokens that enhance depth when elements move.
- Radius tokens that soften moving elements.

References:
- Root variables block: [index.html:26-44](file://index.html#L26-L44)

Note: To centralize animation timing, consider introducing custom properties such as --anim-duration-float, --anim-duration-blink, etc., and referencing them in keyframes or transition rules.

**Section sources**
- [index.html:26-44](file://index.html#L26-L44)

### Accessibility: Respecting Reduced Motion Preferences
A global media query reduces animation durations and iteration counts when users prefer reduced motion. This ensures:
- No distracting continuous motion.
- Shorter transitions for smoother, less jarring experiences.

Reference:
- Reduced motion override: [index.html:656-658](file://index.html#L656-L658)

**Section sources**
- [index.html:656-658](file://index.html#L656-L658)

## Dependency Analysis
- The typing animation depends on:
  - DOM element #typingText
  - Array of roles
  - setTimeout-based recursion
- CSS animations depend on:
  - Element classes (.hero-bg-shape, .float-badge, .avatar-ring::before, .cursor)
  - Keyframes (float, blink, fadeUp, spin)
- Reduced motion preference impacts all CSS animations uniformly.

```mermaid
graph LR
JS["typeLoop()"] --> T["#typingText"]
JS --> R["roles[]"]
CSS["Keyframes"] --> BG[".hero-bg-shape"]
CSS --> BADGE[".float-badge"]
CSS --> CURSOR[".cursor"]
CSS --> RING[".avatar-ring::before"]
RMQ["@media (prefers-reduced-motion)"] --> CSS
```

**Diagram sources**
- [index.html:1090-1115](file://index.html#L1090-L1115)
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:308-311](file://index.html#L308-L311)
- [index.html:328-330](file://index.html#L328-L330)
- [index.html:656-658](file://index.html#L656-L658)

**Section sources**
- [index.html:1090-1115](file://index.html#L1090-L1115)
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:308-311](file://index.html#L308-L311)
- [index.html:328-330](file://index.html#L328-L330)
- [index.html:656-658](file://index.html#L656-L658)

## Performance Considerations
- Prefer transform and opacity for animations to leverage GPU acceleration.
- Keep animation durations moderate; avoid overly long loops that can cause jank on low-end devices.
- Use will-change sparingly if needed for complex scenes.
- Ensure staggered delays are minimal to reduce layout thrashing.
- Respect prefers-reduced-motion to improve performance and comfort for sensitive users.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and fixes:
- Typing does not update:
  - Verify the element id matches the script selector.
  - Check that the roles array is populated and not empty.
  - Confirm no console errors interrupting setTimeout chains.
- Cursor not blinking:
  - Ensure the cursor class exists and the blink keyframe is present.
- Badges not floating:
  - Confirm the float keyframe is defined and classes are applied.
  - Check that animation-delay values are valid numbers.
- Spinning border not visible:
  - Ensure the pseudo-element ::before is not being overridden by z-index or display rules.
- Animations too fast/slow:
  - Adjust keyframe timings or delays in CSS.
  - For typing speed, adjust timeouts in the typing loop.
- Reduced motion not taking effect:
  - Verify the media query is present and not overridden later in the stylesheet.

**Section sources**
- [index.html:1090-1115](file://index.html#L1090-L1115)
- [index.html:277-282](file://index.html#L277-L282)
- [index.html:218-221](file://index.html#L218-L221)
- [index.html:325-330](file://index.html#L325-L330)
- [index.html:656-658](file://index.html#L656-L658)

## Conclusion
The hero section combines layered visuals and subtle motion to create an engaging first impression. The typing animation dynamically showcases roles, while floating badges and background shapes add depth and personality. The avatar ring’s spinning border adds a polished finishing touch. With built-in support for reduced motion, the experience remains accessible and performant across diverse user preferences and devices.

[No sources needed since this section summarizes without analyzing specific files]