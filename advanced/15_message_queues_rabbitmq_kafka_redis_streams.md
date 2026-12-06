# Question 15: Compare RabbitMQ, Kafka, and Redis Streams. How do you build reliable message consumers in Node.js?

**Difficulty:** Advanced

---

## Answer

Message brokers decouple producers from consumers, absorb traffic spikes, and enable event-driven architectures. The three most common choices differ fundamentally in their **model**.

### Comparison

| Aspect | **RabbitMQ** | **Apache Kafka** | **Redis Streams** |
| --- | --- | --- | --- |
| Model | **Message broker / queue** (smart broker, routes messages to queues) | **Distributed append-only log** (dumb broker, smart consumers) | Append-only log inside Redis |
| Routing | Exchanges (direct, topic, fanout, headers) → queues | Topics → partitions | Streams; consumer groups |
| Message lifetime | Removed after **ack** | **Retained** for a configured time/size regardless of consumption | Retained until trimmed (`MAXLEN`/`MINID`) |
| Replay | No (once acked, gone) — except Streams plugin | **Yes** — consumers can rewind offsets | Yes (by ID) |
| Ordering | Per queue (with one consumer); breaks with competing consumers/redeliveries | **Per partition** (messages with the same key go to the same partition) | Per stream |
| Scaling consumers | Competing consumers on a queue | Consumer group: **max parallelism = number of partitions** | Consumer groups |
| Throughput | Tens of thousands msgs/s per node | Millions msgs/s per cluster | High, bounded by Redis memory |
| Delivery features | Per-message ack/nack, TTL, priorities, **dead-letter exchanges**, delayed messages (plugin) | Offsets commit, idempotent producer, transactions (exactly-once within Kafka) | `XACK`, pending entries list (PEL), `XAUTOCLAIM` for stuck messages |
| Durability | Durable queues, quorum queues | Replicated partitions (replication factor) | Depends on Redis persistence (AOF/RDB) + replication; can lose recent data on failover |
| Best for | **Task queues, work distribution, complex routing, RPC** | **Event streaming, event sourcing, analytics pipelines, high-volume logs, replay** | **Lightweight streams** when you already run Redis; moderate volume |
| Node.js clients | `amqplib`, `rabbitmq-client` | `kafkajs`, `@confluentinc/kafka-javascript` | `redis` / `ioredis` |

(Also common: **AWS SQS/SNS**, **Google Pub/Sub**, **NATS JetStream**, **BullMQ** (job queue on Redis with retries/scheduling).)

### Delivery semantics

- **At-most-once:** ack before processing → messages can be lost.
- **At-least-once (the practical default):** ack **after** successful processing → messages can be **redelivered** (crash after processing but before ack). **Consumers must be idempotent.**
- **Exactly-once:** only achievable within limited boundaries (e.g., Kafka transactions for Kafka-to-Kafka). End-to-end, you achieve "**effectively once**" with **at-least-once + idempotent processing**.

### Reliable consumer checklist

1. **Ack after processing**, never before.
2. **Idempotency:** deduplicate by message ID (processed-messages table / unique constraints).
3. **Prefetch / concurrency limits** so a consumer doesn't grab more work than it can handle.
4. **Retries with backoff**, then a **dead-letter queue (DLQ)** for poison messages.
5. **Validate message schemas** and version them.
6. **Graceful shutdown:** stop consuming, finish in-flight messages, then close.
7. **Ordering:** if order matters, use a key/partition per entity and process each partition sequentially.
8. **Monitoring:** queue depth / consumer lag, processing rate, DLQ size, processing duration.

---

## How it works

