# Apache Kafka — Complete Learning Notes (Lessons 1–7)

These notes summarize the Kafka concepts and hands-on Node.js exercises covered so far. They are written for revision and interview preparation.

---

## 1. What is Apache Kafka?

Apache Kafka is a distributed event-streaming platform used to publish, store, and process events.

Example: When a customer places an order, an application can publish an `OrderPlaced` event. Inventory, notification, and analytics services can consume that event independently.

Common use cases:
- Event-driven microservices
- Log and event collection
- Real-time analytics
- Asynchronous processing
- Data integration between services

## 2. Core Kafka Concepts

### Producer
A producer publishes events to Kafka topics.

Example: An Express order API publishes an order event.

### Consumer
A consumer reads events from a Kafka topic and processes them.

Example: An inventory service reads order events.

### Broker
A broker is a Kafka server that stores partition replicas and handles producer and consumer requests.

### Topic
A topic is a named stream of events, such as `orders`.

### Partition
A topic is split into partitions to support parallelism and scale. Each partition is an ordered log of records.

- Ordering is guaranteed within a partition, not across every partition in a topic.
- Partitions can be distributed across brokers.
- A consumer group uses partitions to divide work.

### Offset
An offset identifies a record's position within a partition. Offsets are partition-specific.

### Message key
A key helps determine which partition receives a record. Records with the same key are normally routed to the same partition while the partitioning setup remains stable.

Example: Use `orderId` as the key to keep events for a particular order together.

### Consumer group
Consumers with the same group ID cooperate to process a topic's partitions.

- Within one group, each partition is assigned to at most one active consumer at a time.
- If there are more consumers than partitions, some consumers may be idle.
- Different groups can independently consume the same topic.
- Adding or removing consumers can trigger a rebalance.

## 3. Kafka vs Redis + BullMQ

| Kafka | Redis + BullMQ |
|---|---|
| Event streaming and durable event logs | Background job queue and job processing |
| Events are retained according to topic retention settings | Jobs have queue-specific lifecycle and retention settings |
| Multiple consumer groups can independently read events | Jobs are generally claimed and processed by workers in a queue |
| Useful for event-driven systems and replay | Useful for background jobs, retries, scheduling, and job progress |

Choose based on the problem. They can also be used together.

## 4. Local Setup

Prerequisites:
- Docker Desktop
- Node.js and npm
- VS Code
- Postman (for API testing)

Start a local Kafka container using the command used in our lesson:

```powershell
docker run --name kafka-local -p 9092:9092 -d apache/kafka:4.3.1
```

Useful Docker commands:

```powershell
docker ps
docker logs -f kafka-local
docker stop kafka-local
docker start kafka-local
```

Create the project:

```powershell
mkdir kafka-demo
cd kafka-demo
npm init -y
npm install kafkajs
```

For the Express API lesson, install Express:

```powershell
npm install express
```

Set `"type": "module"` in `package.json` to use ES module imports.

Example structure:

```text
kafka-demo/
├── package.json
├── kafka.js
├── admin.js
├── producer.js
├── consumer.js
├── server.js
├── inventory-consumer.js
├── notification-consumer.js
└── analytics-consumer.js
```

## 5. Shared Kafka Configuration — `kafka.js`

```javascript
import { Kafka } from "kafkajs";

export const kafka = new Kafka({
  clientId: "kafka-learning-app",
  brokers: ["localhost:9092"],
});
```

- `clientId` identifies the application to Kafka.
- `brokers` lists bootstrap broker addresses.
- The address must be reachable from where Node.js runs.

## 6. Create Topics — `admin.js`

```javascript
import { kafka } from "./kafka.js";

const admin = kafka.admin();

async function createTopics() {
  try {
    await admin.connect();

    await admin.createTopics({
      waitForLeaders: true,
      topics: [
        {
          topic: "orders",
          numPartitions: 1,
          replicationFactor: 1,
        },
        {
          topic: "orders.DLT",
          numPartitions: 1,
          replicationFactor: 1,
        },
        {
          topic: "orders-parallel",
          numPartitions: 3,
          replicationFactor: 1,
        },
      ],
    });

    console.log("Topics created or already existed.");
  } catch (error) {
    console.error("Topic creation failed:", error);
    process.exitCode = 1;
  } finally {
    await admin.disconnect();
  }
}

createTopics();
```

Run:

