# AWS Interview Questions — Networking, Security & Messaging

---

## VPC (Virtual Private Cloud)

### 1. What is a VPC?

**Answer:**
A VPC is a **logically isolated private network** within AWS. You control IP ranges, subnets, routing, and gateways.

**Key components:**

| Component | Description |
|-----------|-------------|
| **CIDR block** | IP range for the VPC (e.g., 10.0.0.0/16) |
| **Subnet** | Sub-range of VPC IP space in one AZ (public or private) |
| **Route Table** | Rules that determine where traffic is directed |
| **Internet Gateway (IGW)** | Allows public subnet traffic to/from internet |
| **NAT Gateway** | Allows private subnet instances to initiate outbound internet traffic |
| **Security Group** | Stateful instance-level firewall |
| **NACL** | Stateless subnet-level firewall |
| **VPC Peering** | Private connection between two VPCs |
| **VPN Gateway** | IPsec VPN to on-premises |
| **Direct Connect** | Dedicated private network link to AWS |

---

### 2. What is the difference between Security Groups and NACLs?

**Answer:**

| | Security Group | NACL |
|--|---------------|------|
| Level | Instance (ENI) | Subnet |
| State | **Stateful** — return traffic auto-allowed | **Stateless** — must allow return traffic explicitly |
| Rules | Allow rules only | Allow and deny rules |
| Rule evaluation | All rules evaluated | Rules evaluated in order (lowest number first) |
| Default | All outbound allowed, no inbound | All traffic allowed |
| Use case | Primary security layer | Additional subnet-level restriction |

**Tip:** Security Groups are the primary defense. Use NACLs for subnet-level IP blocking (e.g., block a known malicious IP range).

---

### 3. What is the difference between a Public and Private subnet?

**Answer:**

| | Public Subnet | Private Subnet |
|--|--------------|---------------|
| Route table | Has route to Internet Gateway (0.0.0.0/0 → IGW) | No direct route to internet |
| Internet access | Direct (bi-directional) | Outbound only via NAT Gateway |
| Instance public IP | Assigned (or Elastic IP) | No public IP |
| Typical services | ALB, Bastion host, NAT Gateway | App servers, RDS, Lambda in VPC |

---

### 4. What is a NAT Gateway?

**Answer:**
NAT (Network Address Translation) Gateway lets instances in **private subnets** initiate outbound internet connections (e.g., to download updates) without being directly reachable from the internet.

- Managed by AWS — no patching needed
- Placed in a **public subnet**
- Charged per hour + data processed
- Not highly available automatically — deploy one per AZ

**NAT Gateway vs NAT Instance:** Use NAT Gateway — NAT Instance is a self-managed EC2 (legacy approach, single point of failure).

---

### 5. What is VPC Peering?

**Answer:**
VPC Peering creates a **direct private connection** between two VPCs (same or different accounts/regions). Traffic stays within AWS backbone.

**Limitations:**
- **No transitive routing** — if A↔B and B↔C, A cannot reach C through B
- No overlapping CIDR blocks allowed

**Better alternative at scale:** AWS Transit Gateway (hub-and-spoke model, supports transitive routing).

---

### 6. What is AWS Transit Gateway?

**Answer:**
Transit Gateway acts as a **central cloud router** connecting multiple VPCs and on-premises networks. Unlike VPC peering (mesh), Transit Gateway uses a hub-and-spoke model eliminating N×(N-1)/2 complexity.

- Supports thousands of VPC attachments
- Transitive routing — VPCs can communicate through the TGW
- Works with VPN and Direct Connect
- Supports multicast

---

## IAM (Identity & Access Management)

### 7. What are the core IAM components?

**Answer:**

| Component | Description |
|-----------|-------------|
| **User** | Permanent human identity with credentials |
| **Group** | Collection of users sharing permissions |
| **Role** | Temporary identity assumed by services, users, or accounts |
| **Policy** | JSON document defining permissions (Allow/Deny actions on resources) |
| **Access Key** | Programmatic credentials (ID + secret) |

---

### 8. What is the difference between IAM Roles and IAM Users?

**Answer:**

| | IAM User | IAM Role |
|--|----------|----------|
| Identity type | Permanent human/service identity | Temporary, assumable identity |
| Credentials | Username/password + access keys | Temporary security tokens (STS) |
| Assumed by | Humans | EC2, Lambda, ECS tasks, cross-account |
| Best for | Human console/CLI access | Service-to-service, cross-account, CI/CD |

**Best practice:** Applications should **never use IAM User credentials**. Instead, assign an IAM Role to the EC2 instance, Lambda, or ECS task.

---

### 9. What is IAM Policy evaluation logic?

**Answer:**
AWS evaluates policies in this order:

