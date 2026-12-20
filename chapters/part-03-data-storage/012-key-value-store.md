# Chapter 12: Key-Value Store

*Part 3 · Data Storage*

![Key-Value Store diagram](../../assets/diagrams/012-key-value-store.svg)

## Overview

A key-value store is the simplest type of database — it maps unique keys to values, like a giant hash map. You store data with PUT(key, value) and retrieve it with GET(key). There are no tables, columns, joins, or schemas — just keys and their associated blobs. This simplicity enables extreme performance (sub-millisecond reads) and horizontal scalability, making key-value stores ideal for caching, session management, and any workload with simple access patterns.

## Analogy

> A coat check at a theater — you hand over your coat (value), get a numbered ticket (key), and retrieve your coat later using that ticket. No browsing, no searching — just store and retrieve by ticket number.

## Key Points

- Operations are simple: GET, PUT, DELETE by key — no complex queries, no joins, no aggregations
- Sub-millisecond latency: in-memory stores like Redis achieve &lt;1ms reads; on-disk stores like DynamoDB achieve ~5ms
- Horizontal scaling via consistent hashing: keys are distributed across nodes, adding nodes redistributes only a fraction of keys
- Value can be anything: strings, JSON, binary blobs, lists, sets — the store treats it as opaque data
- Examples: Redis (in-memory, rich data structures), DynamoDB (managed, durable), etcd (distributed config), Memcached (pure cache)
- Trade-off: no secondary indexes or range queries by default — if you need to query by anything other than the key, you need a different database or a secondary index layer

---

[← SQL vs NoSQL](011-sql-vs-nosql.md) · [Contents](../../README.md#contents) · [Write-Ahead Log (WAL) →](013-write-ahead-log-wal.md)
