# AWS Interview Questions — Compute Services

---

## EC2 (Elastic Compute Cloud)

### 1. What is EC2 and what are its key components?

**Answer:**
EC2 provides resizable virtual servers (instances) in AWS. Key components:

| Component | Description |
|-----------|-------------|
| **AMI** (Amazon Machine Image) | Blueprint for instance (OS, software, config) |
| **Instance Type** | CPU, memory, storage config (t3.micro, m5.large, c5.xlarge) |
| **Security Group** | Virtual firewall controlling inbound/outbound traffic |
| **Key Pair** | SSH key for secure instance access |
| **EBS Volume** | Persistent block storage attached to instance |
| **Elastic IP** | Static public IP address |
| **Placement Group** | Controls physical placement of instances for latency/availability |

---

### 2. What are the EC2 instance purchasing options?

**Answer:**

| Option | Savings | Use Case | Commitment |
|--------|---------|----------|------------|
| **On-Demand** | Baseline price | Unpredictable workloads, dev/test | None |
| **Reserved (Standard)** | Up to 72% | Steady-state production workloads | 1 or 3 years |
| **Reserved (Convertible)** | Up to 54% | Flexible type, but still committed | 1 or 3 years |
| **Savings Plans** | Up to 72% | Flexible service commitment | 1 or 3 years |
| **Spot** | Up to 90% | Fault-tolerant batch, ML training | Can be interrupted with 2-min notice |
| **Dedicated Host** | Variable | Compliance, licensing, BYOL | On-demand or 1/3 year |
| **Dedicated Instance** | Variable | Single-tenant isolation without host control | On-demand |

---

### 3. What is the difference between stopping and terminating an EC2 instance?

**Answer:**

| Action | EBS Root Volume | Instance Store | Public IP | Private IP | Billing |
|--------|----------------|----------------|-----------|------------|---------|
| **Stop** | Preserved | Lost | Released | Preserved | No instance charge (EBS charged) |
| **Terminate** | Deleted (default) | Lost | Released | Released | No charge |
| **Hibernate** | Preserved + RAM saved | Lost | Released | Preserved | No instance charge |

---

### 4. What are EC2 instance families and when do you use each?

**Answer:**

| Family | Optimized For | Examples | Use Case |
|--------|--------------|----------|----------|
| **General Purpose (T, M)** | Balanced CPU/mem | t3.micro, m5.large | Web servers, small DBs |
| **Compute Optimized (C)** | High CPU | c5.xlarge | Batch processing, ML inference |
| **Memory Optimized (R, X)** | High RAM | r5.4xlarge | In-memory DBs, real-time analytics |
| **Storage Optimized (I, D)** | High I/O throughput | i3.xlarge | NoSQL DBs, data warehousing |
| **GPU (P, G)** | GPU workloads | p3.2xlarge | ML training, video rendering |
| **HPC Optimized (Hpc)** | High-performance computing | hpc6a | Simulations, genomics |

---

### 5. What is EC2 Auto Scaling?

**Answer:**
Auto Scaling automatically adjusts the number of EC2 instances based on demand.

**Key concepts:**
- **Launch Template/Configuration** — defines what to launch (AMI, instance type, security groups)
- **Auto Scaling Group (ASG)** — defines min, max, desired capacity
- **Scaling Policies** — rules for when to scale in/out

**Types of scaling:**
- **Target Tracking** — maintain a metric at a target value (e.g., CPU at 60%)
- **Step Scaling** — scale by different amounts based on alarm thresholds
- **Scheduled Scaling** — scale at known times (e.g., peak hours)
- **Predictive Scaling** — ML-based forecast of future demand

---

### 6. What is the difference between horizontal and vertical scaling in EC2?

**Answer:**

| | Horizontal Scaling (Scale Out) | Vertical Scaling (Scale Up) |
|--|-------------------------------|----------------------------|
| Method | Add more instances | Increase instance size |
| Downtime | None (with load balancer) | Usually requires restart |
| Limit | Virtually unlimited | Instance type limit |
| Cost | Linear with count | Diminishing returns |
| EC2 feature | Auto Scaling Group + ELB | Stop → resize → start |
| Best for | Stateless services | Stateful services, quick fix |

---

### 7. What is Elastic Load Balancing and what are the types?

**Answer:**

| Type | Layer | Best For | Key Feature |
|------|-------|----------|-------------|
| **Application LB (ALB)** | Layer 7 (HTTP/HTTPS) | Web apps, microservices | Path/host-based routing, WebSocket, HTTP/2 |
| **Network LB (NLB)** | Layer 4 (TCP/UDP) | Ultra-low latency, gaming, IoT | Millions of requests/sec, static IP |
| **Gateway LB (GWLB)** | Layer 3 (IP packets) | Firewall, IDS/IPS appliances | Bump-in-the-wire appliance insertion |
| **Classic LB (CLB)** | Layer 4 & 7 | Legacy only | Deprecated — migrate to ALB/NLB |

---

### 8. What is a Target Group in ALB?

**Answer:**
A Target Group is a set of targets (EC2 instances, IPs, Lambda functions, containers) that ALB routes requests to. Key features:

- **Health checks** — ALB polls targets; unhealthy targets receive no traffic
- **Stickiness** — sessions routed to the same target via cookie
- **Deregistration delay** — wait for in-flight requests before removing target
- **Protocol** — HTTP, HTTPS, gRPC

---

## Lambda

### 9. What is AWS Lambda?

**Answer:**
Lambda is a **serverless compute service** where you upload code and AWS handles all infrastructure. You pay only for execution time (per 100ms) and request count.

**Key characteristics:**
- Stateless by design
- Max execution: 15 minutes
- Memory: 128MB–10GB
- Storage: `/tmp` up to 10GB (ephemeral)
- Concurrent executions: 1000 default (soft limit)

