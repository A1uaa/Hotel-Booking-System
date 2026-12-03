# Project Analysis & Design — Hotel Booking System (Team 12)

## 1. Aim
To design and implement a full-stack web-based Hotel Booking System that automates room discovery, reservation management, front-desk operations, payment recording, and administrative reporting on top of a normalized relational database.

## 2. Objectives
1. Design and implement a relational database covering user accounts and profiles, room inventory, bookings, extras, payments, payment receipts, favorites, reviews, notifications, audit records, and contact messages. Represent check-in and check-out through booking status transitions.
2. Develop a Python/Django REST API (`backend/api/`, `backend/hotel/`) supporting authentication, room inventory CRUD, overlap-safe reservations, payment tracking, review moderation, and operational reporting.
3. Build a responsive Angular/TypeScript Single-Page Application (`frontend/`) with 3-language support (English, Russian, Kazakh), interactive room availability search, member accounts, and a role-based Staff Admin Portal protected by `staffGuard`.
4. Enforce security and data-integrity controls including RBAC `Capabilities`, database-level date-overlap and payment-total guards, and non-editable guest ratings during review moderation.
5. Verify system reliability through automated backend (`manage.py test`) and frontend (`npm test`) test suites and maintain clean, secret-free public documentation.

## 3. Competitor Analysis

| Competitor | What they do well | Weak points | How we are different |
| --- | --- | --- | --- |
| **Booking.com** | Global accommodation reach, strong search filters, verified guest reviews, 44+ languages, no upfront listing fee. | High OTA commission fees (typically 10%–20%) and higher cancellation rates compared to direct bookings. | Direct single-hotel booking platform with zero third-party commission, full ownership of guest data, and integrated front-desk/payment administration. |
| **Airbnb** | Intuitive visual interface, transparent availability calendars, direct host–guest messaging. | Flat host service fee (~15.5% for PMS-connected listings) and designed for private apartments rather than standardized hotel operations. | Purpose-built for hotel workflows—combining guest reservations with room categories, Almaty-time front-desk arrivals/departures, optional extras, and staff RBAC. |
| **Cloudbeds** | Comprehensive cloud PMS and booking engine with unified guest profiles, calendars, and reporting. | Commercial quote-only SaaS pricing ($180–$320+/month) with add-on fees that can be costly for small independent hotels. | Lightweight open-stack web architecture (Angular + Django + relational SQL) with zero monthly SaaS licensing fees and full codebase ownership. |

## 4. SWOT Analysis

| Strengths | Weaknesses |
| --- | --- |
| • Clean 3-tier separation between Angular SPA (`frontend/`) and Django REST API (`backend/`).<br>• Normalized 3NF relational schema with database-level date-overlap (`0002`) and payment-total (`0003`) guards.<br>• Working multi-language UI (EN/RU/KK), interactive availability calendar, member portal, RBAC Staff Portal, and 17+ automated test files. | • Local development uses SQLite (`db.sqlite3`) and a simulated payment gateway rather than a live production payment processor.<br>• Staff portal labels remain in English while guest-facing pages support EN/RU/KK. |
| **Opportunities** | **Threats** |
| • Integrating a real payment gateway (e.g., Kaspi Pay or Stripe) and deploying to PostgreSQL in production.<br>• Adding automated email/SMS booking confirmations and dynamic seasonal pricing. | • Strong competition from global OTAs (Booking.com, Airbnb) with large marketing budgets.<br>• Security risks if environment secrets or RBAC rules are misconfigured during production deployment. |

## 5. Diagrams
- **Use-case overview** — [PNG](usecase.png), [SVG](usecase.svg)
- **Detailed use-case diagrams** — [visitor and guest](usecase-guest.svg), [staff](usecase-staff.svg), [editable diagrams.net source](usecase.drawio)
- **Use-case reference** — [actors, workflows, permissions and route traceability](use-cases.md)
- **ER Diagram** — [PNG](er.png), [SVG](er.svg), [editable Graphviz source](er.dot)
- **Database reference** — [schema, integrity rules, migrations and seed data](database.md)
- **Detailed Technical & Feature Notes:** [`docs/IMPROVEMENTS.md`](IMPROVEMENTS.md)
