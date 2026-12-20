# Chapter 88: Canary Deployment

*Part 15 · Infrastructure*

![Canary Deployment diagram](../../assets/diagrams/088-canary-deployment.svg)

## Overview

Canary deployment rolls out a new version to a small subset of users (typically 1-5%) while the rest continue using the current version. You monitor error rates, latency, and business metrics on the canary group — if everything looks healthy, you gradually increase traffic (10%, 25%, 50%, 100%). If metrics degrade, you roll back only the canary.

## Analogy

> Coal miners sending a canary into the mine first — if the canary is fine, it is safe for everyone to enter.

## Key Points

- Start with 1-5% of traffic to the new version, monitor for 5-15 minutes before expanding
- Key metrics to watch: error rate, latency p99, CPU/memory usage, and business KPIs (conversion rate, revenue)
- Automated rollback: if error rate exceeds a threshold (e.g., >1%), traffic automatically shifts back to the old version
- Weighted routing via load balancer or DNS controls the traffic split between old and new versions
- Safer than blue-green for large-scale systems because the blast radius of a bad deploy is limited to the canary percentage
- AWS CodeDeploy, Kubernetes Argo Rollouts, and Istio all support canary deployments natively

---

[← Blue-Green Deployment](087-blue-green-deployment.md) · [Contents](../../README.md#contents) · [Infrastructure as Code →](089-infrastructure-as-code.md)
