# Real-Time Backend Systems

## 1. What is a Real-Time Backend System?

A real-time backend system is a backend that can **push updates to clients as soon as an event happens**, instead of making the client repeatedly ask for updates.

### Normal Request-Response

    Client
       ↓
    GET /messages
       ↓
    Server
       ↓
    Response

If the client wants new messages, it has to request again.

### Real-Time System

    Client A
       ↕
    Real-Time Server
       ↕
    Client B

When Client A sends a message:

    Client A
       ↓
    Server
       ↓
    Client B receives message immediately

The server pushes the update to Client B.

---

# 2. Real-Time vs Traditional HTTP

## Traditional HTTP

The client usually starts the communication.

    Client → Request
    Server → Response

Example:

    GET /notifications

The client asks:

    "Do I have any new notifications?"

---

## Real-Time

The connection can remain open and the server can send events when something happens.

    Client ←→ Server

Example:

    New notification created
          ↓
    Server pushes notification
          ↓
    Client receives it immediately

---

# 3. Where Real-Time Systems Are Used

Common examples:

- Chat applications
- Online gaming
- Live notifications
- Live sports scores
- Stock/crypto price updates
- Collaborative editors
- Delivery tracking
- Ride tracking
- Online auctions
- Live dashboards
- Customer support
- Multiplayer applications
- Presence systems
- Typing indicators
- Live order status

---

# 4. Main Technologies for Real-Time Communication

Common approaches include:

1. WebSockets
2. Server-Sent Events (SSE)
3. Long Polling
4. Short Polling
5. WebRTC
6. Streaming technologies

The most important backend technology to understand is:

**WebSockets**

---

# 5. Short Polling

Polling means the client repeatedly asks the server for updates.

Example:

    Client → GET /messages
    Server → No new messages

    Wait 5 seconds

    Client → GET /messages
    Server → No new messages

    Wait 5 seconds

    Client → GET /messages
    Server → New message

### Problems

- Many unnecessary requests
- Increased server load
- Higher network usage
- Updates may be delayed
- Poor scalability at high traffic

---

# 6. Long Polling

Long polling improves traditional polling.

The client sends a request:

    Client → GET /messages

Instead of immediately responding, the server keeps the request open until:

- New data becomes available
- Timeout occurs
- Connection closes

Example:

    Client
       ↓
    GET /messages
       ↓
    Server waits
       ↓
    New message arrives
       ↓
    Server responds
       ↓
    Client receives message

Then the client sends another request.

Long polling can provide near-real-time behavior without WebSockets.

---

# 7. Server-Sent Events (SSE)

SSE allows the server to continuously send events to the client over an HTTP connection.

Communication is primarily one-way:

    Server
       ↓
       ↓
       ↓
    Client

The server can push updates.

Example:

    Server → New notification
    Server → Order status changed
    Server → New price
    Server → System event

The client does not use the same SSE connection to send messages back.

For client-to-server communication, normal HTTP requests can be used.

---

# 8. WebSockets

WebSocket provides a persistent, two-way communication channel.

    Client
       ↕
    WebSocket
       ↕
    Server

Both sides can send messages at any time.

### Example

    Client → "Hello"
    Server → "Hi"

    Server → "New message"
    Client → "Received"

The server doesn't need to wait for a new HTTP request before sending an update.

---

# 9. WebSocket Connection Lifecycle

A typical WebSocket lifecycle:

    Client
       ↓
    HTTP Upgrade Request
       ↓
    Server accepts
       ↓
    WebSocket connection established
       ↓
    Messages exchanged
       ↓
    Connection closed

---

# 10. WebSocket Handshake

WebSockets typically begin with an HTTP request.

Conceptually:

    Client
       ↓
    HTTP Upgrade Request
       ↓
    Server
       ↓
    101 Switching Protocols
       ↓
    WebSocket Connection

After the upgrade, communication happens through the WebSocket protocol.

---

# 11. WebSocket Communication

Once connected:

    Client ─────────→ Server
          message

    Server ─────────→ Client
          message

Either side can send data.

This is called **full-duplex communication**.

---

# 12. Full-Duplex Communication

Full-duplex means both sides can communicate independently.

    Client ─────────→ Server
    Client ←───────── Server

The client doesn't have to wait for the server to finish before sending another message.

