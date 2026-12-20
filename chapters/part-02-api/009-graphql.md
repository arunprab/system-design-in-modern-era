# Chapter 9: GraphQL

*Part 2 · API*

![GraphQL diagram](../../assets/diagrams/009-graphql.svg)

## Overview

GraphQL is a query language for APIs that lets clients request exactly the data they need in a single request. Unlike REST where each endpoint returns a fixed data shape, GraphQL has a single endpoint where clients specify the fields they want. This eliminates over-fetching (getting more data than needed) and under-fetching (needing multiple requests to get all data).

## Analogy

> Ordering at a buffet where you pick exactly what you want on your plate, versus a set menu where you get a fixed meal whether you want every dish or not.

## Key Points

- Single endpoint: POST /graphql with a query describing exactly which fields and nested relationships to return
- Eliminates over-fetching: a mobile app can request just name and avatar, while the web app requests the full profile
- Eliminates under-fetching: get a user, their orders, and each order items in one request instead of three REST calls
- Strongly typed schema: the server defines types and fields, enabling auto-completion, validation, and documentation
- Subscriptions enable real-time updates over WebSocket — the server pushes data when it changes
- Trade-off: more complex server implementation, harder to cache (single endpoint), and N+1 query problems require DataLoader batching

---

[← REST API](008-rest-api.md) · [Contents](../../README.md#contents) · [Databases →](../part-03-data-storage/010-databases.md)
