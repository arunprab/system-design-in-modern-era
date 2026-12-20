# Chapter 100: Hybrid Cloud

*Part 15 · Infrastructure*

![Hybrid Cloud diagram](../../assets/diagrams/100-hybrid-cloud.svg)

## Overview

Hybrid cloud combines private cloud (or on-premises infrastructure) with public cloud services, connected by networking and orchestration that allows data and applications to move between them. Workloads run where they fit best: sensitive data stays on-premises for compliance, burst capacity goes to public cloud for cost efficiency, and a unified management plane treats both as one environment.

## Analogy

> Working from home and the office — sensitive meetings happen in the secure office (private), but you use the coffee shop (public cloud) when you need extra space or a change of scenery. Your laptop and VPN let you work seamlessly in both.

## Key Points

- Workload placement: keep regulated data on-premises, burst compute-heavy jobs to public cloud, run dev/test in public cloud cheaply
- Unified management: tools like Kubernetes (EKS Anywhere, Anthos), Terraform, and Azure Arc manage both environments from one control plane
- Data gravity: large datasets stay where they are (on-prem) while compute moves to the data — avoids expensive data transfer
- Cloud bursting: when private capacity is exhausted, overflow automatically to public cloud and scale back when demand subsides
- Connectivity: AWS Direct Connect, Azure ExpressRoute, or VPN tunnels provide low-latency, secure links between environments
- Trade-off: operational complexity of managing two environments, networking between them, and keeping security policies consistent across both

---

[← Public Cloud](099-public-cloud.md) · [Contents](../../README.md#contents)
