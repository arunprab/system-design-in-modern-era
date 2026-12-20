# Chapter 41: Fanout

*Part 7 · Architecture*

![Fanout diagram](../../assets/diagrams/041-fanout.svg)

## Overview

Fanout is a messaging pattern where a single message or event is delivered to multiple recipients simultaneously. When a user posts on social media, that post must appear in the feeds of all their followers — this is the fanout problem. There are two strategies: fanout-on-write (push the post to all follower feeds at write time) and fanout-on-read (pull and assemble the feed at read time).

## Analogy

> A newspaper printing press (fanout-on-write) prints copies for every subscriber and delivers them proactively. A library (fanout-on-read) keeps one copy and lets readers come browse it when they want.

## Key Points

- Fanout-on-write (push): when a user posts, immediately write that post to every follower feed — fast reads but expensive writes for popular users
- Fanout-on-read (pull): when a user opens their feed, query all followed users for recent posts and merge — cheap writes but slow reads
- Hybrid approach: use fanout-on-write for normal users (&lt;10K followers) and fanout-on-read for celebrities (millions of followers)
- SNS/SQS fanout: publish one message to an SNS topic, which delivers copies to multiple SQS queues — each consumer gets its own copy
- Event-driven fanout: EventBridge or Kafka topics with multiple consumer groups — each group processes the event independently
- Trade-off: fanout-on-write uses more storage (N copies) and has write amplification, but guarantees fast O(1) feed reads — critical for social media at scale

---

[← Database-per-Service](040-database-per-service.md) · [Contents](../../README.md#contents) · [Event-Driven Architecture →](042-event-driven-architecture.md)
