# Concurrency and Parallelism

## 1. What is Concurrency?

Concurrency means **handling multiple tasks during the same period of time**.

The tasks do not necessarily execute at exactly the same time. The system can switch between them and make progress on multiple tasks.

### Example

A backend server receives:

- Request A → Database query
- Request B → API request
- Request C → File operation

Instead of completely waiting for Request A, the server can start the database query and handle Request B while the database is working.

This is **concurrency**.

### Mental Model

Concurrency = **Multiple tasks are in progress at the same time.**

---

## 2. What is Parallelism?

Parallelism means **executing multiple tasks at the same time**, usually using multiple CPU cores.

### Example

Suppose a computer has 4 CPU cores:

    Core 1 → Task A
    Core 2 → Task B
    Core 3 → Task C
    Core 4 → Task D

These tasks can actually execute simultaneously.

This is **parallelism**.

### Mental Model

Parallelism = **Multiple tasks execute simultaneously.**

---

# 3. Concurrency vs Parallelism

| Concurrency | Parallelism |
|---|---|
| Multiple tasks are in progress | Multiple tasks execute simultaneously |
| Tasks may take turns | Tasks run at the same time |
| Doesn't require multiple CPU cores | Usually uses multiple CPU cores |
| Mainly about managing multiple tasks | Mainly about executing multiple tasks |
| Very useful for I/O-bound work | Very useful for CPU-bound work |

### Simple Example

Concurrency:

    Task A → Task B → Task A → Task C → Task B

Tasks are progressing by taking turns.

Parallelism:

    CPU 1 → Task A
    CPU 2 → Task B
    CPU 3 → Task C

Tasks execute at the same time.

---

# 4. Real-World Analogy

## Concurrency

Imagine one chef preparing multiple dishes.

    Prepare pizza
         ↓
    Pizza goes into oven
         ↓
    Prepare pasta
         ↓
    Check pizza
         ↓
    Prepare salad
         ↓
    Check pasta

One chef manages multiple tasks.

That's concurrency.

---

## Parallelism

Now imagine three chefs:

    Chef 1 → Pizza
    Chef 2 → Pasta
    Chef 3 → Salad

All three tasks are being performed simultaneously.

That's parallelism.

---

# 5. Why Concurrency is Important in Backend Development

A backend server may need to handle thousands of requests.

For example:

    User A → GET /products
    User B → GET /orders
    User C → POST /payment
    User D → GET /profile
    User E → GET /products

The server should not completely finish User A's request before starting User B's request.

Instead, it should efficiently manage many requests.

This is where concurrency becomes important.

---

# 6. I/O-Bound vs CPU-Bound Tasks

Understanding this difference is extremely important.

## I/O-Bound Tasks

A task is I/O-bound when it spends most of its time waiting for external operations.

Examples:

- Database queries
- API requests
- Network requests
- File operations
- Redis operations
- Object storage operations
- Reading/writing files

Example:

    Request
       ↓
    Database query
       ↓
    WAIT
       ↓
    Database result
       ↓
    Response

During the waiting period, the server can work on other requests.

Therefore, concurrency is very useful for I/O-bound workloads.

---

# 7. CPU-Bound Tasks

A CPU-bound task spends most of its time using the CPU.

Examples:

- Image processing
- Video encoding
- Large mathematical calculations
- Encryption
- Compression
- Complex data processing
- Machine learning calculations

Example:

    Large calculation
          ↓
    CPU continuously working
          ↓
       Result

For CPU-heavy workloads, parallelism can help by distributing work across multiple CPU cores.

---

# 8. Concurrency Does NOT Mean Parallelism

This is one of the most important interview concepts.

A single CPU core can support concurrency.

Example:

    Time →

    Task A → Task B → Task A → Task C → Task B

Multiple tasks are making progress, but they are not necessarily executing at exactly the same time.

That's concurrency.

Parallelism looks like:

    Core 1 → Task A
    Core 2 → Task B
    Core 3 → Task C

These tasks can execute simultaneously.

