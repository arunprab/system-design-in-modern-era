# Chapter 43: Monolithic Architecture

*Part 7 · Architecture*

![Monolithic Architecture diagram](../../assets/diagrams/043-monolithic-architecture.svg)

## Overview

A monolithic architecture deploys the entire application as a single unit — one codebase, one build artifact, one deployment. All features (user auth, orders, payments, notifications) live in the same process, share the same database, and scale together. Monoliths are the natural starting point for most applications and remain the right choice until team size or scale demands decomposition.

## Analogy

> A Swiss Army knife — every tool is built into one handle. Convenient and simple to carry, but if the scissors break, you cannot replace just the scissors without affecting the whole knife.

## Key Points

- Single deployment: one WAR/JAR/binary contains everything — simple CI/CD, one server to monitor, one log stream
- Shared database: all modules read/write the same tables — easy JOINs and transactions, but tight coupling
- Simple development: no network calls between modules, no distributed tracing, no eventual consistency to handle
- Scaling limitation: must scale the entire app even if only one module is under load — cannot scale payments independently of search
- Team bottleneck: as the codebase grows (>500K lines), merge conflicts increase and deployments become risky — one bug blocks all features
- When to decompose: when team size exceeds 8-10 engineers, deployment frequency drops, or specific modules need independent scaling

---

[← Event-Driven Architecture](042-event-driven-architecture.md) · [Contents](../../README.md#contents) · [Pub/Sub Architecture →](044-pub-sub-architecture.md)
