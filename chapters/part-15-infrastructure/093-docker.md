# Chapter 93: Docker

*Part 15 · Infrastructure*

![Docker diagram](../../assets/diagrams/093-docker.svg)

## Overview

Docker is a platform that packages applications and their dependencies into lightweight, portable containers. A container includes everything needed to run — code, runtime, libraries, and config — so it runs identically on a developer laptop, CI server, and production. Unlike virtual machines, containers share the host OS kernel, making them start in seconds and use minimal overhead.

## Analogy

> A shipping container for software — no matter what is inside, it fits on any ship (server) and is handled the same way everywhere.

## Key Points

- Dockerfile defines the build recipe: base image, install dependencies, copy code, set entrypoint — reproducible builds
- Images are immutable snapshots; containers are running instances of images — like classes and objects
- Layers: each Dockerfile instruction creates a cached layer — rebuilds only re-run changed layers, saving minutes
- Docker Hub / ECR: registries store and distribute images — push once, pull from any environment
- Isolation: each container has its own filesystem, network, and process space — but shares the host kernel (lighter than VMs)
- Docker Compose: define multi-container apps (app + database + cache) in one YAML file for local development

---

[← Kubernetes](092-kubernetes.md) · [Contents](../../README.md#contents) · [Containers as a Service (CaaS) →](094-containers-as-a-service-caas.md)