### Remember

    Concurrency = dealing with multiple tasks.

    Parallelism = doing multiple tasks simultaneously.

---

# 9. Blocking vs Non-Blocking

## Blocking

A blocking operation prevents the current execution from continuing until the operation finishes.

Example:

    Task A
       ↓
      WAIT
       ↓
    Task A completes
       ↓
    Task B

If Task A takes 5 seconds, Task B may have to wait.

---

## Non-Blocking

A non-blocking operation starts the operation and allows other work to continue.

    Task A starts
         ↓
    Task B
         ↓
    Task C
         ↓
    Task A completes

Non-blocking operations are very important for scalable backend applications.

---

# 10. Synchronous vs Asynchronous

## Synchronous

Operations happen sequentially.

    A
    ↓
    B
    ↓
    C

B waits for A.

---

## Asynchronous

An operation can start while the program continues doing other work.

    A starts
       ↓
    B starts
       ↓
    C starts
       ↓
    A completes

Asynchronous programming is commonly used to achieve concurrency.

---

# 11. Concurrency in Node.js

Node.js is a very important example of concurrency.

Node.js uses:

- JavaScript execution
- Event loop
- Non-blocking I/O
- Asynchronous APIs
- Callbacks
- Promises
- async/await

Example:

    Request A
        ↓
    Database query starts
        ↓
    Event loop handles Request B
        ↓
    Request B starts API request
        ↓
    Event loop handles Request C
        ↓
    Database result for A arrives
        ↓
    Request A continues

This allows Node.js to efficiently handle many I/O operations.

---

# 12. Node.js Event Loop

The event loop allows Node.js to handle asynchronous operations without blocking the main JavaScript execution.

Simplified flow:

    Incoming request
          ↓
    JavaScript execution
          ↓
    Start asynchronous operation
          ↓
    Event loop handles other work
          ↓
    I/O operation completes
          ↓
    Callback / Promise continuation
          ↓
    JavaScript continues

---

# 13. Example of the Event Loop

Consider:

    console.log("A");

    setTimeout(() => {
        console.log("B");
    }, 1000);

    console.log("C");

Output:

    A
    C
    B

Why?

Because `setTimeout()` schedules the callback and does not block the JavaScript execution.

The program continues:

    console.log("A")
          ↓
    setTimeout scheduled
          ↓
    console.log("C")
          ↓
    Timer finishes
          ↓
    console.log("B")

---

# 14. Concurrency with Promises

Suppose we have:

    const user = await getUser();
    const orders = await getOrders();

These operations execute sequentially.

    getUser()
       ↓
    WAIT
       ↓
    getOrders()
       ↓
    WAIT

If the two operations are independent, we can start them concurrently.

    const [user, orders] = await Promise.all([
        getUser(),
        getOrders()
    ]);

Now:

    getUser()   ─────────────→ Result
    getOrders() ─────────→ Result

Both operations can be started without waiting for the other to finish.

---

# 15. Promise.all()

`Promise.all()` is commonly used when multiple independent asynchronous operations can run concurrently.

Example:

    const [user, products, orders] = await Promise.all([
        getUser(),
        getProducts(),
        getOrders()
    ]);

Instead of:

    getUser()
       ↓
    wait
       ↓
    getProducts()
       ↓
    wait
       ↓
    getOrders()

They can be started concurrently:

    getUser()       ───────────→ Result
    getProducts()   ───────→ Result
    getOrders()     ──────────→ Result

The total time is approximately determined by the slowest operation rather than the sum of all operations, assuming they can truly run concurrently.

---

# 16. Promise.all() Important Behavior

`Promise.all()` rejects when any promise rejects.

Example:

    Request A → Success
    Request B → Success
    Request C → Failure

    Promise.all()
         ↓
      Rejects

If you need the result of every operation regardless of whether some failed, use:

    Promise.allSettled()

---

# 17. Race Conditions

A race condition occurs when the result depends on the timing or order of concurrent operations.

Example:

    Initial balance = ₹1000

