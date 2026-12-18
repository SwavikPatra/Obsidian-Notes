---
tags: [system-design, interview, case-study, redis, postgres, golang]
status: learning
last-reviewed: 2026-11-05
---
# Notification System Design & Edge Cases

Reference: Alex Yu's chapter on notification systems (System Design Interview).

## 1. System architecture & component flow

> TODO: the original doc had an architecture diagram here that did not copy over. Re-add it (e.g. as an image in the vault).

**Core execution steps**
- **API Ingestion Layer:** Receives the notification request, validates inputs, and immediately pushes the payload directly into a Message Queue (RabbitMQ, SQS, or Kafka). Returns a `202 Accepted` response in milliseconds without blocking on DB or third-party network calls.
- **Worker Layer:** Asynchronous platform workers pull tasks from the queue, perform rate limit and deduplication checks, and deliver alerts to third-party gateways (APNs for iOS, FCM for Android, Twilio for SMS).
- **Async Audit Logging:** Workers output log records to an in-memory buffer or log queue. A background batch logger periodically executes bulk inserts (`pgx.Batch`) into PostgreSQL to prevent DB disk write bottlenecks.

## 2. Multi-tier deduplication strategy
To guarantee At-Most-Once execution across distributed servers:

**Tier 1: Ingestion Deduplication (API Layer)**
- **Goal:** Prevent duplicate task ingestion caused by client retries or network timeouts.
- **Mechanism:** Generate a deterministic Idempotency Key from business context (`event_id` or `order_id + user_id`). Check Redis or Postgres at ingestion to drop duplicates before queue insertion.

**Tier 2: Consumer Deduplication (Worker Layer)**
- **Goal:** Prevent duplicate alerts caused by queue redeliveries (visibility timeout expiry, rebalancing) or worker node crashes.
- **Mechanism (Atomic Redis SET NX):**
  - Workers execute: `SET idempotency:<key> "PROCESSING" NX EX 30` (short 30-second processing lock).
  - Result `OK`: Worker claims execution and calls APNs/FCM.
  - Result `(nil)`: Task is already locked or completed. Worker immediately drops the task and ACKs the queue.

> Interview note: since the key is deleted on a transient error so the task can retry, this is closer to "effectively once" than strict at-most-once. Worth mentioning.

## 3. Worker failure lifecycle & key cleanup

| Failure Scenario | Impact | Mitigation Strategy |
|---|---|---|
| Success Path (200 OK) | Notification delivered. | Extend Redis lock to 24 hours: `SET idempotency:<key> "SENT" EX 86400`. |
| Transient Error (5xx / Timeout) | Third-party service down or network dropped. | Worker explicitly deletes key (`DEL idempotency:<key>`) and returns an error to the queue for retry. |
| Unrecoverable Error (410 Gone) | Device token uninstalled or invalid. | Update Redis key to `"INVALID_TOKEN"`, remove token from DB, and ACK queue task. |
| Worker Hard Crash (OOM / Power Loss) | Worker dies after acquiring lock but before API call. | Lock automatically evicts after the 30-second TTL expires. Queue visibility timeout re-delivers task to another worker. |

## 4. Database schema design (PostgreSQL)

**A. Device tokens (`user_devices`)**
```sql
CREATE TABLE user_devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL,
    device_id VARCHAR(255) NOT NULL UNIQUE,
    platform VARCHAR(10) NOT NULL, -- 'ios', 'android'
    push_token TEXT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_user_devices_user ON user_devices(user_id) WHERE is_active = TRUE;
```

**B. Notification audit logs (`notification_logs`)**
```sql
CREATE TABLE notification_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key VARCHAR(255) NOT NULL UNIQUE,
    user_id UUID NOT NULL,
    channel VARCHAR(20) NOT NULL, -- 'push', 'email', 'sms'
    payload JSONB NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'PENDING', 'SENT', 'FAILED', 'INVALID_TOKEN'
    error_reason TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notification_logs_user ON notification_logs(user_id, created_at DESC);
```

## 5. Rate limiting & provider fallback patterns

**Rate limiting (Redis windowing)**
- **User-Level Ingestion:** Prevents spamming users (e.g., max 5 marketing alerts/day). Implemented via a Fixed/Sliding Window Counter in Redis.
- **Outbound Provider Level:** Protects system from hitting APNs/FCM rate limits (e.g., max 10,000 req/sec per HTTP/2 connection). Implemented using a Token Bucket algorithm in the worker pool.

**Provider fallback patterns (SMS/Email)**

