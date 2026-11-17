# Redis + BullMQ --- Complete Learning Notes

> Beginner-friendly notes covering everything learned so far: queue
> fundamentals, Redis, BullMQ, producers and workers, job lifecycle,
> status tracking, retries, idempotency, dead-letter queues,
> concurrency, rate limiting, and production considerations.

## 1. Why Do We Need Queues?

Imagine a user requests an interview-feedback report. Generating the
report might take several seconds or involve database queries, AI calls,
PDF creation, or other slow work.

If the API performs all this work before responding:

-   The user waits longer.
-   The request can time out.
-   A sudden traffic spike can overload the server.
-   If the work fails, handling retries becomes harder.

A **background job queue** lets the API accept the request, put a job
into a queue, and respond quickly. A separate worker processes the job
in the background.

### Typical flow

``` text
Client
  |
  | POST /reports
  v
API server (producer)
  |
  | Adds a job
  v
Redis + BullMQ (queue)
  |
  | Worker retrieves job
  v
Worker
  |
  | Generates report
  v
Database / file storage / external service
```

The API and worker can run as separate processes. This means API traffic
and background processing can be scaled independently.

## 2. Important Terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  **Redis**                           An in-memory data store that can
                                      hold data structures and is
                                      commonly used by BullMQ to
                                      coordinate jobs.

  **BullMQ**                          A Node.js job-queue library that
                                      uses Redis to manage background
                                      jobs.

  **Queue**                           A named place where jobs wait to be
                                      processed.

  **Job**                             One unit of work, such as
                                      generating a report or sending an
                                      email.

  **Producer**                        The part of the application that
                                      creates and adds jobs to a queue.
                                      An API route is often the producer.

  **Worker**                          A process that takes jobs from a
                                      queue and executes the job logic.

  **Consumer**                        A general term for a component that
                                      receives/processes messages or
                                      jobs. In BullMQ, this role is
                                      performed by a worker.

  **Job payload/data**                The information the worker needs,
                                      such as `userId` and `reportType`.

  **Job ID**                          An identifier used to refer to a
                                      particular job.

  **Retry**                           Trying a failed job again.

  **Backoff**                         The delay strategy used before a
                                      retry.

  **Concurrency**                     How many jobs a worker is allowed
                                      to process at the same time.

  **Rate limiting**                   Restricting how many jobs can be
                                      processed during a time window.

  **DLQ (Dead-Letter Queue)**         A separate place where jobs that
                                      repeatedly fail can be sent for
                                      inspection or later recovery.
  -----------------------------------------------------------------------

## 3. Redis vs BullMQ

These are related, but they are not the same thing.

-   **Redis** is the data store and coordination system.
-   **BullMQ** is the Node.js library that implements job-queue behavior
    using Redis.

A simple analogy:

-   Redis is the storage and coordination facility.
-   BullMQ is the job-management system that uses that facility.
-   The producer submits work.
-   The worker performs the work.

BullMQ manages concepts such as waiting jobs, active jobs, completed
jobs, failed jobs, retry delays, and worker coordination.

## 4. Install and Run Redis Locally

The example project used Node.js, Express, BullMQ, and Redis.

### Create a project

``` powershell
mkdir queue-demo
cd queue-demo
npm init -y
npm install express bullmq ioredis
```

Set the project to use ES modules by adding this to `package.json`:

``` json
{
  "type": "module"
}
```

Keep any other fields already present in your `package.json`; only add
or update the `type` field.

### Start Redis with Docker

If Docker Desktop is running, execute:

``` powershell
docker run --name redis-queue -p 6379:6379 -d redis:7
```

Useful commands:

``` powershell
docker ps
docker logs redis-queue
docker stop redis-queue
docker start redis-queue
```

The mapping `6379:6379` exposes Redis's default port from the container
to the local machine.

> **Important:** This is a learning setup. A production Redis deployment
> needs suitable access controls, network restrictions,
> persistence/recovery settings, monitoring, and capacity planning. Do
> not expose an unauthenticated Redis instance publicly.

## 5. The Basic BullMQ Setup

The example used three main files:

``` text
queue-demo/
├── package.json
├── queue.js
├── server.js
└── worker.js
```

### 5.1 `queue.js` --- Define the queue

``` javascript
import { Queue } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});

export const reportQueue = new Queue("report-generation", {
  connection,
});
```

What this does:

