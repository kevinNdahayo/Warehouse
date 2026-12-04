# ADR-003: REST API conventions

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

Every feature has endpoints (see the API Requirements section of each feature). Without common rules, each feature would use different paths, status codes and error formats.

## Decision

- Base path `/api/v1`. Resource names are plural and in kebab-case (`/customer-orders`, `/inventory-records`).
- Standard calls: `GET` for a list or one record, `POST` to create (`201 Created` with a `Location` header), `PUT` to change (`200 OK`). Actions that are not plain create or change use `POST` on an action path, for example `POST /customer-orders/{orderId}/release`.
- There is no `DELETE` for business records (see ADR-007).
- Data is JSON. Dates are ISO 8601 (`2026-12-04`). Timestamps are UTC.
- Lists use `page` and `size` (default 50), with filters as query parameters.
- Errors return a JSON body with a `code`, a plain `message`, and the `field` when one field is wrong:

| Status | Code | When |
|---|---|---|
| 400 Bad Request | `VALIDATION_FAILED` | Missing or bad data |
| 401 Unauthorized | `NOT_AUTHENTICATED` | Not signed in, wrong log in, or session ended |
| 403 Forbidden | `FORBIDDEN_ROLE` | The role is not allowed to do this |
| 404 Not Found | `NOT_FOUND` | The record does not exist or is in another warehouse (ADR-006) |
| 409 Conflict | `DUPLICATE` | A number, code or username is already used |
| 409 Conflict | `WRONG_STATUS` | The action is not allowed at the record's current status |
| 409 Conflict | `IN_USE` | The record is used by something that blocks the change |
| 409 Conflict | `NOT_ENOUGH_STOCK` | A stock change would make on hand go below 0 |

- The API is described in one OpenAPI file that is checked in the build.

## Alternatives considered

- **GraphQL:** flexible, but our screens are simple and fixed.
- **A different error format for each feature:** no shared rules, so the UI has to handle each one separately.

## Consequences

- All 17 features look and behave the same for the UI.
- The Expected behaviour column of each feature's Edge Cases matches these status codes.

---

[Back to the ADR index](README.md)