Two requests arrive:

    Request A → Withdraw ₹700
    Request B → Withdraw ₹500

Both requests may read:

    Balance = ₹1000

Then both perform their calculations.

This can create an incorrect final state.

### Mental Model

    Shared data
         +
    Multiple concurrent operations
         +
    No proper synchronization
         ↓
    Race condition

---

# 18. Example of Race Condition in Backend

Suppose a product has:

    stock = 1

Two users purchase the product at almost the same time.

    User A → Read stock = 1
    User B → Read stock = 1

Both think the product is available.

Then:

    User A → stock = 0
    User B → stock = 0

But two orders were created for one item.

This is a classic concurrency problem.

---

# 19. How to Prevent Race Conditions

Common techniques include:

- Database transactions
- Row-level locking
- Optimistic locking
- Atomic database operations
- Distributed locks
- Proper synchronization
- Idempotency
- Unique constraints

Example:

    UPDATE products
    SET stock = stock - 1
    WHERE id = 123
      AND stock > 0;

The database performs the operation atomically.

---

# 20. Database Transactions and Concurrency

Transactions help maintain consistency when multiple operations must succeed or fail together.

Example:

    Create order
        ↓
    Reduce product stock
        ↓
    Create payment record

If stock reduction fails:

    Rollback transaction

The goal is to prevent partially completed operations.

---

# 21. Optimistic Locking

Optimistic locking assumes conflicts are relatively uncommon.

Example:

    Product:
    stock = 10
    version = 5

Request reads:

    version = 5

Before updating:

    UPDATE product
    SET stock = 9,
        version = 6
    WHERE id = 123
      AND version = 5;

If another request already changed the version:

    version != 5

The update fails.

The application can then retry or return a conflict.

---

# 22. Pessimistic Locking

Pessimistic locking assumes conflicts may happen and locks the resource.

Conceptually:

    Transaction A
        ↓
    Lock row
        ↓
    Update row
        ↓
    Commit
        ↓
    Unlock

Transaction B waits until the lock is released.

Useful when multiple operations frequently modify the same resource and correctness is critical.

---

# 23. Atomic Operations

An atomic operation happens as one indivisible operation from the perspective of concurrent operations.

Example:

    stock = stock - 1

A database can provide an atomic update so that two concurrent requests don't overwrite each other's changes incorrectly.

Atomic operations are often safer than:

    READ
      ↓
    Modify in application
      ↓
    WRITE

when multiple requests can access the same data.

---

# 24. Thread Safety

Thread safety means code behaves correctly when multiple threads execute it concurrently.

A shared resource can cause problems:

    Thread 1 → modifies shared data
    Thread 2 → modifies shared data

Without proper synchronization, data can become inconsistent.

---

# 25. Shared State

Shared state is data that multiple concurrent operations can access or modify.

Examples:

- Global variables
- In-memory counters
- Shared caches
- Database rows
- Files
- Inventory
- Account balances

Shared mutable state is a common source of concurrency bugs.

---

# 26. Mutex

A mutex (mutual exclusion lock) ensures that only one execution path can access a critical section at a time.

Conceptually:

    Thread A → Acquire lock
                ↓
              Work
                ↓
           Release lock

    Thread B → Wait
                ↓
          Acquire lock
                ↓
              Work

Only one thread enters the protected section at a time.

---

# 27. Semaphore

A semaphore controls how many concurrent operations can access a resource.

Example:

    Semaphore limit = 3

Maximum:

    Task 1 → Running
    Task 2 → Running
    Task 3 → Running
    Task 4 → Waiting
    Task 5 → Waiting

When Task 1 finishes:

    Task 4 → Running

This is useful for controlling concurrency.

---

# 28. Concurrency Limit

You should not always run unlimited operations concurrently.

Example:

    Process 100,000 images

Doing:

    Promise.all(100000 operations)

could overload:

- Database
- API
- Memory
- CPU
- Network
- File system

Instead, use a concurrency limit.