1.  Creates a Redis connection.
2.  Creates a BullMQ queue named `report-generation`.
3.  Exports the queue so the API can add jobs to it.

The producer and worker must use the same queue name and compatible
Redis connection settings to work with the same queue.

### 5.2 `server.js` --- Producer/API

``` javascript
import express from "express";
import { reportQueue } from "./queue.js";

const app = express();
app.use(express.json());

app.post("/reports", async (req, res) => {
  try {
    const { userId, reportType } = req.body;

    if (!userId || !reportType) {
      return res.status(400).json({
        message: "userId and reportType are required",
      });
    }

    const job = await reportQueue.add(
      "generate-report",
      { userId, reportType },
      {
        attempts: 3,
        backoff: {
          type: "exponential",
          delay: 1000,
        },
      }
    );

    return res.status(202).json({
      message: "Report generation job queued",
      jobId: job.id,
    });
  } catch (error) {
    console.error("Could not queue report:", error);

    return res.status(500).json({
      message: "Could not queue report",
    });
  }
});

app.listen(3000, () => {
  console.log("API server listening on port 3000");
});
```

Important points:

-   `express.json()` parses incoming JSON request bodies.
-   `reportQueue.add()` adds a job to the queue.
-   `"generate-report"` is the job name.
-   `{ userId, reportType }` is the job data.
-   `attempts: 3` configures up to three processing attempts in total,
    including the initial attempt.
-   Exponential backoff increases the delay between retries.
-   HTTP `202 Accepted` communicates that the request has been accepted
    for asynchronous processing; it does **not** mean the report has
    finished.
-   `job.id` lets the client check the job's status later.

### 5.3 `worker.js` --- Process jobs

``` javascript
import { Worker } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});

const worker = new Worker(
  "report-generation",
  async (job) => {
    console.log("Processing job:", job.id);
    console.log("Job data:", job.data);

    const { userId, reportType } = job.data;

    // Simulate a slow task, such as generating a report.
    await new Promise((resolve) => setTimeout(resolve, 3000));

    // Replace this with real report-generation logic.
    return {
      success: true,
      userId,
      reportType,
      reportUrl: `/reports/${job.id}.pdf`,
    };
  },
  {
    connection,
    concurrency: 5,
  }
);

worker.on("completed", (job, result) => {
  console.log(`Job ${job.id} completed:`, result);
});

worker.on("failed", (job, error) => {
  console.error(`Job ${job?.id} failed:`, error.message);
});

console.log("Report worker started");
```

The worker:

1.  Listens to the `report-generation` queue.
2.  Receives a job.
3.  Reads `job.data`.
4.  Executes the processor function.
5.  Marks the job completed if the processor resolves successfully.
6.  Marks the attempt as failed if the processor throws an error or
    rejects.

The example's three-second wait is only a simulation. A real worker
would call the required service, query the database, generate a PDF,
save it, and return useful result metadata.

## 6. Test the API with Postman

Start Redis first, then start the API and worker in separate terminals:

``` powershell
node server.js
```

``` powershell
node worker.js
```

In Postman:

-   Method: `POST`
-   URL: `http://localhost:3000/reports`
-   Body: `raw` → `JSON`

``` json
{
  "userId": "USER101",
  "reportType": "interview-feedback"
}
```

The API should return a response similar to:

``` json
{
  "message": "Report generation job queued",
  "jobId": "1"
}
```

The exact job ID can differ. The worker terminal should log the job and
then report completion after the simulated delay.

### Why return before the work finishes?

The API only needs to validate the request and enqueue the job. The
worker does the slow work separately. The client can use the returned
`jobId` to ask for status.

## 7. Job Lifecycle

A job moves through different states as BullMQ processes it.

``` text
                  +----------------+
                  |     Waiting    |
                  +--------+-------+
                           |
                           v
                  +----------------+
                  |     Active     |
                  +---+---------+--+
                      |         |
             success  |         | processing error
                      v         v
              +-----------+  +----------+
              | Completed |  |  Failed  |
              +-----------+  +-----+----+
                                   |
                                   | retry is available
                                   v
                             Waiting / delayed
```

Common states include:

-   **Waiting:** Job is queued and waiting for a worker.
-   **Active:** A worker is processing the job.
-   **Delayed:** Job is waiting until its scheduled time or retry delay.
-   **Completed:** The processor finished successfully.
-   **Failed:** Processing failed and no further automatic retry is
    currently scheduled or available.
