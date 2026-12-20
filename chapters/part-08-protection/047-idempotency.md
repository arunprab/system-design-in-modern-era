# Chapter 47: Idempotency

*Part 8 · Protection*

![Idempotency diagram](../../assets/diagrams/047-idempotency.svg)

## Overview

An idempotent operation produces the same result regardless of how many times it is executed. In distributed systems where network failures cause retries, idempotency ensures that retrying a failed request does not cause duplicate side effects — like charging a customer twice or creating duplicate orders. It is a fundamental requirement for reliable APIs.

## Analogy

> Pressing an elevator button multiple times — no matter how many times you press it, the elevator only comes once.

## Key Points

- Idempotency keys: clients send a unique ID (UUID) with each request; the server deduplicates by checking if that ID was already processed
- Naturally idempotent operations: GET, PUT (replace entire resource), DELETE (deleting twice = same result)
- Non-idempotent by default: POST (creating a resource) — must add idempotency keys to make it safe for retries
- Implementation: store processed idempotency keys in a database or cache with a TTL (e.g., 24 hours)
- Critical for payment systems: Stripe, PayPal, and all payment APIs require idempotency keys on charge requests
- Database-level: use INSERT ... ON CONFLICT DO NOTHING or conditional writes (DynamoDB ConditionExpression) to prevent duplicates

---

[← API Gateways](046-api-gateways.md) · [Contents](../../README.md#contents) · [OAuth & JWT →](../part-09-security/048-oauth-and-jwt.md)
