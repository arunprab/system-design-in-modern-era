# Chapter 24: Replication

*Part 4 · Scaling*

![Replication diagram](../../assets/diagrams/024-replication.svg)

## Overview

Database replication creates and maintains copies of data across multiple servers. The primary purpose is high availability (if one server dies, another has the data) and read scalability (distribute read queries across replicas). Replication is how every production database achieves fault tolerance — without it, a single server failure means data loss.

## Analogy

> Making photocopies of an important document and storing them in different offices — if one office burns down, the copies survive.

## Key Points

- Leader-follower (master-slave): one leader accepts writes and replicates to followers; followers serve read queries
- Synchronous replication: the leader waits for followers to confirm before acknowledging the write — strong consistency but slower
- Asynchronous replication: the leader acknowledges immediately and replicates in the background — faster but risk of data loss if leader crashes
- Multi-leader: multiple nodes accept writes (useful for multi-region) — requires conflict resolution for concurrent writes
- Replication lag: the delay between a write on the leader and its appearance on followers — typically milliseconds but can spike under load
- Read replicas: add followers specifically to handle read traffic — a common pattern for read-heavy applications (90% reads, 10% writes)

---

[← Database Indexing](023-database-indexing.md) · [Contents](../../README.md#contents) · [Sharding →](025-sharding.md)
