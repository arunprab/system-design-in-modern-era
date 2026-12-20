# Chapter 80: Decentralized Systems

*Part 14 · Distributed*

![Decentralized Systems diagram](../../assets/diagrams/080-decentralized-systems.svg)

## Overview

Decentralized systems are distributed systems where no single component owns the decision-making. Every component owns its part of the decision, but none have complete information — the outcome depends on consensus between all participants. Unlike centralized systems with a single authority, decentralized systems distribute control so that no single failure or bad actor can compromise the whole system.

## Analogy

> A jury trial — no single juror decides the verdict. Each juror has partial information and their own perspective, and the group must reach consensus together.

## Key Points

- No single point of control: decisions emerge from agreement between independent nodes, not from a central authority
- Fault tolerant: the system continues operating even if some nodes fail or behave maliciously (Byzantine fault tolerance)
- Consensus mechanisms (Raft, PBFT, Proof-of-Work) allow nodes to agree on state without trusting each other
- Each node has partial information and makes local decisions — global consistency emerges from the protocol
- Examples: blockchain networks (Bitcoin, Ethereum), federated social media (Mastodon), distributed DNS, mesh networks
- Trade-off vs centralized: higher latency for decisions (consensus takes time), more complex to build, but resilient to censorship and single points of failure

---

[← Gossip Protocol](079-gossip-protocol.md) · [Contents](../../README.md#contents) · [Parallel vs Distributed Computing →](081-parallel-vs-distributed-computing.md)
