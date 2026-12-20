# Chapter 39: Peer-to-Peer Architecture

*Part 7 · Architecture*

![Peer-to-Peer Architecture diagram](../../assets/diagrams/039-peer-to-peer-architecture.svg)

## Overview

In a peer-to-peer (P2P) distributed system, every node is both a client and a server — there is no central authority. Each peer contains the full application instance including presentation, processing, and data layers. Peers discover each other, connect, and synchronize state directly. This creates extreme redundancy: if any node fails, the others continue operating with the full system state.

## Analogy

> A group of friends who each have a complete copy of a shared photo album — if one person loses their phone, everyone else still has all the photos, and when the person gets a new phone, they sync from any friend.

## Key Points

- No single point of failure: every peer holds the complete (or partial) system state, so any node can serve any request
- Self-healing: when a new peer joins, it discovers existing peers and synchronizes its local state from the network
- Decentralized: no central server to manage, provision, or pay for — the network scales as more peers join
- Examples: BitTorrent (file sharing), Bitcoin/Ethereum (blockchain), IPFS (distributed storage), WebRTC (browser-to-browser video)
- Consistency challenge: with no central authority, peers may have conflicting state — requires conflict resolution (CRDTs, vector clocks, consensus)
- Trade-off vs client-server: P2P offers resilience and censorship resistance but is harder to coordinate, slower to converge, and complex to debug

---

[← Multi-tier Architecture](038-multi-tier-architecture.md) · [Contents](../../README.md#contents) · [Database-per-Service →](040-database-per-service.md)
