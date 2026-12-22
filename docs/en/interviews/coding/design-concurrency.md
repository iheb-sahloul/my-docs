# Design & concurrency

**In plain words:** here you build a small class that keeps data, or make several **threads** (workers) work safely together.

**Real life:** two cashiers writing in the same ledger can overwrite each other's line. A lock is the single pen they must share.

**Use it when** you hear: "implement a cache / limiter", "thread-safe", "in parallel", "at most N at a time".

## Design a structure

#### Q52. 🟡 Implement an LRU cache with O(1) `get` and `put`. {#implement-lru-cache-o-1}
**Answer:** You need O(1) lookup (a hash map) and O(1) "move to most recent" and "evict the oldest" (a doubly linked
list). In Java, `LinkedHashMap` with `accessOrder = true` and an overridden `removeEldestEntry` provides exactly that
in a few lines. Interviewers often then ask you to build it by hand (map from key to node, plus a doubly linked list
with sentinel head and tail), so be ready for both. Thread safety and bounded-memory trade-offs are discussed in
[Java Q48](../java-core-jvm.md#design-thread-safe-bounded-lru).

**Example:**

```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }   // access order
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) { return size() > capacity; }
}
```

**Why it's a trap:** using a plain `LinkedList` plus `remove(Object)` to move a key looks right but is O(n) per access.

#### Q53. 🟡 Implement an LFU cache. {#lfu-cache-implementation}
**Answer:** LFU evicts the **least frequently used** key (ties broken by least recently used). O(1) design: `Map<K, Node>` for values, `Map<K, Integer>` for frequency, and `Map<Integer, LinkedHashSet<K>>` mapping each frequency to keys in recency order, plus a `minFreq` pointer.

```java
class LFUCache {
    private final int cap; private int minFreq;
    private final Map<Integer, Integer> val = new HashMap<>(), freq = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Integer>> buckets = new HashMap<>();
    LFUCache(int cap) { this.cap = cap; }

    int get(int k) {
        if (!val.containsKey(k)) return -1;
        touch(k);
        return val.get(k);
    }
    void put(int k, int v) {
        if (cap == 0) return;
        if (val.containsKey(k)) { val.put(k, v); touch(k); return; }
        if (val.size() == cap) {                          // evict LFU, oldest among ties
            int old = buckets.get(minFreq).iterator().next();
            buckets.get(minFreq).remove(old); val.remove(old); freq.remove(old);
        }
        val.put(k, v); freq.put(k, 1); minFreq = 1;
        buckets.computeIfAbsent(1, f -> new LinkedHashSet<>()).add(k);
    }
    private void touch(int k) {
        int f = freq.get(k);
        buckets.get(f).remove(k);
        if (buckets.get(f).isEmpty() && f == minFreq) minFreq++;
        freq.put(k, f + 1);
        buckets.computeIfAbsent(f + 1, x -> new LinkedHashSet<>()).add(k);
    }
}
```
Not thread-safe; make methods `synchronized` or use Caffeine (W-TinyLFU) in production.

#### Q54. 🔴 Design and code a rate limiter class for a single service instance. {#design-code-rate-limiter-class}
**Answer:** Clarify first: per user or global, limit and window, behaviour when limited, and whether it needs to be
thread-safe. A **token bucket** is the usual answer: each key has a bucket with capacity C refilled at R tokens per
second; a request takes a token or is rejected. Store per-key state in a `ConcurrentHashMap` and update it atomically
(`compute`, or synchronize on the bucket). Use a `Clock` or nanoTime supplier so tests can control time. Then discuss
the limits: memory for many keys (evict idle buckets), and distributed limiting, which needs Redis (see
[System Design Q78](../system-design.md#compare-rate-limiting-algorithms-one)).

**Example:**

```java
class TokenBucketLimiter {
    private record Bucket(double tokens, long lastNanos) {}
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();
    private final double capacity, refillPerNano;
    private final LongSupplier nanoTime;

    TokenBucketLimiter(double capacity, double refillPerSecond, LongSupplier nanoTime) {
        this.capacity = capacity; this.refillPerNano = refillPerSecond / 1e9; this.nanoTime = nanoTime;
    }

    boolean tryAcquire(String key) {
        boolean[] allowed = new boolean[1];
        buckets.compute(key, (k, b) -> {
            long now = nanoTime.getAsLong();
            double tokens = b == null ? capacity : Math.min(capacity, b.tokens() + (now - b.lastNanos()) * refillPerNano);
            allowed[0] = tokens >= 1;
            return new Bucket(allowed[0] ? tokens - 1 : tokens, now);
        });
        return allowed[0];
    }
}
```

#### Q55. 🟡 Implement API rate limiting in Java: at most 5 requests per user per minute. {#rate-limiting-five-requests-per-user-per-minute-java}
**Answer:** A **sliding-window log** per user is exact and simple: keep a deque of request timestamps, drop those older than 60 s, allow if fewer than 5 remain.

```java
class RateLimiter {
    private final int max; private final long windowMs;
    private final ConcurrentHashMap<String, Deque<Long>> hits = new ConcurrentHashMap<>();
    RateLimiter(int max, long windowMs) { this.max = max; this.windowMs = windowMs; }

    boolean allow(String user) {
        long now = System.currentTimeMillis();
        Deque<Long> q = hits.computeIfAbsent(user, k -> new ArrayDeque<>());
        synchronized (q) {                                // per-user lock, not global
            while (!q.isEmpty() && now - q.peekFirst() >= windowMs) q.pollFirst();
            if (q.size() >= max) return false;            // -> respond 429 + Retry-After
            q.addLast(now);
            return true;
        }
    }
}
```
Costs O(max) memory per user. Alternatives: **fixed window** counter (cheap but allows 2× bursts at the boundary), **token bucket** (smooth, allows bursts, O(1) state). In a multi-instance deployment the counters must be shared (Redis `INCR` + `EXPIRE`, or a Lua script) or enforced at the gateway. Evict idle users to avoid unbounded map growth.

## Threads

#### Q56. 🟡 Implement a thread-safe counter. {#implement-thread-safe-counter}
**Answer:** `count++` is three steps (read, add, write), so two threads can both read 5 and both write 6: a lost update. Options,
from simplest to most scalable: (1) **`synchronized`** methods or a `ReentrantLock`: correct, but threads queue on every call;
(2) **`AtomicLong`/`AtomicInteger`**: `incrementAndGet()` uses a hardware compare-and-swap, lock-free and the right default
for a counter that is also read for its value; under very high contention the CAS loop retries a lot; (3) **`LongAdder`**:
spreads updates across internal cells and sums them on `sum()`, much faster under heavy write contention (metrics, request
counts), but `sum()` is not an atomic snapshot and it does not offer compare-and-set, so it is wrong for "increment *only if*
below a limit". (4) Not sharing at all: per-thread counters merged at the end. `volatile long` alone is **not** enough: it
guarantees visibility but not atomicity of `++` (see [Java Q67](../java-core-jvm.md#real-synchronized-volatile)). For a bounded counter (a rate limit, "max 3
bookings"), use a CAS loop with `updateAndGet`/`compareAndSet` so the check and the increment are one atomic step. Test with
many threads and assert the exact total; a single-threaded test proves nothing.

**Example:**

```java
class Counter {
    private final AtomicLong value = new AtomicLong();
    long increment() { return value.incrementAndGet(); }
    long get()       { return value.get(); }
}

class BoundedCounter {                                    // check-and-increment must be one atomic step
    private final AtomicInteger value = new AtomicInteger();
    boolean tryIncrement(int max) {
        int cur;
        do { cur = value.get(); if (cur >= max) return false; }
        while (!value.compareAndSet(cur, cur + 1));
        return true;
    }
}

// Test: 100 threads x 10_000 increments must give exactly 1_000_000
ExecutorService pool = Executors.newFixedThreadPool(100);
Counter c = new Counter();
List<Future<?>> fs = IntStream.range(0, 100).mapToObj(i -> pool.submit(() -> { for (int j = 0; j < 10_000; j++) c.increment(); })).toList();
for (Future<?> f : fs) f.get();
assertEquals(1_000_000, c.get());
```

**Why it's a trap:** `volatile` and `ConcurrentHashMap<String, Integer>` with `map.put(k, map.get(k) + 1)` look thread-safe
and are not; use `merge(k, 1, Integer::sum)` or a `LongAdder` value. Also, an atomic counter protects one number, not an
invariant spanning two fields.

#### Q57. 🟡 Implement retry logic with a maximum number of attempts. {#implement-retry-logic-maximum-number}
**Answer:** A retry helper takes an operation, a maximum number of attempts, a delay policy and a predicate for which failures
are retryable. Decisions to state: (1) **only retry transient errors** (timeouts, `503`, connection reset, deadlock victim),
never validation errors or `4xx`, and **only idempotent operations**, or ones protected by an idempotency key, otherwise a
retry after a lost response duplicates a payment or a booking (see [REST API Q18](../rest-api.md#idempotency-rest-api-post-need)); (2) **bound
it**: a max attempts (e.g. 3) and an overall deadline; (3) **back off exponentially with jitter** (100 ms, 200 ms, 400 ms,
randomised) so many clients do not retry in lock-step and hammer a recovering service (*retry storm*); (4) **rethrow the last
failure with earlier ones attached** (`addSuppressed`) so nothing is lost; (5) **restore the interrupt flag** if the sleep is
interrupted and stop; (6) retries multiply across layers (3 retries at 3 layers = 27 calls), so retry at one layer and combine with
a circuit breaker. In Spring, `@Retryable`/Spring Retry (or Resilience4j `Retry`) do this declaratively, but writing it by
hand is the live-coding question. Test with a fake that fails N times: assert exactly `max` attempts, no retry on a
non-retryable exception, and that delays grow (inject the sleeper so tests don't actually wait).

**Example:**

```java
static <T> T retry(int maxAttempts, Duration baseDelay, Predicate<Exception> retryable,
                   Callable<T> op, LongConsumer sleeper) throws Exception {
    if (maxAttempts < 1) throw new IllegalArgumentException("maxAttempts must be >= 1");
    Exception last = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return op.call();
        } catch (Exception e) {
            if (!retryable.test(e)) throw e;                           // permanent failure: don't retry
            if (last != null) e.addSuppressed(last);
            last = e;
            if (attempt == maxAttempts) break;
            long exp = baseDelay.toMillis() << (attempt - 1);          // 100, 200, 400 ...
            long jitter = ThreadLocalRandom.current().nextLong(exp / 2 + 1);
            try { sleeper.accept(exp / 2 + jitter); }                  // "equal jitter"
            catch (RuntimeException ie) { Thread.currentThread().interrupt(); throw e; }
        }
    }
    throw last;
}
// usage: retry(3, Duration.ofMillis(100), e -> e instanceof IOException, () -> client.call(),
//              ms -> { try { Thread.sleep(ms); } catch (InterruptedException e) { throw new RuntimeException(e); } });
```

**Why it's a trap:** retrying non-idempotent calls, retrying forever, no jitter, and swallowing the original exception
are the four classic mistakes. Also remember a retry is not free: with a slow dependency it keeps threads and connections
busy longer, so pair it with timeouts and a circuit breaker (see [Spring Q98](../spring-architecture.md#circuit-breaker-pattern-service-need)).

#### Q58. 🟡 Print odd and even numbers alternately with two threads, and implement Producer-Consumer with `wait()`/`notify()`. {#alternate-odd-even-threads-producer-consumer-wait-notify}
**Answer:** Both rely on a **shared monitor**, a **condition checked in a `while` loop** (guards against spurious wakeups) and `notifyAll`. **Odd/even printing**:

```java
class OddEven {
    private int n = 1; private final int max = 10;
    synchronized void print(boolean odd) throws InterruptedException {
        while (n <= max) {
            if ((n % 2 == 1) != odd) wait();             // not my turn
            else { System.out.println(Thread.currentThread().getName() + " " + n++); notifyAll(); }
        }
        notifyAll();                                     // release the other thread at the end
    }
}
// new Thread(() -> o.print(true), "odd").start(); new Thread(() -> o.print(false), "even").start();
```
**Producer-Consumer** with a bounded buffer:

```java
class Buffer<T> {
    private final Queue<T> q = new ArrayDeque<>(); private final int cap;
    Buffer(int cap) { this.cap = cap; }
    synchronized void put(T t) throws InterruptedException {
        while (q.size() == cap) wait();                  // full: producer waits
        q.add(t); notifyAll();
    }
    synchronized T take() throws InterruptedException {
        while (q.isEmpty()) wait();                      // empty: consumer waits
        T t = q.poll(); notifyAll(); return t;
    }
}
```
In real code prefer `BlockingQueue` (`ArrayBlockingQueue`), which does exactly this; show you know `wait/notify` underneath. `wait` must be called while holding the monitor and releases it while waiting.

#### Q59. 🟡 How do you run two calls in parallel and combine the results? {#completablefuture-parallel-calls}
**Answer:** `CompletableFuture`: start both, then `thenCombine`. Always set a timeout and a fallback. Like ordering coffee and toast at once instead of one after the other.

```java
static String dashboard() {
    CompletableFuture<String> user   = CompletableFuture.supplyAsync(() -> "Ana");
    CompletableFuture<Integer> count = CompletableFuture.supplyAsync(() -> 3);
    return user.thenCombine(count, (u, c) -> u + " has " + c + " orders")
               .orTimeout(2, TimeUnit.SECONDS)
               .exceptionally(e -> "unavailable")
               .join();
}
```

**Common mistake:** calling `join()` on the first call before starting the second, which makes them sequential again.

#### Q60. 🟡 What is a deadlock and how do you avoid it? {#deadlock-lock-ordering}
**Answer:** Thread 1 holds A and waits for B; thread 2 holds B and waits for A. Both wait forever. The simple cure: **everyone takes the locks in the same order**. Others: hold one lock at a time, or `tryLock` with a timeout.

```java
static final class Account {
    final long id; long balance;
    Account(long id, long balance) { this.id = id; this.balance = balance; }
}

static void transfer(Account from, Account to, long amount) {
    Account first  = from.id < to.id ? from : to;     // everyone locks in the same order
    Account second = from.id < to.id ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.balance -= amount;
            to.balance += amount;
        }
    }
}
```

**Common mistake:** locking "from, then to", which deadlocks when two transfers go in opposite directions.

#### Q61. 🟡 How do you allow at most N tasks at the same time? {#semaphore-limit-concurrency}
**Answer:** A **semaphore** holds N permits, like a car park with N places. `acquire` takes one (waits if none), `release` gives it back, always in `finally`.

```java
static final class Downloader {
    private final Semaphore permits = new Semaphore(3);     // at most 3 at the same time

    void download(Runnable job) throws InterruptedException {
        permits.acquire();
        try { job.run(); }
        finally { permits.release(); }
    }
}
```

**Common mistake:** releasing outside `finally`, so one exception loses a permit for ever.

#### Q62. 🟡 How do you approach "predict the output" snippets on Collections, Strings and multithreading? {#predict-the-output-collections-strings-threads}
**Answer:** Trace the code on paper, step by step, and check the classic traps: **String**: `==` vs `equals` (literals are interned, `new String` isn't; `s1 + s2` at runtime creates a new object, compile-time constants are interned), immutability (`s.concat("x")` without assignment changes nothing), `intern()`. **Collections**: `Arrays.asList` is fixed-size (`add` throws), `List.of` is immutable (and rejects `null`), `remove(int)` vs `remove(Object)` on `List<Integer>`, `ConcurrentModificationException` when modifying during a for-each (use `Iterator.remove`/`removeIf`), `HashSet` of objects without `hashCode`/`equals`, mutable keys in a `HashMap`, `TreeSet` using the comparator for equality, autoboxing `Integer` cache (`127 == 127` true, `128 == 128` false). **Threads**: `run()` vs `start()` (run executes on the caller's thread), non-deterministic interleavings (without `join`, output order isn't defined: say so), missing `volatile`/synchronisation (visibility, lost updates on `count++`), `finally` + `return`, static init order. State the answer and the *rule* behind it, and call out when the output is non-deterministic.

## 🏋️ Exercises

**Exercise 1.** Design a structure with `insert`, `remove` and `getRandom`, all in O(1).

<details markdown="1">
<summary>Show solution</summary>

```java
static final class RandomSet {
    private final List<Integer> values = new ArrayList<>();
    private final Map<Integer, Integer> index = new HashMap<>();
    boolean insert(int x) {
        if (index.containsKey(x)) return false;
        index.put(x, values.size());
        values.add(x);
        return true;
    }
    boolean remove(int x) {
        Integer i = index.get(x);
        if (i == null) return false;
        int last = values.removeLast();
        if (i < values.size()) { values.set(i, last); index.put(last, i); }   // last fills the hole
        index.remove(x);
        return true;
    }
    int getRandom() { return values.get(ThreadLocalRandom.current().nextInt(values.size())); }
}
```

</details>

**Exercise 2.** Count the requests of the last 5 minutes (`hit(t)`, `count(t)`, time in seconds, increasing).

<details markdown="1">
<summary>Show solution</summary>

```java
static final class Hits {
    private final Deque<Integer> times = new ArrayDeque<>();
    void hit(int t) { times.addLast(t); }
    int count(int now) {
        while (!times.isEmpty() && times.peekFirst() <= now - 300) times.pollFirst();
        return times.size();
    }
}
```

</details>
