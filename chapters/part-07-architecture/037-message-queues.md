# Chapter 37: Message Queues

*Part 7 · Architecture*

![Message Queues diagram](../../assets/diagrams/037-message-queues.svg)

## Overview

A message queue is a middleware component that enables asynchronous communication between services. The producer sends a message to the queue and immediately continues its work. The consumer picks up the message later and processes it. This decoupling means the producer and consumer do not need to be available at the same time, and they can scale independently.

## Analogy

> A mailbox — you drop a letter in (produce) and walk away. The recipient picks it up later (consumes) at their own pace.

## Key Points

- Decoupling: the order service publishes "OrderPlaced" and moves on — it does not wait for email, inventory, or analytics to process
- Durability: messages are persisted to disk, so they survive consumer crashes — no data loss even if the consumer is down for hours
- At-least-once delivery: most queues guarantee the message is delivered at least once — consumers must be idempotent to handle duplicates
- Dead letter queues (DLQ): messages that fail processing after N retries are moved to a DLQ for manual investigation
- Backpressure: if the consumer is slow, messages accumulate in the queue instead of overwhelming the consumer — natural flow control
- Examples: SQS (simple, managed), Kafka (high-throughput, ordered, replayable), RabbitMQ (flexible routing, AMQP protocol)

---

[← Microservices](036-microservices.md) · [Contents](../../README.md#contents) · [Multi-tier Architecture →](038-multi-tier-architecture.md)
