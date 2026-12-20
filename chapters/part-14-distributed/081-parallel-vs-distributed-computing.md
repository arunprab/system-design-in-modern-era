# Chapter 81: Parallel vs Distributed Computing

*Part 14 · Distributed*

![Parallel vs Distributed Computing diagram](../../assets/diagrams/081-parallel-vs-distributed-computing.svg)

## Overview

Parallel and distributed computing both scale computational capability, but they achieve it differently. Parallel computing uses multiple processors on a single machine with shared memory to perform tasks simultaneously. Distributed computing uses multiple autonomous machines with no shared memory, communicating via message passing over a network. Most large-scale systems use both: distributed machines, each running parallel threads.

## Analogy

> Parallel computing is like multiple chefs sharing one kitchen (shared memory, same machine). Distributed computing is like multiple kitchens in different cities coordinating a catering order via phone calls (message passing, separate machines).

## Key Points

- Parallel: multiple CPU cores/threads on one machine share RAM — fast communication but limited by one machine capacity
- Distributed: multiple machines communicate over a network — unlimited scaling but network latency and partial failures add complexity
- Shared memory (parallel) allows direct variable access between threads; message passing (distributed) requires serialization and network I/O
- Parallel challenges: race conditions, deadlocks, thread synchronization — solved with locks, semaphores, atomic operations
- Distributed challenges: network partitions, clock skew, partial failures, consensus — solved with replication, consensus algorithms, idempotency
- In practice, modern systems combine both: a Kubernetes cluster (distributed) where each pod runs multi-threaded code (parallel)

---

[← Decentralized Systems](080-decentralized-systems.md) · [Contents](../../README.md#contents) · [ZooKeeper →](082-zookeeper.md)
