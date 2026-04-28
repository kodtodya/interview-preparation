# AWS Interview Questions — Storage & Databases

---

## S3 (Simple Storage Service)

### 1. What is S3 and what are its storage classes?

**Answer:**
S3 is AWS's **object storage service** — infinitely scalable, highly durable (11 9s), globally available. Objects are stored in buckets by region.

| Storage Class | Durability | Availability | Min Storage | Use Case |
|--------------|------------|-------------|-------------|----------|
| **Standard** | 11 9s | 99.99% | None | Frequently accessed data |
| **Standard-IA** | 11 9s | 99.9% | 30 days | Infrequent access (backups) |
| **One Zone-IA** | 11 9s\* | 99.5% | 30 days | Non-critical infrequent data |
| **Glacier Instant** | 11 9s | 99.9% | 90 days | Archived data, ms retrieval |
| **Glacier Flexible** | 11 9s | 99.99% | 90 days | Archives, 1–12 hr retrieval |
| **Glacier Deep Archive** | 11 9s | 99.99% | 180 days | Long-term archive, 12+ hr retrieval |
| **Intelligent-Tiering** | 11 9s | 99.9% | None | Unknown/changing access patterns |

\*One Zone only — data loss if AZ fails.

---

### 2. How does S3 versioning work?

**Answer:**
When versioning is enabled on a bucket, every upload creates a new **version** of the object. Previous versions are preserved.

- **Delete marker** — deleting a versioned object adds a delete marker; underlying versions remain
- **Permanent delete** — specify version ID to permanently remove a specific version
- **MFA Delete** — require MFA to permanently delete or change versioning state
- Once enabled, versioning can be suspended but not disabled

---

### 3. What is S3 Lifecycle Policy?

**Answer:**
Lifecycle rules automatically transition or expire objects based on age or other criteria:

```
Day 0:  Standard        (hot data)
Day 30: Standard-IA     (less frequent)
Day 90: Glacier Instant (archive)
Day 365: Delete         (expire)
```

Rules can target: specific prefix, tags, object size, or all objects. Used to optimize storage costs automatically.

---

### 4. How do you secure S3 buckets?

**Answer:**

| Mechanism | Description |
|-----------|-------------|
| **Block Public Access** | Account/bucket level setting — should be ON by default |
| **Bucket Policy** | JSON-based resource policy — who can do what to this bucket |
| **IAM Policy** | User/role-based access control |
| **ACLs** | Legacy object-level access (avoid — use bucket policy instead) |
| **Server-Side Encryption** | SSE-S3 (AWS managed), SSE-KMS, SSE-C (customer key) |
| **Presigned URLs** | Temporary access without AWS credentials |
| **VPC Endpoint** | Access S3 privately without internet |

---

### 5. What is S3 Transfer Acceleration?

**Answer:**
Transfer Acceleration uses CloudFront's **edge network** to speed up uploads to S3 from distant locations. Data is routed through the nearest edge location and transferred to S3 over AWS's optimized backbone network.

Enabled per bucket. Best for users uploading from across the globe to a centralized bucket.

---

### 6. What is S3 Cross-Region Replication (CRR)?

**Answer:**
CRR asynchronously replicates objects from a source bucket to a destination bucket in a **different region**.

**Use cases:** Compliance data residency, disaster recovery, reduced latency for users in another region.

**Requirements:** Versioning must be enabled on both source and destination buckets.

**Same-Region Replication (SRR):** Replicates within the same region — for log aggregation, live replication between prod and test accounts.

---

### 7. What is S3 Event Notification?

**Answer:**
S3 can trigger events when objects are created, deleted, or restored. Supported destinations:

```
S3 Event → SNS → multiple subscribers
S3 Event → SQS → queue-based processing
S3 Event → Lambda → direct serverless processing
S3 Event → EventBridge → advanced routing and filtering
```

Example: Image upload to S3 → Lambda triggered → generate thumbnail → save back to S3.

---

### 8. What is a presigned URL?

**Answer:**
A presigned URL grants **temporary access** to a private S3 object without exposing credentials. Generated server-side and shared with the client.

