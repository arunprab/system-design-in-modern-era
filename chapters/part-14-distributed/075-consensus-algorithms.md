# Chapter 75: Consensus Algorithms

*Part 14 · Distributed*

![Consensus Algorithms diagram](../../assets/diagrams/075-consensus-algorithms.svg)

## Overview

Consensus algorithms allow multiple nodes in a distributed system to agree on a single value or decision, even when some nodes fail or messages are delayed. This is essential for leader election, distributed databases, and configuration management. The two most important algorithms are Raft (designed for understandability) and Paxos (the theoretical foundation).

## Analogy

> A jury reaching a verdict — all members must discuss and agree on a decision, even if some jurors are absent or slow to respond.

## Key Points

- Raft: a leader is elected, accepts all writes, and replicates them to followers — majority acknowledgment confirms the write
- Paxos: more theoretical and harder to implement, but mathematically proven correct for distributed consensus
- Quorum: a majority of nodes (e.g., 3 out of 5) must agree for a decision to be committed — tolerates minority failures
- Split-brain prevention: consensus ensures only one leader exists at a time, avoiding conflicting decisions
- Used in: etcd (Kubernetes config), ZooKeeper (Kafka coordination), CockroachDB (distributed SQL)
- Trade-off: consensus adds latency (round-trip to majority) but guarantees correctness in the face of failures

---

[← Batch Processing](../part-13-data-processing/074-batch-processing.md) · [Contents](../../README.md#contents) · [Leader Election →](076-leader-election.md)
