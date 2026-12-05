# ADR-006: Sign-in, roles, and home warehouse scope

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

Four roles use the system: Manager, Office Staff, Warehouse Staff and Driver. Non-managers must only work in their home warehouse (Feature 1).

## Decision

- Employees sign in with a username and password. Passwords are stored as salted hashes (bcrypt).
- The API creates a server-side session and returns it in a secure, HTTP-only cookie. Log out ends the session on the server.
- Every endpoint checks the role on the server. A role that is not allowed gets `403 FORBIDDEN_ROLE`.
- For non-managers, every query on warehouse records is limited to their home warehouse. A record in another warehouse returns `404 NOT_FOUND`, as if it does not exist.
- The role, home warehouse and active flag are checked again on every request, so a deactivated employee is signed out at their next request.

## Alternatives considered

- **Token (JWT) with no server session:** no session table, but log out and deactivation cannot end a token right away.
- **Checking roles only in the UI:** easy to get around by calling the API directly.

## Consequences

- Each feature's API table lists the allowed roles for every endpoint.
- Every endpoint needs a test for a role that is not allowed (NFR-S2).

---

[Back to the ADR index](README.md)
