# Risij.uk Static Blog - Obsidian Theme

This is a pure HTML and CSS static blog created for Risij.uk, reimagined with a sophisticated, professional, and dark "Obsidian" theme. It is designed to be a fast, SEO-friendly, and responsive platform providing expert analysis on weekly supermarket offers, with all content in German.

## Project Overview

*   **Frameworks:** None. This project uses pure, semantic HTML5 and modern CSS3.
*   **Styling:** Custom CSS using Flexbox and Grid for a responsive, mobile-first layout. The "Obsidian" theme uses a dark charcoal/obsidian palette with warm gold accents.
*   **Dependencies:** None, except for the "Roboto Slab" font loaded from Google Fonts for typography.
*   **Language:** German
*   **Theme:** Obsidian (Sophisticated, dark, professional)
*   **Font:** Roboto Slab (Serif)
*   **Tone of Voice:** Professional & Authoritative

## File Structure

The project is organized into several HTML files and a single CSS file for styling:

```
/
|-- index.html             # Homepage (Startseite)
|-- offers.html            # Offers landing page (Angebote)
|-- news.html              # News/Blog landing page (Nachrichten)
|-- about.html             # About Us page (Über Risij.uk)
|-- contact.html           # Contact page (Kontakt)
|
|-- styles.css             # All CSS styles for the entire site
|
|-- aldi-offers.html       # Article page for Aldi
|-- asda-offers.html       # Article page for Asda
|-- co-op-offers.html      # Article page for Co-op
|-- costco-offers.html     # Article page for Costco
|-- farmfoods-offers.html  # Article page for Farmfoods
|-- iceland-offers.html    # Article page for Iceland
|-- lidl-offers.html       # Article page for Lidl
|-- morrisons-offers.html  # Article page for Morrisons
|-- sainsburys-offers.html # Article page for Sainsbury's
|-- spar-offers.html       # Article page for Spar
|-- tesco-offers.html      # Article page for Tesco
|-- waitrose-offers.html   # Article page for Waitrose
|
`-- README.md              # This file
```

## How to Use

1.  **Clone/Download:** Get all the files and place them in a single folder.
2.  **View:** Open `index.html` in any modern web browser to view the homepage.
3.  **Navigation:** All pages are linked together through the navigation menu, article links, and footer links.
4.  **Deployment:** These files can be deployed to any static web hosting service (like Netlify, Vercel, GitHub Pages, or a traditional web server) without any build process.

## Design Choices

*   **Mobile-First:** The CSS is written to support small screens by default and then scales up for larger screens using media queries.
*   **CSS Variables:** The `styles.css` file uses CSS custom properties (variables) for the color scheme and font families, making it easy to change the theme.
*   **Semantic HTML:** Tags like `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, and `<footer>` are used to improve accessibility and SEO.
*   **Accessibility:** Efforts were made to ensure high color contrast (WCAG AA compliant), keyboard-navigable links, and semantic structure suitable for screen readers.
