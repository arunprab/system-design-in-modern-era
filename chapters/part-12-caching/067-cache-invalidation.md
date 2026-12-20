# Chapter 67: Cache Invalidation

*Part 12 · Caching*

![Cache Invalidation diagram](../../assets/diagrams/067-cache-invalidation.svg)

## Overview

Cache invalidation is the process of removing or updating stale data from a cache when the underlying source data changes. It is famously one of the two hard problems in computer science (along with naming things). Get it wrong and users see outdated data; over-invalidate and you lose the performance benefits of caching.

## Analogy

> A restaurant menu board — when the kitchen runs out of a dish, someone must update the board immediately or customers order something unavailable.

## Key Points

- TTL (Time-To-Live): simplest approach — cached data expires after a fixed duration (e.g., 5 minutes) regardless of changes
- Event-driven invalidation: when data changes in the database, publish an event that tells the cache to delete that key
- Write-through: update the cache and database simultaneously on every write — always consistent but slower writes
- Cache warming: pre-populate the cache with frequently accessed data after invalidation to avoid a thundering herd of cache misses
- Versioned keys (user:123:v5) let you invalidate by incrementing the version rather than deleting entries
- The thundering herd problem: when a popular cache key expires, thousands of requests simultaneously hit the database — use locking or staggered TTLs to prevent this

---

[← Distributed Caching](066-distributed-caching.md) · [Contents](../../README.md#contents) · [Cache Eviction Policies →](068-cache-eviction-policies.md)