Example concept:

    Maximum 10 tasks at a time

    1-10   → Running
    11-20  → Waiting
    21-30  → Waiting

As tasks finish, new tasks start.

---

# 29. Connection Pooling

Backend applications often use connection pools.

Instead of creating a new database connection for every request:

    Request
       ↓
    New DB connection
       ↓
    Query
       ↓
    Close connection

Use a pool:

    DB Connection Pool
    ├── Connection 1
    ├── Connection 2
    ├── Connection 3
    ├── Connection 4
    └── Connection 5

Requests reuse available connections.

This improves performance and prevents too many connections from being created.

---

# 30. Backpressure

Backpressure happens when producers generate work faster than consumers can process it.

Example:

    Producer
       ↓
    1000 jobs/sec
       ↓
    Queue
       ↓
    Worker
       ↓
    100 jobs/sec

The queue grows continuously.

This can eventually cause:

- High memory usage
- Increased latency
- Queue overload
- Timeouts
- System failure

Solutions include:

- Rate limiting
- Queue limits
- Concurrency limits
- Load shedding
- Autoscaling
- Backpressure mechanisms

---

# 31. Concurrency in Queues

Queues are commonly used to control concurrent background work.

Example:

    API Request
         ↓
    Add job to queue
         ↓
    Queue
         ↓
    Workers
      ├── Worker 1
      ├── Worker 2
      └── Worker 3

If concurrency is set to 3:

    Maximum 3 jobs execute simultaneously.

This prevents the system from being overloaded.

---

# 32. Parallelism with Multiple CPU Cores

Suppose a server has:

    8 CPU cores

A CPU-intensive application may use multiple workers/processes:

    Core 1 → Worker 1
    Core 2 → Worker 2
    Core 3 → Worker 3
    Core 4 → Worker 4
    Core 5 → Worker 5
    Core 6 → Worker 6
    Core 7 → Worker 7
    Core 8 → Worker 8

Now CPU-heavy work can execute in parallel.

---

# 33. Node.js Worker Threads

Node.js provides Worker Threads for CPU-intensive work.

Conceptually:

    Main Thread
         ↓
    Receive request
         ↓
    Worker Thread
         ↓
    CPU-heavy calculation
         ↓
    Result
         ↓
    Main Thread
         ↓
    Response

This prevents CPU-heavy work from blocking the main event loop.

---

# 34. Node.js Cluster

Node.js can also run multiple processes.

Conceptually:

    Load Balancer
          ↓
    ┌─────┼─────┐
    ↓     ↓     ↓
    Node  Node  Node
    P1    P2    P3
    ↓     ↓     ↓
   CPU   CPU   CPU

Multiple processes can use multiple CPU cores.

In modern production systems, container orchestration and process managers are also commonly used for horizontal scaling.

---

# 35. Concurrency vs Parallelism in Backend

### I/O-heavy application

Example:

    10,000 API requests
          ↓
    Database/network waiting

Concurrency is very important.

### CPU-heavy application

Example:

    Process 1 million images
          ↓
    CPU-intensive work

Parallelism can provide significant benefits.

### Real systems

Most backend systems use a combination of:

    Concurrency
        +
    Asynchronous I/O
        +
    Parallel workers
        +
    Horizontal scaling

---

# 36. Concurrency and Caching

Caching can reduce contention on expensive resources.

Without cache:

    1000 requests
         ↓
    1000 DB queries

With cache:

    1000 requests
         ↓
    Cache
      ↓
    Most requests served from cache
      ↓
    Fewer DB queries

This can improve both performance and scalability.

---

# 37. Concurrency and Rate Limiting

Suppose an external API allows:

    100 requests/minute

If your application sends 10,000 requests simultaneously, you may get:

- 429 errors
- Timeouts
- API bans
- Resource exhaustion

Rate limiting controls how quickly requests are sent.

Concurrency limiting controls how many operations are active at the same time.

They solve related but different problems.

---

# 38. Concurrency vs Rate Limiting

### Concurrency Limit

Controls:

    How many operations are running simultaneously?

