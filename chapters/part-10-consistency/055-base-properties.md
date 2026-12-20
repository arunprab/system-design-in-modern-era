# Chapter 55: BASE Properties

*Part 10 · Consistency*

![BASE Properties diagram](../../assets/diagrams/055-base-properties.svg)

## Overview

BASE is an alternative to ACID for distributed systems that prioritizes availability over immediate consistency. It stands for Basically Available (the system responds to every request, even if stale), Soft state (data may change over time without input, as replicas sync), and Eventually consistent (given enough time with no new updates, all replicas converge to the same value).

## Analogy

> Social media likes — your friend might see 99 likes while you see 100, but eventually both see the same count.

## Key Points

- Basically Available means the system always returns a response, even during partial failures or network partitions
- Soft state means the system does not guarantee that data is identical across all nodes at any given moment
- Eventually consistent means if you stop writing, all replicas will converge — the window is typically milliseconds to seconds
- BASE is the foundation of NoSQL databases like DynamoDB, Cassandra, and MongoDB in their default modes
- The trade-off: you gain horizontal scalability and fault tolerance but must handle stale reads in application logic
- Many real-world systems are fine with eventual consistency — a product review appearing 2 seconds late is acceptable

---

[← ACID Properties](054-acid-properties.md) · [Contents](../../README.md#contents) · [Two-Phase Commit →](056-two-phase-commit.md)
