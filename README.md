# CoffeeHub — Responsive Coffee Shop Website Prototype

**Developer:** Shihab Patowary  
**Project type:** Individual academic project / front-end prototype  
**Institution:** Southeast University, Department of Computer Science and Engineering  
**Course report date:** 8 June 2026

CoffeeHub is a responsive coffee shop website prototype presenting a customer-facing café experience and an administrative interface concept. The project explores the layout and interaction flow for browsing a menu, viewing product details, using a cart and checkout screen, making a reservation enquiry, contacting the café, and navigating sample administration screens.

> **Implementation note:** This repository contains the front-end prototype supplied in the first uploaded archive. It does not contain a Node.js backend, MySQL database, real authentication, persistent order/reservation storage, email delivery, or a payment gateway. Form submissions and administrative actions are demonstrations only.

## Preview the project

1. Download or clone this repository.
2. Open `index.html` in a browser, or open the folder in VS Code and run it with Live Server.
3. An internet connection is required because Tailwind CSS and Font Awesome are loaded from CDNs.

## Implemented in this prototype

- CoffeeHub landing page and navigation.
- Menu cards with coffee images, descriptions, and prices.
- Product-detail modal.
- Cart and checkout interface demonstration.
- Reservation form interface.
- Order-history view with sample content.
- Contact form interface.
- Sign-in and registration screens.
- Admin entry screen and sample dashboard.
- Product, order, and user management screens.
- Responsive utility styling using Tailwind CSS.

## Technology used in the supplied implementation

- HTML5
- Tailwind CSS (CDN)
- JavaScript (inline view switching, modal and form-demo interactions)
- Font Awesome 6 (CDN)
- Local JPEG assets in `assets/`

The submitted course report proposes a broader system stack—HTML5, CSS3, JavaScript, Bootstrap, Node.js, and MySQL. Those backend/database components are documented as proposed requirements in the report; they are not present in the supplied front-end source code. See [`docs/IMPLEMENTATION-STATUS.md`](docs/IMPLEMENTATION-STATUS.md).

## Project documentation

- [`docs/PROJECT-REPORT-SUMMARY.md`](docs/PROJECT-REPORT-SUMMARY.md) — summary of the submitted System Analysis, Design, and Specification report.
- [`docs/IMPLEMENTATION-STATUS.md`](docs/IMPLEMENTATION-STATUS.md) — clear distinction between the supplied front-end prototype and the wider proposed system.
- [`docs/ATTRIBUTION-AND-ASSET-NOTES.md`](docs/ATTRIBUTION-AND-ASSET-NOTES.md) — notes about the two source archives and shared image assets.
- [`docs/diagrams/`](docs/diagrams/) — use-case, data-flow, and entity-relationship diagrams extracted from the course report.

## Scope disclaimer

CoffeeHub is an academic front-end prototype, not a deployed commercial ordering platform. The checkout screen does not charge a card or mobile wallet; the reservation form does not create a real booking; login and admin screens do not authenticate users; and management screens do not save changes to a database.

## Authorship

This repository identifies Shihab Patowary as the individual developer of the CoffeeHub implementation, based on the developer's clarification. The original submitted course report cover page lists two names; the original report has not been altered or republished in this repository.
