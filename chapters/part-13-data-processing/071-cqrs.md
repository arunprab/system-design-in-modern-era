# Chapter 71: CQRS

*Part 13 · Data Processing*

![CQRS diagram](../../assets/diagrams/071-cqrs.svg)

## Overview

Command Query Responsibility Segregation separates the read and write sides of an application into different models. Commands (writes) go through a model optimized for validation and business rules, while Queries (reads) go through a model optimized for fast retrieval and display. This allows each side to scale, optimize, and evolve independently.

## Analogy

> A library with separate desks for returning books (writes) and searching the catalog (reads) — each desk is optimized for its specific task.

## Key Points

- Write model enforces business rules, validates data, and stores in a normalized format optimized for consistency
- Read model is denormalized and pre-computed for fast queries — may use different storage (e.g., ElastiCache, OpenSearch)
- The read model is updated asynchronously from the write model via events or change data capture
- Enables independent scaling: read-heavy apps can scale the query side without affecting the command side
- Often combined with Event Sourcing: commands produce events, events update the read model
- Trade-off: adds complexity (two models to maintain, eventual consistency between them) — only use when read/write patterns differ significantly

---

[← Event Sourcing](070-event-sourcing.md) · [Contents](../../README.md#contents) · [Data Lakes vs Warehouses →](072-data-lakes-vs-warehouses.md)