```powershell
node admin.js
```

Important: Creating a topic that already exists does not change its partition count or replication factor. Use a new topic name or explicitly alter the topic when you need to change its configuration.

The local cluster has one broker, so the examples use replication factor `1`. Multi-broker replication cannot be demonstrated with this setup.

## 7. Publish an Event — `producer.js`

```javascript
import { kafka } from "./kafka.js";

const producer = kafka.producer();

async function sendOrder() {
  const order = {
    eventType: "OrderPlaced",
    orderId: "ORD-501",
    userId: "USER-101",
    amount: 2499,
    timestamp: new Date().toISOString(),
  };

  try {
    await producer.connect();

    const result = await producer.send({
      topic: "orders",
      acks: -1,
      messages: [
        {
          key: order.orderId,
          value: JSON.stringify(order),
        },
      ],
    });

    console.log("Order event published.");
    console.log("Kafka result:", result);
    console.log("Event:", order);
  } catch (error) {
    console.error("Failed to publish event:", error);
    process.exitCode = 1;
  } finally {
    await producer.disconnect();
  }
}

sendOrder();
```

Run:

```powershell
node producer.js
```

- `key` is used for partition selection.
- `value` contains the event payload.
- JSON is serialized using `JSON.stringify`.
- `acks: -1` requests acknowledgement from all in-sync replicas. It is commonly written as `acks: "all"` in Kafka configuration documentation, while KafkaJS uses `-1`.
- Stronger acknowledgement does not, by itself, guarantee that data can never be lost.

## 8. Consume Events — `consumer.js`

```javascript
import { kafka } from "./kafka.js";

const consumer = kafka.consumer({
  groupId: "order-consumer-group",
});

async function startConsumer() {
  try {
    await consumer.connect();

    await consumer.subscribe({
      topic: "orders",
      fromBeginning: true,
    });

    console.log("Waiting for order events...");

    await consumer.run({
      eachMessage: async ({ topic, partition, message }) => {
        const order = JSON.parse(message.value.toString());

        console.log("Event received");
        console.log("Topic:", topic);
        console.log("Partition:", partition);
        console.log("Offset:", message.offset);
        console.log("Key:", message.key?.toString());
        console.log("Order:", order);
      },
    });
  } catch (error) {
    console.error("Consumer error:", error);
    process.exitCode = 1;
  }
}

process.once("SIGINT", async () => {
  await consumer.disconnect();
  process.exit(0);
});

startConsumer();
```

Run in one terminal:

```powershell
node consumer.js
```

Then run `node producer.js` in another terminal.

Important: `fromBeginning: true` means to start at the beginning if the consumer group has no valid committed offset. It does not force a replay every time the consumer restarts.

## 9. Partitions, Keys, and Parallelism

Example topic with three partitions:

```javascript
await admin.createTopics({
  waitForLeaders: true,
  topics: [
    {
      topic: "orders-parallel",
      numPartitions: 3,
      replicationFactor: 1,
    },
  ],
});
```

Publish records with keys:

```javascript
await producer.send({
  topic: "orders-parallel",
  messages: [
    {
      key: "ORD-101",
      value: JSON.stringify({
        eventType: "OrderPlaced",
        orderId: "ORD-101",
      }),
    },
    {
      key: "ORD-102",
      value: JSON.stringify({
        eventType: "OrderPlaced",
        orderId: "ORD-102",
      }),
    },
    {
      key: "ORD-101",
      value: JSON.stringify({
        eventType: "PaymentCompleted",
        orderId: "ORD-101",
      }),
    },
  ],
});
```

Subscribe to `orders-parallel` in the consumer.

Key takeaways:
- Three partitions can allow up to three consumers in a group to actively process separate partitions at once.
- A fourth consumer in that group may remain idle if there are only three partitions.
- A key helps keep related events on the same partition, preserving their partition order.
- Increasing partition count can affect future key-to-partition mapping.

## 10. Offsets and Commits

An offset represents a record's position in a partition.

A consumer commit records its progress so it can resume later.

### Automatic commits
KafkaJS's consumer uses automatic offset commits by default. This is convenient for learning, but production code must understand how processing failures and commits interact.

### Manual commits
Manual commits let the application decide when to commit offsets, but the application becomes responsible for safe offset management.

