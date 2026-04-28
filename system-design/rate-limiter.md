# System Design — Rate Limiter

---

## Problem Statement

Design a rate limiter that restricts the number of requests a client can make to an API within a given time window. The system should work both in single-server and distributed environments.

---

## Requirements

### Functional Requirements

1. Limit the number of API calls per client per time window (e.g., 100 req/min per user)
2. Return HTTP 429 (Too Many Requests) when the limit is exceeded
3. Include rate limit headers in every response (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`)
4. Support multiple rate limiting strategies simultaneously (per user, per IP, per API key, per endpoint)
5. Support configurable rules at runtime (no redeployment)

### Non-Functional Requirements

1. **Low Latency** — rate limit check must add <5ms to request latency
2. **Accurate** — must not allow significant over-counting or under-counting
3. **Highly Available** — if rate limiter fails, it should fail open (not block traffic)
4. **Scalable** — support 1M+ req/sec
5. **Distributed** — consistent limits across multiple API server instances

---

## Capacity Estimation

- 1 million users × 100 req/min = 100M checks/min = **~1.67M checks/sec**
- Redis throughput: single Redis node handles ~1M ops/sec
- Redis Cluster with 3 shards: handles 3M ops/sec comfortably
- Storage per user counter: ~100 bytes
- 1M users × 100 bytes = **100MB** — trivial for Redis

---

## Rate Limiting Algorithms

### Algorithm 1: Fixed Window Counter

```
Divide time into fixed windows (e.g., 1-minute epochs)
Count requests per window per key
Reset counter at window boundary

Key: "rl:user:123:2026010112" → count: 47
```

**Problem:** Burst allowed at window boundaries — user can do 100 req at 12:59 + 100 req at 13:00 = 200 req in 2 seconds.

```go
// Redis implementation
func FixedWindowAllow(ctx context.Context, key string, limit int, window time.Duration) (bool, error) {
    windowKey := fmt.Sprintf("%s:%d", key, time.Now().Truncate(window).Unix())
    count, err := rdb.Incr(ctx, windowKey).Result()
    if count == 1 {
        rdb.Expire(ctx, windowKey, window)
    }
    return count <= int64(limit), err
}
```

---

### Algorithm 2: Sliding Window Log

```
Store timestamp of every request in a sorted set per user
On each request:
  1. Remove timestamps older than now - window
  2. Count remaining timestamps
  3. If count < limit: add current timestamp, allow
  4. Else: reject
```

**Pros:** Very accurate — no boundary burst problem  
**Cons:** Memory intensive — stores every request timestamp

```go
func SlidingWindowLogAllow(ctx context.Context, key string, limit int, window time.Duration) bool {
    now := time.Now()
    start := now.Add(-window)
    pipe := rdb.Pipeline()
    pipe.ZRemRangeByScore(ctx, key, "0", fmt.Sprintf("%f", float64(start.UnixMicro())))
    pipe.ZCard(ctx, key)
    pipe.ZAdd(ctx, key, redis.Z{Score: float64(now.UnixMicro()), Member: now.UnixMicro()})
    pipe.Expire(ctx, key, window)
    results, _ := pipe.Exec(ctx)
    count := results[1].(*redis.IntCmd).Val()
    return count < int64(limit)
}
```

---

### Algorithm 3: Sliding Window Counter (Recommended)

Approximates sliding window using two fixed window counters:

```
current_window_count = prev_count × (1 - elapsed_ratio) + cur_count
```

**Pros:** Memory efficient (2 counters per key), good accuracy, supports atomic Redis operations

```
Window: 1 minute, Limit: 100
At 12:30:40 (40s into current window):
  prev_count = 72, cur_count = 30
  elapsed_ratio = 40/60 = 0.667
  estimated = 72 × (1 - 0.667) + 30 = 72 × 0.333 + 30 = 24 + 30 = 54 ✅ allow
```

---

### Algorithm 4: Token Bucket

```
Each client has a bucket with capacity N tokens
Tokens replenish at rate R tokens/second
Each request consumes 1 token
If bucket empty: reject request
```

**Pros:** Allows burst (up to bucket capacity); simple to implement  
**Best for:** APIs that want to allow controlled bursting

```go
// Implemented with Redis atomically via Lua script
const tokenBucketScript = `
local key = KEYS[1]
local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])    -- tokens per second
local now = tonumber(ARGV[3])     -- current time (unix microseconds)
local requested = tonumber(ARGV[4])

local last_time = tonumber(redis.call("hget", key, "ts") or now)
local tokens = tonumber(redis.call("hget", key, "tokens") or capacity)

local elapsed = (now - last_time) / 1000000  -- seconds
local new_tokens = math.min(capacity, tokens + elapsed * rate)

if new_tokens >= requested then
    redis.call("hset", key, "tokens", new_tokens - requested, "ts", now)
    redis.call("expire", key, 3600)
    return 1  -- allowed
else
    redis.call("hset", key, "tokens", new_tokens, "ts", now)
    return 0  -- rejected
end
`
```

---

### Algorithm 5: Leaky Bucket

```
Requests added to a fixed-size queue (the "bucket")
Requests processed at a constant rate (water "leaks" out)
If queue full: reject incoming request
```

**Best for:** Smoothing out traffic spikes — constant output rate regardless of input bursts  
**Less suited for:** APIs expecting variable throughput responses

---

### Algorithm Comparison

| Algorithm | Accuracy | Memory | Burst Handling | Complexity |
|-----------|---------|--------|---------------|------------|
| Fixed Window | Low (boundary burst) | Low | Yes (harmful) | Simple |
| Sliding Window Log | High | High (all timestamps) | No | Medium |
| Sliding Window Counter | Good (approximate) | Low | No | Medium |
| Token Bucket | High | Low | Yes (controlled) | Medium |
| Leaky Bucket | High | Low | Smoothed | Medium |

---

## Architecture

```
Client Request
     │
     ▼
API Gateway / Load Balancer
     │
     ▼
┌─ Rate Limiter Middleware ──────────────────────┐
│                                                │
│  1. Extract key (user_id / API_key / IP)       │
│  2. Load rule from Config Service / Cache      │
│  3. Call Redis: atomic counter check           │
│  4. If allowed: set X-RateLimit-* headers      │
│  5. If rejected: return 429 with Retry-After   │
│                                                │
└────────────────────────────────────────────────┘
     │                    │
     ▼                    ▼
Application           Redis Cluster
Servers               (rate counters)

Config Service (rule storage)
  → Rules DB (MySQL/DynamoDB)
  → Local Cache in each Rate Limiter (TTL: 5min)
```

---

## Implementation Detail: Redis Lua Script for Atomicity

Multiple operations (get count, check limit, increment, set TTL) must be **atomic** to prevent race conditions in distributed environments.

```lua
-- Sliding window counter (atomic)
local key_cur  = KEYS[1]   -- current window key
local key_prev = KEYS[2]   -- previous window key
local limit    = tonumber(ARGV[1])
local window   = tonumber(ARGV[2])  -- seconds
local elapsed  = tonumber(ARGV[3])  -- seconds elapsed in current window

local prev_count = tonumber(redis.call("get", key_prev) or 0)
local cur_count  = tonumber(redis.call("incr", key_cur))

if cur_count == 1 then
    redis.call("expire", key_cur, window * 2)
end

local estimated = prev_count * (1 - elapsed / window) + cur_count

if estimated > limit then
    redis.call("decr", key_cur)   -- undo increment
    return {0, math.ceil(estimated), limit}  -- rejected
end

return {1, math.ceil(estimated), limit}  -- allowed
```

---

## Response Headers

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1714320000   (Unix timestamp when window resets)
X-RateLimit-Policy: "100;w=60"
```

On rejection:
```
HTTP/1.1 429 Too Many Requests
Retry-After: 23
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
```

---

## Distributed Considerations

### Race Conditions

Without atomicity, two servers could both read count=99 and both allow the 100th+ request. **Solution:** Use Redis Lua scripts (atomic) or Redis INCR (single operation).

### Network Partitions

If Redis is unreachable:
- **Fail open** (allow requests): availability over accuracy — preferred for non-critical APIs
- **Fail closed** (reject requests): accuracy over availability — stock trading, payment APIs
- **Local fallback**: use in-process counter per server (less accurate but functional)

### Multiple Rate Limiting Rules

Apply rules in order from most specific to least:

```
1. Per endpoint + per user (most specific)
2. Per user globally
3. Per IP
4. Global default
```

Return the strictest limit that's exceeded.

---

## Configuration Service

Store rules in DB, distribute to rate limiters via cache:

```json
{
  "rules": [
    {
      "id": "user-global",
      "key_template": "rl:user:{user_id}",
      "limit": 1000,
      "window_seconds": 60
    },
    {
      "id": "payment-endpoint",
      "key_template": "rl:user:{user_id}:endpoint:payment",
      "limit": 5,
      "window_seconds": 3600
    }
  ]
}
```

---

## Trade-offs Summary

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| Algorithm | Sliding window counter | Good accuracy, low memory, atomic Redis ops |
| Storage | Redis Cluster | Sub-millisecond latency, atomic operations, persistence |
| Failure mode | Fail open | Availability over accuracy for most APIs |
| Rule storage | Config DB + local cache | Dynamic rule changes without redeployment |
| Granularity | User + endpoint | Prevent endpoint-specific abuse |

---

## Potential Interview Follow-ups

1. **How do you handle users distributed across multiple regions?** → Redis Global Cluster, or accept eventual consistency with local Redis per region
2. **How do you implement burst allowance?** → Token bucket with burst parameter higher than steady state
3. **How would you rate limit an anonymous user?** → IP-based rate limiting with X-Forwarded-For header, considering IP sharing (CGNAT)
4. **How would you implement API key quotas (monthly)?** → Same algorithm with monthly window; use DB instead of Redis for long-lived counters with billing integration

---