To handle third-party vendor outages (e.g., Twilio vs Infobip):
- **Strategy Pattern:** Standardizes vendor SDK calls under a unified interface (`Send(msg)`).
- **Chain of Responsibility Pattern:** Sequentially attempts primary provider -> secondary provider -> tertiary provider.
- **Circuit Breaker Pattern:** Automatically trips OPEN in Redis during provider outages, temporarily routing 100% of traffic straight to the backup vendor without waiting for primary timeouts.

## 6. Design patterns by layer
Across a complete, production-grade notification system, you apply distinct design patterns across four architectural layers: Ingestion/API, Queue Processing, Worker Execution, and Third-Party Integration.

### 6.1 Ingestion & API layer
**A. Facade Pattern**
- **Where:** At the API Gateway / Ingestion Service boundary.
- **Why:** Main business applications don't need to know the complex internal routing, template rendering, channel selection, or queuing logic of your notification system. The backend simply calls a unified API endpoint (e.g., `notificationService.Send(...)`), and the Facade coordinates all underlying sub-systems.

**B. Factory Method Pattern**
- **Where:** Dynamic object creation based on notification types (Push, Email, SMS).
- **Why:** Based on incoming request attributes, a `NotificationFactory` instantiates the appropriate payload builder, validator, or target message object without coupling the API handler to specific concrete classes.

### 6.2 Message broker & queue processing layer
**A. Publish-Subscribe (Pub/Sub) Pattern**
- **Where:** Event streaming (e.g., Apache Kafka or Redis Pub/Sub) between business microservices and the notification system.
- **Why:** Upstream services emit generic domain events (e.g., `ORDER_CREATED`). Multiple consumers (Notifications, Fraud, Analytics) subscribe to the stream independently without coupling the producer to downstream consumers.

**B. Competing Consumers Pattern**
- **Where:** Worker queue distribution (e.g., RabbitMQ, SQS, or Redis Streams).
- **Why:** Multiple parallel worker instances pull tasks from a single shared queue. The queue ensures that a task is picked up by available workers dynamically, enabling horizontal scaling under heavy traffic spikes.

### 6.3 Worker execution & state management layer
**A. Strategy Pattern**
- **Where:** Provider SDK abstractions (e.g., `APNsStrategy`, `FCMStrategy`, `TwilioStrategy`, `SendGridStrategy`).
- **Why:** Encapsulates third-party API communication behind a common interface (e.g., `Push(msg)`). This allows workers to execute provider calls polymorphically and makes adding new vendor SDKs trivial without modifying core processing code.

**B. Distributed Lock Pattern (using Redis SET NX)**
- **Where:** Worker-level deduplication right before calling third-party gateways.
- **Why:** Coordinates execution state across isolated, multi-node worker pools to enforce At-Most-Once execution when message queues redeliver tasks or workers crash.

**C. Asynchronous Producer-Consumer (Batching Buffer) Pattern**
- **Where:** Async audit logging to PostgreSQL.
- **Why:** Push workers produce log events into an in-memory channel/buffer. A dedicated background thread periodically flushes records in bulk (`pgx.Batch`), protecting PostgreSQL from disk write bottlenecks.

### 6.4 Third-party resilience & failover layer
**A. Chain of Responsibility Pattern**
- **Where:** Fallback handling across multiple vendors (e.g., Primary SMS Vendor -> Secondary SMS Vendor).
- **Why:** Passes the delivery request sequentially down a pipeline of providers. If Provider A succeeds, the chain terminates; if Provider A fails with a transient error, the request automatically falls through to Provider B.

**B. Circuit Breaker Pattern**
- **Where:** Wrapping third-party vendor network calls in Redis.
- **Why:** Detects when a vendor is experiencing a major outage (e.g., error rate > 5%). It trips OPEN to temporarily bypass the dead provider completely, saving workers from wasting CPU time on 3-second network timeouts.

### Summary architectural mapping

| Layer | Design Pattern | Core Responsibility |
|---|---|---|
| Ingress | Facade | Provides a single, clean API endpoint for upstream apps. |
| Ingress | Factory Method | Instantiates channel-specific notification objects dynamically. |
| Queues | Pub/Sub & Competing Consumers | Buffers event streams and distributes jobs across parallel workers. |
| Workers | Strategy | Standardizes third-party vendor SDK implementations. |
| Workers | Distributed Lock | Prevents duplicate sends across distributed worker nodes. |
| Resilience | Chain of Responsibility | Enables clean, sequential provider failover. |
| Resilience | Circuit Breaker | Bypasses failing vendors automatically to preserve queue throughput. |

## Related
[[rate-limiting]], [[messaging-queues-and-streams]], [[monolith-vs-microservices]]
