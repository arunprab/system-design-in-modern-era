# Chapter 51: API Security

*Part 9 · Security*

![API Security diagram](../../assets/diagrams/051-api-security.svg)

## Overview

API Security encompasses the practices that protect your APIs from unauthorized access, data breaches, and abuse. Since APIs expose your business logic and data to the network, they are a primary attack surface. A layered approach combines authentication (who are you?), authorization (what can you do?), input validation, encryption, and monitoring.

## Analogy

> Airport security — multiple checkpoints (ID check, bag scan, boarding pass) before you reach the plane.

## Key Points

- Authentication verifies identity using API keys, OAuth tokens, or mutual TLS certificates
- Authorization controls what authenticated users can access — role-based (RBAC) or attribute-based (ABAC)
- Input validation rejects malformed or malicious payloads before they reach business logic (prevents SQL injection, XSS)
- All API traffic should use HTTPS/TLS to encrypt data in transit — never send credentials over plain HTTP
- Rate limiting and throttling prevent brute-force attacks and denial-of-service
- Audit logging records every API call for forensic analysis and compliance requirements

---

[← CORS](050-cors.md) · [Contents](../../README.md#contents) · [DevSecOps →](052-devsecops.md)
