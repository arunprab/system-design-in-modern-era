# Chapter 95: Self-Healing Systems

*Part 15 · Infrastructure*

![Self-Healing Systems diagram](../../assets/diagrams/095-self-healing-systems.svg)

## Overview

Self-healing systems automatically detect failures and recover without human intervention. Instead of paging an engineer at 3 AM to restart a crashed service, the system detects the failure (via health checks), takes corrective action (restart, reschedule, scale), and optionally alerts humans after the fact. This dramatically reduces mean time to recovery (MTTR) and operational toil.

## Analogy

> The human immune system — when bacteria enter your body, white blood cells detect and destroy them automatically without you consciously doing anything. You only visit a doctor (human intervention) for problems the immune system cannot handle alone.

## Key Points

- Health checks: liveness probes (is the process alive?) and readiness probes (can it serve traffic?) run every few seconds
- Auto-restart: if a container fails its liveness probe, the orchestrator kills and restarts it — most transient failures resolve in seconds
- Auto-scaling: when CPU or request latency exceeds thresholds, new instances spin up automatically to absorb load
- Circuit breakers: when a downstream service fails, stop calling it and return cached/fallback responses — preventing cascade failures
- Automated rollback: if a new deployment causes error rate spikes, traffic automatically shifts back to the previous version
- Examples: Kubernetes (pod restart, rescheduling), AWS Auto Scaling, Lambda (inherently self-healing), DynamoDB (automatic partition management)

---

[← Containers as a Service (CaaS)](094-containers-as-a-service-caas.md) · [Contents](../../README.md#contents) · [Serverless Architecture →](096-serverless-architecture.md)
