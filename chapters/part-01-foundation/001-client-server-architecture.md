# Chapter 1: Client-Server Architecture

*Part 1 · Foundation*

![Client-Server Architecture diagram](../../assets/diagrams/001-client-server-architecture.svg)

## Overview

Client-server architecture is the foundational model of the internet. Clients (browsers, mobile apps, IoT devices) send requests, and servers process those requests and return responses. The client handles the user interface and user interactions, while the server handles business logic, data storage, and security. This separation allows each side to evolve independently.

## Analogy

> A customer (client) ordering food at a restaurant counter (server) — the customer says what they want, the kitchen prepares it, and the counter hands it back.

## Key Points

- Clients initiate all communication — servers wait for requests and respond (request-response model)
- Separation of concerns: the UI can be rebuilt (web → mobile) without changing the server, and vice versa
- Servers are shared resources — one server handles requests from thousands of clients simultaneously
- Stateless servers (each request is independent) are easier to scale horizontally by adding more server instances
- Thick clients (desktop apps) do more processing locally; thin clients (web browsers) rely heavily on the server
- Modern evolution: microservices split the "server" into many small servers, each handling one domain

---

[Contents](../../README.md#contents) · [IP Address →](002-ip-address.md)
