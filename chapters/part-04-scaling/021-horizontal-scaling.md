# Chapter 21: Horizontal Scaling

*Part 4 · Scaling*

![Horizontal Scaling diagram](../../assets/diagrams/021-horizontal-scaling.svg)

## Overview

Horizontal scaling (scaling out) adds more machines to handle increased load, distributing work across a fleet of servers. Unlike vertical scaling which makes one machine bigger, horizontal scaling has no theoretical upper limit — you can keep adding servers. This is the foundation of cloud computing and how companies like Netflix and Amazon handle millions of concurrent users.

## Analogy

> Opening more checkout lanes at a grocery store during rush hour instead of making one cashier work faster.

## Key Points

- Add more servers behind a load balancer — each handles a portion of the traffic
- Requires stateless application design: any server can handle any request because session state is stored externally (Redis, DB)
- Auto-scaling: cloud platforms automatically add/remove instances based on CPU, memory, or request count metrics
- Better fault tolerance: if one server dies, the others continue serving — no single point of failure
- Cost-effective: use many small, cheap machines instead of one expensive high-end server
- Challenges: distributed state management, data consistency across nodes, and more complex deployment and monitoring

---

[← Vertical Scaling](020-vertical-scaling.md) · [Contents](../../README.md#contents) · [Load Balancers →](022-load-balancers.md)
