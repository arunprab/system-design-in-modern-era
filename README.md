<p align="center">
  <img src="assets/cover.png" alt="System Design in Modern Era, First Edition, by Arunkumar Prabhakaran" width="420">
</p>

# System Design in Modern Era

*First Edition · by Arunkumar Prabhakaran*

A plain-language reference to the 100 core concepts behind modern system design, from DNS and load balancers to consensus, sharding and zero trust. Each chapter is a single concept with the same four pieces:

1. **Diagram.** A static SVG that shows the idea at a glance.
2. **Overview.** What the concept is and why it matters.
3. **Analogy.** A real-world comparison to make it stick.
4. **Key points.** Six short takeaways, including the common trade-offs.

## How to read this book

The 15 parts build on each other, starting with the basics of how clients and servers talk, then moving through data, scaling, consistency, distributed systems and infrastructure. You can read it front to back or jump to any chapter from the contents below. Every chapter links to the previous and next one.

## Contents

### Part 1: Foundation

- 1. [Client-Server Architecture](chapters/part-01-foundation/001-client-server-architecture.md)
- 2. [IP Address](chapters/part-01-foundation/002-ip-address.md)
- 3. [DNS](chapters/part-01-foundation/003-dns.md)
- 4. [Proxy / Reverse Proxy](chapters/part-01-foundation/004-proxy-reverse-proxy.md)
- 5. [Latency](chapters/part-01-foundation/005-latency.md)
- 6. [HTTP/HTTPS](chapters/part-01-foundation/006-http-https.md)

### Part 2: API

- 7. [APIs](chapters/part-02-api/007-apis.md)
- 8. [REST API](chapters/part-02-api/008-rest-api.md)
- 9. [GraphQL](chapters/part-02-api/009-graphql.md)

### Part 3: Data Storage

- 10. [Databases](chapters/part-03-data-storage/010-databases.md)
- 11. [SQL vs NoSQL](chapters/part-03-data-storage/011-sql-vs-nosql.md)
- 12. [Key-Value Store](chapters/part-03-data-storage/012-key-value-store.md)
- 13. [Write-Ahead Log (WAL)](chapters/part-03-data-storage/013-write-ahead-log-wal.md)
- 14. [Time-Series Database](chapters/part-03-data-storage/014-time-series-database.md)
- 15. [Vector Database](chapters/part-03-data-storage/015-vector-database.md)
- 16. [Graph Database](chapters/part-03-data-storage/016-graph-database.md)
- 17. [Document Database](chapters/part-03-data-storage/017-document-database.md)
- 18. [Column-Family Store](chapters/part-03-data-storage/018-column-family-store.md)
- 19. [NewSQL Database](chapters/part-03-data-storage/019-newsql-database.md)

### Part 4: Scaling

- 20. [Vertical Scaling](chapters/part-04-scaling/020-vertical-scaling.md)
- 21. [Horizontal Scaling](chapters/part-04-scaling/021-horizontal-scaling.md)
- 22. [Load Balancers](chapters/part-04-scaling/022-load-balancers.md)
- 23. [Database Indexing](chapters/part-04-scaling/023-database-indexing.md)
- 24. [Replication](chapters/part-04-scaling/024-replication.md)
- 25. [Sharding](chapters/part-04-scaling/025-sharding.md)
- 26. [Vertical Partitioning](chapters/part-04-scaling/026-vertical-partitioning.md)
- 27. [Caching](chapters/part-04-scaling/027-caching.md)
- 28. [Denormalization](chapters/part-04-scaling/028-denormalization.md)
- 29. [CAP Theorem](chapters/part-04-scaling/029-cap-theorem.md)
- 30. [Elasticity](chapters/part-04-scaling/030-elasticity.md)
- 31. [Failover](chapters/part-04-scaling/031-failover.md)

### Part 5: Storage

- 32. [Blob Storage](chapters/part-05-storage/032-blob-storage.md)
- 33. [CDN](chapters/part-05-storage/033-cdn.md)

### Part 6: Real-time

- 34. [WebSockets](chapters/part-06-real-time/034-websockets.md)
- 35. [Webhooks](chapters/part-06-real-time/035-webhooks.md)

### Part 7: Architecture

- 36. [Microservices](chapters/part-07-architecture/036-microservices.md)
- 37. [Message Queues](chapters/part-07-architecture/037-message-queues.md)
- 38. [Multi-tier Architecture](chapters/part-07-architecture/038-multi-tier-architecture.md)
- 39. [Peer-to-Peer Architecture](chapters/part-07-architecture/039-peer-to-peer-architecture.md)
- 40. [Database-per-Service](chapters/part-07-architecture/040-database-per-service.md)
- 41. [Fanout](chapters/part-07-architecture/041-fanout.md)
- 42. [Event-Driven Architecture](chapters/part-07-architecture/042-event-driven-architecture.md)
- 43. [Monolithic Architecture](chapters/part-07-architecture/043-monolithic-architecture.md)
- 44. [Pub/Sub Architecture](chapters/part-07-architecture/044-pub-sub-architecture.md)

### Part 8: Protection

- 45. [Rate Limiting](chapters/part-08-protection/045-rate-limiting.md)
- 46. [API Gateways](chapters/part-08-protection/046-api-gateways.md)
- 47. [Idempotency](chapters/part-08-protection/047-idempotency.md)

### Part 9: Security

