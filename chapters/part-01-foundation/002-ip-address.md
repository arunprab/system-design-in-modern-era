# Chapter 2: IP Address

*Part 1 · Foundation*

![IP Address diagram](../../assets/diagrams/002-ip-address.svg)

## Overview

An IP (Internet Protocol) address is a unique numerical identifier assigned to every device connected to a network. It serves two purposes: identifying the host (who you are) and providing the location for routing (where you are). IP addresses are how data packets find their way across the internet from source to destination.

## Analogy

> A street address for your house — it uniquely identifies where you are so mail (data packets) can be delivered to you.

## Key Points

- IPv4: 32-bit addresses (e.g., 192.168.1.1) — about 4.3 billion possible addresses, now exhausted globally
- IPv6: 128-bit addresses (e.g., 2001:0db8::1) — virtually unlimited addresses (340 undecillion) to support IoT growth
- Public IPs are globally unique and routable on the internet; private IPs (10.x.x.x, 192.168.x.x) are for local networks only
- NAT (Network Address Translation) lets many devices share one public IP — your home router does this
- Static IPs stay the same (used for servers); dynamic IPs change periodically (used for consumer devices via DHCP)
- DNS translates domain names to IP addresses so humans do not need to memorize numbers

---

[← Client-Server Architecture](001-client-server-architecture.md) · [Contents](../../README.md#contents) · [DNS →](003-dns.md)
