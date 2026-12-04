# ADR-002: Vue and Vuetify, Node and Express, MySQL, on AWS EC2

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

We need a web app that works on office computers, handheld scanners and drivers' phones, a REST API, and a relational database for orders and stock.

## Decision

- **UI:** single-page app in JavaScript with Vue and Vuetify. Vuetify gives ready-made tables, forms and dialogs, and a responsive layout for handhelds and phones.
- **API:** Node.js with Express, in JavaScript.
- **Database:** MySQL, with tables created by migration scripts.
- **Email:** the API sends supplier orders through an SMTP email service.
- **Hosting:** the API and the database run on one AWS EC2 server. The UI is served over HTTPS.

## Alternatives considered

- **A native mobile app for handhelds and drivers:** better offline use, but a second code base to build and maintain.
- **A NoSQL database:** flexible, but orders, lines and stock need joins and transactions.

## Consequences

- One language (JavaScript) for the UI and the API.
- Scanners and phones only need a browser.
- MySQL transactions keep stock and orders consistent (NFR-D1, NFR-D2).

---

[Back to the ADR index](README.md)
