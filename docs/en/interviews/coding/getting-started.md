# Getting started

**In plain words:** an interview problem is a small puzzle. The interviewer watches *how* you solve it, so follow the same steps every time and say them out loud.

**Real life:** a good plumber asks what is broken, looks, explains the plan, fixes it, then opens the tap to check.

## The method

#### Q1. 🟢 How do you approach a live-coding exercise? {#approach-live-coding-exercise}
**Answer:** Follow a visible process, because the interviewer grades it as much as the result.

1. **Clarify** (2–3 min): restate the problem, ask about input size, empty or null input, duplicates, negative
   numbers, sorted or not, and the expected output for one example.
2. **Examples**: write two or three small cases, including an edge case.
3. **Brute force first**: say it out loud with its complexity, then improve it if needed.
4. **Plan** the better approach in a sentence or two before typing.
5. **Code** with clear names and small helper methods; talk while you type.
6. **Test** by walking through your examples by hand, then edge cases; fix bugs calmly.
7. **Analyse** time and space complexity and mention what you'd do with more time.

**Example:**

```text
"So the input is an unsorted array of up to 10^5 ints, possibly negative, and I return the indices
of two numbers summing to target, exactly one answer guaranteed? Brute force is O(n²) pairs; with a
HashMap of value → index I can do it in one pass, O(n) time and O(n) space. Let me code that."
```

## Big-O

**In plain words:** Big-O answers one question: *if the input gets 10 times bigger, how much slower is my code?* Looking for a name in a paper list, one line at a time, is O(n). Opening a phone book in the middle and halving is O(log n).

#### Q2. 🟢 How do you explain Big-O, and what are the complexities you must know by heart? {#big-o-complexities-know-heart}
**Answer:** Big-O describes how time or memory **grows with input size** in the worst case, ignoring constants. The
ones to know: O(1) hash lookup and array index; O(log n) binary search and balanced-tree operations (`TreeMap`); O(n)
one pass; O(n log n) comparison sort (`List.sort`, `Arrays.sort` on objects); O(n²) nested loops over the same input;
O(2ⁿ) all subsets. Translate to input size: for n = 10⁵, O(n²) is 10¹⁰ operations, too slow; O(n log n) is about
1.7 million, instant. Also state **space** complexity and amortized costs (`ArrayList.add` is amortized O(1)).

**Example:**

```text
n = 1,000,000
O(n)        1e6 ops    ✅ ~ms
O(n log n)  2e7 ops    ✅
O(n²)       1e12 ops   ⛔ hours
```

**Calculation rules:** statements in sequence, **add** then keep the dominant term (O(n) + O(n²) = O(n²)); nested loops, **multiply** (n × m); halving the problem at each step, O(log n); recursion, (number of calls) × (work per call), and space is the maximum stack **depth**. Examples: `HashMap.get` and `arr[i]` in O(1), `TreeMap.get` and binary search in O(log n), `ArrayList.contains` in O(n), `List.sort` in O(n log n), naive Fibonacci and subsets in O(2ⁿ).

Three solutions to the "duplicates" problem, three trade-offs (see Q8): two nested loops in O(n²) time and O(1) space; a `HashSet` in O(n) time and O(n) space (trading memory for time); sorting then comparing neighbours in O(n log n), but the array is modified. The right answer depends on available memory, whether you may modify the input, and the size of n.

**Why it's a trap:** hidden calls: `list.contains` in a loop = O(n²); `String +=` in a loop = O(n²) (copies), hence `StringBuilder`. Memoized Fibonacci is O(n) in time **and** space (array plus stack). `HashMap`'s O(1) assumes a good `hashCode`; with many collisions it is O(log n) (tree buckets).

## Java tools

#### Q3. 🟢 Which Java data structures do you reach for in coding exercises? {#java-data-structures-coding-exercises}
**Answer:** `HashMap`/`HashSet` for O(1) lookup, counting and deduplication; `ArrayList` for indexed lists;
`ArrayDeque` as both stack (`push`/`pop`) and queue (`offer`/`poll`); `PriorityQueue` as a min-heap (pass
`Comparator.reverseOrder()` for a max-heap); `TreeMap`/`TreeSet` for sorted order and floor/ceiling queries;
`int[]`/`boolean[]` for fixed-size counts and visited flags (faster than boxed collections); `StringBuilder` for
string building in loops. Know the handy methods: `getOrDefault`, `merge`, `computeIfAbsent`, `Arrays.fill`,
`Collections.swap`.

**Example:**

```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);

Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
```