This makes WebSockets suitable for:

- Chat
- Gaming
- Collaborative applications
- Live updates

---

# 13. WebSocket vs HTTP

| HTTP | WebSocket |
|---|---|
| Request-response model | Persistent connection |
| Client usually initiates requests | Both sides can send messages |
| Connection may be short-lived | Connection remains open |
| Good for REST APIs | Good for real-time communication |
| Server doesn't normally push unsolicited responses | Server can push events |
| Simple request/response | Full-duplex communication |

---

# 14. WebSocket vs SSE

| WebSocket | SSE |
|---|---|
| Two-way communication | Primarily server → client |
| Full duplex | One-way stream |
| Good for chat | Good for notifications/live feeds |
| More flexible | Simpler for server push |
| Supports binary data | Primarily text/event streams |
| More complex | Built on HTTP |

### Example

Use WebSocket for:

    Chat application

Use SSE for:

    Live notification feed

---

# 15. WebSocket vs Polling

### Polling

    Client → Request
    Server → Response

    Client → Request
    Server → Response

    Client → Request
    Server → Response

### WebSocket

    Client ←→ Server

    Message
    Message
    Message
    Message

The persistent connection avoids repeatedly creating HTTP requests just to check for updates.

---

# 16. Real-Time Chat Architecture

Example:

    User A
       ↓
    WebSocket
       ↓
    Backend
       ↓
    WebSocket
       ↓
    User B

When User A sends:

    "Hello"

The server receives the message and sends it to User B.

---

# 17. Real-Time Chat with Database

A production chat system usually needs persistent storage.

Example:

    User A
       ↓
    WebSocket Server
       ↓
    Validate message
       ↓
    Save message to DB
       ↓
    Publish event
       ↓
    User B receives message

Why save to DB?

Because if User B disconnects, the message should still exist.

When User B reconnects:

    User B
       ↓
    Fetch missed messages
       ↓
    Database
       ↓
    Display messages

---

# 18. Real-Time Events

Real-time systems are often event-driven.

Example events:

    message.created
    message.read
    user.online
    user.offline
    order.created
    order.status_changed
    payment.completed
    notification.created

The backend reacts to these events and sends updates to connected clients.

---

# 19. Event-Driven Architecture

A real-time system can use:

    Event Producer
          ↓
       Event
          ↓
    Message Broker
          ↓
    Consumers
          ↓
    WebSocket Servers
          ↓
    Connected Clients

Technologies commonly used for messaging include:

- Redis Pub/Sub
- Redis Streams
- RabbitMQ
- Kafka
- Cloud messaging services

---

# 20. Why Message Brokers Are Needed

Suppose you have multiple WebSocket servers:

    Load Balancer
       ↓
    ┌──────┬──────┬──────┐
    ↓      ↓      ↓
    WS1    WS2    WS3

User A is connected to WS1.

User B is connected to WS3.

User A sends:

    "Hello"

WS1 needs to notify WS3.

A message broker can distribute the event:

    WS1
      ↓
    Broker
      ↓
    WS3
      ↓
    User B

This is extremely important when scaling real-time systems horizontally.

---

# 21. Redis Pub/Sub Example

Conceptually:

    WebSocket Server 1
            ↓
         PUBLISH
            ↓
        Redis Pub/Sub
            ↓
        SUBSCRIBE
            ↓
    WebSocket Server 2
            ↓
          Client

This allows different server instances to communicate.

---

# 22. Sticky Sessions

Sticky sessions mean a load balancer consistently routes a client to the same backend server.

Example:

    User A
       ↓
    Load Balancer
       ↓
    Server 1

Future connections from User A may continue going to Server 1.

This can simplify some stateful WebSocket architectures.

However, sticky sessions alone don't solve cross-server communication.

For scalable systems, shared state/event infrastructure is often still required.

---

# 23. Horizontal Scaling of WebSocket Servers

Suppose one server supports:

    50,000 connections

You need more capacity.

You can deploy:

    Load Balancer
         ↓
    ┌────┬────┬────┬────┐
    ↓    ↓    ↓    ↓
    WS1  WS2  WS3  WS4

Each server maintains its own connected clients.

A shared broker can distribute events between servers.

---

# 24. Connection Management

A real-time backend must track connections.

