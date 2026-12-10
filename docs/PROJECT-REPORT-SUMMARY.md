# Project Report Summary

## Source document

**Title:** *System Analysis, Design, and Specification for A Responsive Coffee Shop Website System*  
**Institution:** Southeast University, Department of Computer Science and Engineering  
**Document type:** Lab Report  
**Submission date:** 8 June 2026

The original report cover page lists Shihab Patowary and Al Forhad under “Prepared By”. This repository credits Shihab Patowary as the individual developer, based on his clarification about the actual contribution. The original academic report has not been edited.

## 1. Project overview and objective

The report's goal is to design and develop a modern responsive coffee shop website that works on mobile, tablet, and desktop devices. The website is intended to showcase the brand, display the menu, provide contact details, attract customers, and help increase sales.

## 2. Features described in the report

### Customer / user panel

1. View the menu with prices and images.
2. Online ordering system.
3. Table reservation.
4. Secure online payment.
5. Contact form.
6. Customer registration and login.
7. View order history and submit reviews.

### Admin panel

1. Admin login.
2. Add, edit, and delete menu items.
3. Manage orders.
4. Manage reservations.
5. Manage users.
6. Update website content.
7. View sales reports.

## 3. Project schedule (Gantt chart)

| Task | Start | Finish | Duration (days) |
|---|---:|---:|---:|
| Planning | 15 Feb 2026 | 8 Mar 2026 | 21 |
| Analysis | 8 Mar 2026 | 27 Mar 2026 | 19 |
| Design | 27 Mar 2026 | 14 Apr 2026 | 18 |
| Implementation | 14 Apr 2026 | 30 Apr 2026 | 16 |
| Testing | 30 Apr 2026 | 12 May 2026 | 12 |
| Product delivery | 12 May 2026 | 18 May 2026 | 6 |

## 4. Estimated budget

| Cost category | Item | Estimated cost (BDT) |
|---|---|---:|
| Planning | Team meeting and discussion | 3,000 |
| Planning | Internet and communication | 2,000 |
| Development | Domain (1 year) | 1,200 |
| Development | Hosting (1 year) | 3,000 |
| Development | Development tools and software | 2,500 |
| Equipment | Laptop (personal use) | 0 |
| Equipment | Electricity and miscellaneous | 3,000 |
| Design and testing | UI/UX design | 4,000 |
| Design and testing | Testing and debugging | 3,000 |
| Deployment and maintenance | Website maintenance (1 year) | 4,000 |
| **Total** |  | **25,700** |

## 5. System requirements stated in the report

### Hardware

- Server: minimum 8 GB RAM, 256 GB SSD storage, dual-core processor.
- Client devices: desktop, laptop, tablet, or smartphone with internet access.
- Minimum screen resolution stated: 1024 × 768.

### Software

- Frontend: HTML5, CSS3, JavaScript, Bootstrap.
- Backend: Node.js.
- Database: MySQL.
- Web server: Apache / Nginx.
- Server operating system: Windows / Linux Server.
- Browser support: current versions of Chrome, Firefox, Edge, and Safari.

## 6. User and functional requirements

The report describes customer capabilities for menu browsing, registration/login, ordering, table reservations, online payments, contact, order history, and reviews. Admin capabilities include menu CRUD, order and reservation management, user management, content updates, and sales reporting.

The nine functional requirements are:

- **FR1:** Customers can create accounts and log in securely.
- **FR2:** The system displays menu items with names, prices, and images.
- **FR3:** Customers can place orders through the website.
- **FR4:** Customers can reserve tables online.
- **FR5:** The system provides a secure online payment option.
- **FR6:** Order details and customer information are stored in a database.
- **FR7:** Admin can add, update, and delete menu items.
- **FR8:** Admin manages customer orders and table reservations.
- **FR9:** The system generates sales and customer-activity reports.

## 7. Non-functional requirements

The report specifies:

- Performance: page loading within 3 seconds.
- Security: protect passwords and payment information through encryption.
- Usability: simple, user-friendly, mobile-responsive interface.
- Reliability: target 99% uptime.
- Scalability: support multiple simultaneous users.
- Maintainability: structured code that is easy to update.
- Backup: regular database backups to prevent data loss.

These are requirements stated in the report, not measured performance or security results from the supplied front-end prototype.

## 8. SDLC model selection

The report uses weighted evaluation criteria including user experience, responsive design, visual design and branding, functionality, performance, content quality, SEO, security, and delivery speed.

| SDLC model | Weighted total score |
|---|---:|
| Waterfall | 96 |
| V-Model | 118 |
| Iterative | 120 |
| Incremental | 128 |
| Spiral | **156** |
| Agile | 140 |

The report selects the **Spiral Model**, explaining that iterative design improvements and risk management make it suitable for the responsive coffee website. It describes Agile as flexible but less structured, and the V-Model as quality-oriented but too rigid for dynamic design changes.

## 9. Diagrams included in the report

- Use-case diagram.
- Data-flow diagrams (DFD-0 and DFD-1).
- Entity-relationship (E-R) diagram.

The extracted diagrams are included in [`diagrams/`](diagrams/).

## 10. System testing section in the report

The report includes test-case tables for authentication and functional modules. It records sample sign-up/login cases and marks menu visualization, online ordering/cart, table reservation, and admin content-update tests as “Ok”. The report states that the test metrics were compiled and verified by its QA team engineers.

**Important distinction:** These are entries in the submitted report. The supplied `index.html` is a front-end-only prototype; it does not contain a server, database, or real authentication/payment/reservation processing. Do not present the report's test table as proof that those backend functions exist in this code package.

## 11. Risk analysis in the report

The report identifies:

- Frequent changes in client design requirements — technical risk, very high impact.
- Poor system response during high traffic — reliability risk, medium impact.
- Data corruption or loss from hosting/application faults — technical risk, high impact.
- Unauthorized database/admin-console access — security risk, low impact as recorded in the report.
- Personnel entry errors in administrative sales charts — training/data risk, high impact.

Mitigation ideas include iterative reviews, requirement baselines, database indexing, caching, load testing, regular backups, disaster recovery, role-based access, stronger admin authentication, and staff training.

## 12. Discussion and conclusion

The report concludes that defining system, user, functional, and non-functional requirements helps establish the expected system needs and user expectations for an efficient, secure, responsive, and convenient coffee shop website for customers and administrators.
