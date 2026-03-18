# System Design: Notification System

## Problem Statement

Design a notification system that can send notifications through multiple channels:
- **Push Notifications** (iOS, Android)
- **Email**
- **SMS**

Used by apps like Facebook, Twitter, Amazon, etc. to alert users of activity.

---

## Requirements

### Functional Requirements
- Send push, email, and SMS notifications
- Support immediate and scheduled notifications
- User preferences: opt in/out per notification type and channel
- Template support (personalized messages)
- Retry on failure

### Non-Functional Requirements
- 10 million notifications per day
- Low latency (push: < 1 second, email: < 5 seconds)
- High reliability (no missed critical notifications)
- Scalable (handle spikes during product launches, flash sales)

---

## Scale Estimation

```
Total notifications: 10 million/day
  Push:  6 million/day  → ~70/sec
  Email: 3 million/day  → ~35/sec
  SMS:   1 million/day  → ~12/sec

Spike factor: 10× during events (flash sales, breaking news)
Peak: 700 push/sec, 350 email/sec, 120 SMS/sec
```

---

## API Design

```
# Send a notification
POST /api/v1/notifications/send
Body: {
  "userId": 123,
  "type": "push",           // push | email | sms
  "template": "order_shipped",
  "params": {
    "orderId": "ORD-456",
    "trackingUrl": "https://..."
  },
  "scheduledAt": null       // null = send immediately
}

# Schedule a notification
POST /api/v1/notifications/schedule
Body: { ...same as above, "scheduledAt": "2024-12-01T09:00:00Z" }

# Update user preferences
PUT /api/v1/users/{userId}/notification-preferences
Body: {
  "email": { "marketing": false, "transactional": true },
  "push": { "all": true },
  "sms": { "all": false }
}

# Get notification history
GET /api/v1/notifications/history?userId=123&limit=50
```

---

## Data Model

```sql
-- User devices (for push notifications)
CREATE TABLE user_devices (
  device_id   VARCHAR(100) PRIMARY KEY,
  user_id     BIGINT NOT NULL,
  platform    VARCHAR(10),              -- ios | android | web
  token       TEXT NOT NULL,            -- FCM/APNs token
  is_active   BOOLEAN DEFAULT true,
  updated_at  TIMESTAMP DEFAULT NOW()
);

-- User preferences
CREATE TABLE notification_preferences (
  user_id     BIGINT NOT NULL,
  channel     VARCHAR(10),              -- push | email | sms
  category    VARCHAR(50),              -- marketing | transactional | social
  enabled     BOOLEAN DEFAULT true,
  PRIMARY KEY (user_id, channel, category)
);

-- Notification templates
CREATE TABLE templates (
  template_id VARCHAR(50) PRIMARY KEY,
  channel     VARCHAR(10),
  subject     TEXT,                     -- for email
  body        TEXT,                     -- supports {{variables}}
  updated_at  TIMESTAMP
);

-- Notification log (Cassandra — append-only, high write)
CREATE TABLE notification_log (
  notification_id BIGINT,
  user_id     BIGINT,
  channel     VARCHAR(10),
  template_id VARCHAR(50),
  status      VARCHAR(20),              -- pending|sent|failed|delivered
  sent_at     TIMESTAMP,
  error       TEXT,
  PRIMARY KEY (user_id, notification_id)
) WITH CLUSTERING ORDER BY (notification_id DESC);
```

---

## High-Level Architecture

```
Trigger sources:
  ├── Internal services (order service, social service, etc.)
  ├── Scheduled jobs (daily digest, reminders)
  └── Admin dashboard (bulk campaigns)
          │
          ▼
  ┌───────────────┐
  │  Notification │
  │  Service API  │ ← validates, checks preferences, loads templates
  └───────┬───────┘
          │ publishes
          ▼
  ┌───────────────┐
  │     Kafka     │
  │  ┌──────────┐ │
  │  │push-topic│ │
  │  │email-    │ │
  │  │ topic    │ │
  │  │sms-topic │ │
  │  └──────────┘ │
  └───────┬───────┘
          │ consumed by
    ┌─────┴──────────────────┐
    │                        │
┌───▼─────┐  ┌──────────┐  ┌─▼──────┐
│  Push   │  │  Email   │  │  SMS   │
│ Workers │  │ Workers  │  │Workers │
└────┬────┘  └────┬─────┘  └───┬────┘
     │             │            │
┌────▼────┐  ┌────▼──────┐ ┌───▼──────┐
│  FCM /  │  │ SendGrid  │ │ Twilio / │
│  APNs   │  │ Mailgun   │ │ AWS SNS  │
│(Google/ │  │ SES       │ │          │
│ Apple)  │  └───────────┘ └──────────┘
└─────────┘
```

