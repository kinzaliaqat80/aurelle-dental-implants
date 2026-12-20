# Aurelle Dental Implants — Clinic Booking Website

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-073A8C?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-12263F?style=flat-square)

A complete website for a specialist dental implant clinic, built around one job: turning a visitor with a missing tooth into a booked free consultation. Every page carries the same route to that booking — open pricing, patient results, a finance calculator and a working appointment flow with a 14-day calendar and time slots.

The clinic, specialists, prices and patient stories in the interface are sample content created for this portfolio project. The booking flow runs entirely in the browser and ends with an on-screen confirmation reference; no details are sent anywhere and there is no backend behind the demo.

## Live demo

GitHub Pages link to be added after publish.

To publish: repository **Settings → Pages → Build and deployment → Deploy from a branch**, select the `main` branch and the root folder, then add the generated Pages URL here and in the repository About section.

## Screenshots

### Home — consultation booking panel and clinic proof

![Aurelle home page with cobalt hero, patient portrait, testimonial card and free consultation booking panel](screenshots/01-home.png)

### Treatments — category filter, search and open pricing

![Aurelle treatments page with category filters, search and priced treatment cards](screenshots/02-treatments.png)

### Implants — side-by-side comparison

![Aurelle implants page comparing single implant, bridge, full arch and denture options with prices](screenshots/03-implants.png)

### Smile Gallery — before and after slider

![Aurelle smile gallery with a draggable before and after comparison](screenshots/04-smile-gallery.png)

### Book Consultation — treatment, specialist, day and time

![Aurelle booking page with treatment and clinician selection and a consultation summary panel](screenshots/05-book-consultation.png)

### Mobile home

<img src="screenshots/06-mobile-home.png" alt="Aurelle home page on a 390px mobile viewport with sticky booking button" width="320">

## Key features

- **Consultation booking flow** — the home-page panel carries the chosen date, implant type, name and phone into the booking page, where the patient picks a treatment, a specialist, a day from a 14-day calendar (Sundays closed) and a time slot, with some slots already full. Details are validated and the booking ends with a confirmation reference and a summary of what was booked.
- **Open pricing** — every treatment shows its fee, and the Fees page lists the full price table with category filters and search, so cost is answered before the patient has to ask.
- **Finance calculator** — treatment amount, deposit and term produce an accurate monthly figure: 0% finance up to 12 months, 9.9% APR beyond that. A £2,450 single implant over 12 months works out at £204 a month.
- **Suitability quiz** — three questions about missing teeth, denture use and priorities return a recommended implant option with a route into booking.
- **Smile gallery** — a draggable before/after comparison on the featured case, plus patient cases filterable by treatment with a detail view for each.
- **Treatments catalogue** — category filters (Implants, Cosmetic, General), live search and a detail modal per treatment with price and duration.
- **Trust content throughout** — 12,000+ implants placed, 98% success rate, lifetime guarantee, GDC-registered specialists, patient stories and an FAQ covering pain, healing time, aftercare and guarantees.
- **Clinic details** — specialist profiles, opening hours, contact form, newsletter signup and legal pages (privacy, terms, complaints) in modals.
- **Mobile booking** — a sticky "Book free consultation" button keeps the booking one tap away on phones.

## Pages

| Page | What it does |
| --- | --- |
| Home | Hero with booking panel, clinic statistics, implant journey, treatments, patient stories, FAQ |
| Treatments | Filterable, searchable treatment catalogue with prices and detail modals |
| Implants | Comparison table, suitability quiz, treatment process, finance calculator, aftercare FAQ |
| Smile Gallery | Before/after drag slider and patient cases filtered by treatment |
| About | Clinic story, specialist profiles and credentials |
| Fees | Full price table with filters and search, payment plans, finance calculator |
| Book Consultation | Treatment, specialist, 14-day calendar, time slots, validated details, confirmation reference |

## Booking flow

1. The visitor starts in the home-page panel — preferred date, implant type, name and phone — or goes straight to Book Consultation.
2. They choose a treatment and a specialist (or first available).
3. They pick a day from the next 14 days and an available time slot; full slots and Sundays are disabled.
4. Name, phone and email are validated in place, with errors shown next to the field that needs fixing.
5. A summary panel tracks every choice as it is made, and confirming produces a booking reference on screen.

## Design system

- **Palette** — deep cobalt `#073A8C`, warm sand `#C6A15B`, ivory `#FAF6EE`. Cobalt carries the brand, sand is reserved for accents and calls to action, ivory keeps long pages calm and readable.
- **Typography** — Cormorant Garamond for headlines with italic accent words, Jost for body text and labels. Letter-spaced uppercase eyebrows mark each section.
- **Logo** — a custom SVG "A" monogram in fine sand lines inside a square frame, used in the header, footer and favicon.
- **Shape** — sharp corners and fine rules throughout, matching the clinical, precise positioning of the brand. The only curves are the arch-cropped patient photography.
- **Layout** — each of the seven pages has its own composition within the same system, rather than the same blocks repeated.

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | Semantic HTML5, single page with seven routed views |
| Styling | Hand-written CSS with custom properties for the palette and type scale |
| Behaviour | Vanilla JavaScript — routing, booking calendar, filters, quiz, calculators, slider |
| Fonts | Cormorant Garamond and Jost from Google Fonts, with system fallbacks |
| Images | Photographs embedded in the file, so the page works offline and in any export |
| Dependencies | None — no frameworks, no build step |

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

Then visit the local address it prints. Everything, including the booking flow, works from the single file.

## Project structure

```text
.
├── index.html        # The complete site — markup, styles, scripts and embedded photos
├── README.md
├── LICENSE
├── .gitignore
└── screenshots/      # Page captures used in this README
```

The site is deliberately one self-contained `index.html` (about 4.6 MB, most of it embedded photography). That makes it simple to host anywhere — GitHub Pages, Netlify Drop or any static host — with no build step and no broken asset paths.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO. Top Rated on Upwork with 100% Job Success.

Services: custom WordPress websites, WooCommerce stores, landing pages that bring enquiries, website redesign and migration, speed optimisation and WordPress fixes.

## License

Released under the [MIT License](LICENSE).
