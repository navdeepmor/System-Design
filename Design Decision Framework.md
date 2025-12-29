# **Universal System Design Decision Framework**

Here's a practical framework you can adapt to any system design interview or real-world project. It's structured as a decision tree with clear thresholds.

## **A. START WITH THE 5 CORE QUESTIONS**

Always answer these first:
1. **What's the read/write ratio?** (Helps determine caching strategy)
2. **What's the data access pattern?** (Hot/cold data, sequential/random access)
3. **What are the consistency requirements?** (Strong/eventual)
4. **What's the availability target?** (9s: 99%, 99.9%, 99.99%)
5. **What's the acceptable latency?** (p50, p95, p99)

---

## **B. THE DECISION FLOWCHART**

```
START: Analyze Requirements
    │
    ├── [Scale < 1K QPS, < 10GB data] → Keep it simple
    │       → Single server, monolith, SQLite/Postgres
    │
    ├── [Scale < 10K QPS, < 100GB data] → Add robustness
    │       → Load balancer, Read replicas, Redis cache
    │
    ├── [Scale < 100K QPS, < 1TB data] → Prepare for growth
    │       → Microservices, CDN, Message queue
    │
    └── [Scale > 100K QPS OR > 1TB data] → Full distributed
            → Everything below this line
```

---

## **C. SPECIFIC THRESHOLD MATRIX**

### **1. Data Storage Decisions**

```
Is data structured with relationships?
├── Yes → Use RDBMS (PostgreSQL, MySQL)
│   ├── [< 1TB data AND < 10K QPS] → Single instance
│   ├── [1-10TB OR 10K-50K reads] → Primary + Read replicas
│   ├── [> 10TB OR > 10K writes] → MUST SHARD
│   └── [Analytics queries slow] → Add read replica for analytics
│
├── No, key-value access needed → Consider NoSQL
│   ├── [Low latency, < 1TB] → Redis/Memcached (caching)
│   ├── [High writes, > 10K writes/sec] → Cassandra
│   ├── [JSON documents] → MongoDB/DynamoDB
│   └── [Time-series data] → InfluxDB/TimescaleDB
│
└── Is data write-once, read-rarely?
    ├── Yes → Object storage (S3)
    └── Maybe → Consider cost: Hot data in DB, cold in S3
```

### **2. Caching Strategy Decisions**

```
Cache Needed? (Answer yes if any):
├── Read QPS > 10,000
├── Database latency > 50ms
├── 80/20 rule applies (20% data gets 80% traffic)
└── Cost optimization needed

Cache Strategy:
├── [Global users] → CDN (CloudFront, Akamai)
├── [Shared cache across instances] → Redis Cluster
├── [Per-instance cache] → In-memory (Guava, Caffeine)
└── [Database query cache] → Database-level caching

When to invalidate?
├── Data changes rarely → TTL-based (1 hour+)
├── Data changes often → Write-through cache
└── Eventual consistency OK → Write-behind cache
```

### **3. Compute Layer Decisions**

```
Application Architecture:
├── [Team < 10 engineers, QPS < 5K] → Monolith
├── [Different scaling needs] → Microservices
└── [Need rapid scaling] → Serverless (Lambda)

Scaling Approach:
├── [Predictable traffic] → Auto-scaling with schedule
├── [Unpredictable spikes] → Reactive auto-scaling
└── [Global traffic] → Multi-region deployment

Stateless vs Stateful:
├── [Can store state externally] → Stateless (12-factor app)
└── [Performance critical] → Stateful with sticky sessions
```

### **4. Message Queue Decisions**

```
Need Async Processing? (Answer yes if any):
├── Operations > 100ms latency acceptable
├── Need to handle traffic spikes
├── Services need decoupling
└── Need guaranteed delivery

Message Queue Choice:
├── [< 10K messages/sec] → RabbitMQ
├── [10K-100K messages/sec] → Kafka
├── [Cloud-native, simple] → SQS/SNS
└── [Ordering critical] → Kafka or FIFO queues
```

### **5. Search Decisions**

```
Search Requirements:
├── [Simple filtering, < 1M records] → Database indexes
├── [Full-text search] → Elasticsearch
├── [Fuzzy search, autocomplete] → Elasticsearch
└── [Real-time analytics] → Elasticsearch + Kibana

Scale thresholds for Elasticsearch:
├── [< 10GB data] → Single node
├── [10GB-1TB] → 3-5 node cluster
└── [> 1TB] → Multiple clusters with routing
```

---

## **D. THE "WHEN TO WORRY" CHECKLIST**

**Worry when ANY of these thresholds are crossed:**

| Component | Yellow Flag (Monitor) | Red Flag (Act Now) | Immediate Action |
|-----------|----------------------|-------------------|------------------|
| **Database CPU** | > 60% sustained | > 80% sustained | Add read replica, optimize queries |
| **Database Disk** | > 70% used | > 85% used | Archive old data, increase storage |
| **Cache Hit Ratio** | < 90% | < 80% | Increase cache size, optimize keys |
| **API Latency** | p95 > 200ms | p95 > 500ms | Add caching, optimize code |
| **Error Rate** | > 1% | > 5% | Add circuit breakers, retries |
| **Queue Depth** | > 1000 messages | > 10,000 messages | Scale consumers, check bottlenecks |