-   **Waiting-children:** In workflows that use parent/child
    dependencies, a parent job can wait for its child jobs.

Exact state transitions depend on job options, retries, scheduling, and
the BullMQ version.

## 8. Retry and Backoff

A task may fail because of a temporary network issue, rate limit,
unavailable external service, or a temporary database problem. A retry
gives it another chance.

Example:

``` javascript
await reportQueue.add(
  "generate-report",
  { userId: "USER101", reportType: "interview-feedback" },
  {
    attempts: 3,
    backoff: {
      type: "exponential",
      delay: 1000,
    },
  }
);
```

-   `attempts: 3` means up to three attempts in total.
-   `delay: 1000` starts the exponential backoff at one second.
-   Exponential backoff increases the wait between subsequent retries
    (approximately 1 second, then 2 seconds, and so on, for this
    configuration).

### When should you retry?

Retries are useful for transient failures, such as a temporary network
outage.

They do not automatically fix permanent errors, such as invalid input or
a missing required field. Validate input and classify errors sensibly so
jobs are not retried pointlessly.

## 9. Job Status API

Because the job runs in the background, the client needs a way to check
its progress.

A status endpoint can use the job ID returned by `POST /reports`.

Example route to add in `server.js`:

``` javascript
import { Queue, Job } from "bullmq";
import IORedis from "ioredis";

// Use the same queue name and Redis configuration as the producer.
const statusConnection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});

const statusQueue = new Queue("report-generation", {
  connection: statusConnection,
});

app.get("/reports/:jobId/status", async (req, res) => {
  try {
    const job = await Job.fromId(statusQueue, req.params.jobId);

    if (!job) {
      return res.status(404).json({ message: "Job not found" });
    }

    const state = await job.getState();

    return res.json({
      jobId: job.id,
      state,
      progress: job.progress,
      result: state === "completed" ? job.returnvalue : null,
      failedReason: state === "failed" ? job.failedReason : null,
    });
  } catch (error) {
    console.error("Could not fetch job status:", error);

    return res.status(500).json({
      message: "Could not fetch job status",
    });
  }
});
```

**Integration note:** The snippet illustrates the status route. In a
real project, prefer sharing a single queue module/connection
configuration instead of creating duplicate queue connections in the
same process. If you add imports, place them at the top of the file. The
route must be registered after `app` is created and before the server
starts listening.

Example request:

``` http
GET http://localhost:3000/reports/1/status
```

Possible response while waiting:

``` json
{
  "jobId": "1",
  "state": "waiting",
  "progress": 0,
  "result": null,
  "failedReason": null
}
```

Possible response after completion:

``` json
{
  "jobId": "1",
  "state": "completed",
  "progress": 0,
  "result": {
    "success": true,
    "userId": "USER101",
    "reportType": "interview-feedback",
    "reportUrl": "/reports/1.pdf"
  },
  "failedReason": null
}
```

The sample worker does not update progress, so progress remains `0`. The
returned `reportUrl` is illustrative; the sample does not actually
create or store a PDF.

## 10. Progress Tracking

For long-running jobs, a worker can report progress.

Example inside the worker processor:

``` javascript
await job.updateProgress(25);
// Perform the first stage.

await job.updateProgress(60);
// Perform the next stage.

await job.updateProgress(100);
// Finish the task.
```

A status endpoint can return `job.progress`. The client can poll the
endpoint periodically or use another communication mechanism to update
the UI.

Use meaningful progress values, and make sure they represent real work
rather than arbitrary numbers.

## 11. Idempotency and Duplicate Jobs

**Idempotency** means that running the same operation more than once
does not create unintended duplicate effects.

Why it matters: a worker can complete an external operation but fail
before BullMQ records the job as completed. A retry may run the
operation again.

For example, a payment or report-generation workflow must be designed so
retries do not charge a customer twice or create duplicate business
records.

Useful practices:

-   Give each business operation a stable idempotency key.
-   Store that key in the database with a unique constraint where
    appropriate.
-   Check whether the operation has already been completed before
    repeating its side effect.
-   Use transactions or atomic database operations where they fit the
    data model.
-   Make external API calls idempotent when the provider supports
    idempotency keys.

### What about BullMQ job IDs?

A custom `jobId` can help prevent duplicate queue entries while a job
with that ID is still retained in the queue. For example:

``` javascript
await reportQueue.add(
  "generate-report",
  { userId: "USER101", reportType: "interview-feedback" },
  { jobId: "report-USER101-interview-feedback" }
);
```

