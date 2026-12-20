# Chapter 42: Event-Driven Architecture

*Part 7 · Architecture*

![Event-Driven Architecture diagram](../../assets/diagrams/042-event-driven-architecture.svg)

## Overview

Event-driven architecture (EDA) is a design pattern where services communicate by producing and consuming events — immutable records of something that happened. Instead of Service A calling Service B directly (tight coupling), Service A emits an event ("order placed") and any interested service reacts independently. This decouples producers from consumers, enabling independent scaling, deployment, and evolution.

## Analogy

> A newspaper publishing model — the newspaper publishes articles (events) without knowing who reads them. Subscribers independently decide which sections to read and what actions to take based on the news.

## Key Points

- Events are facts: immutable records of something that happened ("OrderPlaced", "PaymentProcessed") — not commands or requests
- Loose coupling: the producer does not know or care which consumers exist — new consumers can subscribe without changing the producer
- Event broker: a durable middleware (Kafka, EventBridge, SNS+SQS) stores and routes events between producers and consumers
- Eventual consistency: since communication is asynchronous, the system is eventually consistent — consumers process events at their own pace
- Event sourcing complement: EDA delivers events between services; event sourcing stores all events as the source of truth within a service
- Trade-offs: harder to debug (no single request trace), eventual consistency requires careful UX design, and event ordering/deduplication add complexity

---

[← Fanout](041-fanout.md) · [Contents](../../README.md#contents) · [Monolithic Architecture →](043-monolithic-architecture.md)
