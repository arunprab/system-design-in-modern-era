# Chapter 38: Multi-tier Architecture

*Part 7 · Architecture*

![Multi-tier Architecture diagram](../../assets/diagrams/038-multi-tier-architecture.svg)

## Overview

A multi-tier architecture expands on the client-server model by decomposing the server into multiple specialized layers — typically presentation, application logic, and data storage. Each tier runs on separate infrastructure and can be scaled, updated, and secured independently. Additional tiers like message queues and background workers handle asynchronous processing, freeing the API tier to respond to clients quickly.

## Analogy

> A restaurant with a front-of-house (presentation), kitchen (business logic), pantry (data storage), and a prep kitchen that handles slow tasks like marinating overnight (async workers) — each area specializes and scales independently.

## Key Points

- Classic 3-tier: presentation (web/mobile client), application (API server with business logic), data (database)
- Adding a queue tier (SQS, Kafka) decouples long-running jobs (video transcoding, email sending) from the request-response path
- Each tier can scale independently: 10 API servers, 3 worker nodes, 2 database replicas — matched to actual load per tier
- Security boundaries: the data tier is in a private subnet with no internet access, only reachable from the application tier
- Caching tier (Redis, Memcached) sits between application and data tiers, absorbing repeated reads and reducing database load
- Most AWS architectures are multi-tier: CloudFront → API Gateway → Lambda → DynamoDB, with SQS/SNS for async processing

---

[← Message Queues](037-message-queues.md) · [Contents](../../README.md#contents) · [Peer-to-Peer Architecture →](039-peer-to-peer-architecture.md)
