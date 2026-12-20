# Chapter 86: Service Mesh

*Part 15 · Infrastructure*

![Service Mesh diagram](../../assets/diagrams/086-service-mesh.svg)

## Overview

A service mesh is a dedicated infrastructure layer that handles service-to-service communication in a microservices architecture. It uses sidecar proxies (one per service instance) to manage traffic routing, load balancing, encryption, authentication, and observability — without requiring any changes to application code. The mesh handles the networking so developers focus on business logic.

## Analogy

> A postal system for an office building — instead of each department managing its own mail delivery, a dedicated mail room handles routing, tracking, and security for all inter-department communication.

## Key Points

- Sidecar proxy: a lightweight proxy (Envoy) runs alongside each service instance, intercepting all inbound and outbound traffic
- Mutual TLS (mTLS): the mesh automatically encrypts all service-to-service traffic and verifies identities — zero-trust networking
- Traffic management: canary deployments, A/B testing, circuit breaking, and retries configured via mesh policies, not application code
- Observability: the mesh automatically generates metrics, traces, and access logs for every service call — no instrumentation needed
- Control plane (Istio, Linkerd) manages configuration; data plane (Envoy proxies) handles actual traffic
- Trade-off: adds latency (~1ms per hop through sidecar), memory overhead per pod, and operational complexity — best for large microservice deployments (50+ services)

---

[← Container Orchestration](085-container-orchestration.md) · [Contents](../../README.md#contents) · [Blue-Green Deployment →](087-blue-green-deployment.md)
