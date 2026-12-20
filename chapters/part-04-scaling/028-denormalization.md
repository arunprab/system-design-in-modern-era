# Chapter 28: Denormalization

*Part 4 · Scaling*

![Denormalization diagram](../../assets/diagrams/028-denormalization.svg)

## Overview

Denormalization intentionally adds redundant data to a database to reduce the number of joins needed for common queries. In a normalized database, data is split across many tables to avoid duplication. Denormalization reverses this by pre-joining or duplicating data, trading storage space and write complexity for dramatically faster reads.

## Analogy

> Printing the author name on every book page instead of just the cover — redundant, but you never have to flip back to check who wrote it.

## Key Points

- Common technique: store the user name alongside every order row instead of joining the users table on every query
- Reduces JOIN operations which are expensive at scale — a single table scan is faster than joining 5 tables
- Essential for NoSQL databases (DynamoDB, Cassandra) which do not support JOINs at all
- The cost: when the source data changes (user renames), you must update every copy — requires background sync jobs
- Materialized views are a database-managed form of denormalization — the DB maintains the pre-computed view automatically
- Use when: read-heavy workloads (>90% reads), known query patterns, and you can tolerate slight staleness on writes

---

[← Caching](027-caching.md) · [Contents](../../README.md#contents) · [CAP Theorem →](029-cap-theorem.md)
