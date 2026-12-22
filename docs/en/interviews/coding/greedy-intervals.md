# Greedy & intervals

**In plain words:** **greedy** means take what looks best now and never change your mind. An **interval** is a range such as 10:00–11:00.

**Real life:** giving change with the biggest coins first; filling a doctor's calendar with as many visits as possible.

**Use it when** you hear: "maximum number of…", "minimum number of rooms", "overlap", "bookings".

## Is greedy correct?

Greedy is fast but often wrong. Before coding it: **(1)** try to break it with a tiny example (coins `{1,3,4}`, amount 6: greedy gives 3 coins, the best is 2); **(2)** explain why swapping your choice for another could never help. If you cannot, use [dynamic programming](dynamic-programming.md).

### Greedy {#greedy}

**Recognise it when** a local choice can be proven never to hurt ("take the interval that ends first", "go as far as
you can"). If you can't argue why, it is probably DP.

**Worked example: jump game.** Can you reach the last index (each value = max jump length)?

```java
boolean canJump(int[] nums) {
    int reach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > reach) return false;            // stuck before i
        reach = Math.max(reach, i + nums[i]);
    }
    return true;
}
// [2,3,1,1,4] -> true, [3,2,1,0,4] -> false. O(n)
```

**Worked example: maximum non-overlapping intervals** (interval scheduling). Sort by **end**, take every interval that
starts after the last taken one ends.

```java
int maxNonOverlapping(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(iv -> iv[1]));
    int count = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals)
        if (iv[0] >= lastEnd) { count++; lastEnd = iv[1]; }
    return count;
}
// Ending first leaves the most room for the rest: exchange argument
```

**Pitfalls:** sorting by start instead of end for interval scheduling; coin change is **not** greedy for arbitrary
coins (`[1,3,4]`, 6 → greedy gives 4+1+1, optimal is 3+3).

**More to practise:** best time to buy and sell stock, gas station, partition labels, assign cookies, minimum arrows to burst
balloons.

## Intervals

### Intervals {#intervals}

**Recognise it when** you see ranges `[start, end]`: meetings, bookings, time slots. **Sort by start** first, almost
always.

**Worked example: minimum number of meeting rooms.** Sort by start; a min-heap holds the end times of rooms in use.

```java
int minRooms(int[][] meetings) {
    Arrays.sort(meetings, Comparator.comparingInt(m -> m[0]));
    PriorityQueue<Integer> ends = new PriorityQueue<>();
    for (int[] m : meetings) {
        if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();   // reuse the room that frees up first
        ends.offer(m[1]);
    }
    return ends.size();
}
// [[0,30],[5,10],[15,20]] -> 2
```

**Overlap test** for two half-open intervals `[a1, a2)` and `[b1, b2)`: `a1 < b2 && b1 < a2`.

**Pitfalls:** clarify **closed vs half-open** (does `[1,2]` touch `[2,3]`?); comparator `a[0] - b[0]` overflows (use
`Integer.compare` / `comparingInt`); mutating the input array when the caller still needs it.

**More to practise:** insert interval, non-overlapping intervals (greedy), interval list intersections, employee free time,
find free slots in a calendar ([Live Coding Q66](real-world-problems.md#given-practitioner-working-hours-existing)).

#### Q42. 🔴 Merge overlapping intervals, and how would the solution change for a stream of intervals? {#merge-overlapping-intervals-solution-change}
**Answer:** For a list, **sort by start** (O(n log n)), then scan: if the next interval starts before or at the current
end, extend the end; otherwise close the current interval and start a new one. For a **stream** (intervals arriving
one by one, such as calendar bookings), keep the merged intervals in a `TreeMap<start, end>` and on each insert look
at `floorEntry` and the following entries to merge in O(log n + merged). This is a good example of the follow-up
interviewers like: "now the data doesn't fit in one call".

**Example:**

```java
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(i -> i[0]));
    List<int[]> out = new ArrayList<>();
    for (int[] cur : intervals) {
        if (!out.isEmpty() && cur[0] <= out.getLast()[1])
            out.getLast()[1] = Math.max(out.getLast()[1], cur[1]);
        else out.add(cur);
    }
    return out.toArray(int[][]::new);
}
```

#### Q43. 🟡 Detect overlapping bookings. {#detect-overlapping-bookings}
**Answer:** Two time ranges overlap exactly when `a.start < b.end && b.start < a.end`. Treat ranges as **half-open**
`[start, end)` so back-to-back appointments (10:00–10:30 and 10:30–11:00) do *not* conflict; this one decision causes most
off-by-one bugs, so say it out loud. For one new booking against an existing list, check the condition against each
existing booking, O(n), or O(log n) if the bookings are kept in a `TreeMap<Instant, Booking>` keyed by start: look at
`floorEntry(start)` (previous booking must end by `start`) and `ceilingEntry(start)` (next must start at or after `end`). To
find *all* conflicts in a batch, **sort by start and sweep**: keep the latest end seen so far and report a conflict whenever the
next start is before it. O(n log n) time, O(1) extra space. Use `Instant` or `ZonedDateTime`, never `LocalDateTime` across
time zones or DST changes, and validate `start < end`. In production the check must be enforced by the database
(exclusion constraint, see [Persistence Q44](../persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)), because an in-memory check races with other
requests.

**Example:**

```java
record Booking(String id, Instant start, Instant end) {
    boolean overlaps(Booking o) { return start.isBefore(o.end) && o.start.isBefore(end); }
}

static List<Booking[]> conflicts(List<Booking> bookings) {
    List<Booking> sorted = bookings.stream().sorted(Comparator.comparing(Booking::start)).toList();
    List<Booking[]> result = new ArrayList<>();
    Booking latest = null;                                   // booking with the furthest end so far
    for (Booking b : sorted) {
        if (latest != null && b.start().isBefore(latest.end())) result.add(new Booking[]{latest, b});
        if (latest == null || b.end().isAfter(latest.end())) latest = b;
    }
    return result;                                           // each booking is compared with the one reaching furthest
}
// A 10:00-11:00, B 10:30-10:45, C 10:50-11:30: reports (A,B) and (A,C); B inside A is not missed.
```

**Why it's a trap:** using `<=` instead of `<` flags back-to-back slots, a nested containment case (one booking inside a
long one) is missed by comparing only neighbours, and comparing `LocalDateTime`s ignores time zones. Test the three shapes:
partial overlap, containment and touching ends.

## More greedy questions

#### Q44. 🟢 Validate an expression with `{`, `}` and `*` (wildcard) being balanced. {#balanced-braces-with-wildcard-star}
**Answer:** A stack alone fails because `*` can be `{`, `}` or empty. Track the **range of possible open counts**: `lo` (minimum opens if every `*` closes) and `hi` (maximum if every `*` opens). For `{` both +1; for `}` both −1; for `*` `lo−1`, `hi+1`; clamp `lo` at 0; if `hi < 0` there are more closes than can ever be matched, so fail. It is valid iff `lo == 0` at the end. O(n), O(1) space.

```java
static boolean valid(String s) {
    int lo = 0, hi = 0;
    for (char c : s.toCharArray()) {
        if (c == '{')      { lo++; hi++; }
        else if (c == '}') { lo--; hi--; }
        else               { lo--; hi++; }          // '*'
        if (hi < 0) return false;
        lo = Math.max(lo, 0);
    }
    return lo == 0;
}
```
This is LeetCode 678 ("Valid Parenthesis String") with braces instead of parentheses.

#### Q45. 🟡 Solve the task scheduler problem and Minimum Platforms (greedy). {#task-scheduler-minimum-platforms-greedy}
**Answer:** **Minimum Platforms**: sort arrival and departure times separately and sweep with two pointers; each arrival before the earliest unfinished departure needs a new platform, otherwise one frees up. Max simultaneous trains = answer. O(n log n).

```java
static int minPlatforms(int[] arr, int[] dep) {
    Arrays.sort(arr); Arrays.sort(dep);
    int need = 0, best = 0, i = 0, j = 0;
    while (i < arr.length) {
        if (arr[i] <= dep[j]) { need++; i++; best = Math.max(best, need); }
        else { need--; j++; }
    }
    return best;
}
```
**Task scheduler** (CPU tasks with a cooling interval `n` between identical tasks, minimise total time): the most frequent task dictates the frame. With `maxFreq` and `countOfMax` tasks sharing it, `answer = max(tasks.length, (maxFreq-1)*(n+1) + countOfMax)`. The idle slots are filled by other tasks. For "priority scheduling" with different priorities, use a `PriorityQueue` ordered by priority (then arrival time) and poll the next task to run.

## 🏋️ Exercises

**Exercise 1.** Best profit from one buy followed by one sell.

<details markdown="1">
<summary>Show solution</summary>

```java
static int profit(int[] prices) {
    int cheapest = Integer.MAX_VALUE, best = 0;
    for (int p : prices) {
        cheapest = Math.min(cheapest, p);
        best = Math.max(best, p - cheapest);
    }
    return best;
}
```

</details>

**Exercise 2.** Minimum arrows to burst all balloons, each given as `[start, end]`.

<details markdown="1">
<summary>Show solution</summary>

```java
static int arrows(int[][] b) {
    Arrays.sort(b, Comparator.comparingInt(x -> x[1]));
    int count = 0; long at = Long.MIN_VALUE;
    for (int[] x : b)
        if (x[0] > at) { count++; at = x[1]; }
    return count;
}
```

</details>
