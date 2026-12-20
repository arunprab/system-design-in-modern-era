# Chapter 6: HTTP/HTTPS

*Part 1 · Foundation*

![HTTP/HTTPS diagram](../../assets/diagrams/006-http-https.svg)

## Overview

HTTP (HyperText Transfer Protocol) is the foundation of data communication on the web. It defines how clients and servers exchange messages using methods like GET, POST, PUT, and DELETE. HTTPS adds TLS/SSL encryption on top of HTTP, ensuring that data in transit cannot be read or tampered with by attackers. Every website, API, and web service uses HTTP/HTTPS.

## Analogy

> HTTP is like sending a postcard (anyone can read it in transit). HTTPS is like sending a sealed, tamper-proof envelope.

## Key Points

- HTTP is stateless: each request is independent — the server does not remember previous requests without cookies or tokens
- Methods: GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE (remove) — each has specific semantics
- Status codes: 2xx (success), 3xx (redirect), 4xx (client error), 5xx (server error) — always return appropriate codes
- HTTP/2 adds multiplexing (multiple requests over one connection), header compression, and server push
- HTTP/3 uses QUIC (UDP-based) instead of TCP, reducing connection setup time and improving performance on lossy networks
- HTTPS is mandatory for any site handling user data — browsers mark HTTP sites as "Not Secure" and search engines penalize them

---

[← Latency](005-latency.md) · [Contents](../../README.md#contents) · [APIs →](../part-02-api/007-apis.md)
