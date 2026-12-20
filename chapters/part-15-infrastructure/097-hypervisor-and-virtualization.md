# Chapter 97: Hypervisor & Virtualization

*Part 15 · Infrastructure*

![Hypervisor & Virtualization diagram](../../assets/diagrams/097-hypervisor-and-virtualization.svg)

## Overview

A hypervisor is software that creates and manages virtual machines (VMs) by abstracting physical hardware into multiple isolated virtual environments. Each VM runs its own operating system and applications, believing it has dedicated hardware. Virtualization is the foundation of cloud computing — it allows one physical server to host dozens of isolated tenants, maximizing hardware utilization from ~15% to ~80%.

## Analogy

> An apartment building — one physical structure (server) is divided into many independent apartments (VMs), each with its own kitchen, bathroom, and front door. Tenants are isolated from each other but share the building foundation.

## Key Points

- Type 1 (bare-metal): runs directly on hardware — VMware ESXi, Xen, KVM, AWS Nitro. Used in data centers and cloud providers
- Type 2 (hosted): runs on top of a host OS — VirtualBox, VMware Workstation. Used for development and testing
- Isolation: each VM has its own kernel, filesystem, and network stack — a crash in one VM cannot affect others
- Resource allocation: hypervisor divides CPU cores, RAM, and storage among VMs with guaranteed minimums and burstable limits
- Live migration: move a running VM from one physical host to another without downtime — enables hardware maintenance without service interruption
- Containers vs VMs: containers share the host kernel (lighter, faster startup) while VMs have full OS isolation (stronger security boundary)

---

[← Serverless Architecture](096-serverless-architecture.md) · [Contents](../../README.md#contents) · [Private Cloud →](098-private-cloud.md)
