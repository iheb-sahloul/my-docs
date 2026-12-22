# System Design

This module is ordered as a **learning path**: start at the top if you are new, jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the expert / open question (🔴).

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario, `R` = question reported from a real interview, `E` = exercise. Unknown acronym? See the [glossary](#glossary).

**Running example:** a small online shop, with products, orders and payments.

```mermaid
flowchart LR
  C[Customer: browser or app] --> S[Shop server] --> DB[(Database)]
```

That picture is the whole shop on day one. Each topic below adds one box or one rule, and explains why.

## 🧭 Study path

Follow the topics in this order; each one builds on the previous.

1. [What system design is](#topic-method)
2. [How a request travels](#topic-network)
3. [Numbers and estimation](#topic-numbers)
4. [Availability](#topic-availability)
5. [Growing from one server](#topic-scaling)
6. [The front door: load balancer and gateway](#topic-front-door)
7. [Storing data](#topic-storage)
8. [Caching and CDN](#topic-caching)
9. [Replication and consistency](#topic-replication)
10. [Partitioning and sharding](#topic-partitioning)
11. [Asynchronous processing](#topic-async)
12. [Real-time updates](#topic-realtime)
13. [Search](#topic-search)
14. [Reliability](#topic-reliability)
15. [Distributed coordination](#topic-coordination)
16. [Architecture styles](#topic-architecture)
17. [Operations and regions](#topic-operations)
18. [Security](#topic-security)
19. [Design exercises](#topic-design)

Then practise with the [real-world scenarios](#scenarios), the [reported questions](#reported), the [exercises](#exercises), the [oral quiz](#oral-quiz) and the [cheat-sheet](#cheat-sheet).

## 🗺️ The map: six problems {#p0}

Almost every system design question is one of **six problems**. Name the symptom first, then pick the tool. Do not pick tools first ("let's add Kafka!"): that is how designs get over-engineered.

| Symptom | Problem | Tools (cheapest first) | Topic |
|---|---|---|---|
| Too many reads? | Scale reads | DB indexing, caching, read replicas | [7](#topic-storage), [8](#topic-caching), [9](#topic-replication) |
| Too many writes? | Scale writes | Batching, async writes, sharding | [10](#topic-partitioning), [11](#topic-async) |
| Live updates? | Real-time | Long polling, server-sent events, WebSockets | [12](#topic-realtime) |
| Slow jobs? | Background jobs | Message queue, worker pool | [11](#topic-async) |
| Things will fail? | Reliability | Retries + backoff, idempotency, circuit breaker | [14](#topic-reliability) |
| Reads and writes fighting? | Split them | CQRS | [16](#topic-architecture) |

Three rules:

- **Measure before you fix.** "Slow" is not a symptom. "The `orders` query takes 2 s and runs 800 times per second" is.
- **Start with the cheapest tool** (an index before a cache, a cache before a replica, a replica before sharding).
- **Every tool has a price.** Caches go stale, replicas lag, queues duplicate, shards complicate queries.

### One example: the shop on Black Friday {#p7}

An online shop's "Black Friday" problems, each mapped to the right problem:

| What breaks | Problem | First fix |
|---|---|---|
| Product pages slow, DB CPU 90% on `SELECT` | Reads | index on `category_id`, cache product pages (5 min TTL + jitter) |
| Order inserts back up during the sale | Writes | batch the analytics events, queue them (async) |
| "Your order is being prepared" needs live status | Real-time | SSE on the order page |
| Confirmation email + invoice PDF slow the checkout | Slow jobs | queue + worker pool, return `202` |
| Payment provider times out sometimes | Reliability | timeout + backoff/jitter, idempotency key, circuit breaker with "try again later" fallback |
| Reports block checkouts | Split | read model / replica for reports (CQRS level 1–2) |

Notice that no single problem needed *everything*. Fix the one you can measure, then re-measure.

## 📘 Core topics (beginner → expert)

### 1. What system design is {#topic-method}

**Think of it like this:** an architect's plan before building a house. You ask who will live there and on what budget, draw the rooms, then decide where the pipes go. You do not start by buying bricks.

#### Q1. 🟢 What is system design? {#what-is-system-design}

**Answer:**

- **System design** is deciding which parts a piece of software needs (servers, databases, queues...), how they talk to each other, and why.
- The goal is a system that does the job, stays up, stays fast enough and costs a reasonable amount.
- There is no single right answer. Every choice is a **trade-off**: you gain something and you pay something.

**Example:** for the shop, "show a product" needs a server and a database. "Show a product to 100,000 people at once, even if one server dies" also needs several servers, a load balancer and a cache.

#### Q2. 🟢 What is the difference between functional and non-functional requirements? {#functional-non-functional-requirements}

**Answer:**

- **Functional** requirements: *what* the system does ("a customer can place an order").
- **Non-functional** requirements: *how well* it does it: how many users, how fast, how often it may be down, how fresh the data must be, how much it may cost.
- The functional ones give you the API and the data. The non-functional ones decide the architecture.

**Example:**

```text
Functional:      browse products, add to cart, pay, track the order
Non-functional:  10,000 orders/day, pages under 300 ms, 99.9% available,
                 never charge twice, a product price may be 1 minute old
```

#### Q3. 🟢 What steps do you follow in a system design interview, and how do you split the 45 minutes? {#steps-follow-system-design-interview}

**Answer:**

Follow these steps, in this order:

| Step | Time | What you do |
|---|---|---|
| 1. Requirements | 5 min | Ask what it must do (functional) and how well (scale, latency, consistency, availability) |
| 2. Estimation | 5 min | Rough numbers: requests per second, storage |
| 3. API and data model | 5 min | The endpoints and the main tables |
| 4. High-level design | 10 min | Boxes and arrows |
| 5. Deep dive | 15 min | The one or two parts the interviewer cares about |
| 6. Bottlenecks | 5 min | What breaks first, the trade-offs, what you would do next |

- Say your assumptions out loud ("I assume 100M daily users, 100 reads for 1 write"), so the interviewer can correct you early.
- Lead the conversation. The goal is to show a method, not to recite an architecture you memorised.

Example (a feed design, first 10 minutes):

```text
Clarify:  "100M DAU, read-heavy 100:1, p99 < 300 ms, a few seconds of staleness OK?"   <- non-functional requirements first
Numbers:  100M x 10 views/day = 10^9/day ~ 12k req/s avg, ~50k peak   <- numbers decide cache/sharding
API:      GET /feed?cursor=...&limit=20      POST /posts   <- cursor pagination (Q7)
Data:     posts(id, author, body, ts), follows(follower, followee)   <- then boxes and arrows (Q12), then deep dive
```

#### Q4. 🟢 What's the difference between high-level design (HLD) and low-level design (LLD)? {#high-level-design-hld-low}

**Answer:**

- **HLD (high-level design)** is the zoomed-out view: the big parts (app servers, database, cache, queue, CDN) and how a request moves between them. Questions: where is data stored, what breaks first as traffic grows?
- **LLD (low-level design)** zooms into one feature: which function handles it, which table and constraint, what happens if the user does it twice?
- In an interview and in a real design document, you start with HLD, then go down to LLD on one or two parts.

**Example ("like" button):** HLD says *where* likes live (app → DB → cache); LLD decides the exact mechanics.

```sql
-- LLD: the primary key makes a double like impossible, the counter moves only on a real insert
WITH ins AS (
  INSERT INTO likes (post_id, user_id) VALUES (:post, :user)
  ON CONFLICT DO NOTHING RETURNING 1
)
UPDATE posts SET like_count = like_count + 1
WHERE id = :post AND EXISTS (SELECT 1 FROM ins);
```

### 2. How a request travels {#topic-network}

**Think of it like this:** sending a letter. You look up the address (DNS), the post office routes it (IP), you choose registered post or a postcard (TCP or UDP), and the letter is written in a language both sides understand (HTTP).

#### Q5. 🟢 What happens between typing a shop's address and seeing the page? {#request-journey-dns-ip}

**Answer:**

1. **DNS** (Domain Name System), the phone book of the internet, turns `shop.example.com` into an **IP address** (the number of a machine on the network).
2. The browser opens a **TCP** connection to that address, on a **port** (443 for HTTPS).
3. A **TLS** handshake encrypts the connection and proves the server is really `shop.example.com`.
4. The browser sends an **HTTP** request (`GET /products/42`).
5. The request crosses the **CDN** and the **load balancer** to an app server, which reads the database and answers.
6. The browser draws the page and fetches images, CSS and JavaScript.

```mermaid
sequenceDiagram
  Browser->>DNS: where is shop.example.com?
  DNS-->>Browser: 203.0.113.10
  Browser->>Server: TCP + TLS handshake
  Browser->>Server: GET /products/42
  Server->>Database: SELECT ... WHERE id = 42
  Database-->>Server: row
  Server-->>Browser: 200 OK + HTML or JSON
```

**Example:** DNS answers are cached for a **TTL** (time to live). Lower the TTL *before* moving the shop to a new server, or some customers keep going to the old address for hours.

#### Q6. 🟢 TCP, UDP, HTTP, HTTPS: what is each one for? {#tcp-udp-http-tls}

**Answer:**

| Name | Job | Plain words |
|---|---|---|
| **IP** | Moves packets between machines | The address and the route |
| **TCP** | Reliable, ordered stream on top of IP | Registered post: lost packets are sent again |
| **UDP** | Single packets, no guarantee | A postcard: fast, may be lost. Video calls, games, DNS |
| **TLS** | Encryption and identity | A sealed envelope with a verified sender |
| **HTTP** | Request and response format | The language of the web: method, URL, headers, body |
| **HTTPS** | HTTP inside TLS | What every public site should use |

- **HTTP/1.1** handles one request at a time per connection. **HTTP/2** sends many on one connection. **HTTP/3** runs on **QUIC** (built on UDP), so one lost packet no longer blocks the other requests.
- Opening a connection costs round trips, so services **reuse** connections (keep-alive, connection pools).

**Example:**

```bash
curl -v https://shop.example.com/products/42
# * Trying 203.0.113.10:443...        <- TCP to the IP that DNS returned
# * SSL connection using TLSv1.3      <- TLS
# > GET /products/42 HTTP/2           <- HTTP
# < HTTP/2 200
```

#### Q7. 🟡 REST, gRPC or GraphQL — how do you choose, and how do you paginate a large list? {#rest-grpc-graphql-paginate-large}

**Answer:**

These are three ways to shape the conversation on top of HTTP:

| Style | Use it for | Price |
|---|---|---|
| **REST** | Public APIs built around resources, easy to cache | Fixed response shapes |
| **gRPC** | Service-to-service calls inside your system: binary, typed, streaming, low latency | Not readable by hand, limited in browsers |
| **GraphQL** | Many different clients that each want their own fields | Harder caching, must limit expensive queries |

For long lists, use **cursor (keyset) pagination** (`WHERE id < :last ORDER BY id DESC LIMIT 20`) rather than `OFFSET`:

- `OFFSET` reads and throws away all the skipped rows, so deep pages get slower.
- `OFFSET` skips or repeats rows when data changes between two requests.

More in the [REST API module](rest-api.md).

**Example:**

```text
GET /posts?limit=2            -> {"items":[{"id":98},{"id":97}], "next_cursor":"97"}
GET /posts?limit=2&cursor=97  -> SELECT ... WHERE id < 97 ORDER BY id DESC LIMIT 2   -- index seek, same cost on page 1 and page 10,000
                                 (a post inserted meanwhile does not shift the pages)
```

*See also:* [Persistence Q21](persistence-sql-postgres.md#offset-pagination-get-slower-less) for why `OFFSET` degrades and how keyset pagination works in SQL.

### 3. Numbers and estimation {#topic-numbers}

**Think of it like this:** cooking for guests. You do not count grains of rice, but you must know whether there are 4 guests or 400.

#### Q8. 🟢 What are latency, throughput and percentiles? {#latency-throughput-percentiles}

**Answer:**

- **Latency**: how long one request takes.
- **Throughput**: how many requests per second (**RPS** or **req/s**) the system handles.
- **Percentile**: **p99 = 800 ms** means 99% of requests are faster than 800 ms and 1% are slower. p50 is the median.
- Look at percentiles, not the average: the average hides the unlucky users.

**Example:**

```text
100 requests: 99 take 50 ms, 1 takes 5 s
average = 99.5 ms   <- looks fine
p50     = 50 ms
worst   = 5 s       <- one customer waited 5 s to pay
```

A highway is a good picture: latency is the time of your trip, throughput is the number of cars per hour. Near full capacity, latency climbs steeply.

#### Q9. 🟢 Which back-of-envelope numbers should you know by heart? {#back-envelope-numbers-know-heart}

**Answer:**

You need the order of magnitude, not precision.

| Quantity | Value |
|---|---|
| Seconds in a day | ~86,400 (≈ 10⁵) |
| 1M requests/day | ≈ 12 req/s average |
| Peak factor | 2–10× the average |
| RAM read | ~100 ns |
| SSD random read | ~100 µs |
| Same-datacenter round trip | ~0.5 ms |
| Cross-continent round trip | ~100–150 ms |
| Single Postgres node | ~1–10k simple queries/s, ~TBs of data |
| Single Redis node | ~100k ops/s |
| Typical app server (stateless) | ~1–5k req/s |
| Text record / image / one minute of video | ~1 KB / ~200 KB / ~50 MB |

**DAU** means daily active users.

**Example:** 100M DAU × 10 reads/day = 10⁹ reads/day ≈ 12k reads/s average, ~50k at peak → a few dozen app servers
plus a cache; 100M × 1 post/day × 1 KB ≈ 100 GB/day ≈ 36 TB/year of text only → needs sharding or object storage.

### 4. Availability {#topic-availability}

**Think of it like this:** a shop with one cashier. If that person is ill, the shop is closed. With two cashiers, it stays open, slower.

#### Q10. 🟢 What do "three nines", SLA, SLO and SLI mean? {#availability-nines-sla-slo}

**Answer:**

- **Availability** is the share of time (or of requests) for which the system works.

| Availability | Downtime per year | Per month (30 days) |
|---|---|---|
| 99% (two nines) | 3.65 days | 7.2 h |
| 99.9% (three nines) | 8.8 h | 43 min |
| 99.99% (four nines) | 53 min | 4.3 min |
| 99.999% (five nines) | 5 min | 26 s |

- **SLI** (indicator): what you measure, for example the share of successful requests.
- **SLO** (objective): the target your team sets, for example 99.9%.
- **SLA** (agreement): the promise in the contract, with a penalty. It is looser than the SLO.
- **Error budget**: what the SLO lets you break (0.1%). When it is used up, stop shipping risky changes and fix reliability.
- Each extra nine costs much more than the one before.

**Example:** parts in a chain multiply. App 99.9% × database 99.9% × payment provider 99.9% = **99.7%**, worse than any single part.

#### Q11. 🟢 What is a single point of failure, and how does redundancy remove it? {#redundancy-spof-failover}

**Answer:**

- A **single point of failure (SPOF)** is a part whose failure stops everything.
- **Redundancy** means having more than one.
- **Failover** means switching to the spare. A **health check** (a small "are you alive?" request) detects when to switch.
- **Active-passive**: the spare waits. **Active-active**: all copies serve traffic.
- **AZ** (availability zone): a separate datacenter in the same region. A **region** is a geographic area. Spread copies across them.

```mermaid
flowchart LR
  LB[Load balancer pair] --> A1[App, zone A]
  LB --> A2[App, zone B]
  A1 & A2 --> P[(Primary DB, zone A)]
  P -. replication .-> S[(Standby DB, zone B)]
```

**Example:** two components in parallel, each 99% available, are down together only 1% × 1% of the time: **99.99%**. This holds only if they do not fail for the same reason (same rack, same bad deployment).

### 5. Growing from one server {#topic-scaling}

**Think of it like this:** a food truck that becomes a chain. First a bigger grill, then a second cook, then a shared stock room, then more shops.

#### Q12. 🟢 A single server runs out of CPU and RAM. Walk through how the architecture evolves. {#single-server-runs-out-cpu}

**Answer:**

Each step fixes the bottleneck you actually observe:

1. **Bigger machine** (vertical scaling): cheapest, but has a ceiling.
2. **Load balancer + several app servers** (they must be stateless, see below).
3. The database is now the limit: **cache** frequent reads (Redis), then add **read replicas**.
4. Images and files go to **object storage + CDN**.
5. Slow or bursty work goes to a **queue + workers**.
6. When one primary database cannot take the writes: **shard**.

The mistake to avoid is jumping to step 6 on day one.

```mermaid
flowchart LR
  C[Client] --> CDN
  C --> LB[Load balancer]
  LB --> A1[App]
  LB --> A2[App]
  A1 & A2 --> R[(Redis cache)]
  A1 & A2 --> P[(Primary DB)]
  P --> RR[(Read replicas)]
  A1 & A2 --> Q[[Queue]] --> W[Workers]
  CDN --> S3[(Object storage)]
```

#### Q13. 🟡 Horizontal vs vertical scaling — what's the actual trade-off? {#horizontal-vertical-scaling-trade-off}

**Answer:**

| | Vertical (a bigger machine) | Horizontal (more machines) |
|---|---|---|
| Complexity | Simple: no code change | Load balancing, data split across nodes, network calls, more operations |
| Limit | The biggest machine money can buy | Practically none |
| Failure | One machine = single point of failure | One node can die |

Most systems scale vertically as far as is reasonable, then horizontally when the ceiling or the single point of failure becomes a real problem.

**Example:**

```text
Vertical: db.small -> db.large -> db.2xlarge -> db.8xlarge -> ... -> biggest instance money buys
          one machine, one failure domain, zero coordination code

Horizontal: 1 node -> 3 nodes -> 20 nodes -> ...
          needs: a load balancer, a partitioning/sharding scheme, replica consistency,
          and monitoring for N failure domains instead of one
```

**Why it's a trap:** "Just scale horizontally, it's more modern" is the naive answer. Name what it costs (partitioning, consistency, operations), and say when a bigger machine is still the right call.

#### Q14. 🟢 What does it mean for a service to be stateless, and why does it matter for scaling and resilience? {#service-stateless-matter-scaling-resilience}

**Answer:**

A **stateless** service keeps nothing about a user in its own memory or disk between two requests. Everything it needs comes with the request (a token) or from a shared store (database, Redis, object storage).

So any instance can serve any request, which means you can:

- add instances to scale out,
- replace a crashed instance without losing data,
- deploy one instance at a time and autoscale freely.

The state does not disappear; it moves to a part built to hold it. Where state sneaks in, and the fix:

| Hidden state | Fix |
|---|---|
| Sessions in server memory | Shared session store, or a signed token |
| Files on local disk | Object storage |
| In-process cache that differs between instances | Accept it, or use a shared cache |
| Scheduled job running on every instance | A lock or a leader ([Q63](#isn-distributed-lock-redis-set)) |
| Open WebSocket connections | A shared pub/sub channel between instances |

Local state is fine if losing it only costs speed, never correctness.

No sticky sessions are needed: plain round-robin is enough.

**Example:**

```text
Stateful:   POST /login  -> session kept in app-1's memory
            next request lands on app-2 -> 401, user logged out   <- sticky sessions needed, a crash loses every session
Stateless:  POST /login  -> signed JWT (or session id stored in Redis)
            any instance validates it -> kill app-1 at any time, nobody notices
```

#### Q15. 🟡 How do autoscaling and capacity planning work? {#autoscaling-capacity-planning}

**Answer:**

- **Capacity planning**: estimate the peak, divide by what one instance handles, add a margin.
- **Autoscaling**: add or remove instances automatically from a signal (CPU, requests per second, queue depth).
- Scaling takes minutes (start a machine, start the app, warm up), and a spike takes seconds. Keep spare room, and **pre-scale** before known events.
- Autoscaling the app does not scale the database. 50 instances with 20 connections each open 1,000 connections.

**Example:**

```text
Peak: 3,000 req/s. One instance: 500 req/s at 60% CPU.
3,000 / 500 = 6 instances, plus 2 spares (N+2) = 8
Rule: add an instance when average CPU > 60% for 2 minutes, remove one below 30% for 10 minutes
```

### 6. The front door: load balancer and gateway {#topic-front-door}

**Think of it like this:** the reception desk of a clinic. Visitors do not walk into any office; reception checks who they are and sends them to someone who is free.

#### Q16. 🟢 What is a load balancer, and what specific problem does it solve? {#load-balancer-specific-problem-solve}

**Answer:**

Adding a second server helps only if requests actually reach it. A **load balancer** sits in front of the servers and:

- sends each request to one of them,
- stops sending traffic to a server that is down.

It is the first part most designs add when they grow past one server.

**Example:**

```nginx
upstream app {
    least_conn;   # send to the instance with fewest active connections
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;   # 3 failures -> out of rotation for 10 s
    server 10.0.1.12:8080 max_fails=3 fail_timeout=10s;
}
server { listen 80; location / { proxy_pass http://app; } }
```

#### Q17. 🟢 Reverse proxy, L4 or L7 balancer, and which balancing algorithm? {#reverse-proxy-l4-l7-algorithms}

**Answer:**

- A **reverse proxy** stands in front of your servers and receives requests on their behalf: it handles TLS, compression, caching and routing. A load balancer is a reverse proxy that spreads load.
- **L4** (layer 4) balancers route TCP connections by IP and port: very fast, blind to the content.
- **L7** (layer 7) balancers read HTTP: they route by path or header, retry, and end TLS.

| Algorithm | How it picks | Good when |
|---|---|---|
| Round-robin | One after the other | Requests cost about the same |
| Weighted | Bigger servers get more | Servers differ |
| Least connections | The least busy | Request durations vary |
| Hash of IP or key | The same client goes to the same server | Local cache or sticky sessions |

The balancer itself must not be a single point of failure: run two, or use a managed one.

**Example:**

```text
/api/*     -> app servers        (L7 routing by path)
/images/*  -> object storage
TLS ends at the proxy; the app receives plain HTTP inside the private network
```

#### Q18. 🟡 What does an API Gateway centralize, and why put it in front of a microservices architecture? {#api-gateway-centralize-put-front}

**Answer:**

An **API gateway** is the single entry point in front of several backend services. It does once what each service would otherwise repeat:

- authentication and authorisation,
- rate limiting,
- routing, protocol translation, sometimes combining several responses.

The price: it is a new critical part. If it goes down, every service behind it is unreachable. So run it redundantly and keep it **thin**: no business logic.

**Example:**

```text
client -> [API Gateway: authn, rate-limit, route] -> user-service
                                                    -> order-service
                                                    -> notification-service

Gateway goes down -> every service behind it becomes unreachable, even though each
individual service is still healthy on its own.
```

**Why it's a trap:** Candidates present the gateway as pure benefit ("auth in one place!"). Say what happens when the gateway itself fails.

### 7. Storing data {#topic-storage}

**Think of it like this:** organising a library. Books on labelled shelves (tables), a card index to find them (indexes), and a warehouse for bulky objects (object storage).

#### Q19. 🟢 How do you choose between a relational (SQL) database and a NoSQL store when designing a system? {#relational-sql-database-nosql-store}

**Answer:**

Start from how you will read and write the data, and how correct it must be. Not from fashion.

**Relational (SQL)** is the default for data with relationships and rules (orders, payments, stock): **ACID** transactions, constraints, joins, and queries you did not plan for. One PostgreSQL primary with replicas goes very far.

**NoSQL** is a family; each kind answers one pressure:

| Kind | Example | Pick it for |
|---|---|---|
| Key-value / document | DynamoDB, Redis, MongoDB | Lookups by key at huge scale, flexible schema |
| Wide-column | Cassandra | Very high write volume, several regions, tunable consistency |
| Search engine | Elasticsearch, OpenSearch | Full-text and faceted search |
| Graph | Neo4j | Deeply connected data |
| Time-series | TimescaleDB, InfluxDB | Metrics over time |

What you usually give up: queries outside the planned access path, multi-row transactions and foreign keys. You design the data around the queries and keep duplicates consistent yourself.

A pragmatic rule: SQL is the **source of truth**; add a specialised store as a **copy** when a measured need appears. "Schema-less" is not a benefit by itself: the schema still exists, in your code.

Choose NoSQL as the **primary** store only for a reason you can name: more writes or data than one relational cluster can carry, key lookups that will never need joins, or writes from several regions.

**Example:**

```text
orders, payments, inventory     -> PostgreSQL (ACID, FK, joins, ad-hoc reports)
session by token, rate counters -> Redis (key lookup, sub-ms)
product search with facets      -> Elasticsearch (derived copy of the SQL data)
10M writes/s of device events   -> Cassandra / DynamoDB (partition key = device_id)   <- only here do you give up joins and transactions
```

#### Q20. 🟢 How do you model data, and when do you denormalise? {#data-modelling-normalisation}

**Answer:**

- List the things (customer, order, product) and their relationships (a customer has many orders).
- **Normalise**: store each fact once. No contradictions, easy updates, joins at read time.
- **Denormalise**: copy data to avoid joins. Faster reads, but every copy must be updated.
- Start normalised. Denormalise a specific read once it is measured as too slow.

**Example:**

```sql
CREATE TABLE orders (id bigint PRIMARY KEY, customer_id bigint REFERENCES customers, created_at timestamptz);
CREATE TABLE order_lines (order_id bigint REFERENCES orders, product_id bigint, quantity int,
                          unit_price numeric);  -- a copy on purpose: the price paid must not change later
```

#### Q21. 🟢 What do ACID, BASE and isolation levels mean? {#acid-base-isolation}

**Answer:**

- A **transaction** groups several changes so that they succeed or fail together.
- **ACID**: **A**tomic (all or nothing), **C**onsistent (rules stay true), **I**solated (concurrent transactions do not see each other's half-done work), **D**urable (committed data survives a crash).
- **BASE** (**B**asically **A**vailable, **S**oft state, **E**ventually consistent): the style of many distributed stores. Stay available, and let copies agree a bit later.
- **Isolation levels** choose how strict the "I" is, from weakest to strongest: read uncommitted, read committed (PostgreSQL default), repeatable read, serializable. Stronger means safer and more retries or waiting.

**Example:**

```sql
BEGIN;
UPDATE stock SET remaining = remaining - 1 WHERE product_id = 42 AND remaining > 0;  -- 0 rows: sold out, roll back
INSERT INTO orders(customer_id, product_id) VALUES (7, 42);
COMMIT;  -- both happen, or neither
```

Details and anomalies: [Persistence & SQL](persistence-sql-postgres.md).

#### Q22. 🟢 How does a database index make reads fast? {#database-index-reads}

An index is a sorted lookup structure (usually a B-tree) the database keeps next to the table, like the index at the back of a book. Without it, the database reads every row (a *full table scan*).

```sql
-- 10M rows, no index on email: scans all rows, ~2 s
SELECT * FROM users WHERE email = 'ana@example.com';

CREATE INDEX idx_users_email ON users(email);  -- <- now ~1 ms: jumps straight to the row

-- check that it is actually used:
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ana@example.com';  -- look for "Index Scan", not "Seq Scan"
```

**Pitfalls**

- Every index makes **writes slower** (each `INSERT`/`UPDATE` must also update the index) and uses disk. Don't index every column "just in case".
- Index only columns you filter, join or sort on. A column with 2 values (`is_active`) is rarely worth an index alone.
- A *composite* index `(a, b)` helps `WHERE a = ?` and `WHERE a = ? AND b = ?`, but **not** `WHERE b = ?` alone (column order matters).
- Functions defeat indexes: `WHERE lower(email) = ...` ignores the index on `email`. Create an index on `lower(email)` instead.
- `LIKE '%term'` (leading wildcard) cannot use a normal index.

**Upgrades:** composite and partial indexes (`WHERE status = 'PENDING'`), covering indexes (include the selected columns so the table isn't touched), full-text search for text (see [Q53](#search-feature-fit-design-just)).

#### Q23. 🟡 B-tree or LSM tree: why are some databases better at writes? {#btree-vs-lsm}

**Answer:** they organise data on disk differently.

| | B-tree (PostgreSQL, MySQL) | LSM tree (Cassandra, RocksDB) |
|---|---|---|
| Write | Updates pages in place: random disk writes | Buffers in memory, then writes sorted files in one go: sequential |
| Read | One walk down the tree | May check several files (a bloom filter skips most) |
| Background work | Vacuum, page splits | **Compaction**: merges files |
| Good for | Reads, transactions, general use | Very heavy writes, events, time series |

**Example:** a shop's orders fit a B-tree. 500,000 click events per second fit an LSM tree.

#### Q24. 🟢 File, block or object storage: where do images go? {#file-block-object-storage}

**Answer:**

| Kind | What it is | Use for |
|---|---|---|
| Block (EBS) | A raw virtual disk for one machine | Database files |
| File (NFS, EFS) | A shared folder tree | Legacy apps sharing files |
| Object (S3) | Files by key over HTTP, almost unlimited, cheap | Images, videos, backups, logs |

Do not store images in the database or on the app server's disk. Store them in object storage and keep only the **key** in the database.

**Example:**

```text
products(id=42, image_key="products/42/main.jpg")
upload:   the API returns a pre-signed URL (a temporary permission), the browser uploads straight to S3
download: CDN -> S3
```

### 8. Caching and CDN {#topic-caching}

**Think of it like this:** keeping the answers to common questions on a board at the library desk, instead of searching the shelves every time.

#### Q25. 🟢 What is caching, and what's the basic idea behind cache invalidation? {#caching-basic-idea-behind-cache}

**Answer:**

A **cache** keeps a copy of data in a faster place (memory, or close to the user), so that the expensive work (a slow query, a computation, a network call) is not repeated.

The hard part is **invalidation**: when the real data changes, the copy must be updated or expired, or users keep seeing old data. The basic tools:

- **TTL** (time to live): the copy expires after a while,
- delete the copy when the data is written,
- a write strategy (see below).

**Example:**

```text
SET product:42 '{"price":19.9}' EX 300   # cached for 5 min: the TTL bounds staleness
GET product:42   # hit: no DB query
-- price changes in the DB (source of truth)
DEL product:42   # explicit invalidation on write; next read refills
```

#### Q26. 🟢 How do you add a cache to an application? {#add-cache-aside-to-application}

A cache keeps a copy of an expensive answer in fast memory (Redis, in-process) so the next request skips the database. The standard recipe is **cache-aside**: look in the cache, on a miss read the DB and store the result.

```java
public Product getProduct(long id) {
    String key = "product:" + id;
    Product cached = redis.get(key);          // 1. look in the cache first
    if (cached != null) return cached;        // hit: no DB query at all
    Product p = repo.findById(id);            // 2. miss: ask the database
    redis.set(key, p, Duration.ofMinutes(5)); // 3. store it; the TTL bounds how stale it can get
    return p;
}

public void updateProduct(Product p) {
    repo.save(p);                  // write to the DB first
    redis.delete("product:" + p.id());  // then DELETE the key (don't update it); next read refills
}
```

**Pitfalls**

- **Stale data.** The cache can show the old price until the TTL ends or you delete the key. Always set a TTL, and decide how much staleness is acceptable per data type ([Q25](#caching-basic-idea-behind-cache), [Q29](#invalidate-cached-entry-race-hides)).
- **Cache stampede.** A popular key expires, 5,000 requests miss at the same moment and all hit the DB. Fix with jittered (randomised) TTLs and "only one request refills" locking ([S1](#after-deploy-every-cache-entry), [S7](#cache-expiring-hot-key-causes)).
- **Caching things that are cheap or rarely repeated** adds complexity for nothing. Cache what is *read often, changes rarely, and is costly to compute*.
- **Cache as the only copy.** Treat it as disposable. If Redis dies, the app must still work (slower) — see [R17](#redis-cache-crashes-unexpectedly-application).

**Upgrades:** write-through / write-behind strategies ([Q27](#cache-aside-write-write-behind)), a CDN for static or shared content ([Q30](#cdn-solve-help)), a two-level cache (in-process + Redis).

#### Q27. 🟡 Cache-aside, write-through or write-behind — how do you choose a caching write strategy? {#cache-aside-write-write-behind}

**Answer:**

| Strategy | How it works | Good | Price |
|---|---|---|---|
| **Cache-aside** (lazy loading) | The app reads the cache; on a miss it reads the database and fills the cache | Simple, only useful data is cached | First read is slow, stale until TTL or delete |
| **Write-through** | Every write goes to cache and database together | Cache stays up to date | Slower writes, caches data nobody may read |
| **Write-behind** (write-back) | Write to the cache, flush to the database later | Fastest writes | Data lost if the cache dies before the flush |

Keep a TTL with any of them, as a safety net.

**Example:**

```python
# Cache-aside
def get_user(id):
    if (u := cache.get(id)) is not None:
        return u
    u = db.query(id)
    cache.set(id, u, ttl=300)
    return u
```

**Why it's a trap:** "Just add a cache" without naming a strategy and its staleness and latency price is the anti-pattern. Choose one for the read/write ratio you have.

#### Q28. 🟢 What does a cache evict when it is full, and where can you cache? {#cache-eviction-layers}

**Answer:**

- **LRU** (least recently used): drop what was not read for the longest time. The usual default.
- **LFU** (least frequently used): drop what is rarely read. Good when popularity is stable.
- **FIFO** (first in, first out) and **random**: simple, less clever.
- **Hit ratio** = share of reads answered by the cache. Watch it: a low ratio means the cache is not helping.

Layers, from closest to the user:

```text
browser cache -> CDN -> reverse proxy -> in-process cache (Caffeine) -> Redis -> database's own memory
```

**Example:** Redis with `maxmemory 2gb` and `maxmemory-policy allkeys-lru` removes the least recently used keys instead of rejecting writes. More in [Caching & Redis](caching-redis.md).

#### Q29. 🟡 How do you invalidate a cached entry, and what race hides behind invalidate-on-write? {#invalidate-cached-entry-race-hides}

**Answer:**

Four ways to invalidate:

1. **TTL only**: simple; data is stale for at most the TTL.
2. **Delete on write** (after the database commit): fresher, but it has a race (below).
3. **Event-driven**: listen to database changes (**CDC**, change data capture) and delete the keys.
4. **Versioned keys** (`user:42:v17`): never delete, just read a new key.

Always keep a TTL as a safety net.

**Example:**

```text
T1 reader: cache miss, reads DB (old value)
T2 writer: updates DB, deletes cache key
T1 reader: writes OLD value into cache   <- stale until TTL
```

**Why it's a trap:** "Update the cache on write" has the same race, plus ordering problems. Deleting is safer than updating, and neither replaces a TTL.

#### Q30. 🟡 What does a CDN actually solve, and when does it not help? {#cdn-solve-help}

**Answer:**

A **CDN** (content delivery network) keeps copies on servers around the world, close to users. It lowers latency and takes load off your server.

- Very good for content that is **the same for everyone**: images, JavaScript and CSS, video, and pages that may be a few seconds old.
- Useless for **per-user, real-time** content: you would either serve one user's data to another, or cache so finely that nothing is shared.

**Example:**

```text
Cache-Control: public, max-age=86400          # product image — great CDN hit rate
Cache-Control: private, no-store               # "your account balance" — must not be cached
Cache-Control: private, max-age=0, must-revalidate  # personalized feed — edge can't help here
```

**Why it's a trap:** "Put a CDN in front of it" is not free speed. First check that the response can be shared between users.

### 9. Replication and consistency {#topic-replication}

**Think of it like this:** photocopies of the shop's order book in several offices. Reading is easy. Keeping every copy identical at every moment is the hard part.

#### Q31. 🟢 What is a read replica and what problem does it solve? {#read-replicas-scale-reads}

A read replica is a copy of the database that receives every change from the primary and serves only reads. Writes still go to the primary.

```text
            writes                      replication (async)
  App ───────────────► Primary ─────────────────────────► Replica 1
   │                                                  └──► Replica 2
   └─ reads (SELECT) ─────────────────────────────────────► Replica 1 / 2
```

```java
@Transactional(readOnly = true)   // <- routed to a replica by a routing DataSource
public List<Order> history(long userId) { ... }
```

**Pitfalls**

- **Replication lag.** Replicas are a little behind. A user saves a profile, the page reloads from a replica, and the old value appears ("it didn't save!"). Route the read-after-write to the primary for that user ([Q34](#read-own-writes-break-under), [S10](#user-immediately-re-reads-own)).
- Replicas only help **reads**. If writes are the problem, replicas change nothing (go to [topic 10](#topic-partitioning)).
- The primary is still a single point of failure for writes unless you set up failover ([Q32](#synchronous-asynchronous-database-replication-each)).

**Upgrades:** automatic failover, per-query routing ("this endpoint tolerates staleness"), then sharding when even the primary cannot keep up ([topic 10](#topic-partitioning)).

#### Q32. 🟡 What's the difference between synchronous and asynchronous database replication, and what does each trade off? {#synchronous-asynchronous-database-replication-each}

**Answer:**

| | Synchronous | Asynchronous |
|---|---|---|
| The client gets "OK" when | The replica also has the write | The primary has it |
| Write latency | Higher (waits for the slowest replica) | Lower |
| If the replica is unreachable | The write blocks or fails | Writes continue |
| Primary dies | No acknowledged write is lost | The latest writes can be lost |

Most large systems use **async** and monitor the **replication lag**, and keep **sync** for data where losing a few seconds is unacceptable.

**Example:**

```text
Sync:  client -> primary -> [wait for replica ack] -> ack to client   (higher latency, no lag)
Async: client -> primary -> ack to client -> (replica catches up later)  (lower latency, lag window)

Primary fails during the lag window -> failover promotes the replica ->
any write the replica hadn't yet applied is gone.
```

**Why it's a trap:** Async is not simply "worse": it buys latency and availability. And making everything sync "to be safe" makes all data pay for a guarantee only some of it needs ([Q35](#concrete-practical-choosing-eventual-consistency)).

#### Q33. 🟡 Leader-follower, multi-leader or leaderless replication? {#replication-topologies}

**Answer:**

| Setup | Who accepts writes | Good | Price | Examples |
|---|---|---|---|---|
| **Single leader** | One primary; followers copy it | Simple, no write conflicts | The leader limits writes; failover needed | PostgreSQL, MySQL |
| **Multi-leader** | Several leaders, often one per region | Local writes, survives a region | Two leaders can change the same row: **conflicts** | Multi-region setups |
| **Leaderless** | Any replica; the client writes to several | No failover step, very available | You tune quorums and repair differences | Cassandra, Dynamo-style stores |

```mermaid
flowchart LR
  W[Writes] --> L[(Leader)]
  L --> F1[(Follower)]
  L --> F2[(Follower)]
```

**Example:** two leaders accept "change the address of order 42" at the same second with different addresses. One must win (**last write wins**, the other is silently lost), or the application must merge them.

#### Q34. 🟡 Why does read-your-own-writes break under asynchronous replication, and how do you fix it for the data that needs it? {#read-own-writes-break-under}

**Answer:**

With async replication the primary says "OK" before replicas have the write. If the same user's next read goes to a lagging replica, they see the old value: "I just saved this, where did it go?"

Fixes:

- after a write, send that user's reads to the **primary** for a short time,
- remember the write position, and use a replica only if it has caught up to it,
- show what the user just wrote on screen, without reading it again.

**Example:**

```text
t=0.00  user PATCHes /profile {bio: "new bio"} -> primary commits, acks -> client shows "saved"
t=0.05  client re-fetches /profile to confirm -> load balancer routes to replica-3
t=0.05  replica-3 hasn't applied the write yet -> returns bio: "old bio"
        user sees their own save appear to have been silently reverted
```

**Why it's a trap:** This is not the same as "eventual consistency is fine". Someone else seeing old data is usually invisible; the *writer* seeing old data looks like a bug.

#### Q35. 🟡 Give a concrete, practical example of choosing eventual consistency over strong consistency, and explain why it's the right call there. {#concrete-practical-choosing-eventual-consistency}

**Answer:**

**Eventual consistency** means: copies may differ for a moment, then agree. **Strong consistency** means: every read sees the latest write.

- A **like count** can be a few seconds old; nobody is harmed. Making it strongly consistent would add latency and reduce availability for nothing.
- A **stock count at checkout** or an **account balance** cannot: being stale means selling the last item twice or spending money twice.

**Example:**

```text
Like count:       read from any replica, cached, off by a few -> nobody notices
Checkout balance:  read must reflect the latest committed write, or two concurrent
                    checkouts can both succeed against the same last unit of stock
```

**Why it's a trap:** "Eventual everywhere for scale" and "strong everywhere to be safe" are both wrong. Decide per piece of data, from what a stale value costs.

#### Q36. 🟡 What consistency models exist, and what is a quorum (R + W > N)? {#consistency-models-quorum}

**Answer:**

| Model | Promise |
|---|---|
| **Strong** (linearizable) | Every read sees the latest write, as if there were one copy |
| **Causal** | Cause is seen before effect (a reply never appears before the question) |
| **Read-your-writes** | You always see your own changes |
| **Monotonic reads** | You never see data go back in time |
| **Eventual** | Copies agree in the end |

A **quorum** tunes this. With **N** copies, a write waits for **W** of them and a read asks **R** of them. If **R + W > N**, at least one copy read has the latest write.

**Example:**

```text
N = 3
W = 2, R = 2  -> 2 + 2 > 3: reads see the latest write, one node may be down
W = 1, R = 1  -> fastest, may read old data
W = 3, R = 1  -> fast reads, but writes fail if any node is down
```

A quorum alone does not give full linearizability (concurrent writes and failed partial writes still need handling).

#### Q37. 🟡 Explain the CAP theorem with a concrete example — why can't a distributed system have all three? {#cap-theorem-concrete-distributed-system}

**Answer:**

**CAP** stands for Consistency, Availability, Partition tolerance. A **partition** is a network cut between nodes, and in a real system it will happen. **During** that cut you must choose:

- **CP**: stay correct, refuse some requests (ZooKeeper, etcd).
- **AP**: keep answering, accept that both sides differ for a while, and merge later (Cassandra in its usual settings, a shopping cart).

It is a choice per use case: a bank ledger leans CP, "add to cart" leans AP.

**Example:**

```text
Network link between region A and region B drops for 90 seconds.

CP system (etcd-style):
  region B (minority side) -> write request -> "unavailable: no quorum" (fails loudly)
  region A (majority side) -> keeps serving, single source of truth preserved

AP system (Cassandra-style, quorum relaxed to ONE):
  region A -> accepts writes locally
  region B -> also accepts writes locally
  partition heals -> both sides' writes get reconciled/merged, possibly with conflicts
```

**Why it's a trap:** "Pick two of three" is misleading: partition tolerance is not optional. The real choice is C or A *during a partition*, and you should say which failure is worse here: a stale read or a rejected request.

#### Q38. 🟡 CAP gets quoted in every interview — what does PACELC add? {#cap-gets-quoted-every-interview}

**Answer:**

CAP only speaks about partitions. **PACELC** adds the normal day:

- if there is a **P**artition, choose **A** or **C**;
- **E**lse, choose **L**atency or **C**onsistency.

Copying synchronously to another region gives consistency but adds a cross-region round trip to every write. Copying asynchronously is fast but readers may see old data. Partitions are rare; latency is paid on every request.

**Example:**

```text
DynamoDB (default)  : PA/EL  -> available in a partition, low latency, eventually consistent reads
Spanner / CockroachDB: PC/EC  -> consistent always, pays commit-wait / cross-region latency
```

**Why it's a trap:** Do not label a database "CP" or "AP" as if it were fixed. Many let you choose per operation; name the latency cost of each choice.

### 10. Partitioning and sharding {#topic-partitioning}

**Think of it like this:** a post office with several counters, each serving a range of surnames. More counters serve more people, but someone must know which counter to use.

#### Q39. 🟢 What are partitioning and sharding, and when do you need them? {#sharding-partitioning-methods}

**Answer:**

- **Partitioning**: splitting one big table into pieces. **Sharding**: putting those pieces on **different machines**.

| Method | Rule | Good | Risk |
|---|---|---|---|
| **Range** | Orders of January here, February there | Range queries, easy to archive | The newest partition gets all writes |
| **Hash** | `hash(user_id) % 4` | Even spread | Range queries hit every shard |
| **Directory** | A lookup table says where each key lives | Flexible moves | One more thing that must be fast and available |
| **Vertical** | Split columns or tables by domain | Simple first step | Does not help one huge table |

Split the data across several databases (*shards*), each holding a slice, so writes are spread out. A **shard key** decides where a row lives, e.g. `shard = hash(user_id) % 4`.

```text
user_id 17 ─ hash ─► Shard B     user_id 18 ─ hash ─► Shard D
Each shard handles ~1/4 of the writes and holds ~1/4 of the data.
```

**Pitfalls**

- **Sharding is the last resort**, not the first. It makes joins across shards, transactions across shards and re-balancing hard. Try indexes, batching, bigger hardware and partitioning inside one DB first ([Q13](#horizontal-vertical-scaling-trade-off)).
- **Bad shard key = hot shard.** Sharding by `country` puts most traffic on one shard; sharding by `created_at` sends all new writes to the newest shard ([Q40](#database-shard-key-happens-bad), [S11](#one-database-shard-consistently-far)).
- `hash % N` reshuffles almost every row when you change N. Use consistent hashing or a lookup directory ([Q41](#consistent-hashing-used-distributed-caches)).
- Queries that don't include the shard key must ask **every shard** (scatter-gather) and get slow.

**Upgrades:** consistent hashing, a directory service, per-tenant shards, or a database built for horizontal writes (Cassandra, DynamoDB, CockroachDB) when you know up front you'll need it.

#### Q40. 🟡 How do you choose a database shard key, and what happens with a bad choice? {#database-shard-key-happens-bad}

**Answer:**

The **shard key** decides which shard holds a row. A good key spreads both data and, above all, **traffic**.

A bad key makes a **hot shard**:

- few distinct values (`country`, when 80% of users are in one country),
- skewed activity (a few accounts do most of the work).

Fixing it later means **re-sharding** a live system, one of the most painful migrations. Choose carefully before building around it.

**Example:**

```text
Sharded by `country`: 4 shards, one per region
  shard(US) -> 80% of all users and all traffic  <- hot shard
  shard(NZ), shard(IS), shard(LU) -> nearly idle

Cluster-wide CPU on the main dashboard reads "35% utilized" while shard(US) sits at 95%.
```

**Why it's a trap:** Averages hide a hot shard: the cluster looks 35% busy while one shard is at 95%. Watch each shard.

#### Q41. 🟡 What is consistent hashing, and why is it used for distributed caches and sharding instead of simple modulo hashing? {#consistent-hashing-used-distributed-caches}

**Answer:**

With `hash(key) % N`, changing N (a server added or removed) moves **almost every key**. For a cache, that empties it at once and the database gets all the traffic.

**Consistent hashing** puts servers and keys on an imaginary ring. A key belongs to the next server clockwise. Adding or removing a server moves only the keys between it and its neighbour.

In practice each server gets many points on the ring (**virtual nodes**), so the load stays even.

**Example:**

```text
Modulo, N=4->5 servers:  hash(key) % 4  vs  hash(key) % 5  -> ~80% of keys remap

Consistent hashing, ring with a 5th server added:
  only the keys between the new server and its counter-clockwise neighbor move
  -> roughly 1/5 of keys remap, not 4/5
```

**Why it's a trap:** "Consistent hashing helps" is a name, not an explanation. Be able to say why only that slice of keys moves.

#### Q42. 🟡 Why not use auto-increment IDs or random UUIDs everywhere in a distributed system? {#auto-increment-ids-random-uuids}

**Answer:**

- **Auto-increment** (1, 2, 3...) needs one central counter, and reveals how many orders you have.
- **Random UUIDs** (UUIDv4) need no coordination, but insert at random places in a B-tree index, which slows writes.
- Prefer **time-ordered ids**: UUIDv7, ULID or Snowflake.

Details: [Persistence](persistence-sql-postgres.md#auto-increment-bigint-random-uuid). The generator itself is designed in [Q77](#design-distributed-unique-id-generator).

### 11. Asynchronous processing {#topic-async}

**Think of it like this:** a restaurant. The waiter gives your order to the kitchen on a ticket and goes to the next table. Cooks pick up tickets when they are free.

#### Q43. 🟢 When do you put a message queue in a design, and what does it buy you? {#put-message-queue-design-buy}

**Answer:**

A **message queue** stores messages between a **producer** (who sends) and a **consumer** (who processes). Use it when the sender must not wait:

- **Decoupling**: the sender works even if the receiver is down.
- **Load levelling**: a spike becomes a waiting line instead of an outage.
- **Retry**: failed messages are tried again; hopeless ones go to a **dead-letter queue (DLQ)**.

The price: the result comes later (eventual consistency), messages can arrive **twice** so consumers must be idempotent (doing it twice = doing it once), order needs thought, and there is one more thing to run.

Use it for emails, thumbnails, indexing, analytics. Not when the user needs the answer now.

**Example:**

```text
POST /signup -> INSERT user -> publish user.created -> 201 (fast)
consumers: welcome-email | analytics | search-index (independent, each retries then DLQ)
spike: 5k msg/s in, workers do 1k/s -> backlog grows 4k/s during the spike, drains after;
without the queue the same spike hits the email provider directly and times out.
```

#### Q44. 🟢 How do you move a slow task out of an HTTP request? {#background-jobs-message-queue}

**Symptom:** a request sends an email, builds a PDF or calls a slow partner. The user watches a spinner and requests time out. If the user does not need the result to see the response, do not do it inside the request.

```text
Browser ─ POST /reports ─► API ─ put job in queue ─► returns 202 + jobId (in ~20 ms)
                                      │
                            Queue ◄───┘
                              ├──► Worker 1 ─► builds PDF ─► stores file, marks job DONE
                              └──► Worker 2
Browser ─ GET /reports/jobId ─► "RUNNING" ... later "DONE" + download link
```

A queue (RabbitMQ, SQS, Kafka, Redis streams) stores jobs durably between the producer (API) and consumers (workers). It decouples them: the API doesn't care if workers are slow, restarting or scaled up.

```java
// producer: fast, returns immediately
@PostMapping("/reports")
public ResponseEntity<?> create(@RequestBody ReportRequest req) {
    String jobId = jobs.createPending(req);           // save the job row: status PENDING
    rabbit.convertAndSend("reports", new ReportJob(jobId));
    return ResponseEntity.accepted().body(Map.of("jobId", jobId));  // 202 Accepted
}
```

**Pitfalls**

- **At-least-once delivery.** If a worker crashes mid-job, the message is delivered again, so the same job may run twice. The job must be **idempotent** ([topic 14](#topic-reliability)): e.g. "if report X is already DONE, skip".
- **Poison messages.** A job that always fails will be retried forever and block progress. Limit attempts and move it to a **dead-letter queue (DLQ)** for humans to inspect.
- **Backlog hides problems.** The API looks healthy while the queue grows for hours. Alert on queue depth and *age of the oldest message* ([S3](#message-queue-backlog-grows-hours), [Q59](#backpressure-load-shedding-keep-overloaded)).
- Don't lose the job between "save to DB" and "publish to queue" — use the outbox pattern ([Q48](#update-database-publish-event-losing)).
- Unbounded queues turn an outage into a huge delayed storm; bound them.

**Upgrades:** priority queues (password-reset email before the newsletter), delayed/scheduled jobs ([Q84](#design-distributed-job-scheduler-cron)), per-tenant queues so one customer can't starve others.

#### Q45. 🟡 How many workers do you need? {#worker-pool-sizing}

A fixed number of workers that take jobs from the queue. The pool size is your **concurrency limit**: it protects the database and partners from being flooded.

```java
@RabbitListener(queues = "reports", concurrency = "4-8")   // 4 to 8 parallel workers
public void handle(ReportJob job) {
    if (jobs.isDone(job.id())) return;     // idempotent: safe if delivered twice
    byte[] pdf = generator.build(job);
    storage.save(job.id(), pdf);
    jobs.markDone(job.id());               // ack the message only after this succeeds
}
```

**Pitfalls**

- **Too few workers** → backlog grows; **too many** → you overload the database or the third-party API you call. Size the pool from the numbers: jobs/s × seconds per job = workers needed (100 jobs/s × 0.5 s ≈ 50 workers).
- Don't hold a DB transaction open while calling a slow external service.
- Give each job a **timeout** so a hung job doesn't occupy a worker forever.
- On shutdown, finish or hand back in-flight jobs (graceful shutdown) instead of killing them.

**Upgrades:** autoscale workers on queue depth (Kubernetes KEDA), separate pools for fast and slow jobs, a workflow engine (Temporal, Step Functions) for multi-step jobs that need state and retries.

#### Q46. 🟡 Queue or publish/subscribe, and what do "at most / at least / exactly once" mean? {#queue-vs-pubsub-delivery-guarantees}

**Answer:**

- **Queue**: each message is handled by **one** worker (share the work).
- **Publish/subscribe**: each message is delivered to **every** subscriber group (announce a fact: "order placed").
- **Kafka** is a log: messages stay, each consumer group reads at its own pace, and order is kept inside one **partition**.

| Guarantee | Meaning | Risk |
|---|---|---|
| At most once | Sent, never retried | Loss |
| **At least once** | Retried until acknowledged | Duplicates (the usual choice) |
| Exactly once | Not achievable end to end across systems | Get the effect with at-least-once + idempotent processing |

**Example:**

```text
OrderPlaced (key = order id)
  -> email group:     sends the confirmation
  -> analytics group: counts the sale
  -> stock group:     reserves the items
```

More in [Messaging](messaging-rabbitmq-kafka.md).

#### Q47. 🟡 How do you absorb more writes than the database can take? {#batching-async-writes}

Reads can be cached; writes cannot: each one must reach durable storage. Before adding machines, group the writes, then delay them.

**Batching**

Group many small writes into one bigger operation. Each round trip and each transaction commit has a fixed cost; paying it once for 500 rows beats paying it 500 times.

```sql
-- slow: 1,000 round trips, 1,000 commits
INSERT INTO events(user_id, type) VALUES (1, 'click');   -- x1000

-- fast: 1 round trip, 1 commit
INSERT INTO events(user_id, type) VALUES (1,'click'), (2,'view'), ... ;  -- 1000 rows
```

```java
// Spring JDBC: send rows in chunks of 500
jdbc.batchUpdate("INSERT INTO events(user_id, type) VALUES (?, ?)", events, 500,
    (ps, e) -> { ps.setLong(1, e.userId()); ps.setString(2, e.type()); });
```

**Pitfalls**

- Bigger batches mean **more latency** for the first item (it waits for the batch to fill) and **more loss** if the process crashes before flushing. Flush on *size or time*, whichever first (e.g. 500 rows or 200 ms).
- One bad row can fail the whole batch. Decide: retry rows one by one, or send bad rows to a dead-letter table.
- Huge batches hold locks and bloat the transaction log. Keep them moderate (hundreds to a few thousand).

**Upgrades:** `COPY` (Postgres bulk load), write buffers that flush on a timer, then async writes (below).

**Async writes**

Accept the write quickly, put it in a durable queue or log, and let a consumer write it to the database at the pace the database can handle. The user gets a fast response ("received"), not "stored".

```text
Client ─► API ─► Queue (Kafka/RabbitMQ) ─► Consumer ─► Database
          └ returns 202 Accepted        (absorbs spikes; the DB sees a steady stream)
```

**Pitfalls**

- The client can't read its own write right away (the data isn't stored yet). Return an id and let the UI show "pending", or poll for status.
- Order and duplicates: queues usually deliver *at least once*, so consumers must be idempotent ([topic 14](#topic-reliability)).
- If the queue is down or full, you've moved the failure, not removed it. Bound the queue and monitor lag (see [Q59](#backpressure-load-shedding-keep-overloaded), [S3](#message-queue-backlog-grows-hours)).
- Don't use this for writes where the user needs an immediate yes/no (payment authorisation, seat booking).

**Upgrades:** partitioned log (Kafka) for ordering per key, the outbox pattern so "save + publish" can't half-succeed ([Q48](#update-database-publish-event-losing)).

#### Q48. 🟡 How do you update the database *and* publish an event without losing one of them? {#update-database-publish-event-losing}

**Answer:**

The problem: "save the order, then publish `OrderPlaced`" can crash between the two.

The **transactional outbox**:

1. In **one** local transaction, write the order row **and** an `outbox` row.
2. A relay reads the outbox and publishes the event (at least once).
3. Consumers are idempotent, so a repeat does no harm.

Details: [Messaging outbox](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve) and [dual write vs polling vs CDC](messaging-rabbitmq-kafka.md#compare-dual-writes-polling-outbox).

#### Q49. 🟡 Batch or stream processing? {#batch-vs-stream-processing}

**Answer:**

| | Batch | Stream |
|---|---|---|
| Processes | A big set of data at once, on a schedule | Each event as it arrives |
| Delay | Minutes to hours | Milliseconds to seconds |
| Tools | Spark, SQL jobs, Airflow to schedule | Kafka Streams, Flink |
| Example | The nightly sales report | Fraud alert at payment time |

Streaming is harder to run (late events, state, replay). If a result once an hour is enough, use batch.

**Example:**

```text
batch:  every night  SELECT day, sum(total) FROM orders GROUP BY day
stream: OrderPaid -> add to the running total of the current minute -> live dashboard
```

### 12. Real-time updates {#topic-realtime}

**Think of it like this:** waiting for a parcel. You can phone every few minutes, stay on the line until there is news, or ask to be texted.

#### Q50. 🟢 How can the server tell the browser that something changed? {#realtime-long-polling}

**Symptom.** The user should see changes without refreshing: chat messages, a driver moving on a map, a live score, a notification badge. Plain HTTP only lets the client ask; the server can't speak first. Three ways to get around that:

| | Long polling | Server-sent events (SSE) | WebSocket |
|---|---|---|---|
| Direction | server → client (client re-asks) | server → client only | both ways |
| Connection | repeated HTTP requests, each held open | one long HTTP response | one persistent upgraded TCP connection |
| Built-in reconnect | you write it | yes (`EventSource`) | you write it |
| Works through proxies | everywhere | almost everywhere | usually, needs config |
| Use for | simple, rare updates, legacy | notifications, live feeds, dashboards, progress bars | chat, games, collaborative editing |

**Rule of thumb:** start with the simplest one that fits. If the server only *pushes*, use SSE. Reach for WebSocket only when the client also sends a lot of messages.

**Long polling**

The client asks "anything new?" and the server **holds the request open** until there is news (or ~30 s pass), then answers; the client immediately asks again.

```js
async function poll() {
  while (true) {
    const res = await fetch('/updates?since=' + lastId);  // server waits up to 30 s
    if (res.status === 200) { render(await res.json()); lastId = ...; }
    // 204 (nothing new) -> just loop and ask again
  }
}
```

**Pitfalls:** every update costs a full HTTP request/response (headers, auth); a gap between two requests can miss events, so always send "since last id". Many waiting requests tie up threads on blocking servers.
**Upgrade:** move to SSE or WebSocket when you need lower latency or have many clients.

#### Q51. 🟢 When are server-sent events enough? {#server-sent-events}

One normal HTTP response that never ends; the server writes `data: ...` lines whenever it wants. The browser's `EventSource` reconnects automatically and can resume with `Last-Event-ID`.

```java
@GetMapping(value = "/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter track(@PathVariable long id) {
    SseEmitter emitter = new SseEmitter(0L);          // no timeout
    registry.add(id, emitter);                          // later: emitter.send("PREPARING")
    emitter.onCompletion(() -> registry.remove(id, emitter));  // <- clean up or you leak memory
    return emitter;
}
```

```js
const es = new EventSource('/orders/42/events');
es.onmessage = e => showStatus(e.data);
```

**Pitfalls:** one-way only; browsers limit ~6 connections per domain on HTTP/1.1 (fine on HTTP/2); proxies that buffer responses can delay events (disable buffering, send a periodic comment as heartbeat).
**Upgrade:** WebSocket if the client must send frequent messages too.

#### Q52. 🟡 What do WebSockets change, and what do they cost? {#websockets-cost}

A single TCP connection upgraded from HTTP (`Upgrade: websocket`) that stays open; both sides send messages at any time with very low overhead.

```js
const ws = new WebSocket('wss://chat.example.com/ws');   // wss = encrypted
ws.onmessage = e => addMessage(JSON.parse(e.data));
ws.send(JSON.stringify({ room: 'general', text: 'hi' }));
```

**Pitfalls**

- **Connections are stateful**, so you can't treat servers as "just stateless" ([Q14](#service-stateless-matter-scaling-resilience)). With 3 servers, user A and user B may be connected to different ones. Use a pub/sub channel (Redis, Kafka) or a user → gateway map to forward messages ([Q87](#design-chat-system-like-whatsapp)).
- 100,000 open connections use memory and file descriptors; plan capacity per node and scale out gateways separately from business logic.
- You must write reconnection with backoff (see [topic 14](#topic-reliability)), heartbeats (ping/pong) to detect dead connections, and authentication on connect (tokens expire while the socket stays open).
- Load balancers need WebSocket support and long idle timeouts.
- On reconnect the client may have missed messages: give messages ids/sequence numbers and let the client ask "everything after #1234".

**Upgrades:** a managed gateway (API Gateway WebSocket, Pusher, Ably) instead of running your own, or a library with fallbacks (Socket.IO).

### 13. Search {#topic-search}

**Think of it like this:** the index at the back of a book: look up a word, get the page numbers.

#### Q53. 🟢 How does a search feature fit in a design? Why not just `LIKE '%term%'` on the primary database? {#search-feature-fit-design-just}

**Answer:**

`LIKE '%laptop%'` cannot use a normal index: it reads every row. Search needs an **inverted index** (word → list of documents), with ranking, word forms (run, running) and typo tolerance.

- Tools: PostgreSQL full-text search, or Elasticsearch / OpenSearch.
- The search index is a **copy**. SQL stays the source of truth, changes flow to the index through an outbox or CDC, and the index can always be rebuilt.
- Because of that, search is slightly behind (eventually consistent).
- Start with PostgreSQL if data is small; move to a search engine when relevance, filters or volume require it.

More in [Elasticsearch & OpenSearch](elasticsearch-opensearch.md).

In PostgreSQL the index is a `tsvector` column; engines rank results with a formula such as **BM25** and add facets (filters with counts).

**Example:**

```sql
-- scans the whole table: a leading wildcard cannot use a B-tree index
SELECT id FROM products WHERE title LIKE '%laptop%';

-- Postgres full-text: inverted index (GIN) + ranking
ALTER TABLE products ADD COLUMN tsv tsvector GENERATED ALWAYS AS
  (to_tsvector('english', title || ' ' || coalesce(description, ''))) STORED;
CREATE INDEX ON products USING gin (tsv);
SELECT id FROM products WHERE tsv @@ plainto_tsquery('english', 'laptop bag')
ORDER BY ts_rank(tsv, plainto_tsquery('english', 'laptop bag')) DESC LIMIT 20;
```

### 14. Reliability {#topic-reliability}

**Think of it like this:** phoning a busy colleague. You do not wait for ever (timeout), you call back a bit later (retry with backoff), you avoid giving the same instruction twice (idempotency), and after many failures you stop calling for a while (circuit breaker).

Networks drop packets, services restart, partners time out. At scale something is *always* failing. The goal is not "never fail" but "fail in a way users barely notice and that does not make things worse".

#### Q54. 🟢 Why put a timeout on every call, and what is a bulkhead? {#timeouts-bulkheads}

**Answer:**

- A **timeout** is the longest you wait. Without one, a silent dependency holds your threads until none are left.
- Set a **connect** timeout and a **read** timeout, shorter than your own caller's timeout.
- A **bulkhead** gives each dependency its own limited pool, like watertight compartments in a ship: one can flood without sinking the rest.
- **Graceful degradation**: hide or simplify a non-essential feature instead of failing the page.

**Example:**

```java
var client = HttpClient.newBuilder().connectTimeout(Duration.ofMillis(500)).build();
var request = HttpRequest.newBuilder(uri).timeout(Duration.ofSeconds(2)).build();  // never wait more than 2 s

var recoPermits = new Semaphore(10);   // bulkhead: at most 10 calls to recommendations at once
if (!recoPermits.tryAcquire()) return popularProducts();
```

#### Q55. 🟢 How do you retry safely? {#retries-backoff-jitter}

A transient failure (timeout, `503`) often succeeds a moment later, so try again. But **wait longer each time** (exponential backoff: 1 s, 2 s, 4 s, 8 s) and add **jitter** (a random amount), so thousands of clients do not all retry at the same instant.

```java
Duration delay = Duration.ofMillis(200);
for (int attempt = 1; attempt <= 4; attempt++) {
    try { return client.call(); }                       // always set a timeout on this call
    catch (TransientException e) {
        if (attempt == 4) throw e;                       // give up: cap the attempts
        long jitter = ThreadLocalRandom.current().nextLong(delay.toMillis() / 2 + 1);
        sleep(delay.toMillis() + jitter);                // 200, 400, 800 ms + random
        delay = delay.multipliedBy(2);
    }
}
```

**Pitfalls**

- **Retry storm.** If a service is already struggling and every client retries 3 times, load triples exactly when it can least afford it. Cap attempts, use jitter, and use a *retry budget* (retries ≤ ~10% of traffic) ([S14](#slow-dependency-triggers-full-system)).
- **Retry only what is retryable**: timeouts, `502/503/504`, `429` (respecting `Retry-After`). Never retry `400`/`404`/validation errors — they will fail the same way.
- **Retry at one layer only.** If A retries B and B retries C and C retries D, 3 × 3 × 3 = 27 calls hit D.
- Retrying a write without protection can **duplicate** it (next tool).
- No timeout = no failure signal. Always set connect and read timeouts.

**Upgrades:** libraries (Resilience4j `@Retry`, Spring Retry), retry budgets, and a dead-letter queue for background jobs once retries run out.

#### Q56. 🟢 What is idempotency and how do you implement it? {#idempotency-basics}

An operation is **idempotent** if doing it twice has the same effect as doing it once. `PUT /users/1 {name: "Ana"}` is naturally idempotent. "Charge 50 €" is not: if the response is lost and the client retries, the customer is charged twice.

The fix: the client generates a unique **idempotency key** per logical action and sends it with every retry. The server remembers the result for that key.

```http
POST /payments
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7
{"amount": 50, "currency": "EUR"}
```

```sql
-- the database enforces "only once" even under concurrent retries
CREATE TABLE payments (
  idempotency_key text PRIMARY KEY,   -- <- unique constraint is the real guard
  status text, response jsonb
);
INSERT INTO payments(idempotency_key, status) VALUES (:key, 'PROCESSING')
ON CONFLICT (idempotency_key) DO NOTHING;   -- 0 rows inserted => duplicate: return the stored response
```

**Pitfalls**

- "Check if it exists, then insert" in application code is a **race**: two concurrent retries both pass the check. Use a unique constraint or atomic insert ([Q57](#idempotency-key-trap-client-retries)).
- Same key with a **different body** should be rejected (`422`), not silently accepted.
- Keep keys long enough to cover the longest retry window (e.g. 24 h), then expire them.
- Message consumers need this too: store processed message ids, or make the update naturally idempotent (`SET status = 'SHIPPED'` instead of `quantity = quantity - 1`).
- A timeout means *unknown*, not *failed*. For money, query the status before retrying ([Q92](#design-payment-flow-never-charge)).

**Upgrades:** store the full response so a replay returns the original answer; use natural keys (order id) when available; deduplicate with the outbox/inbox pattern.

#### Q57. 🟡 What's the idempotency-key trap when a client retries a write after a timeout? {#idempotency-key-trap-client-retries}

**Answer:**

The server saved the order, but the response got lost. The client cannot know, so it sends the request again, and without protection you get a second order and a second charge.

The fix is an **idempotency key**:

1. The client creates one key per action (not per HTTP attempt).
2. The server stores the key with the result.
3. On a repeated key, it returns the stored result.

The guarantee must come from a **unique constraint** in storage; an in-memory check lets two simultaneous retries through.

**Example:**

```sql
POST /orders
Idempotency-Key: 7f3a9c21-...   <- same key on every retry of THIS logical request

Attempt 1: times out client-side after the server already committed the order
Attempt 2 (retry, same key): server finds the key already recorded -> returns the
                              original order's result, does NOT insert a new row

CREATE UNIQUE INDEX ON idempotency_keys (key);  -- the actual enforcement point
```

**Why it's a trap:** "Just retry on timeout" is true for reads, false for writes. A timeout does not mean the request failed.

#### Q58. 🟢 What is a circuit breaker? {#circuit-breaker-basics}

If a dependency is clearly down, calling it harder just wastes threads and time. A circuit breaker (like the one in your home fuse box) **stops calls for a while** and fails fast.

```text
CLOSED ──(failure rate > 50% over the last 20 calls)──► OPEN
  ▲                                                       │ every call fails instantly
  │                                                       │ for 30 s
  └──(probe call succeeds)── HALF-OPEN ◄──(wait over)────┘
                          (lets a few test calls through)
```

```java
@CircuitBreaker(name = "recommendations", fallbackMethod = "defaultRecs")
public List<Item> recommendations(long userId) { return recoClient.fetch(userId); }

private List<Item> defaultRecs(long userId, Throwable t) {
    return popularItems.top(10);       // degraded but useful answer instead of an error page
}
```

**Pitfalls**

- Without a **fallback**, the breaker just turns slow errors into fast errors. Decide the degraded behaviour: cached data, a default, or hiding the feature.
- Thresholds too sensitive → the circuit flaps open on a few errors; too lax → it never opens. Tune with real traffic and monitor state changes.
- A breaker doesn't replace **timeouts** — it needs them to detect failures.
- Don't put one breaker around *everything*; use one per dependency so one failing partner doesn't cut off the healthy ones (the *bulkhead* idea).

**Upgrades:** bulkheads (separate thread/connection pools per dependency), load shedding ([Q59](#backpressure-load-shedding-keep-overloaded)), a service mesh (Istio/Envoy) that applies retries and breakers outside the code. See the full failure story in [S14](#slow-dependency-triggers-full-system) and [R1](#service-calls-b-calls-c).

#### Q59. 🟡 How do backpressure and load shedding keep an overloaded system alive, and what goes wrong without them? {#backpressure-load-shedding-keep-overloaded}

**Answer:**

When more work arrives than the system can do, it piles up in queues. Latency grows, memory fills, timeouts fire, clients retry, and the retries add load. The system may stay down even after the spike ends.

Two defences:

- **Backpressure**: tell the sender to slow down (bounded queues, consumers that pull at their pace).
- **Load shedding**: refuse extra work early and cheaply (`429` or `503` with `Retry-After`), so accepted requests stay fast. Drop the least important first.

Supporting habits: timeouts, retries with backoff and a budget, circuit breakers, bulkheads. Autoscaling helps but takes minutes; overload arrives in seconds.

Examples of backpressure: a bounded queue that rejects when full, reactive streams demand, TCP windows, Kafka consumers pulling.
- When shedding, keep health checks and paying customers before batch traffic, and pass the deadline down to downstream calls.
- A system that stays down after the spike is over is a **metastable failure** ([S14](#slow-dependency-triggers-full-system)).

**Example:**

```java
// Bounded work queue: when full, reject immediately instead of queueing forever.
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    16, 16, 0, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200),                    // bounded: at most 200 waiting
    new ThreadPoolExecutor.AbortPolicy());            // -> RejectedExecutionException

@PostMapping("/reports")
ResponseEntity<?> create(@RequestBody ReportRequest r) {
    try {
        pool.execute(() -> reports.generate(r));
        return ResponseEntity.accepted().build();
    } catch (RejectedExecutionException e) {
        return ResponseEntity.status(503).header("Retry-After", "5").build();   // shed load early
    }
}
```

**Why it's a trap:** Teams say "add servers" and leave queues unbounded. An unbounded queue turns overload into minutes of latency, then an out-of-memory crash.

### 15. Distributed coordination {#topic-coordination}

**Think of it like this:** a team working by post with no common clock: who is in charge, what happened first, and is the silent colleague gone or just slow?

#### Q60. 🟡 What are consensus and leader election? {#consensus-leader-election}

**Answer:**

- **Consensus**: several nodes agree on one value even if some of them fail. Algorithms: **Raft**, **Paxos**.
- **Leader election**: they agree on who is in charge. Only the leader writes or runs the job.
- It needs a **majority**: 3 nodes survive 1 failure, 5 survive 2. An even number adds nothing.
- **Split brain**: two nodes both believe they are leader. The majority rule prevents it: the minority side cannot win.
- Do not write your own: use etcd, ZooKeeper, or your database.

**Example:**

```text
5 nodes, the network splits 3 | 2
side with 3: elects a leader, keeps working
side with 2: no majority, refuses writes
```

#### Q61. 🟡 Why can't you trust clocks to order events? {#clocks-ordering-events}

**Answer:**

- Each machine has its own clock, and they differ by milliseconds or more (**NTP**, the time synchronisation protocol, only reduces the gap).
- So "the newer timestamp wins" can silently drop the real latest write.
- A **logical clock** (Lamport clock) is a counter that travels with messages: an effect always has a bigger number than its cause.
- A **vector clock** keeps one counter per node, and can also tell that two changes were **concurrent** (a real conflict).
- Simplest solution: one writer that hands out **sequence numbers** (per conversation, per account).

**Example:**

```text
A sends "question" with counter 4 -> B receives it, sets its counter to max(own, 4) + 1 = 5
B's "answer" carries 5: everyone can place it after the question
```

#### Q62. 🟡 How do nodes know that another node is dead? {#failure-detection-gossip}

**Answer:**

- **Heartbeat**: each node regularly says "I'm alive". Silence for too long means "suspected dead".
- You can never tell dead from slow. A short timeout removes healthy nodes; a long one reacts late.
- **Gossip**: each node tells a few random others what it knows. News reaches the whole cluster quickly, with no central monitor (Cassandra, Consul).

**Example:**

```text
heartbeat every 1 s, suspect after 5 missed -> 5 s to notice
a 7 s garbage-collection pause looks exactly like a crash
```

#### Q63. 🔴 Why isn't a distributed lock (Redis `SET NX`, ZooKeeper, database row) as safe as it looks, and what are fencing tokens? {#isn-distributed-lock-redis-set}

**Answer:**

A **distributed lock** should let only one worker act at a time. The trap: the holder can be wrong about still holding it.

1. The lock expires after a **TTL** (so a crashed holder does not block everyone).
2. Worker A freezes (long garbage-collection pause, slow network) and the lock expires.
3. Worker B takes the lock.
4. A wakes up and writes. Now both have written.

Checking "do I still hold it?" just before writing does not help: the pause can happen after the check.

The fix is a **fencing token**: the lock service gives an ever-increasing number; the storage refuses a write with a number lower than one it has seen.

If you cannot do that, make the action idempotent, or use a conditional write (`WHERE version = ?`). Use locks to avoid duplicate work (efficiency), not to guarantee correctness.

The same happens with clock skew, or if the Redis primary crashes before copying the lock key to its replica. For real mutual exclusion prefer the database's row locks or unique constraints, or etcd/ZooKeeper with fencing.

**Example:**

```text
worker A: acquires lock, token=33   ── long GC pause ──────────────► writes (token=33)  REJECTED
lock TTL expires
worker B: acquires lock, token=34 ──► writes (token=34) OK   (storage remembers max token = 34)

storage rule:  if request.token < max_seen_token: reject
```

```sql
-- Optimistic alternative: the write only succeeds if nobody changed the row meanwhile.
update accounts set balance = :new, version = version + 1
where id = :id and version = :expected_version;      -- 0 rows updated -> conflict, retry
```

**Why it's a trap:** `SET key value NX PX 30000` looks like a mutex. It fails only during rare pauses and failovers that tests never show.

#### Q64. 🔴 Bloom filter, HyperLogLog, count-min sketch, Merkle tree: what are they for? {#probabilistic-data-structures}

**Answer:** small structures that answer a question about huge data, using very little memory.

| Structure | Question | Error | Used for |
|---|---|---|---|
| **Bloom filter** | Is this item in the set? | "No" is certain, "yes" may be wrong | Skip disk reads for missing keys; "URL already crawled?" |
| **HyperLogLog** | How many *distinct* items? | About 1% | Unique visitors (Redis `PFADD`, `PFCOUNT`) |
| **Count-min sketch** | How often did this item appear? | May over-count | Top products, hot keys |
| **Merkle tree** | Do these two copies differ, and where? | None | Sync replicas, Git, only transferring what changed |

**Example:**

```text
1 billion URLs in an exact set of hashes: tens of GB
bloom filter with 1% false positives:    about 1.2 GB
```

A Merkle tree compares one hash at the top; if it differs, it goes down only the branches that differ.

### 16. Architecture styles {#topic-architecture}

**Think of it like this:** one big shop with departments (monolith) or a street of small specialised shops (microservices). The street is flexible, but goods now have to cross the road.

#### Q65. 🟢 Monolith, modular monolith, microservices: what is the difference? {#monolith-microservices-styles}

**Answer:**

| Style | Shape | Good | Price |
|---|---|---|---|
| **Monolith** | One application, one deployment | Simple to build, test and run | Teams block each other as it grows |
| **Modular monolith** | One deployment, strict internal modules | Clear boundaries, still simple | Needs discipline |
| **Microservices** | Many services, each with its own data | Independent deploy and scaling | Network failures, distributed data, heavy operations |

Inside one application, **layers** separate jobs: controller (HTTP) → service (business rules) → repository (database).

**Example:**

```text
monolith:      shop.jar (catalogue + orders + payments) -> one database
microservices: catalogue-svc -> db1,  order-svc -> db2,  payment-svc -> db3
```

#### Q66. 🟡 When is a monolith the better choice over microservices, and what's the real cost of choosing microservices too early? {#monolith-better-choice-microservices-real}

**Answer:**

A monolith is the better default for a small team, a young product, or a domain that is not yet clear.

Splitting too early costs a lot:

- wrong boundaries are far harder to fix across services than inside one codebase,
- a small team now operates a distributed system it does not need.

Microservices pay off when independent teams, independent deployment or independent scaling is a problem you have **now**.

**Example:**

```text
Year 1, 4-person team splits into "user-service", "order-service", "notification-service" —
the actual bounded contexts weren't known yet, so "order" needs "user" data on every
request: a chatty network call replaces what used to be one in-process join, and the team
now debugs 3 deployments instead of 1 for every feature.
```

**Why it's a trap:** "Microservices are the scalable, modern choice" is not an argument. Name the constraint that justifies the split.

#### Q67. 🔴 Two-phase commit vs sagas — how do you keep data consistent across several services without a shared database? {#two-phase-commit-sagas-keep}

**Answer:**

**Two-phase commit (2PC)**: a coordinator asks every participant to *prepare* (and lock), then tells all to *commit*.

- Truly atomic.
- But locks are held during the exchange, a failed coordinator leaves participants **blocked**, and many brokers, SaaS APIs and NoSQL stores do not support it.

**Saga**: a chain of local transactions. If a step fails, earlier steps are undone by **compensating actions** (refund, release stock).

- **Choreography**: services react to each other's events. Simple for few steps, hard to follow later.
- **Orchestration**: one coordinator holds the workflow state. Easier to understand, monitor and time out.

Design for this:

- intermediate states are visible (an order stays "pending"),
- compensations are idempotent, can fail, and then need retries or a human,
- irreversible steps (send email, ship parcel) go **last**,
- every step publishes its event through an outbox.

Best of all, avoid the distributed transaction: keep tightly linked data in one service.

2PC (the **XA** standard) also lowers throughput, so keep it for one trusted platform where every participant supports it.

**Example:**

```text
Order saga (orchestrated):
  1. Orders:    create order PENDING                  compensation: mark CANCELLED
  2. Payments:  charge card                            compensation: refund
  3. Inventory: reserve stock                          compensation: release stock
  4. Shipping:  create shipment (irreversible - last)  compensation: n/a
  step 3 fails  ->  refund (2), cancel order (1); each compensation is idempotent and retried
```

**Why it's a trap:** "We use a saga" without compensation failure, idempotency, visible intermediate states and the outbox is incomplete. "Exactly once" across services usually means at-least-once plus idempotent processing.

*See also:* [Messaging Q26](messaging-rabbitmq-kafka.md#saga-pattern-orchestration-choreography-trade) (orchestration vs choreography) and [Messaging Q31](messaging-rabbitmq-kafka.md#design-saga-order-payment-inventory) (a worked saga).

#### Q68. 🟡 What are event-driven architecture and event sourcing? {#event-driven-event-sourcing}

**Answer:**

- **Event-driven**: a service publishes what happened (`OrderPlaced`); others react. The publisher does not know who listens.
  - Good: loose coupling, a consumer can be down, easy to add a new one.
  - Price: eventual consistency, harder to trace, duplicates and schema changes.
- **Event sourcing**: store the **list of events** as the truth, and compute the current state from it.
  - Good: full history, rebuild any view.
  - Price: much more complex; schemas of old events live for ever.
- They are different things: you can use events between services and keep ordinary tables.

**Example:**

```text
ordinary table:  account 7, balance = 70
event sourcing:  Deposited 100, Withdrew 50, Deposited 20  -> balance = 70 (and you know why)
```

#### Q69. 🟡 What is CQRS, and when is it worth it? {#cqrs-separate-reads-writes}

**Symptom.** One data model is asked to serve two opposite jobs. Writes want a **normalised** schema with strict rules and small transactions. Reads want **denormalised, pre-joined** shapes ("order with customer, items and totals") and different scaling. Heavy report queries lock rows and slow checkouts; adding an index for reads slows writes; the one model becomes a compromise that is bad at both.

**CQRS** (Command Query Responsibility Segregation) = use a separate path for **commands** (writes that change state) and **queries** (reads that return data). The two sides may have different code, different models and even different databases.

```text
                 COMMAND side                              QUERY side
Client ─ POST /orders ─► validate rules ─► Write DB (normalised, ACID)
                                  │
                         publish "OrderPlaced" event (outbox)
                                  ▼
                        projector / consumer ─► Read DB / cache / search index
                                                 (denormalised: one row per order page)
Client ─ GET /orders/42/summary ───────────────► reads from the Read DB (fast, no joins)
```

```java
// Command: intent + rules, no data returned
record PlaceOrder(long customerId, List<Line> lines) {}
void handle(PlaceOrder cmd) { Order o = Order.create(cmd); orders.save(o); outbox.add(new OrderPlaced(o.id(), ...)); }

// Query: just a shape the screen needs
record OrderSummary(long id, String customerName, BigDecimal total, String status) {}
OrderSummary get(long id) { return summaryReadModel.find(id); }   // pre-joined table or Redis document
```

**Levels, from cheap to heavy** (pick the lowest that solves your problem):

1. **Same database, separate code**: different classes for commands and queries, queries use hand-written SQL or views. Costs almost nothing.
2. **Read replica or materialised view** for the query side.
3. **Separate read store** (Elasticsearch, Redis, a denormalised table) updated from events. This is where eventual consistency appears.
4. **Event sourcing** (store the events as the source of truth). Powerful, but a big step in complexity — only with a clear need such as full audit history.

**Pitfalls**

- **Eventual consistency.** The read side is updated a moment after the write. After `POST /orders`, `GET /orders` may not show the new order yet. Handle it: return the created object from the write call, show it optimistically in the UI, or read from the write side for that one user ([Q35](#concrete-practical-choosing-eventual-consistency), [Q34](#read-own-writes-break-under)).
- **Complexity tax.** Two models, a projector, event schemas, replay, monitoring of projection lag. For a simple CRUD (create/read/update/delete) app this is over-engineering — don't use CQRS "because it's modern".
- **Lost events** break the read model silently. Use the outbox ([Q48](#update-database-publish-event-losing)) and make projectors idempotent ([topic 14](#topic-reliability)); keep the ability to rebuild a read model from scratch.
- Don't apply it to the whole system; use it only for the part with the conflict (e.g. the order search, the dashboard).

**Upgrades:** multiple read models for different screens, search index for text queries ([Q53](#search-feature-fit-design-just)), event sourcing for audit-heavy domains.

### 17. Operations and regions {#topic-operations}

**Think of it like this:** driving a car. A dashboard (monitoring), careful changes (safe deployments) and a spare wheel (disaster recovery).

#### Q70. 🟢 What are logs, metrics and traces? {#observability-logs-metrics-traces}

**Answer:**

| Signal | Answers | Example |
|---|---|---|
| **Metrics** | Is something wrong? | Error rate, p99, CPU |
| **Logs** | What happened? | `order 42 payment refused: card expired` |
| **Traces** | Where did the time go? | One request across gateway → order → payment |

- Watch the four **golden signals**: latency, traffic, errors, saturation (how full).
- Alert on what users feel (errors, latency), not on every CPU bump.
- Put one **trace id** in every log line, to follow a request across services.

**Example:**

```text
alert: checkout error rate > 1% for 5 min
metric says "payment calls slow" -> trace shows 4.8 s in the provider -> log shows "timeout after retry 3"
```

More in [Observability](observability.md).

#### Q71. 🟢 How do you release a new version safely? {#deployment-strategies}

**Answer:**

| Strategy | How | Good | Price |
|---|---|---|---|
| **Rolling** | Replace instances one by one | No extra capacity | Two versions run together |
| **Blue-green** | Start a full second environment, switch traffic | Instant rollback | Double capacity for a while |
| **Canary** | Send 1–5% of users to the new version, then grow | Small blast radius | Needs good metrics |
| **Feature flag** | Ship the code turned off, enable later | Release without deploying | Old flags must be removed |

Database changes must work with both versions: **expand** (add the new column), migrate, then **contract** (remove the old one).

**Example:**

```text
canary 5% -> watch errors and p99 for 15 min -> 25% -> 100%
errors up? route back to the old version (rollback), then investigate
```

#### Q72. 🟡 What do RTO and RPO mean in disaster recovery planning, and how do they drive architecture decisions? {#rto-rpo-disaster-recovery-planning}

**Answer:**

- **RTO** (Recovery Time Objective): how long may the system be down? It drives failover and standby servers.
- **RPO** (Recovery Point Objective): how much recent data may be lost, measured in time? It drives replication and backups.

The business decides them; you turn them into mechanisms, and you say when a target ("zero loss, zero downtime") costs more than it is worth.

Also test restores: a backup never restored is only a hope.

**Example:**

```text
RTO = 5 min   -> needs automated failover to a hot standby, health checks, auto-promotion
RPO = 0       -> needs synchronous replication for the affected data (Q32), not async
RTO = 4 hours -> a documented manual runbook and a warm (not hot) standby is enough
```

**Why it's a trap:** Building the strongest possible setup whatever the targets say is over-engineering, not a safe default.

#### Q73. 🔴 How would you design a service to run active-active across two regions, and what do you have to give up? {#design-service-run-active-active}

**Answer:**

**Active-active**: both regions serve users **and accept writes**. Users get a near server, and losing a region costs little downtime.

The hard part is data:

| Choice | Result |
|---|---|
| Async replication, both write the same record | Fast, but **conflicts** and data loss equal to the lag |
| Sync replication (consensus, like Spanner) | No conflicts, but every write pays a cross-region round trip |
| **Home region per user** (the practical design) | Each user's writes go to one region; the other holds a copy |

Conflicts are resolved by last-write-wins (loses updates), **CRDTs** (data types that merge without conflict) or application logic. Keep balances and stock single-writer.

You also need:

- health-checked traffic switching (geo-DNS or global load balancer),
- read-your-writes handling ([Q34](#read-own-writes-break-under)),
- idempotent consumers, ids that cannot collide across regions,
- **spare capacity**: the surviving region takes 100% of traffic,
- deployments one region at a time.

It roughly doubles the cost. Many systems are better with **active-passive** and a tested failover; a real RTO/RPO ([Q72](#rto-rpo-disaster-recovery-planning)) should justify active-active.

- stores that accept multi-region writes (DynamoDB global tables, Cassandra, CockroachDB, Spanner),
- each region running under 50% (or autoscaling fast), because a bad deploy or a lost region has a big impact.

**Example:**

```text
user 42, home = eu-west:  writes -> eu-west | reads -> nearest region | us-east holds an async replica
eu-west dies: health check flips geo-DNS -> us-east serves user 42; replication lag was 2 s -> RPO ~ 2 s
capacity: 2 regions x 50% load each; the survivor must absorb 100% -> run below 50% or autoscale fast
```

### 18. Security {#topic-security}

**Think of it like this:** an office building: a badge at the door (authentication), rules on which rooms it opens (authorisation), and locked filing cabinets (encryption).

#### Q74. 🟢 Authentication, authorisation, sessions, tokens: what is what? {#authentication-authorisation-oauth-jwt}

**Answer:**

- **Authentication**: *who are you?* **Authorisation**: *what may you do?*
- **Session**: the server stores your login and gives the browser an id in a cookie. Easy to revoke.
- **JWT** (JSON Web Token): a signed token carrying your identity. Any server can check it without a database, but it is hard to revoke before it expires, so keep it short-lived. Signed does not mean encrypted: anyone can read it.
- **OAuth 2.0**: lets an app act for you without your password. **OpenID Connect** adds "log in with...".
- **Encrypt** in transit (TLS) and at rest. Store passwords only as slow salted hashes (bcrypt, Argon2). Keep secrets in a secret manager, not in code.

**Example:**

```text
401 Unauthorized -> we don't know who you are (log in)
403 Forbidden    -> we know, and you may not see order 42 (it is not yours)
```

#### Q75. 🟡 Name several OWASP Top 10 risks and how you mitigate each at a system-design level. {#name-several-owasp-top-10}

**Answer:**

**OWASP** is a community that lists the most common web security risks.

| Risk | Defence |
|---|---|
| **Injection** (SQL, command) | Parameterized queries; never concatenate input into a query |
| **Broken authentication** | MFA (several factors), proven libraries, no home-made crypto |
| **Sensitive data exposure** | TLS, encryption at rest, no sensitive data in logs, collect less |
| **Broken access control** | Check permission on the server for every request; deny by default |
| **Security misconfiguration** | No default passwords, minimal exposed surface, patched dependencies |
| **XSS** (cross-site scripting) | Escape user input shown in pages; use the framework's escaping |
| **Insecure deserialization** | Never turn untrusted input into arbitrary objects without validation |

Security is designed in: decide where input is validated, output escaped and permission checked.

Also enforce strong password rules and secure session handling.

**Example:**

```java
// Injection — vulnerable:
String sql = "SELECT * FROM users WHERE email = '" + input + "'"; // attacker: ' OR '1'='1

// Fixed — parameterized, input is always data, never concatenated into the query text:
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
ps.setString(1, input);
```

**Why it's a trap:** Listing risks is not enough. Say *where* each defence is enforced and whether a caller can bypass it. A check done only in the browser is the classic gap.

See also: the [Security](security.md) module for the code-level details (JWT, IDOR, SSRF, CSRF, supply chain).

### 19. Design exercises {#topic-design}

**Think of it like this:** real exams. Each one reuses the bricks above. Try for 30 to 45 minutes with the method of topic 1 before reading. They go from easier to harder.

#### Q76. 🟡 Design a URL shortener (bit.ly). Cover ID generation, storage, redirects and scale. {#design-url-shortener-bit-ly}

**Requirements:** create short link, redirect, optional custom alias/expiry, analytics. Non-functional: redirect
p99 < 50 ms, 100:1 read:write, highly available, links never reused.

**Estimation:** 100M new links/month ≈ 40 writes/s; 4B redirects/month ≈ 1.5k reads/s average, ~15k at peak.
500 B per record × 100M × 12 × 5 years ≈ 3 TB — fits comfortably on a sharded key-value store.

**Design:**

```mermaid
flowchart LR
  U[User] --> LB --> API[Shortener API]
  API --> IDG[ID generator]
  API --> KV[(KV store: code -> url)]
  U -->|GET /abc123| LB --> RED[Redirect service]
  RED --> CACHE[(Redis)] --> KV
  RED -. click event .-> K[[Queue]] --> AN[(Analytics)]
```

- **Code generation:** a 7-character base62 string gives 62⁷ ≈ 3.5 trillion codes. Take a unique integer from a
  range-allocating counter service (each app server leases a block of 1,000 ids) and base62-encode it — no
  collisions, no check-then-insert race. Hashing the URL instead (MD5 truncated) needs collision handling.
- **Storage:** key-value access by code only → DynamoDB/Cassandra or a sharded SQL table keyed by code.
- **Redirect:** `301` is cacheable by browsers (less load, but you lose click analytics); `302` hits you every time.
  Cache the hot ~20% in Redis (long TTL, links are immutable).
- **Analytics:** never on the redirect path — emit an event to a queue, aggregate asynchronously.

**Trade-offs to mention:** sequential codes are enumerable (add a Feistel/permutation step if privacy matters);
custom aliases need a unique constraint; abuse/phishing needs a URL reputation check at creation time.

#### Q77. 🟡 Design a distributed unique ID generator (and say what you give up). {#design-distributed-unique-id-generator}

Requirements: 64-bit, roughly time-ordered, no central bottleneck, ~100k ids/s per cluster.

- **Snowflake layout:** 1 sign bit | 41 bits timestamp (≈ 69 years) | 10 bits worker id | 12 bits sequence.
  Each worker generates locally; the sequence resets every millisecond.
- **Worker ids** come from ZooKeeper/etcd or a DB lease at start-up; a worker that loses its lease must stop issuing.
- **Clock regression:** if `now < lastTimestamp`, wait or fail — never issue ids. Monitor NTP drift.
- **Alternatives:** DB ticket servers (auto-increment with step N, one per node — simple, a bottleneck), UUIDv7
  (128-bit, no worker registry), a range-allocating counter service (used in Q76).
- **Gives up:** strict global ordering — ids are ordered only to millisecond skew between workers, so never use them to
  decide "which happened first" across machines; use a logical clock or a single writer for that.

**Example:**

```python
def next_id():
    ts = now_ms()
    if ts < last_ts: raise ClockMovedBackwards   # refuse to issue ids rather than risk duplicates
    if ts == last_ts:
        seq = (seq + 1) & 0xFFF   # 4096 ids per ms per worker
        if seq == 0: ts = wait_next_ms()
    else:
        seq = 0
    last_ts = ts
    return ((ts - EPOCH) << 22) | (worker_id << 12) | seq
```

#### Q78. 🟡 Compare rate-limiting algorithms. Which one would you pick and where do you store the counters? {#compare-rate-limiting-algorithms-one}

**Answer:**

A **rate limiter** caps how many requests a client may send in a period.

| Algorithm | Idea | Note |
|---|---|---|
| Fixed window | Count per minute | Simple, allows twice the limit at the window edge |
| Sliding window log | Keep every timestamp | Exact, uses memory |
| Sliding window counter | Weighted mix of this window and the previous one | Cheap and good enough |
| **Token bucket** | Tokens refill at a steady rate; a request spends one | Allows controlled bursts; what most gateways use |
| Leaky bucket | Requests leave at a constant rate | Smooth output |

Store the counters in Redis, updated **atomically** (Lua script, or `INCR` + `EXPIRE`), keyed by user, API key or IP.

**Example:**

```text
-- token bucket in Redis (Lua, atomic)
tokens = min(capacity, tokens + (now - last) * refill_rate)
if tokens >= 1 then tokens = tokens - 1; allow else reject(429, Retry-After) end
```

**Why it's a trap:** Reading then writing from the app server races. And if Redis is down, decide: **fail open** (allow, keep the service up) or **fail closed** (block, keep it protected).

#### Q79. 🔴 Design a rate limiter as a distributed system component. What are the scale considerations? {#design-rate-limiter-distributed-system}

**Answer:**

Choose the algorithm first (usually token bucket, see [Q78](#compare-rate-limiting-algorithms-one)). The hard question is **where the counter lives** when there are many instances.

- A counter in each instance is wrong: N instances allow N times the limit.
- Use a **shared** store (Redis, atomic operations).
- That store is now on the critical path: decide fail open or fail closed, and keep the extra round trip fast.

**Example:**

```text
Per-instance counter (wrong at scale):
  instance-1: allows 100/min   instance-2: allows 100/min   instance-3: allows 100/min
  -> a client behind a load balancer effectively gets ~300/min, not the intended 100/min

Shared Redis counter (correct):
  INCR rate:user123:2026-09-16T10:05      # atomic; EXPIRE ... 60 only when the result is 1
  every instance checks the SAME counter -> the limit is 100/min, cluster-wide

Scale: 1M checks/s vs ~100k ops/s per Redis node -> shard counters by key over 10+ nodes,
       or let each instance lease a batch of tokens (e.g. 50) and sync every 100 ms
```

**Why it's a trap:** Candidates over-prepare the algorithm. The bug that breaks at scale is keeping the state per instance.

#### Q80. 🔴 Design a distributed key-value store. {#design-key-value-store}

**Requirements:** `put(key, value)` and `get(key)`, data bigger than one machine, stays available when nodes die. Non-functional: latency of a few ms, tunable consistency.

**Design:**

```mermaid
flowchart LR
  C[Client] --> CO[Coordinator node]
  CO --> N1[(Node 1)]
  CO --> N2[(Node 2)]
  CO --> N3[(Node 3)]
  N1 <-. gossip .-> N2 <-. gossip .-> N3
```

| Need | Tool | Topic |
|---|---|---|
| Spread data | Consistent hashing with virtual nodes | [10](#topic-partitioning) |
| Survive failures | Copy each key to the next N = 3 nodes on the ring | [9](#topic-replication) |
| Choose consistency | Quorum: W and R | [9](#topic-replication) |
| Fast writes | On each node: write-ahead log + LSM tree | [7](#topic-storage) |
| Detect dead nodes | Gossip and heartbeats | [15](#topic-coordination) |
| Node briefly down | **Hinted handoff**: another node keeps its writes and hands them back | |
| Repair copies | Merkle trees | [15](#topic-coordination) |
| Concurrent writes | Vector clocks, or last write wins | [15](#topic-coordination) |

**Trade-offs:** available and eventually consistent (Dynamo, Cassandra) or consistent with a leader per partition (etcd-style). No joins, no queries by value.

**Example:**

```text
put("cart:42", ...) with N=3, W=2: sent to 3 nodes, OK after 2 answer
one node down: still works; it catches up later through hinted handoff
```

#### Q81. 🔴 Design typeahead / search autocomplete for a search box. {#design-typeahead-search-autocomplete-search}

**Requirements:** suggestions within ~100 ms as the user types, top-k by popularity, fresh enough for trends.

- **Data structure:** a **trie** where each node caches its top-k completions; lookup is O(prefix length). In practice
  keep the prefix → top-10 results in a key-value store/Redis, precomputed offline.
- **Pipeline:** query logs → stream/batch aggregation (e.g. hourly counts, with decay for freshness) → rebuild the
  prefix table → publish a new versioned snapshot; the serving layer swaps atomically.
- **Latency tricks:** CDN/browser cache for short prefixes, debounce keystrokes on the client (~100–150 ms),
  cancel in-flight requests, only query from 2–3 characters.
- **Scale:** shard by prefix range, but short prefixes (`a`, `th`) are hot — replicate them rather than shard.
- **Quality:** filter offensive terms, personalise lightly, handle typos with an edit-distance fallback.

**Trade-offs:** real-time updates versus rebuild cost — a small "trending" overlay merged at read time covers fresh
queries without rebuilding the whole structure.

**Example:**

```text
sug:v42:ip   -> ["iphone 15", "iphone case", "ipad", ...]   # top-10 precomputed per prefix, versioned snapshot
GET /suggest?q=iph  ->  GET sug:v42:iph   (one key lookup, no trie walk at request time)
publish sug:v43:* offline, then flip the "current version" pointer atomically
```

#### Q82. 🔴 Design a web crawler. {#design-web-crawler}

**Requirements:** download billions of pages, follow their links, revisit them. Non-functional: scalable, **polite** (never flood a site), robust against traps.

**Estimation:** 1 billion pages per month ≈ 400 pages/s; 100 KB per page ≈ 100 TB per month.

**Design:**

```mermaid
flowchart LR
  F[[URL frontier: queues per site]] --> W[Fetcher workers] --> P[Parser]
  W --> DNS[DNS cache]
  P --> S3[(Page storage)]
  P --> D{URL seen? content seen?}
  D -->|new| F
```

- **Frontier:** the queue of URLs to visit, with priorities and **one queue per host**, so one worker at a time visits a site, with a delay.
- **Politeness:** obey `robots.txt` (the site's rules for robots).
- **Duplicates:** a bloom filter for URLs already seen; a hash of the content for identical pages.
- **Traps:** infinite calendars and generated links: limit depth and URL length, cap pages per site.
- **Failures:** timeouts, retries with backoff, save the frontier to disk so a restart resumes.
- **Scale:** split the frontier by hash of the host, so politeness stays local to one worker group.

**Trade-offs:** freshness against coverage: revisit news pages often, static pages rarely.

**Example:**

```text
frontier[shop.example.com] = [/products/1, /products/2]   next fetch allowed at 12:00:02
frontier[news.example.org] = [/today]                     next fetch allowed now
```

#### Q83. 🔴 Design a notification system (email, SMS, push) that serves many product teams. Then go deep on delivery guarantees. {#design-notification-system-email-sms}

**Answer:**

**Clarify first:** channels, volume (say 50M per day with 10× spikes), how fast each type must arrive (a login code in seconds, a newsletter in hours), opt-outs, ordering and duplicates.

**Flow:**

```mermaid
flowchart LR
  P[Product services] --> API[Notification API] --> Q1[[Queue: email]] --> W1[Workers] --> SES[Email provider]
  API --> Q2[[Queue: SMS, high priority]] --> W2[Workers] --> TW[SMS provider]
  API --> Q3[[Queue: push]] --> W3[Workers] --> FCM[APNs / FCM]
```

- The API validates, applies user preferences, quiet hours and consent, and renders the template.
- **One queue per channel and priority**, so a marketing burst cannot delay login codes.
- Workers call providers, with a second provider as backup, rate limits and backoff.
- Each notification has a state (`QUEUED → SENT → DELIVERED / FAILED`); provider webhooks report delivery, bounces and complaints, which feed a suppression list.

**Delivery guarantees:**

- At least once, so duplicates are possible: use an **idempotency key** per notification with a unique constraint.
- For a login code, a duplicate is better than a loss; for marketing, the reverse.
- Retry with backoff and jitter, then a dead-letter queue with alerts. Stop on invalid addresses.

**Scale and operations:** per-user and per-tenant rate limits (a buggy producer must not spam everyone), protect the sending reputation, monitor queue age, delivery latency and bounce rate.

**Trade-offs:** which broker, synchronous send for login codes or everything queued, grouping messages into digests, build or buy.

**Also:** templates are localised, legal rules (unsubscribe, consent) apply, and a new sending domain is warmed up slowly.

**Example (idempotent send):**

```sql
INSERT INTO notifications (id, dedupe_key, channel, status)
VALUES (gen_random_uuid(), 'order-4471:shipped:sms', 'sms', 'QUEUED')
ON CONFLICT (dedupe_key) DO NOTHING;   -- unique constraint = the dedupe point (Q57)
-- 0 rows inserted -> already handled, the worker acks and skips the provider call
```

#### Q84. 🔴 Design a distributed job scheduler (cron at scale): run millions of scheduled and delayed jobs reliably. {#design-distributed-job-scheduler-cron}

**Requirements:** schedule one-off jobs ("send reminder at 09:00") and recurring jobs (cron expressions), retries
with backoff, at-least-once execution, visibility (status, history), and cancellation. Non-functional: survive node
failures, run on time (within seconds), and scale horizontally.

**Estimation:** 10M scheduled jobs, 2k due per second at peak (often on round hours: 09:00:00 is a spike).

**Design:**

```mermaid
flowchart LR
  C[Clients] --> API[Scheduler API] --> DB[(Jobs table, partitioned by due time)]
  P[Pollers x N] -->|claim due jobs| DB
  P --> Q[[Work queue]] --> W[Workers x M]
  W -->|status, retry| DB
```

- **Store:** `jobs(id, due_at, status, payload, attempts, lease_until)` with an index on `(status, due_at)`. For
  recurring jobs, store the cron expression and compute the next `due_at` after each run.
- **Claiming without double runs:** pollers take due jobs with `SELECT ... WHERE status='SCHEDULED' AND due_at <= now()
  ORDER BY due_at LIMIT 500 FOR UPDATE SKIP LOCKED`, mark them `RUNNING` with a lease, and push them to a queue. Several
  pollers work in parallel without a leader.
- **Failures:** a worker that dies leaves the lease to expire, and the job is reclaimed. Execution is therefore
  at-least-once, so jobs must be **idempotent** (use the job id as an idempotency key). Retries use exponential
  backoff up to a limit, then the job goes to a dead/failed state with an alert.
- **Scale:** partition the table by time bucket or shard by job id; spread recurring jobs with jitter to avoid the
  09:00:00 thundering herd; separate queues per priority or tenant so one heavy tenant doesn't delay others.
- **Off-the-shelf:** Quartz (clustered via JDBC), db-scheduler or JobRunr in a Java monolith; Temporal for long
  multi-step workflows; cloud schedulers (EventBridge Scheduler) for simple cases.

**Trade-offs to mention:** exactly-once execution isn't achievable, so design for idempotency; polling is simple
but adds latency (a timing wheel or delayed queue is more precise); time zones and DST for recurring jobs need
explicit handling.

#### Q85. 🟡 Fan-out on write or fan-out on read for a feed — and what breaks at celebrity scale? {#fan-out-write-fan-out}

**Answer:**

A feed shows posts from the accounts you follow. Two ways to build it:

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| When a post is created | Copy it into each follower's timeline | Store it once |
| When a user opens the feed | One fast read | Gather and merge posts from everyone followed |
| Problem | A user with 50M followers = 50M writes | Slow, expensive reads |

Real systems are **hybrid**: push for normal users, pull for celebrities, merge at read time.

**Example:**

```text
read(timeline):
  ids = redis.lrange("tl:" + user, 0, 100)            # pushed posts
  ids += recent_posts(celebrities_followed(user))      # pulled at read time
  return hydrate(sort_by_rank(ids))[:20]
```

**Why it's a trap:** "Push, because reads dominate" ignores celebrities and inactive users: you build timelines nobody reads.

#### Q86. 🔴 Design Instagram's feed at a high level, then go deep on one component. {#design-instagram-feed-high-level}

**Answer:**

**Requirements:** post a photo, follow, see a feed, like and comment. Read-heavy, fast feed; small delays are acceptable.

**High-level design:**

```mermaid
flowchart LR
  U[User] --> PS[Post service] --> DB[(Post metadata)]
  PS --> S3[(Images)] --> CDN --> U
  U --> FS[Follow service] --> G[(Who follows whom)]
  PS --> Q[[Queue]] --> FG[Feed workers] --> R[(Feed lists in Redis)]
  U --> FEED[Feed API] --> R
```

**Deep dive:** the feed store, with the hybrid fan-out of [Q85](#fan-out-write-fan-out).

**Example (sizing the feed store):**

```text
Feed = Redis list per user, post ids only, capped at 800 (8 B each ~ 6.4 KB)
500M users x 6.4 KB ~ 3.2 TB  -> shard by user_id over ~50 nodes of 64 GB
Normal post (500 followers): 500 LPUSH+LTRIM, done async by workers off a queue
Celebrity (> 1M followers): flagged, skipped by the fan-out, merged at read time
```

**Why it's a trap:** Presenting push as simply "the fast option" without naming the celebrity case: the first account with millions of followers overloads the workers.

#### Q87. 🔴 Design a chat system like WhatsApp or Slack (1:1 and groups, delivery receipts, offline users). {#design-chat-system-like-whatsapp}

**Requirements:** send/receive in real time, history, group chats, sent/delivered/read, push to offline devices.
Non-functional: low latency, ordering per conversation, no message loss.

**Design:**

```mermaid
flowchart LR
  A[Client A] <-->|WebSocket| G1[Chat gateway 1]
  B[Client B] <-->|WebSocket| G2[Chat gateway 2]
  G1 --> MS[Message service]
  MS --> DB[(Messages: Cassandra, partition = conversation)]
  MS --> BUS[[Pub/Sub per gateway]]
  BUS --> G2
  MS --> PN[Push notifications] -.offline.-> B
  G1 & G2 --> PR[(Presence / session map in Redis)]
```

- **Connections:** long-lived WebSockets on stateless-ish gateways; a Redis map `user → gateway` tells the message
  service where to deliver. One gateway handles ~100k connections, so 50M concurrent users ≈ 500+ gateways.
- **Flow:** persist first, then route: write to the store → publish to the recipient's gateway → ack to sender
  (`sent`) → recipient ack (`delivered`) → read receipt. Offline users get a push notification and fetch from the
  store on reconnect via `since=last_seen_id`.
- **Ordering and ids:** a per-conversation monotonic sequence number (single writer per conversation partition) —
  not wall-clock time. Clients dedupe by message id because retries are at-least-once.
- **Groups:** small groups fan out on write per member; very large channels store once and let members read.
- **Storage:** write-heavy, append-only, access by conversation + time range → wide-column store partitioned by
  `conversation_id`, clustered by message id.

**Trade-offs:** end-to-end encryption moves key management to clients and breaks server-side search; presence
updates are chatty — throttle and batch them.

#### Q88. 🔴 Design a file storage and sync service (Dropbox / Google Drive). {#design-file-storage-sync-service}

**Core idea:** separate **metadata** (small, transactional, SQL) from **blocks** (large, immutable, object storage).

```mermaid
flowchart LR
  CL[Client + local watcher] -->|upload blocks| BS[Block service] --> S3[(Object store)]
  CL -->|commit file version| MD[Metadata service] --> DB[(SQL: files, versions, block lists)]
  MD --> N[[Notification queue]] --> CL2[Other devices]
```

- **Chunking:** split files into ~4 MB blocks, hash each (SHA-256). Upload only blocks the server doesn't have —
  this gives **delta sync** and **deduplication** across versions and users, and resumable uploads.
- **Commit:** a file version is a list of block hashes; the metadata commit is atomic and uses a version check
  (optimistic concurrency) — on conflict, keep both and create a "conflicted copy".
- **Sync:** devices keep a long-poll/WebSocket channel to the notification service, then pull the changes since
  their last cursor.
- **Durability:** object store with cross-AZ replication or erasure coding; garbage-collect unreferenced blocks
  with a delay, because a block may become referenced again by a concurrent upload.

**Trade-offs:** dedup across users leaks "does this file exist" information unless limited to a tenant; bigger blocks
mean fewer requests but worse delta efficiency.

#### Q89. 🔴 Design video streaming (YouTube / Netflix): upload, processing and playback. {#design-video-streaming-youtube-netflix}

```mermaid
flowchart LR
  U[Uploader] -->|resumable upload| RAW[(Raw bucket)]
  RAW --> Q[[Job queue]] --> T[Transcoder workers: 240p...4K, HLS/DASH]
  T --> OUT[(Segment bucket)] --> CDN
  CDN --> P[Player]
  P --> MAN[Manifest / metadata API] --> DB[(Metadata DB)]
```

- **Upload path (write, rare):** direct-to-object-storage with pre-signed URLs so the app servers never proxy
  gigabytes; a queue triggers transcoding into several resolutions/bitrates, split into 2–10 s **segments** (HLS/DASH)
  so work parallelises across workers.
- **Playback path (read, enormous):** the player fetches a manifest then segments from the CDN, and **adapts the
  bitrate** to measured bandwidth. >95% of bytes are served from the edge, so the CDN is the real scaling lever.
- **Numbers:** 1 hour of 1080p ≈ 3–5 GB; 1M concurrent viewers × 5 Mbit/s = 5 Tbit/s — no origin can serve this,
  hence CDN plus ISP-embedded caches (Netflix Open Connect). Popular content is pre-positioned off-peak; the long tail
  is pulled on demand.
- **Metadata** (title, views, comments) is a normal sharded DB + cache; view counts use approximate counters
  (batch increments through a queue).

**Trade-offs:** more renditions cost storage and transcode time (encode popular titles more aggressively, rarely
watched ones lazily); DRM and signed URLs add complexity to the CDN path.

#### Q90. 🔴 Design a leaderboard or "top K" feature. {#design-leaderboard-top-k}

**Requirements:** a score per player or product; show the top 10 and "my rank"; updates visible within seconds.

**Estimation:** 10M players, 5k score updates/s. A few hundred bytes per entry: a few GB, it fits in memory.

**Design:** a Redis **sorted set** keeps members ordered by score; updating and reading a rank cost O(log N).

```mermaid
flowchart LR
  G[Game server] --> K[[Event queue]] --> C[Consumer] --> Z[(Redis sorted set)]
  C --> DB[(Database: source of truth)]
  API[Leaderboard API] --> Z
```

**Example:**

```text
ZINCRBY board:2026-12 50 player:42     # add 50 points
ZREVRANGE board:2026-12 0 9 WITHSCORES # top 10
ZREVRANK board:2026-12 player:42       # my rank (0 = first)
```

- **Periods:** one key per week or month, with a TTL.
- **Huge scale:** split players across several sets, take the top 10 of each and merge; an exact global rank then needs adding counts across shards, or an approximation.
- **Top K over a stream** (most sold products in the last hour): count per time window with a stream processor, or a count-min sketch plus a small heap of the best.
- **Ties and cheating:** break ties by time; accept scores only from your servers.

**Trade-offs:** exact and costly, or approximate and cheap. Redis is a fast copy; rebuild it from the database or the event log.

#### Q91. 🔴 Design ad-click (or metrics) aggregation. {#design-ad-click-aggregation}

**Requirements:** count clicks per ad per minute, query by time range, results within a minute, counts used for billing must be correct.

**Estimation:** 1 billion clicks/day ≈ 12k/s average, ~50k/s peak; 200 bytes each ≈ 200 GB/day.

**Design:**

```mermaid
flowchart LR
  B[Browser] --> C[Collector] --> K[[Kafka, partition by ad id]]
  K --> S[Stream processor: 1-minute windows] --> A[(Aggregates DB)] --> D[Dashboard]
  K --> R[(Raw events in object storage)]
  R --> BJ[Nightly batch: recompute and reconcile] --> A
```

- **Collect fast:** the collector only validates and appends to Kafka.
- **Aggregate:** group by (ad, minute); write one row per group, not one per click.
- **Late events:** use the time of the click, wait a little (**watermark**), then correct.
- **Duplicates:** each click has an id; deduplicate, and write aggregates as "set", not "add", so a replay is safe.
- **Hot ad:** split its key (`ad42#1`, `ad42#2`) and sum afterwards.
- **Keep the raw events:** the nightly batch fixes any streaming error and allows new questions later.
- **Store:** a time-series or columnar database; roll up minutes into hours and days.

**Trade-offs:** fresh but approximate (stream) against late but exact (batch). Running both costs two code paths.

**Example:**

```text
click(id=c1, ad=42, at=12:00:59) -> window (42, 12:00) -> count 1.204
same click delivered again       -> id c1 already seen  -> ignored
```

#### Q92. 🔴 Design a payment flow that must never charge twice. How do you handle timeouts? {#design-payment-flow-never-charge}

Combine three ideas: **idempotency keys** (client generates one per payment attempt; server stores key → result under
a unique constraint — mechanics in Q57), a **state machine** (`CREATED → AUTHORIZED → CAPTURED / FAILED`, transitions only forward,
persisted before and after each external call) and **reconciliation** (a job compares your ledger with the
provider's settlement report). On a timeout from the provider you do **not** know the outcome: never assume failure;
query the provider by your idempotency key, or retry the same key, until you learn the real state.

```mermaid
sequenceDiagram
  Client->>API: POST /pay (Idempotency-Key: k1)
  API->>DB: insert payment(k1, CREATED)
  API->>PSP: authorize(k1)
  PSP--xAPI: timeout
  API->>PSP: GET status(k1)
  PSP-->>API: AUTHORIZED
  API->>DB: update payment(k1, AUTHORIZED)
  API-->>Client: 200
```

**Trade-offs:** double-entry ledger rows are append-only (fix errors with compensating entries, never `UPDATE`);
money is an integer of minor units, never a float.

*See also:* [Messaging Q29](messaging-rabbitmq-kafka.md#design-exactly-once-processing-payment) for the consumer side of the same guarantee.

#### Q93. 🔴 Design a ticket or seat booking system (concerts, flights) where two people must never get the same seat. {#design-ticket-seat-booking-system}

**Requirements:** browse events and seat maps, hold seats for a few minutes during checkout, pay, confirm; huge spikes
when popular sales open. Non-functional: **no double booking** (strong consistency per seat), seat map reads fast,
fair under spikes.

**Estimation:** a big on-sale: 1M users arriving within minutes for 50k seats; reads (seat maps) dwarf writes; writes
are concentrated on very few rows (the same event).

**Design:**

```mermaid
flowchart LR
  U[User] --> Q[Virtual waiting room] --> API[Booking API]
  API --> R[(Redis: seat map cache)]
  API --> DB[(Postgres: seats, holds, bookings)]
  API --> PAY[Payment provider]
  JOB[Hold expiry job] --> DB
```

- **Holding a seat:** a conditional update is the source of truth:
  `UPDATE seat SET status='HELD', hold_id=?, held_until=now()+'10 min' WHERE id=? AND status='AVAILABLE'`; 1 row
  updated means you got it, 0 means someone else did. No distributed lock is needed: the database row is the lock,
  with a unique constraint on `(event_id, seat_id)` in bookings as a second guard.
- **Expiry:** holds time out; a job (or a check at read time) releases expired holds. Payment confirmation checks the
  hold is still valid and owned by this user, in the same transaction that creates the booking.
- **Payment:** idempotency key per hold (see Q92); if payment succeeds after the hold expired, refund
  or re-check availability; never silently book.
- **Spikes:** a **waiting room** admits users at a controlled rate; seat maps are served from cache with short TTLs,
  and availability is re-checked only at hold time.
- **General admission** (no seat numbers): an inventory counter, `UPDATE ... SET remaining = remaining - n WHERE
  remaining >= n`.

**Trade-offs to mention:** a hot event means hot rows; shard by event and keep transactions tiny. A cached seat map
can be slightly stale, which is acceptable because the write path is authoritative. Bots and scalpers need rate limits,
queue tokens and per-account caps.

#### Q94. 🔴 Design a doctor appointment-booking system (like a healthcare booking platform), including double-booking prevention, cancellations and peak load. {#design-doctor-appointment-booking-system}

**Requirements:**
- Functional: practitioners publish availability; patients search by speciality, place and date, book, cancel and reschedule;
  reminders are sent. Out of scope: payments, video consults.
- Non-functional: **no double booking ever** (a hard invariant), search can be slightly stale, availability high (patients
  get care), privacy (health-related data: GDPR, audit trail), peak load on Monday mornings and after a news event.

**Estimation:** 100k practitioners, 40M patients, 3M bookings/day. Bookings average about 35/s with peaks of 20x, so
roughly 700/s. Search is read-heavy, roughly 100 reads per booking, so about 3.5k/s average and tens of thousands at peak: it must be served from a search/cache layer, not from the booking table.

**Design:**

```mermaid
flowchart LR
  P[Patient app] --> GW[API gateway + auth]
  GW --> S[Search service]
  GW --> B[Booking service]
  S --> ES[(Search index<br/>availability projection)]
  B --> DB[(PostgreSQL<br/>slots + appointments)]
  B --> OB[(Outbox)]
  OB --> K[[Kafka]]
  K --> N[Notification service]
  K --> S
  K --> AU[Audit log]
```

- **Model**: `practitioner`, `patient`, `slot(id, practitioner_id, start, end, status)` or a *rule + exceptions* model
  (weekly schedule plus absences) that generates slots; `appointment(id, slot_id, patient_id, status, version)`.
  Store times in UTC with the practitioner's time zone and handle DST.
- **Prevent double booking in the database** (the source of truth): unique constraint / exclusion constraint on
  `(practitioner_id, time range) WHERE status = 'CONFIRMED'`, or `UPDATE slot SET status='BOOKED' WHERE id=? AND status='FREE'`
  checking the row count, then `409` for the loser (see [Persistence Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)). Make
  `POST /appointments` idempotent with an `Idempotency-Key` so retries do not create a second booking.
- **Short hold** (optional UX): when the patient opens the confirm screen, put a TTL hold (Redis key with `SET NX PX 300000`
  or a `HELD` slot status with expiry) so the slot does not vanish while they type; the hold is a convenience, the
  database constraint remains the guard.
- **Cancel / reschedule**: cancel = status change + free the slot in the same transaction; reschedule = book the new slot and
  cancel the old one atomically (one transaction, new slot first, so the patient is never left with nothing); cancellation
  emits an event that re-offers the slot (waiting list).
- **Search**: a read model (Elasticsearch/OpenSearch or denormalised tables) fed from Kafka events through the
  **outbox pattern** (see [System Design Q48](system-design.md#update-database-publish-event-losing)). It is *eventually consistent*: a stale "available" slot is
  checked again at booking time and the user gets a friendly "just taken, here are alternatives".
- **What to cache**: practitioner profiles, search results for a few seconds, slot lists with short TTL; **never** cache the
  booking decision.
- **Peak load**: stateless booking pods behind an autoscaler; shard or partition by practitioner (hot practitioners are
  the contention point, not the total); queue notifications, never send them inside the booking transaction; rate-limit per user
  and add a virtual waiting room for extreme spikes; protect the DB with a bounded connection pool and load shedding
  (see [System Design Q59](system-design.md#backpressure-load-shedding-keep-overloaded)).
- **Privacy**: encrypt in transit and at rest, minimise what search indexes (no diagnosis), per-role access, audit every
  read/write of patient data (see [Security Q19](security.md#design-protection-sensitive-healthcare-data)).

**Trade-offs to mention:** strong consistency for booking vs eventual for search; hold TTL vs simplicity; one database per
region (data residency) vs global search; outbox complexity vs lost events; pessimistic lock vs constraint (choose the constraint).

#### Q95. 🔴 How do you extract a service from a monolith without disrupting users? Cover boundaries, migration steps and data ownership. {#extract-service-monolith-disrupting-users}

**Requirements:** a booking monolith shares one database; the notification (or billing) module changes weekly, scales differently and
blocks releases. Goal: extract it with zero downtime and no big-bang rewrite.

**Design:**
- **First ask whether to extract at all** (see [System Design Q66](system-design.md#monolith-better-choice-microservices-real)): extract when a module has a clear
  business boundary, an independent release cadence or scaling profile, or a team owning it end to end; do **not** extract
  to "be modern". A *modular monolith* (enforced module boundaries, no cross-module table access) is often enough.
- **Find the boundary**: group by business capability and data ownership (DDD bounded context), and look at the coupling
  data: which tables, transactions and calls cross the line? A good seam has few, coarse, asynchronous interactions; a
  bad one needs five joins and a shared transaction.
- **Strangler fig migration**: (1) make the boundary explicit *inside* the monolith (an interface, then a separate
  package/module, own tables behind a repository); (2) put a **facade/router** (API gateway or an adapter in the monolith)
  in front so callers do not change; (3) build the new service and **shadow traffic** to it (compare results, no user impact);
  (4) **dark-launch / canary** by feature flag per tenant or percentage, with instant rollback; (5) switch writes, retire the old
  code. Each step is reversible.
- **Data ownership**: the new service **owns its data**; no other service reads its tables. Migrate in phases: replicate
  (CDC with Debezium or dual-read) → new service becomes the writer → old code reads through the service API → drop the old
  tables. Avoid long-lived **dual writes** (they diverge): write once and propagate via the outbox/CDC (see
  [System Design Q48](system-design.md#update-database-publish-event-losing)).
- **Distributed transactions**: the old single ACID transaction disappears. Replace it with a **saga** (local transactions +
  compensations, see [System Design Q67](system-design.md#two-phase-commit-sagas-keep)), idempotent consumers and an outbox; accept eventual
  consistency where the business allows, and keep strongly consistent invariants *inside one service*.
- **Cross-cutting**: authentication propagation, tracing, versioned contracts (consumer-driven tests, see
  [Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)), observability before the cut-over, and per-service SLOs.

**Trade-offs to mention:** network latency and partial failure replace in-process calls (add timeouts, retries, circuit
breakers); operational cost (pipelines, dashboards, on-call per service); data consistency becomes your problem; the team
must be ready to run it ("you build it, you run it"). A common outcome: extract 1–3 services where the pain is real and keep a well-structured core.

## 🎯 Real-world scenarios {#scenarios}

### S1. After a deploy, every cache entry expires at once and the database falls over {#after-deploy-every-cache-entry}

- **Symptoms:** At the top of the hour DB CPU hits 100%, latency spikes from 20 ms to seconds, and the cache hit
  ratio drops from 95% to near zero before slowly recovering.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A cold cache (restart, flush, or a bulk load with identical TTLs) makes all keys miss together — a
  thundering herd. Check hit ratio over time, key TTL distribution (`TTL` sampling) and the deploy/flush timeline.
- **Example:**

  ```text
  cache hit ratio: 95% -> 3% at 14:00:00 -> 40% at 14:05 -> 94% at 14:20
  db active connections: 40 -> 500 (pool max) at 14:00:05
  ```

- **Resolution:** Shed or rate-limit load to protect the DB, warm the cache from a snapshot or replica before routing
  traffic, and enable single-flight (request coalescing) per key.
- **Prevention:** Add random jitter to TTLs, warm caches before switching traffic, use rolling restarts of cache nodes,
  and load-test with a cold cache.

</details>

### S2. Users see old data for several seconds after writing, only in the evening {#users-see-old-data-several}

- **Symptoms:** "I saved my profile and it shows the old photo"; complaints correlate with peak hours; the primary
  database is healthy.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Replica lag under peak write load; reads go to replicas. Check `pg_stat_replication` replay lag or
  `Seconds_Behind_Master`, and long-running queries on the replica that block replay.
- **Example:**

  ```sql
  SELECT application_name, replay_lag FROM pg_stat_replication;  -- replay_lag: 00:00:07
  ```

- **Resolution:** Route read-after-write requests (the writer's next reads) to the primary or to a replica that has
  reached the writer's LSN; kill or move heavy reporting queries off the replica.
- **Prevention:** Alert on replica lag, give analytics its own replica, and make read-your-writes routing explicit in the
  data-access layer instead of ad hoc.

</details>

### S3. The message queue backlog grows for hours and consumers look healthy {#message-queue-backlog-grows-hours}

- **Symptoms:** Queue depth climbs steadily, oldest-message age is 3 hours, consumer CPU is low, no errors in logs.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Low CPU with a backlog means consumers are *waiting*: a slow downstream (HTTP call, DB lock), too few
  partitions to parallelise, or one slow "poison" message blocking a partition head. Compare consume rate vs publish
  rate, per-message processing time, and per-partition lag.
- **Example:**

  ```text
  publish 1,200 msg/s ; consume 300 msg/s ; processing p99 = 2.4 s (downstream /pricing call)
  one partition lag = 1.8M, the others ~0
  ```

- **Resolution:** Scale consumers up to the partition count, fix or bulkhead the slow dependency, move the poison
  message to a dead-letter queue, and add partitions or a better key if one key is hot.
- **Prevention:** Alert on oldest-message age (not just depth), set processing timeouts and a DLQ with a retry cap, and
  capacity-test consume rate against peak publish rate.

</details>

### S4. A regional outage turns into a global one when traffic fails over {#regional-outage-turns-global-one}

- **Symptoms:** Region A goes down, traffic shifts to region B, and within minutes region B also becomes unavailable.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Region B was provisioned for its own 50% share, not 100%; failover also sends a retry storm and a cold
  cache. Check B's CPU/connection saturation, autoscaling limits and quota, and request retry rates.
- **Example:**

  ```text
  A: 50k req/s (down)  ->  B: 50k + 50k = 100k req/s, capacity 70k req/s, cache hit 20%
  ```

- **Resolution:** Shed non-critical traffic and degrade features (disable recommendations) to fit capacity, raise quota,
  cap retries with backoff and jitter.
- **Prevention:** Size each region to absorb the loss of another (N+1), regularly run game-day failovers, pre-warm
  caches, and keep pre-approved quotas ready.

</details>

### S5. A single viral item makes one database shard unreachable {#single-viral-item-one-database}

- **Symptoms:** One shard sits at 100% CPU while the others idle; requests for a specific product or user time out.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A hot partition: adding shards cannot split a single key. Find the top keys by request count (proxy
  logs, `pg_stat_statements`, Redis `--hotkeys`).
- **Example:**

  ```text
  GET /products/918 -> 62% of all reads, all routed to shard 3
  ```

- **Resolution:** Serve the item from a local in-process cache and CDN, replicate that key across nodes (read from
  random replicas), and coalesce concurrent loads.
- **Prevention:** Monitor per-key and per-shard skew, design write counters as sharded sub-counters (`key#0..N`) summed
  on read, and load-test with realistic skew rather than uniform keys.

</details>

### S6. A single server outage takes down the entire application {#single-server-outage-takes-down}

- **Symptoms:** One server crashes or becomes unreachable, and the application is entirely down
  for all users until it's manually restarted or replaced.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** No redundancy exists — a single instance with no load balancer in front of it and
  no standby is a textbook single point of failure; the "cause" isn't really the crash itself
  (servers crash) but the architecture's lack of tolerance for that entirely normal event.
- **Example:**

  ```text
  10:14:02  app-01 (only instance) OOM-killed by the orchestrator
  10:14:02  no other instance registered -> 100% of traffic returns connection refused
  10:19:41  app-01 manually restarted -> service recovers, 5 minutes of full outage
  ```

- **Resolution:** Restore service immediately (restart, replace the instance), then as the actual
  fix, introduce a load balancer with at least two instances behind it, so any one instance's
  failure degrades capacity rather than taking down the whole system.
- **Prevention:** Treat "what happens when this single component fails" as a required design
  question for every component in a production architecture, not an afterthought addressed only
  after the first outage it causes.

</details>

### S7. A cache expiring for a hot key causes a sudden spike in database load {#cache-expiring-hot-key-causes}

- **Symptoms:** A brief but severe database load spike (and often a corresponding latency spike or
  timeout wave) occurs at a predictable interval, correlating with a popular cached item's TTL
  expiring.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Cache stampede — many concurrent requests for the same now-expired hot key all
  simultaneously miss the cache and hit the database to recompute/refetch the same value at once,
  rather than one request refreshing it while others wait or serve stale data briefly.
- **Example:**

  ```text
  14:00:00.000  hot key "homepage:featured" TTL expires
  14:00:00.010-14:00:00.300  4,800 concurrent requests all miss cache simultaneously
  14:00:00.310  database connection pool exhausted -> unrelated queries start timing out too
  ```

- **Resolution:** Add request coalescing (only one request actually queries the database on a
  miss for a given key; concurrent requests for the same key wait on that one result), or serve
  slightly stale data while asynchronously refreshing in the background ("stale-while-revalidate"),
  or stagger TTLs with jitter so many keys don't expire at exactly the same instant.
- **Prevention:** For any hot key with a scale where simultaneous cache misses could plausibly
  overwhelm the source-of-truth, request coalescing or TTL jitter should be part of the caching
  design from the start, not a reactive fix after the first stampede-caused incident.

</details>

### S8. A client's retried request after a timeout creates a duplicate order instead of one {#client-retried-request-after-timeout}

- **Symptoms:** A customer is charged twice, or sees two identical orders from a single checkout
  click, and support tickets mention "I only clicked once."

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Trace the request logs for the duplicate pair — check whether both requests came
  from the same client within a short window (a client-side retry after a timeout) and whether the
  API accepted the write without any de-duplication mechanism (Q57).
- **Example:**

  ```text
  10:02:01  POST /orders  (attempt #1) -> server commits order #4471, response lost in transit
  10:02:04  client times out waiting for a response -> automatically retries
  10:02:04  POST /orders  (attempt #2, no idempotency key) -> server has no way to
            recognize this as the same logical request -> commits a second order #4472
  ```

- **Resolution:** Add an idempotency-key requirement to the write endpoint, backed by a unique
  constraint at the database layer, and manually refund/merge the duplicate orders already created
  for affected customers.
- **Prevention:** Require an idempotency key on every client-facing write endpoint from the start,
  specifically flagged in API design review for any endpoint a client might retry (payments, order
  creation, anything triggered by a button a user might double-click or a mobile client might
  retry on flaky connectivity).

</details>

### S9. Two halves of a distributed system independently accept conflicting writes during a network partition {#two-halves-distributed-system-independently}

- **Symptoms:** After a network partition between two data centers (or two sets of nodes) is
  resolved, conflicting data is discovered — both sides accepted writes for what should have been
  the same, single logical record, and they disagree.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is a "split-brain" outcome, and it's the direct, expected consequence of an
  AP (Availability-favoring) system design choice during a partition (Q37) — both sides kept
  serving requests during the partition (by design, for availability), and reconciling the
  resulting conflict is the cost that choice always deferred to partition-recovery time.
- **Example:**

  ```text
  region A (majority) accepts: UPDATE inventory SET qty = qty - 1 WHERE sku = 'X'  (5 -> 4)
  region B (minority, still serving for availability) accepts the same decrement independently
  partition heals: both sides claim qty = 4, but 2 units actually sold -> real qty should be 3
  ```

- **Resolution:** Apply the system's chosen conflict-resolution strategy (last-write-wins by
  timestamp, a custom merge function, or in genuinely ambiguous cases, surfacing the conflict for
  manual/business-level resolution) — the specific mechanism should have been decided as part of
  choosing AP in the first place, not improvised during the actual incident.
- **Prevention:** If a system is designed AP, conflict resolution needs to be a first-class,
  designed-and-tested part of the architecture from day one, not an assumption that partitions
  "probably won't happen" — they will, eventually, and the system needs a real answer ready.

</details>

### S10. A user immediately re-reads their own just-saved data and sees the old value {#user-immediately-re-reads-own}

- **Symptoms:** A user updates their profile/settings, sees a "saved" confirmation, but on the
  very next page load the old value is back — support gets reports of "my changes aren't saving"
  even though the write clearly succeeded server-side.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check whether reads are load-balanced across replicas independently of where the
  preceding write landed (Q34) — confirm by checking whether the "reverted" value reappears
  consistently after a short delay (replication lag catching up) rather than staying wrong forever.
- **Example:**

  ```text
  10:00:00.000  PATCH /settings {theme: "dark"}  -> primary commits, ack sent
  10:00:00.050  GET /settings                    -> routed to replica-2, lag = 180ms
  10:00:00.050  replica-2 still has theme: "light" -> UI reverts to light before the
                replica catches up 130ms later
  ```

- **Resolution:** Route the immediate post-write read for that user to the primary (or a replica
  confirmed caught up) for a short window, or have the client trust its own optimistic write
  instead of immediately re-fetching.
- **Prevention:** Treat "does this flow read its own write" as a required check for any feature
  with an immediate confirm-then-redisplay pattern, before it ships on top of a load-balanced
  read-replica setup.

</details>

### S11. One database shard is consistently far busier than the others, and its overload periodically degrades the whole system {#one-database-shard-consistently-far}

- **Symptoms:** Monitoring shows one specific shard with disproportionately high CPU/latency
  compared to its siblings, and its degradation correlates with broader system slowdowns.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A hot shard from a bad shard key choice (Q40) — a small number of high-activity
  keys landing on the same shard are generating a disproportionate share of total load, and the
  shard's own capacity is the actual bottleneck even though overall cluster capacity looks fine in
  aggregate.
- **Example:**

  ```text
  shard-us: cpu 94%, p99 latency 890ms
  shard-eu, shard-apac, shard-latam: cpu 20-30%, p99 latency 40ms
  cluster-wide average CPU reported on the main dashboard: 36% ("looks healthy")
  ```

- **Resolution:** Short-term mitigation might include manually isolating or specially caching the
  specific hot key(s)' data; the durable fix is re-sharding with a key (or a strategy incorporating
  consistent hashing, Q41, or splitting an outlier key further) that distributes load more evenly.
- **Prevention:** Model realistic access-pattern skew (not just storage volume) when initially
  choosing a shard key, specifically checking for known or plausible high-activity outliers before
  committing to a key that would concentrate them on one shard.

</details>

### S12. Choosing asynchronous replication for availability leads to a real, user-visible data-loss incident during a failover {#choosing-asynchronous-replication-availability-leads}

- **Symptoms:** A primary database failure triggers failover to a replica, and users report data
  they'd recently submitted (in the seconds before the failure) is missing from the promoted
  replica.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is the direct, known consequence of the async replication design choice
  (Q32) manifesting for real — replication lag meant the replica wasn't fully caught up at the
  moment of failover, and any writes not yet replicated at that instant are genuinely lost.
- **Example:**

  ```text
  10:41:03  primary DB fails
  10:41:03  replica was 1.8s behind at time of failure (normal lag for this system)
  10:41:05  replica promoted -> the last ~40 writes in that 1.8s window are gone,
            confirmed missing when customers report orders they placed "disappeared"
  ```

- **Resolution:** Communicate transparently with affected users about the specific lost data if
  it's identifiable, and reassess whether the RPO (Q72) this incident just demonstrated in
  practice actually matches what the business intended when async replication was chosen — if the
  tolerance was overestimated, that's the trigger to revisit toward a tighter-RPO design for the
  specific data where this matters most.
- **Prevention:** Make the RPO trade-off an explicit, documented decision communicated to
  stakeholders when async replication is chosen, framed around "this means up to N seconds of
  recent writes can be lost on an unplanned failover" in concrete terms.

</details>

### S13. A core service becomes the system's dominant bottleneck as the company's traffic grows 10x {#core-service-becomes-system-dominant}

- **Symptoms:** A service architected years earlier for a much smaller scale is now consistently
  the limiting factor on overall system throughput and latency, despite various tactical
  optimizations already applied to it.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Distinguish a genuine architectural ceiling (the current design fundamentally
  can't scale further regardless of tuning) from a solvable inefficiency (an unoptimized query, a
  missing cache) being mistaken for an architectural problem — the fix and its cost differ greatly
  depending on which it actually is.
- **Example:**

  ```text
  order-service p99 latency: 80ms (2 years ago, 500 req/s) -> 1,400ms (today, 6,000 req/s)
  already applied: query caching, connection pool tuning, read replicas
  still degrading linearly with load -> single-writer primary is the actual ceiling,
  not a fixable inefficiency
  ```

- **Resolution:** If it's genuinely architectural, this is where Q66's monolith-to-microservices
  or Q40's sharding decisions get revisited with the benefit of now actually knowing the real
  access patterns and bottleneck — propose a specific re-architecture targeted at the measured
  bottleneck, not a broad rewrite for its own sake.
- **Prevention:** Revisit architectural assumptions proactively at meaningful growth milestones —
  a system architected for the previous order of magnitude of scale is exactly the kind of thing
  worth explicitly re-evaluating before it becomes the thing blocking the next order of magnitude.

</details>

### S14. A slow dependency triggers a full-system outage that continues long after the dependency recovers {#slow-dependency-triggers-full-system}

- **Symptoms:** The recommendations service becomes slow for two minutes (a bad deploy, since rolled back). Within
  five minutes the product page, checkout and login all fail with timeouts. The dependency is healthy again, yet the platform stays down
  for 40 more minutes and only recovers after engineers restart services and block traffic at the load balancer.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A **cascading and metastable failure** (Q59). Trace the request path: the product service calls recommendations synchronously with a
  10-second timeout, so during the slowdown every worker thread is parked waiting; the thread pool and connection pool
  saturate, health checks fail, instances are restarted (cold caches, heavy start-up), and clients and upstream services **retry**, multiplying the load
  2–3×. Even when the dependency recovers, the retry traffic plus the cold start keep the system above capacity, so it stays down — the trigger is gone but the feedback loop sustains it.
  Evidence: thread-pool queue length and active-thread count flat at maximum, request rate to each layer higher than the
  user request rate, and a timeline showing retries as the dominant traffic.
- **Example:**

  ```text
  user req/s:               1,000  (constant)
  product -> reco calls:    1,000 -> 3,000 req/s (3 attempts, no backoff, no budget)
  reco capacity:            1,500 req/s   => stays overloaded although the original bug is fixed
  ```

- **Resolution:** Break the loop: shed load at the edge (rate-limit or reject a share of traffic with `503`), disable the non-essential call (feature flag on recommendations),
  scale out warmed instances, and reopen traffic gradually. Then fix the design: short timeouts (well under the user-facing budget), a **circuit breaker with a
  fallback** (show generic recommendations), bulkheaded pools so an optional dependency can't take all threads, retries with backoff, jitter and a retry budget, and bounded queues. Verify with a
  game-day test that injects 5 s latency into recommendations and confirms checkout stays healthy.
- **Prevention:** Classify dependencies as critical vs optional and degrade gracefully for the latter; propagate deadlines; alert on saturation (queue depth, thread usage) as well as errors;
  practice failure injection regularly; include "how does this behave when the dependency is slow, not down?" in every design review.

</details>

### S15. One Redis key receives most of the traffic; that node saturates while the cluster average looks fine {#one-redis-key-receives-most}

- **Symptoms:** During a flash sale, a Redis Cluster node sits at 100% CPU with rising latency and timeouts, while the other nodes are at 10%.
  Adding nodes and resharding doesn't help. The product-detail page for the sale item is slow for everyone.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A **hot key**: one key is mapped to one slot on one node, so adding shards cannot spread its load (Q40's shard-key lesson in a cache). Confirm with
  `redis-cli --hotkeys` (needs LFU policy) or `MONITOR` sampling briefly, per-key access metrics in the client, and node-level CPU/network compared across the cluster.
  Related to S7's cache-expiry stampede: check whether the key also expires simultaneously for all clients.
- **Example:**

  ```text
  GET product:99871      # 180,000 req/s -> all routed to the node owning slot 4128
  other keys             # ~2,000 req/s per node
  ```

- **Resolution:** Reduce the load on the single key: add a small **local in-process cache** (a TTL of a few seconds via Caffeine) so most reads never leave the app instance; **replicate
  the hot key** under several names (`product:99871#0..7`, choose one at random on reads, write to all) to spread it over nodes; use read replicas for reads; serve the
  page through the CDN (Q30). Protect against the expiry stampede with jittered TTLs and request coalescing/single-flight. Verify with a load test at flash-sale rates that no single node
  exceeds ~60% CPU.
- **Prevention:** Load-test with realistic *skewed* distributions (Zipf), not uniform keys; monitor per-key or per-slot traffic; pre-warm and pre-replicate known hot items
  (campaign products) before an event; design keys so extremely popular items have a multi-level cache.

</details>

### S16. The monthly cloud bill is 3× the forecast and nobody knows why {#monthly-cloud-bill-3-forecast}

- **Symptoms:** Finance flags a bill of $180k versus the $60k expected. There has been no traffic growth of that order, and no one can point to
  a specific change; the cost dashboard shows "EC2-Other" and "Data Transfer" as the largest lines.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Break the cost down by **service, account, region, and tag** (Cost Explorer / CUR queries) and look at *when* it increased, then correlate with the deploy
  and change history. Typical culprits: **NAT gateway / cross-AZ / cross-region data transfer** (a chatty service in another zone, traffic to S3 through a NAT rather than a gateway endpoint),
  a **logging or metrics explosion** (debug logging left on, high-cardinality labels), forgotten resources (unattached volumes, idle load balancers, old snapshots, abandoned test clusters),
  autoscaling that scales out but never in, oversized instances, uncapped serverless invocations from a retry loop or infinite trigger, and unlimited storage retention. The absence of tagging
  is itself the root cause of "nobody knows".
- **Example:**

  ```text
  Cost Explorer, group by usage type (month over month):
    NatGateway-Bytes           $ 4,200 -> $ 61,000     <- a new service reads S3 through the NAT
    CloudWatch Logs ingestion  $ 3,100 -> $ 38,000     <- DEBUG level enabled in production
  ```

- **Resolution:** Stop the largest leak first (add the S3 gateway endpoint, restore log levels, set a retention policy), delete orphaned resources, right-size and tune autoscaling
  scale-in; then confirm the daily cost curve bends within days. Negotiate with the owners using data, not blame, and record savings.
- **Prevention:** Mandatory **cost-allocation tags** (team, service, environment) enforced at deploy time; budgets and **anomaly-detection alerts** per account/team; cost review in
  architecture review (estimate the bill of a new design at 10× traffic); show teams their own spend (FinOps); lifecycle and retention defaults for logs, snapshots and buckets.

</details>

### S17. A big-bang data migration fails halfway through the cutover, and the team cannot cleanly roll back {#big-bang-data-migration-fails}

- **Symptoms:** On a Saturday cutover to a new database (or new service) after a six-month migration project, the migration script fails at 60% because of unexpected
  data (malformed legacy rows). The application has already switched some writers to the new system, so the two stores now contain different data. The team debates
  rolling forward versus rolling back for hours; leadership asks for an ETA nobody can give.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The plan lacked a **reversible, incremental path**: it depended on a single point-in-time copy with no
  validation of data quality beforehand, no way to keep both systems in sync, and a rollback plan that was never rehearsed (and impossible once new writes went to the new system only). The
  root causes are the big bang itself and untested assumptions about production data; the immediate need is to determine exactly which writes exist in which system.
- **Example:**

  ```text
  T-0   switch writes to new DB              (old DB frozen, no reverse sync)
  T+2h  migration of history fails at 60%    (legacy rows violate new constraints)
  T+3h  new DB has 3h of writes not in old DB -> "rollback" would lose 3h of customer data
  ```

- **Resolution:** Stabilize: stop further changes, **decide from data** — put the app in maintenance/read-only mode if needed, and reconcile by replaying the post-cutover writes into the old system
  (from the change log/outbox) or complete the fix-forward if the failure is understood and bounded. Communicate honestly and regularly. After recovery, redo the migration with the safe pattern:
  **expand/contract** and **dual-write or CDC-based sync** so old and new stay consistent, **shadow reads** comparing results, a **backfill in batches** that is
  idempotent and restartable, gradual traffic shifting by percentage or tenant, and a **rehearsed rollback** that is valid at each step until the old system is decommissioned. Verify by automated
  reconciliation (row counts, checksums, sampled comparisons) before each step.
- **Prevention:** Never plan a migration whose only rollback is restoring a backup; profile production data for anomalies early; rehearse the whole thing on a production-sized copy with timing; define go/no-go criteria and abort points in advance;
  keep the old system read-only and available for a fixed period after cutover; and treat the decommissioning of the old system as a separate, later decision.

</details>

### S18. Booking traffic jumps 50x when a vaccination campaign opens, and the booking API falls over {#booking-traffic-jumps-50x-vaccination}

- **Symptoms:** At 08:00 the campaign is announced on TV. Within minutes, p99 on availability search climbs to 10 s, booking returns 5xx, the database connection pool is exhausted, and users who retry make it worse.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Read traffic (availability search) and write traffic (booking) share the same primary database and pool. Every search recomputes slots from the appointments table. A few popular centres become hot rows, so bookings wait on locks and hold connections longer. Client retries without backoff multiply the load. Check pool wait time, `pg_stat_activity` lock waits, top queries by total time, and requests per user.
- **Resolution:** Put a **virtual waiting room** at the edge that admits users at the rate the backend can absorb. Serve availability from a cache or read replica with a short TTL (a few seconds of staleness is acceptable, because the booking re-checks). Keep the booking transaction short, enforce no-overlap in the database ([Persistence Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)) and return `409` quickly when the slot is taken. Rate-limit per user and per IP, and scale the stateless tiers out.
- **Prevention:** Load-test a "campaign opening" profile (spike test, see [Observability Q5](observability.md#load-stress-spike-soak-tests)). Pre-scale before known announcements, keep the waiting room behind a feature flag, separate read and write pools, and alert on pool saturation and booking error rate.

</details>

## 🗣️ Reported interview questions {#reported}

Questions reported from real interviews, grouped by topic. Each has a short model answer: expand it with the detailed questions and scenarios above, and say the answer aloud.

### Microservices & resilience

#### R1. Service A calls B, which calls C, and C is down. How do you prevent the failure from cascading? {#service-calls-b-calls-c}

**Answer:**

- **Timeouts** on every call.
- **Circuit breaker**: fail fast once C is unhealthy.
- **Bulkheads**: a separate pool per dependency.
- Few retries, with backoff and jitter.
- **Fallback**: cached data or a degraded feature.
- Asynchronous messaging where no immediate answer is needed.
- Health checks, load shedding, alerts.

#### R2. One microservice becomes slow and affects the entire system. What patterns do you implement? {#one-microservice-becomes-slow-affects}

**Answer:**

- Timeouts, circuit breaker, bulkhead.
- Rate limiting, load shedding, backpressure.
- Caching, or a queue to decouple.
- Autoscaling; retries only within a budget, or they make it worse.
- Find the slow dependency with distributed tracing.

#### R3. How do you handle cascading failures in microservices? {#handle-cascading-failures-microservices}

**Answer:**

- **Fail fast**: timeouts, circuit breakers.
- **Isolate**: bulkheads.
- **Degrade**: fallbacks, stale cache.
- **Shed** load, and avoid long chains of synchronous calls.
- **Test** failure with chaos experiments and load tests.

#### R4. How do you trace a request across 15 microservices? {#trace-request-across-15-microservices}

**Answer:**

- Use **distributed tracing**: a **trace id** (W3C `traceparent` header) passed through HTTP headers and message metadata.
- Instrument with **OpenTelemetry**; collect in Tempo, Jaeger or Zipkin.
- Put the trace id in every log line, to link logs, metrics and traces.

- In Java, the logging **MDC** (mapped diagnostic context) adds the id to every line.

#### R5. One microservice must communicate with another. Would you choose REST, Kafka, or gRPC? Why? {#one-microservice-communicate-another-rest}

**Answer:**

| Need | Choose |
|---|---|
| An immediate answer, simple contract | REST |
| Low latency, typed contract, internal, streaming | gRPC |
| Fire and forget, several consumers, receiver may be down, replay | Kafka |

Say the trade-off: synchronous calls couple availability; asynchronous messages add complexity and eventual consistency.

#### R6. A customer reports the same payment was processed twice. How do you prevent duplicate processing? {#customer-reports-same-payment-was}

**Answer:**

- The client sends an **idempotency key**.
- The server stores it with the result under a unique constraint and returns that result on a retry.
- Consumers are idempotent too (deduplication table or upsert).
- Use the outbox to avoid publishing twice.

See also the duplicate-payment answer in [Java Core & JVM](java-core-jvm.md).

#### R23. How do service discovery and load balancing work in microservices (Eureka/Consul, Kubernetes), and what does the API gateway do? {#service-discovery-load-balancing-gateway}

**Answer:**

Instances come and go, so callers cannot hard-code IP addresses.

- **Service discovery**: each instance registers in a registry (Eureka, Consul) and sends heartbeats; callers look up healthy instances by name.
- **Client-side load balancing** (Spring Cloud LoadBalancer) picks from that list; **server-side** puts a balancer in front.
- On **Kubernetes** you usually do not need Eureka: a `Service` gives a stable DNS name and balances over ready pods.
- The **API gateway** is the external entry: routing, TLS, authentication, rate limiting, aggregation, versioning.
- Change APIs by adding first, and run old and new versions side by side.

#### R24. Why does retrying 10 times immediately make an outage worse, and how do you combine retries, circuit breaker, timeouts and fallbacks? {#retry-storm-backoff-jitter-circuit-breaker}

**Answer:**

Immediate retries multiply load on a service that is already struggling: a **retry storm** that stops it recovering.

- Retry only **idempotent** calls and temporary errors (5xx, timeouts, not 4xx).
- **Exponential backoff with jitter** (`delay = random(0, base·2^n)`).
- Few attempts, and a **retry budget**.
- Combine: **timeout**, then retry, then **circuit breaker** (open, cool down, half-open), a **bulkhead**, a **fallback**.
- If A keeps retrying a B that never recovers, the missing piece is the circuit breaker.
- Resilience4j's usual order: Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead.

#### R25. What is event-driven architecture, and what are real examples? {#event-driven-architecture-examples}

**Answer:**

Services publish **events** (facts: `OrderPlaced`) to a broker; interested services react.

- **Benefits:** loose coupling, independent scaling, a consumer can be down, audit trail, easy to add consumers.
- **Costs:** eventual consistency, harder debugging, ordering, duplicates, schema changes.
- **Examples:** e-commerce (payment, stock, email react to an order), banking (fraud detection on transactions), IoT sensor streams, CDC (database changes update the search index), ride-hailing location events.
- **Goes with:** outbox, idempotent consumers, sagas, event sourcing, CQRS.

#### R26. How do you deploy a new service version with zero downtime? {#zero-downtime-deployment-new-version}

**Answer:**

Never stop the old version before the new one is ready.

- **Strategies:** rolling update (`maxUnavailable: 0`, `maxSurge: 1`), blue-green, canary (Argo Rollouts, Flagger).
- **Readiness probes**: only ready pods get traffic.
- **Graceful shutdown**: on `SIGTERM` stop accepting and finish in-flight requests (Spring `server.shutdown=graceful`, `terminationGracePeriodSeconds`, a `preStop` sleep).
- **Compatible database changes**: add a nullable column → deploy → backfill → switch → drop later.
- **Feature flags** separate deploy from release; have a tested rollback.

- The `preStop` sleep lets the load balancer deregister the pod first; API and event formats must also stay compatible.

#### R27. One microservice is very slow because of external API calls. How do you optimise it? {#slow-microservice-external-api-optimise}

**Answer:**

Measure first (which call dominates?), then:

1. Timeouts and a circuit breaker.
2. Call independent APIs **in parallel** (`CompletableFuture.allOf`, virtual threads): the latency becomes the slowest call, not the sum.
3. Cache slowly changing responses (Redis, Caffeine, stale-while-revalidate).
4. Reuse connections (keep-alive, HTTP/2).
5. Batch and deduplicate calls.
6. Move non-critical work to a queue and return `202`.
7. Aggregate several calls behind one endpoint (**BFF**, backend for frontend).
8. A bulkhead per dependency, and respect the provider's quota.
9. Fallbacks.

#### R28. Design an end-to-end architecture for a real-world microservices application. {#end-to-end-microservices-architecture}

**Answer:**

- **Edge:** CDN and **WAF** (web application firewall) → API gateway (TLS, auth, rate limit).
- **Services:** one per business area (users, catalogue, orders, payments, notifications), each with **its own database**, stateless, on Kubernetes.
- **Communication:** REST/gRPC when an answer is needed, **Kafka events** for state changes (outbox, idempotent consumers, sagas).
- **Data:** PostgreSQL, Redis, a search engine, object storage.
- **Resilience:** timeouts, retries, circuit breakers, bulkheads, degradation.
- **Security:** OAuth2/OIDC, mTLS (both sides present certificates) or a service mesh, a secrets manager.
- **Delivery:** a pipeline per service, containers, GitOps, canary.
- **Observability:** logs with correlation ids, metrics, traces, SLO alerts.
- **Trade-off:** start with few, larger services.

#### R43. Why use a microservices architecture, and what are its advantages (and what do you pay for them)? {#why-microservices-architecture-advantages}

**Answer:** Microservices split one application into small services, each built around a **business capability** (a bounded context: orders, payments, catalogue), with its **own database**, deployed independently and talking over the network (REST, gRPC, events). You choose it mainly for **organisational** reasons: several teams need to ship without waiting on each other (Conway's law), and parts of the system have very different load or reliability needs.

**Advantages:**

- **Independent deployment**: a team ships its service many times a day without a global release train; smaller deploys mean smaller blast radius and easier rollback.
- **Independent scaling**: scale only the hot part (10 checkout pods, 2 back-office pods) instead of replicating the whole monolith.
- **Fault isolation**: a crash or memory leak in recommendations doesn't kill checkout (with timeouts, circuit breakers, bulkheads: R1–R3).
- **Team autonomy and ownership**: one team owns one service end to end ("you build it, you run it"); clear boundaries, fewer merge conflicts.
- **Technology freedom**: pick the right tool per service (Java for payments, Python for ML, Elasticsearch for search) and upgrade frameworks service by service.
- **Smaller codebases**: easier to understand, faster builds and tests, faster onboarding.
- **Resilience to change**: a service can be rewritten or replaced behind its API without touching the others.

**What you pay (always say it):** network latency and partial failures, **distributed data** (no cross-service joins or ACID transactions → sagas, outbox, eventual consistency), heavy **ops** (CI/CD per service, Kubernetes, service discovery, gateway), mandatory **observability** (tracing, correlation IDs), harder end-to-end testing and contract versioning.

**Example:**

```text
E-commerce on Black Friday: checkout traffic x20, back-office flat.
Monolith  -> scale everything x20 (wasteful), one bug in reporting can take checkout down.
Services  -> autoscale only checkout + payment; reporting can crash, orders keep flowing;
             the payments team deploys a fix at 14:00 without waiting for the catalogue team.
```

**Why it's a trap:** listing only the advantages sounds junior. A senior answer gives the advantages **and** the costs, ties the choice to a real constraint (team size, independent scaling, deploy contention), and says the default is a **modular monolith** split later along proven boundaries ([Q66](#monolith-better-choice-microservices-real), [Q95](#extract-service-monolith-disrupting-users)).

### Payments / fund transfer

#### R7. Design a fund transfer system capable of handling millions of transactions. {#design-fund-transfer-system-capable}

**Answer:**

- Clarify consistency, latency and volume.
- Idempotent `POST /transfers`.
- The transfer row and a **double-entry ledger** (every movement is one debit and one credit) in one ACID transaction, partitioned by account.
- Events through an outbox to Kafka (key = account) for notifications, risk, reporting.
- A saga for steps across services.
- Strong consistency for balances, eventual for read views.
- Audit trail, reconciliation job, observability.

- Replicas and caches serve reads.

#### R8. What happens if Account A is debited but Account B's credit fails? {#happens-account-debited-but-account}

**Answer:**

Never leave it half done.

- **One database:** one transaction rolls both back.
- **Several services:** a **saga**: a pending state, idempotent retries of the credit, then a **compensation** (reverse the debit).
- A reconciliation job finds stuck transfers. Ledger entries make every movement traceable.

#### R9. How would you prevent duplicate transactions if the user clicks multiple times? {#prevent-duplicate-transactions-user-clicks}

**Answer:**

- Disable the button (comfort only).
- Enforce on the server with an **idempotency key** and a unique constraint: repeats return the first result.
- Add locking or a conditional state change on the transfer.

#### R10. How would you ensure transactions for an account are processed in order? {#ensure-transactions-account-processed-order}

**Answer:**

- **Partition by account**: Kafka key = account id, so one consumer handles an account's events in order.
- Or a queue or lock per account.
- A sequence number per account; hold back events that arrive early.

#### R11. Which design would you use to avoid duplicate transactions and ensure correct processing? {#design-avoid-duplicate-transactions-ensure}

**Answer:**

- Idempotency key with a unique constraint.
- Transactional outbox, idempotent consumers (an **inbox** table of processed message ids).
- Partition by account for ordering.
- ACID ledger writes, saga with compensation.
- Reconciliation as the safety net.

#### R12. Explain how the Saga pattern can be used for fund transfer. {#saga-pattern-used-fund-transfer}

**Answer:**

- Local steps: debit (or hold) A → credit B → confirm.
- Each step has a compensation (release the hold, refund A).
- If crediting B fails after retries, compensate in reverse order.
- Orchestration (one coordinator, easier to follow) or choreography (events, looser, harder to trace).

#### R13. Explain the architecture/flow of a Saga-based fund transfer system. {#architecture-flow-saga-based-fund}

**Answer:**

1. `POST /transfers` with an idempotency key → the transfer service stores `PENDING` and an outbox event.
2. The account service debits or holds A, emits `Debited`.
3. B is credited, emits `Credited`.
4. The transfer becomes `COMPLETED`.

On failure: `CreditFailed` → refund A → `FAILED`. All steps idempotent, state saved, timeouts and a recovery job for stuck sagas, DLQ and alerts.

#### R14. Which database would you choose and why? {#database}

**Answer:**

- A relational **ACID** database (PostgreSQL) for ledger and balances.
- Redis for idempotency and caching, Kafka for events, a read store for queries and reports.
- Shard by account if one node is not enough.

### Scaling & AWS-style ops

#### R15. Your API receives 100,000 requests per minute. How would you scale it? {#api-receives-100-000-requests}

**Answer:**

That is about 1,700 req/s: modest.

- Stateless instances behind a load balancer, autoscaling.
- Connection pool sized for the database.
- Caching (CDN, Redis), read replicas.
- Queues for slow work, rate limiting.
- Load test to find the first bottleneck (usually the database), and fix slow queries before adding machines.

#### R16. Users are abusing your API. How would you implement rate limiting? {#users-abusing-api-implement-rate}

**Answer:**

- At the edge (gateway, WAF, CDN) and in the app.
- Token bucket or sliding window per API key, user or IP.
- Counters in Redis, atomic.
- Return `429` with `Retry-After`; limits per plan; block repeat offenders.

#### R17. Your Redis cache crashes unexpectedly. How should your application behave? {#redis-cache-crashes-unexpectedly-application}

**Answer:**

- The cache is optional: fall back to the database, with timeouts and a circuit breaker.
- Protect the database from the stampede (one request refills a key, jittered TTLs, rate limit).
- Accept higher latency.
- Use Redis replication, Sentinel or Cluster, and warm the cache after recovery.

#### R18. A deployment causes increased latency. How do you identify the root cause and roll back safely? {#deployment-causes-increased-latency-identify}

**Answer:**

- Match the latency change with the deploy time (dashboards, traces, errors, saturation).
- Compare the release: code, config, dependencies, database migrations.
- If the SLO is at risk, roll back first (`kubectl rollout undo`), after checking migrations are backward compatible.
- Prevent with canary or blue-green and automatic rollback.

### Healthcare booking platform

#### R19. Patients search for "dermatologist near me, earliest availability". How do you serve that at scale? {#patients-search-dermatologist-near-earliest}

**Answer:**

Separate search from booking.

- A **search index** with location, specialty, languages, sector and a precomputed **next free slot**.
- That field is updated from booking events (Kafka) and repaired by a periodic recompute.
- Search is eventually consistent and briefly cached.
- Booking re-checks in the database ([Persistence Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)).
- Reads far outnumber writes: scale reads, keep the write path small and strongly consistent.

See also [Q94](#design-doctor-appointment-booking-system).

- The detailed slots of one practitioner come from the availability service.

#### R20. Design SMS and email reminders sent 24 h and 2 h before millions of appointments. {#design-sms-email-reminders-sent}

**Answer:**

- A table `(appointment_id, type, send_at, status)`, unique on `(appointment_id, type)`, indexed on `send_at`.
- Workers claim batches: `SELECT … WHERE send_at <= now() AND status = 'PENDING' FOR UPDATE SKIP LOCKED LIMIT 500`.
- **Re-read the appointment** before sending: cancelled ones get nothing.
- Provider failover, rate limits, idempotency key; respect time zone, quiet hours, opt-out.
- Mark `SENT`, retry with backoff, then dead-letter.
- Measure the delay after `send_at` and the failure rate per provider.

See [Q83](#design-notification-system-email-sms) and [Messaging Q39](messaging-rabbitmq-kafka.md#consumer-sends-appointment-reminder-sms).

#### R21. How do you let a practitioner share a medical document with a patient securely? {#let-practitioner-share-medical-document}

**Answer:**

- Upload to object storage in a certified health-data region, after a malware scan.
- **Envelope encryption**: each document has its own key, itself encrypted by a key management service (**KMS**).
- Metadata and the access list live in the database.
- A download checks permission on the server first (prevents **IDOR**, reading another person's object by changing an id, see [Security Q12](security.md#idor-broken-object-level-authorization)), then returns a **short-lived signed URL**.
- Append-only audit log, retention rules, revocation.
- Strongest option: end-to-end encryption ([Security Q20](security.md#end-end-encryption-patientpractitioner-messages)), which limits server features.

- Store the patient's consent with the access list.

#### R22. Design teleconsultation (video between a patient and a practitioner). {#design-teleconsultation-video-patient-practitioner}

**Answer:**

- **WebRTC**: browsers exchange encrypted audio and video directly.
- A **signaling** service (WebSocket) exchanges the connection details.
- **STUN** finds public addresses; **TURN** relays for networks that block direct connections (about 10–20% of calls).
- More than two people: a media server that forwards streams (**SFU**).
- Waiting room, short-lived token for the two participants only, no recording by default.
- Monitor call quality, offer a phone fallback. The hard part is reliability, not scale.

- Media is encrypted with DTLS-SRTP; the signalling messages carry the offer, answer and ICE candidates (possible network paths).

### More design exercises

#### R29. Design an e-commerce checkout. {#design-ecommerce-checkout}

**Answer:**

**Goal:** never oversell, never charge twice.

1. The cart service holds items.
2. Checkout creates an order `PENDING` with an idempotency key.
3. Reserve stock with a short expiry (conditional update or `SELECT … FOR UPDATE`).
4. Charge through the payment provider (idempotent, result by webhook).
5. Success: mark `PAID`, emit `OrderPaid` by outbox. Failure or timeout: release the stock (saga compensation).

**Pitfalls:** store a price snapshot, handle double clicks, poll the provider when webhooks are lost. Waiting room and rate limits for flash sales.

**Scale:** cache catalogue reads, queue the work after payment (email, analytics), and orchestrate order → stock → payment as a saga.

#### R30. Design a ride-hailing app: how do you find nearby drivers at very high request rates (Uber-style)? {#design-ride-hailing-nearby-drivers}

**Answer:**

- Keep **live positions in memory** (Redis `GEOADD`/`GEOSEARCH`), sharded by **map cell** (geohash, S2, H3 hexagons). A search reads the rider's cell and its neighbours.
- Positions arrive by WebSocket or MQTT into Kafka; history is saved asynchronously.
- **Matching** ranks drivers (arrival time, rating) and uses an atomic offer: one offer per driver, with a timeout.
- At very high rates: shard by city, cache busy cells, push instead of poll, accept positions a few seconds old.
- A *trip* is strongly consistent; the map is not.

- Under overload, degrade gracefully: bigger cells, slightly staler positions.

#### R31. Design Google Docs (real-time collaborative editing). {#design-google-docs-collaborative-editing}

**Answer:**

The hard part is several people editing the same text.

- **WebSocket** to a server that owns the document session (route all editors of one document to it).
- Merge edits with **OT** (operational transformation: a server orders and adjusts operations) or **CRDTs** (operations merge in any order, good offline).
- Save an **append-only operation log** plus **snapshots**: load = last snapshot + recent operations; history and undo come free.
- Cursors and presence through pub/sub; permissions; offline buffer and reconnect.
- Shard by document.

#### R32. Design a stock exchange (order matching engine). {#design-stock-exchange}

**Answer:**

**Goal:** strictly ordered, very fast matching, nothing lost or doubled.

- Gateways validate orders and check risk.
- A **sequencer** numbers every order and writes it to a durable log.
- A **single-threaded matching engine per symbol** keeps the **order book** (buy and sell queues by price, then time) and emits trades.
- Same input, same output: a standby replays the log to take over.
- Market data is broadcast; settlement and audit read the log later.
- Shard by symbol; keep the fast path in memory.

- On the fast path, avoid garbage-collection pauses and network hops; make every step idempotent and auditable.

#### R33. Design an object storage service like AWS S3. {#design-aws-s3-object-storage}

**Answer:**

API: `PUT/GET/DELETE bucket/key`, listing by prefix, multipart upload.

- A **metadata service** (key → size, version, permissions, location of pieces), sharded and replicated by consensus.
- A **data layer**: objects cut into chunks across storage nodes.
- Durability: 3 copies in different zones, or **erasure coding** (extra parity pieces rebuild lost ones, cheaper), checksums and background repair.
- Write the chunks first, the metadata last, so an object appears all at once.
- Also: versioning, moving old data to cold storage, removing orphan chunks.

- Target about 11 nines of durability; erasure coding (for example 8+4) trades CPU for space.
- Answer a write after a quorum of nodes, support range reads, and rate-limit hot prefixes.

#### R34. Design a Bluesky-style social network (decentralised, custom feeds). {#design-bluesky-decentralised-social-feed}

**Answer:**

- Each user's data is a signed repository on a **PDS** (personal data server); identities are portable.
- A **relay** merges all changes into one event stream (the **firehose**).
- **AppViews** consume it to build timelines, search and counts.
- **Feed generators** are independent services that return ranked post lists.
- Hybrid fan-out, eventual consistency, moderation as a separate labelling layer, media behind a CDN.
- Take-away: the event stream is the truth; everything else is derived.

#### R35. Design Reddit (communities, posts, votes, ranked feeds, comment trees). {#design-reddit}

**Answer:**

- **Votes**: many tiny writes. Accept them in Redis or Kafka, aggregate later; one `(user, item)` row makes a vote idempotent.
- **Ranking** (hot, top, new): computed periodically per community and cached in sorted sets.
- **Comments**: a tree (`parent_id` plus a path); load the best branches first.
- **Home feed**: fan-out on read over followed communities, cached.
- Search engine, moderation queues, rate limits, CDN for anonymous readers.

#### R36. Design Spotify (music streaming and playlists). {#design-spotify-music-streaming}

**Answer:**

- **Catalogue** (artists, tracks, playlists) with a search index, separate from **audio delivery**.
- Audio in several qualities, cut into small **segments** in object storage, served by CDN, prefetched by the app.
- Signed URLs and licence checks.
- Recommendations computed offline in batch.
- Listening events go through Kafka to analytics and royalties (must be exact).
- Watch the CDN hit ratio and the time to start playing.

- Also: adaptive bitrate, encrypted offline downloads, regional licensing and typeahead search.

#### R37. Design Tinder (geo-based swiping and matching). {#design-tinder-matching-app}

**Answer:**

- Flows: candidates → swipe → match → chat.
- Find candidates by **map cell** plus filters; prepare a batch of 100 per user and exclude those already seen.
- Swipes are write-heavy: a key-value store keyed `(swiper, target)`.
- On a like, check the reverse like: if present, create the match **once** (atomic) and emit `MatchCreated`.
- CDN for photos, fake-profile detection, swipe limits.

#### R38. How would you design YouTube-style metadata and views on MySQL? {#design-youtube-on-mysql}

**Answer:**

MySQL holds **metadata**; video files go to object storage and CDN. Grow in steps:

1. Indexes and query tuning.
2. Read replicas (the author reads from the primary).
3. A cache for popular video pages.
4. Sharding by `video_id` or `user_id` (**Vitess** hides it from the app).

Never do `UPDATE views = views + 1` per view: buffer in Redis or Kafka and write batches. Paginate comments by keyset. Move search and recommendations elsewhere.

#### R39. How would you design a serverless/function platform handling ~11.5M calls per second (Meta-style)? {#design-meta-serverless-11m-calls-per-second}

**Answer:**

The hard problem is using machines well under spiky, mixed load.

- Calls go into a **durable queue** first.
- A **scheduler** decides where and when (priority, deadline, resources) and delays non-urgent work to flatten peaks.
- Workers are pre-warmed and shared, to cut **cold starts** (the delay of starting a new instance).
- Work moves to regions with spare capacity.
- Quotas and backpressure protect downstream services.
- At-least-once execution, idempotent functions, retries, dead-letter queues.
- Trade-off: utilisation against latency, so separate urgent from delayable work.

- Real example: Meta's XFaaS platform.

#### R40. Design a ChatGPT-style LLM serving system. {#design-llm-serving-chatgpt-style}

**Answer:**

- **Front:** gateway with authentication and quotas; answers are **streamed** (SSE or WebSocket).
- **Conversation service:** stores history and builds the prompt that fits the model's context window.
- **Inference:** GPU workers with **continuous batching** (requests join and leave a running batch), reuse of the **KV cache** (work already done on the same prompt start), parallelism and **quantisation** (smaller numbers) to fit memory.
- **Scheduler:** queues by plan, refuses politely when full.
- **Watch:** time to first token, tokens per second, cost per request.
- Safety filters, autoscaling on queue depth, retries that do not bill twice.

- Cache the shared system prompt (**prefix caching**) and plan failover to another region.

#### R41. Design a delivery platform like Glovo, including courier matching under heavy competition for orders. {#design-glovo-delivery-platform-courier-matching}

**Answer:**

- **Services:** merchants, orders, matching, courier location, payments, notifications, arrival-time estimate.
- **Events** on Kafka: created → accepted → courier assigned → picked up → delivered, with outbox and idempotent consumers; payments as a saga.
- **Positions:** map cells in Redis; live tracking by WebSocket or SSE.
- **Matching:** collect orders and couriers for a short **window**, then assign together (fairer than first come first served); make each offer atomic (one offer per courier, one courier per order), expire it after about 15 s.
- Circuit breakers on routing and payments; fall back to a straight-line estimate.

#### R42. Design a system that processes billions of records. {#design-system-processing-billions-of-records}

**Answer:**

First ask volume, delay allowed (hours or seconds) and correctness needed.

- **Batch** (Spark, files in Parquet on object storage, Airflow) or **stream** (Kafka + Flink).
- **Partition** so work runs in parallel.
- Each task **idempotent and checkpointed** (it restarts where it stopped).
- Process only **new or changed** data.
- Columnar formats; avoid moving data between nodes and **skew** (one key much bigger than others; add a suffix to split it).
- Write in bulk; send bad records to a dead-letter path.
- Monitor throughput and lag; scale by adding workers.

- Detect new data with CDC or watermarks, and let queries skip unneeded data (predicate pushdown).

## 🧩 Practice exercises {#exercises}

Write your answer before opening the solution.

### E1. Estimate the shop's load

2M daily users view 20 products and place 0.05 orders each. Average and peak requests per second? Peak factor 5.

<details markdown="1">
<summary>Solution</summary>

Reads: 2M × 20 = 40M/day ≈ 40M / 86,400 ≈ **460/s**, peak ≈ **2,300/s**. Orders: 100,000/day ≈ **1.2/s**, peak ≈ **6/s**. Conclusion: cache reads; one database handles the writes.

</details>

### E2. Estimate the storage

100,000 orders per day, 2 KB each, kept 5 years, 3 copies.

<details markdown="1">
<summary>Solution</summary>

100,000 × 2 KB = 200 MB/day ≈ 73 GB/year ≈ 365 GB over 5 years, ≈ **1.1 TB** with 3 copies. No sharding needed.

</details>

### E3. Compute availability

A request needs a gateway (99.99%), an app (99.9%) and a database (99.9%). What is the total? What changes with two independent databases, either one enough?

<details markdown="1">
<summary>Solution</summary>

0.9999 × 0.999 × 0.999 ≈ **99.79%** (about 18 h down per year). Two databases: 1 − 0.001² = 99.9999% for that layer, total ≈ **99.89%**. The app is now the weak point.

</details>

### E4. Find the problem

Product pages take 3 s. The database CPU is at 95%, and one `SELECT` by `category_id` scans 5M rows. What do you do, in which order?

<details markdown="1">
<summary>Solution</summary>

1. Add the index on `category_id` and check with `EXPLAIN ANALYZE`. 2. Paginate. 3. Cache the page with a jittered TTL. 4. Only then a read replica. Measure after each step.

</details>

### E5. Choose the delivery method

Pick polling, SSE or WebSocket: (a) order status page, (b) chat, (c) a report ready within a few minutes.

<details markdown="1">
<summary>Solution</summary>

(a) SSE: the server only pushes. (b) WebSocket: both sides send often. (c) Simple polling: rare and not urgent.

</details>

### E6. Make it safe to retry

`POST /orders/42/cancel` also refunds the customer. A client retries after a timeout. How do you avoid two refunds?

<details markdown="1">
<summary>Solution</summary>

Change the state conditionally (`UPDATE orders SET status='CANCELLED' WHERE id=42 AND status='PAID'`); refund only when 1 row changed, through an outbox event; send the provider an idempotency key built from the order id.

</details>

### E7. Pick a shard key

A chat app stores messages. Shard by `message_id`, `user_id` or `conversation_id`?

<details markdown="1">
<summary>Solution</summary>

`conversation_id`: a conversation is read together and keeps its order. `message_id` scatters every read over all shards; `user_id` duplicates group messages. Watch for a huge group (hot shard) and add a time bucket to its key.

</details>

### E8. Mini design

In 20 minutes: a "notify me when back in stock" button for the shop, with 100,000 people waiting for one product.

<details markdown="1">
<summary>Solution</summary>

Table `(product_id, user_id)` with a unique constraint. Restocking publishes an event through the outbox. A worker reads the subscribers in batches and queues one notification each, with a deduplication key and a send rate the provider accepts. Delete the subscription once sent. To discuss: 100,000 people for 10 items, so send in waves.

</details>

## 🎤 Oral quiz {#oral-quiz}

Ten questions picked across the topics. Answer each **aloud in 2–3 minutes** without looking, as context → options → decision → trade-offs. Then open the question and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. [Q3. What steps do you follow in a system design interview?](#steps-follow-system-design-interview)
2. [Q12. How does a single server's architecture evolve?](#single-server-runs-out-cpu)
3. [Q57. A client retries a write after a timeout: what is the trap?](#idempotency-key-trap-client-retries)
4. [Q38. What does PACELC add to CAP?](#cap-gets-quoted-every-interview)
5. [Q85. Fan-out on write or on read for a feed?](#fan-out-write-fan-out)
6. [Q48. How do you update the database and publish an event?](#update-database-publish-event-losing)
7. [Q76. Design a URL shortener.](#design-url-shortener-bit-ly)
8. [Q94. Design a doctor appointment-booking system.](#design-doctor-appointment-booking-system)
9. [S1. Every cache entry expires at once](#after-deploy-every-cache-entry)
10. [S4. A regional outage becomes global](#regional-outage-turns-global-one)

## 📌 Cheat-sheet {#cheat-sheet}

### Method and numbers

> **Start here:** (1) ask functional and non-functional requirements; (2) follow the steps; (3) do rough maths; (4) fix only the bottleneck you see; (5) say your assumptions.

- **Method**: requirements → estimation → API and data → high-level design → deep dive → bottlenecks.
- **HLD vs LLD**: big boxes and flows, then the detail of one feature.
- **Numbers**: 86,400 s/day; 1M requests/day ≈ 12/s; peak 2–10×.
- **Latency**: RAM 100 ns, SSD 100 µs, same datacenter 0.5 ms, across continents 150 ms.
- **Percentiles**: watch p99, not the average.
- **Availability**: 99.9% ≈ 8.8 h down per year; parts in a chain multiply; redundancy removes single points of failure.
- **Request path**: DNS → TCP → TLS → HTTP → load balancer → app → database.

### Scaling and data

> **Start here:** (1) stateless services scale by adding instances; (2) default to a relational database; (3) delete the cache key after commit, plus TTL; (4) use cursor pagination; (5) choose the shard key for even load.

- **Scaling path**: bigger machine → load balancer + stateless apps → cache + replicas → CDN and object storage → queues → sharding.
- **Vertical vs horizontal**: simple with a ceiling, or unlimited with distributed complexity.
- **Load balancer**: L4 by connection, L7 by HTTP; round-robin or least connections.
- **API gateway**: one place for auth, rate limits, routing; keep it thin and redundant.
- **SQL vs NoSQL**: SQL by default; specialised stores as copies; NoSQL primary only for a nameable reason.
- **Index**: faster reads, slower writes. B-tree for general use, LSM for heavy writes.
- **Files**: object storage, key in the database.
- **Cache**: cache-aside by default; TTL always; delete, don't update; LRU eviction.
- **CDN**: shared content only.
- **Replicas**: scale reads; lag breaks read-your-writes.
- **Quorum**: R + W > N.
- **Shard key**: even *load*; consistent hashing to move few keys; more shards cannot split one hot key (use local cache, replication or counter splitting).
- **IDs**: time-ordered (UUIDv7, Snowflake); beware clocks going backwards.
- **Pagination**: keyset over `OFFSET`.
- **Search**: inverted index, a derived copy.

### Asynchronous and real-time

> **Start here:** (1) slow work goes to a queue; (2) expect duplicates; (3) use an outbox; (4) SSE before WebSocket.

- **Queue**: decouples, levels load, retries; alert on the age of the oldest message; dead-letter poison messages.
- **Workers**: jobs/s × seconds per job = workers needed.
- **Outbox**: data row and event row in one transaction.
- **Batch vs stream**: batch unless seconds matter.
- **Live updates**: long polling (simple), SSE (server → client), WebSocket (both ways, stateful).

### Consistency and distributed systems

> **Start here:** (1) CAP and PACELC are choices per use case; (2) strong for money and stock, eventual for likes; (3) idempotency keys stop duplicates; (4) a majority decides; (5) locks give efficiency, not correctness.

- **CAP**: during a partition, consistency or availability. **PACELC**: otherwise latency or consistency.
- **Sync vs async replication**: no loss but slow, or fast with possible loss on failover.
- **Double booking**: a database constraint or conditional update, never read-then-write.
- **2PC vs saga**: atomic but blocking, or local steps with compensations.
- **Consensus**: 3 nodes survive 1 failure, 5 survive 2.
- **Clocks**: do not order events by wall-clock time.
- **Distributed lock**: can expire while held; use fencing tokens.
- **Bloom filter**: "no" is certain. **HyperLogLog**: distinct count. **Merkle tree**: find differences.

### Reliability, operations and security

> **Start here:** (1) bound every queue; (2) timeout + backoff + jitter; (3) shed load; (4) size each region to absorb the other; (5) practise failure.

- **Retries**: only idempotent calls and temporary errors, at one layer, with a budget.
- **Circuit breaker** and **bulkhead**: stop calling what is broken; isolate what is slow.
- **Overload**: bounded queues, backpressure, `429`/`503` + `Retry-After`.
- **Cascading failure**: slow is worse than down.
- **Monolith first**; split for a current, real constraint.
- **CQRS**: only where reads and writes truly conflict.
- **Observability**: metrics, logs, traces; alert on what users feel.
- **Deployment**: rolling, blue-green, canary; expand/contract for schemas.
- **RTO/RPO**: allowed downtime / allowed data loss, decided by the business.
- **Security**: authenticate, authorise on the server, parameterized queries, TLS, encryption at rest.
- **Rate limit**: token bucket in Redis; decide fail-open or fail-closed.
- **Cloud cost**: check data transfer, logs, metric cardinality, orphaned resources.
- **Migrations**: expand, copy, verify, switch, remove; keep a rollback.

### Classic designs (one line each)

> **Start here:** remember one idea and one trade-off per design.

- **URL shortener**: base62 of a leased counter range, key-value store, cached redirects. `301` or `302`.
- **ID generator**: timestamp + worker id + sequence.
- **Rate limiter**: shared atomic counters.
- **Key-value store**: consistent hashing, replication, quorum, LSM.
- **Typeahead**: precomputed prefix → top results.
- **Web crawler**: per-host queues, politeness, bloom filter.
- **Notifications**: queue per channel and priority, idempotency key.
- **Scheduler**: claim due jobs with `SKIP LOCKED` and a lease.
- **Feed**: push for normal users, pull for celebrities.
- **Chat**: WebSocket gateways, persist then route, sequence per conversation.
- **File sync**: metadata in SQL, hashed blocks in object storage.
- **Video**: direct upload, parallel transcoding, CDN.
- **Leaderboard**: Redis sorted set.
- **Click aggregation**: Kafka, time windows, raw events kept for reconciliation.
- **Payments**: idempotency key + state machine + reconciliation; money in integer cents.
- **Booking**: the database enforces "one booking per slot".

## 📖 Glossary {#glossary}

| Term | Plain meaning |
|---|---|
| ACID | Atomic, consistent, isolated, durable transactions |
| API | The list of requests a program accepts from other programs |
| AZ | Availability zone: a separate datacenter in a region |
| Backpressure | Telling the sender to slow down |
| CAP | Consistency or availability during a network partition |
| CDC | Change data capture: streaming database changes |
| CDN | Servers around the world that hold copies close to users |
| CQRS | Separate paths for writes and reads |
| CRDT | Data type whose copies merge without conflicts |
| DAU | Daily active users |
| DLQ | Dead-letter queue: where failed messages are put aside |
| DNS | Turns names into IP addresses |
| Idempotent | Doing it twice has the same effect as once |
| Jitter | A random extra delay |
| JWT | Signed token carrying identity |
| Latency | Time taken by one request |
| LB | Load balancer |
| LSM | Log-structured merge tree, a write-friendly storage layout |
| NTP | Protocol that synchronises clocks |
| OOM | Out of memory |
| p99 | 99% of requests are faster than this |
| PACELC | CAP plus: otherwise latency or consistency |
| Quorum | The minimum number of copies that must answer |
| RPO | Data loss you accept, in time |
| RPS | Requests per second |
| RTO | Downtime you accept |
| Sharding | Splitting data across machines |
| SLA / SLO / SLI | Contract promise / internal target / measurement |
| SPOF | Single point of failure |
| SSE | Server-sent events |
| Throughput | Work done per second |
| TLS | Encryption used by HTTPS |
| TTL | Time to live: how long a copy stays valid |
| WebRTC | Direct audio and video between browsers |
| WebSocket | A connection both sides can write to at any time |
