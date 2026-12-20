# Chapter 68: Cache Eviction Policies

*Part 12 · Caching*

![Cache Eviction Policies diagram](../../assets/diagrams/068-cache-eviction-policies.svg)

## Overview

Cache eviction policies determine which entries to remove when the cache reaches its maximum capacity and a new entry needs space. The goal is to keep the most valuable data in cache (maximizing hit rate) while discarding data least likely to be requested again. The choice of policy dramatically affects cache performance — a good policy achieves 95%+ hit rates while a poor one wastes memory on stale data.

## Analogy

> A bookshelf with limited space — when you buy a new book, you must decide which existing book to donate. Do you remove the one you have not read in years (LRU), the one you have read least often (LFU), or the oldest one (FIFO)?

## Key Points

- LRU (Least Recently Used): evict the entry not accessed for the longest time — best general-purpose policy, used by Redis and Memcached
- LFU (Least Frequently Used): evict the entry accessed fewest times — better for skewed workloads but slower to adapt to changing patterns
- FIFO (First In, First Out): evict the oldest entry regardless of access pattern — simplest but worst hit rate for most workloads
- TTL (Time-To-Live): entries expire after a fixed duration regardless of access — ensures freshness, often combined with LRU
- Random eviction: evict a random entry — surprisingly effective and O(1), used when simplicity matters more than optimal hit rate
- W-TinyLFU (Caffeine): combines recency and frequency with a probabilistic admission filter — state-of-the-art hit rates, used in modern caches

---

[← Cache Invalidation](067-cache-invalidation.md) · [Contents](../../README.md#contents) · [Time-To-Live (TTL) →](069-time-to-live-ttl.md)
