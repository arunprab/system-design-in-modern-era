# Chapter 79: Gossip Protocol

*Part 14 · Distributed*

![Gossip Protocol diagram](../../assets/diagrams/079-gossip-protocol.svg)

## Overview

Gossip protocols spread information through a distributed system by having each node periodically share its state with a few randomly selected peers, who then share with their peers, and so on. Like a rumor spreading through a social network, information eventually reaches every node without any central coordinator. This provides decentralized, fault-tolerant communication.

## Analogy

> Office gossip — you tell two colleagues, they each tell two more, and within an hour everyone in the building knows the news.

## Key Points

- Each node periodically (e.g., every second) picks 2-3 random peers and exchanges state information
- Information spreads exponentially: reaches all N nodes in O(log N) rounds — 1000 nodes in ~10 rounds
- No single point of failure: any node can fail and the protocol continues — no leader or coordinator needed
- Used for membership detection: nodes gossip heartbeats, and if a node stops gossiping, it is marked as failed
- Cassandra uses gossip for cluster membership, schema changes, and token range information
- Trade-off: eventual propagation (not instant), bandwidth overhead from redundant messages, and convergence time depends on cluster size

---

[← Vector Clocks](078-vector-clocks.md) · [Contents](../../README.md#contents) · [Decentralized Systems →](080-decentralized-systems.md)
