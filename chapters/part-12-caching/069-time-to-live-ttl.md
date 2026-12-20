# Chapter 69: Time-To-Live (TTL)

*Part 12 · Caching*

![Time-To-Live (TTL) diagram](../../assets/diagrams/069-time-to-live-ttl.svg)

## Overview

Time-To-Live (TTL) is a mechanism that automatically expires data after a specified duration. When you store a value with a TTL of 300 seconds, it becomes inaccessible (and eventually deleted) after 5 minutes regardless of whether anyone reads it. TTL is used everywhere: DNS records, cache entries, session tokens, database rows, and message queues — it prevents stale data from living forever and automates cleanup.

## Analogy

> A parking meter — you pay for 2 hours of validity. After that, your parking "expires" whether you are still there or not. You must actively renew (re-set TTL) to keep your spot.

## Key Points

- Cache TTL: balance freshness vs performance — short TTL (30s) means fresher data but more cache misses; long TTL (1hr) means faster but potentially stale
- DNS TTL: controls how long resolvers cache a DNS record — low TTL (60s) enables fast failover but increases DNS query load
- Session TTL: user sessions expire after inactivity (e.g., 30 minutes) — forces re-authentication for security
- DynamoDB TTL: automatically deletes expired items at no cost — ideal for session stores, temporary tokens, and event logs with retention policies
- Token TTL: JWT access tokens expire in 15 minutes, refresh tokens in 7 days — limits the damage window if a token is stolen
- Stale-while-revalidate: serve the expired cached value immediately while fetching a fresh copy in the background — best of both worlds

---

[← Cache Eviction Policies](068-cache-eviction-policies.md) · [Contents](../../README.md#contents) · [Event Sourcing →](../part-13-data-processing/070-event-sourcing.md)