Conceptually:

    User ID → WebSocket Connection

Example:

    user123 → connection_abc
    user456 → connection_xyz

When a message arrives:

    Send to user456

The server finds the active connection associated with that user.

---

# 25. Presence System

Presence means knowing whether a user is:

- Online
- Offline
- Away
- Typing
- Active

Example:

    User A → Online

When connection is established:

    user.online

When connection closes:

    user.offline

For multiple servers, presence may be stored in a shared system such as Redis.

---

# 26. Typing Indicator

Chat application:

    User A → starts typing
              ↓
         typing.start
              ↓
            Server
              ↓
            User B

User B sees:

    "User A is typing..."

When User A stops:

    typing.stop

Usually these events don't need permanent database storage.

---

# 27. Heartbeat / Ping-Pong

Real-time connections can silently disappear because of:

- Network failures
- Device sleep
- Wi-Fi changes
- Proxy timeouts
- Server failures

Therefore, systems often use heartbeats.

Example:

    Server → Ping
    Client → Pong

If the client stops responding:

    Server
       ↓
    Detect dead connection
       ↓
    Close connection
       ↓
    Remove presence state

---

# 28. Reconnection

Real-time connections can fail.

Example:

    Client
       ↓
    WebSocket connected
       ↓
    Network failure
       ↓
    Connection lost
       ↓
    Reconnect
       ↓
    Connected

The client should usually implement automatic reconnection with backoff.

---

# 29. Exponential Backoff

Don't reconnect continuously:

    Retry
    Retry
    Retry
    Retry
    Retry

Instead:

    Attempt 1 → 1 sec
    Attempt 2 → 2 sec
    Attempt 3 → 4 sec
    Attempt 4 → 8 sec
    Attempt 5 → 16 sec

Usually a maximum delay and random jitter are also added.

This prevents thousands of clients from reconnecting simultaneously.

---

# 30. Message Ordering

Real-time systems sometimes need messages to arrive in the correct order.

Example:

    Message 1 → "Hello"
    Message 2 → "How are you?"
    Message 3 → "Today?"

The client should not display:

    Message 2
    Message 1
    Message 3

Possible solutions:

- Sequence numbers
- Timestamps
- Server-assigned message IDs
- Ordered queues
- Per-user/per-room ordering

---

# 31. Message IDs

Every message should often have a unique identifier.

Example:

    messageId = msg_12345

This helps with:

- Deduplication
- Tracking
- Retries
- Acknowledgments
- Synchronization

---

# 32. Message Acknowledgment

A client may acknowledge receiving a message.

Example:

    Server → Message #101
    Client → ACK #101

If the server doesn't receive the acknowledgment, it may retry depending on the system's delivery guarantees.

---

# 33. Delivery Guarantees

Real-time systems commonly discuss:

### At-most-once

Message may be lost, but won't intentionally be delivered multiple times.

### At-least-once

Message should be delivered, but duplicates may occur.

### Exactly-once

The system attempts to process an operation exactly once.

Exactly-once semantics are difficult in distributed systems.

Therefore, many production systems use:

    At-least-once delivery
          +
    Idempotent processing

---

# 34. Idempotency in Real-Time Systems

Suppose:

    Message #123

is received twice.

Without protection:

    Display message
    Display message again

With message ID tracking:

    Message #123 → Already processed
                    ↓
                  Ignore duplicate

This prevents duplicate processing.

---

# 35. Rooms / Channels

Chat systems often organize connections into rooms.

Example:

    Room: cricket
        ├── User A
        ├── User B
        └── User C

When an event occurs:

    Server → Broadcast to cricket room

Only users subscribed to that room receive the event.

Common use cases:

- Group chats
- Live sports rooms
- Multiplayer games
- Collaboration
- Support channels

---

# 36. Broadcasting

Broadcasting means sending an event to multiple connected clients.

Example:

    New announcement
          ↓
    WebSocket Server
          ↓
    ┌─────┼─────┐
    ↓     ↓     ↓
    A     B     C

All connected clients receive the event.

---

# 37. Unicast vs Broadcast vs Multicast

### Unicast

One sender → One receiver

    Server → User A

### Broadcast

One sender → All relevant clients

    Server → A
           → B
           → C

### Multicast / Room Broadcast

