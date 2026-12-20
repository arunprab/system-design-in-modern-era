# Chapter 82: ZooKeeper

*Part 14 · Distributed*

![ZooKeeper diagram](../../assets/diagrams/082-zookeeper.svg)

## Overview

Apache ZooKeeper is a centralized coordination service for distributed systems. It provides primitives like distributed locks, leader election, configuration management, and service discovery that are notoriously hard to implement correctly. ZooKeeper maintains a tree of znodes (like a filesystem) that distributed applications use to coordinate — ensuring all nodes agree on who is the leader, what the current config is, and which services are alive.

## Analogy

> A town hall notice board that everyone trusts — when the mayor posts a new rule, everyone sees the same rule. When someone claims to be in charge, the notice board confirms it. If a shop closes, its sign is removed from the board automatically.

## Key Points

- Hierarchical namespace: znodes form a tree (/app/config, /app/leader, /app/workers/node1) — like a filesystem but in-memory
- Ephemeral nodes: automatically deleted when the creating client disconnects — used for service discovery and liveness detection
- Watches: clients register for notifications when a znode changes — enables reactive coordination without polling
- Leader election: candidates create sequential ephemeral nodes; the lowest sequence number becomes leader; others watch the node above them
- Quorum-based: uses ZAB (ZooKeeper Atomic Broadcast) consensus — writes go through the leader and require majority acknowledgment
- Used by: Kafka (broker coordination), HBase (region assignment), Hadoop (NameNode HA), Solr (cluster state) — being replaced by Raft-based alternatives like etcd in newer systems

---

[← Parallel vs Distributed Computing](081-parallel-vs-distributed-computing.md) · [Contents](../../README.md#contents) · [Heartbeat →](083-heartbeat.md)
