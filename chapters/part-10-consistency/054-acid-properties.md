# Chapter 54: ACID Properties

*Part 10 · Consistency*

![ACID Properties diagram](../../assets/diagrams/054-acid-properties.svg)

## Overview

ACID stands for Atomicity, Consistency, Isolation, and Durability — four guarantees that database transactions must satisfy to ensure data integrity. Atomicity means a transaction either fully completes or fully rolls back (no partial writes). Consistency ensures every transaction moves the database from one valid state to another. Isolation prevents concurrent transactions from interfering with each other. Durability guarantees that once committed, data survives crashes and power failures.

## Analogy

> A bank transfer: either both accounts update or neither does — you never lose money in between.

## Key Points

- Atomicity: if a multi-step operation fails midway, all changes are rolled back as if nothing happened
- Consistency: constraints like foreign keys and unique indexes are enforced after every transaction
- Isolation levels range from Read Uncommitted (fastest, least safe) to Serializable (slowest, safest)
- Durability is achieved by writing to a write-ahead log (WAL) before confirming the transaction
- Relational databases like PostgreSQL and MySQL provide full ACID by default
- Trade-off: strict ACID reduces throughput — distributed systems often relax to BASE for scalability

---

[← Zero Trust Architecture](../part-09-security/053-zero-trust-architecture.md) · [Contents](../../README.md#contents) · [BASE Properties →](055-base-properties.md)
