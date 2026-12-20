# Chapter 19: NewSQL Database

*Part 3 · Data Storage*

![NewSQL Database diagram](../../assets/diagrams/019-newsql-database.svg)

## Overview

NewSQL databases combine the ACID guarantees and SQL interface of traditional relational databases with the horizontal scalability of NoSQL systems. They solve the fundamental trade-off that forced teams to choose between "SQL with scale limits" or "NoSQL with no transactions." NewSQL achieves this through distributed consensus, automatic sharding, and innovative storage engines — giving you familiar SQL semantics at global scale.

## Analogy

> A bank that opens branches worldwide (horizontal scaling) while still guaranteeing that every transfer is atomic and consistent across all branches (ACID) — something traditional banks could only do at a single location.

## Key Points

- SQL compatible: standard SQL queries, transactions, JOINs, indexes — existing applications migrate with minimal changes
- Distributed ACID: transactions span multiple nodes using consensus protocols (Raft/Paxos) — no eventual consistency surprises
- Automatic sharding: data is split across nodes transparently — the database handles rebalancing as you add/remove nodes
- Geo-distribution: pin data to specific regions for compliance while maintaining global transactions (CockroachDB locality, Spanner placement)
- Serializable isolation: strongest consistency level by default — no phantom reads, no write skew, no application-level conflict handling
- Examples: CockroachDB (open-source, Postgres-compatible), Google Spanner (TrueTime, global), TiDB (MySQL-compatible), YugabyteDB (Postgres-compatible)

---

[← Column-Family Store](018-column-family-store.md) · [Contents](../../README.md#contents) · [Vertical Scaling →](../part-04-scaling/020-vertical-scaling.md)
