# System Design — URL Shortener

---

## Problem Statement

Design a URL shortening service like TinyURL or bit.ly that converts long URLs into short ones, and redirects short URLs back to the original.

---

## Requirements

### Functional Requirements

1. Given a long URL, generate a unique short URL (e.g., `https://short.ly/aB3xYz`)
2. When a user visits the short URL, redirect to the original long URL
3. Short URLs should optionally support custom aliases
4. Short URLs should optionally expire after a configurable TTL
5. Users should be able to delete their short URLs

### Non-Functional Requirements

1. **High Availability** — the service must never be down (redirection is critical)
2. **Low Latency** — redirection should happen in <10ms
3. **High Read Throughput** — reads (redirects) far outnumber writes
4. **Scalability** — handle 100M URLs shortened, 10B redirections/month
5. **Durability** — short URLs once created should not be lost
6. **Uniqueness** — no two long URLs should share the same short code

---

## Capacity Estimation

### Traffic

- Write: 100M new short URLs per month → **~40 writes/second**
- Read: 10B redirections per month → **~4,000 reads/second**
- Read:Write ratio ≈ **100:1**

### Storage

- Each URL record: ~500 bytes (short code 7B, long URL 200B, metadata, timestamps)
- 100M records × 500B = **50 GB** for URL mappings
- 5 years: ~250 GB — fits comfortably in a single DB, but we'll shard anyway

### Bandwidth

- Write: 40 × 500B = 20 KB/s
- Read: 4,000 × 500B = 2 MB/s (negligible — most redirects served from cache)

### Cache

- 20% of URLs generate 80% of traffic (Pareto principle)
- Cache 20% of daily read volume: 4,000 × 86,400 × 20% × 500B ≈ **35 GB/day** — cache hot URLs in Redis

---

## High-Level Architecture

```
Client
  │
  ▼
CDN / Edge (CloudFront)           ← serve cached redirects at edge
  │
  ▼
Load Balancer (ALB)
  │
  ├── Write Service  ──────────── URL DB (PostgreSQL / DynamoDB)
  │   (POST /shorten)            Short Code → Long URL mapping
  │
  └── Redirect Service  ─────── Redis Cache (hot URL lookup)
      (GET /:code)              │
                                └── URL DB (cache miss fallback)
```

---

## API Design

### Shorten URL

```
POST /api/v1/shorten
Content-Type: application/json

{
  "long_url": "https://example.com/very/long/path?with=params",
  "custom_alias": "my-link",    // optional
  "expires_in_days": 30         // optional, default: never
}

Response 201:
{
  "short_url": "https://short.ly/aB3xYz",
  "short_code": "aB3xYz",
  "expires_at": "2026-05-28T00:00:00Z"
}
```

### Redirect

```
GET /:code
→ HTTP 301 (Permanent) or 302 (Temporary)
Location: https://example.com/very/long/path?with=params
```

Use **302** (temporary) to prevent browser caching — allows analytics tracking and TTL enforcement.

### Delete

```
DELETE /api/v1/shorten/:code
Authorization: Bearer <token>

→ 204 No Content
```

---

## Database Schema

```sql
CREATE TABLE urls (
    short_code   VARCHAR(10)  PRIMARY KEY,
    long_url     TEXT         NOT NULL,
    user_id      BIGINT,
    created_at   TIMESTAMPTZ  DEFAULT NOW(),
    expires_at   TIMESTAMPTZ,
    click_count  BIGINT       DEFAULT 0,
    is_active    BOOLEAN      DEFAULT TRUE
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
CREATE INDEX idx_urls_expires_at ON urls(expires_at) WHERE expires_at IS NOT NULL;
```

For analytics, keep a separate `clicks` table:

```sql
CREATE TABLE clicks (
    id           BIGSERIAL    PRIMARY KEY,
    short_code   VARCHAR(10)  NOT NULL,
    clicked_at   TIMESTAMPTZ  DEFAULT NOW(),
    country      VARCHAR(2),
    user_agent   TEXT,
    referrer     TEXT
);
-- Partition by month for performance
```

