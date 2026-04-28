# System Design — Notification System

---

## Problem Statement

Design a notification system that delivers alerts to users across multiple channels (push, email, SMS, in-app) reliably and at scale, like those used by LinkedIn, Uber, or Airbnb.

---

## Requirements

### Functional Requirements

1. Send notifications via: **Push (mobile)**, **Email**, **SMS**, **In-App**
2. Support notification **types**: transactional (order confirmation), marketing (promotions), real-time alerts (payment received, friend request)
3. Users can configure **notification preferences** (opt out of channels/types)
4. Notifications have **priority levels**: critical (always send), high, normal, low
5. Support **scheduled notifications** (send at a specific time)
6. Track **delivery status**: sent, delivered, opened, failed
7. Support **batching** of low-priority notifications (daily digest)

### Non-Functional Requirements

1. **High Throughput** — 10M notifications/day → ~120/sec average, 10,000+/sec burst
2. **Low Latency** — critical notifications delivered in <1 second
3. **Reliability** — at-least-once delivery; no notifications lost
4. **Idempotency** — duplicate events must not double-send
5. **Scalability** — handles 500M users globally

---

## Capacity Estimation

### Volume

- 10M notifications/day: ~120/sec average
- Peak: 50× average = **6,000 notifications/sec** (e.g., Black Friday promo blast)
- Per channel: 40% push, 30% email, 20% in-app, 10% SMS

### Storage

- Notification record: ~500 bytes
- 10M/day × 365 × 5 years × 500B = **9 TB** over 5 years
- Retain for 90 days: ~450 GB — partition by month

---

## High-Level Architecture

```
Event Sources (Order Service, Payment, Social, etc.)
          │
          ▼
     Kafka (notification.events topic)
          │
          ▼
  Notification Service
  ┌────────────────────────────────────────────┐
  │  1. Deduplicate (idempotency check)         │
  │  2. Enrich (load user prefs from DB)        │
  │  3. Route (which channels to use)           │
  │  4. Template render                         │
  │  5. Publish to per-channel queues           │
  └────────────────────────────────────────────┘
          │
    ┌─────┼──────┬──────────┐
    ▼     ▼      ▼          ▼
SQS-Push SQS-Email SQS-SMS SQS-InApp
    │     │        │          │
    ▼     ▼        ▼          ▼
PushWorker EmailWorker SMSWorker InAppWorker
    │          │           │         │
    ▼          ▼           ▼         ▼
 FCM/APNs  SendGrid    Twilio   DB (unread)
```

---

## Data Models

### Notification Table (PostgreSQL, partitioned by month)

```sql
CREATE TABLE notifications (
    id              UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         BIGINT        NOT NULL,
    type            VARCHAR(50)   NOT NULL,   -- ORDER_PLACED, FRIEND_REQUEST, etc.
    channel         VARCHAR(20)   NOT NULL,   -- PUSH, EMAIL, SMS, IN_APP
    content         JSONB         NOT NULL,   -- rendered message
    status          VARCHAR(20)   DEFAULT 'PENDING', -- PENDING, SENT, DELIVERED, FAILED, OPENED
    priority        SMALLINT      DEFAULT 2,  -- 1=CRITICAL, 2=HIGH, 3=NORMAL, 4=LOW
    idempotency_key VARCHAR(255)  UNIQUE,
    scheduled_at    TIMESTAMPTZ,
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    retry_count     SMALLINT      DEFAULT 0,
    error_message   TEXT,
    created_at      TIMESTAMPTZ   DEFAULT NOW()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_notif_user_status ON notifications(user_id, status);
CREATE INDEX idx_notif_scheduled   ON notifications(scheduled_at) WHERE status = 'PENDING';
```

### User Preference Table

```sql
CREATE TABLE user_notification_preferences (
    user_id     BIGINT        NOT NULL,
    notif_type  VARCHAR(50)   NOT NULL,
    channel     VARCHAR(20)   NOT NULL,
    enabled     BOOLEAN       DEFAULT TRUE,
    quiet_start TIME,         -- quiet hours start (e.g., 22:00)
    quiet_end   TIME,         -- quiet hours end (e.g., 08:00)
    timezone    VARCHAR(50)   DEFAULT 'UTC',
    PRIMARY KEY (user_id, notif_type, channel)
);
```

### In-App Notifications (Redis + DB)

```
Unread count: Redis hash  HSET unread:{user_id} ORDER_PLACED 3
Notification list: DB (last 50 read via pagination)
```

---

## Notification Service (Core Logic)

```go
func (s *NotificationService) Process(ctx context.Context, event NotificationEvent) error {
    // 1. Idempotency check
    if exists, _ := s.store.ExistsByIdempotencyKey(ctx, event.IdempotencyKey); exists {
        log.Info("duplicate event, skipping", "key", event.IdempotencyKey)
        return nil
    }

    // 2. Load user preferences
    prefs, err := s.prefStore.GetPreferences(ctx, event.UserID)
    if err != nil { return fmt.Errorf("loading prefs: %w", err) }

    // 3. Filter enabled channels based on preferences
    channels := s.router.Route(event.Type, prefs)
    if len(channels) == 0 {
        log.Info("user opted out of all channels", "user_id", event.UserID)
        return nil
    }

    // 4. Render templates for each channel
    for _, channel := range channels {
        content, err := s.renderer.Render(channel, event.Type, event.Data)
        if err != nil { continue }

        // 5. Save notification record
        notif := &Notification{
            ID: uuid.New(), UserID: event.UserID, Channel: channel,
            Type: event.Type, Content: content, Status: "PENDING",
            Priority: event.Priority, IdempotencyKey: event.IdempotencyKey,
        }
        s.store.Save(ctx, notif)

        // 6. Publish to channel-specific queue
        s.publisher.Publish(ctx, channel, notif)
    }
    return nil
}
```

