# Chapter 77: Distributed Locks

*Part 14 · Distributed*

![Distributed Locks diagram](../../assets/diagrams/077-distributed-locks.svg)

## Overview

Distributed locks provide mutual exclusion across multiple nodes — ensuring that only one process can access a shared resource at a time, even when processes run on different machines. This is critical for preventing double-processing (e.g., charging a customer twice) in distributed systems where traditional in-process locks do not work.

## Analogy

> A single key to a shared office — whoever has the key can enter; everyone else must wait until the key is returned.

## Key Points

- Redis-based locks (Redlock algorithm): SET key value NX EX 30 — atomic acquire with automatic expiration
- ZooKeeper ephemeral nodes: create a sequential node, check if yours is the lowest — automatic release on disconnect
- Database-based locks: INSERT into a locks table with a unique constraint — simple but slower
- Fencing tokens prevent stale locks: each lock acquisition gets an incrementing token, and the resource rejects older tokens
- Always set a TTL (time-to-live) on locks to prevent deadlocks when the lock holder crashes
- Trade-off: distributed locks add latency and a single point of failure — avoid them when possible by designing for idempotency instead

---

[← Leader Election](076-leader-election.md) · [Contents](../../README.md#contents) · [Vector Clocks →](078-vector-clocks.md)
