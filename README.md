# Capstone – LearnNest (Online Learning Platform)

## Project title & theme
**LearnNest** – an Online Learning Platform landing page (Theme 1: Online Learning Platform).

## Sections implemented
- **Header / Nav** – logo, brand name, internal navigation links, dropdown menu, and a "Skip to main content" link
- **Hero / Banner** – title, tagline and call-to-action buttons with a slide-in keyframe animation
- **Courses** – 6 course cards in a CSS Grid, with a visual-only filter sidebar (`<aside>`)
- **Testimonials** – 3 student reviews
- **Pricing** – Free, Pro and Team plans
- **FAQ** – accordion built with `<details>` / `<summary>`
- **Contact form** – labels, `required` and placeholders
- **Footer** – contact links, SVG social icons, copyright

## Breakpoints & layout techniques
- Breakpoints: **1400px+** (large desktop), **1024px** (small desktop/tablet), **768px** (tablet, grids become single column and header stacks), **480px** (mobile)
- Flexbox for header, hero, footer and form; CSS Grid for the card layouts
- CSS variables in `:root`, relative units (`rem`, `%`), semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`)
- Hover effects, `transition: all 0.25s ease`, and a keyframe animation on the hero
- Accessibility: meaningful `alt` text, `aria-label`s, labels on every form field, good contrast, lightweight SVG images

## How to open
1. Download or clone the repository.
2. Open `index.html` in any browser (double-click it).
3. Optional GitHub Pages link: `https://<your-username>.github.io/<repo-name>/`

## Screenshots
Add `screenshot-desktop.png` and `screenshot-mobile.png` (taken with Chrome's F12 device toolbar) to this folder.
