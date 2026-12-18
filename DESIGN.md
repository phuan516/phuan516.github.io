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
None. No shadows, rules, boxes or badges. The one exception: project screenshots get a faint 1px edge, square like everything else, so white sites don't melt into the white page.

## Components
- **Section:** 1:2 grid. On screens at least 761px wide and 560px tall the heading sits above its content in the right column, because the left column belongs to the section menu; elsewhere the heading is pinned in the left column (below the top bar) or, under 760px wide, stacks above the content.
- **Hero:** fills the screen on landscape displays and is capped at 75% of the width on tall ones, so portrait screens never open on a blank page.
- **Tap areas:** every standalone link and button is at least 44px tall; hit padding is pulled back with negative margins so text spacing is unchanged.
- **Section menu:** on wide, tall screens it is a vertical list pinned to the top of the left column, its first item level with the section headings, appearing once the hero facts have scrolled past that corner; on phones and short screens it is the site header from the start (the wide-screen link row is hidden there): a slim bar reading "Peter Huang" until the first section, then the current section's name, with a Sections button that opens the full list over the whole screen (page scroll held still; closes on a pick, Close, Escape, or a layout change). The current section gets the ink underline and `aria-current`. Includes the theme switch.
- **Project:** name, year, blurb and links always visible; the + button opens the description, one at a time, and the others turn grey. Projects with a live site show screenshots taken inside the app, below the description: the first spans the column, the rest share one row at a common height (each grows by its own aspect ratio, so the row lands flush with the text edge), and one grey line lists what they show, left to right. Nothing scrolls sideways. Clicking a shot opens the viewer (images in `public/projects/`, listed per project as `shots`; a file ending in `-mobile` is a phone shot).
- **Screenshot viewer:** a native dialog over the whole screen on the page background, like the phone section menu: project name and "2 of 3" top left, Close top right, the shot fitted between them at its own shape, its caption bottom left with Previous and Next bottom right. Arrow keys step through (wrapping), Escape or a click on the shot or the empty space closes, focus returns to the shot that opened it, and the page is held still behind it.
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
- **Screenshot viewer:** fades in over 350ms and the shot settles from 98% scale over 450ms; no motion under reduced motion.
- **Links:** the underline draws in over 350ms and retracts in 200ms.
- **Section menu:** items slide in from the left 30ms apart on wide screens; the phone bar slides down from the top, and the open list's items drop in 30ms apart. The current section name in the bar rolls through a mask like the headline: up when reading on, down when going back (crossfade under reduced motion).
- **Reduced motion:** the headline fades instead of rising, the theme switches instantly, and projects fade open without sliding.
