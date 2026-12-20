# Chapter 25: Sharding

*Part 4 · Scaling*

![Sharding diagram](../../assets/diagrams/025-sharding.svg)

## Overview

Sharding (horizontal partitioning) splits a large database into smaller, independent pieces called shards, each stored on a different server. Each shard holds a subset of the data, determined by a shard key (e.g., user ID modulo N). This allows a database to scale beyond the capacity of a single machine by distributing both data and query load across multiple servers.

## Analogy

> Splitting a phone book into volumes A-F, G-L, M-R, S-Z — each volume is smaller and faster to search, and different people can look up names in different volumes simultaneously.

## Key Points

- Shard key selection is critical: a good key distributes data evenly and keeps related data together (e.g., user_id for user-centric apps)
- Range-based sharding: shard by ranges (users 1-1M on shard 1, 1M-2M on shard 2) — simple but can create hotspots
- Hash-based sharding: hash the shard key and modulo by shard count — even distribution but loses range query ability
- Cross-shard queries are expensive: a query that spans multiple shards requires scatter-gather across all shards
- Resharding (adding/removing shards) is operationally complex — consistent hashing minimizes data movement
- DynamoDB, Cassandra, and MongoDB handle sharding automatically; PostgreSQL and MySQL require manual or middleware-based sharding

---

[← Replication](024-replication.md) · [Contents](../../README.md#contents) · [Vertical Partitioning →](026-vertical-partitioning.md)
