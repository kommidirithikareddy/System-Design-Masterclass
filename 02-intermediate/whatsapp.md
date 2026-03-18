# System Design: WhatsApp / Chat System

## Problem Statement

Design a real-time chat application like WhatsApp that supports:
- One-on-one messaging
- Group chats (up to 256 members)
- Message delivery and read receipts
- Online presence (last seen)
- Media sharing (images, video, files)
- End-to-end encryption

---

## Requirements

### Functional Requirements
- Send and receive text messages in real-time
- 1:1 and group chats
- Message delivery status (sent ✓, delivered ✓✓, read ✓✓ blue)
- Media sharing (images, videos, documents)
- Online/offline presence & last seen
- Push notifications for offline users

### Non-Functional Requirements
- 2 billion users, 100 million DAU
- Low latency message delivery (< 100ms)
- Highly available
- Messages never lost (at-least-once delivery)
- End-to-end encrypted

---

## Scale Estimation

```
DAU: 100 million users
Messages per user per day: 40

Total messages/day: 100M × 40 = 4 billion messages/day
Write QPS: 4B / 86400 = ~46,000 messages/sec

Message size: ~100 bytes average (text)
Storage: 4B × 100 bytes = ~400 GB/day of text messages
Media: 20% of messages = 800M media messages/day × 100 KB = 80 TB/day
```

---

## API Design

```
# Send message
POST /api/v1/messages
Body: {
  "conversationId": "conv_abc",
  "content": "Hello!",
  "type": "text"           // text | image | video | document
  "mediaId": null          // set if media message
}

# Get messages (paginated)
GET /api/v1/conversations/{conversationId}/messages?cursor=<id>&limit=50

# Create group
POST /api/v1/groups
Body: { "name": "Family", "memberIds": [123, 456, 789] }

# Update read receipt
POST /api/v1/messages/{messageId}/read

# Get presence
GET /api/v1/users/{userId}/presence
Response: { "status": "online" | "offline", "lastSeen": "2024-01-01T..." }
```

---

## Data Model

```sql
-- Users
CREATE TABLE users (
  user_id     BIGINT PRIMARY KEY,
  phone       VARCHAR(20) UNIQUE NOT NULL,
  display_name VARCHAR(100),
  avatar_url  TEXT,
  public_key  TEXT,              -- for E2E encryption
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Conversations (1:1 and group)
CREATE TABLE conversations (
  conv_id     VARCHAR(20) PRIMARY KEY,
  type        VARCHAR(10),       -- 'direct' | 'group'
  name        VARCHAR(100),      -- group name (null for direct)
  created_at  TIMESTAMP DEFAULT NOW()
);

-- Members
CREATE TABLE conversation_members (
  conv_id     VARCHAR(20),
  user_id     BIGINT,
  joined_at   TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (conv_id, user_id)
);

-- Messages (Cassandra — write-heavy, time-series)
CREATE TABLE messages (
  message_id  BIGINT,            -- Snowflake ID (time-sortable)
  conv_id     VARCHAR(20),
  sender_id   BIGINT,
  content     TEXT,              -- encrypted
  type        VARCHAR(10),       -- text | image | video | file
  media_url   TEXT,              -- S3 URL for media
  created_at  TIMESTAMP,
  PRIMARY KEY (conv_id, message_id)   -- partitioned by conv_id
) WITH CLUSTERING ORDER BY (message_id DESC);

-- Message status (per recipient)
CREATE TABLE message_status (
  message_id  BIGINT,
  user_id     BIGINT,
  status      VARCHAR(10),       -- 'delivered' | 'read'
  updated_at  TIMESTAMP,
  PRIMARY KEY (message_id, user_id)
);
```

---

## Real-Time Messaging: WebSockets

HTTP is request-response — the server can't push messages to the client. We need **WebSockets** for bidirectional real-time communication.

```
Client ←──── WebSocket (persistent connection) ────▶ Chat Server
             (stays open, server can push anytime)
```

### Connection Flow

```
1. User opens app
2. Client establishes WebSocket to Chat Server
3. Client sends: { "type": "auth", "token": "..." }
4. Server verifies token, registers connection:
   Redis: "ws:user:123" → "chat-server-7:connection-id"
5. Connection is now live — messages can be pushed instantly
```

---

## Message Flow: Sending a Message

