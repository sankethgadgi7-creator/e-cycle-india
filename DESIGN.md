---
name: E-Cycle India
description: Give Your Electronics a Second Life
colors:
  ink: "#1c2923"
  muted: "#56665d"
  green: "#135a41"
  green-deep: "#0b382a"
  green-bright: "#d9ff5b"
  green-pale: "#eaf2ec"
  paper: "#ffffff"
  line: "#d8e1da"
  soft: "#f5f7f4"
typography:
  display:
    fontFamily: "\"Segoe UI\", Arial, Helvetica, sans-serif"
    fontSize: "clamp(48px, 7.3vw, 88px)"
    fontWeight: 850
    lineHeight: 0.96
    letterSpacing: "-0.075em"
  headline:
    fontFamily: "\"Segoe UI\", Arial, Helvetica, sans-serif"
    fontSize: "clamp(36px, 5.2vw, 60px)"
    fontWeight: 700
    lineHeight: 1.03
    letterSpacing: "-0.065em"
  body:
    fontFamily: "\"Segoe UI\", Arial, Helvetica, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "\"Segoe UI\", Arial, Helvetica, sans-serif"
    fontSize: "11px"
    fontWeight: 850
    letterSpacing: "0.13em"
    lineHeight: 1.4
components:
  button-primary:
    backgroundColor: "{colors.green-bright}"
    textColor: "{colors.green-deep}"
    height: "49px"
    padding: "0 19px"
  button-dark:
    backgroundColor: "{colors.green}"
    textColor: "{colors.paper}"
    height: "49px"
    padding: "0 19px"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    height: "48px"
    padding: "10px 12px"
---

# Design System: E-Cycle India

## Overview

**Creative North Star: "The Circular Materials Field Guide"**

E-Cycle India turns responsible electronics handling into a clear civic journey: use, repair, pass on, or return to a registered recycler. The visual language joins Indian public wayfinding and repair-shop reference material, using confident typography, ruled routes, and original diagrams to make the process understandable.

The page alternates an energetic forest-green opening with quiet white and pale-green reading areas. Content remains practical and source-aware; controls state what they do, and demo tools disclose when no live service is connected.

**Key Characteristics:**
- Forest green and sharp citron organize attention; white and pale green carry reading.
- Oversized, tightly tracked sans-serif headlines contrast with calm body copy.
- Editorial sections use lines, columns, and custom illustrations instead of repeated cards.
- Functional tools use direct labels and explicit limitations.

## Colors

The palette pairs civic forest greens with bright citron, white, and readable graphite neutrals.

