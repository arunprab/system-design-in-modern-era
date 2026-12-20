# Chapter 8: REST API

*Part 2 · API*

![REST API diagram](../../assets/diagrams/008-rest-api.svg)

## Overview

REST (Representational State Transfer) is an architectural style for designing web APIs using standard HTTP methods. Resources are identified by URLs, and operations map to HTTP verbs: GET (read), POST (create), PUT (update), DELETE (remove). REST APIs are stateless — each request contains all the information needed to process it, with no server-side session state.

## Analogy

> A library catalog system — each book has a unique call number (URL), and you can check it out (GET), donate a new one (POST), replace it (PUT), or remove it (DELETE).

## Key Points

- Resource-oriented: URLs represent nouns (/users/123, /orders/456), not actions (/getUser, /createOrder)
- Stateless: the server does not store client session state — every request includes authentication tokens and all needed context
- HTTP status codes communicate outcomes: 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 500 Internal Server Error
- HATEOAS: responses include links to related resources, allowing clients to discover the API dynamically
- Caching: GET responses can be cached using HTTP Cache-Control headers — dramatically reduces server load
- Pagination: large collections use limit/offset or cursor-based pagination to avoid returning millions of records at once

---

[← APIs](007-apis.md) · [Contents](../../README.md#contents) · [GraphQL →](009-graphql.md)