1. **Explicit Deny** — if any policy denies the action, it is denied (overrides everything)
2. **Explicit Allow** — if a policy allows the action (and no explicit deny), it is allowed
3. **Implicit Deny** — if no policy allows, it is denied by default

**Multiple policies:** All policies attached to the identity are combined and evaluated together.

---

### 10. What are IAM Permission Boundaries?

**Answer:**
A Permission Boundary sets the **maximum permissions** an IAM entity can have, regardless of what policies are attached. It does not grant permissions — it caps them.

```
Effective permissions = identity policy ∩ permission boundary
```

**Use case:** Allow developers to create new IAM roles/policies for their services but prevent privilege escalation.

---

### 11. What is the AWS Shared Responsibility Model?

**Answer:**

| AWS Responsible For | Customer Responsible For |
|--------------------|--------------------------|
| Physical hardware, data centers | Data encryption and integrity |
| Hypervisor, host OS | Identity and access management |
| Global infrastructure | Operating system patches (EC2) |
| Managed service layer (RDS, S3 infra) | Application security |
| Network infrastructure | Firewall configuration (security groups) |
| Edge locations | Customer data |

"Security **of** the cloud vs security **in** the cloud."

---

## KMS & Secrets Manager

### 12. What is AWS KMS?

**Answer:**
KMS (Key Management Service) creates and manages **cryptographic keys** used to encrypt data. Keys never leave KMS unencrypted.

| Key Type | Description |
|----------|-------------|
| **AWS Managed Key** | Created and managed by AWS services (e.g., `aws/s3`) |
| **Customer Managed Key (CMK)** | You create, rotate, and manage — fine-grained control |
| **Data Key** | Symmetric key generated by CMK for envelope encryption |

Most AWS services (S3, EBS, RDS, Secrets Manager) can use KMS for encryption at rest.

---

### 13. What is the difference between KMS and Secrets Manager?

**Answer:**

| | KMS | Secrets Manager |
|--|-----|----------------|
| Purpose | Key management, data encryption | Store and manage secrets (strings) |
| Stores | Encryption keys | Passwords, API keys, tokens, connection strings |
| Access | SDK for encrypt/decrypt | SDK for get/put secret |
| Automatic rotation | ❌ (manual key rotation) | ✅ Built-in rotation (Lambda-based) |
| Cost | Per API call | Per secret per month |
| Integration | Used inside Secrets Manager | Integrates with RDS, Redshift, etc. |

---

## SQS (Simple Queue Service)

### 14. What is Amazon SQS?

**Answer:**
SQS is a **fully managed message queue** for decoupling application components. Producers send messages; consumers poll and process them.

| Feature | Description |
|---------|-------------|
| **Standard Queue** | At-least-once delivery, best-effort ordering, nearly unlimited throughput |
| **FIFO Queue** | Exactly-once delivery, strict ordering, 3,000 msg/s (with batching) |
| **Visibility Timeout** | Time a message is hidden after being received (default 30s, max 12hr) |
| **Dead Letter Queue (DLQ)** | Messages that fail after `maxReceiveCount` retries moved here |
| **Long Polling** | Consumer waits up to 20s for messages — reduces empty polls |
| **Message retention** | 1 min to 14 days (default 4 days) |
| **Max message size** | 256KB (use S3 + pointer for larger) |

---

### 15. What is the difference between SQS Standard and FIFO queues?

**Answer:**

| | Standard Queue | FIFO Queue |
|--|---------------|-----------|
| Ordering | Best-effort (no guarantee) | Strictly ordered per message group |
| Delivery | At-least-once (duplicates possible) | Exactly-once |
| Throughput | Virtually unlimited | 3,000 msg/s (batched), 300 msg/s unbatched |
| Use case | Decoupling, high throughput | Order processing, banking transactions |
| Naming | Any name | Must end with `.fifo` |

---

## SNS (Simple Notification Service)

### 16. What is Amazon SNS?

**Answer:**
SNS is a **fully managed pub/sub messaging service**. Publishers send messages to **topics**; SNS fans out to all subscribers.

**Supported subscription protocols:**

| Protocol | Use Case |
|----------|----------|
| **SQS** | Durable message buffer for consumers |
| **Lambda** | Serverless processing |
| **HTTP/HTTPS** | Webhook delivery |
| **Email** | Human notification |
| **SMS** | Mobile alerts |
| **Mobile Push** | FCM, APNs |

---

### 17. What is the difference between SQS and SNS? When to use each?

**Answer:**

| | SQS | SNS |
|--|-----|-----|
| Pattern | Queue (pull) | Pub/Sub (push) |
| Consumers | One consumer per message | Multiple subscribers |
| Message retention | 1 min – 14 days | Not retained (direct push) |
| Delivery | At-least-once (Standard) | At-least-once |
| Decoupling | Producer ↔ Consumer | Publisher ↔ Multiple consumers |

