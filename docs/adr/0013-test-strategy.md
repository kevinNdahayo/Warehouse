# ADR-013: Test with the Gherkin scenarios of each feature

**Status:** Proposed\
**Date:** 2026-12-04\
**Related features:** All features

## Context

Each feature has Gherkin acceptance scenarios, and SC-1 of every feature says they must all pass.

## Decision

- Every Gherkin scenario is an automated API test (Jest and Supertest) against a test MySQL database.
- Every endpoint has a test for success, for each listed error, and for a role that is not allowed.
- The tests run on every pull request. The build fails if any test fails.

## Alternatives considered

- **Manual testing only:** cheaper at first, but slow and easy to skip.

## Consequences

- A feature is done when all its scenarios pass in the build (NFR-M1).
- Scenario data (for example "WH1", "SO-000020") becomes test data.

---

[Back to the ADR index](README.md)
