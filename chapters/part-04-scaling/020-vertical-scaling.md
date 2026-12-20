# Chapter 20: Vertical Scaling

*Part 4 · Scaling*

![Vertical Scaling diagram](../../assets/diagrams/020-vertical-scaling.svg)

## Overview

Vertical scaling (scaling up) increases the capacity of a single server by adding more CPU, RAM, storage, or network bandwidth. It is the simplest scaling approach — no code changes needed, no distributed systems complexity. However, it has hard physical limits (you cannot add infinite RAM to one machine) and creates a single point of failure.

## Analogy

> Replacing a small delivery van with a larger truck — it carries more, but there is a limit to how big a single truck can be.

## Key Points

- Simplest approach: upgrade the instance type (e.g., from t3.medium to r6g.4xlarge) — no application changes needed
- Works well for databases: PostgreSQL on a single powerful machine can handle millions of queries per day
- Hard limits: the largest cloud instances have ~24TB RAM and 448 vCPUs — beyond that, you must scale horizontally
- Single point of failure: if that one powerful server dies, everything goes down — no redundancy
- Cost curve: larger instances are disproportionately expensive — 2x the CPU often costs 3-4x the price
- Best for: early-stage applications, databases that are hard to shard, and workloads that need strong consistency on a single node

---

[← NewSQL Database](../part-03-data-storage/019-newsql-database.md) · [Contents](../../README.md#contents) · [Horizontal Scaling →](021-horizontal-scaling.md)
