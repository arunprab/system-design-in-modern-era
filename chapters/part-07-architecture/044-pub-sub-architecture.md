# Chapter 44: Pub/Sub Architecture

*Part 7 · Architecture*

![Pub/Sub Architecture diagram](../../assets/diagrams/044-pub-sub-architecture.svg)

## Overview

Publish/Subscribe (Pub/Sub) is a messaging pattern where publishers send messages to topics without knowing who will receive them, and subscribers listen to topics without knowing who sent the messages. The message broker decouples producers from consumers completely — publishers and subscribers can be added, removed, or scaled independently without affecting each other.

## Analogy

> A radio station (publisher) broadcasts on a frequency (topic). Anyone with a radio (subscriber) can tune in. The station does not know or care how many listeners exist, and listeners do not contact the station directly.

## Key Points

- Topic-based: publishers send messages to named topics; subscribers register interest in specific topics
- One-to-many: a single published message is delivered to ALL subscribers of that topic — unlike queues where one consumer gets each message
- Decoupling: publishers and subscribers have no direct dependency — either side can change, fail, or scale without affecting the other
- At-least-once delivery: most brokers guarantee messages are delivered at least once — subscribers must handle duplicates (idempotency)
- Fan-out use cases: order placed → notify inventory, billing, shipping, analytics simultaneously via one publish
- Examples: AWS SNS (push), Google Pub/Sub, Apache Kafka (log-based), Redis Pub/Sub (ephemeral), MQTT (IoT)

---

[← Monolithic Architecture](043-monolithic-architecture.md) · [Contents](../../README.md#contents) · [Rate Limiting →](../part-08-protection/045-rate-limiting.md)
