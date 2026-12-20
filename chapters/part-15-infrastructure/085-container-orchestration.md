# Chapter 85: Container Orchestration

*Part 15 · Infrastructure*

![Container Orchestration diagram](../../assets/diagrams/085-container-orchestration.svg)

## Overview

Container orchestration automates the deployment, scaling, networking, and management of containerized applications across clusters of machines. Instead of manually starting containers on specific servers, an orchestrator decides where to place them, restarts them if they crash, scales them based on load, and handles service discovery so containers can find each other.

## Analogy

> An air traffic controller managing hundreds of planes (containers) — assigning runways, rerouting around problems, and ensuring safe spacing.

## Key Points

- Kubernetes is the dominant orchestrator: declarative config (YAML), self-healing, rolling updates, and a massive ecosystem
- Scheduling: the orchestrator places containers on nodes based on resource requirements (CPU, memory) and constraints
- Self-healing: if a container crashes, the orchestrator automatically restarts it; if a node dies, containers are rescheduled
- Service discovery: containers register with an internal DNS so they can find each other by name, not IP address
- Horizontal Pod Autoscaler (HPA) in Kubernetes scales containers based on CPU, memory, or custom metrics
- Alternatives: AWS ECS/Fargate (simpler, AWS-native), Docker Swarm (lightweight), Nomad (HashiCorp, multi-workload)

---

[← Consistent Hashing](../part-14-distributed/084-consistent-hashing.md) · [Contents](../../README.md#contents) · [Service Mesh →](086-service-mesh.md)
