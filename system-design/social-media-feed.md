# System Design — Social Media News Feed

---

## Problem Statement

Design the news feed feature for a social media platform like Twitter/X or Instagram where users see a ranked, personalized feed of posts from people they follow.

---

## Requirements

### Functional Requirements

1. Users can **create posts** (text, images, videos)
2. Users can **follow/unfollow** other users
3. Users see a **personalized feed** of posts from people they follow
4. Feed is **sorted by recency** (with optional ranking boost)
5. Support **pagination** — load more posts as user scrolls
6. Posts can have **likes, comments, and shares**

### Non-Functional Requirements

1. **High Availability** — feed must always load (99.99% uptime)
2. **Low Latency** — feed should load in <200ms
3. **Eventual Consistency** — acceptable 1-5 second delay in post propagation
4. **Scale** — 500M users, 50M daily active users, 5M posts/day

---

## Capacity Estimation

### Traffic

- Post creation: 5M posts/day → **~60 writes/sec**
- Feed reads: 50M DAU × 10 feed loads/day = 500M reads/day → **~6,000 reads/sec**
- Read/Write ratio: **100:1**

### Storage

- Post: ~1KB text + metadata; media stored in S3
- 5M posts/day × 1KB × 365 × 5 years = **~9 GB** for post metadata
- Media: 30% of posts have images (~1MB each) → 1.5M × 1MB/day = **1.5 TB/day**

### Fanout (Feed delivery)

- Average user has 300 followers
- 60 writes/sec × 300 followers = **18,000 feed update ops/sec** (fanout)
- Celebrity (1M followers) × 60/sec = **60M fanout ops/sec** ← a problem

---

## High-Level Architecture

```
                         ┌─────────────────┐
Client ─────────────────▶│   API Gateway   │
                         └────────┬────────┘
                                  │
                    ┌─────────────┼──────────────┐
                    ▼             ▼              ▼
              Post Service   Feed Service   User Service
                    │             │              │
                    ▼             ▼              │
              Posts DB        Feed Cache    Followers DB
              (PostgreSQL)    (Redis)       (Graph DB /
                    │                        Cassandra)
                    ▼
              Fanout Service  ◀── Kafka (post.created events)
                    │
                    ├── Push: update followers' feed caches (Redis)
                    └── S3 (media storage) ◀── Media Service
```

---

## Core Approaches: Push vs Pull vs Hybrid

### Approach 1: Fan-Out on Write (Push Model)

When a user posts, immediately write the post ID to **every follower's feed list** in Redis.

```
User A posts → Fanout Service → Redis:feed:user_B → [post_A, ...]
                              → Redis:feed:user_C → [post_A, ...]
                              → Redis:feed:user_D → [post_A, ...]
```

**Pros:** Feed reads are extremely fast (Redis list pre-built)  
**Cons:** Celebrity problem — 1M followers × write = 1M Redis ops per post

---

### Approach 2: Fan-Out on Read (Pull Model)

Build the feed dynamically when the user requests it.

```
User B requests feed
  → Get B's followees from Graph DB
  → For each followee, get recent posts from Posts DB
  → Merge and sort by timestamp
  → Return top 20
```

**Pros:** No fanout on write; works for any follower count  
**Cons:** Very slow read path — N DB queries merged and sorted on request

---

### Approach 3: Hybrid (Recommended)

- **Regular users** (< 10,000 followers): fan-out on write → push to followers' feeds
- **Celebrities** (> 10,000 followers): fan-out on read → fetch and merge at read time

```
User B requests feed:
  1. Load pre-built feed from Redis (regular followees)
  2. For each celebrity B follows: fetch their recent posts from Posts DB
  3. Merge all results, rank, deduplicate, paginate
  4. Cache merged result briefly (5 min)
```

---

## Data Models

### Post Table (PostgreSQL)

```sql
CREATE TABLE posts (
    id          BIGSERIAL       PRIMARY KEY,
    user_id     BIGINT          NOT NULL,
    content     TEXT,
    media_url   TEXT,
    created_at  TIMESTAMPTZ     DEFAULT NOW(),
    like_count  BIGINT          DEFAULT 0,
    is_deleted  BOOLEAN         DEFAULT FALSE
);

CREATE INDEX idx_posts_user_created ON posts(user_id, created_at DESC);
```

### Follow Graph (Cassandra — optimized for follow/follower lookups)

```cql
-- "Who does user X follow?"
CREATE TABLE following (
    follower_id  BIGINT,
    followee_id  BIGINT,
    followed_at  TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id)
);

-- "Who follows user X?" (denormalized for fanout)
CREATE TABLE followers (
    followee_id  BIGINT,
    follower_id  BIGINT,
    followed_at  TIMESTAMP,
    PRIMARY KEY (followee_id, follower_id)
);
```

