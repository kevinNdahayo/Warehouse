# ADR-011: Reports are read-only queries on live data

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Feature 17

## Context

Managers and office staff need six reports. The data size is small (about 10,000 items).

## Decision

- Each report is one `GET` endpoint that runs a read-only query on the live database, filtered by warehouse and date range.
- Reports are shown as printable documents in the UI.
- Non-managers only get their home warehouse (ADR-006).

## Alternatives considered

- **A separate reporting database:** faster for big data, but too much for our size.
- **Reports saved each night:** quick to open, but a day old.

## Consequences

- Reports always show current data.
- The stock status report must load in under 5 seconds for 10,000 items (Feature 17 SC-2, NFR-P3).

---

[Back to the ADR index](README.md)
