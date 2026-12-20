# Chapter 48: OAuth & JWT

*Part 9 · Security*

![OAuth & JWT diagram](../../assets/diagrams/048-oauth-and-jwt.svg)

## Overview

OAuth 2.0 is an authorization framework that lets users grant third-party applications limited access to their resources without sharing passwords. JWT (JSON Web Token) is a compact, self-contained token format commonly used to carry authentication and authorization claims. Together, they form the backbone of modern API security and single sign-on (SSO).

## Analogy

> A hotel key card (JWT) — the front desk (OAuth server) verifies your identity once and gives you a card that opens specific doors (permissions) for a limited time.

## Key Points

- OAuth 2.0 flows: Authorization Code (web apps), Client Credentials (service-to-service), PKCE (mobile/SPA — most secure for public clients)
- JWT structure: Header (algorithm) + Payload (claims: user ID, roles, expiry) + Signature (tamper-proof verification)
- JWTs are self-contained: the server can verify them without a database lookup — just check the signature and expiry
- Access tokens (short-lived, ~15 min) authorize API calls; refresh tokens (long-lived, ~7 days) obtain new access tokens
- Never store JWTs in localStorage (XSS vulnerable) — use httpOnly cookies or in-memory storage
- Token revocation is the main challenge: since JWTs are self-contained, you cannot invalidate them before expiry without a blocklist

---

[← Idempotency](../part-08-protection/047-idempotency.md) · [Contents](../../README.md#contents) · [SSL/TLS Certificates →](049-ssl-tls-certificates.md)
