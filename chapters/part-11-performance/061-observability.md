# Chapter 61: Observability

*Part 11 · Performance*

![Observability diagram](../../assets/diagrams/061-observability.svg)

## Overview

Observability is the ability to understand the internal state of a system by examining its external outputs. It rests on three pillars: Logs (discrete events), Metrics (numerical measurements over time), and Traces (request paths across services). Together, they let you answer "why is the system slow?" not just "is the system slow?"

## Analogy

> A car dashboard with speedometer (metrics), trip computer (traces), and engine warning lights (logs) — together they tell you exactly what is happening and why.

## Key Points

- Logs: structured JSON events recording what happened — "user 123 placed order 456 at 14:32:05, took 230ms"
- Metrics: time-series numbers — request count, error rate, latency percentiles (p50, p95, p99), CPU utilization
- Traces: follow a single request across multiple services — see that the 500ms response spent 400ms waiting on the database
- Correlation: link logs, metrics, and traces using a shared trace ID so you can jump from a latency spike to the exact slow query
- Alerting: set thresholds on metrics (error rate > 1% for 5 minutes → page the on-call engineer)
- Tools: CloudWatch + X-Ray (AWS), Datadog, Grafana + Prometheus, Jaeger for tracing, ELK stack for logs

---

[← Health Checks](060-health-checks.md) · [Contents](../../README.md#contents) · [Telemetry →](062-telemetry.md)