One sender → Specific group

    Server → Room 1
             ├── A
             ├── B
             └── C

---

# 38. Security in Real-Time Systems

Real-time connections must also be authenticated and authorized.

Common mechanisms:

- Access tokens
- Secure cookies
- Session authentication
- TLS/WSS
- Authorization checks
- Rate limiting
- Input validation
- Origin validation
- Connection limits

Never assume that establishing a WebSocket connection means the user is authorized to access every room or event.

---

# 39. Authentication

Example:

    Client
       ↓
    Connect with authentication
       ↓
    Server validates token
       ↓
    Connection accepted
       ↓
    User identified

The server can associate:

    connection → user ID

---

# 40. Authorization

Authentication answers:

    "Who are you?"

Authorization answers:

    "What are you allowed to do?"

Example:

    User A is authenticated.

But:

    User A cannot join Admin Room.

The server must check authorization before allowing the action.

---

# 41. Rate Limiting Real-Time Connections

A malicious client could send:

    100,000 messages/second

This can overload the server.

Use limits such as:

    Maximum connections per user/IP
    Maximum messages per second
    Maximum message size
    Maximum room subscriptions

---

# 42. Message Size Limits

Never allow unlimited message sizes.

Example:

    Maximum message = 64 KB

This protects against:

- Memory exhaustion
- Network abuse
- Large payload attacks

---

# 43. Backpressure in Real-Time Systems

Suppose the server sends events faster than the client can process them.

    Server
       ↓
    10,000 events/sec
       ↓
    Client
       ↓
    Can process 1,000 events/sec

The client falls behind.

Possible solutions:

- Buffering
- Dropping non-critical events
- Rate limiting
- Batching
- Client-side throttling
- Event compression
- Snapshot + incremental updates

---

# 44. Example: Live Dashboard

Suppose a dashboard receives:

    CPU usage
    Memory usage
    Requests/sec
    Error rate

Sending every tiny change can be expensive.

Instead:

    Collect metrics
         ↓
    Aggregate
         ↓
    Send update every 1 second
         ↓
    Dashboard

This reduces unnecessary traffic.

---

# 45. Throttling vs Debouncing

These techniques are useful in real-time applications.

### Throttling

Limit how frequently an event is processed.

Example:

    Mouse events
    ↓
    Process maximum once every 100ms

### Debouncing

Wait until events stop for a period of time.

Example:

    User typing
       ↓
    t
    ty
    typ
    type
       ↓
    User stops
       ↓
    Send event

---

# 46. Real-Time Order Tracking

Example:

    Customer
       ↓
    WebSocket
       ↓
    Backend
       ↓
    Order Service
       ↓
    Driver Service
       ↓
    Event
       ↓
    WebSocket
       ↓
    Customer

Events:

    order_confirmed
    order_packed
    driver_assigned
    picked_up
    out_for_delivery
    delivered

The customer sees updates immediately.

---

# 47. Real-Time Notification Architecture

Example:

    Business Event
         ↓
    Notification Service
         ↓
    Message Broker
         ↓
    Real-Time Server
         ↓
    Connected Client

Example:

    Payment completed
         ↓
    notification.created
         ↓
    WebSocket server
         ↓
    User receives:
    "Payment successful"

---

# 48. Real-Time System Architecture

A scalable architecture can look like:

    Client
       ↓
    Load Balancer
       ↓
    WebSocket Servers
       ↓
    ┌───────────────┐
    │               │
    ↓               ↓
    Redis / Broker  Database
    │
    ↓
    Event Consumers
    │
    ↓
    Other Services

Each component has a different responsibility.

---

# 49. Database vs Real-Time Connection

Don't use the WebSocket connection as your database.

WebSocket is a communication channel.

Database is persistent storage.

Example:

    WebSocket
       ↓
    Real-time message delivery

    Database
       ↓
    Message history

A production chat system usually needs both.

---

# 50. WebSocket Connection vs HTTP Request

### HTTP

    Request
       ↓
    Response
       ↓
    Usually complete

### WebSocket

    Connect
       ↓
    Keep connection open
       ↓
    Message
       ↓
    Message
       ↓
    Message
       ↓
    Disconnect

---

# 51. Failure Handling

Real-time systems must handle:

