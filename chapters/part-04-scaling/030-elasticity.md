# Chapter 30: Elasticity

*Part 4 · Scaling*

![Elasticity diagram](../../assets/diagrams/030-elasticity.svg)

## Overview

Elasticity is the ability of a system to automatically acquire and release resources in response to demand — scaling out when traffic spikes and scaling in when it subsides. Unlike static provisioning (buy servers for peak load and waste money at off-peak), elastic systems match capacity to actual demand in real-time, paying only for what you use. This is the defining economic advantage of cloud computing.

## Analogy

> A rubber band that stretches when pulled and snaps back when released — it always matches the force applied, never too tight or too loose.

## Key Points

- Scale out: add instances when CPU > 70% or request queue grows — handle Black Friday traffic without pre-provisioning
- Scale in: remove instances when demand drops — stop paying for idle servers at 3 AM
- Auto Scaling groups: define min/max/desired capacity with scaling policies based on CloudWatch metrics
- Elasticity vs scalability: scalability is the ability to handle growth; elasticity is doing so automatically and reversibly
- Stateless requirement: elastic services must be stateless — any instance can handle any request, sessions stored externally
- Examples: AWS Auto Scaling, Lambda (inherently elastic 0→thousands), DynamoDB on-demand mode, Kubernetes HPA

---

[← CAP Theorem](029-cap-theorem.md) · [Contents](../../README.md#contents) · [Failover →](031-failover.md)
