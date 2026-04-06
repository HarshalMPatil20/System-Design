
🧱 [[1. FOUNDATIONS (CORE CS BASE).md|1. FOUNDATIONS (CORE CS BASE)]]
================================

### 🔹 Programming & DSA

*   Arrays, Trees, Graphs, Hashing
*   Time & Space Complexity

### 🔹 Operating Systems

*   Processes vs Threads
*   Concurrency & Parallelism
*   Locks & Deadlocks

### 🔹 Networking

*   TCP Vs  UDP
*   HTTP / HTTPS
*   DNS
*   TLS/SSL
*   WebSockets / gRPC


* * *

🌐 [[2. SYSTEM DESIGN FUNDAMENTALS.md|2. SYSTEM DESIGN FUNDAMENTALS]]
================================

### 🔹 Core Principles

*   [[Scalability (Horizontal vs Vertical)|Scalability (Horizontal vs Vertical)]]
*   Availability
*   Reliability
*   Fault Tolerance
*   Latency vs Throughput

### 🔹 Theoretical Models

*   CAP Theorem
*   PACELC
*   Consistency Models:
    *   Strong
    *   Eventual
    *   Causal

### 🔹 Practical Thinking

*   **Back-of-the-envelope estimation** 🔥
*   Capacity planning
*   SLA / SLO / SLI
*   Cost vs performance trade-offs

* * *

🗄️ 3. DATA MANAGEMENT LAYER
============================

### 🔹 Databases

*   SQL (ACID, Indexing, Joins)
*   NoSQL:
    *   Key-Value (Redis)
    *   Document (MongoDB)
    *   Column (Cassandra)
    *   Graph DB

### 🔹 Advanced Concepts

*   Sharding
*   Replication
*   Partitioning
*   Multi-region DB

### 🔹 Data Handling

*   Data lifecycle (TTL, archival)
*   Hot vs Cold storage
*   Schema migration
*   Data versioning

* * *

⚡ 4. CACHING & PERFORMANCE
==========================

### 🔹 Caching Patterns

*   Cache-aside
*   Write-through
*   Write-back
*   Refresh-ahead

### 🔹 Advanced Topics

*   Distributed caching
*   Cache warming
*   Consistent hashing 🔥

### 🔹 Problems

*   Cache invalidation
*   Cache stampede
*   Hot keys

* * *

📦 5. MESSAGING SYSTEMS
=======================

### 🔹 Tools

*   Kafka
*   RabbitMQ
*   Pub/Sub systems

### 🔹 Concepts

*   Producers / Consumers
*   Topics / Partitions
*   Offsets

### 🔹 Advanced

*   Partition strategies
*   Ordering guarantees
*   Backpressure
*   Consumer groups
*   Poison messages

* * *

🔥 6. EVENT-DRIVEN ARCHITECTURE
===============================

### 🔹 Core Concepts

*   Event streams
*   Event sourcing basics
*   Event schema evolution

### 🔹 Patterns

*   **Transactional Outbox** 🔥
*   **Inbox Pattern**
*   **Dead Letter Queue (DLQ)**
*   **Event Replay**
*   **Event Versioning**

### 🔹 Advanced

*   Schema registry
*   Avro / Protobuf
*   Exactly-once semantics (practical limits)

* * *

🔄 7. DISTRIBUTED CONSISTENCY & TRANSACTIONS
============================================

### 🔹 Problems

*   Dual writes
*   Partial failure

### 🔹 Patterns

*   **Saga Pattern (Orchestration / Choreography)** 🔥
*   **Two-Phase Commit (2PC)**
*   **Three-Phase Commit**
*   **Transactional Outbox**
*   **Idempotency**
*   **Compensating Transactions**

### 🔹 Advanced

*   Quorum reads/writes (N, R, W) 🔥
*   Read-your-writes
*   Vector clocks
*   CRDTs

* * *

🧩 8. LOW LEVEL DESIGN (LLD)
============================

### 🔹 OOP

*   SOLID Principles

### 🔹 Design Patterns

*   Creational: Singleton, Factory, Builder
*   Structural: Adapter, Decorator, Proxy
*   Behavioral: Observer, Strategy, Command

### 🔹 Concurrency Patterns

*   Thread pools
*   Producer-consumer
*   Futures / async

### 🔹 Practice Systems

*   Parking Lot
*   Elevator
*   Splitwise
*   BookMyShow

* * *

🏗️ 9. HIGH LEVEL DESIGN (HLD)
==============================

### 🔹 Process

1.  Requirements
2.  Estimation
3.  Components
4.  API Design
5.  DB Design
6.  Scaling
7.  Bottlenecks

### 🔹 Key Skill

*   **Trade-off analysis** 🔥

* * *

⚙️ 10. ARCHITECTURE STYLES
==========================

