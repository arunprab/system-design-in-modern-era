# Chapter 92: Kubernetes

*Part 15 · Infrastructure*

![Kubernetes diagram](../../assets/diagrams/092-kubernetes.svg)

## Overview

Kubernetes (K8s) is an open-source container orchestration platform that automates deploying, scaling, and managing containerized applications across clusters of machines. You declare the desired state (e.g., "run 5 replicas of my API") and Kubernetes continuously works to make reality match that state — restarting crashed containers, scaling on demand, and rolling out updates with zero downtime.

## Analogy

> An autopilot for your container fleet — you set the destination and rules, and it handles steering, speed, and course corrections automatically.

## Key Points

- Pods: the smallest deployable unit — one or more containers that share networking and storage
- Deployments: declare desired replica count and update strategy — K8s handles rolling updates and rollbacks
- Services: stable network endpoint (ClusterIP, LoadBalancer) that routes traffic to healthy pods regardless of which node they run on
- Horizontal Pod Autoscaler (HPA): automatically scales pods based on CPU, memory, or custom metrics
- Self-healing: if a pod crashes, K8s restarts it; if a node dies, pods are rescheduled to healthy nodes
- Ecosystem: Helm (package manager), Istio (service mesh), Argo (GitOps CD), Prometheus (monitoring) — massive community

---

[← Cloud Bursting](091-cloud-bursting.md) · [Contents](../../README.md#contents) · [Docker →](093-docker.md)