Example:

    Maximum 10 active requests.

### Rate Limit

Controls:

    How many operations can happen within a time period?

Example:

    Maximum 100 requests/minute.

You may need both.

---

# 39. Deadlock

A deadlock occurs when two or more operations wait for each other indefinitely.

Example:

    Transaction A
       ↓
    Locks Resource 1
       ↓
    Waits for Resource 2

    Transaction B
       ↓
    Locks Resource 2
       ↓
    Waits for Resource 1

Now:

    A waits for B
    B waits for A

Neither can continue.

---

# 40. Avoiding Deadlocks

Common techniques:

- Acquire locks in a consistent order
- Keep transactions short
- Avoid unnecessary locks
- Set lock timeouts
- Detect deadlocks
- Retry safely when appropriate

Example:

Always acquire:

    Lock A
       ↓
    Lock B

instead of sometimes:

    Lock A → Lock B

and sometimes:

    Lock B → Lock A

---

# 41. Starvation

Starvation happens when a task continuously waits because other tasks keep getting resources.

Example:

    High-priority tasks
        ↓
    Always execute first

    Low-priority task
        ↓
    Keeps waiting

Eventually, the low-priority task may never get a chance.

---

# 42. Livelock

In a livelock, tasks are active and continuously changing state, but no useful progress is made.

Example:

    Process A avoids Process B
    Process B avoids Process A

Both keep reacting to each other but neither completes the work.

Difference:

    Deadlock → Tasks are stuck waiting.

    Livelock → Tasks are active but making no progress.

---

# 43. Idempotency and Concurrency

Idempotency is extremely important when concurrent requests or retries are possible.

Example:

    POST /payments

The client sends the request.

Network timeout occurs.

The client retries.

Without idempotency:

    Payment 1 created
    Payment 2 created

With an idempotency key:

    Request 1 → key = abc123
    Request 2 → key = abc123

The server recognizes the same operation and prevents duplicate processing.

---

# 44. Real-World Example: E-Commerce Inventory

Suppose:

    Product stock = 5

Five users purchase simultaneously.

The backend needs to ensure:

    stock never becomes negative

A robust flow could be:

    User request
         ↓
    Validate request
         ↓
    Database transaction
         ↓
    Atomic stock update
         ↓
    Create order
         ↓
    Commit
         ↓
    Queue notification
         ↓
    Response

Concurrency control is essential here.

---

# 45. Real-World Example: Bank Transfer

Suppose:

    Account A = ₹10,000
    Account B = ₹5,000

Transfer:

    ₹2,000 from A → B

Required operations:

    A = A - ₹2,000
    B = B + ₹2,000

These operations must be handled safely.

A transaction can ensure:

    Either both updates succeed
           OR
    neither update is committed.

Concurrency control prevents simultaneous transfers from producing an inconsistent balance.

---

# 46. Concurrency in Distributed Systems

Concurrency becomes more difficult when multiple backend servers are involved.

Example:

    Load Balancer
       ↓
    ┌──────┬──────┬──────┐
    ↓      ↓      ↓
   API 1   API 2   API 3

Suppose all three servers access the same resource.

A simple in-memory lock on API 1 won't protect the resource from API 2 or API 3.

Distributed systems may use:

- Database locks
- Atomic database operations
- Redis-based locks
- Distributed coordination
- Unique constraints
- Idempotency keys

---

# 47. Example: Preventing Duplicate Orders

Suppose the user clicks "Buy" twice.

    Request 1 → Create order
    Request 2 → Create order

Without protection:

    Order #101
    Order #102

With an idempotency key:

    User → Request
          ↓
    idempotency_key = xyz
          ↓
    Server checks key
          ↓
    Already processed?
          ↓
       Yes → Return existing result

This prevents duplicate operations.

---

# 48. Concurrency Problems You Should Know

Important concurrency problems:

1. Race condition
2. Deadlock
3. Starvation
4. Livelock
5. Data inconsistency
6. Lost updates
7. Duplicate processing
8. Resource exhaustion
9. Connection exhaustion
10. Cache stampede