---

## Short Code Generation Algorithms

### Option 1: Base62 Encoding of Auto-Increment ID

```
ID: 12345678 → Base62: "VR3" (7 chars supports 62^7 = 3.5 trillion URLs)
```

**Pros:** Simple, unique, no collision  
**Cons:** Predictable (sequential codes), single point for ID generation

```go
const base62Chars = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"

func encodeBase62(num int64) string {
    if num == 0 { return "0" }
    var result []byte
    for num > 0 {
        result = append([]byte{base62Chars[num%62]}, result...)
        num /= 62
    }
    return string(result)
}
```

### Option 2: MD5/SHA256 Hash + Truncate

```
MD5("https://example.com/...") = "d41d8cd98f00b204e9800998ecf8427e"
Take first 7 chars: "d41d8cd"
```

**Pros:** Deterministic (same URL → same code)  
**Cons:** Hash collisions (same first 7 chars for different URLs), handle with retry

### Option 3: Random + Uniqueness Check (Recommended with Redis)

```go
func generateUniqueCode(store Store) (string, error) {
    const length = 7
    for attempts := 0; attempts < 10; attempts++ {
        code := randomBase62(length)
        if !store.Exists(code) {
            return code, nil
        }
    }
    return "", errors.New("failed to generate unique code")
}
```

### Option 4: Pre-generated Code Pool

- Background job pre-generates millions of unique codes
- Stores them in a `available_codes` queue (Redis or DB)
- Redirect service pops from the queue → no collision check at request time

**Best for:** High-write throughput, eliminates uniqueness check latency

---

## Redirect Flow (Detailed)

```
User → GET /aB3xYz
  │
  ▼
1. Check Redis cache: GET "url:aB3xYz"
  │  HIT: return cached long URL in < 1ms
  │  MISS:
  ▼
2. Query DB: SELECT long_url, expires_at, is_active FROM urls WHERE short_code = 'aB3xYz'
  │  Not found: 404
  │  Expired: 410 Gone
  │  Active:
  ▼
3. Cache result: SET "url:aB3xYz" <long_url> EX 86400  (24hr TTL)
  │
  ▼
4. Return HTTP 302 to long_url
  │
  ▼
5. (Async) Publish click event to Kafka → analytics consumer → clicks table
```

---

## Scaling Strategy

### Read Path (Redirect)

- **CDN caching** — serve redirects from CloudFront edge for popular URLs
- **Redis cluster** — cache hot URLs; ~35GB covers most traffic
- **Read replicas** — route DB reads to PostgreSQL replicas
- **Stateless redirect servers** — horizontal scaling behind ALB

### Write Path (Shorten)

- **Horizontal scaling** — multiple write service instances
- **DB sharding** — shard by `short_code` first char if needed (62 shards)
- **Async analytics** — write to Kafka, not DB, for click tracking

---

## Key Design Decisions & Trade-offs

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| 301 vs 302 redirect | **302** | Prevents browser caching; enables analytics; allows TTL enforcement |
| Hash vs random code | **Random + pool** | Avoids hash collisions, supports custom aliases |
| SQL vs NoSQL | **SQL** (Postgres) | ACID, easy joins, known scale | 
| Cache TTL | **24 hours** | Most URLs are hot for a short period |
| Click analytics | **Async via Kafka** | Don't block redirect with DB write |
| Code length | **7 chars (Base62)** | 3.5T unique values — exceeds 5-year needs |

---

## Potential Interview Follow-ups

1. **How would you handle custom aliases that collide?** → Return 409 Conflict; suggest auto-generated code
2. **How would you prevent abuse?** → Rate limit by IP; require authentication for creation; URL scanning (Safe Browsing API)
3. **How would you support analytics dashboard?** → Kafka + ClickHouse/Redshift; precompute hourly aggregates
4. **What if Redis goes down?** → Fallback to DB; deploy Redis Sentinel or Cluster for HA
5. **How would you handle 1 million requests/sec?** → CDN at edge, Redis Cluster, Kafka for async, sharded DB

---
