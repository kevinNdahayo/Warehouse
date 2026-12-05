# ADR-009: Email supplier orders from a scheduled job

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Feature 10

## Context

Draft supplier orders are emailed to suppliers once a day at each warehouse's order send time (Feature 3).

## Decision

- A scheduled job in the Warehouse API (node-cron) runs every 15 minutes and sends the orders of each warehouse whose send time has passed today.
- The order form is built from the order, the company and the warehouse, and sent through the SMTP email service.
- If the email goes through, the order becomes Sent. If not, it becomes Send Failed and is tried again at the next send time. An order is never emailed twice.

## Alternatives considered

- **A separate worker server:** more reliable at scale, but another thing to deploy for one small job.
- **Send each order as soon as it is created:** suppliers would get many emails a day.

## Consequences

- One email per supplier per warehouse per day (Feature 10 SC-3).
- The job must be safe to run twice (it only picks Draft and Send Failed orders).

---

[Back to the ADR index](README.md)
