# Chapter 53: Zero Trust Architecture

*Part 9 · Security*

![Zero Trust Architecture diagram](../../assets/diagrams/053-zero-trust-architecture.svg)

## Overview

Zero Trust is a security model that assumes no implicit trust — every request must be authenticated and authorized regardless of where it originates. Traditional security uses a "castle and moat" approach (trust everything inside the network perimeter). Zero Trust eliminates the perimeter concept: a request from inside the corporate network is treated with the same suspicion as one from the public internet.

## Analogy

> An airport where every person is checked at every door — not just at the main entrance. Even if you passed security at the gate, you still need your boarding pass scanned at the jet bridge, and the flight attendant verifies your seat assignment.

## Key Points

- Never trust, always verify: every request is authenticated (who are you?) and authorized (can you do this?) regardless of network location
- Least privilege: users and services get the minimum permissions needed for their current task — no standing admin access
- Micro-segmentation: network is divided into small zones; lateral movement between services requires explicit authorization (not just being "inside the VPC")
- Continuous verification: trust is not a one-time check — sessions are re-evaluated based on device health, location changes, and behavioral anomalies
- Identity-centric: identity (user, service, device) replaces network location as the primary security boundary — mTLS between all services
- Implementation: service mesh (Istio mTLS), identity-aware proxies (BeyondCorp), short-lived credentials (IAM roles, SPIFFE), and policy engines (OPA)

---

[← DevSecOps](052-devsecops.md) · [Contents](../../README.md#contents) · [ACID Properties →](../part-10-consistency/054-acid-properties.md)
