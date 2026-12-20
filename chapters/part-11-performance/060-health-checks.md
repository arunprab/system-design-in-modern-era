# Chapter 60: Health Checks

*Part 11 · Performance*

![Health Checks diagram](../../assets/diagrams/060-health-checks.svg)

## Overview

Health checks are automated probes that verify whether a service or component is functioning correctly. Load balancers, orchestrators, and monitoring systems use health checks to detect failures and take corrective action — routing traffic away from unhealthy instances, restarting crashed containers, or triggering alerts for human investigation.

## Analogy

> A doctor checking your vital signs (pulse, temperature, blood pressure) — quick tests that reveal whether you are healthy or need attention.

## Key Points

- Shallow health checks verify the process is running and can accept connections (TCP connect, HTTP 200 on /health)
- Deep health checks verify the entire dependency chain: can the service reach its database, cache, and downstream APIs?
- Load balancers use health checks to remove unhealthy instances from the rotation — users never see the failure
- Kubernetes liveness probes restart crashed containers; readiness probes remove containers from service during startup or overload
- Health check intervals balance detection speed vs overhead: every 10 seconds with 3 failures before marking unhealthy is common
- Expose a /health endpoint that returns structured JSON: status, uptime, dependency statuses, and version information

---

[← Bulkhead Pattern](059-bulkhead-pattern.md) · [Contents](../../README.md#contents) · [Observability →](061-observability.md)