---

## Channel Workers

### Push Notification Worker (FCM/APNs)

```go
func (w *PushWorker) ProcessMessage(ctx context.Context, msg SQSMessage) error {
    notif, _ := parseNotification(msg)

    // Look up device tokens for user
    tokens, _ := w.deviceStore.GetTokens(ctx, notif.UserID)

    for _, token := range tokens {
        resp, err := w.fcmClient.Send(ctx, &messaging.Message{
            Token: token.FCMToken,
            Notification: &messaging.Notification{
                Title: notif.Content["title"].(string),
                Body:  notif.Content["body"].(string),
            },
            Data: map[string]string{"notif_id": notif.ID.String()},
        })
        if err != nil {
            // Token expired/invalid — delete token
            if messaging.IsRegistrationTokenNotRegistered(err) {
                w.deviceStore.DeleteToken(ctx, token.ID)
            }
            w.retryOrDLQ(ctx, notif, err)
            continue
        }
        w.store.UpdateStatus(ctx, notif.ID, "SENT", resp.Name)
    }
    return nil
}
```

---

## Priority & Queuing

### Queue Design

| Priority | Queue | Max Latency | Example |
|----------|-------|-------------|---------|
| CRITICAL | SQS FIFO, no batching | <1s | Payment failure, security alert |
| HIGH | SQS Standard, poll every 5s | <10s | Order placed, friend request |
| NORMAL | SQS Standard, poll every 30s | <5min | Comments, likes |
| LOW | SQS Standard, batched digest | Hours | Marketing, suggestions |

### Daily Digest (Batching Low-Priority Notifications)

```
Scheduler (cron: daily 8 AM user's local time)
  → Query: SELECT * FROM digest_queue WHERE user_id = X AND created_at > yesterday
  → Group by type, deduplicate
  → Render one consolidated email
  → Send and mark as sent
```

---

## Retry & Dead Letter Queue

```
Worker fails to send:
  Retry up to 3 times with exponential backoff:
    Attempt 1: immediate
    Attempt 2: 30 sec
    Attempt 3: 5 min
  After 3 failures: move to DLQ
  Alert on-call engineer on DLQ growth
  DLQ messages retained 14 days for manual review / replay

Soft fails (provider rate limit):
  Backoff + retry (don't count as failure)
  
Hard fails (invalid token, bad email):
  Update notification status to FAILED immediately
  Update user device/email record as invalid
```

---

## Idempotency

Prevent duplicate sends when events are re-delivered by Kafka or SQS:

```sql
-- Idempotency key = hash of (event_source + event_id + user_id + channel)
INSERT INTO notifications (idempotency_key, ...)
ON CONFLICT (idempotency_key) DO NOTHING;
```

Or check via Redis before processing:

```go
key := fmt.Sprintf("notif:sent:%s", idempotencyKey)
set, _ := rdb.SetNX(ctx, key, "1", 24*time.Hour).Result()
if !set {
    return nil  // already processed
}
```

---

## Delivery Tracking

### Delivery Receipts

- **Push (FCM/APNs):** Delivery confirmation callbacks via webhook (APNs feedback service)
- **Email:** Webhook callbacks from SendGrid (opened, clicked, bounced, unsubscribed)
- **SMS:** Delivery reports from Twilio webhook
- **In-app:** Client marks as read via `POST /api/v1/notifications/:id/read`

### Analytics Pipeline

```
FCM/APNs/SendGrid webhooks
    → API endpoint
    → Kafka: notification.delivery_events
    → Analytics Consumer → ClickHouse (append-only analytics DB)
    → Dashboard: delivery rate, open rate, bounce rate per channel/type
```

---

## Scheduled Notifications

For time-based notifications (send at 9 AM user's local time):

```
Option 1: Polling scheduler
  - Store scheduled_at in notifications table
  - Cron job every 1 min: SELECT * FROM notifications WHERE status='PENDING' AND scheduled_at <= NOW()
  - Push to processing queue

Option 2: EventBridge Scheduler (AWS)
  - Create one schedule per notification via AWS EventBridge Scheduler
  - Triggers at exact time → Lambda → push to queue
  - Supports millions of schedules
  - Good for "send once at exact time" use cases
```

---

## Trade-offs Summary

| Decision | Choice | Reasoning |
|----------|--------|-----------|
| Queue per channel | ✅ Yes | Independent scaling, isolated failures |
| At-least-once | ✅ Yes | Reliability over deduplication complexity |
| Idempotency with DB/Redis | ✅ Yes | Prevents double-sends from retries |
| Async via Kafka + SQS | ✅ Yes | Decoupled, retryable, horizontally scalable |
| Batching low-priority | ✅ Yes | Reduce notification fatigue, lower costs |
| Quiet hours enforcement | ✅ Yes | User preference, compliance |

---

## Potential Interview Follow-ups

1. **How do you handle unsubscribes/GDPR?** → User preference DB; check before every send; email link triggers immediate soft-delete
2. **How do you avoid notification fatigue?** → Frequency capping (max N per day), quiet hours, digest batching, smart suppression
3. **How would you send to 100M users at once?** → Job batched in chunks of 10,000; parallel consumer instances; SNS platform application for bulk mobile push
4. **How do you handle poor connectivity / offline mobile users?** → FCM/APNs buffer for offline devices (TTL); in-app notification persisted in DB for when user reconnects
5. **How do you A/B test notification copy?** → Assign users to experiment groups; render different templates per group; track open rates per variant in analytics

---
