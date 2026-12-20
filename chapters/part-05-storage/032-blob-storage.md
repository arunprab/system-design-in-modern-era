# Chapter 32: Blob Storage

*Part 5 · Storage*

![Blob Storage diagram](../../assets/diagrams/032-blob-storage.svg)

## Overview

Blob (Binary Large Object) storage is designed for storing massive amounts of unstructured data — images, videos, PDFs, backups, logs, and any file that does not fit neatly into database rows. Unlike databases, blob storage is optimized for cheap, durable storage of large files with simple read/write access via HTTP APIs.

## Analogy

> A warehouse with numbered shelves — you store boxes (files) and retrieve them by their shelf number (key/path).

## Key Points

- Access via simple REST APIs: PUT to upload, GET to download, DELETE to remove — no complex query language needed
- Storage tiers let you optimize cost: hot (frequent access), cool (monthly access), archive (yearly access, cheapest)
- Durability is extreme — AWS S3 offers 99.999999999% (11 nines), meaning you would lose 1 file out of 10 billion in 10,000 years
- Content delivery: pair with a CDN to serve files globally with low latency
- Lifecycle policies automatically move old data to cheaper tiers or delete it after a retention period
- Examples: AWS S3, Azure Blob Storage, Google Cloud Storage — all offer similar APIs and pricing models

---

[← Failover](../part-04-scaling/031-failover.md) · [Contents](../../README.md#contents) · [CDN →](033-cdn.md)
