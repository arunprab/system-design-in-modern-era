# Chapter 22: Load Balancers

*Part 4 · Scaling*

![Load Balancers diagram](../../assets/diagrams/022-load-balancers.svg)

## Overview

A load balancer distributes incoming network traffic across multiple servers to ensure no single server is overwhelmed. It sits between clients and your server fleet, routing each request to the most appropriate server based on algorithms like round-robin, least connections, or weighted distribution. Load balancers also detect unhealthy servers and stop sending traffic to them.

## Analogy

> A traffic officer at a busy intersection directing cars to different lanes to prevent any one lane from getting jammed.

## Key Points

- Layer 4 (TCP/UDP): routes based on IP and port — fast but cannot inspect HTTP content (e.g., AWS NLB)
- Layer 7 (HTTP): routes based on URL path, headers, cookies — enables path-based routing and sticky sessions (e.g., AWS ALB)
- Algorithms: round-robin (equal distribution), least connections (send to least busy), weighted (send more to powerful servers)
- Health checks: periodically probe servers and remove unhealthy ones from rotation — users never see the failure
- SSL termination: the load balancer handles TLS encryption/decryption, offloading CPU-intensive work from application servers
- Global load balancing: DNS-based (Route 53) or anycast (Global Accelerator) distributes traffic across regions

---

[← Horizontal Scaling](021-horizontal-scaling.md) · [Contents](../../README.md#contents) · [Database Indexing →](023-database-indexing.md)
