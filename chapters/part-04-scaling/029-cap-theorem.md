# Chapter 29: CAP Theorem

*Part 4 · Scaling*

![CAP Theorem diagram](../../assets/diagrams/029-cap-theorem.svg)

## Overview

The CAP theorem states that a distributed system can provide at most two of three guarantees simultaneously: Consistency (every read returns the most recent write), Availability (every request gets a response), and Partition tolerance (the system works despite network failures between nodes). Since network partitions are inevitable in distributed systems, you must choose between consistency and availability during a partition.

## Analogy

> During a phone network outage between two bank branches, they must choose: stop processing transactions (consistent but unavailable) or keep processing independently and reconcile later (available but temporarily inconsistent).

## Key Points

- CP systems (e.g., HBase, MongoDB with majority reads) reject requests during partitions to maintain consistency
- AP systems (e.g., Cassandra, DynamoDB) continue serving requests during partitions, accepting temporary inconsistency
- CA systems only exist in theory — in practice, network partitions always happen in distributed systems
- The choice is not permanent: many systems let you configure per-operation (e.g., DynamoDB strong vs eventual reads)
- PACELC extends CAP: even without partitions (P), you still trade off between latency (L) and consistency (C)
- Real-world impact: an e-commerce cart (AP — show stale inventory) vs a bank transfer (CP — reject if unsure)

---

[← Denormalization](028-denormalization.md) · [Contents](../../README.md#contents) · [Elasticity →](030-elasticity.md)
