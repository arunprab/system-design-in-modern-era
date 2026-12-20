# Chapter 5: Latency

*Part 1 · Foundation*

![Latency diagram](../../assets/diagrams/005-latency.svg)

## Overview

Latency is the time delay between a user action and the system response — the time it takes for data to travel from point A to point B and back. In system design, latency directly impacts user experience: every 100ms of added latency reduces conversion rates by ~1%. Minimizing latency is a core goal of architecture decisions like caching, CDNs, and geographic distribution.

## Analogy

> The time between asking a question and hearing the answer — the further away the person is, the longer you wait.

## Key Points

- Network latency: speed-of-light limit means ~1ms per 200km of fiber — cross-country US is ~30ms, cross-Atlantic ~70ms
- Common latencies: L1 cache ~0.5ns, RAM ~100ns, SSD ~100μs, HDD ~10ms, same-datacenter network ~0.5ms, cross-region ~70ms
- P50 vs P99: median latency may be 10ms, but the 99th percentile (worst 1%) might be 500ms — always measure P99
- Tail latency amplification: if a request fans out to 100 services, the slowest one determines the total response time
- Reduction strategies: caching (eliminate the round-trip), CDNs (move data closer), connection pooling (reuse connections)
- Latency budgets: allocate a total budget (e.g., 200ms) and divide it across each hop in the request path

---

[← Proxy / Reverse Proxy](004-proxy-reverse-proxy.md) · [Contents](../../README.md#contents) · [HTTP/HTTPS →](006-http-https.md)