---

## **E. COST-BASED DECISION MAKER**

```
Monthly Cost Estimate:
├── < $1,000 → Optimize for development speed
├── $1,000-$10,000 → Balance cost and performance
├── $10,000-$100,000 → Serious cost optimization
└── > $100,000 → Dedicated cost engineering team

Cost Reduction Levers (in order):
1. Right-size instances (CPU/memory usage > 70%?)
2. Use reserved instances (predictable workload?)
3. Move cold data to cheaper storage (S3 Glacier)
4. Implement caching (reduce compute/database load)
5. Consider different database (managed vs self-hosted)
```

---

## **F. OPERATIONAL COMPLEXITY ASSESSMENT**

```
Team Size vs System Complexity:
┌─────────────────┬─────────────────────────────────────┐
│ Team Size       │ Recommended Architecture            │
├─────────────────┼─────────────────────────────────────┤
│ 1-5 engineers   │ Monolith + Managed Services        │
│ 5-10 engineers  │ Modular monolith + Some services   │
│ 10-20 engineers │ Microservices + Platform team      │
│ 20+ engineers   │ Full microservices + SRE team      │
└─────────────────┴─────────────────────────────────────┘

Operations Checklist (Answer "no" to any = simplify):
├── Can one engineer understand the entire system?
├── Can we deploy without coordinated downtime?
├── Can we monitor all components centrally?
├── Can we trace requests end-to-end?
└── Do we have runbooks for common failures?
```

---

## **G. FAILURE DOMAIN ANALYSIS**

```
Risk Assessment Matrix:
┌──────────────┬─────────────────┬─────────────────────┐
│ Impact/Prob  │ High Probability│ Low Probability     │
├──────────────┼─────────────────┼─────────────────────┤
│ High Impact  │ **MITIGATE NOW**│ Have contingency    │
│              │ (e.g., DB fail) │ (e.g., region down) │
├──────────────┼─────────────────┼─────────────────────┤
│ Low Impact   │ Monitor closely │ Accept risk         │
│              │ (e.g., cache)   │ (e.g., non-critical)│
└──────────────┴─────────────────┴─────────────────────┘

Single Points of Failure (Eliminate if):
├── Failure causes > 50% user impact
├── Mean Time To Recovery (MTTR) > 1 hour
└── No automated failover exists
```

---

## **H. PRACTICAL APPLICATION TEMPLATE**

For any system design question, use this worksheet:

```markdown
## System Design Worksheet

### 1. Scale Estimation
- DAU: ________
- Read QPS: ________ (Peak: ________)
- Write QPS: ________ (Peak: ________)
- Data growth: ________ GB/month
- Retention period: ________

### 2. Critical Requirements
- Availability: ________% (________ minutes downtime/year)
- Latency: p95 < ________ms, p99 < ________ms
- Consistency: [ ] Strong [ ] Eventual [ ] Causal
- Durability: ________% (________ data loss acceptable)

### 3. Architecture Decisions (Use thresholds above)
- Storage: _________________________________
- Caching: _________________________________
- Compute: _________________________________
- Messaging: _________________________________
- Search: _________________________________

### 4. Risk Assessment
- Single points of failure: ________________________
- Scaling bottlenecks: ____________________________
- Cost drivers: ___________________________________
- Operational complexity: [ ] Low [ ] Medium [ ] High
```

---

## **I. QUICK REFERENCE CARD**

| If you have... | Then use... |
|----------------|-------------|
| < 10K QPS, simple queries | Single RDBMS |
| > 10K reads, < 1K writes | RDBMS + read replicas |
| > 10K writes, horizontal scale | Sharded NoSQL |
| Hot data subset (80/20) | Caching layer |
| Global users, static content | CDN |
| Async processing, decoupling | Message queue |
| Complex search queries | Search index |
| Real-time analytics | Stream processing |
| Infrequent access to large data | Object storage |
| Need zero downtime | Multi-region active-active |

---

## **J. REMEMBER THESE HEURISTICS**

1. **The Rule of 3s:** If you need to scale something 3x, optimize. If you need to scale 10x, redesign.
2. **The 80/20 Principle:** 80% of traffic comes from 20% of data. Cache accordingly.
3. **The Fallacy of Linear Scaling:** Systems degrade non-linearly. Plan for 2x headroom.
4. **Conway's Law:** Your system architecture will mirror your organizational structure.
5. **Gall's Law:** A complex system that works evolved from a simple system that worked.

This framework gives you clear decision points with justification. The key is to **state your assumptions, reference these thresholds, and explain your reasoning** in interviews.

Would you like me to apply this framework to a specific system design problem to demonstrate its use?