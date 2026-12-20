# Chapter 57: Saga Pattern

*Part 10 · Consistency*

![Saga Pattern diagram](../../assets/diagrams/057-saga-pattern.svg)

## Overview

The Saga pattern manages distributed transactions by breaking them into a sequence of local transactions, each with a compensating action that undoes its effect if a later step fails. Unlike two-phase commit which locks resources, sagas execute steps independently and roll back by running compensations in reverse order. This provides eventual consistency without distributed locking.

## Analogy

> Booking a vacation: reserve flight → reserve hotel → reserve car. If the car rental fails, you cancel the hotel, then cancel the flight — each step has an undo action.

## Key Points

- Each step is a local transaction in its own service database — no distributed locks or two-phase commit needed
- Compensating actions undo completed steps: if step 3 fails, run compensation for step 2, then step 1
- Orchestration: a central coordinator (saga orchestrator) tells each service what to do and handles failures
- Choreography: each service listens for events and decides what to do next — no central coordinator, more decoupled
- Idempotency is critical: compensating actions may be retried, so they must produce the same result on repeated execution
- Trade-off: eventual consistency (intermediate states are visible), more complex error handling, and compensations may themselves fail

---

[← Two-Phase Commit](056-two-phase-commit.md) · [Contents](../../README.md#contents) · [Circuit Breaker →](../part-11-performance/058-circuit-breaker.md)