### 🔹 Types

*   Monolith
*   Microservices
*   SOA
*   Serverless

### 🔹 Patterns

*   API Gateway
*   Service Discovery
*   Sidecar Pattern
*   Backend-for-Frontend (BFF)
*   Strangler Pattern

### 🔹 Advanced

*   Clean Architecture
*   Hexagonal Architecture
*   Layered Architecture
*   Event-driven microservices

* * *

🔐 11. RELIABILITY & RESILIENCE
===============================

### 🔹 Patterns

*   Retry
*   Circuit Breaker 🔥
*   Bulkhead
*   Timeout
*   Fallback

### 🔹 Advanced

*   Graceful degradation
*   Chaos engineering 🔥
*   Self-healing systems
*   Health checks

* * *

📊 12. API & TRAFFIC MANAGEMENT
===============================

### 🔹 Traffic Control

*   Rate limiting:
    *   Token bucket
    *   Leaky bucket
*   Throttling
*   Load shedding

### 🔹 API Design

*   Pagination (offset vs cursor)
*   Idempotent APIs
*   API versioning
*   Request deduplication

* * *

🧠 13. DISTRIBUTED SYSTEM INTERNALS
===================================

### 🔹 Core

*   Consensus (Raft, Paxos)
*   Leader election
*   Distributed locks

### 🔹 Advanced

*   Gossip protocols
*   Anti-entropy
*   Hinted handoff 🔥

### 🔹 Problems

*   Split brain
*   Clock skew
*   Network partitions

* * *

🗄️ 14. ADVANCED DATA PATTERNS
==============================

### 🔹 Patterns

*   **CQRS** 🔥
*   **Event Sourcing**
*   Materialized views
*   Polyglot persistence
*   Database per service

### 🔹 Advanced

*   Secondary indexes
*   Denormalization
*   Read replicas
*   Time-series DB

* * *

📡 15. OBSERVABILITY & DEVOPS
=============================

### 🔹 Logging

*   ELK stack

### 🔹 Monitoring

*   Prometheus
*   Grafana

### 🔹 Tracing

*   OpenTelemetry 🔥
*   Jaeger
*   Correlation IDs

### 🔹 DevOps

*   CI/CD
*   Docker
*   Kubernetes

* * *

🔐 16. SECURITY
===============

### 🔹 Concepts

*   Authentication (JWT, OAuth)
*   Authorization
*   Encryption

### 🔹 Advanced

*   Zero trust architecture
*   Secrets management
*   PII protection
*   Abuse prevention (rate limiting)

* * *

📦 17. STORAGE SYSTEMS
======================

### 🔹 Types

*   File storage
*   Object storage (S3)
*   Block storage

### 🔹 Advanced

*   Distributed file systems (GFS, HDFS)
*   Erasure coding
*   Replication strategies

* * *

📈 18. REAL-WORLD SYSTEM FEATURES
=================================

### 🔹 Must Know

*   Feed systems (fan-out vs fan-in) 🔥
*   Search systems (ElasticSearch basics)
*   Recommendation systems
*   Geo-spatial indexing

* * *

🧪 19. DATA PIPELINES & STREAM PROCESSING
=========================================

### 🔹 Concepts

*   Batch vs Stream processing
*   ETL / ELT

### 🔹 Advanced

*   Windowing (tumbling, sliding)
*   Lambda architecture
*   Kappa architecture

* * *

🌍 20. GLOBAL SYSTEM DESIGN
===========================

### 🔹 Concepts

*   Multi-region deployment
*   Geo-replication
*   Latency-based routing
*   Data sovereignty

* * *

💰 21. COST & SCALING STRATEGY
==============================

### 🔹 Concepts

*   Cost optimization
*   Autoscaling
*   Spot vs reserved instances
*   Storage vs compute trade-offs

* * *

🧠 22. META THINKING (MOST IMPORTANT)
=====================================

Whenever you design ANY system:

Ask:

1.  What can fail?
2.  What happens at scale?
3.  Where is bottleneck?
4.  What trade-offs exist?
5.  How to recover?

* * *

🧭 FINAL MASTER STRUCTURE
=========================

```css
System Design
├── Foundations
├── Fundamentals (CAP, SLA, Estimation)
├── Data Layer
├── Caching
├── Messaging → Event Systems
├── Distributed Systems
│   ├── Consistency (Saga, Outbox, CRDTs)
│   ├── Reliability (Retry, Circuit Breaker)
│   └── Internals (Consensus, Gossip)
│
├── LLD (Design Patterns)
├── HLD (Architecture Design)
│
├── Architecture Styles
├── API & Traffic Layer
├── Observability
├── Security
├── Storage
├── Data Pipelines
├── Global Systems
└── Cost Optimization
```

* * *
