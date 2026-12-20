# Chapter 50: CORS

*Part 9 · Security*

![CORS diagram](../../assets/diagrams/050-cors.svg)

## Overview

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls which websites can make requests to your API. By default, browsers block JavaScript from making requests to a different domain than the page was loaded from (same-origin policy). CORS headers tell the browser which cross-origin requests are allowed.

## Analogy

> A building security guard who checks visitor badges — only people from approved companies (origins) are allowed in.

## Key Points

- Same-origin policy: a page from app.example.com cannot call api.other.com unless the server explicitly allows it
- The server responds with Access-Control-Allow-Origin header specifying which origins are permitted
- Preflight requests: for complex requests (PUT, DELETE, custom headers), the browser sends an OPTIONS request first to check permissions
- Access-Control-Allow-Methods and Access-Control-Allow-Headers specify which HTTP methods and headers are allowed
- Credentials (cookies, auth headers) require Access-Control-Allow-Credentials: true and cannot use wildcard (\*) origins
- CORS is a browser-only protection — server-to-server calls and tools like curl are not affected

---

[← SSL/TLS Certificates](049-ssl-tls-certificates.md) · [Contents](../../README.md#contents) · [API Security →](051-api-security.md)
