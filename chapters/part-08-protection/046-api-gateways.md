# Chapter 46: API Gateways

*Part 8 · Protection*

![API Gateways diagram](../../assets/diagrams/046-api-gateways.svg)

## Overview

An API Gateway is a single entry point that sits between clients and your backend microservices. Instead of clients calling 10 different services directly, they call one gateway that routes, authenticates, rate-limits, and transforms requests. This centralizes cross-cutting concerns so individual services stay focused on business logic.

## Analogy

> A hotel reception desk — guests go to one place, and the receptionist routes them to the right department.

## Key Points

- Handles authentication and authorization in one place so services do not each implement their own
- Rate limiting protects backends from traffic spikes and abuse (e.g., 1000 req/min per API key)
- Request/response transformation lets you change payloads without modifying backend services
- API versioning (v1, v2) allows gradual migration without breaking existing clients
- Can aggregate multiple backend calls into a single client response (BFF pattern)
- Examples: AWS API Gateway, Kong, Nginx, Envoy — each with different strengths for different scales

---

[← Rate Limiting](045-rate-limiting.md) · [Contents](../../README.md#contents) · [Idempotency →](047-idempotency.md)
