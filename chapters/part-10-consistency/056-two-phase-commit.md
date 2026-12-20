# Chapter 56: Two-Phase Commit

*Part 10 · Consistency*

![Two-Phase Commit diagram](../../assets/diagrams/056-two-phase-commit.svg)

## Overview

Two-phase commit (2PC) is a protocol that ensures all participants in a distributed transaction either commit or abort together. In phase 1 (prepare), the coordinator asks all participants if they can commit. In phase 2 (commit/abort), if all said yes, the coordinator tells everyone to commit; if any said no, everyone aborts. This guarantees atomicity across multiple databases or services.

## Analogy

> A wedding ceremony — the officiant asks both parties "Do you?" (prepare phase). Only if both say "I do" does the officiant pronounce them married (commit). If either says no, the wedding is called off (abort).

## Key Points

- Phase 1 (Prepare): coordinator sends "prepare" to all participants; each locks resources and responds "yes" or "no"
- Phase 2 (Commit): if all participants voted "yes", coordinator sends "commit"; otherwise sends "abort"
- Blocking problem: if the coordinator crashes after prepare but before commit, participants are stuck holding locks indefinitely
- Performance impact: all participants must wait for the slowest one — latency is the sum of all participants
- Used in traditional databases (XA transactions) but avoided in modern microservices due to blocking and performance issues
- Modern alternative: the Saga pattern provides eventual consistency without distributed locking — better availability and performance

---

[← BASE Properties](055-base-properties.md) · [Contents](../../README.md#contents) · [Saga Pattern →](057-saga-pattern.md)
