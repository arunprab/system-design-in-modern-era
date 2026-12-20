# Chapter 10: Databases

*Part 3 · Data Storage*

![Databases diagram](../../assets/diagrams/010-databases.svg)

## Overview

A database is a system for storing, organizing, and retrieving data efficiently. It provides structured access through query languages, ensures data integrity through constraints and transactions, and handles concurrent access from multiple users. Databases are the backbone of virtually every application — from a simple blog to a global banking system.

## Analogy

> A filing cabinet with smart organization — you can store documents, find them instantly by label, and ensure two people do not edit the same document simultaneously.

## Key Points

- CRUD operations: Create, Read, Update, Delete — the four fundamental operations every database supports
- Transactions group multiple operations into an atomic unit — either all succeed or all roll back
- Indexes speed up queries by creating sorted references to data (like a book index)
- Concurrency control (locking, MVCC) ensures multiple users can read and write simultaneously without corruption
- Query optimization: the database engine analyzes your query and chooses the most efficient execution plan
- Categories: relational (PostgreSQL, MySQL), document (MongoDB), key-value (Redis, DynamoDB), graph (Neo4j), time-series (InfluxDB)

---

[← GraphQL](../part-02-api/009-graphql.md) · [Contents](../../README.md#contents) · [SQL vs NoSQL →](011-sql-vs-nosql.md)
