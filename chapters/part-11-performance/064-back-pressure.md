# Chapter 64: Back Pressure

*Part 11 · Performance*

![Back Pressure diagram](../../assets/diagrams/064-back-pressure.svg)

## Overview

Back pressure is a flow control mechanism where a downstream system signals upstream to slow down when it cannot keep up with the incoming rate. Without back pressure, a fast producer overwhelms a slow consumer — causing memory exhaustion, dropped messages, or cascading failures. Back pressure propagates load information backward through the pipeline, ensuring each stage only receives work it can handle.

## Analogy

> A highway on-ramp with a traffic light (ramp meter) — when the highway is congested, the light turns red to slow cars entering, preventing the highway from gridlocking completely.

## Key Points

- Problem without it: producer sends 10K msg/sec, consumer handles 2K msg/sec → queue grows unbounded → OOM crash or message loss
- Reactive Streams: consumer requests N items at a time (pull-based) — producer only sends what was requested, never overwhelming the consumer
- Queue-based: bounded queues reject or block producers when full — SQS, Kafka consumer lag alerts, TCP window sizing
- Load shedding: when overloaded, intentionally drop low-priority requests (HTTP 503) to protect capacity for critical traffic
- TCP back pressure: TCP receive window shrinks when the receiver is slow, causing the sender to pause — built into the protocol
- Implementation: bounded buffers, rate limiters on producers, consumer lag monitoring, circuit breakers, and reactive frameworks (RxJava, Project Reactor)

---

[← Concurrency & Parallelism](063-concurrency-and-parallelism.md) · [Contents](../../README.md#contents) · [Cache Patterns →](../part-12-caching/065-cache-patterns.md)
