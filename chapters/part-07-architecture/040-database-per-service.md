# Chapter 40: Database-per-Service

*Part 7 · Architecture*

![Database-per-Service diagram](../../assets/diagrams/040-database-per-service.svg)

## Overview

With database-per-service, each microservice has its own dedicated database that only it can access directly. No other service reads from or writes to another service database — all cross-service data access goes through APIs. This prevents one service slow query from impacting others, ensures loose coupling, and makes services independently deployable and scalable.

## Analogy

> Each department in a company has its own filing cabinet with its own lock — if you need data from another department, you ask them for it rather than rummaging through their files.

## Key Points

- Each service owns its schema and can choose the best database type for its needs (SQL, NoSQL, graph, time-series)
- Loose coupling: changing the order service schema does not require changes to the user service
- Independent scaling: the product catalog (read-heavy) can use read replicas while the order service (write-heavy) uses sharding
- Data consistency across services is achieved via events (eventual consistency) or sagas, not distributed transactions
- Cross-service queries require API composition or CQRS read models — no direct JOINs across service databases
- Trade-off: data duplication across services, more complex cross-service reporting, and eventual consistency challenges

---

[← Peer-to-Peer Architecture](039-peer-to-peer-architecture.md) · [Contents](../../README.md#contents) · [Fanout →](041-fanout.md)