### Crash scenarios
- Crash before processing: the event may be processed after restart.
- Processing succeeds but the offset is not committed: the event may be processed again.
- Offset is committed before business processing is safely completed: work may be skipped after a crash.

The database operation and Kafka offset commit are not automatically one atomic transaction.

## 11. Delivery Guarantees

| Guarantee | Meaning | Trade-off |
|---|---|---|
| At-most-once | An event is processed zero or one time | Work can be lost |
| At-least-once | An event is processed one or more times | Duplicates are possible |
| Exactly-once | Processing takes effect once within a defined supported boundary | Requires appropriate design and configuration |

A practical backend pattern is at-least-once processing plus idempotent business operations.

### Idempotency
An operation is idempotent if repeating it has the same intended effect as performing it once.

For example, enforce a unique `orderId` or use an event ID in a deduplication table so a duplicate event does not create a duplicate order.

## 12. Retry and Dead-Letter Topic (DLT)

A retry attempts to process a failed event again. Backoff adds a wait between attempts. A dead-letter topic stores messages that remain unprocessable after the retry policy.

Example flow:

```text
orders topic
    |
    v
consumer -- retry 1 --> retry 2 --> retry 3
    |                                |
    | success                        | failure
    v                                v
complete                         orders.DLT
```

A simple backoff pattern:

```javascript
const sleep = (ms) =>
  new Promise((resolve) => setTimeout(resolve, ms));

for (let attempt = 1; attempt <= 3; attempt++) {
  try {
    await processOrder(order);
    break;
  } catch (error) {
    if (attempt === 3) {
      throw error;
    }

    await sleep(1000 * attempt);
  }
}
```

For a DLT, publish useful diagnostic information:
- Original topic
- Original partition and offset
- Original event or payload
- Error reason
- Failure timestamp
- Event ID or business key

Production considerations:
- Distinguish temporary errors (e.g., transient database outage) from permanent errors (e.g., invalid payload).
- Make retry and DLT handling idempotent.
- Publishing to a DLT and committing the original offset are not automatically atomic.
- In-partition retry delays block processing of later messages in that partition. Separate retry topics or other retry strategies may be appropriate at scale.
- Avoid infinite retry loops.

## 13. Producer Acknowledgements (`acks`)

| Setting | Behavior |
|---|---|
| `acks: 0` | Producer does not wait for broker acknowledgement |
| `acks: 1` | Leader acknowledges the write |
| `acks: -1` | Wait for all in-sync replicas to acknowledge, subject to Kafka's replication rules |

The `acks` setting controls confirmation requirements. It is not a substitute for replication or sensible broker configuration.

## 14. Replication and Broker Failures

A partition has a leader replica and may have follower replicas.

- Producers write to the leader.
- Followers replicate the partition log.
- An eligible in-sync replica can become leader if the current leader fails.
- Failover requires a suitable replica and functioning cluster coordination.
- A single-broker cluster with replication factor `1` cannot demonstrate replica failover.

### Replication factor
Replication factor `3` means three copies of each partition are configured, typically spread across brokers.

### `min.insync.replicas`
When using `acks: -1`, this setting defines the minimum number of in-sync replicas required for a write to be accepted.

Example:

```text
replication.factor = 3
min.insync.replicas = 2
acks = -1
```

This setup requires at least two in-sync replicas for the write. If the requirement is not met, the write can fail rather than accept insufficiently replicated data.

## 15. Event-Driven Order System

Architecture:

```text
Client
  |
  v
Express Order API
  |
  v
Kafka topic: orders
  |
  +--> inventory-service
  |
  +--> notification-service
  |
  +--> analytics-service
```

Each consumer group independently receives order events.

### `server.js` — Express API

This learning example validates basic fields and publishes an event. It does not persist the order in a database or reserve inventory.

