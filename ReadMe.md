# A Guide to Movie Genres

A four-page static HTML website exploring popular movie genres, built as part of an HTML Markup Assessment. The site covers Drama, Action, and Animated genres with descriptive content, images, a data table, and a review form.

---

## Project Structure

```
guide-to-movie-genres/
├── index.html          # Home page
├── drama.html          # Drama genre page
├── action.html         # Action genre page
├── animated.html       # Animated genre page
├── styles.css          # Shared stylesheet (all pages)
├── images/
│   ├── genre-popularity-infographic.avif
│   ├── drama-genre-preview.avif
│   ├── action-genre-preview.avif
│   ├── animated-genre-preview.avif
│   ├── animated-banner.avif
│   ├── die-hard-movie.avif
│   ├── the-matrix-movie.avif
│   ├── john-wick-movie.avif
│   ├── forrest-gump-movie.avif
│   ├── schindlers-list-movie.avif
│   └── casablanca-movie.avif
├── icons/
│   ├── social-media-icon-1.svg
│   ├── social-media-icon-2.svg
│   ├── social-media-icon-3.svg
│   └── social-media-icon-4.svg
└── README.md
```

---

## Pages

| File | Title | Description |
|------|-------|-------------|
| `index.html` | Home | Introduction to movie genres, genre previews, global rankings, and external resources |
| `drama.html` | Drama | Genre overview and top 3 drama film recommendations |
| `action.html` | Action | Genre overview, featured films, and a domestic box office stats table |
| `animated.html` | Animated | Genre overview, featured banner image, and a movie rating/review form |

---

## Technologies Used

- **HTML5** — semantic markup (`header`, `nav`, `main`, `section`, `article`, `figure`, `footer`, `form`, `table`)
- **CSS3** — custom properties, CSS Grid, Flexbox, transitions, keyframe animations
- **Google Fonts** — [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) and [DM Sans](https://fonts.google.com/specimen/DM+Sans)
- No JavaScript frameworks or libraries — plain HTML and CSS only

---

## Design

The site uses a **cinematic editorial** aesthetic:

- **Colour palette:** warm parchment (`#f5f1ea`), deep ink black (`#0d0d0d`), antique gold (`#c8973a`), and muted cream (`#ece8e0`)
- **Typography:** Playfair Display for display headings; DM Sans for body text and UI elements
- **Layout:** CSS Grid for the genre card grid, movie card split-layouts, and the two-column ranking/resources section
- **Motion:** CSS keyframe fade-up animations on page load; image zoom and card lift on hover
- **Responsive:** adapts to mobile via a single breakpoint at 900px and 600px

---

## How to Run

This is a static website with no build step or dependencies required.

1. Clone or download the project folder.
2. Open `index.html` in any modern web browser.
3. Navigate between pages using the links in the header navigation.

> **Note:** Google Fonts are loaded from an external CDN. An internet connection is required for custom typography to render. The site remains fully functional without it, falling back to Georgia and system sans-serif fonts.

---

## HTML Structure Highlights

- The `<header>` (including `<nav>`) and `<footer>` are **identical across all four pages**, ensuring consistent navigation and branding.
- Navigation links use `aria-current="page"` to indicate the active page for screen readers and CSS styling.
- All images include descriptive `alt` attributes following accessibility best practices.
- Image files use lowercase, hyphenated, semantically meaningful names (e.g. `forrest-gump-movie.avif`).
- The box office table on `action.html` uses `<thead>`, `<tbody>`, and `scope="col"` attributes for accessibility.
- The review form on `animated.html` uses a `<fieldset>` and `<legend>` to group the radio button rating inputs.

--- 

## Validation

Each page has been structured to produce a clean document outline with no skipped heading levels. HTML can be validated using the [W3C Markup Validation Service](https://validator.w3.org/).

---

## Academic Disclaimer

This website was created for academic purposes only. &copy; 2025