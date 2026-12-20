# Chapter 78: Vector Clocks

*Part 14 · Distributed*

![Vector Clocks diagram](../../assets/diagrams/078-vector-clocks.svg)

## Overview

Vector clocks are a mechanism for tracking causality and ordering events in distributed systems where there is no global clock. Each node maintains a vector of counters (one per node). When a node sends a message, it increments its own counter and attaches the vector. By comparing vectors, you can determine if one event happened before another or if they are concurrent (conflicting).

## Analogy

> Each person in a group chat keeps a tally of how many messages each person has sent — by comparing tallies, you can tell which messages were seen before others.

## Key Points

- Each node maintains a vector [N1:3, N2:5, N3:2] representing the latest known event count from each node
- On local event: increment own counter. On send: increment and attach vector. On receive: merge vectors (take max of each entry)
- Event A happened-before event B if A vector is less than or equal to B vector in all positions
- Concurrent events: if neither vector dominates the other, the events are concurrent and may conflict
- Used in Amazon DynamoDB (original paper), Riak, and distributed version control to detect and resolve conflicts
- Trade-off: vector size grows with the number of nodes — impractical for systems with thousands of nodes (use Lamport timestamps instead)

---

[← Distributed Locks](077-distributed-locks.md) · [Contents](../../README.md#contents) · [Gossip Protocol →](079-gossip-protocol.md)
