# Chapter 66: Distributed Caching

*Part 12 · Caching*

![Distributed Caching diagram](../../assets/diagrams/066-distributed-caching.svg)

## Overview

Distributed caching spreads cached data across multiple nodes in a cluster, providing more memory capacity and fault tolerance than a single cache server. Data is partitioned across nodes using consistent hashing, so each key maps to a specific node. If one node fails, only its portion of the cache is lost — the rest continues serving.

## Analogy

> Multiple refrigerators in a large restaurant kitchen, each storing different ingredients — if one fridge breaks, you only lose those specific items, not everything.

## Key Points

- Consistent hashing distributes keys evenly across nodes and minimizes redistribution when nodes are added or removed
- Replication: each key is stored on 2-3 nodes so that a single node failure does not cause cache misses
- Redis Cluster and Memcached are the two dominant distributed caching solutions
- Redis Cluster supports sharding (16,384 hash slots), replication, and automatic failover
- Scales beyond single-machine memory: a 10-node cluster with 64GB each gives you 640GB of cache
- Client-side consistent hashing vs server-side: Redis Cluster handles routing internally, Memcached requires client-side routing

---

[← Cache Patterns](065-cache-patterns.md) · [Contents](../../README.md#contents) · [Cache Invalidation →](067-cache-invalidation.md)
