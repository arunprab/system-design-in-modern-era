# Chapter 14: Time-Series Database

*Part 3 · Data Storage*

![Time-Series Database diagram](../../assets/diagrams/014-time-series-database.svg)

## Overview

A time-series database (TSDB) is optimized for storing and querying data points indexed by time — metrics, sensor readings, stock prices, and event logs. Unlike general-purpose databases, TSDBs exploit the append-mostly, time-ordered nature of this data to achieve massive write throughput and efficient time-range queries. They automatically handle data retention, downsampling, and compression.

## Analogy

> A flight recorder (black box) that continuously logs altitude, speed, and engine metrics every second — optimized for writing fast and replaying any time window, not for random lookups by passenger name.

## Key Points

- Write-optimized: append-only ingestion at millions of data points per second — no random updates or deletes needed
- Time-range queries: "give me CPU usage from 2pm to 3pm" is a first-class operation, not a table scan
- Automatic downsampling: raw data (1s intervals) is aggregated into coarser granularity (1min, 1hr) as it ages — saves storage
- Retention policies: automatically delete data older than N days — no manual cleanup needed
- Compression: columnar storage + delta encoding + gorilla compression achieve 10-20x compression ratios on numeric time-series
- Examples: InfluxDB, TimescaleDB (PostgreSQL extension), Amazon Timestream, Prometheus, QuestDB — each optimized for different scale/query patterns

---

[← Write-Ahead Log (WAL)](013-write-ahead-log-wal.md) · [Contents](../../README.md#contents) · [Vector Database →](015-vector-database.md)
