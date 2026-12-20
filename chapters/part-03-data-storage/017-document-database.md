# Chapter 17: Document Database

*Part 3 · Data Storage*

![Document Database diagram](../../assets/diagrams/017-document-database.svg)

## Overview

A document database stores data as self-contained JSON-like documents (not rows in tables). Each document can have a different structure — no rigid schema required. Documents can nest objects and arrays to any depth, naturally mapping to how applications represent data in code. This eliminates the object-relational impedance mismatch and makes schema evolution trivial.

## Analogy

> A filing cabinet where each folder can contain different types of papers — one folder has a resume, another has an invoice with line items. No requirement that all folders look the same.

## Key Points

- Schema-flexible: each document can have different fields — add new fields without ALTER TABLE or migrations
- Nested data: embed related data (order + line items + shipping address) in a single document — one read fetches everything
- Querying: rich query language supporting filters, projections, aggregations, and full-text search on any field at any nesting level
- Horizontal scaling: documents are independent units that shard naturally by document ID — no cross-document JOINs needed
- Use cases: content management, user profiles, product catalogs, event logging — anywhere schema varies or evolves rapidly
- Examples: MongoDB (most popular), Firestore (serverless), CouchDB (offline-first), Amazon DocumentDB, Cosmos DB (multi-model)

---

[← Graph Database](016-graph-database.md) · [Contents](../../README.md#contents) · [Column-Family Store →](018-column-family-store.md)