---

### 10. What is cold start in Lambda and how do you mitigate it?

**Answer:**
**Cold start** occurs when Lambda provisions a new container for a function that has no available warm instance. This adds 100ms–10 seconds of latency for the first invocation.

**Mitigation strategies:**

| Strategy | Description |
|----------|-------------|
| **Provisioned Concurrency** | Pre-warm N function instances (eliminates cold start entirely, costs extra) |
| **Minimize package size** | Smaller deployment package = faster init |
| **Use lightweight runtimes** | Go, Node.js, Python cold start faster than Java |
| **Avoid VPC if not needed** | VPC ENI provisioning adds cold start latency |
| **Ping pattern** | Schedule EventBridge to invoke function every minute |

---

### 11. What are Lambda execution models?

**Answer:**

| Model | Trigger | Behavior |
|-------|---------|----------|
| **Synchronous** | API Gateway, ALB, CLI | Waits for response; caller blocks |
| **Asynchronous** | S3, SNS, EventBridge | Lambda queues internally; retries 2x on failure; DLQ support |
| **Polling (Stream)** | Kinesis, DynamoDB Streams, SQS | Lambda polls the source; batch processing |

---

### 12. What are Lambda layers?

**Answer:**
Lambda Layers are packages of libraries, custom runtimes, or other dependencies that can be **shared across multiple Lambda functions** without including them in the deployment package.

```
function.zip        → your code only (small, fast to update)
layer.zip           → shared dependencies (numpy, pandas, etc.)
```

- Up to 5 layers per function
- Max combined size: 250MB unzipped
- Layers are versioned and can be shared across accounts

---

### 13. How do you handle Lambda concurrency?

**Answer:**

| Concept | Description |
|---------|-------------|
| **Reserved Concurrency** | Guarantee N concurrent executions for this function; caps max concurrency |
| **Provisioned Concurrency** | Pre-initialize N function instances; eliminates cold starts |
| **Unreserved Concurrency** | Shared pool across account (default 1000 total) |
| **Throttling** | When concurrency limit hit → `TooManyRequestsException` (429) |

---

## ECS & EKS

### 14. What is ECS (Elastic Container Service)?

**Answer:**
ECS is a fully managed **container orchestration service** supporting Docker containers. Two launch modes:

| Mode | Description | Use Case |
|------|-------------|----------|
| **EC2 launch type** | You manage EC2 instances in the cluster | Cost control, instance-level visibility |
| **Fargate launch type** | AWS manages infra; you define CPU/Memory | Serverless containers, no infra management |

**Key concepts:**
- **Task Definition** — blueprint: container image, CPU, memory, networking, volumes
- **Task** — running instance of a task definition
- **Service** — maintains desired count of tasks, integrates with ALB
- **Cluster** — logical grouping of tasks/services

---

### 15. What is EKS (Elastic Kubernetes Service)?

**Answer:**
EKS is a managed **Kubernetes** service. AWS manages the Kubernetes control plane (API server, etcd, scheduler).

| Feature | ECS | EKS |
|---------|-----|-----|
| Orchestration | AWS proprietary | Kubernetes (open standard) |
| Learning curve | Lower | Higher (K8s knowledge required) |
| Portability | AWS-specific | Portable across clouds |
| Ecosystem | Limited | Vast (Helm, Prometheus Operator, etc.) |
| Node types | EC2, Fargate | EC2, Fargate, managed node groups |

---

### 16. What is Fargate?

**Answer:**
AWS Fargate is a **serverless compute engine** for containers. You specify CPU and memory at the task/pod level — no EC2 instances to manage.

**Pricing:** Per vCPU and memory per second. More expensive per unit than EC2 but eliminates operational overhead.

**Best for:** Variable workloads, teams without infra expertise, batch jobs, microservices.

---

## Compute — Summary

### 17. How do you choose between EC2, ECS, EKS, Lambda, and Fargate?

**Answer:**

| Service | When to Choose |
|---------|---------------|
| **EC2** | Full control over OS, compliance requirements, stateful apps, GPU workloads |
| **ECS + Fargate** | Containerized microservices without K8s complexity |
| **EKS** | Kubernetes workloads, multi-cloud portability, large teams with K8s expertise |
| **Lambda** | Event-driven, short-lived functions (≤15min), variable unpredictable traffic |
| **Fargate** | Container workloads without server management — works with both ECS and EKS |

---

### 18. What is an EC2 User Data script?

**Answer:**
User Data is a **bootstrap script** run once when an EC2 instance first starts. Used to:
- Install software: `yum install -y nginx`
- Configure the instance
- Pull application code
- Register with an orchestrator

```bash
#!/bin/bash
yum update -y
yum install -y java-17-amazon-corretto
aws s3 cp s3://my-bucket/app.jar /opt/app.jar
java -jar /opt/app.jar &
```

Runs as root, only on first launch (unless configured to run on every restart).

---

### 19. What are EC2 placement groups?

**Answer:**

| Type | Strategy | Use Case |
|------|----------|----------|
| **Cluster** | Same rack, same AZ | HPC, low latency, 10Gbps between instances |
| **Spread** | Separate hardware, across AZs | Critical instances that must not fail together |
| **Partition** | Groups of instances on separate partitions | Hadoop, Cassandra, Kafka — partition-aware apps |

---

### 20. What is EC2 Instance Metadata Service (IMDS)?

**Answer:**
IMDS allows EC2 instances to access information about themselves at `http://169.254.169.254/latest/meta-data/` without credentials.

Available data: instance ID, AMI ID, IAM role credentials, security groups, AZ.

**IMDSv2 (recommended)** — requires a session token to prevent SSRF attacks:
```bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

---
