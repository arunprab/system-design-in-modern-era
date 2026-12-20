# Chapter 73: Stream Processing

*Part 13 · Data Processing*

![Stream Processing diagram](../../assets/diagrams/073-stream-processing.svg)

## Overview

Stream processing analyzes and acts on data continuously as it arrives, rather than waiting to collect a batch. Events flow through a processing pipeline in real-time, enabling immediate reactions — fraud detection within milliseconds, live dashboards updating every second, or real-time recommendations as users browse. It complements batch processing for time-sensitive use cases.

## Analogy

> A factory assembly line — each item is processed as it arrives on the conveyor belt, not stored in a warehouse and processed later.

## Key Points

- Events are processed individually or in micro-batches (e.g., every 100ms) as they arrive from producers
- Windowing: group events by time (tumbling, sliding, session windows) for aggregations like "clicks per minute"
- Exactly-once semantics: frameworks like Kafka Streams and Flink guarantee each event is processed exactly once, even during failures
- Stateful processing: maintain running aggregates (counts, averages) in memory with checkpointing for fault tolerance
- Use cases: real-time fraud detection, live analytics dashboards, IoT sensor monitoring, recommendation engines
- Tools: Apache Kafka Streams, Apache Flink, AWS Kinesis Data Analytics, Apache Spark Structured Streaming

---

[← Data Lakes vs Warehouses](072-data-lakes-vs-warehouses.md) · [Contents](../../README.md#contents) · [Batch Processing →](074-batch-processing.md)
