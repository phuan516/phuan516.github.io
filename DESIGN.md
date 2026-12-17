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
- **Links:** 1px grey underline that takes the text colour on hover. Navigation underlines on hover only.

## Do's and Don'ts
- Do separate with space: tight inside an item, wide between items, widest between sections.
- Don't add icons, cards or a second accent.
- Don't animate anything but the project focus change.
