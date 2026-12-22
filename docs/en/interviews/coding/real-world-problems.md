# Real-world problems

**In plain words:** these look like your daily job: calendars, slots, large files. They reuse intervals, hashing and heaps.

**Before coding,** ask about time zones, what happens when two ranges touch, and how big the data is.

#### Q66. 🔴 Given a practitioner's working hours and their existing appointments, find the available slots. {#given-practitioner-working-hours-existing}
**Answer:** This is "interval subtraction": start from the free intervals, remove the busy ones, then cut what is left into
bookable slots. Algorithm: (1) validate and **normalise** the busy list: drop cancelled ones, sort by start, and **merge
overlapping or touching intervals** (see [Coding Q42](greedy-intervals.md#merge-overlapping-intervals-solution-change)) so the sweep is simple; (2) keep a cursor at the start of
the working day; for each busy interval clamped to the working window, if `busy.start > cursor` then `[cursor, busy.start)` is a free
gap; move the cursor to `max(cursor, busy.end)`; after the loop add the trailing gap `[cursor, dayEnd)`; (3) for each gap,
emit slots of the requested length (e.g. 20 min) every `step` minutes, as long as `slotEnd <= gap.end`, optionally respecting
buffers and a minimum notice. Time O(n log n) for the sort plus O(n + s) for the sweep (s = slots produced). Decisions to
state: half-open intervals so back-to-back appointments are fine, **time zones and DST** (compute in the practitioner's
zone: a spring-forward day has a missing hour, a fall-back day has a repeated one, so use `ZonedDateTime`), lunch breaks as
extra busy intervals, and behaviour when appointments fall partly outside working hours. Also say how this scales: precompute
per day and cache briefly, but re-validate at booking time (see [Persistence Q44](../persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)).

**Example:**

```java
record Interval(Instant start, Instant end) {}

static List<Interval> freeSlots(Interval workDay, List<Interval> busy, Duration slot, Duration step) {
    List<Interval> merged = merge(busy.stream()
        .filter(b -> b.end().isAfter(workDay.start()) && b.start().isBefore(workDay.end()))
        .sorted(Comparator.comparing(Interval::start)).toList());

    List<Interval> gaps = new ArrayList<>();
    Instant cursor = workDay.start();
    for (Interval b : merged) {
        if (b.start().isAfter(cursor)) gaps.add(new Interval(cursor, min(b.start(), workDay.end())));
        cursor = max(cursor, b.end());
    }
    if (cursor.isBefore(workDay.end())) gaps.add(new Interval(cursor, workDay.end()));

    List<Interval> slots = new ArrayList<>();
    for (Interval g : gaps)
        for (Instant s = g.start(); !s.plus(slot).isAfter(g.end()); s = s.plus(step))
            slots.add(new Interval(s, s.plus(slot)));
    return slots;
}

static Instant min(Instant a, Instant b) { return a.isBefore(b) ? a : b; }
static Instant max(Instant a, Instant b) { return a.isAfter(b) ? a : b; }

static List<Interval> merge(List<Interval> sortedByStart) {
    List<Interval> out = new ArrayList<>();
    for (Interval i : sortedByStart) {
        if (!out.isEmpty() && !i.start().isAfter(out.getLast().end()))
            out.set(out.size() - 1, new Interval(out.getLast().start(), max(out.getLast().end(), i.end())));
        else out.add(i);
    }
    return out;
}
// Work 09:00-12:00, busy 09:00-10:00 and 10:00-10:30 (merged to 09:00-10:30), 20-min slots every 20 min:
// -> 10:30-10:50, 10:50-11:10, 11:10-11:30, 11:30-11:50
```

**Why it's a trap:** forgetting to merge busy intervals (the sweep then moves the cursor backwards), ignoring time zones,
off-by-one at the day boundaries, and returning slots that overlap the next appointment because the end check was `<` instead
of `<=`. Test: no appointments, fully booked, appointment starting before the day or ending after it, back-to-back appointments.

#### Q67. 🔴 Compute a practitioner's availabilities for the next 7 days from recurring weekly openings and booked appointments. {#compute-practitioner-availabilities-next-7}
**Answer:** This is the classic booking-platform kata, often given as a take-home or pair-programming exercise. The input is a list of events: **openings** (one-off, or recurring every week from their start date) and **appointments**. The output is, for each of the 7 days from a start date, the list of free 30-minute slots. Algorithm per day: (1) keep the openings that **occur on that day**: a one-off opening on that date, or a weekly opening with the same weekday whose first occurrence is not after the day; (2) expand each opening into slots `[t, t + 30 min)` while `t + 30 min <= end`; (3) remove every slot that **overlaps** an appointment that day (`slot.start < appt.end && slot.end > appt.start`, half-open intervals); (4) deduplicate and sort. Complexity O(D × (O + S × A)) for D days, O openings, S slots, A appointments. That is fine for one calendar. Mention the faster version (sort appointments and sweep, see [Coding Q66](#given-practitioner-working-hours-existing)) only if asked. In pair programming, start with the test cases, write the simplest version, then refactor: they watch your method more than the final code.

**Example:**

```java
enum Kind { OPENING, APPOINTMENT }
record Event(Kind kind, LocalDateTime start, LocalDateTime end, boolean weeklyRecurring) {}
record DayAvailability(LocalDate date, List<LocalTime> slots) {}

static boolean occursOn(Event e, LocalDate day) {
    return e.start().toLocalDate().equals(day) ||
        (e.weeklyRecurring() && e.start().getDayOfWeek() == day.getDayOfWeek() && !e.start().toLocalDate().isAfter(day));
}

static List<DayAvailability> availabilities(LocalDate from, List<Event> events, int days, Duration slot) {
    List<DayAvailability> result = new ArrayList<>();
    for (int offset = 0; offset < days; offset++) {
        LocalDate day = from.plusDays(offset);
        List<Event> booked = events.stream()
            .filter(e -> e.kind() == Kind.APPOINTMENT && e.start().toLocalDate().equals(day)).toList();
        TreeSet<LocalDateTime> free = new TreeSet<>();                       // dedup + sort
        for (Event o : events) {
            if (o.kind() != Kind.OPENING || !occursOn(o, day)) continue;
            LocalDateTime end = day.atTime(o.end().toLocalTime());
            for (LocalDateTime s = day.atTime(o.start().toLocalTime()); !s.plus(slot).isAfter(end); s = s.plus(slot)) {
                LocalDateTime start = s, stop = s.plus(slot);               // LocalDateTime: no wrap at midnight
                if (booked.stream().noneMatch(b -> start.isBefore(b.end()) && stop.isAfter(b.start()))) free.add(start);
            }
        }
        result.add(new DayAvailability(day, free.stream().map(LocalDateTime::toLocalTime).toList()));
    }
    return result;
}

// Weekly opening every Monday 09:00-11:00 since 2026-10-05; appointment Monday 2026-10-19 09:30-10:00.
List<Event> events = List.of(
    new Event(Kind.OPENING, LocalDateTime.parse("2026-10-05T09:00"), LocalDateTime.parse("2026-10-05T11:00"), true),
    new Event(Kind.APPOINTMENT, LocalDateTime.parse("2026-10-19T09:30"), LocalDateTime.parse("2026-10-19T10:00"), false));
assert availabilities(LocalDate.parse("2026-10-19"), events, 7, Duration.ofMinutes(30)).getFirst().slots()
    .equals(List.of(LocalTime.of(9, 0), LocalTime.of(10, 0), LocalTime.of(10, 30)));
```

**Why it's a trap:** the usual bugs are applying a recurring opening to dates **before** it started, `<` instead of `<=` so the last slot of the day disappears, ignoring appointments that only partially overlap a slot, and using `LocalTime` arithmetic, which wraps at midnight and makes the loop never end. Say which tests you would write: empty week, opening with no appointment, appointment covering several slots, appointment at the exact end of an opening, recurring opening that starts mid-week, and a DST change (in production, compute in the practitioner's `ZoneId`).

#### Q68. 🔴 Process a very large stream of events (more than fits in memory) and compute statistics or the top K. {#process-very-large-stream-events}
**Answer:** The constraint is memory, so the answer is **never load it all**: read incrementally and keep only aggregates.
State the questions first: what is computed (counts per key, distinct count, top K, percentiles, deduplication)? Is order
guaranteed? Is it a one-off file or an unbounded live stream? Techniques: (1) **streaming read**: `Files.lines(path)` or a
`BufferedReader` (lazy, close it with try-with-resources), a Kafka consumer, or a JDBC `ResultSet` with a fetch size / server-side cursor,
never `readAllLines()`; (2) **running aggregates** in O(1) memory per item: count, sum, min, max, mean/variance
(Welford); (3) **bounded structures**: top K with a min-heap of size K (O(n log K) time, O(K) memory, see
[Coding Q35](trees-heaps.md#heap-right-tool-solve-top)); (4) **cardinality-bound maps**: counting per user is fine if the number of users fits in memory; if
not, **partition by hash** (external grouping into N files, process each) or use approximate sketches (HyperLogLog for distinct
counts, Count-Min Sketch for heavy hitters, t-digest for percentiles) trading accuracy for fixed memory; (5) **dedup with an
unbounded key space** needs a Bloom filter (false positives, no false negatives) or a time window; (6) **parallelise by
partition**, not by sharing one map (per-partition aggregates merged at the end); (7) **backpressure** for live streams
(bounded queues) and **checkpointing** so a crash does not restart from zero; (8) **external sort/merge** when you truly
need a global order. Say the complexity in terms of n (events) and k (distinct keys). Test with a generated large file and a
small `-Xmx` to prove memory stays flat.

**Example:**

```java
// Top 3 customers by number of events from a huge CSV: O(n) time, O(distinct customers + K) memory.
static List<Map.Entry<String, Long>> topK(Path file, int k) throws IOException {
    Map<String, Long> counts = new HashMap<>();
    try (Stream<String> lines = Files.lines(file)) {                 // lazy: one line in memory at a time
        lines.skip(1)
             .map(l -> l.split(",", -1)[0])                          // customer id
             .forEach(id -> counts.merge(id, 1L, Long::sum));
    }
    PriorityQueue<Map.Entry<String, Long>> heap = new PriorityQueue<>(Map.Entry.comparingByValue());
    for (var e : counts.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();                            // evict the smallest
    }
    List<Map.Entry<String, Long>> result = new ArrayList<>(heap);
    result.sort(Map.Entry.<String, Long>comparingByValue().reversed());
    return result;
}
```

**Why it's a trap:** `Files.readAllLines`, collecting to a list "just to sort it", or `parallel()` over a shared `HashMap`
all fail at scale (OOM or wrong counts). Also, a stream from `Files.lines` must be closed, or the file handle leaks.

## 🎯 Real-world scenarios

### S3. Your solution works, then the interviewer says: "Now the input is a 200 GB log file" {#input-no-longer-fits-memory}
- **Symptoms:** Your `HashMap<String, Integer>` word/IP counter passes the examples; the follow-up makes it impossible to load the file or hold every key in memory.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The interviewer is testing whether you can change the model, not the code: streaming vs loading, bounded memory, and approximate vs exact answers. Ask what the output must be (exact top-10? approximate is fine?) and what hardware is available.
- **Example:**

  ```java
  // stream line by line, never load the file
  try (var lines = Files.lines(path)) {
      lines.map(l -> l.split(" ")[0]).forEach(ip -> counts.merge(ip, 1, Integer::sum));
  }
  // too many distinct keys? hash-partition into N files by ip.hashCode() % N,
  // count each partition in memory, keep a size-k min-heap across partitions
  ```

- **Resolution:** Walk the ladder out loud: stream the input (`Files.lines`); if distinct keys still don't fit, partition by hash to disk and process each partition; for top-k keep a bounded min-heap; if approximate is acceptable, mention Count-Min Sketch / HyperLogLog; at larger scale, it's a MapReduce/Spark job.
- **Prevention:** For every exercise, prepare the three standard follow-ups: bigger input (streaming/partitioning), concurrent access (thread safety), and distributed (sharding, merge step).

</details>

## 🏋️ Exercises

**Exercise 1.** Given meetings `[start, end]`, can one person attend all of them?

<details markdown="1">
<summary>Show solution</summary>

```java
static boolean canAttend(int[][] m) {
    Arrays.sort(m, Comparator.comparingInt(x -> x[0]));
    for (int i = 1; i < m.length; i++)
        if (m[i][0] < m[i - 1][1]) return false;
    return true;
}
```

</details>

**Exercise 2.** Count how many times each HTTP status appears in log lines shaped `GET /a 200`.

<details markdown="1">
<summary>Show solution</summary>

```java
static Map<String, Long> statuses(Stream<String> lines) {
    return lines.map(l -> l.substring(l.lastIndexOf(' ') + 1))
                .collect(Collectors.groupingBy(s -> s, Collectors.counting()));
}
```

</details>
