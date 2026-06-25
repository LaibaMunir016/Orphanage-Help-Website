# Hope Haven Orphanage — Landing Page

A responsive, single-page website for an orphanage/charity, built with Bootstrap 5 and vanilla JavaScript. Designed to introduce the organization's mission, showcase its programs, display impact statistics, and convert visitors into donors, volunteers, or sponsors.

## Features

- **Responsive navbar** with smooth-scroll navigation to page sections
- **Hero section** with background image and primary calls-to-action (Donate / Volunteer)
- **Mission & Vision** overview cards
- **Animated statistics counters** (children supported, staff, years of service, success stories) that count up when scrolled into view, using the Intersection Observer API
- **Activities & Programs** grid covering education, sports, arts, health, life skills, and music
- **"How to Help" section** with three engagement paths: Donate, Volunteer, Sponsor a Child
- **Contact / inquiry form** (front-end only — no backend wired up yet)
- **Newsletter signup** field in the footer
- **Back-to-top button** that appears after scrolling
- Fully responsive layout for mobile, tablet, and desktop

## Tech Stack

- **HTML5**
- **CSS3** (custom properties / CSS variables for theming)
- **Bootstrap 5.3.2** (via CDN)
- **Font Awesome 6.4.2** (via CDN)
- **Google Fonts** — Poppins & Open Sans
- **Vanilla JavaScript** (no build tools or frameworks required)

## Getting Started

No installation or build step required.

1. Clone or download this repository
2. Open `index.html` directly in a browser, or serve it with any static file server:

```bash
# Python
python3 -m http.server 8000

# Node (http-server)
npx http-server
```

3. Visit `http://localhost:8000` in your browser

## Project Structure

```
.
├── index.html      # Single-file site (HTML, CSS, and JS all included)
└── README.md
```

## Customization

- **Colors / theme**: edit the CSS variables at the top of the `<style>` block (`--primary-color`, `--secondary-color`, etc.)
- **Statistics**: update the `data-count` attributes on `.stat-number` elements to change the animated counter values
- **Content**: replace placeholder text, contact details, and the hero background image URL as needed
- **Form & newsletter submission**: currently front-end only — connect to a backend endpoint, form service (e.g. Formspree, Netlify Forms), or your own API to actually receive submissions

## Known Limitations

- Contact form and newsletter signup do not currently send data anywhere (no backend integration)
- All content (stats, staff numbers, contact info) is placeholder/sample data
- Social media and "Donate"/"Volunteer"/"Sponsor" buttons link to `#` and need real destinations
