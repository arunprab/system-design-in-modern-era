# Chapter 91: Cloud Bursting

*Part 15 · Infrastructure*

![Cloud Bursting diagram](../../assets/diagrams/091-cloud-bursting.svg)

## Overview

Cloud bursting is a hybrid cloud configuration where a private cloud automatically overflows workloads to a public cloud when computing demand spikes beyond private capacity. During normal operation, the application runs entirely on private infrastructure. When a traffic spike hits, additional instances spin up in the public cloud to absorb the excess load, then scale back down when demand subsides — you only pay for the burst capacity you use.

## Analogy

> A restaurant with a fixed dining room (private cloud) that opens an overflow patio (public cloud) during Friday dinner rush — the patio closes when the rush ends.

## Key Points

- Normal traffic runs on private cloud infrastructure where you have full control over security and compliance
- When demand exceeds private capacity, a load balancer or orchestrator automatically provisions public cloud instances
- Burst instances are temporary — they are terminated when demand returns to normal, minimizing public cloud costs
- Requires hybrid cloud networking: VPN or direct connect between private and public cloud for low-latency communication
- Use cases: seasonal retail spikes (Black Friday), batch processing deadlines, unexpected viral traffic, disaster recovery
- Challenges: data locality (burst instances need access to data), latency between clouds, and consistent security policies across environments

---

[← Infrastructure as a Service (IaaS)](090-infrastructure-as-a-service-iaas.md) · [Contents](../../README.md#contents) · [Kubernetes →](092-kubernetes.md)
