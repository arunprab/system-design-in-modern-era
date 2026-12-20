# Chapter 11: SQL vs NoSQL

*Part 3 · Data Storage*

![SQL vs NoSQL diagram](../../assets/diagrams/011-sql-vs-nosql.svg)

## Overview

SQL databases use structured schemas with tables, rows, and relationships, enforcing data integrity through ACID transactions. NoSQL databases offer flexible schemas, horizontal scalability, and are optimized for specific access patterns (key-value, document, column-family, graph). The choice depends on your data structure, consistency requirements, and scale needs.

## Analogy

> SQL is like a spreadsheet with strict columns — every row must follow the same format. NoSQL is like a filing cabinet where each folder can contain different types of documents.

## Key Points

- SQL strengths: complex joins, aggregations, ACID transactions, mature tooling — ideal for structured data with relationships
- NoSQL strengths: flexible schemas, horizontal scaling, high write throughput — ideal for unstructured or rapidly evolving data
- Key-value stores (Redis, DynamoDB): fastest lookups by key, no complex queries — sessions, caches, user preferences
- Document stores (MongoDB, Firestore): JSON-like documents with nested structures — content management, user profiles
- Column-family (Cassandra, HBase): optimized for write-heavy, time-series data — IoT, analytics, event logging
- Many modern systems use both: SQL for transactional data (orders, payments) and NoSQL for high-throughput data (sessions, feeds)

---

[← Databases](010-databases.md) · [Contents](../../README.md#contents) · [Key-Value Store →](012-key-value-store.md)