- Server crash
- Network failure
- Client disconnect
- Broker failure
- Database failure
- Duplicate events
- Out-of-order events
- Reconnection
- Message loss

A good design assumes failures will happen.

---

# 52. Reconnection + Missed Events

Suppose:

    User connected
        ↓
    Received messages 1-100
        ↓
    Connection lost
        ↓
    Messages 101-110 arrive
        ↓
    User reconnects

The client needs a way to recover messages 101-110.

One approach:

    Client sends:
    lastReceivedMessageId = 100

Server responds:

    Messages 101-110

This is called **catch-up / replay** behavior.

---

# 53. Snapshot + Events

For some systems, replaying thousands of events isn't efficient.

Instead:

    Current Snapshot
          +
    Recent Events

Example:

    Snapshot → Current account state
    Events   → Changes after snapshot

The client reconstructs the latest state.

This pattern is useful for large real-time systems.

---

# 54. Real-Time System Observability

Monitor:

- Active connections
- Connection rate
- Disconnection rate
- Messages/sec
- Message latency
- Event processing latency
- Queue size
- Failed messages
- Retry count
- CPU usage
- Memory usage
- Network bandwidth
- Broker health

Important latency metrics:

    p50
    p95
    p99

---

# 55. Important Real-Time Metrics

### Connection Metrics

    Active connections
    New connections/sec
    Disconnects/sec

### Message Metrics

    Messages/sec
    Failed messages
    Duplicate messages

### Latency

    Event creation
         ↓
    Server processing
         ↓
    Client receives event

Measure the total delay.

---

# 56. Real-Time Backend Technologies

Common technologies include:

### WebSockets

Two-way real-time communication.

### Socket.IO

A higher-level real-time library built around WebSocket and fallback mechanisms.

### SSE

Server-to-client event streaming.

### Redis Pub/Sub

Fast event distribution between backend instances.

### Redis Streams

Persistent stream-like event processing.

### RabbitMQ

Message broker commonly used for reliable asynchronous messaging.

### Kafka

Distributed event streaming platform designed for high-throughput event streams.

---

# 57. WebSocket vs Socket.IO

WebSocket is a communication protocol.

Socket.IO is a library/framework that provides higher-level real-time features.

Socket.IO can provide features such as:

- Rooms
- Events
- Reconnection
- Acknowledgments
- Broadcasting

Mental model:

    WebSocket
       ↓
    Low-level communication protocol

    Socket.IO
       ↓
    Higher-level real-time framework/library

---

# 58. When Should You Use WebSockets?

Good use cases:

- Chat
- Multiplayer games
- Collaborative editing
- Live dashboards
- Real-time tracking
- Live auctions
- Typing indicators
- Presence

Avoid WebSockets when a normal REST API is sufficient.

For example:

    GET /products

doesn't require a WebSocket simply because WebSockets exist.

Choose the communication mechanism based on the requirements.

---

# 59. When Should You Use SSE?

SSE can be a good choice when:

- Data mainly flows server → client
- Client doesn't need bidirectional real-time messaging
- You want a relatively simple HTTP-based stream

Examples:

- Notifications
- Live logs
- Progress updates
- Live dashboards
- Server-generated events

---

# 60. When Should You Use Polling?

Polling can be appropriate when:

- Updates are infrequent
- Real-time latency is not critical
- Simplicity is more important
- Infrastructure doesn't support persistent connections
- A periodic refresh is sufficient

Example:

    Check job status every 10 seconds

You don't necessarily need WebSockets for this.

---

# 61. Real-Time Backend Design Example: Chat App

Requirements:

- One-to-one chat
- Group chat
- Online/offline status
- Typing indicator
- Message history
- Reconnection

Architecture:

    Mobile/Web Client
          ↓
    Load Balancer
          ↓
    WebSocket Servers
       ↓       ↓
      Redis   Database
       ↓
    Message Events

Flow:

    1. User connects.
    2. Server authenticates the user.
    3. Server records the connection.
    4. User sends message.
    5. Server validates message.
    6. Message is stored in database.
    7. Event is published.
    8. Relevant WebSocket server receives event.
    9. Recipient receives message.
    10. Client sends acknowledgment.
    11. Message status can be updated.

---

# 62. Real-Time System Design Checklist

When designing a real-time backend, ask:

