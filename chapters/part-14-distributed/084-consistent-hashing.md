# Chapter 84: Consistent Hashing

*Part 14 · Distributed*

![Consistent Hashing diagram](../../assets/diagrams/084-consistent-hashing.svg)

## Overview

Consistent hashing is a technique for distributing data across a cluster of nodes such that adding or removing a node only requires remapping a small fraction of keys — not all of them. Nodes and keys are both mapped onto a virtual ring (0 to 2^32). Each key is assigned to the next node clockwise on the ring. When a node joins or leaves, only its immediate neighbors are affected, making scaling smooth and predictable.

## Analogy

> Imagine seats arranged in a circle at a round table. Each dish (key) goes to the nearest person clockwise. If someone leaves, only the dishes that were going to them shift to the next person — everyone else keeps their food.

## Key Points

- Virtual ring: both nodes and keys are hashed to positions on a circular space (0 to 2^32-1)
- Key assignment: each key belongs to the first node encountered clockwise from the key hash position on the ring
- Minimal disruption: adding a node only moves keys from one neighbor; removing a node only moves its keys to the next node — O(K/N) keys move, not all K
- Virtual nodes: each physical node gets multiple positions on the ring (e.g., 150 vnodes) to ensure even distribution and handle heterogeneous hardware
- Used in: DynamoDB (partition routing), Cassandra (token ring), Memcached (client-side sharding), CDNs (cache routing), load balancers
- Without consistent hashing, a simple modulo hash (key % N) requires remapping nearly all keys when N changes — catastrophic for caches (thundering herd)

---

[← Heartbeat](083-heartbeat.md) · [Contents](../../README.md#contents) · [Container Orchestration →](../part-15-infrastructure/085-container-orchestration.md)
