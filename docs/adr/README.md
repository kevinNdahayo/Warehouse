# Architecture Decision Records (ADRs)

Why we chose a design that more than one feature depends on.

| Artifact | Question |
|----------|----------|
| **ADRs** (`docs/adr/`) | Why did we choose this approach? |
| [Feature specs](../../features/) | What must the product do? |
| [NFR](../nfr/nfr.md) | How good must the system be? |
| [C4 diagrams](../arch_diagrams/README.md) | What does the system look like? |

ADRs do not replace feature specs. They record the context, the decision, and the alternatives.

## File naming

```
docs/adr/
  README.md                  ← this file
  NNNN-short-kebab-title.md  ← one decision per file
```

- **Number:** four digits, in order (`0001`, `0002`, …). The heading inside the file says ADR-001, ADR-002, and so on.
- **Status:** `Proposed` | `Accepted` | `Deprecated` | `Superseded by ADR-NNNN`

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](./0001-modular-monolith.md) | Use a modular monolith | Proposed |
| [0002](./0002-technology-stack.md) | Vue and Vuetify, Node and Express, MySQL, on AWS EC2 | Proposed |
| [0003](./0003-rest-api-conventions.md) | REST API conventions | Proposed |
| [0004](./0004-data-ownership.md) | Each piece of data has one owning feature | Proposed |
| [0005](./0005-stock-history-entries.md) | Change stock only through stock history entries | Proposed |
| [0006](./0006-sign-in-roles-and-warehouse-scope.md) | Sign-in, roles, and home warehouse scope | Proposed |
| [0007](./0007-records-are-never-deleted.md) | Records are never deleted | Proposed |
| [0008](./0008-reorder-check.md) | Run the reorder check after every stock change | Proposed |
| [0009](./0009-scheduled-supplier-order-email.md) | Email supplier orders from a scheduled job | Proposed |
| [0010](./0010-prices-saved-on-order-lines.md) | Save the price on each order line | Proposed |
| [0011](./0011-read-only-reports.md) | Reports are read-only queries on live data | Proposed |
| [0012](./0012-barcode-scanner-input.md) | Barcode scanners type like a keyboard | Proposed |
| [0013](./0013-test-strategy.md) | Test with the Gherkin scenarios of each feature | Proposed |
