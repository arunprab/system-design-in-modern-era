# Chapter 23: Database Indexing

*Part 4 · Scaling*

![Database Indexing diagram](../../assets/diagrams/023-database-indexing.svg)

## Overview

A database index is a data structure that speeds up data retrieval by creating a sorted reference to rows, similar to an index in a textbook. Without an index, the database must scan every row in a table (full table scan) to find matching records. With an index, it can jump directly to the relevant rows, reducing query time from seconds to milliseconds.

## Analogy

> The index at the back of a textbook — instead of reading every page to find "TCP", you look up "TCP" in the index and go directly to page 247.

## Key Points

- B-tree indexes (default in most databases) maintain sorted data and support range queries (WHERE age > 25)
- Hash indexes provide O(1) lookups for exact matches but do not support range queries
- Composite indexes cover multiple columns (e.g., INDEX(country, city)) — column order matters for query optimization
- Indexes speed up SELECT but slow down INSERT/UPDATE/DELETE because the index must be updated on every write
- Covering indexes include all columns needed by a query, eliminating the need to read the actual table rows
- Rule of thumb: index columns used in WHERE, JOIN, and ORDER BY clauses — but do not over-index (each index costs storage and write performance)

---

[← Load Balancers](022-load-balancers.md) · [Contents](../../README.md#contents) · [Replication →](024-replication.md)