### Feed Cache (Redis sorted set per user)

```
Key: feed:{user_id}
Type: Sorted Set
Score: post creation timestamp (Unix epoch)
Member: post_id

ZADD feed:123 1714320000 "post:456"
ZADD feed:123 1714319900 "post:789"
ZREVRANGE feed:123 0 19  → 20 most recent posts
```

Trim to last 1000 posts per user:
```
ZREMRANGEBYRANK feed:123 0 -1001  (keep only top 1000)
```

---

## Fanout Service (Detailed)

```
Post created event → Kafka topic: "post.created"

Fanout Consumer:
  1. Read post.created event {post_id, author_id, created_at}
  2. Query followers table: SELECT follower_id FROM followers WHERE followee_id = author_id LIMIT 10000
  3. For each batch of followers:
     a. If follower_id is NOT active in last 30 days: skip (don't push to inactive users)
     b. ZADD feed:{follower_id} {created_at} {post_id}
     c. ZREMRANGEBYRANK feed:{follower_id} 0 -1001
  4. After all regular followers: publish to celebrity feed queue if author is celebrity
```

**Parallel processing:** Use multiple Fanout consumer instances consuming from Kafka partitions.

---

## Feed Read Flow

```
GET /api/v1/feed?cursor=<last_post_id>&limit=20

1. Authenticate user (user_id = 123)
2. Check feed cache: ZREVRANGEBYSCORE feed:123 +inf cursor_score LIMIT 0 20
   HIT: get 20 post IDs from sorted set
3. For each celebrity the user follows (cached list):
   - Fetch their recent post IDs from Posts DB
4. Merge + deduplicate post IDs, sort by timestamp
5. Hydrate posts: MGET post:456, post:789... (Redis) or batch DB query
6. Apply ranking (recency + engagement score)
7. Return paginated response with next_cursor
```

---

## Post Hydration & Caching

Cache individual posts to avoid DB reads on every feed load:

```
Key: post:{post_id}
TTL: 1 hour for recent posts, 24 hours for older posts

JSON: {
  "id": 456,
  "user_id": 789,
  "content": "...",
  "media_url": "...",
  "like_count": 1042,
  "created_at": "..."
}
```

Use **Write-Through** for counters (like_count, comment_count) — update both DB and cache so feed shows fresh counts.

---

## Feed Ranking

Basic ranking score:

```
score = created_at +
        (like_count × 0.3) +
        (comment_count × 0.5) +
        (share_count × 0.8) +
        (mutual_friends_liked × 1.0) +
        (same_location_boost × 0.2)
```

For production ML-based ranking: use a lightweight neural network (e.g., TensorFlow Serving) that scores candidate posts for each user using engagement signals, user preferences, and post quality metrics.

---

## Handling Pagination

Use **cursor-based pagination** (not offset-based):

```
Response:
{
  "posts": [...],
  "next_cursor": "eyJ0cyI6MTcxNDMy..."  // base64-encoded {timestamp, post_id}
}

Next request:
GET /api/v1/feed?cursor=eyJ0cyI6MTcxNDMy...&limit=20
```

Decode cursor to get `timestamp` and `post_id`. Redis:
```
ZREVRANGEBYSCORE feed:123 {cursor_timestamp} -inf LIMIT 0 20
```

---

## Key Design Decisions

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| Fan-out model | Hybrid (push + pull) | Balances write load and read latency for all user types |
| Feed storage | Redis sorted set | O(log N) insert, O(log N + K) range read, supports cursor pagination |
| Post storage | PostgreSQL | ACID writes, rich queries |
| Follow graph | Cassandra | High-write, high-read denormalized tables |
| Fanout delivery | Kafka + async consumers | Decoupled, retryable, horizontally scalable |
| Feed size cap | 1000 posts | Balance memory vs completeness |
| Inactive users | Skip fanout | Don't waste Redis memory for dormant accounts |

---

## Potential Interview Follow-ups

1. **How do you handle a user who follows 10,000 people?** → Pull model for their feed at read time; hybrid approach with local merge
2. **What about stories (24-hour expiry content)?** → Separate Stories service with TTL-based Redis keys
3. **How do you detect trending content?** → Count likes/shares in 1-hour windows via Kafka streams; promote to trending feed
4. **How do you handle deleted posts?** → Soft delete in DB; lazy invalidation from feed cache; periodic cleanup job
5. **How do you support multiple content types (images, reels)?** → Abstract `Post` type with `content_type` field; media processing pipeline via Kafka

---