```
Alice sends "Hello" to Bob:

1. Alice → WebSocket → Chat Server A
2. Chat Server A:
   a. Saves message to Cassandra (message_id, conv_id, content...)
   b. Publishes event to Kafka: { message_id, conv_id, sender: Alice, recipients: [Bob] }

3. Kafka → Message Delivery Service:
   a. Looks up Bob's WebSocket server in Redis
   b. Is Bob online? YES → Chat Server B
      - Chat Server B pushes message to Bob via WebSocket ✅
      - Bob's client sends ACK → status updated to "delivered"
   c. Is Bob offline? NO →
      - Store message in Bob's undelivered queue
      - Send push notification via FCM/APNs

4. When Bob reads the message:
   - Bob's client sends read receipt
   - Status updated to "read"
   - Alice's client receives "read" event → turns checkmarks blue ✓✓
```

---

## High-Level Architecture

```
                        ┌──────────────┐
Mobile/Web ────────────▶│ Load Balancer│
(WebSocket)             └──────┬───────┘
                               │
              ┌────────────────▼───────────────────┐
              │         Chat Servers               │
              │  (WebSocket servers — stateful)    │
              └────┬────────────────────┬──────────┘
                   │                    │
        ┌──────────▼───┐      ┌─────────▼──────────┐
        │   Kafka      │      │  Redis              │
        │  (message    │      │  - Active WebSocket │
        │   events)    │      │    connections      │
        └──────┬───────┘      │  - Online presence  │
               │              │  - Message queues   │
    ┌──────────▼──────────┐   └────────────────────┘
    │  Message Delivery   │
    │  Service            │
    └──────┬──────────────┘
           │
    ┌──────▼──────────┐    ┌──────────────────┐
    │   Cassandra     │    │   Push Notif.    │
    │  (messages +    │    │  Service         │
    │   status)       │    │  (FCM / APNs)    │
    └─────────────────┘    └──────────────────┘
                  │
           ┌──────▼──────┐
           │  Amazon S3  │
           │  (media)    │
           └─────────────┘
```

---

## Group Messaging

```
Group message fanout:

1. Alice sends message to Group (200 members)
2. Message saved to Cassandra with conv_id = group_id
3. Kafka event published
4. Delivery service:
   - Fetches 200 member IDs
   - For each: check if online (Redis)
   - Push to online members via their Chat Server
   - Queue + push notification for offline members

Optimization:
  - Don't fanout to all 200 immediately
  - Use worker pool to process deliveries in parallel
```

---

## Online Presence

```
User online:
  1. Client connects via WebSocket
  2. Redis SET: "presence:user:123" → { status: "online" }
  3. Broadcast to friends (via Kafka): "user 123 is online"

User disconnects:
  1. WebSocket closes
  2. Redis SET: "presence:user:123" → { status: "offline", lastSeen: now }
  3. Broadcast to friends: "user 123 offline"

Heartbeat:
  Client sends ping every 30 seconds.
  If no ping after 60s → mark offline.
```

---

## End-to-End Encryption (E2E)

WhatsApp uses the **Signal Protocol**:

```
Key Exchange:
  - Each user has a public/private key pair
  - Public keys stored on server
  - Private keys NEVER leave the device

Sending:
  1. Alice fetches Bob's public key from server
  2. Alice encrypts message with Bob's public key
  3. Only Bob's private key (on his device) can decrypt it
  4. Server stores encrypted ciphertext — cannot read it
```

---

## Message Delivery Guarantees

**At-least-once delivery:**
```
1. Server saves message to Cassandra before sending
2. Client sends ACK when message received
3. If no ACK within 5 seconds → retry delivery
4. Deduplication: client ignores duplicate message_ids
```

---

## Trade-offs

| Decision | Chosen | Reason |
|---|---|---|
| Real-time protocol | WebSocket | Bidirectional, persistent, low overhead |
| Message storage | Cassandra | Write-heavy, time-series, scales horizontally |
| Message fan-out | Kafka + workers | Decoupled, retryable, handles group messaging |
| Presence | Redis | Sub-millisecond, TTL support |
| E2E encryption | Signal Protocol | Industry standard, battle-tested |

---

*Difficulty: ⭐⭐⭐☆☆ Intermediate | Next: [YouTube](youtube.md)*
