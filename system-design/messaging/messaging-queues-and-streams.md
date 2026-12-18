---
tags: [system-design, interview, messaging, kafka]
status: learning
last-reviewed: 2026-11-05
---
# Distributed Messaging & Event Streaming Cheat Sheet

## 1. Task Queues vs. Message Brokers vs. Event Streams
- **Task Queues** (e.g., Celery, RabbitMQ Work Queues): Point-to-point worker distribution. Once a task is processed and acknowledged, it is deleted from the queue.
- **Message Brokers** (e.g., RabbitMQ, ActiveMQ): Pub/Sub or Queue routing models. Smart broker, dumb consumer logic. Messages are deleted post-consumption and acknowledgment.
- **Event Streams** (e.g., Apache Kafka, AWS Kinesis): Append-only distributed commit logs. Dumb broker, smart consumer tracking state via offsets. Retains historical data based on retention policy, enabling replayability and multiple consumer groups reading independently.

## 2. Networking & Transport Foundations
- **TCP vs. UDP:** TCP guarantees ordered, reliable delivery via sequence numbers and acknowledgments (essential for financial or critical state streaming). UDP prioritizes latency over reliability (used for real-time media or metrics where dropping packets is acceptable).
- **Push vs. Pull Models:** Brokers like RabbitMQ push messages to consumers, requiring backpressure management to prevent overwhelming workers. Event streams like Kafka use a pull model where consumers fetch at their own pace.

## 3. Core Event Streaming Concepts
- **Topics & Partitions:** Topics are divided into partitions for parallelism. Partitions are the unit of scalability and ordering; strict ordering is guaranteed only within a single partition.
- **Partition Keys:** Hashing the partition key ensures related events (e.g., same `user_id`) land on the exact same partition, maintaining strict processing sequence.
- **Delivery Semantics:**
  - **At-most-once:** Commit offset before processing. Fast, but risks data loss on failure.
  - **At-least-once:** Commit offset after processing. Default standard; requires idempotent processing on consumers.
  - **Exactly-once:** Achieved using transactional producers/consumers and atomic offset commits alongside state processing.

## 4. Error Handling & Dead Letter Queues (DLQ)
- **Retry Topics:** Route transient errors to exponential backoff retry topics to avoid blocking the main processing partition pipeline.
- **Dead Letter Queue (DLQ):** Unprocessable messages (malformed payload, corrupt schema) are moved to a separate DLQ after max retries for manual inspection or asynchronous alert remediation.

## 5. Interview Scaling & Edge Cases
- **Consumer Lag:** Difference between broker latest offset and consumer committed offset. Mitigate by increasing partitions, tuning consumer batch size, or scaling out consumer instances up to total partition count.
- **Ordering Guarantees across Multiple Consumers:** To scale consumption without breaking ordering, group messages by entity ID into distinct partitions. Avoid global ordering requirements unless throughput is low.
- **Poison Pills:** Messages that repeatedly cause consumer crashes. Detect via attempt counter metadata and bypass to DLQ after threshold to prevent continuous partition blocking.

## Related
[[notification-system]], [[priority-queues-and-scheduling]], [[monolith-vs-microservices]] (sync vs async)
