# Meridian BI case study

An analyst needs to explain why a revenue metric moved and show the query behind the number. Meridian BI puts executive reporting, cohort analysis, a schema explorer, and a SQL workbench over the same in-browser database. The dataset represents a synthetic Australian SaaS business.

## Engineering decisions

- **Use SQLite inside the browser.** SQLite runs through WebAssembly, preserving real joins, CTEs, and window functions in a static demo with no database service.
- **Make business definitions traceable.** The dashboard and workbench read the same seeded tables. The dictionary exposes the relationships and business definitions so a reviewer can follow KPIs through to their inputs.
- **Preserve useful ad-hoc SQL.** The workbench accepts single read-only queries, understands quoted labels and comments, and caps returned rows. SQLite query-only mode also protects the seeded dataset after initialisation.

## Review the implementation

Read [schema.ts](../src/db/schema.ts), [queries.ts](../src/db/queries.ts), and the [database tests](../src/db/__tests__/database.test.ts). Tests exercise real SQL and check deterministic seeding, foreign keys, revenue reconciliation, cohorts, and result limits.
