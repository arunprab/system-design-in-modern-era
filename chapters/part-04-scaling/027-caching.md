# Chapter 27: Caching

*Part 4 · Scaling*

![Caching diagram](../../assets/diagrams/027-caching.svg)

## Overview

Caching stores copies of frequently accessed data in a faster storage layer (typically in-memory) to reduce latency and load on the primary data store. A well-designed cache can reduce database load by 80-90% and cut response times from milliseconds to microseconds. Caching exists at every layer: browser, CDN, application, and database.

## Analogy

> Keeping your most-used tools on your desk instead of walking to the storage room every time you need them.

## Key Points

- Browser cache stores static assets (JS, CSS, images) locally — controlled via Cache-Control headers
- CDN cache (CloudFront, Cloudflare) stores content at edge locations worldwide, reducing latency to &lt;20ms
- Application cache (Redis, Memcached) stores computed results, session data, and hot database rows in memory
- Database query cache stores the results of frequent queries — but invalidation is tricky with write-heavy workloads
- Eviction policies determine what to remove when cache is full: LRU (least recently used), LFU (least frequently used), or TTL-based
- Cache hit ratio is the key metric — aim for >90%; below 70% means your cache is not providing enough value

---

[← Vertical Partitioning](026-vertical-partitioning.md) · [Contents](../../README.md#contents) · [Denormalization →](028-denormalization.md)
