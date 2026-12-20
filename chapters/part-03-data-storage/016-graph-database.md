# Chapter 16: Graph Database

*Part 3 · Data Storage*

![Graph Database diagram](../../assets/diagrams/016-graph-database.svg)

## Overview

A graph database stores data as nodes (entities) and edges (relationships), making it trivial to traverse connections that would require expensive recursive JOINs in relational databases. Queries like "find all friends-of-friends who like jazz" execute in milliseconds regardless of total dataset size, because traversal follows direct pointers rather than scanning tables. Graph databases excel when relationships ARE the data.

## Analogy

> A social network map on a whiteboard — people are sticky notes (nodes) connected by strings (edges). To find mutual friends, you just follow the strings instead of searching through a spreadsheet of connections.

## Key Points

- Property graph model: nodes and edges both have labels and key-value properties — rich, typed relationships
- Traversal queries: "find shortest path between A and B" or "find all nodes within 3 hops" are native O(1)-per-hop operations
- Query languages: Cypher (Neo4j), Gremlin (Apache TinkerPop), SPARQL (RDF) — designed for pattern matching on graphs
- Use cases: social networks (friend recommendations), fraud detection (ring patterns), knowledge graphs (entity relationships), dependency mapping
- Index-free adjacency: each node directly references its neighbors — no index lookup needed during traversal, constant time per hop
- Examples: Neo4j (most popular), Amazon Neptune (managed), TigerGraph (analytics), ArangoDB (multi-model), JanusGraph (distributed)

---

[← Vector Database](015-vector-database.md) · [Contents](../../README.md#contents) · [Document Database →](017-document-database.md)