```mermaid
flowchart TB
    subgraph RMQ["RabbitMQ: smart broker"]
        P1["Producer"] --> EX{{"Topic exchange<br/>order.*"}}
        EX -->|"order.placed"| Q1["queue: email"]
        EX -->|"order.*"| Q2["queue: analytics"]
        Q1 --> C1["Consumer A"]
        Q1 --> C2["Consumer B (competing)"]
        Q1 -.->|"rejected after retries"| DLQ["Dead-letter queue"]
    end
    subgraph KAFKA["Kafka: distributed log"]
        P2["Producer<br/>key = orderId"] --> T["Topic: orders"]
        T --> PA0["Partition 0: m1 m4 m7..."]
        T --> PA1["Partition 1: m2 m5 m8..."]
        PA0 --> G1["Group billing: consumer 1<br/>offset 1042"]
        PA1 --> G2["Group billing: consumer 2<br/>offset 998"]
        PA0 --> G3["Group analytics: consumer<br/>independent offset 120"]
    end
```

### How to read this diagram

- **RabbitMQ:** the exchange routes copies of each message to matching queues. Consumers on the same queue **compete** — each message goes to one of them. After ack, the message is deleted. Failed messages go to a DLQ.
- **Kafka:** messages are appended to partitions and **kept**. Each consumer group tracks its own **offset**, so billing and analytics read the same data independently, and either can **replay** from an earlier offset. Within a partition, order is preserved.

---

## Code Example

### 1. RabbitMQ consumer: prefetch, ack after processing, retries with DLQ

```javascript
// email-consumer.js
import amqp from 'amqplib';

const MAX_ATTEMPTS = 5;
const connection = await amqp.connect(process.env.AMQP_URL);
const channel = await connection.createChannel();

await channel.assertExchange('domain-events', 'topic', { durable: true });
await channel.assertExchange('dlx', 'direct', { durable: true });
await channel.assertQueue('email.dlq', { durable: true });
await channel.bindQueue('email.dlq', 'dlx', 'email');

// Retry queue: messages wait here (TTL) and then return to the main queue
await channel.assertQueue('email.retry', {
  durable: true,
  arguments: { 'x-message-ttl': 10_000, 'x-dead-letter-exchange': '', 'x-dead-letter-routing-key': 'email' },
});
await channel.assertQueue('email', { durable: true, arguments: { 'x-queue-type': 'quorum' } });
await channel.bindQueue('email', 'domain-events', 'order.placed');

await channel.prefetch(10); // at most 10 unacked messages in flight for this consumer

await channel.consume('email', async (msg) => {
  if (!msg) return;
  const attempt = (msg.properties.headers?.['x-attempt'] ?? 0) + 1;

  try {
    const event = JSON.parse(msg.content.toString());
    await processOnce(event.id, () => sendOrderConfirmation(event.data)); // idempotent
    channel.ack(msg);
  } catch (error) {
    if (attempt >= MAX_ATTEMPTS || error.permanent) {
      channel.publish('dlx', 'email', msg.content, { headers: { ...msg.properties.headers, 'x-error': error.message }, persistent: true });
    } else {
      channel.sendToQueue('email.retry', msg.content, { headers: { ...msg.properties.headers, 'x-attempt': attempt }, persistent: true });
    }
    channel.ack(msg); // original is handled: moved to retry or DLQ
  }
});
```

### 2. Kafka consumer: per-partition ordering with manual commits (kafkajs)

```javascript
// billing-consumer.js
import { Kafka } from 'kafkajs';

const kafka = new Kafka({ clientId: 'billing', brokers: process.env.KAFKA_BROKERS.split(',') });
const consumer = kafka.consumer({ groupId: 'billing-service' });

await consumer.connect();
await consumer.subscribe({ topic: 'orders', fromBeginning: false });

await consumer.run({
  autoCommit: false,
  partitionsConsumedConcurrently: 3, // partitions in parallel; messages within a partition stay ordered
  eachMessage: async ({ topic, partition, message, heartbeat }) => {
    const event = JSON.parse(message.value.toString());
    await processOnce(event.id, () => createInvoice(event.data));
    await heartbeat(); // keep group membership during long processing
    // Commit the NEXT offset to read, only after successful processing
    await consumer.commitOffsets([{ topic, partition, offset: (BigInt(message.offset) + 1n).toString() }]);
  },
});

for (const signal of ['SIGTERM', 'SIGINT']) {
  process.once(signal, async () => {
    await consumer.disconnect(); // finishes in-flight eachMessage and leaves the group cleanly
    process.exit(0);
  });
}
```

