# Chapter 59: Bulkhead Pattern

*Part 11 · Performance*

![Bulkhead Pattern diagram](../../assets/diagrams/059-bulkhead-pattern.svg)

## Overview

The bulkhead pattern isolates different parts of a system into separate compartments so that a failure in one does not cascade to others. Named after the watertight compartments in ship hulls — if one compartment floods, the others stay dry and the ship stays afloat. In software, this means giving each service or feature its own resource pool.

## Analogy

> Watertight compartments in a ship — if one section floods, the walls prevent water from sinking the entire vessel.

## Key Points

- Separate thread pools per dependency: if the payment service is slow, it exhausts its own pool without affecting search
- Connection pool isolation: each downstream service gets its own database connection pool with a hard limit
- Process-level isolation: run critical services in separate containers so a memory leak in one does not crash others
- Circuit breakers complement bulkheads — bulkheads limit resource consumption, circuit breakers stop calling failing services
- Cloud-native implementation: separate ECS services, Lambda functions, or Kubernetes pods per feature
- Trade-off: more resource overhead (idle pools) in exchange for fault isolation and graceful degradation

---

[← Circuit Breaker](058-circuit-breaker.md) · [Contents](../../README.md#contents) · [Health Checks →](060-health-checks.md)
