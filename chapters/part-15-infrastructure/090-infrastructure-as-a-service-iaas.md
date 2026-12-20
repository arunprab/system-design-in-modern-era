# Chapter 90: Infrastructure as a Service (IaaS)

*Part 15 · Infrastructure*

![Infrastructure as a Service (IaaS) diagram](../../assets/diagrams/090-infrastructure-as-a-service-iaas.svg)

## Overview

Infrastructure as a Service (IaaS) is a cloud computing model that provides compute, network, and storage resources over the internet via a subscription. Instead of buying and maintaining physical servers, you rent virtual infrastructure that can scale up or down in minutes. IaaS sparked the cloud revolution in the early 2010s as internet speeds made it practical to deliver digital services remotely, enabling companies to move from capital expenditure (buying hardware) to operational expenditure (paying for usage).

## Analogy

> Renting an apartment instead of building a house — you get the space (compute), utilities (network), and storage without owning or maintaining the building.

## Key Points

- On-demand provisioning: spin up 100 servers in minutes, tear them down when done — no hardware procurement cycle
- Pay-as-you-go: pay only for the compute hours, storage GB, and network bandwidth you actually consume
- You manage: operating system, applications, data, and runtime. The provider manages: physical hardware, networking, virtualization
- Elastic scaling: auto-scale from 2 to 200 instances based on traffic — handle Black Friday without pre-buying servers
- Global availability: deploy in any region worldwide without building data centers — AWS has 30+ regions
- Examples: AWS EC2 + EBS + VPC, Azure Virtual Machines, Google Compute Engine — the foundation layer that PaaS and SaaS build upon

---

[← Infrastructure as Code](089-infrastructure-as-code.md) · [Contents](../../README.md#contents) · [Cloud Bursting →](091-cloud-bursting.md)