**Fan-out pattern (SQS + SNS):**
```
Producer → SNS Topic → SQS Queue A → Consumer A
                     → SQS Queue B → Consumer B
                     → Lambda C
```

---

## EventBridge

### 18. What is Amazon EventBridge?

**Answer:**
EventBridge is a **serverless event bus** that enables event-driven architectures by routing events between AWS services, SaaS, and custom applications.

| Feature | Description |
|---------|-------------|
| **Event Bus** | Channel for events (default bus + custom buses) |
| **Event Source** | AWS services, SaaS partners, custom apps |
| **Rules** | Pattern-match events and route to targets |
| **Targets** | Lambda, SQS, SNS, ECS, Step Functions, API Gateway, etc. |
| **Scheduler** | Cron-based or rate-based event triggering |
| **Archive & Replay** | Store events and replay to test consumers |

---

## Kinesis

### 19. What is Amazon Kinesis?

**Answer:**
Kinesis is a suite of services for **real-time streaming data** ingestion and processing.

| Service | Use Case |
|---------|----------|
| **Kinesis Data Streams** | Collect and process streaming data with custom consumers |
| **Kinesis Firehose** | Load streaming data into S3, Redshift, Elasticsearch (fully managed, no coding) |
| **Kinesis Data Analytics** | Run SQL or Apache Flink queries on streaming data |
| **Kinesis Video Streams** | Streaming video for ML, playback, and storage |

---

### 20. What is the difference between Kinesis and SQS?

**Answer:**

| | Kinesis Data Streams | SQS |
|--|---------------------|-----|
| Pattern | Stream (ordered log) | Queue |
| Retention | 1–365 days | 1 min–14 days |
| Replay | ✅ Yes — re-read from any position | ❌ Messages deleted after processing |
| Ordering | Per shard | FIFO queue only |
| Consumers | Multiple simultaneously | One consumer per message (Standard) |
| Use case | Real-time analytics, event sourcing, log streaming | Task decoupling, work queue |

---

## CloudWatch, CloudTrail, X-Ray

### 21. What is Amazon CloudWatch?

**Answer:**
CloudWatch provides **monitoring and observability** for AWS resources and applications.

| Feature | Description |
|---------|-------------|
| **Metrics** | Time-series data (CPU, memory, custom metrics) |
| **Alarms** | Trigger actions based on metric thresholds |
| **Logs** | Collect and search log streams |
| **Log Insights** | Query logs with SQL-like language |
| **Events/EventBridge** | React to state changes |
| **Dashboards** | Custom visualization |
| **Container Insights** | ECS/EKS container metrics |
| **Application Insights** | Auto-detect issues in application components |

---

### 22. What is AWS CloudTrail?

**Answer:**
CloudTrail records **all API calls** made in your AWS account — who did what, when, from where.

- Records management events (create/delete/modify) by default
- Data events (S3 object access, Lambda invocations) — optional, higher cost
- Logs stored in S3 — 90-day history in console, unlimited if sent to S3
- Integrates with CloudWatch Logs for real-time alerting on suspicious activity

**Key difference from CloudWatch:** CloudTrail = **API audit log**. CloudWatch = **metrics and application logs**.

---

### 23. What is AWS X-Ray?

**Answer:**
X-Ray provides **distributed tracing** for applications. It collects data about requests as they flow through your application and generates a service map showing:

- Service dependencies
- Latency at each node
- Error rates and root cause

SDK available for Java, Go, Python, Node.js. Integrates with Lambda, EC2, ECS, API Gateway.

---

### 24. What is AWS Route 53?

**Answer:**
Route 53 is AWS's **DNS and traffic management service**.

**Routing policies:**

| Policy | Description |
|--------|-------------|
| **Simple** | Single resource — no health checks |
| **Weighted** | Split traffic by percentage (blue/green deployment) |
| **Latency** | Route to lowest-latency region |
| **Failover** | Primary + standby; auto-failover on health check failure |
| **Geolocation** | Route based on user's geographic location |
| **Geoproximity** | Route based on geographic distance, with bias |
| **Multi-value** | Multiple healthy records returned (simple LB) |

---

### 25. What is AWS WAF?

**Answer:**
WAF (Web Application Firewall) protects web applications from common exploits at **Layer 7** (HTTP).

| Capability | Description |
|-----------|-------------|
| **IP-based rules** | Block or allow specific IPs/ranges |
| **Rate limiting** | Block IPs exceeding request rate |
| **Managed rule groups** | Pre-built rules: OWASP Top 10, SQL injection, XSS |
| **Bot control** | Detect and block bots |
| **Custom rules** | Match on headers, URI, body, query strings |

Attaches to: ALB, CloudFront, API Gateway, AppSync, Cognito.

---