---

# 49. Lost Update

A lost update occurs when two concurrent operations modify the same value and one update overwrites the other.

Example:

    Initial value = 10

    Request A reads 10
    Request B reads 10

    A writes 15
    B writes 20

Final:

    20

The update from A has effectively been lost.

Solutions include:

- Atomic updates
- Transactions
- Optimistic locking
- Pessimistic locking

---

# 50. Cache Stampede

A cache stampede occurs when many requests try to rebuild the same expired cache entry simultaneously.

Example:

    Cache expires
         ↓
    10,000 requests
         ↓
    All hit database
         ↓
    Database overloaded

Solutions:

- Distributed locks
- Request coalescing
- Cache warming
- Randomized TTL
- Stale-while-revalidate

---

# 51. Concurrency Control Strategies

A backend system can control concurrency using:

### 1. Database Transactions

Maintain consistency across multiple operations.

### 2. Atomic Operations

Perform updates safely as one operation.

### 3. Locks

Prevent conflicting operations from running simultaneously.

### 4. Optimistic Locking

Detect conflicts before committing changes.

### 5. Queues

Control background work.

### 6. Concurrency Limits

Restrict the number of simultaneous operations.

### 7. Rate Limiting

Control request frequency.

### 8. Idempotency

Prevent duplicate processing.

---

# 52. Concurrency vs Parallelism vs Asynchronous

These terms are related but different.

### Concurrency

Multiple tasks are being managed at the same time.

### Parallelism

Multiple tasks are actually executing simultaneously.

### Asynchronous Programming

A programming technique that allows work to continue without waiting synchronously for an operation to complete.

Example:

    Concurrency
         ↓
    async/await
         ↓
    Promise
         ↓
    Non-blocking I/O

But async programming does not automatically mean parallel execution.

---

# 53. Important Interview Question

### Q: Is Node.js concurrent?

Yes.

Node.js can handle many concurrent I/O operations using its event loop and asynchronous, non-blocking APIs.

But JavaScript execution on the main thread is not parallel in the traditional sense.

For CPU-heavy work, Node.js can use:

- Worker Threads
- Child Processes
- Multiple processes
- Multiple application instances

---

# 54. Important Interview Question

### Q: Is Node.js single-threaded?

JavaScript execution on the main Node.js thread is single-threaded.

However, Node.js internally uses other system resources and mechanisms for asynchronous I/O, and it provides Worker Threads and processes for additional CPU execution.

So saying simply:

    "Node.js is completely single-threaded"

is an oversimplification.

Better interview answer:

"Node.js runs JavaScript on a main single thread and uses an event-driven, non-blocking architecture for concurrency. For CPU-intensive work, it can use worker threads or multiple processes."

---

# 55. Important Interview Question

### Q: When should you use concurrency?

Use concurrency when tasks involve:

- Database calls
- Network requests
- File I/O
- External APIs
- Redis
- Other operations involving waiting

Example:

    Fetch user
    Fetch orders
    Fetch recommendations

If they are independent, they can often be performed concurrently.

---

# 56. Important Interview Question

### Q: When should you use parallelism?

Parallelism is useful when tasks are CPU-intensive and can be split into independent pieces.

Examples:

- Image processing
- Video processing
- Large calculations
- Data processing
- CPU-heavy encryption/compression

---

# 57. Important Interview Question

### Q: Does Promise.all() create parallel threads?

No.

`Promise.all()` does not create JavaScript threads.

It starts multiple asynchronous operations and waits for all of them.

Whether those operations execute simultaneously depends on what the underlying operations are.

For example:

    Promise.all([
        databaseQuery(),
        apiRequest(),
        fileRead()
    ])

can provide concurrency without creating three JavaScript threads.

---

# 58. Important Interview Question

### Q: How do you handle race conditions?

Possible approaches:

- Database transactions
- Atomic operations
- Optimistic locking
- Pessimistic locking
- Unique constraints
- Distributed locks
- Idempotency keys
- Proper queue design

