# Learnify — Online Learning Platform (Capstone Lab 5)

**Student:** Saksham singh
**Course:** Web Dev  
**Theme:** Online Learning Platform  
**Repository:** (https://github.com/sakshamsingh26/Capstone-OnlineLearning-Lab5)

## Project Overview

Learnify is a fully responsive static landing page built exclusively with **HTML5** and **CSS3** (no JavaScript). It demonstrates semantic document structure, modern Flexbox and CSS Grid layouts, custom `:root` design tokens, smooth hover transitions, keyframe animations, and accessible form controls.

## Sections Implemented

1. **Header & Navigation (`<header>`, `<nav>`):** Brand logo, course search bar, internal anchor navigation links, Login/Sign Up buttons, and an accessible "Skip to main content" link.
2. **Hero Banner (`<section>`):** Full-width soft gradient banner featuring an animated headline (`@keyframes fadeSlideUp`), tagline, course search form, and value highlights.
3. **Popular Categories (`<section>`):** 8 category cards (Development, Design, Business, Languages, Academics, Music, Lifestyle, Science) with inline SVG icons.
4. **Featured Courses (`<section>`, `<article>`):** Visual filter bar (Level, Price, Certificate) paired with a responsive grid of 6 course cards displaying ratings, instructors, badges, and pricing.
5. **Impact Statistics (`<aside>`):** Platform metrics banner showcasing learner and course numbers.
6. **Student Testimonials (`<section>`, `<article>`):** Learner reviews with avatars, star ratings, and quotes.
7. **Pricing Plans (`<section>`, `<article>`):** Three transparent tiers (Starter, Pro Learner, Teams) with feature lists and call-to-action buttons.
8. **Contact & Inquiry Form (`<section>`, `<form>`):** Accessible contact form using `<label>`, `required`, and `placeholder` attributes.
9. **Footer (`<footer>`):** Brand summary, quick navigation links, SVG social icons, and copyright notice.

## Layout Techniques & Responsive Breakpoints

- **CSS Flexbox:** Used for the sticky header, search forms, course card footers, filter toolbar, and button alignment.
- **CSS Grid:** Used for category cards, featured courses, platform statistics, testimonials, pricing plans, contact layout, and multi-column footer.
- **CSS Variables (`:root`):** Centralized colors, fonts, spacing, border radii, shadows, and transitions (`all 0.25s ease`).
- **Breakpoints:**
  - **Desktop (`>= 1024px`):** Multi-column grids (4-column categories, 3-column courses/testimonials/pricing) and horizontal navigation bar.
  - **Tablet (`<= 1024px`):** Adaptive 2-column and 3-column card grids with wrapped search bar.
  - **Mobile / Small Tablet (`<= 768px`):** Single-column grids across all sections and vertically stacked header items.
  - **Small Mobile (`<= 480px`):** Adjusted root font size, full-width header action buttons, and stacked filter controls.

## How to Run Locally

1. Clone the repository:
   ```bash
   git clone (https://github.com/sakshamsingh26/Capstone-OnlineLearning-Lab5.git)
   ```
2. Open the project folder and double-click `index.html` (or launch it with the VS Code **Live Server** extension) to view it in any modern browser.

## Live Demo (GitHub Pages)

- **Live Site:** [https://dishankhatana.github.io/capstone-Dishan-Khatana-lab5/](https://dishankhatana.github.io/capstone-Dishan-Khatana-lab5/)

## Screenshots

### Desktop View
![Desktop Screenshot](images/screenshot-desktop.PNG)

### Mobile View
![Mobile Screenshot](images/screenshot-mobile.png)
