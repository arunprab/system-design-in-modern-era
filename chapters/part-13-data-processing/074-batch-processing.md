# Chapter 74: Batch Processing

*Part 13 · Data Processing*

![Batch Processing diagram](../../assets/diagrams/074-batch-processing.svg)

## Overview

Batch processing handles large volumes of data by collecting records over a period and processing them all at once, rather than one at a time. It is optimized for throughput (processing millions of records efficiently) rather than latency (responding instantly). Common use cases include nightly ETL jobs, monthly billing runs, ML model training, and generating analytics reports.

## Analogy

> Doing laundry — you collect dirty clothes all week and wash them in one big load, rather than washing each item immediately.

## Key Points

- Batch jobs run on a schedule (hourly, daily) or are triggered when enough data accumulates
- Frameworks like Apache Spark, Hadoop MapReduce, and AWS Glue distribute work across many machines
- Ideal for ETL (Extract, Transform, Load) pipelines that move data from operational DBs to data warehouses
- ML model training is inherently batch — you process the entire training dataset in epochs
- Trade-off vs stream processing: batch has higher latency (minutes to hours) but simpler error handling and replay
- Checkpointing allows batch jobs to resume from where they failed rather than restarting from scratch

---

[← Stream Processing](073-stream-processing.md) · [Contents](../../README.md#contents) · [Consensus Algorithms →](../part-14-distributed/075-consensus-algorithms.md)
