# Chapter 70: Event Sourcing

*Part 13 · Data Processing*

![Event Sourcing diagram](../../assets/diagrams/070-event-sourcing.svg)

## Overview

Event sourcing stores every state change as an immutable event in an append-only log, rather than storing only the current state. To get the current state, you replay all events from the beginning (or from a snapshot). This gives you a complete audit trail, the ability to reconstruct any past state, and natural integration with event-driven architectures.

## Analogy

> A bank statement that records every transaction (deposit, withdrawal, transfer) rather than just showing the current balance — you can always trace how you got to any balance.

## Key Points

- Events are immutable facts: "OrderPlaced", "PaymentReceived", "ItemShipped" — they describe what happened, not the current state
- Current state is derived by replaying events: sum all deposits and subtract all withdrawals to get the balance
- Snapshots optimize replay: periodically save the current state so you only replay events since the last snapshot
- Natural audit trail: every change is recorded with who, what, when — essential for financial and healthcare systems
- Enables temporal queries: "what was the inventory level at 3pm yesterday?" — just replay events up to that timestamp
- Trade-off: event stores grow indefinitely, replaying is slow without snapshots, and changing event schemas requires careful versioning

---

[← Time-To-Live (TTL)](../part-12-caching/069-time-to-live-ttl.md) · [Contents](../../README.md#contents) · [CQRS →](071-cqrs.md)