| Need | Use | Notes |
|---|---|---|
| Lookup, count, dedup | `HashMap`, `HashSet` | `merge(k, 1, Integer::sum)`, `getOrDefault`, `computeIfAbsent` |
| Stack and queue | `ArrayDeque` | `push/pop/peek` (stack), `offer/poll/peek` (queue); no `null` |
| Min/max heap | `PriorityQueue` | `new PriorityQueue<>(Comparator.reverseOrder())` for max |
| Sorted keys, floor/ceiling | `TreeMap`, `TreeSet` | `floorKey`, `ceilingKey`, `headMap`, `pollFirst` |
| Insertion order / LRU | `LinkedHashMap` | `accessOrder = true` + `removeEldestEntry` |
| Counts over a small alphabet | `int[26]`, `int[128]` | `count[c - 'a']++`, faster than a map |
| String building | `StringBuilder` | `reverse()`, `setLength(0)`, `deleteCharAt` |
| Sorting | `Arrays.sort`, `List.sort` | Comparators: `comparingInt(...).thenComparing(...)` |
| Java 21 sequenced | `getFirst()`, `getLast()`, `removeLast()`, `reversed()` | On `List`, `Deque`, `LinkedHashMap` |
| Big numbers | `long`, `Math.addExact`, `BigInteger` | Overflow is a classic follow-up question |

Collection internals and their complexities: [Java Q38](../java-core-jvm.md#arraylist-linkedlist-hashmap-treemap-linkedhashmap).

**Traps:** `Integer == Integer` above 127; `(a, b) -> a - b` comparators overflow; `Arrays.asList` is fixed-size;
`List.of` is immutable and refuses `null`; `char + int` is an `int`; `s.split(".")` needs `"\\."`; recursion depth
around 10⁴ frames by default.

#### Q4. 🟡 Which Java pitfalls cost candidates points in live coding? {#java-pitfalls-cost-candidates-points}
**Answer:** **Integer overflow** (`(lo + hi) / 2`, sums of large ints: use `long`); comparing boxed numbers with
`==` (`Integer` above 127, see [Java Q4](../java-core-jvm.md#autoboxing-trap-integer)); a comparator written as `a - b`, which overflows (use
`Integer.compare`); string concatenation in a loop (O(n²); use `StringBuilder`); modifying a collection while iterating
over it with for-each; `Arrays.asList` returning a fixed-size list; recursion depth on large inputs; forgetting to
handle empty input; and `char` arithmetic (`c - 'a'` is fine, `c + 1` is an `int`).

**Example:**

```java
// ⛔ overflows for large values of opposite sign
list.sort((a, b) -> a - b);
// ✅
list.sort(Integer::compare);
```

**Why it's a trap:** the algorithm is right and the test case passes; the interviewer then asks "what if the values
are near `Integer.MAX_VALUE`?", and the bug is in the one-liner you didn't think about.

## Testing

#### Q5. 🟡 How do you test your code during the interview? {#test-code-during-interview}
**Answer:** Don't just say "looks right". Trace one normal example line by line, tracking the variables out loud. Then
run edge cases: empty input, a single element, all elements equal, the answer at the first or last position,
negative numbers, and the largest input for performance. If the environment can run code, write a tiny `main` or a
couple of JUnit-style assertions. When you find a bug, explain the cause before fixing it: the interviewer is looking
for that debugging reflex.

**Example:**

```java
assert lengthOfLongestSubstring("") == 0;
assert lengthOfLongestSubstring("bbbb") == 1;
assert lengthOfLongestSubstring("abba") == 2;      // catches "left moves backwards" bug
```

**Why it's a trap:** most failed exercises are not wrong algorithms but untested edge cases the candidate could have
found in one minute.

## Practice plan

**Format:** 25 minutes per problem, out loud, timer on. If stuck after 10 minutes, write the brute force and move on;
then read the pattern above and redo the problem the next day.

| Week | Patterns | Problems |
|---|---|---|
| 1 | Hashing, two pointers, sliding window | Two sum, group anagrams, 3-sum, longest substring without repeats, min window |
| 2 | Binary search, stack, intervals | Search rotated array, ship within D days, valid brackets, daily temperatures, merge intervals |
| 3 | Heap, BFS/DFS, topological sort | Top K frequent, merge K lists, islands, rotting oranges, course schedule |
| 4 | Backtracking, DP, greedy | Subsets, combination sum, coin change, LCS, house robber, jump game |
| Katas | One per session, TDD, commit at each green | FizzBuzz → String Calculator → Roman → Bowling → Game of Life → Gilded Rose → Bank Account |

**Before the interview:** redo one problem per pattern from memory, and one kata end to end with tests.

## 🎯 Real-world scenarios

### S1. You are stuck halfway through the problem, and the interviewer is silent {#stuck-halfway-problem-interviewer-silent}
- **Symptoms:** Your approach fails on an example, ten minutes are left, and you don't see the fix.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Silence is the worst signal for the interviewer; they can't help or give credit for reasoning they
  can't hear. The usual cause is a wrong assumption about the input or a missing invariant.
- **Example:**

  ```text
  "My window approach breaks on 'abba' because left moves backwards when I see the second 'a'.
   The invariant should be: left only increases. So left = max(left, last[c] + 1)."
  ```

- **Resolution:** Say where you are, go back to the failing example and trace it out loud, and state the invariant you
  expected. If still stuck, offer the brute-force version working first, then optimize. Accept hints gracefully:
  using a hint well is a positive signal.
- **Prevention:** Practise out loud with a timer, always state invariants for windows and pointers, and keep a
  brute-force fallback ready.

</details>
