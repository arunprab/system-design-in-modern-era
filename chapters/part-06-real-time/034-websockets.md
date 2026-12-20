# Chapter 34: WebSockets

*Part 6 · Real-time*

![WebSockets diagram](../../assets/diagrams/034-websockets.svg)

## Overview

WebSockets provide full-duplex, persistent communication between a client and server over a single TCP connection. Unlike HTTP request-response where the client must initiate every exchange, WebSockets allow the server to push data to the client at any time. This eliminates the overhead of repeated HTTP connections and enables true real-time applications.

## Analogy

> A phone call — once connected, both parties can speak at any time without hanging up and redialing for each sentence.

## Key Points

- Starts as an HTTP request with an Upgrade header, then switches to the WebSocket protocol (ws:// or wss://)
- Full-duplex: both client and server can send messages independently at any time — no request-response cycle
- Persistent connection: one TCP connection stays open for the entire session, eliminating connection setup overhead
- Use cases: live chat, multiplayer games, real-time dashboards, collaborative editing, stock tickers, notifications
- Scaling challenge: each WebSocket connection is stateful and tied to a specific server — requires sticky sessions or a pub/sub layer (Redis) for broadcasting
- Alternatives: Server-Sent Events (SSE) for server-to-client only streaming, long polling for simpler implementations with HTTP

---

[← CDN](../part-05-storage/033-cdn.md) · [Contents](../../README.md#contents) · [Webhooks →](035-webhooks.md)
