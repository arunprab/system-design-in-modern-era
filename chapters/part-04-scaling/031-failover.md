# Chapter 31: Failover

*Part 4 · Scaling*

![Failover diagram](../../assets/diagrams/031-failover.svg)

## Overview

Failover is the automatic switching from a failed primary system to a standby replica with minimal downtime. When the primary server, database, or region becomes unavailable, traffic is redirected to the standby that has been continuously replicating data. Failover is how production systems achieve high availability (99.99%+) — the user never notices the switch.

## Analogy

> A backup generator that kicks in automatically when the power grid fails — the lights flicker for a moment, but service continues uninterrupted.

## Key Points

- Active-passive: standby replica is idle, receiving replicated data — on primary failure, standby is promoted (seconds to minutes of downtime)
- Active-active: both nodes serve traffic simultaneously — on failure, the surviving node absorbs all traffic (near-zero downtime)
- DNS failover: Route 53 health checks detect failure and update DNS to point to the healthy endpoint — TTL determines propagation delay
- Database failover: RDS Multi-AZ promotes the synchronous standby replica to primary automatically in ~60 seconds
- Split-brain risk: if both nodes think they are primary (network partition), data diverges — solved with fencing (STONITH) or quorum
- RTO vs RPO: Recovery Time Objective (how fast you recover) vs Recovery Point Objective (how much data you can lose) — failover minimizes both

---

[← Elasticity](030-elasticity.md) · [Contents](../../README.md#contents) · [Blob Storage →](../part-05-storage/032-blob-storage.md)
