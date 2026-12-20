# Chapter 83: Heartbeat

*Part 14 · Distributed*

![Heartbeat diagram](../../assets/diagrams/083-heartbeat.svg)

## Overview

A heartbeat is a periodic signal sent between nodes in a distributed system to indicate liveness. If a node stops sending heartbeats (or a monitor stops receiving them), the system assumes that node has failed and triggers recovery actions — reassigning its work, electing a new leader, or removing it from the load balancer. Heartbeats are the foundation of failure detection in distributed systems.

## Analogy

> A security guard doing hourly check-ins by radio — if the guard misses two consecutive check-ins, the control room assumes something is wrong and sends backup.

## Key Points

- Interval and timeout: heartbeats are sent every N seconds (e.g., 5s); if M consecutive heartbeats are missed (e.g., 3), the node is declared dead
- Leader heartbeats: in Raft/Paxos, the leader sends heartbeats to followers — if followers stop receiving them, they start a new election
- Application-level heartbeats: services register with a registry (Consul, Eureka) and send periodic heartbeats; missed heartbeats deregister the service
- TCP keepalive vs application heartbeat: TCP keepalive detects dead connections but not application-level hangs (e.g., deadlocked thread) — use both
- False positives: network congestion or GC pauses can cause missed heartbeats — use adaptive timeouts or phi-accrual failure detectors to reduce false alarms
- Used in: Kafka (broker liveness), Kubernetes (node status), ZooKeeper (session management), ELB (target health checks)

---

[← ZooKeeper](082-zookeeper.md) · [Contents](../../README.md#contents) · [Consistent Hashing →](084-consistent-hashing.md)
