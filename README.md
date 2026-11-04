<div align="center">

# Namaa

### Home page front end for Namaa, a pest control and landscaping company in Egypt

A responsive Bootstrap 5 business home page with an animated hero slider, services, programs, a lightbox gallery, team and client sections, articles and a contact footer.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.0-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![jQuery](https://img.shields.io/badge/jQuery-3.4.1-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
<br>
[![Live on Netlify](https://img.shields.io/badge/Live_on-Netlify-00C7B7?logo=netlify&logoColor=white)](https://grand-cheesecake-e89f55.netlify.app/)

**[Live demo](https://grand-cheesecake-e89f55.netlify.app/)** ·
**[Production site](https://www.namaaegy.com/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Namaa home page on desktop: top bar with phone number, navigation and full-width hero slider with thumbnail cards" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Namaa home page on an iPhone 13 viewport"></td>
    <td width="67%" valign="top"><img src="docs/screenshots/desktop-about.jpg" alt="About Us section with 20 years of experience badge and Objectives, Vision, Missions and Value cards"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>About Us section</sub></td>
  </tr>
</table>

---

## Overview

**Client project.** Namaa is a real company in Egypt that offers pest control, sterilization and disinfection, and landscaping ([namaaegy.com](https://www.namaaegy.com/)). This repository holds the front end of the **English home page** as a single static file, `en.html` (`index.html` redirects to it). The layout started from a Bootstrap business template and was adapted to the company's content, colours and sections.

Good to know before you browse the code:

- The repo is self-contained: the site's own CSS, JS, plugins and images live in `assets/frontend/` (photos and logos under `assets/frontend/img/storage/`). Only public CDNs are used for jQuery, Bootstrap JS, Font Awesome, Bootstrap Icons, Google Fonts, AOS, ScrollReveal and Slick.
- Menu links (About, Programs, Articles, Galleries, Contact, Arabic version) point to the live site. Only the home page is in this repo.

## Features

- **Top bar and sticky navbar:** Facebook link, a click-to-call phone number, the logo and an EN / العربية language dropdown (the Arabic page is on the live site). The navbar collapses into a menu on small screens.
- **Hero slider** written in plain JavaScript (`assets/frontend/js/main.js`): four full-screen slides with a thumbnail strip, prev / next buttons and autoplay every 7 seconds.
- **About Us:** "20 years of experience" badge, company introduction and Objectives / Vision / Missions / Value cards.
- **Services:** sterilization and disinfection, landscaping, and insect and rodent control, plus a "Company profile" call-to-action band.
- **Programs** (fruit fly, flea and kitchen weevil control, taken from the live programs page), **Articles** (cards linking to posts on the live site) and **Team members**.
- **Gallery** of six project photos that open in a lightbox (Lightbox2).
- **Clients** logo carousel (Slick, autoplay, 4 / 3 / 1 logos depending on screen width).
- **Footer** with the office address, clickable phones and email, business hours, quick links and a **call-back form** (name and phone, validated in the browser) that opens WhatsApp with the details pre-filled, since the static demo has no back end.
- **SEO basics:** `lang`/`dir`, descriptive title and meta description, canonical and `hreflang` links pointing to the production site, Open Graph tags.
- **Animations** on scroll with WOW.js + Animate.css, AOS and ScrollReveal; a back-to-top button with eased scrolling.

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup | HTML5 (single page, `en.html`) |
| Styling | Bootstrap 5, custom template CSS (`style.css`, `carsoul_2.css`), Google Fonts (Libre Baskerville, Open Sans) |
| Icons | Font Awesome 5.10, Bootstrap Icons 1.4.1 |
| Scripting | jQuery 3.4.1, vanilla JavaScript hero slider |
| Plugins | Owl Carousel, Slick 1.6, Lightbox2, WOW.js, Animate.css, AOS 2.3.1, ScrollReveal, Waypoints, Counter-Up, jQuery Easing, Parallax |
| Hosting | Netlify (demo); the production site runs on the client's domain |

## Project structure

```text
.
├── index.html                  # redirects to en.html
├── en.html                     # English home page
├── assets/frontend/
│   ├── css/                    # bootstrap.min.css, style.css, carsoul_2.css
│   ├── js/main.js              # hero slider, sticky navbar, back-to-top, carousels
│   ├── lib/                    # animate, owlcarousel, lightbox, wow, waypoints, counterup, easing, parallax
│   └── img/                    # logo, banner, about image; storage/ holds the slider, service, gallery, team, client and article images
└── docs/screenshots/           # images used in this README
```

## Getting started

There is nothing to build. Clone the repo and open `en.html` in a browser, or serve the folder:

```bash
git clone https://github.com/Eslamraafat1/Namaa.git
cd Namaa
npx serve .        # then open http://localhost:3000
```

An internet connection is still needed for the public CDNs (jQuery, Bootstrap JS, Font Awesome, Google Fonts and the animation/carousel libraries); everything else is in the repo.

## Known limitations

- **Home page only.** About, Programs, Articles, Galleries, Contact and the Arabic version are pages of the live Laravel site and are linked, not included.
- **No back end.** The footer call-back form opens WhatsApp instead of saving to a server.
- **Copy matches the production site,** which is the client's content (including small wording issues); program titles were added from the live programs page because the home page only labelled them "The first/second/third program".
- **The Netlify demo is not deployed from this repository** (it serves its own `index.html` and has no `en.html`), so it does not update when the repo changes.

## Deployment

A demo copy is hosted on **Netlify** (a separate upload, not built from this repo): [grand-cheesecake-e89f55.netlify.app](https://grand-cheesecake-e89f55.netlify.app/). The production website is [www.namaaegy.com](https://www.namaaegy.com/).

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)

---

© Namaa. Code shared for portfolio purposes.
