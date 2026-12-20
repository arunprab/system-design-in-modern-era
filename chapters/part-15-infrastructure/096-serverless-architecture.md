# Chapter 96: Serverless Architecture

*Part 15 · Infrastructure*

![Serverless Architecture diagram](../../assets/diagrams/096-serverless-architecture.svg)

## Overview

Serverless architecture lets you run code without provisioning or managing servers. The cloud provider automatically allocates compute resources per request, scales to zero when idle, and charges only for actual execution time. You write functions (Lambda, Cloud Functions) triggered by events (HTTP requests, queue messages, file uploads) — no capacity planning, no patching, no idle costs.

## Analogy

> A taxi vs owning a car — you pay only for rides you take (serverless) instead of paying for the car, insurance, parking, and maintenance even when it sits in the garage (servers).

## Key Points

- Scale to zero: no traffic = no cost. Scale to thousands: the provider handles concurrency automatically (up to account limits)
- Event-driven triggers: HTTP (API Gateway), queues (SQS), streams (Kinesis), schedules (cron), file uploads (S3), database changes (DynamoDB Streams)
- Cold starts: first invocation after idle takes 100ms-2s to initialize the runtime — mitigated with provisioned concurrency or lightweight runtimes
- Stateless by design: each invocation is independent with no shared memory — state lives in external stores (DynamoDB, S3, ElastiCache)
- Cost model: pay per invocation ($0.20/1M requests) + per GB-second of compute — extremely cheap at low-to-medium scale, can exceed EC2 at very high sustained load
- Limitations: 15-minute max execution (Lambda), 6MB payload, vendor lock-in, harder to test locally, limited control over runtime environment

---

[← Self-Healing Systems](095-self-healing-systems.md) · [Contents](../../README.md#contents) · [Hypervisor & Virtualization →](097-hypervisor-and-virtualization.md)
