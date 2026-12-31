---
name: Security Watch
description: AstroWind's token-led design system with Inter and responsive light/dark surfaces.
colors:
  primary: "#0161ef"
  secondary: "#0154cf"
  accent: "#6d28d9"
  text-heading-light: "#000000"
  text-heading-dark: "#f7f8f8"
  text-default-light: "#101010"
  text-default-dark: "#e5ecf6"
  text-muted-light: "rgb(16 16 16 / 66%)"
  text-muted-dark: "rgb(229 236 246 / 66%)"
  page-light: "#ffffff"
  page-dark: "#08090a"
typography:
  display:
    fontFamily: "Inter"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Inter"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: "1.4"
    letterSpacing: "-0.025em"
components:
  brand-navigation-link:
    textColor: "{colors.text-heading-light}"
    typography: "{typography.title}"
  markdown-content:
    textColor: "{colors.text-heading-light}"
    typography: "{typography.display}"
---

# Design System: Security Watch

## Overview

**Creative North Star: "AstroWind's Adaptable Clarity"**

This North Star is derived from the user-pinned AstroWind theme, not from confirmed user research. The implementation incorporates the upstream `Layout.astro`, `tailwind.css`, `CustomStyles.astro`, and `ApplyColorMode.astro` foundations, adapted from AstroWind commit `14e1a691f80548dcc36370847b1a02c0d0b12821`. The system pairs Inter typography with a blue-led palette and neutral light/dark surfaces, expressed through CSS-first Tailwind tokens. Keep it adaptable to each surface rather than making the current homepage composition a global rule.

The current home page uses a text wordmark above a content-led Markdown page: a clear heading, short introduction, and concise list. It does not import AstroWind demo content. Other surfaces should continue to use the same tokens while choosing components and density that fit their confirmed purpose. **Key Characteristics:**
- Blue primary and secondary roles with a purple accent.
- Inter as the sans-serif family for headings and body text.
- Light and dark neutral surfaces selected from the visitor's system preference.
- CSS-first theme tokens that can be reused across pages.

## Colors

The palette is led by a vivid blue primary against neutral white or near-black surfaces, with secondary blue and purple retained as AstroWind theme tokens.

### Primary
- **AstroWind Blue** (#0161ef / `rgb(1 97 239)`): The primary accent; the current Markdown list uses it for bullet markers.

### Secondary
- **Deep Blue** (#0154cf / `rgb(1 84 207)`): AstroWind secondary theme token; no secondary-role instance appears in the current implementation.

### Tertiary
- **AstroWind Purple** (#6d28d9 / `rgb(109 40 217)`): AstroWind accent theme token; no accent-role instance appears in the current implementation.

### Neutral
- **Paper White** (#ffffff): Light-mode page background.
- **Obsidian Page** (#08090a): Dark-mode page background.
- **Heading Black** (#000000): Light-mode heading and wordmark text.
- **Snow Heading** (#f7f8f8): Dark-mode heading text.
- **Ink Default** (#101010): Light-mode default text.
- **Cool Default** (#e5ecf6): Dark-mode default text.
- **Muted Ink** (`rgb(16 16 16 / 66%)`): Light-mode muted text token.
- **Muted Cool** (`rgb(229 236 246 / 66%)`): Dark-mode muted text token.

**The Token Fidelity Rule.** Use the named theme roles for color so the AstroWind palette stays coherent across components and surfaces.

## Typography

**Display Font:** Inter, variable weight 100–900, with the configured sans-serif fallback.
**Body Font:** Inter for the page default and heading families.
**Label/Mono Font:** None used by the current implementation.

**Character:** Inter provides a clean, neutral, highly legible voice, with tight tracking used on the wordmark and page heading. The atmosphere language is derived from the pinned AstroWind treatment, not a confirmed brand study.

### Hierarchy
- **Display** (700, responsive 30px/36px, tight tracking): The Markdown page heading.
- **Title** (600, 20px, 1.4 line-height, -0.025em tracking): The “Security Watch” text wordmark.

## Layout

The current page uses a 1280px maximum-width shell with a compact wordmark header and a centered, 768px maximum-width article. Horizontal padding is 20px below 640px and 32px at larger widths; the article uses 56px vertical padding below 640px and 80px from 640px upward. These are the observed home-page values, not a fixed layout requirement for every future surface.

The heading wraps naturally when needed and the intro/list keep a readable line-height. Other page structures should follow their own content and task while retaining AstroWind's responsive container and spacing conventions where appropriate.

## Elevation & Depth

The current page uses flat surfaces with no shadows; its header is separated by a one-pixel divider. No project-level shadow tokens or elevated components have been established in this implementation.

## Shapes

The current wordmark and Markdown content are plain text without a surrounding shape or clipping. The header uses a neutral divider. No project-level radius scale is established by the current page.

## Components

### Brand Navigation / Wordmark Link
- **Shape:** Plain text link with no visible background or border.
- **Typography:** Inter title styling, 20px, 600 weight, tight tracking.
- **Color:** Heading text (black in light mode, `#f7f8f8` in dark mode).
- **Behavior:** The link points to `/` and has an accessible label of “Security Watch home.”
- **Layout:** Left-aligned in the header container.

### Markdown Content
- **Shape:** Semantic heading, paragraph, and bulleted list on a transparent page.
- **Typography:** Inter with a responsive heading and spacious body leading.
- **Color:** Theme heading and default text roles; primary blue bullet markers.
- **Behavior:** Static content; no entrance or interactive behavior is implemented.
- **Layout:** Left-aligned in a centered, readable-width article.

## Do's and Don'ts

### Do:
- **Do** use the AstroWind CSS variables and Tailwind theme tokens for colors and typography.
- **Do** preserve the automatic light/dark palette and strong text contrast.
- **Do** choose a responsive container and density that fit each surface's content.

### Don't:
- **Don't** introduce competing hard-coded colors or font families outside the theme tokens.
- **Don't** treat the current placeholder's layout or lack of components as a global prohibition.
