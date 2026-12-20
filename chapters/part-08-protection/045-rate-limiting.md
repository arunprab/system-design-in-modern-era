# Chapter 45: Rate Limiting

*Part 8 · Protection*

![Rate Limiting diagram](../../assets/diagrams/045-rate-limiting.svg)

## Overview

Rate limiting controls how many requests a client can make to an API within a time window. It protects backend services from being overwhelmed by traffic spikes, brute-force attacks, or misbehaving clients. When a client exceeds the limit, the server returns HTTP 429 (Too Many Requests) and the client must wait before retrying.

## Analogy

> A bouncer at a club with a maximum capacity — once the limit is reached, new people must wait in line until someone leaves.

## Key Points

- Token bucket: a bucket fills with tokens at a fixed rate; each request consumes a token — allows short bursts above the average rate
- Sliding window: counts requests in a rolling time window (e.g., last 60 seconds) — smoother than fixed windows
- Fixed window: counts requests in fixed intervals (e.g., per minute) — simpler but allows bursts at window boundaries
- Rate limits can be per user, per API key, per IP, or per endpoint — different limits for different tiers (free vs paid)
- Distributed rate limiting: use Redis or a centralized counter so limits are enforced across all server instances
- Response headers: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset tell clients their current status

---

[← Pub/Sub Architecture](../part-07-architecture/044-pub-sub-architecture.md) · [Contents](../../README.md#contents) · [API Gateways →](046-api-gateways.md)
