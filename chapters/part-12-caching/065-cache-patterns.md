# Chapter 65: Cache Patterns

*Part 12 · Caching*

![Cache Patterns diagram](../../assets/diagrams/065-cache-patterns.svg)

## Overview

Cache patterns define how your application reads from and writes to a cache relative to the primary data store. The three main patterns — cache-aside, write-through, and write-back — each offer different trade-offs between consistency, performance, and complexity. Choosing the right pattern depends on your read/write ratio and tolerance for stale data.

## Analogy

> Three ways to use a notebook: look up notes only when needed (cache-aside), write in both notebook and textbook simultaneously (write-through), or jot in the notebook now and copy to the textbook later (write-back).

## Key Points

- Cache-aside (lazy loading): application checks cache first; on miss, reads from DB, then populates cache — most common pattern
- Write-through: every write goes to both cache and DB synchronously — guarantees consistency but adds write latency
- Write-back (write-behind): writes go to cache only, then asynchronously flushed to DB — fastest writes but risk of data loss if cache crashes
- Read-through: cache itself fetches from DB on a miss (cache is the data access layer) — simplifies application code
- Refresh-ahead: cache proactively refreshes entries before they expire based on access patterns — reduces cache miss spikes
- In practice, most systems use cache-aside for reads and write-through for critical data, write-back for high-throughput analytics

---

[← Back Pressure](../part-11-performance/064-back-pressure.md) · [Contents](../../README.md#contents) · [Distributed Caching →](066-distributed-caching.md)