Choose IDs carefully: the same ID must represent the same logical
operation. BullMQ job IDs are useful, but **they are not a universal
exactly-once guarantee**. If a completed job is removed, the same ID may
be added again. Business-level idempotency is still important.

## 12. Dead-Letter Queue (DLQ)

A dead-letter queue is a separate queue used to hold jobs that
repeatedly fail, so a team can inspect, troubleshoot, retry, or manually
recover them later.

Example: report generation fails after all configured attempts because a
required external service remains unavailable. Rather than losing track
of the failure, the application can route a record of that failure to a
dead-letter queue.

### Important BullMQ detail

BullMQ does **not** automatically create a separate DLQ just because
retries are configured. A job can remain in the failed state in its
original queue. A separate queue and the logic to move/copy failed-job
details there must be implemented deliberately.

Conceptual example:

``` javascript
import { Queue, Worker } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});

const deadLetterQueue = new Queue("report-generation-dlq", {
  connection,
});

const worker = new Worker(
  "report-generation",
  async (job) => {
    // Replace with real work.
    throw new Error("Simulated permanent failure");
  },
  { connection }
);

worker.on("failed", async (job, error) => {
  if (!job) return;

  const maxAttempts = job.opts.attempts ?? 1;

  if (job.attemptsMade >= maxAttempts) {
    await deadLetterQueue.add(
      "failed-report",
      {
        originalJobId: job.id,
        originalJobName: job.name,
        originalData: job.data,
        errorMessage: error.message,
        attemptsMade: job.attemptsMade,
        failedAt: new Date().toISOString(),
      },
      {
        // A stable ID helps make repeated event handling less likely
        // to create multiple copies while this DLQ job is retained.
        jobId: `failed-${job.id}`,
      }
    );
  }
});
```

This is a teaching example, not a complete production DLQ
implementation. In production:

-   Make DLQ transfer/recovery idempotent.
-   Account for failures while writing to the DLQ.
-   Monitor DLQ depth and alert on new failures.
-   Keep enough context to diagnose the failure, but do not copy secrets
    or sensitive data unnecessarily.
-   Define who can replay a job and how the original side effects are
    protected from duplication.
-   Consider atomicity and recovery: reacting to a `failed` event and
    then adding a separate job is not one atomic operation. A process
    crash between these steps can leave a failed job without its DLQ
    copy.
-   Keep the original failed job and its logs available according to
    your retention policy.

## 13. Concurrency

Concurrency controls how many jobs a worker can process at the same
time.

``` javascript
const worker = new Worker(
  "report-generation",
  async (job) => {
    // Process the job.
  },
  {
    connection,
    concurrency: 5,
  }
);
```

With `concurrency: 5`, one worker can have up to five jobs in progress
at a time.

Concurrency can improve throughput when jobs spend time waiting on
network calls, databases, or external services. But more concurrency is
not always better. CPU-heavy tasks may need separate worker processes or
a different processing strategy.

### Multiple workers

You can run multiple worker processes using the same queue name and
Redis instance. BullMQ coordinates job distribution so workers can
process different jobs.

Scaling workers can increase capacity, but the limit may be the
database, external API, CPU, memory, Redis, or another downstream
service. Increase worker count gradually and monitor the system.

## 14. Rate Limiting

Rate limiting restricts how many jobs a worker processes in a time
window. It is useful when an external API has a request quota or when
you need to control load.

Example BullMQ worker configuration:

``` javascript
const worker = new Worker(
  "report-generation",
  async (job) => {
    // Call the external service or process the job.
  },
  {
    connection,
    limiter: {
      max: 10,
      duration: 1000,
    },
  }
);
```

This configuration expresses a limit of 10 jobs per 1,000 milliseconds
for the queue/worker setup, subject to BullMQ version and limiter
semantics.

Rate limiting and concurrency are different:

-   **Concurrency** controls how many jobs can be in progress at once.
-   **Rate limiting** controls how quickly jobs can be processed over
    time.

For example, a worker might allow five concurrent jobs but still be
subject to a rate limit on job starts/processing. If an external API
applies its own limit per API key or across several services, ensure the
limiting strategy matches that shared scope.

## 15. Graceful Shutdown

When a worker process stops, it should close cleanly so it can finish or
safely release work rather than being terminated unexpectedly.

A simple pattern:

