# Chapter 4: Proxy / Reverse Proxy

*Part 1 · Foundation*

![Proxy / Reverse Proxy diagram](../../assets/diagrams/004-proxy-reverse-proxy.svg)

## Overview

A proxy is an intermediary server that sits between a client and a destination server. A forward proxy acts on behalf of clients (hiding their identity), while a reverse proxy acts on behalf of servers (hiding server details and distributing load). Reverse proxies are fundamental to modern web architecture — nearly every production system uses one.

## Analogy

> A forward proxy is like a personal assistant making calls on your behalf (the recipient does not know who you are). A reverse proxy is like a company receptionist who routes your call to the right department.

## Key Points

- Forward proxy: clients route traffic through it to access blocked content, cache responses, or hide their IP address
- Reverse proxy: sits in front of servers to handle SSL termination, load balancing, caching, and compression
- SSL termination: the reverse proxy handles encryption/decryption so backend servers deal with plain HTTP
- Caching: frequently requested responses are served directly from the proxy without hitting the backend
- Security: the reverse proxy hides backend server IPs and can filter malicious requests (WAF functionality)
- Examples: Nginx (most popular reverse proxy), HAProxy (high-performance TCP/HTTP), Envoy (modern, service mesh), Cloudflare (CDN + reverse proxy)

---

[← DNS](003-dns.md) · [Contents](../../README.md#contents) · [Latency →](005-latency.md)
