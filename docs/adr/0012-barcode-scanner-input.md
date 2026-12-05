# ADR-012: Barcode scanners type like a keyboard

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** Features 6, 11, 13, 14, 16

## Context

Warehouse staff scan UPCs when they find items, receive, pick and count.

## Decision

- Handheld scanners act as keyboards. A scan types the UPC and presses Enter in the focused field.
- The API looks up items by SKU or UPC through the same find endpoint (Feature 6).

## Alternatives considered

- **A camera scanner inside the app:** works on any phone, but slower and needs extra code.
- **A vendor scanner SDK:** more features, but ties us to one device.

## Consequences

- No special hardware code is needed (Feature 6 A-3).
- Scan screens keep the cursor in the scan field.

---

[Back to the ADR index](README.md)
