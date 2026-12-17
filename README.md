# RedisDistro

An in-memory distributed queue system built using redis, it can be used as optimization layer to reduce the read pressures on our main db. The hot records can be stored inside of the redis queue, and reduce
our overall latency.This can be seen as layer that can be added to any project to increase overall efficiency. (based on the requirements ofc!)
---
## Architecture Overview

- **Producer API:** Accepts task enqueue requests via HTTP.
- **Redis:** Stores main queue, scheduled tasks, dead-letter queue, and metrics.
- **Worker:** Continuously processes and manages tasks, including retries and failures.

![Workflow Diagram](assets/redis.png)

---

## How It Works

1. **Enqueue:**  
   Producer API validates and pushes tasks to Redis (active redis or scheduled).
2. **Worker Loop:**  
   - Periodically moves due scheduled tasks to the main queue.
   - Pops tasks from the main queue and processes them (e.g., sends email) and also updates say process_count .
   - On failure, retries up to max attempts, then moves to dead-letter queue and also updates say failure_count.
   - Updates metrics for processed/failed tasks.
3. **Monitoring:**  
   Both API and worker expose metrics for queue health and throughput.

---

Create a `.env` file with your configuration:

```env
REDIS_URL=
QUEUE_KEY=
DEAD_KEY=
```
## Quick Start

### Install & Setup

```bash
git clone https://github.com/Saloni1707/RedisDistro.git
cd RedisDistro
npm install
```

### Start the Producer API

```bash
npm run producer
# Or: node src/producer/server.js
```

### Start a Worker Process

```bash
npm run worker
# Or: node src/worker/worker.js
```

---

## Usage

### Enqueue a Task

Send a POST request to enqueue an email job:

```http
POST /enqueue/email
Content-Type: application/json

{
  "to": "recipient@example.com",
  "subject": "Your Subject",
  "body": "Your message body",
  "runAt": "tomorrow 8am" 

}
```

**Response:**
```json
{ "message": "Task enqueued", "taskId": "..." }
```
---

## License

MIT © [Saloni1707](https://github.com/Saloni1707)
