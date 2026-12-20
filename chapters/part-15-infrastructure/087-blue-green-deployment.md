# Chapter 87: Blue-Green Deployment

*Part 15 · Infrastructure*

![Blue-Green Deployment diagram](../../assets/diagrams/087-blue-green-deployment.svg)

## Overview

Blue-green deployment maintains two identical production environments: "blue" (current live) and "green" (new version). You deploy the new version to green, test it thoroughly, then switch all traffic from blue to green in one instant cutover. If anything goes wrong, you switch back to blue immediately — rollback takes seconds, not minutes.

## Analogy

> Having two identical stages in a theater — rehearse the new show on stage B while stage A runs the current show, then swap audiences instantly.

## Key Points

- Zero downtime: users never experience an outage because traffic switches atomically between environments
- Instant rollback: if the new version has bugs, switch the load balancer back to blue in seconds
- Requires double the infrastructure during deployment (both environments running simultaneously)
- Database migrations need careful handling — both versions must work with the same schema during cutover
- Often implemented via DNS switching, load balancer target group swaps, or container orchestration
- Best for applications where rollback speed is critical — payment systems, healthcare, financial services

---

[← Service Mesh](086-service-mesh.md) · [Contents](../../README.md#contents) · [Canary Deployment →](088-canary-deployment.md)
