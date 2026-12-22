# Observability & Performance

How to see what a system does and how fast it does it: telemetry, percentiles, SLOs and alerting, then load testing (k6, Gatling), bottleneck hunting and capacity. The end-to-end p95 exercise is [Full Stack Q61](fullstack-devops-k8s.md#reducing-endpoint-p95-latency-9); rules live in [Best practices › Observability](../best-practices/observability.md).

## 🟢 Fundamentals

#### Q1. What is the difference between monitoring and observability? {#monitoring-observability}
**Answer:** Monitoring checks known failure modes with predefined dashboards and alerts. Observability lets you ask **new** questions about unknown failures from the telemetry you emit (rich, high-cardinality events, traces, metrics). In practice: structured logs with context, traces across services, and metrics for SLIs, so you can go from a symptom to a cause without shipping new code.

#### Q2. What are the three pillars of observability, and what does each one actually tell you? {#three-pillars-observability-each-one}
**Logs** are discrete, timestamped events — what specifically happened, with detail (an error
message, a specific request's parameters) — best for deep-diving into one specific occurrence
once you already know roughly where to look. **Metrics** are aggregated numeric measurements over
time (request rate, error rate, latency percentiles, CPU/memory usage) — best for seeing trends,
setting alerting thresholds, and answering "is the system healthy right now" at a glance, but
without the detail of any single event. **Traces** follow one request's path through a
distributed system, showing the timing of each hop/span — best for answering "where in this
multi-service call chain did the time go, or where did it fail" for a specific request. The three
are complementary, not substitutes: metrics tell you something is wrong and roughly where; traces
narrow down which specific hop; logs give you the exact detail of what happened there.

**Example:**

```text
metric (aggregate): "is something wrong?"
http_requests_total{route="/pay",status="500"}  -> error rate 4% since 14:02

trace (one request): "where did the time go?"
trace 4bf92f35  POST /pay 2.3s
 ├─ api-gateway           12ms
 ├─ payment-service      2.2s
 │   └─ SELECT orders     2.1s   <-- the slow span

log (one event): "what exactly happened?"
{"ts":"14:02:07","level":"error","trace_id":"4bf92f35","msg":"pool timeout after 2000ms"}
```

#### Q3. What are the RED and USE methods, and which metrics do you alert on? {#red-methods-metrics-alert}
**Answer:** **RED** for services: Rate, Errors, Duration (per endpoint). **USE** for resources: Utilization, Saturation, Errors. Alert on **symptoms users feel** (error rate, latency SLI burning budget), not on every cause (CPU 80%). Causes go on dashboards for diagnosis.

#### Q4. What do p50, p95 and p99 latency tell you, and why is the average misleading? {#p50-p95-p99-latency-average}
**Answer:** A percentile answers "what latency do *this fraction* of requests stay under?". **p50** (the median) is the
typical request; **p95** means 1 request in 20 is slower than this; **p99** means 1 in 100 is. The **average** hides the
shape of the distribution: latency is almost never a bell curve but a long-tailed one, so a handful of 5-second requests
barely move a 120 ms mean while ruining the experience of real users. Tail latency matters more than it looks because of
*fan-out and repetition*: a page that calls 10 services each with a 1% slow tail is slow for roughly 10% of page loads, and a
user who makes 50 requests in a session will almost certainly hit a p99 one. Percentiles also drive **SLOs** ("99% of
booking calls under 500 ms over 30 days") and **error budgets** (see [Observability Q14](observability.md#slos-error-budgets-drive-release)). Practical
rules: (1) always measure **server-side histograms** (Micrometer `publishPercentileHistogram`, Prometheus
`histogram_quantile`) and never average percentiles across instances: aggregate the buckets, then compute the quantile;
(2) look at p50 vs p95 vs p99 together: p50 up means everything is slower (CPU, algorithm), p50 flat but p99 up means a
subset is slow (GC pauses, lock contention, a cold cache, one bad replica, a slow query on a few tenants); (3) beware
**coordinated omission** in load tests: if the tool waits for slow responses before sending the next request it
under-reports the tail, so use an open-model injector (see [Spring Q86](spring-architecture.md#load-test-rest-api-gatling)).

**Example:**

```text
1000 requests: 950 take 100 ms, 40 take 800 ms, 10 take 5 s
mean = (950*0.1 + 40*0.8 + 10*5) / 1000 = 0.177 s   <- looks fine
p50  = 100 ms     p95 = 800 ms     p99 = 5 s        <- the real story
```

```promql
# p95 over 5 min, aggregated across all pods:
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{uri="/appointments"}[5m])))
```

**Why it's a trap:** reporting "average latency 177 ms" in a dashboard or an interview hides the slow tail, and averaging
per-pod p99s is mathematically meaningless. Also, percentiles of *success-only* requests hide timeouts that never
completed: track errors and latency together.

#### Q5. What are load, stress, spike and soak tests, and what does each find? {#load-stress-spike-soak-tests}
**Answer:** **Load**: expected traffic, checks you meet the SLO. **Stress**: ramp beyond capacity to find the breaking point and how the system fails (gracefully or not). **Spike**: sudden jump, tests autoscaling and queues. **Soak**: moderate load for hours, finds leaks, connection exhaustion and slow degradation. Run them against a production-like environment with realistic data volume.

#### Q6. How do you write a load test in k6 or Gatling, and what makes it realistic? {#write-load-test-k6-gatling}
**Answer:** Model **user journeys** with think time, not one hot endpoint; use varied data (not the same id, which hits caches); ramp up; set **thresholds** that fail the run. Use an open model (fixed arrival rate) for public APIs, a closed model (fixed users) for internal tools.

**Example:**

```javascript
export const options = {
  scenarios: { api: { executor: 'constant-arrival-rate', rate: 100, timeUnit: '1s',
                      duration: '5m', preAllocatedVUs: 200 } },
  thresholds: { http_req_failed: ['rate<0.01'], http_req_duration: ['p(95)<300'] },
};
```

## 🟡 Senior traps

#### Q7. How do you correlate logs, metrics and traces across services? {#correlate-logs-metrics-traces-across}
**Answer:** Propagate a **trace context** (W3C `traceparent`) on every hop, HTTP and messaging; put `traceId`/`spanId` into every log line through MDC so a log search jumps to the trace and back. Use exemplars on metrics to link a slow bucket to a sample trace. In Spring Boot 3 this comes from Micrometer Tracing with an OpenTelemetry bridge.

**Example:**

```text
2026-10-13 10:02:11 INFO  traceId=4bf92f35 spanId=00f067aa  Payment captured id=981
```

#### Q8. Put the three pillars of observability into practice — what does "good" actually look like for each? {#put-three-pillars-observability-practice}
**Answer:** **Structured logging**: emit logs as structured data (JSON, not free-text) with
consistent fields (a request/trace ID, service name, severity) so they're searchable and
correlatable across services, not just human-readable one at a time. **Metrics**: the RED method
for request-driven services (Rate, Errors, Duration — per endpoint) and the USE method for
resources (Utilization, Saturation, Errors — per CPU/memory/disk/queue) give a structured,
repeatable checklist for what to instrument, rather than an ad-hoc collection of whatever metrics
happened to seem interesting at the time. **Distributed tracing**: propagate a trace ID across
every hop (HTTP headers, message metadata for async hops — see [Messaging](messaging-rabbitmq-kafka.md)) using a
standard (OpenTelemetry) so a single request's full path and timing across services is
reconstructible, not just each service's isolated view.

**Example:**

```json
{"ts":"2024-03-11T10:00:00Z","level":"error","service":"orders","traceId":"a1b2c3","msg":"payment failed"}
```

**Why it's a trap:** treating "we have logs" as equivalent to "we have observability" —
unstructured, untraceable logs with no shared trace ID across services still leave you manually
correlating timestamps across a dozen services during an incident, exactly the slow-diagnosis
failure mode structured logging plus tracing exists to eliminate.

#### Q9. What is metric cardinality, and how does it blow up a monitoring bill? {#metric-cardinality-blow-up-monitoring}
**Answer:** Each unique combination of label values is a separate time series. Labels such as `userId`, `orderId`, a full URL or an exception message multiply series into millions, causing memory pressure and cost. Keep labels bounded (endpoint template, status class, region); put high-cardinality detail in logs and traces instead.

#### Q10. Head-based vs tail-based trace sampling: how do you choose? {#head-based-tail-based-trace}
**Answer:** Head-based decides at the start (for example 5% of requests): cheap and simple but may drop the interesting traces. Tail-based decides after the trace completes in a collector, keeping all errors and slow requests plus a sample of the rest: more useful but needs buffering and more memory. Always keep error and high-latency traces.

#### Q11. What is coordinated omission, and why do some load tests report latencies that are too good? {#coordinated-omission-some-load-tests}
**Answer:** A closed-loop tool that waits for each response before sending the next hides stalls: during a 5 s freeze it sends no requests, so the slow period is under-counted and the p99 looks fine. Use an open model with a fixed arrival rate, or a tool that corrects for it (wrk2, HdrHistogram, k6 arrival-rate executors), and always report p95/p99/max, never only the mean.

#### Q12. How do you find the bottleneck when throughput stops growing? {#find-bottleneck-throughput-stops-growing}
**Answer:** Apply the **USE method** per resource (Utilization, Saturation, Errors): CPU, memory, disk, network, then software resources such as connection pools, thread pools and locks. Look at the saturated one: a pool at 100% with a growing wait queue, a CPU core pinned, GC pauses, or a database at its connection limit. Confirm with a profiler or traces, change one thing, retest.

#### Q13. How do Little's law and the connection pool relate to capacity? {#little-law-connection-pool-relate}
**Answer:** Little's law: concurrency = throughput × latency. At 200 req/s with 100 ms latency you need about 20 requests in flight. A DB pool of 10 then caps you near 100 req/s whatever the CPU says. Size pools from this arithmetic, and remember that more threads than the database can serve only lengthens queues.

## 🔴 Expert / Open

#### Q14. How can SLOs and error budgets drive release decisions, and what do you do when the budget is exhausted? {#slos-error-budgets-drive-release}
An **SLI** is a measured indicator of user-visible quality (the fraction of requests that succeed and complete under 300 ms), an
**SLO** is the target for it over a window (99.9% over 30 days), and the **error budget** is the allowed failure that remains
(0.1% ≈ 43 minutes of full downtime per month). The budget turns the argument "ship faster" vs "be more reliable" into a shared, data-driven rule:
while budget remains, teams can take risk — deploy often, run experiments, do migrations; when it is burning too fast, feature
releases slow and engineering effort shifts to reliability work until it recovers. To make it operational: define SLIs from the user's viewpoint (not CPU),
alert on **burn rate** with multiple windows (a fast burn pages immediately, a slow burn opens a ticket) instead of on raw thresholds
that flap ([Full Stack S22](fullstack-devops-k8s.md#call-phone-rings-dozens-times)), and let the deployment pipeline consult the budget — progressive delivery halts a canary that consumes budget too quickly
([Full Stack Q50](fullstack-devops-k8s.md#compare-blue-green-canary-rolling)). Agree beforehand on the **policy** for exhaustion (freeze non-critical releases, prioritize the postmortem's action items) and get product
and engineering leadership to sign it, or it becomes toothless. Pitfalls: a 99.99% SLO nobody needs (each extra nine costs disproportionately
more), SLOs on internal components no user notices, budgets that are never enforced, and measuring at the server while ignoring what the
client experiences. A good answer also notes that a service *too* reliable (a permanently untouched budget) is a signal to release faster or relax the SLO.

**Example:**

```text
SLO: 99.9% of requests succeed in < 300 ms over 30 days
Error budget = 0.1% of 30 d = 43.2 min (or 1 request in 1,000)

Burn rate = actual error rate / allowed error rate
error rate 1.44% => burn 14.4x => 2% of the budget gone per hour => page
error rate 0.1%  => burn 1x    => budget lasts exactly 30 days    => ticket at most
Budget exhausted -> freeze non-critical releases until it recovers
```

Define an SLI (for example share of requests under 300 ms and non-5xx) and an SLO (99.9% over 30 days), giving an error budget. Alert on **burn rate**: a fast window (for example 14× burn over 1 h) pages immediately, a slow window (for example 2× over 6 h) opens a ticket. This cuts noise from short blips and still catches slow leaks.

#### Q15. Design the observability stack for a new microservices platform from scratch. {#design-observability-stack-new-microservices}
Standardize instrumentation *before* services multiply — adopt OpenTelemetry as the common
standard across services for traces and metrics from day one (retrofitting consistent tracing
across a large, already-fragmented fleet is far more expensive than starting consistent), with
every service propagating trace context across both synchronous (HTTP headers) and asynchronous
(message metadata, [Messaging](messaging-rabbitmq-kafka.md)) boundaries. Structured logging (Q8) shipped to a central
aggregator (rather than each service's logs living only on its own host/pod, inaccessible once
that pod is gone) with a consistent schema including the trace ID, so a specific trace can be
cross-referenced directly to its corresponding log lines across every service it touched. Metrics
following RED/USE (Q8) scraped centrally (Prometheus or equivalent) with dashboards built around
actual service-level objectives (SLOs) rather than a raw wall of every available metric, and
alerting tied to those SLOs (symptom-based: "error rate/latency budget is being burned,"
detected from the user-facing impact) rather than purely cause-based alerts (a specific internal
metric crossing a threshold that may or may not actually be user-impacting) — symptom-based
alerting scales much better as the number of services grows, since it doesn't require anticipating
and alerting on every possible internal failure mode individually. The single highest-leverage
early decision is the tracing standard and propagation discipline, since every other pillar
becomes far more valuable once traces let you cross-reference logs and metrics to a specific
request's actual path.

**Example:**

```yaml
# OpenTelemetry Collector: one pipeline, every service speaks OTLP
receivers:
  otlp: { protocols: { grpc: {}, http: {} } }
exporters:
  otlp/tempo: { endpoint: tempo:4317 }                      # traces
  prometheusremotewrite: { endpoint: http://mimir/api/v1/push }   # metrics
  loki: { endpoint: http://loki:3100/loki/api/v1/push }     # logs (with trace_id)
service:
  pipelines:
    traces:  { receivers: [otlp], exporters: [otlp/tempo] }
    metrics: { receivers: [otlp], exporters: [prometheusremotewrite] }
    logs:    { receivers: [otlp], exporters: [loki] }
```

#### Q16. How do you put performance checks into CI/CD without flaky results? {#put-performance-checks-ci-cd}
**Answer:** Run a small, fixed smoke load on every merge against a stable environment and compare to a baseline with a tolerance (for example p95 within 15%); run the long soak/stress nightly. Fail on SLO thresholds, store results over time, and isolate noisy neighbours (dedicated runners). Treat a regression like a failing test: bisect to the commit.

## 🎯 Real-world scenarios

### S1. Customers report errors, but all dashboards are green {#customers-report-errors-but-all}
- **Symptoms:** Support tickets mention failed payments for one region; error-rate and CPU dashboards look normal.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Averages hide a partial failure. Slice the error rate by region, endpoint and version, then follow one failed request's trace to the failing dependency.
- **Resolution:** Fix or roll back the cause, then add the missing SLI (per-region success rate) and a burn-rate alert on it.
- **Prevention:** Alert on user-facing SLIs with meaningful dimensions, and run synthetic probes per region.

</details>

### S2. Users tweet about failed checkouts 40 minutes before the first alert fires {#alert-fires-after-users-notice}
- **Symptoms:** The post-mortem timeline shows support tickets at 14:05, the page at 14:45. The alert was `error_rate > 5% for 30m` on the whole API.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The alert averages checkout (low volume, critical) with high-volume healthy endpoints, so a 30% checkout failure is diluted below 5%. The long `for:` window adds 30 minutes on top.
- **Example:**

  ```promql
  # per-SLO burn rate, fast window: 2% of a 30-day budget in 1h
  sum(rate(http_requests_total{route="/checkout",code=~"5.."}[5m]))
    / sum(rate(http_requests_total{route="/checkout"}[5m])) > 14.4 * 0.001
  ```

- **Resolution:** Define an SLO per critical user journey (checkout, login), alert on multi-window burn rate (fast 1h/5m + slow 6h/30m) instead of a global threshold, and add a synthetic probe that runs a real checkout every minute.
- **Prevention:** Every post-mortem records 'time to detect' and 'who detected it'; if customers detected it first, an alerting action item is mandatory.

</details>

### S3. Prometheus restarts in a loop with OOM after a harmless-looking release {#prometheus-oom-label-cardinality}
- **Symptoms:** Dashboards go blank, Prometheus memory goes from 6 GB to 40 GB within hours of a deploy; `prometheus_tsdb_head_series` jumped from 800k to 12M.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A new label carries an unbounded value: `userId`, a raw URL path with IDs (`/orders/8812`), or an exception message. Every distinct value creates a new time series.
- **Example:**

  ```promql
  topk(10, count by (__name__)({__name__=~".+"}))
  # then, for the top metric:
  count(count by (uri) (http_server_requests_seconds_count))
  ```

- **Resolution:** Drop or relabel the offending label at scrape (`metric_relabel_configs` with `labeldrop`), roll back or fix the instrumentation to use the route template (`/orders/{id}`), then restart Prometheus with the bad series gone.
- **Prevention:** Review rule: labels must have a bounded value set; IDs belong in logs and traces, not metrics. Add `sample_limit` per scrape job and an alert on head-series growth.

</details>

### S4. Traces stop at the Kafka producer, so nobody can tell why some orders take 10 minutes end to end {#trace-breaks-at-kafka-hop}
- **Symptoms:** In the tracing UI the `POST /orders` trace ends at `kafka.send`; the consumer side shows up as hundreds of unrelated root traces with no link to the request.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Trace context isn't propagated in message headers: either the producer isn't instrumented, a custom serializer/wrapper drops headers, or the consumer processes in a thread pool where the context is lost.
- **Example:**

  ```text
  producer record headers: traceparent: 00-4bf92f35...-00f067aa0ba902b7-01
  consumer: extract context from headers -> new span with a link (or parent) to it
  ```

- **Resolution:** Use the OpenTelemetry Kafka instrumentation (or Spring Kafka observation) on both sides so `traceparent` travels in headers, propagate context into executor threads, and record queue time (consume time − produce time) as a span attribute/metric.
- **Prevention:** A contract test that asserts `traceparent` is present on produced messages, and a dashboard of end-to-end latency split into 'in queue' vs 'processing'.

</details>

### S5. The logging bill triples in a month and log search becomes too slow to use during incidents {#log-bill-explodes-debug-left-on}
- **Symptoms:** Ingestion went from 200 GB/day to 1.5 TB/day; most volume is `DEBUG` lines from one service and full request/response bodies.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Group ingestion by service and level in the log backend. Typical causes: a `DEBUG` level enabled for an incident and never reverted, logging payloads in a loop, or a retry loop logging a stack trace per attempt.
- **Resolution:** Revert the level (Spring Boot `/actuator/loggers` lets you change it at runtime without redeploy, and back), stop logging bodies (also a PII risk), log one line per failure instead of per retry, and set retention per index (e.g. 7 days for debug, 30 for audit).
- **Prevention:** Default level `INFO` enforced in config review, temporary debug levels with an expiry, per-service ingestion quotas/alerts, and sampling for high-volume success logs.

</details>

### S6. The p99 is fine at 50% load but spikes to 8 s at 80% CPU {#p99-fine-50-load-but}
- **Symptoms:** Median latency is stable, the tail explodes as load rises, and errors appear in bursts.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Queueing: near saturation, wait time grows non-linearly. Check pool wait metrics, GC pauses, thread dumps and retries amplifying load.
- **Resolution:** Add capacity or reduce work per request, bound queues and timeouts, add load shedding and capped retries with jitter, and set autoscaling to trigger at ~60% rather than 90%.
- **Prevention:** Load-test to the knee of the curve before launch and alert on saturation (queue depth, pool wait), not only on CPU.

</details>

### S7. The load test passed at 3× expected traffic, yet production falls over on launch day at 1× {#load-test-green-prod-falls-over}
- **Symptoms:** The k6 report showed p95 at 120 ms for 3000 req/s. In production, at 1000 req/s, p95 is 4 s and the database CPU is at 100%.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Compare the test to reality: 50 test users hitting the same 10 products (all cache hits), a small staging dataset where every index fits in memory, no think time, a closed model that slows down when the system slows down (coordinated omission), and no background jobs running.
- **Example:**

  ```javascript
  // open model: arrivals don't wait for slow responses
  export const options = { scenarios: { launch: {
    executor: 'constant-arrival-rate', rate: 1000, timeUnit: '1s',
    duration: '15m', preAllocatedVUs: 500 } } };
  ```

- **Resolution:** Scale out / add the missing index to survive, then rebuild the test: production-sized anonymized data, realistic key distribution (long tail, not 10 hot items), an open arrival-rate model, and the same cron jobs running during the test.
- **Prevention:** Treat the load test as a product: review its realism like code, compare its traffic mix against production access logs each quarter, and run it in CI against a prod-like environment before big launches.

</details>

### S8. Throughput plateaus at ~400 req/s no matter how many pods you add, and CPU stays at 30% {#throughput-plateaus-cpu-idle}
- **Symptoms:** Doubling pods from 4 to 8 doesn't move throughput; latency grows linearly with load; neither app nor DB CPU is saturated.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A shared bounded resource is the bottleneck, so it's queueing, not compute. Look for waiting, not working: HikariCP `hikaricp_connections_pending`, a DB `max_connections` divided across pods, a downstream API rate limit, a single-partition queue, or a lock (`pg_stat_activity` with `wait_event_type = 'Lock'`).
- **Example:**

  ```text
  8 pods × pool 10 = 80 connections, but RDS max_connections = 100 and a hot row
  UPDATE stock SET qty = qty - 1 WHERE sku = 'BESTSELLER'  -> every request serializes on one row lock
  ```

- **Resolution:** Fix the contended resource: remove the hot-row update (reservation table, sharded counters, or async decrement), right-size pools from the DB core count, add a connection pooler (PgBouncer) if pods must scale further.
- **Prevention:** Load tests report saturation metrics (pool wait, lock waits, queue depth), not only latency; apply the USE method to every shared resource on the request path.

</details>

### S9. After a release, p50 is unchanged but p99 doubled, and the diff looks harmless {#p99-regression-after-release}
- **Symptoms:** Median latency identical, p99 from 180 ms to 400 ms; no error increase; CPU slightly higher.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Tail-only regressions usually mean something periodic or allocation-heavy: compare GC pause metrics (`jvm_gc_pause_seconds`) before/after, then profile with async-profiler in allocation mode. A common culprit: a new JSON mapping, logging or a `stream()` pipeline that allocates large temporary objects per request.
- **Example:**

  ```bash
  # allocation flame graph on one pod for 60 s
  ./asprof -e alloc -d 60 -f /tmp/alloc.html <pid>
  ```

- **Resolution:** Remove the allocation hotspot (reuse the `ObjectMapper`, avoid building strings for disabled log levels, stream instead of materializing large lists), or adjust heap/GC if the live set genuinely grew.
- **Prevention:** A performance gate in CI comparing p99 and allocation rate against the previous build on the same benchmark, with a tolerance; continuous profiling in production to diff releases.

</details>

### S10. Every weekday at 09:00 latency spikes for 10 minutes, then recovers once autoscaling catches up {#autoscaling-lags-morning-spike}
- **Symptoms:** HPA scales from 4 to 16 pods, but new pods take 90 s to be ready and the HPA reacts only after CPU has been high for a while; errors and timeouts during the ramp.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Plot the timeline: traffic ramps in 2 minutes; HPA sync + metrics delay ≈ 1 min; node provisioning (cluster autoscaler) 2–4 min; JVM startup + warm-up 90 s. The sum is longer than the spike.
- **Resolution:** Pre-scale on a schedule before the known peak (KEDA cron scaler or a scheduled `minReplicas` change), keep headroom (target CPU 50–60%), cut startup time (CDS/AppCDS, lazy init, smaller image) and use a readiness probe that waits for warm-up.
- **Prevention:** Load-test the ramp itself, not only the steady state; track 'time from scale decision to ready pod' as a metric; review capacity before known events (campaigns, payroll day).

</details>

## 🎤 Oral quiz

Answer each question **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Then re-read the linked question and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall.

1. Q1. What is the difference between monitoring and observability?
2. Q3. What are the RED and USE methods, and which metrics do you alert on?
3. Q4. What do p50, p95 and p99 latency tell you, and why is the average misleading?
4. Q7. How do you correlate logs, metrics and traces across services?
5. Q9. What is metric cardinality, and how does it blow up a monitoring bill?
6. Q11. What is coordinated omission, and why do some load tests report latencies that are too good?
7. Q12. How do you find the bottleneck when throughput stops growing?
8. Q14. How can SLOs and error budgets drive release decisions, and what do you do when the budget is exhausted?
9. S1. Customers report errors, but all dashboards are green
10. S6. The p99 is fine at 50% load but spikes to 8 s at 80% CPU

## 📌 Cheat-sheet

- **Monitoring vs observability** — known failures vs new questions. *Emit rich context, not only counters.*
- **RED / USE** — services: rate, errors, duration; resources: utilization, saturation, errors. *Alert on symptoms.*
- **Correlation** — `traceparent` on every hop and `traceId` in every log line. *Exemplars link metrics to traces.*
- **Cardinality** — bounded labels only. *Never `userId` or full URLs in metrics.*
- **Sampling and SLOs** — tail-based keeps errors/slow; burn-rate alerts (fast + slow window). *Fewer pages, fewer misses.*
- **Test types** — load = expected, stress = beyond, spike = sudden, soak = long. *Each finds a different failure.*
- **Realism** — journeys, think time, varied data, thresholds. *Open model for public APIs.*
- **Percentiles** — report p95/p99/max, never the mean alone. *Beware coordinated omission.*
- **Bottleneck** — USE method per resource; concurrency = throughput × latency. *Size pools from the arithmetic.*
- **CI** — small fixed smoke load per merge vs baseline, long runs nightly. *Isolate noisy runners.*
- **Observability** — metrics (is it healthy, roughly where) → traces (which hop) → logs (exact detail). *Complementary, not substitutes.*
- **SLO / error budget** — SLO = reliability target; SLIs (the measurements) come from the user's point of view; budget = 1 − SLO. *Predefine what happens when it is exhausted (e.g. freeze releases).*
- **Burn rate alerting** — alert on how fast the budget is being consumed, over multiple time windows. *Catches both fast and slow burns.* *(advanced)*
- **Alert fatigue** — page on user-visible symptoms or SLO burn, not on causes. *Add `for:` (wait before firing), grouping and inhibition; every page needs an owner and a runbook.*