### Primary
- **Leaf Green** (#135a41): Main actions, navigation marks, labels, and illustrated details.
- **Deep Canopy** (#0b382a): Hero, disposal section, and footer fields.

### Secondary
- **Circuit Citron** (#d9ff5b): Hero emphasis, primary action, and high-contrast route labels.

### Neutral
- **Graphite Ink** (#1c2923): Main text and dark illustration strokes.
- **Field-note Muted** (#56665d): Secondary text on light backgrounds.
- **Paper White** (#ffffff): Main reading surface and input fields.
- **Pale Leaf** (#eaf2ec): Supporting reading sections and tool surfaces.
- **Soft Mist** (#f5f7f4): Quiet section backgrounds.
- **Rule Line** (#d8e1da): Dividers, outlines, and structure.

### Named Rules
**The Route-First Rule.** Use green for the action or wayfinding cue, citron for a small decisive highlight, and neutral fields for extended reading.

## Typography

**Display Font:** Segoe UI (with Arial, Helvetica, sans-serif fallbacks)  
**Body Font:** Segoe UI (with Arial, Helvetica, sans-serif fallbacks)  
**Label/Mono Font:** No separate mono face; labels use the interface sans-serif.

**Character:** Compact, assertive headlines give the material-flow story a strong point of view. Body text stays familiar and open for practical reading.

### Hierarchy
- **Display** (850, `clamp(48px, 7.3vw, 88px)`, 0.96 line-height): Homepage promise; tight negative tracking.
- **Headline** (700, `clamp(36px, 5.2vw, 60px)`, 1.03 line-height): Major section titles.
- **Title** (700, 15–23px): Process steps, tool questions, and supporting headings.
- **Body** (400, 16px, 1.6 line-height): General reading, with descriptions kept to comfortable column widths.
- **Label** (850, 11–12px, tracked uppercase): Section markers, route notes, and compact metadata.

### Named Rules
**The Headline-Does-the-Work Rule.** Skip decorative eyebrow copy; use a concise section marker only when it helps visitors navigate the guide.

## Layout

The page uses a centered fluid container capped at 1200px, generous section spacing, and two-column editorial compositions that collapse to one column on smaller screens. At 950px, process steps reduce to two columns; at 760px, navigation becomes a toggle and feature layouts stack; at 520px, stats, forms, and tool controls simplify for narrow screens. Dividers and alignment create rhythm; avoid turning each paragraph into a separate card.

## Elevation & Depth

The system is flat by default. Green fields, pale-green panels, borders, and generous whitespace establish hierarchy; a restrained offset shadow appears only on the dropdown navigation.

## Shapes

Buttons, form fields, and most content panels use square corners for a practical civic-tool character. The brand mark and small illustrative nodes may be rounded; circles belong to the route diagrams rather than general-purpose cards. Thin rules define edges instead of heavy borders.

## Components

### Buttons
- **Shape:** Square-cornered, compact, and direct.
- **Primary:** Citron field with deep-green text; 49px high with 19px horizontal padding.
- **Dark:** Leaf-green field with white text; use for tool submissions and lower-page actions.
- **Secondary:** Transparent white outline in the dark hero.
- **Hover / Focus:** Primary lifts slightly; focus uses a visible citron-contrast outline.

### Inputs / Fields
- **Style:** White surface, graphite text, 1px muted-green border, 48px minimum height, square corners.
- **Focus:** Clear 3px high-contrast outline with offset.
- **Error / Disabled:** Use native validation; never present a disabled or unavailable service as live.

### Navigation
- **Style:** White sticky masthead with strong dark labels and small green chevrons.
- **Desktop:** Group topic links under Learn and Tools; keep the centre-finder and contact links visible.
- **Mobile:** Use the labelled menu toggle; hide the desktop-only masthead action and retain the primary action in the hero.

### Route diagrams
- **Style:** Original SVG lines, device silhouettes, numbered process marks, and concise labels.
- **Use:** Explain what happens to a device across repair, reuse, hand-over, and material recovery.
- **Truth:** Label simplified process illustrations as illustrative; do not imply that they depict a specific recycler's facility.

### Tool panels
- **Style:** White or deep-green working surfaces with labeled native inputs and a direct result area.
- **Use:** Site search routes topics and products to the guide; a 24-category device catalogue summarizes common components and conditional reuse routes; unmatched items offer a Google web-search link. Device age is context, not an expiry prediction. The locator opens an unverified map query; the assistant gives curated guidance; the contact form validates but does not send.
- **Truth:** Category-level parts are not model teardown facts. Never assert universal lifespan, tested condition, or reusable-parts percentage; verify exact models and applicable CPCB battery/e-waste channels.

## Do's and Don'ts

### Do:
- **Do** keep CPCB registration and accepted-item checks explicit wherever a recycler is mentioned.
- **Do** make repair and reuse visible before the final recycling route.
- **Do** build custom diagrams from the green-and-citron route language.
- **Do** keep educational content and tool limitations readable on mobile.

### Don't:
- **Don't** claim that a map result is authorised or verified.
- **Don't** imply that the assistant uses a live AI service or that the contact form transmits a message.
- **Don't** invent environmental savings, centre listings, recycling outcomes, or live statistics.
- **Don't** use generic repeated icon cards where a process, comparison, or useful instruction is clearer.