---

## Detailed Flow

```
1. Order service calls: POST /notifications/send
   { userId: 123, template: "order_shipped", params: { orderId: "ORD-456" } }

2. Notification Service:
   a. Load user notification preferences → Is push enabled? Is email enabled?
   b. Load user devices → get FCM token for user 123's phone
   c. Load template "order_shipped" → render with params
   d. Validate: token valid? email address exists?
   e. Publish to Kafka:
      push-topic: { userId: 123, token: "fcm_token_xyz", body: "Your order shipped!" }
      email-topic: { userId: 123, to: "user@email.com", subject: "Order shipped", body: "..." }

3. Push Worker consumes push-topic:
   - Call FCM API: send push to token "fcm_token_xyz"
   - FCM delivers to user's device ✅
   - Record status in notification_log

4. Email Worker consumes email-topic:
   - Call SendGrid API: send email
   - Record status in notification_log
```

---

## Retry Mechanism

```
On failure (FCM timeout, SendGrid error):

Kafka consumer: DON'T commit offset → message will be re-consumed
                                       (automatic retry)

Retry policy:
  Attempt 1: Immediate
  Attempt 2: After 1 minute
  Attempt 3: After 10 minutes
  Attempt 4: After 1 hour
  After 4 failures → move to Dead Letter Queue (DLQ)

DLQ (Dead Letter Queue):
  - Failed messages stored for manual review
  - Alert on-call engineer if DLQ grows too large
  - Can replay DLQ messages after fixing the issue
```

---

## Handling Device Token Changes

Push notification tokens expire or change when users reinstall apps.

```
FCM returns error: "NotRegistered" or "InvalidRegistration"

Push Worker receives this error:
  → Update user_devices: SET is_active = false WHERE token = expired_token
  → User will register new token on next app open
  → New token stored automatically by app SDK
```

---

## Priority Queues

Not all notifications are equal:

```
Priority Tiers:
  CRITICAL: OTP codes, security alerts, payment confirmations
            → Dedicated high-priority queue, immediate delivery
            
  HIGH:     Order updates, flight alerts
            → Fast queue, < 30 second delivery
            
  NORMAL:   Social notifications (likes, comments, follows)
            → Standard queue, < 5 minute delivery
            
  LOW:      Marketing, newsletters, recommendations
            → Batch queue, best-effort delivery

Implementation:
  Separate Kafka topics per priority tier
  More consumer workers for higher priority topics
```

---

## Rate Limiting Per User

Prevent notification fatigue:

```
Rules:
  - Max 5 push notifications per user per hour
  - Max 2 marketing emails per user per week
  - Max 3 SMS per user per day

Implementation (Redis):
  Key: "notif_limit:{userId}:{channel}:{hour}"
  Value: count (INCR + EXPIRE)
  
  Before sending: check if under limit
  If over limit: drop LOW priority, queue HIGH priority for next window
```

---

## Scheduled Notifications

```
Job Scheduler (Cron + DB):

1. Notification stored in DB with scheduled_at timestamp
2. Scheduler service runs every minute:
   SELECT * FROM scheduled_notifications
   WHERE scheduled_at <= NOW() AND status = 'pending'
3. Each due notification published to Kafka
4. Regular workers handle delivery

For large-scale scheduling (millions of scheduled notifications):
  Use Redis Sorted Set:
    Key: "scheduled_notifications"
    Score: Unix timestamp of scheduled_at
    Value: notification_id
  
  Worker polls: ZRANGEBYSCORE scheduled_notifications 0 {now}
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Queue | Kafka | Durable, replayable, high throughput |
| Retry | Kafka offset management | Built-in, no extra infrastructure |
| Push provider | FCM + APNs | Industry standard, free |
| Email provider | SendGrid | High deliverability, analytics |
| Priority | Multiple Kafka topics | Simple isolation |

---

*Difficulty: ⭐⭐☆☆☆ Intermediate | Previous: [YouTube](youtube.md)*
