# Chapter 94: Containers as a Service (CaaS)

*Part 15 · Infrastructure*

![Containers as a Service (CaaS) diagram](../../assets/diagrams/094-containers-as-a-service-caas.svg)

## Overview

Containers as a Service (CaaS) is a cloud service model that lets you deploy and manage containerized applications without managing the underlying infrastructure or orchestration platform. The provider handles the cluster, scaling, networking, and OS patching — you just push container images and define how many instances to run. CaaS sits between IaaS (you manage everything) and PaaS (provider manages everything including the runtime).

## Analogy

> A valet parking service for containers — you hand over your car (container image), tell them when you need it, and they handle parking, retrieval, and lot management.

## Key Points

- You provide: container images and deployment configuration (CPU, memory, replicas, health checks)
- Provider manages: cluster provisioning, node scaling, OS patching, networking, load balancing, and orchestration
- No cluster management: unlike self-managed Kubernetes, you never SSH into nodes or worry about control plane upgrades
- Examples: AWS Fargate (serverless containers), Azure Container Instances, Google Cloud Run, AWS App Runner
- Pay-per-use: billed for vCPU-seconds and memory-GB-seconds your containers actually consume — no idle node costs
- Trade-off vs self-managed K8s: less control over networking and scheduling, but dramatically less operational overhead — ideal for teams without dedicated platform engineers

---

[← Docker](093-docker.md) · [Contents](../../README.md#contents) · [Self-Healing Systems →](095-self-healing-systems.md)
