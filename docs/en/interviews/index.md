# Interview Preparation — Full Stack Java / React (Senior)

## Modules

| # | Module                                                      | Focus                                                             |
|---|-------------------------------------------------------------|-------------------------------------------------------------------|
| 1 | [`Java Core & JVM`](java-core-jvm.md)                       | records, sealed, virtual threads, concurrency, GC                 |
| 2 | [`Design Patterns`](design-patterns.md)                     | Principles, all GoF patterns, app, concurrency and distributed patterns, when (not) to use them |
| 3 | [`Persistence & SQL`](persistence-sql-postgres.md)          | SQL from zero, views, procedures, PG internals, indexes, ORM      |
| 4 | [`Spring & Architecture`](spring-architecture.md)           | Spring learning path: Boot, web, JDBC/JPA/MyBatis, security, tests, batch, cloud, hexagonal                           |
| 5 | [`REST API Design`](rest-api.md) | HTTP basics, resources and status codes, payloads, Spring, errors, pagination, idempotency, caching, security, async and webhooks, testing, evolution, production |
| 6 | [`Security`](security.md) | OAuth2/OIDC, JWT, Spring Security, injection/XSS/CSRF/IDOR/SSRF, supply chain |
| 7 | [`React & TypeScript`](react-typescript.md)                 | Web, JS, TS, React, Next.js, security, testing                                   |
| 8 | [`Angular & TypeScript`](angular-typescript.md) | TS, components, signals, DI, routing, forms, RxJS, performance, testing |
| 9 | [`Caching & Redis`](caching-redis.md) | Redis data structures, eviction, stampede, Spring Cache pitfalls, locks, Cluster |
| 10 | [`Messaging`](messaging-rabbitmq-kafka.md)                  | RabbitMQ vs Kafka, idempotency, sagas                             |
| 11 | [`Elasticsearch & OpenSearch`](elasticsearch-opensearch.md) | Lucene, mappings, shards, relevance, cluster operations, Elastic Certified Engineer labs |
| 12 | [`Full Stack & DevOps`](fullstack-devops-k8s.md)            | Linux, network, Git, Docker, CI/CD, K8s, Terraform |
| 13 | [`Cloud (AWS)`](cloud-aws.md) | IAM, VPC, ECS/EKS/Lambda, managed data & messaging, SPA hosting, HA, cost |
| 14 | [`Observability & Performance`](observability.md) | RED/USE, percentiles, correlation, cardinality, SLO alerts, k6/Gatling, coordinated omission, capacity |
| 15 | [`System Design`](system-design.md)                         | Method, networking basics, estimation, availability, storage, scaling, distributed systems, design exercises, glossary |
| 16 | [`Kotlin`](kotlin.md) | Null safety, sealed/value classes, coroutines, Spring + JPA plugins, Java interop |
| 17 | [`AI Engineering & Claude Code`](claude-code.md)           | LLM basics, Claude Code from first session to plugins, spec-driven dev, RAG, security |
| 18 | [`Live Coding`](coding/index.md) | Method, Big-O, core patterns (hashing, windows, BFS/DFS, heaps, DP), Java pitfalls, take-homes |
| ✓ | [`Mock Interview`](mock-interview.md)                       | Readiness checklist for the day before                            |

Curated links per topic live under **Resources › [Further Reading](../resources/further-reading.md)**.

## Suggested revision plan (D-7)

| Day | Morning                        | Afternoon                     |
|-----|--------------------------------|-------------------------------|
| D-7 | Module 1 (Java Core)           | Module 4 (Spring)             |
| D-6 | Module 3 (SQL/Persistence)     | Module 4: testing (Part 5) + review module 1 |
| D-5 | Module 10 (Messaging) | Module 7 (React) |
| D-4 | Modules 12 + 13 (DevOps/K8s, Cloud) | Module 6 (Security) + review modules 3, 7 + 10 |
| D-3 | Module 15 (System Design) | Module 17 (AI Engineering) |
| D-2 | Module 2 (Design Patterns) + cheat-sheets | Module 18 (Live Coding, 2 timed problems) + mock interview (out loud) |
| D-1 | Weak spots identified          | Rest + light review           |

## Difficulty legend

- 🟢 **Fundamentals** — expected from any experienced developer.
- 🟡 **Senior traps** — distinguish a senior.
- 🔴 **Expert / Open** — architecture, trade-offs, open-ended questions.

## Module structure

| Section                 | Content                                 |
|-------------------------|-----------------------------------------|
| 🟢 Fundamentals         | expected from any experienced developer |
| 🟡 Senior traps         | what distinguishes a senior             |
| 🔴 Expert / Open        | architecture and open questions         |
| 🎯 Real-world scenarios | detailed production cases               |
| 🗣️ Reported questions   | questions from real interviews with short model answers (`R1`, `R2`…): Java, Spring, SQL, REST, Design Patterns, Caching, Messaging, React, System Design, Cloud, Security, DevOps, Claude Code |
| 🎤 Oral quiz            | ten questions to answer out loud, self-scored |
| 📌 Cheat-sheet          | Quick review the day before             |

**Elasticsearch & OpenSearch** adds a **🏅 Elastic Certified Engineer labs** section: hands-on tasks in the exam's style, numbered as scenarios and solved on a live cluster.

## Scenario format

Each scenario follows the same outline:

1. **Symptoms** — what we observe concretely (metrics, errors, complaints).
2. **Diagnosis** — investigation steps, with the tool and hypothesis being tested.
3. **Resolution** — immediate mitigation, root correction, verification.
4. **Prevention** — durable safeguards (test, alert, team rule).

### In an interview

Walking through this outline out loud shows an engineering method rather than a memorized answer. Always state how you verify that the fix works.

## Interview tips

- **Structure your answers**: context → options → decision → trade-offs.
- **Think out loud.**
- **Give concrete examples from your experience.**
- **Admit what you don't know**, then reason through it.
- **For system design**, clarify requirements (load, latency, consistency) before drawing.
- **For coding** ([module 18](coding/index.md)), discuss complexity, edge cases and tests.

## Final checklist

Once you've been through every module, [`mock-interview.md`](mock-interview.md) is a compact,
self-assessable checklist for the day before — work through it and be honest about which items
you can't yet answer from memory, with code, on the spot.
