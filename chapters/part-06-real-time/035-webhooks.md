# Chapter 35: Webhooks

*Part 6 · Real-time*

![Webhooks diagram](../../assets/diagrams/035-webhooks.svg)

## Overview

Webhooks are HTTP callbacks that notify your application when an event occurs in an external system. Instead of your application repeatedly polling an API to check for updates (wasteful), the external system pushes a notification to your URL when something happens. This is the foundation of event-driven integrations between services.

## Analogy

> Signing up for package delivery notifications — instead of checking the tracking page every hour, the carrier texts you when the package arrives.

## Key Points

- Push-based: the external system sends an HTTP POST to your registered URL when an event occurs (e.g., payment completed)
- No polling overhead: eliminates the need for periodic API calls that mostly return "no changes"
- Common use cases: payment confirmations (Stripe), CI/CD triggers (GitHub), shipping updates, CRM events
- Retry logic: webhook providers retry failed deliveries (HTTP 5xx) with exponential backoff — typically 3-5 attempts
- Security: verify webhook signatures (HMAC) to ensure the request actually came from the expected sender, not an attacker
- Idempotency: your webhook handler must be idempotent because retries may deliver the same event multiple times

---

[← WebSockets](034-websockets.md) · [Contents](../../README.md#contents) · [Microservices →](../part-07-architecture/036-microservices.md)