```java
// Java SDK
S3Presigner presigner = S3Presigner.create();
GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
    .signatureDuration(Duration.ofMinutes(10))
    .getObjectRequest(r -> r.bucket("my-bucket").key("report.pdf"))
    .build();
PresignedGetObjectRequest url = presigner.presignGetObject(presignRequest);
```

The URL expires after the specified duration. Useful for temporary download links.

---

## EBS (Elastic Block Store)

### 9. What is EBS and what are the volume types?

**Answer:**
EBS provides **persistent block storage** for EC2 instances — think of it as a network-attached hard drive.

| Volume Type | Max IOPS | Max Throughput | Use Case |
|-------------|---------|----------------|----------|
| **gp3** (SSD) | 16,000 | 1,000 MiB/s | General purpose (recommended default) |
| **gp2** (SSD) | 16,000 | 250 MiB/s | Older general purpose |
| **io2 Block Express** | 256,000 | 4,000 MiB/s | High-performance DBs (SAP HANA) |
| **io1** | 64,000 | 1,000 MiB/s | I/O intensive apps |
| **st1** (HDD) | 500 | 500 MiB/s | Throughput-focused (log processing) |
| **sc1** (HDD) | 250 | 250 MiB/s | Cold infrequent access |

---

### 10. What is the difference between EBS, EFS, and S3?

**Answer:**

| | EBS | EFS | S3 |
|--|-----|-----|-----|
| Type | Block storage | File storage (NFS) | Object storage |
| Access | Single EC2 (or Multi-Attach for io1/io2) | Multiple EC2s simultaneously | API (HTTP), any client |
| Protocol | Block device | NFSv4 | REST API |
| Scalability | Fixed size (up to 64TiB) | Elastic (no size limit) | Unlimited |
| Durability | Single AZ (by default) | Multi-AZ | Multi-AZ (11 9s) |
| OS integration | Mounted as disk | Mounted as filesystem | SDK / CLI only |
| Use case | Root volumes, DBs | Shared content, home dirs | Backups, media, archives |

---

## RDS (Relational Database Service)

### 11. What is Amazon RDS?

**Answer:**
RDS is a **managed relational database service** supporting: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora. AWS handles: provisioning, patching, backups, Multi-AZ failover.

**What you give up:** OS-level access, custom extensions not available in managed mode.

---

### 12. What is RDS Multi-AZ vs Read Replicas?

**Answer:**

| | Multi-AZ | Read Replicas |
|--|---------|--------------|
| Purpose | **High Availability** (failover) | **Read Scalability** (performance) |
| Sync | Synchronous replication | Asynchronous replication |
| Standby accessible | No — only promoted on failover | Yes — read traffic |
| Failover time | 1–2 min (DNS flip) | Manual promotion required |
| Cross-region | Not typically | ✅ Yes |
| Use case | Production durability | Read-heavy workloads, reporting |

---

### 13. What is Amazon Aurora?

**Answer:**
Aurora is AWS's **cloud-native relational DB** compatible with MySQL and PostgreSQL. It is 5x faster than MySQL and 3x faster than PostgreSQL.

**Architecture:**
- **Shared storage volume** — 6 copies of data across 3 AZs; auto-heals
- **Cluster** — 1 writer + up to 15 read replicas
- **Global Database** — cross-region replication with <1 second lag
- **Aurora Serverless** — auto-scales capacity to zero when not in use

---

### 14. What are RDS backup options?

**Answer:**

| Backup Type | Retention | Point-in-Time | Cost |
|-------------|-----------|---------------|------|
| **Automated backup** | 1–35 days (default 7) | ✅ Yes (5-min granularity) | Included |
| **Manual snapshot** | Indefinite (until deleted) | ❌ No | Per GB |
| **Snapshot copy** | Per region | ❌ No | Per GB |

Automated backups are stored in S3. PITR (Point-in-Time Recovery) restores to any second within retention period.

---

## DynamoDB

### 15. What is Amazon DynamoDB?

**Answer:**
DynamoDB is a **fully managed NoSQL key-value and document database** designed for single-digit millisecond performance at any scale.

