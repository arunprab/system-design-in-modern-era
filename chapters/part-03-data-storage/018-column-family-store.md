# Chapter 18: Column-Family Store

*Part 3 · Data Storage*

![Column-Family Store diagram](../../assets/diagrams/018-column-family-store.svg)

## Overview

A column-family database stores data in rows grouped by column families — each row can have millions of columns, and different rows can have different columns. Data is stored column-by-column on disk, making it extremely efficient for reading specific columns across many rows (analytics) and for write-heavy workloads. Designed for massive scale (petabytes) with linear horizontal scaling.

## Analogy

> A spreadsheet where each row can have a different number of columns, columns are grouped into tabs (families), and the entire sheet is split across thousands of machines by row key ranges.

## Key Points

- Wide rows: a single row key can have millions of columns — ideal for time-series (row=sensor, columns=timestamps) or sparse data
- Column families: group related columns together (e.g., "profile" family, "activity" family) — each family stored separately on disk
- Write-optimized: uses LSM trees — all writes are sequential appends, achieving millions of writes/second per node
- Linear scaling: add nodes to increase capacity linearly — Cassandra handles petabytes across thousands of nodes with no single point of failure
- Tunable consistency: choose per-query between strong consistency (read from quorum) and eventual consistency (read from one replica, faster)
- Examples: Apache Cassandra (masterless, AP), HBase (master-based, CP), ScyllaDB (C++ Cassandra-compatible), Google Bigtable (managed)

---

[← Document Database](017-document-database.md) · [Contents](../../README.md#contents) · [NewSQL Database →](019-newsql-database.md)