- 48. [OAuth & JWT](chapters/part-09-security/048-oauth-and-jwt.md)
- 49. [SSL/TLS Certificates](chapters/part-09-security/049-ssl-tls-certificates.md)
- 50. [CORS](chapters/part-09-security/050-cors.md)
- 51. [API Security](chapters/part-09-security/051-api-security.md)
- 52. [DevSecOps](chapters/part-09-security/052-devsecops.md)
- 53. [Zero Trust Architecture](chapters/part-09-security/053-zero-trust-architecture.md)

### Part 10: Consistency

- 54. [ACID Properties](chapters/part-10-consistency/054-acid-properties.md)
- 55. [BASE Properties](chapters/part-10-consistency/055-base-properties.md)
- 56. [Two-Phase Commit](chapters/part-10-consistency/056-two-phase-commit.md)
- 57. [Saga Pattern](chapters/part-10-consistency/057-saga-pattern.md)

### Part 11: Performance

- 58. [Circuit Breaker](chapters/part-11-performance/058-circuit-breaker.md)
- 59. [Bulkhead Pattern](chapters/part-11-performance/059-bulkhead-pattern.md)
- 60. [Health Checks](chapters/part-11-performance/060-health-checks.md)
- 61. [Observability](chapters/part-11-performance/061-observability.md)
- 62. [Telemetry](chapters/part-11-performance/062-telemetry.md)
- 63. [Concurrency & Parallelism](chapters/part-11-performance/063-concurrency-and-parallelism.md)
- 64. [Back Pressure](chapters/part-11-performance/064-back-pressure.md)

### Part 12: Caching

- 65. [Cache Patterns](chapters/part-12-caching/065-cache-patterns.md)
- 66. [Distributed Caching](chapters/part-12-caching/066-distributed-caching.md)
- 67. [Cache Invalidation](chapters/part-12-caching/067-cache-invalidation.md)
- 68. [Cache Eviction Policies](chapters/part-12-caching/068-cache-eviction-policies.md)
- 69. [Time-To-Live (TTL)](chapters/part-12-caching/069-time-to-live-ttl.md)

### Part 13: Data Processing

- 70. [Event Sourcing](chapters/part-13-data-processing/070-event-sourcing.md)
- 71. [CQRS](chapters/part-13-data-processing/071-cqrs.md)
- 72. [Data Lakes vs Warehouses](chapters/part-13-data-processing/072-data-lakes-vs-warehouses.md)
- 73. [Stream Processing](chapters/part-13-data-processing/073-stream-processing.md)
- 74. [Batch Processing](chapters/part-13-data-processing/074-batch-processing.md)

### Part 14: Distributed

- 75. [Consensus Algorithms](chapters/part-14-distributed/075-consensus-algorithms.md)
- 76. [Leader Election](chapters/part-14-distributed/076-leader-election.md)
- 77. [Distributed Locks](chapters/part-14-distributed/077-distributed-locks.md)
- 78. [Vector Clocks](chapters/part-14-distributed/078-vector-clocks.md)
- 79. [Gossip Protocol](chapters/part-14-distributed/079-gossip-protocol.md)
- 80. [Decentralized Systems](chapters/part-14-distributed/080-decentralized-systems.md)
- 81. [Parallel vs Distributed Computing](chapters/part-14-distributed/081-parallel-vs-distributed-computing.md)
- 82. [ZooKeeper](chapters/part-14-distributed/082-zookeeper.md)
- 83. [Heartbeat](chapters/part-14-distributed/083-heartbeat.md)
- 84. [Consistent Hashing](chapters/part-14-distributed/084-consistent-hashing.md)

### Part 15: Infrastructure

- 85. [Container Orchestration](chapters/part-15-infrastructure/085-container-orchestration.md)
- 86. [Service Mesh](chapters/part-15-infrastructure/086-service-mesh.md)
- 87. [Blue-Green Deployment](chapters/part-15-infrastructure/087-blue-green-deployment.md)
- 88. [Canary Deployment](chapters/part-15-infrastructure/088-canary-deployment.md)
- 89. [Infrastructure as Code](chapters/part-15-infrastructure/089-infrastructure-as-code.md)
- 90. [Infrastructure as a Service (IaaS)](chapters/part-15-infrastructure/090-infrastructure-as-a-service-iaas.md)
- 91. [Cloud Bursting](chapters/part-15-infrastructure/091-cloud-bursting.md)
- 92. [Kubernetes](chapters/part-15-infrastructure/092-kubernetes.md)
- 93. [Docker](chapters/part-15-infrastructure/093-docker.md)
- 94. [Containers as a Service (CaaS)](chapters/part-15-infrastructure/094-containers-as-a-service-caas.md)
- 95. [Self-Healing Systems](chapters/part-15-infrastructure/095-self-healing-systems.md)
- 96. [Serverless Architecture](chapters/part-15-infrastructure/096-serverless-architecture.md)
- 97. [Hypervisor & Virtualization](chapters/part-15-infrastructure/097-hypervisor-and-virtualization.md)
- 98. [Private Cloud](chapters/part-15-infrastructure/098-private-cloud.md)
- 99. [Public Cloud](chapters/part-15-infrastructure/099-public-cloud.md)
- 100. [Hybrid Cloud](chapters/part-15-infrastructure/100-hybrid-cloud.md)

## Repository layout

```
README.md                  this page, with the full contents
assets/cover.png           book cover
assets/diagrams/           one SVG per chapter
chapters/part-NN-<name>/   one folder per part, with an index and its chapters
```

## License

© 2026 Arunkumar Prabhakaran. This book is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, as long as you give appropriate credit, link to the license and indicate any changes. See [LICENSE](LICENSE) for the full text.

## About the author

**Arunkumar Prabhakaran** wrote this book. It is a free eBook, shared for knowledge-sharing purposes.