```javascript
import express from "express";
import { randomUUID } from "node:crypto";
import { kafka } from "./kafka.js";

const app = express();
app.use(express.json());

const producer = kafka.producer();

app.post("/orders", async (req, res) => {
  try {
    const { userId, productId, quantity, amount } = req.body;

    if (
      !userId ||
      !productId ||
      !Number.isInteger(quantity) ||
      quantity <= 0 ||
      typeof amount !== "number" ||
      !Number.isFinite(amount) ||
      amount <= 0
    ) {
      return res.status(400).json({
        message: "Invalid order details",
      });
    }

    const order = {
      eventId: randomUUID(),
      eventType: "OrderPlaced",
      orderId: randomUUID(),
      userId,
      productId,
      quantity,
      amount,
      createdAt: new Date().toISOString(),
    };

    await producer.send({
      topic: "orders",
      acks: -1,
      messages: [
        {
          key: order.orderId,
          value: JSON.stringify(order),
        },
      ],
    });

    return res.status(202).json({
      message: "Order event published",
      order,
    });
  } catch (error) {
    console.error("Failed to publish order:", error);

    return res.status(500).json({
      message: "Could not publish order event",
    });
  }
});

async function startServer() {
  await producer.connect();

  app.listen(3000, () => {
    console.log("Order API running on http://localhost:3000");
  });
}

startServer().catch((error) => {
  console.error("Server startup failed:", error);
  process.exitCode = 1;
});
```

### Consumer groups for each service

Use different group IDs:

```javascript
// Inventory service
kafka.consumer({ groupId: "inventory-service" });

// Notification service
kafka.consumer({ groupId: "notification-service" });

// Analytics service
kafka.consumer({ groupId: "analytics-service" });
```

Each service subscribes to the `orders` topic and processes the event type it understands.

Example Postman request:

- Method: `POST`
- URL: `http://localhost:3000/orders`
- Body → raw → JSON:

```json
{
  "userId": "USER-101",
  "productId": "PRODUCT-501",
  "quantity": 2,
  "amount": 2499
}
```

A `202 Accepted` response means the event was published successfully according to the producer's acknowledgement configuration. It does not mean every downstream service has finished its work.

## 16. Production Improvements to Learn Next

Before calling this a production-ready order system, add:
- Database persistence and order state management
- Inventory validation and concurrency-safe stock reservation
- Idempotent consumers and duplicate detection
- Retry policy and dead-letter handling
- Graceful shutdown and connection lifecycle management
- Logging, metrics, alerting, and consumer-lag monitoring
- An outbox pattern or another strategy to coordinate database writes with event publication
- Authentication, authorization, schema validation, and secure configuration

## 17. Interview Questions

1. What is Apache Kafka?
2. What is the difference between a producer and a consumer?
3. What is a topic?
4. What is a partition, and why does Kafka use partitions?
5. What is an offset?
6. What is a consumer group?
7. How do message keys affect partitioning?
8. What happens when a consumer crashes?
9. What is the difference between automatic and manual offset commits?
10. Explain at-most-once, at-least-once, and exactly-once delivery.
11. What is idempotent processing?
12. What is a dead-letter topic?
13. What does `acks` control?
14. What are replication factor and `min.insync.replicas`?
15. How can Kafka support an event-driven microservice architecture?
16. Why are separate consumer groups used for inventory, notifications, and analytics?
17. Why does publishing an event not mean the full business workflow has completed?
18. What is the database-plus-Kafka dual-write problem?

## 18. Practice Checklist

- [ ] Start Kafka using Docker.
- [ ] Create topics using the Kafka admin client.
- [ ] Publish an event from the producer.
- [ ] Read events from the consumer.
- [ ] Observe partition and offset values.
- [ ] Publish messages with the same key.
- [ ] Run multiple consumers in one group.
- [ ] Run consumers with different group IDs.
- [ ] Observe consumer restart behavior.
- [ ] Implement bounded retries.
- [ ] Send failed events to a DLT.
- [ ] Configure producer acknowledgements.
- [ ] Run the Express order API.
- [ ] Verify the same event is seen by inventory, notification, and analytics consumer groups.
- [ ] Explain the limitations of the demo and how you would improve it for production.

---

## Quick Revision

- **Producer:** Publishes events.
- **Consumer:** Reads and processes events.
- **Broker:** Kafka server.
- **Topic:** Named event stream.
- **Partition:** Ordered log that enables parallelism.
- **Offset:** Record position within a partition.
- **Key:** Helps choose a partition and keep related events together.
- **Consumer group:** Coordinates consumers sharing work.
- **Commit:** Saves consumer progress.
- **Retry:** Tries processing again.
- **DLT:** Stores events that cannot be processed under the retry policy.
- **`acks`:** Controls producer acknowledgement requirements.
- **Replication:** Keeps copies of partitions on brokers.
- **Idempotency:** Prevents duplicate processing from causing repeated business effects.
- **Event-driven architecture:** Services communicate through events rather than requiring every service to be called directly.
