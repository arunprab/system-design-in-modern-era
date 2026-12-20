# Chapter 13: Write-Ahead Log (WAL)

*Part 3 · Data Storage*

![Write-Ahead Log (WAL) diagram](../../assets/diagrams/013-write-ahead-log-wal.svg)

## Overview

A write-ahead log is an append-only file where a database records every change before applying it to the actual data files. If the system crashes mid-write, the WAL provides a complete record of intended changes that can be replayed during recovery. This guarantees durability (committed data survives crashes) and enables replication (ship the WAL to replicas for synchronization).

## Analogy

> A pilot pre-flight checklist written in ink before takeoff — even if something goes wrong mid-flight, the ground crew knows exactly what was planned and can reconstruct the situation.

## Key Points

- Write path: write to WAL (sequential, fast) → acknowledge to client → later flush to data files (random I/O, slower)
- Crash recovery: on restart, replay uncommitted WAL entries to restore the database to a consistent state — no data loss for committed transactions
- Sequential writes: appending to a log is much faster than random writes to B-tree pages — WAL converts random I/O to sequential I/O
- Replication: ship WAL segments to replicas (PostgreSQL streaming replication, MySQL binlog) — replicas replay the same changes
- Log-structured systems: LSM trees (LevelDB, RocksDB, Cassandra) and Kafka are entirely built on the WAL concept — the log IS the database
- Checkpointing: periodically flush all WAL changes to data files and truncate old WAL segments to prevent unbounded log growth

---

[← Key-Value Store](012-key-value-store.md) · [Contents](../../README.md#contents) · [Time-Series Database →](014-time-series-database.md)
