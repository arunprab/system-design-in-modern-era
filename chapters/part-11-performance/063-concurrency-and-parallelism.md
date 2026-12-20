# Chapter 63: Concurrency & Parallelism

*Part 11 · Performance*

![Concurrency & Parallelism diagram](../../assets/diagrams/063-concurrency-and-parallelism.svg)

## Overview

Concurrency is managing multiple tasks that can make progress within overlapping time periods — they do not necessarily execute simultaneously. Parallelism is executing multiple tasks at the exact same instant on multiple CPU cores. Concurrency is about structure (dealing with many things at once); parallelism is about execution (doing many things at once). Most real systems need both.

## Analogy

> Concurrency: a single chef juggling multiple dishes — switching between chopping, stirring, and plating. Parallelism: multiple chefs each working on a different dish simultaneously.

## Key Points

- Concurrency (1 core): tasks interleave via context switching — useful for I/O-bound work (waiting for DB, network, disk)
- Parallelism (N cores): tasks execute simultaneously — useful for CPU-bound work (image processing, ML inference, compression)
- Threads: OS-level concurrency units sharing memory — powerful but prone to race conditions, deadlocks, and complex synchronization
- Async/await: cooperative concurrency without threads — event loop handles thousands of concurrent I/O operations (Node.js, Python asyncio)
- Race conditions: when multiple threads access shared state without synchronization — solved with locks, atomics, or lock-free data structures
- Amdahl Law: speedup from parallelism is limited by the sequential portion — if 10% of code is sequential, max speedup is 10x regardless of cores

---

[← Telemetry](062-telemetry.md) · [Contents](../../README.md#contents) · [Back Pressure →](064-back-pressure.md)
