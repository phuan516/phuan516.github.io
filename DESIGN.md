---
name: Peter Huang portfolio
description: Minimalist single-page resume where space is the only divider
colors:
  bg: "#ffffff"
  ink: "#111111"
  muted: "#666666"
  accent: "#007a3d"
  bg-dark: "#111111"
  ink-dark: "#f2f2f2"
  muted-dark: "#9c9c9c"
  accent-dark: "#3fd07f"
typography:
  display:
    fontFamily: "Schibsted Grotesk, Helvetica, Arial, sans-serif"
    fontSize: "clamp(2.5rem, 7.2vw, 6rem)"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.035em"
  headline:
    fontSize: "2rem"
    fontWeight: 500
    lineHeight: 1
  contact-email:
    fontSize: "clamp(1.5rem, 5vw, 3.5rem)"
    fontWeight: 400
    lineHeight: 1.1
  title:
    fontSize: "1.375rem"
    fontWeight: 500
    lineHeight: 1.35
  body:
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontSize: "0.9375rem"
    fontWeight: 400
---

# Design System: Peter Huang portfolio

Values live in `src/styles/tokens.css`.

## Overview
Nothing is drawn. Words and space carry the whole page.

## Colors
Black, white and one grey. Green is reserved for availability and the email address; using it elsewhere removes its meaning. Grey is for dates, stacks and receding projects.

## Typography
One self-hosted family, two weights (400 and 500). Hierarchy comes from size first.

## Elevation
None. No shadows, rules, boxes or badges.

## Components
- **Section:** 1:2 grid, name pinned left while content scrolls right. Collapses to one column at 760px.
- **Project:** name, year, blurb and links always visible; the + button opens the description, one at a time, and the others turn grey.
- **Links:** a 1px grey underline at rest; on hover an ink line draws over it from the left. Navigation links rest without one. The big contact email uses 2px.
- **Standalone links and text buttons** (nav, theme, Copy, Back to top) get a 44px tall hit area via `.link--target`; inline links in text keep their natural size.
- **Contact:** a quiet Copy button beside the email confirms with "Copied" for two seconds.

## Do's and Don'ts
- Do separate with space: tight inside an item, wide between items, widest between sections.
- Don't add icons, cards or a second accent.
- Don't add scroll-triggered reveals or hover lifts. Motion is reserved for the moments listed under Motion.

## Motion
One curve for everything, `--ease-out` (cubic-bezier(0.16, 1, 0.3, 1)); arrivals take longer than exits.
- **Opening:** the two headline lines rise out of their own masks (0.9s, 90ms apart), then the facts fade in.
- **Theme switch:** the new theme spreads in a circle from the toggle (View Transitions, 650ms).
- **Project:** the description slides open on grid rows; the + rotates into a −; other rows fade to grey.
- **Links:** the underline draws in over 350ms and retracts in 200ms.
- **Reduced motion:** the headline fades instead of rising, the theme switches instantly, and projects fade open without sliding.