### Communication

    Do we need:
    REST?
    WebSocket?
    SSE?
    Polling?

### Connections

    How many simultaneous connections?

### Scaling

    Can multiple WebSocket servers run?

### State

    Where is connection/presence state stored?

### Messaging

    Do we need Redis/Kafka/RabbitMQ?

### Persistence

    Which events need to be stored?

### Reliability

    What happens if connection is lost?

### Ordering

    Does event ordering matter?

### Delivery

    At-most-once?
    At-least-once?

### Security

    Who can connect?
    Who can receive each event?

### Performance

    How many messages/sec?

### Recovery

    How does a client catch up after reconnecting?

### Monitoring

    How do we detect latency or connection problems?

---

# 63. Common Mistakes

### Mistake 1

Using WebSockets for everything.

Not every feature requires real-time communication.

---

### Mistake 2

Storing important data only in memory.

If the server restarts, the data disappears.

Persistent data should be stored appropriately.

---

### Mistake 3

Assuming WebSocket connections never fail.

Networks fail.

Always design reconnection and recovery.

---

### Mistake 4

Ignoring duplicate messages.

Retries can create duplicates.

Use message IDs and idempotent processing when required.

---

### Mistake 5

Ignoring scaling.

One WebSocket server may work during development but fail under large connection counts.

---

### Mistake 6

Ignoring backpressure.

A fast producer can overwhelm a slow client.

---

### Mistake 7

No authentication/authorization.

A connected client should not automatically have access to every event or room.

---

# 64. Interview Questions

### Beginner

1. What is a real-time backend system?
2. What is the difference between polling and WebSockets?
3. What is WebSocket?
4. What is SSE?
5. What is a persistent connection?
6. What is full-duplex communication?
7. Where are WebSockets used?
8. What is the WebSocket handshake?

### Intermediate

9. WebSocket vs HTTP?
10. WebSocket vs SSE?
11. WebSocket vs Socket.IO?
12. How does reconnection work?
13. What is heartbeat/ping-pong?
14. What is a race condition?
15. How do you prevent duplicate messages?
16. What is message ordering?
17. What is backpressure?
18. How do you authenticate a WebSocket connection?
19. How do you implement presence?
20. What are rooms?

### Advanced

21. How would you scale WebSockets horizontally?
22. Why would you use Redis Pub/Sub?
23. How would multiple WebSocket servers communicate?
24. How would you handle reconnection and missed messages?
25. How would you guarantee message ordering?
26. How would you handle duplicate events?
27. At-most-once vs at-least-once delivery?
28. How would you design a WhatsApp-like chat backend?
29. How would you design live order tracking?
30. How would you handle 1 million concurrent connections?
31. How would you monitor a real-time system?
32. How would you handle broker failure?
33. How would you handle backpressure?
34. How would you design real-time notifications across multiple servers?

---

# 65. Quick Revision

    Real-Time Backend
    → Server can push updates to clients immediately.

    Polling
    → Client repeatedly asks for updates.

    Long Polling
    → Server keeps request open until data is available or timeout.

    SSE
    → Server → Client event stream.

    WebSocket
    → Persistent, bidirectional communication.

    Full Duplex
    → Both sides can send messages independently.

    WebSocket Server
    → Maintains active client connections.

    Redis Pub/Sub
    → Helps distribute events across multiple servers.

    Room
    → Group of connected clients.

    Broadcast
    → Send event to multiple clients.

    Presence
    → Online/offline/away state.

    Heartbeat
    → Detect dead connections.

    Reconnection
    → Restore connection after failure.

    Backpressure
    → Consumer cannot keep up with producer.

    Idempotency
    → Prevent unintended duplicate processing.

    Message ID
    → Helps track and deduplicate messages.

    Sequence Number
    → Helps maintain event ordering.

    At-least-once
    → Delivery can happen more than once.

    Horizontal Scaling
    → Multiple real-time servers.

    Event Broker
    → Distributes events between services/servers.

---

# 66. One-Line Interview Summary

"A real-time backend system maintains or uses mechanisms for low-latency event delivery so clients receive updates as they happen; common approaches include WebSockets for bidirectional communication, SSE for server-to-client streaming, and event brokers such as Redis, RabbitMQ, or Kafka to distribute events reliably across scalable backend instances."+9**