**Key features:**
- Serverless — no cluster to manage
- Auto-scaling or on-demand capacity modes
- Single-digit ms latency at any scale
- Multi-region active-active with Global Tables
- DAX in-memory cache for microsecond latency

---

### 16. What is the DynamoDB data model?

**Answer:**

| Concept | Description |
|---------|-------------|
| **Table** | Collection of items (like a SQL table) |
| **Item** | Single record (like a SQL row), up to 400KB |
| **Attribute** | Key-value pair within an item (schema-less per item) |
| **Partition Key** | Primary key — determines physical partition |
| **Sort Key** | Optional second key — allows range queries within a partition |
| **LSI** | Local Secondary Index — same partition key, different sort key |
| **GSI** | Global Secondary Index — different partition and sort keys |

---

### 17. What is the difference between DynamoDB On-Demand and Provisioned capacity?

**Answer:**

| | On-Demand | Provisioned |
|--|----------|------------|
| Capacity planning | None — auto-scales instantly | You specify RCU and WCU |
| Cost | Higher per request | Lower per unit (predictable traffic) |
| Scaling | Immediate | Minutes to scale up |
| Best for | Unpredictable spikes, new apps | Steady predictable traffic |
| Auto-scaling available | N/A | ✅ via Application Auto Scaling |

---

### 18. What is DynamoDB Streams?

**Answer:**
DynamoDB Streams captures **item-level changes** in a table as an ordered sequence of events. Each event contains: the old item, new item, or both (configurable).

**Use cases:**
- Trigger Lambda on data changes
- Replicate changes to another region (Global Tables)
- Maintain audit logs
- Invalidate caches on update

---

## ElastiCache

### 19. What is ElastiCache and what are the engine options?

**Answer:**
ElastiCache is a managed **in-memory caching service**. Two engines:

| | Redis | Memcached |
|--|-------|---------|
| Data structures | Rich (strings, hashes, lists, sets, sorted sets, bitmaps) | Simple key-value strings |
| Persistence | ✅ RDB + AOF | ❌ No |
| Replication/HA | ✅ Cluster mode, replicas | ❌ No |
| Pub/Sub | ✅ | ❌ |
| Transactions | ✅ | ❌ |
| Multi-threading | ❌ (single thread) | ✅ |
| Use case | Sessions, leaderboards, queues, pub/sub, caching | Simple caching, horizontal scaling |

---

### 20. What are common caching patterns with ElastiCache?

**Answer:**

| Pattern | Description | Pros/Cons |
|---------|-------------|-----------|
| **Cache-Aside (Lazy Loading)** | App checks cache first; on miss, load from DB and populate cache | Most common; stale data risk |
| **Write-Through** | Write to cache and DB simultaneously | No stale data; more writes |
| **Write-Behind (Write-Back)** | Write to cache immediately; async write to DB | Fast writes; risk of data loss |
| **Read-Through** | Cache handles DB reads transparently | Simpler app code; cold start latency |

---

## Redshift

### 21. What is Amazon Redshift?

**Answer:**
Redshift is a **cloud data warehouse** optimized for OLAP (Online Analytical Processing) queries on large datasets using **columnar storage** and **massively parallel processing (MPP)**.

| Feature | Description |
|---------|-------------|
| **Columnar storage** | Stores data by column — efficient for aggregations |
| **Compression** | Each column compressed separately — 10x storage reduction |
| **MPP** | Queries distributed across multiple nodes |
| **Redshift Spectrum** | Query S3 data directly without loading |
| **RA3 nodes** | Separate compute and storage — scale independently |
| **Serverless** | No cluster management, auto-scales |

---

### 22. What is the difference between RDS and Redshift?

**Answer:**

| | RDS | Redshift |
|--|-----|---------|
| Type | OLTP (transactions) | OLAP (analytics) |
| Row vs Columnar | Row-based | Columnar |
| Record count | Millions | Billions+ |
| Query type | Short, targeted queries | Long, aggregation queries |
| Indexing | B-Tree indexes | Sort keys, dist keys |
| Use case | Application DB | Data warehouse, BI |

---