### 3. Redis Streams consumer group

```javascript
// redis-stream-consumer.js
import { createClient } from 'redis';

const redis = createClient({ url: process.env.REDIS_URL });
await redis.connect();
const STREAM = 'orders';
const GROUP = 'notifications';
const CONSUMER = `worker-${process.pid}`;

try {
  await redis.xGroupCreate(STREAM, GROUP, '$', { MKSTREAM: true });
} catch (error) {
  if (!String(error.message).includes('BUSYGROUP')) throw error; // group already exists
}

while (true) {
  const response = await redis.xReadGroup(GROUP, CONSUMER, { key: STREAM, id: '>' }, { COUNT: 10, BLOCK: 5_000 });
  for (const { messages } of response ?? []) {
    for (const { id, message } of messages) {
      await processOnce(message.eventId, () => notify(JSON.parse(message.payload)));
      await redis.xAck(STREAM, GROUP, id);
    }
  }
}
// A separate periodic task uses XAUTOCLAIM to take over messages stuck in the PEL of dead consumers.
```

### Shared idempotency helper

```javascript
// process-once.js — inbox/dedup table with a unique constraint
export async function processOnce(messageId, handler) {
  return withTransaction(async (client) => {
    const { rowCount } = await client.query(
      'INSERT INTO processed_messages (message_id, processed_at) VALUES ($1, now()) ON CONFLICT DO NOTHING',
      [messageId],
    );
    if (rowCount === 0) return; // already processed -> skip duplicate delivery
    await handler(client);       // side effects in the same transaction where possible
  });
}
```

## Code Explanation

- **RabbitMQ:** `prefetch(10)` prevents one consumer from hoarding messages. The **retry queue with TTL** delays retries (backoff) and routes messages back to the main queue via dead-lettering. After `MAX_ATTEMPTS` or a permanent error, the message goes to the **DLQ** for inspection. Quorum queues provide replicated durability.
- **Kafka:** `autoCommit: false` + committing **after** processing gives at-least-once. Committing `offset + 1` is required (the committed offset is the next one to read). `partitionsConsumedConcurrently` parallelizes across partitions while preserving per-partition order. Graceful disconnect avoids long rebalances.
- **Redis Streams:** `xReadGroup` with `>` reads new messages for this group; unacked messages stay in the **Pending Entries List** until `xAck`. `XAUTOCLAIM` recovers messages from crashed consumers.
- **`processOnce`:** inserts the message ID into a table with a **unique constraint**. If it already exists, the message is a duplicate and is skipped. Running the side effect in the **same DB transaction** guarantees "processed" is recorded if and only if the work committed. (For external side effects like emails, use provider idempotency keys too.)

---

## Real-World Example

A company used RabbitMQ for order workflows (routing, retries, DLQs, per-message acknowledgment) and Kafka for clickstream and change-data-capture events consumed by analytics, search indexing, and ML feature pipelines (high volume, replay needed). Redis Streams/BullMQ handled small internal job queues where Redis was already deployed. Choosing per use case avoided forcing one tool to do everything.

---

## Interview Tip

- Explain the **queue vs log** distinction — it's the key to comparing RabbitMQ and Kafka.
- Discuss **delivery semantics** honestly: **at-least-once + idempotent consumers**.
- Cover **ordering (partitions/keys), DLQs, retries with backoff, prefetch/concurrency, consumer lag monitoring, graceful shutdown**.
- Show you know Kafka's **parallelism limit = partition count**.
