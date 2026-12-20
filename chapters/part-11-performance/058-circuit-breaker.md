# Chapter 58: Circuit Breaker

*Part 11 · Performance*

![Circuit Breaker diagram](../../assets/diagrams/058-circuit-breaker.svg)

## Overview

A circuit breaker monitors calls to a downstream service and stops making requests when failures exceed a threshold, preventing cascading failures. It has three states: Closed (normal operation, requests pass through), Open (failures exceeded threshold, requests fail immediately without calling the service), and Half-Open (after a timeout, a few test requests are allowed to check if the service has recovered).

## Analogy

> An electrical circuit breaker in your house — when it detects a dangerous overload, it trips and cuts power to prevent a fire. You manually reset it after fixing the problem.

## Key Points

- Closed state: requests flow normally; the breaker counts consecutive failures (e.g., 5xx responses, timeouts)
- Open state: after N failures (e.g., 5 in 30 seconds), the breaker trips — all requests fail fast with a fallback response
- Half-Open state: after a cooldown period (e.g., 30 seconds), the breaker allows a few test requests through
- If test requests succeed, the breaker resets to Closed; if they fail, it returns to Open for another cooldown
- Prevents the "retry storm" problem where a failing service gets overwhelmed by retries from all its callers
- Libraries: Resilience4j (Java), Polly (.NET), Hystrix (deprecated but influential) — or implement in API Gateway

---

[← Saga Pattern](../part-10-consistency/057-saga-pattern.md) · [Contents](../../README.md#contents) · [Bulkhead Pattern →](059-bulkhead-pattern.md)
