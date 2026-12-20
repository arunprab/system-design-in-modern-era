# Chapter 49: SSL/TLS Certificates

*Part 9 · Security*

![SSL/TLS Certificates diagram](../../assets/diagrams/049-ssl-tls-certificates.svg)

## Overview

SSL/TLS certificates enable encrypted communication between clients and servers, preventing eavesdropping and tampering. TLS (Transport Layer Security, the successor to SSL) uses public-key cryptography to establish a secure channel. A certificate, issued by a Certificate Authority (CA), proves the server identity so clients know they are talking to the real server, not an impersonator.

## Analogy

> A notarized ID card — a trusted authority (CA) vouches that this server is who it claims to be, and the encrypted envelope ensures nobody can read the conversation.

## Key Points

- TLS handshake: client and server exchange certificates, agree on encryption algorithms, and establish a shared secret key
- Certificate chain: your certificate is signed by an intermediate CA, which is signed by a root CA trusted by browsers
- Let us Encrypt provides free, automated certificates — no excuse for running HTTP in production
- Certificate expiry: certificates have a validity period (typically 90 days for Let us Encrypt, 1 year for paid CAs) and must be renewed
- mTLS (mutual TLS): both client and server present certificates — used for service-to-service authentication in zero-trust networks
- HSTS (HTTP Strict Transport Security): tells browsers to always use HTTPS, preventing downgrade attacks

---

[← OAuth & JWT](048-oauth-and-jwt.md) · [Contents](../../README.md#contents) · [CORS →](050-cors.md)
