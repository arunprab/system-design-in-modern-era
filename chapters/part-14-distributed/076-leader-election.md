# Chapter 76: Leader Election

*Part 14 · Distributed*

![Leader Election diagram](../../assets/diagrams/076-leader-election.svg)

## Overview

Leader election is the process of designating one node in a distributed system as the coordinator (leader) responsible for making decisions, while other nodes (followers) replicate the leader decisions. If the leader fails, a new election occurs automatically. This ensures exactly one node is in charge at any time, preventing conflicting decisions.

## Analogy

> A team electing a captain — one person makes the calls, and if they leave, the team votes for a new captain.

## Key Points

- The leader handles all writes and coordinates replication to followers — simplifies consistency guarantees
- Heartbeat mechanism: the leader sends periodic heartbeats; if followers stop receiving them, they trigger a new election
- Election timeout: followers wait a random duration before starting an election — randomness prevents ties
- Split-brain prevention: quorum-based voting ensures only one leader can be elected (majority must agree)
- Used in: Kafka (partition leaders), Elasticsearch (master node), etcd/ZooKeeper (cluster coordination)
- Trade-off: the leader is a bottleneck for writes — leaderless systems (Cassandra) distribute writes but sacrifice strong consistency

---

[← Consensus Algorithms](075-consensus-algorithms.md) · [Contents](../../README.md#contents) · [Distributed Locks →](077-distributed-locks.md)
