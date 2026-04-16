# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file static personal resume/portfolio website for 陈冠宇 (Guanyu Chen), a merchandise planning manager at bigoffs. No build tools, frameworks, or dependencies — everything lives in `index.html`.

## Architecture

All HTML, CSS, and JavaScript are in one file (`index.html`):

- **CSS variables** defined in `:root` control the color palette (`--ink`, `--paper`, `--warm`, `--muted`, etc.)
- **Fonts** loaded from Google Fonts: Cormorant Garamond (serif headings), DM Sans (body), Noto Serif SC (Chinese text)
- **Sections** in order: Hero → About (`.about`) → Experience (`.experience`) → Education (`.education`) → Contact (`.contact`) → Footer
- **Animations**: `.fade-up` class + IntersectionObserver script at bottom of `<body>` triggers entrance animations on scroll; skill bars use CSS `@keyframes fillBar`
- **Avatar image**: `avatar.png` expected in the same directory as `index.html`

## Development

Open `index.html` directly in a browser — no server needed. For live reload during editing, any static file server works:

```bash
python3 -m http.server 8080
# Then open http://localhost:8080/index.html
```

## Content & Styling Notes

- Chinese text uses `font-family: 'Noto Serif SC'`; English headings use `'Cormorant Garamond'`
- The featured experience entry (bigoffs, current role) uses `.exp-item.featured` with left accent border and warm accent color
- Responsive breakpoint at `900px` collapses two-column layouts to single column
- The noise texture overlay is an inline SVG data URI on `body::before`
- Color scheme: warm red accent (`--warm: #e84a2e`) on paper background (`--paper: #f5f2ec`) with ink text (`--ink: #0e0e0e`)

## Making Changes

When updating content:
- **Experience entries**: Add new `.exp-item` divs in the `.exp-list`. Use `.exp-item.featured` for the current/primary role
- **Skills**: Modify skill bars in `.about-skills` section; adjust `width` percentage in inline styles
- **Contact info**: Update `.contact-item` entries in the contact section
- **Colors**: Change CSS variables in `:root` to adjust the entire color scheme at once

When testing changes, verify:
- Responsive layout at mobile width (< 900px)
- Fade-up animations trigger on scroll
- All fonts load correctly (check Network tab if issues arise)
