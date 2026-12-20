# Chapter 36: Microservices

*Part 7 · Architecture*

![Microservices diagram](../../assets/diagrams/036-microservices.svg)

## Overview

Microservices architecture decomposes an application into small, independent services that each handle one business capability. Each service has its own codebase, database, and deployment pipeline. Services communicate via APIs (HTTP/gRPC) or events (message queues). This enables teams to develop, deploy, and scale each service independently.

## Analogy

> A food court with specialized stalls (pizza, sushi, burgers) instead of one giant restaurant that serves everything — each stall has its own kitchen, staff, and menu.

## Key Points

- Each service owns its data: the order service has its own database, separate from the user service database
- Independent deployment: update the payment service without redeploying the entire application
- Technology diversity: each service can use the best language/framework for its task (Python for ML, Go for networking)
- Failure isolation: if the recommendation service crashes, users can still browse and purchase — graceful degradation
- Organizational alignment: each team owns 1-3 services end-to-end (development, deployment, on-call)
- Trade-offs: distributed systems complexity (network failures, data consistency), operational overhead (monitoring 50 services), and debugging across service boundaries

---

[← Webhooks](../part-06-real-time/035-webhooks.md) · [Contents](../../README.md#contents) · [Message Queues →](037-message-queues.md)
