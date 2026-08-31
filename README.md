# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Screenshot of the four card feature section solution](./screenshot.jpg)

### Links

> ✏️ **Fill these in:** once you've pushed this to GitHub and deployed it (GitHub Pages / Vercel / Netlify all work), replace the two lines below.

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Flexbox
- Mobile-first workflow

### What I learned

> ✏️ **Write this yourself** — it's the most valuable part of the README, both for you looking back later and for anyone in the community reading your solution. A few prompts to get you started, based on what actually came up while you built this:
>
> - You placed the desktop cards in their asymmetric layout (Supervisor and Calculator each spanning two rows, Team Builder/Karma stacked in the middle) using named classes with explicit `grid-column`/`grid-row`. What made you choose that approach over `nth-child`?
> - The heading only broke into two lines correctly at some screen widths until you added a `<br>` — what did that teach you about how text wrapping works versus an explicit line break?
> - You changed a `box-shadow` from a solid color to an `rgba()` value partway through. What's the difference in what alpha transparency does there?
>
> Drop in a code snippet or two if you want — the template shows the syntax below:
>
> ```css
> .card {
>   background-color: var(--white);
>   box-shadow: 0 0.25rem 1rem rgba(84, 84, 84, 0.15);
> }
> ```

### Continued development

> ✏️ **Write this yourself** — what would you want to get more comfortable with next? (e.g. CSS Grid vs Flexbox decisions, responsive design without fixed breakpoints, accessibility beyond alt text.)

### Useful resources

> ✏️ **Optional** — list anything (an MDN page, a video, a forum answer) that actually helped you while building this. Delete this section if nothing comes to mind.

### AI Collaboration

- **Tool used:** Claude (Claude Code)
- **How it was used:** After finishing a first pass on my own, I asked Claude to review my HTML/CSS against the provided design files and rate it. It rendered my page in a headless browser at several screen widths and compared it directly to the JPG designs and style guide, which surfaced a few real bugs I couldn't see just by reading the CSS:
  - My heading only broke into two lines by coincidence at certain widths — at in-between screen sizes it collapsed onto one line.
  - My page background and card background were both resolving to the same color (transparent → white), so cards had no visual separation from the page except their shadow.
  - A paragraph color was inconsistent with the rest of my body text.
- **What worked well:** Claude pointed out *what* was wrong and *why*, with specific file/line references, but let me write the actual fixes myself — including one round where my first attempt at the background fix didn't fully solve it, and I had to reason through why before trying again.
- **What I'd change:** *(your turn — was there anything you wish it had explained differently, or a point where you got stuck?)*

A second review pass compared the finished solution's rendered [screenshot.jpg](./screenshot.jpg) directly against the desktop/mobile design JPGs (pixel layout matched closely) and read through the HTML/CSS line by line. It found smaller, non-visual issues that a screenshot comparison alone wouldn't catch:
  - `.card h2` never set its own `font-weight`, so the bold card titles were relying on the browser's default `bold`, which isn't one of the font weights actually loaded (`400`/`600`) — an implicit dependency on synthetic bolding rather than an explicit style. Fixed by adding `font-weight: 600`.
  - The top-border accent colors were assigned with `:first-child` / `:nth-child(2)` / `:nth-child(3)` / `:last-child`, while the desktop grid placement two rules below used semantic classes (`.card.supervisor`, etc.) for the exact same four cards — two different selector strategies for one job, and the positional one would silently break if a card were ever reordered. Unified both under the class-based approach.
  - The Google Fonts `@import` pulled weight `200`, which nothing in the CSS ever used — dead network weight on every page load. Removed it, keeping only `400`/`600`.
  - A leftover `list-style: none;` sat in the `body` rule from a boilerplate reset, but the page has no lists — it did nothing. Removed.
  - Indentation was inconsistent in a few places (HTML section nesting, the desktop media query's brace alignment), which didn't affect rendering but made the source harder to scan. Normalized to 2-space indentation throughout.

## Author

> ✏️ **Fill these in / delete any you don't want to share.**

- Frontend Mentor - [@AshDev0](https://www.frontendmentor.io/profile/AshDev0)
- GitHub - [@AshDev0](https://github.com/AshDev0)
