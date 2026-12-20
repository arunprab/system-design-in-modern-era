# Chapter 7: APIs

*Part 2 · API*

![APIs diagram](../../assets/diagrams/007-apis.svg)

## Overview

An API (Application Programming Interface) is a contract that defines how two software components communicate. It specifies what requests you can make, what data to send, and what responses to expect. APIs are the glue of modern software — they let your mobile app talk to your server, your server talk to a payment provider, and your microservices talk to each other.

## Analogy

> A restaurant menu — it tells you what you can order, what ingredients are in each dish, and what you will get back.

## Key Points

- APIs abstract away implementation details — you call "send email" without knowing how the email server works internally
- Common formats: REST (HTTP + JSON), GraphQL (flexible queries), gRPC (binary, fast), SOAP (XML, enterprise)
- API versioning (v1/v2) lets you evolve without breaking existing consumers
- Good API design follows consistent naming, proper HTTP status codes, and clear error messages
- Documentation (OpenAPI/Swagger) is essential — an undocumented API is an unusable API
- APIs enable the platform economy: Stripe for payments, Twilio for SMS, AWS for infrastructure

---

[← HTTP/HTTPS](../part-01-foundation/006-http-https.md) · [Contents](../../README.md#contents) · [REST API →](008-rest-api.md)