``` javascript
async function shutdown() {
  console.log("Shutting down worker...");

  await worker.close();
  await connection.quit();

  process.exit(0);
}

process.on("SIGINT", shutdown);
process.on("SIGTERM", shutdown);
```

This is a starting point. A production application should handle
shutdown errors, avoid running shutdown logic more than once, and close
all relevant queues/connections. The exact connection lifecycle depends
on whether connections are shared and how the application is structured.

## 16. Production Checklist

Before using Redis + BullMQ for important work, consider the following.

### Reliability

-   Configure retry attempts and backoff for appropriate transient
    errors.
-   Make job processors idempotent.
-   Handle permanently failed jobs and establish a recovery/DLQ process
    if needed.
-   Decide what to do if Redis or a downstream dependency is
    unavailable.
-   Ensure jobs can be safely retried after worker restarts.

### Monitoring and operations

-   Track waiting, active, completed, delayed, and failed job counts.
-   Monitor job duration, retry count, queue age, worker health, and DLQ
    depth.
-   Log job IDs and relevant correlation IDs for troubleshooting.
-   Set alerts for a growing backlog, high failure rate, or unavailable
    workers.
-   Define retention and cleanup for completed/failed jobs so Redis
    storage does not grow indefinitely.

### Security and data

-   Protect Redis with suitable authentication, network access controls,
    and encryption where appropriate.
-   Do not put passwords, access tokens, or unnecessary sensitive
    information in job payloads.
-   Validate job data even if the producer normally validates it.
-   Protect status endpoints with authorization so one user cannot
    inspect another user's job or report.
-   Avoid returning internal stack traces or sensitive failure details
    to clients.

### Capacity and architecture

-   Tune concurrency based on workload type and downstream limits.
-   Scale workers separately from API servers.
-   Plan Redis memory, persistence, backups/recovery, and availability
    according to the required reliability.
-   Keep job payloads reasonably small; store large files in object
    storage and pass a reference.
-   Make processing observable and safe to repeat.

## 17. Common Mistakes to Avoid

1.  **Thinking `202 Accepted` means the job is complete.** It means the
    request was accepted for processing.
2.  **Running the worker only inside the API route.** That defeats the
    separation between accepting requests and doing background work.
3.  **Using different queue names.** Producer and worker must point to
    the same queue.
4.  **Forgetting Redis must be running.** BullMQ depends on Redis.
5.  **Assuming retries solve every error.** Permanent errors need
    validation and a sensible failure path.
6.  **Assuming a job runs exactly once.** Design side effects to be
    idempotent.
7.  **Assuming BullMQ automatically provides a separate DLQ.** A DLQ
    workflow must be designed and implemented.
8.  **Setting concurrency too high.** It can overload a database or
    external service.
9.  **Confusing concurrency with rate limiting.** They solve different
    problems.
10. **Exposing job status without authorization.** Job IDs should not
    replace access-control checks.
11. **Returning a fake report URL as if a file exists.** The example URL
    is illustrative; a real worker must create and store the report
    first.
12. **Ignoring job retention.** Decide how long completed and failed job
    records should remain available.

## 18. Queue vs Pub/Sub vs Kafka --- Where BullMQ Fits

These concepts are related, but they solve different problems.

### Work queue

A work queue distributes tasks among workers. The goal is usually to get
each task processed by one worker successfully.

Example: generate one PDF report.

### Pub/sub

Publish/subscribe lets publishers send events that multiple subscribers
can independently receive. Each subscriber may do different work for the
same event.

Example: after an order is placed, separate subscribers update
analytics, send an email, and update inventory.

### Kafka

Kafka is a distributed event-streaming platform. It stores ordered
records in partitioned topics for a configured retention period,
allowing consumer groups to process events and potentially replay them.

Example: stream order events to analytics, fraud detection, and
reporting systems.

### A practical comparison

  -----------------------------------------------------------------------
  Feature                 Redis + BullMQ          Apache Kafka
  ----------------------- ----------------------- -----------------------
  Main use                Background jobs and     Event streaming and
                          task processing         durable event
                                                  distribution

  Core abstraction        Queue and job           Topic, partition,
                                                  record, offset

  Processing              Workers execute job     Consumers read records
                          processors              and process them

  Retries                 Built-in job            Usually implemented
                          retry/backoff options   through application
                                                  logic, retry topics, or
                                                  related patterns

  Job/event status        BullMQ job states       Consumer offsets and
                                                  application-level
                                                  processing state

  Replay                  Re-adding/retrying      Consumers can reread
                          jobs, subject to        retained records by
                          retention and state     managing offsets

  Common example          Generate a PDF, send an Publish order events to
                          email                   multiple independent
                                                  systems
  -----------------------------------------------------------------------