The correct solution depends on the problem.

---

# 59. Important Interview Question

### Q: What is the difference between a race condition and a deadlock?

Race condition:

    Result depends on timing/order of concurrent operations.

Deadlock:

    Operations wait for each other indefinitely.

Example:

    Race condition → Two users update the same stock.

    Deadlock → Transaction A waits for B while B waits for A.

---

# 60. Important Interview Question

### Q: How can you safely process 100,000 background jobs?

Don't necessarily run all 100,000 simultaneously.

Use:

    Producer
       ↓
    Queue
       ↓
    Multiple workers
       ↓
    Controlled concurrency
       ↓
    Database / API

For example:

    Queue
      ↓
    Worker 1 → 10 concurrent jobs
    Worker 2 → 10 concurrent jobs
    Worker 3 → 10 concurrent jobs

Then monitor:

- Queue size
- Processing time
- Failure rate
- Retry count
- Worker utilization
- Database load

---

# 61. Production Mental Model

When designing a concurrent backend, think about:

    1. How many requests can arrive?
                    ↓
    2. Which operations are I/O-bound?
                    ↓
    3. Which operations are CPU-bound?
                    ↓
    4. Which resources are shared?
                    ↓
    5. Can race conditions occur?
                    ↓
    6. Do we need transactions?
                    ↓
    7. Do we need locks?
                    ↓
    8. Do we need idempotency?
                    ↓
    9. Do we need a queue?
                    ↓
    10. What is the concurrency limit?
                    ↓
    11. What happens under overload?
                    ↓
    12. How do we monitor failures?

---

# 62. Common Mistakes

### Mistake 1

"Concurrency means parallel execution."

Wrong.

Concurrency means managing multiple tasks that are in progress.

---

### Mistake 2

"Promise.all() creates multiple threads."

Wrong.

It manages multiple promises concurrently; it doesn't automatically create threads.

---

### Mistake 3

"Async means parallel."

Wrong.

Async means the program doesn't have to wait synchronously for the operation.

---

### Mistake 4

"Node.js cannot handle multiple requests because it is single-threaded."

Wrong.

Node.js can handle many concurrent I/O operations efficiently.

---

### Mistake 5

"Run everything concurrently for better performance."

Wrong.

Unlimited concurrency can overload:

- CPU
- Memory
- Database
- APIs
- Network
- Connection pools

---

### Mistake 6

"Locks solve every concurrency problem."

Wrong.

Locks can introduce:

- Deadlocks
- Performance bottlenecks
- Complexity

Sometimes atomic database operations or optimistic locking are better.

---

# 63. Quick Revision

    Concurrency
    → Managing multiple tasks at the same time.

    Parallelism
    → Executing multiple tasks simultaneously.

    I/O-bound
    → Mostly waiting for external operations.

    CPU-bound
    → Mostly using CPU.

    Node.js
    → Event-driven + non-blocking I/O.

    Event Loop
    → Coordinates asynchronous operations.

    Promise.all()
    → Runs independent async operations concurrently.

    Race Condition
    → Result depends on timing/order.

    Deadlock
    → Tasks wait for each other indefinitely.

    Mutex
    → One task at a time.

    Semaphore
    → Limits number of concurrent tasks.

    Transaction
    → Maintains consistency across related operations.

    Optimistic Locking
    → Detect conflicts before committing.

    Pessimistic Locking
    → Lock resource before modifying.

    Atomic Operation
    → Operation happens indivisibly.

    Idempotency
    → Repeating the same operation doesn't create unintended duplicates.

    Backpressure
    → Producer is faster than consumer.

    Concurrency Limit
    → Controls active operations.

    Rate Limit
    → Controls operations per time period.

---

# 64. One-Line Interview Summary

"Concurrency is the ability to manage multiple tasks that are in progress at the same time, while parallelism means executing multiple tasks simultaneously, typically across multiple CPU cores; in backend systems, concurrency is especially useful for I/O-bound workloads, while parallelism is useful for CPU-bound workloads."