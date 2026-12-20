# Chapter 26: Vertical Partitioning

*Part 4 · Scaling*

![Vertical Partitioning diagram](../../assets/diagrams/026-vertical-partitioning.svg)

## Overview

Vertical partitioning splits a database table by columns, storing different column groups in separate tables or even separate databases. Frequently accessed columns (e.g., user name, email) go in one partition, while rarely accessed or large columns (e.g., profile bio, avatar blob) go in another. This reduces I/O by ensuring queries only read the columns they need.

## Analogy

> Splitting a thick employee file into two folders: one with basic contact info (accessed daily) and one with full employment history (accessed rarely).

## Key Points

- Reduces row size: smaller rows mean more rows fit in a database page, improving cache efficiency and scan speed
- Separate hot and cold data: frequently queried columns in a fast store, large blobs in cheap storage
- Common pattern: store user profile (name, email, role) in DynamoDB and user activity log (large, append-only) in S3
- Improves cache hit rates: the hot partition fits entirely in memory while the cold partition stays on disk
- Different storage engines: use a relational DB for structured hot data and a document store for flexible cold data
- Trade-off: queries needing columns from both partitions require a join or two separate queries — adds application complexity

---

[← Sharding](025-sharding.md) · [Contents](../../README.md#contents) · [Caching →](027-caching.md)