Neither tool is universally better. Choose based on the requirements:
task execution and retries versus event streaming, independent
consumers, retention, and replay.

## 19. Interview Questions and Short Answers

### Q1. What is Redis?

Redis is an in-memory data store that supports useful data structures
and is commonly used for caching, coordination, and queue
infrastructure.

### Q2. What is BullMQ?

BullMQ is a Node.js queue library that uses Redis to manage background
jobs, worker coordination, job states, retries, delays, and related
processing features.

### Q3. What is the difference between a producer and a worker?

A producer adds jobs to a queue. A worker retrieves jobs and executes
their processing logic.

### Q4. Why return HTTP 202 for a queued job?

Because the request has been accepted for asynchronous processing, but
the work may not be complete yet.

### Q5. What is a retry?

A retry is another attempt to process a job after a failure. Backoff
controls how long the system waits before retrying.

### Q6. What is idempotency?

Idempotency means repeating the same operation does not cause unintended
duplicate effects. It is important because a job may be retried.

### Q7. Does a custom BullMQ job ID guarantee exactly-once processing?

No. It can help avoid duplicate queue entries while the job ID is
retained, but business-level idempotency is still required.

### Q8. What is a dead-letter queue?

A separate queue or storage path for jobs that have repeatedly failed,
allowing inspection and recovery. BullMQ does not automatically create a
separate DLQ for every queue.

### Q9. What is concurrency?

The number of jobs a worker can process at the same time.

### Q10. How is rate limiting different from concurrency?

Concurrency limits simultaneous in-progress work; rate limiting controls
processing over a time window.

### Q11. Why use a job-status endpoint?

The client can use the job ID to find out whether work is waiting,
active, completed, or failed without keeping the original HTTP request
open.

### Q12. How do you scale background processing?

Run more worker processes or instances, monitor throughput and backlog,
and check downstream capacity so scaling does not overload other
systems.

### Q13. What happens if the worker fails during a job?

Depending on the failure and configuration, BullMQ can recover the
stalled job and/or retry it. The processor should be idempotent because
the work may run again.

### Q14. When would you choose BullMQ instead of Kafka?

Choose BullMQ for Node.js background tasks that need job processing,
delays, retries, and worker concurrency. Kafka is more suited to durable
event streams, multiple independent consumer groups, retention, and
replay.

## 20. Quick Revision

Remember these core ideas:

-   Redis is the data store; BullMQ is the queue library.
-   The producer creates jobs; the worker processes them.
-   `Queue.add()` adds a job.
-   `Worker` executes the processor function.
-   HTTP `202` means accepted, not completed.
-   Use a job ID to check job status.
-   Retry transient failures with sensible backoff.
-   Use idempotency to protect business operations from duplicate
    effects.
-   A DLQ needs an intentional implementation and recovery strategy.
-   Concurrency controls simultaneous work.
-   Rate limiting controls processing rate.
-   Production systems need monitoring, security, retention, graceful
    shutdown, and Redis recovery planning.
-   BullMQ is a job queue; Kafka is an event-streaming platform.

## 21. Suggested Practice Tasks

Use the working `queue-demo` project to practise:

-   [ ] Submit two report jobs and observe their job IDs.
-   [ ] Add the status endpoint and check a job before and after
    completion.
-   [ ] Update progress from 0 to 100 and return it from the status
    endpoint.
-   [ ] Intentionally throw an error and observe retry behavior.
-   [ ] Add an idempotency key backed by a database or another durable
    store.
-   [ ] Implement and test a DLQ path for exhausted attempts.
-   [ ] Change worker concurrency and observe how many jobs run at once.
-   [ ] Add a rate limiter and observe how processing speed changes.
-   [ ] Add graceful shutdown handling.
-   [ ] Write down what should happen if Redis or an external API
    becomes unavailable.

------------------------------------------------------------------------

**Learning checkpoint:** You have covered the fundamentals of queues,
Redis + BullMQ setup, producers and workers, lifecycle and status
tracking, retry/backoff, progress, idempotency, DLQs, concurrency, rate
limiting, and production concerns. You are ready to begin Kafka with a
foundation for comparing job queues with event streams.
