# Arrays, strings & hashing

**In plain words:** an array is a row of numbered boxes. A string is a row of characters. A hash map is a dictionary: give it a key, get the value back at once.

**Real life:** a cloakroom. You hand over a ticket number and get your coat, without searching every hanger.

**Use it when** you hear: "seen before", "count", "duplicate", "group", "find the pair".

## Arrays and strings from zero

#### Q6. 🟢 How do arrays, lists and strings work in Java? {#arrays-strings-basics}
**Answer:** An array has a fixed size and O(1) access by index. `ArrayList` is an array that grows. A `String` never changes: build new text with `StringBuilder`. Inserting in the middle of an array or list shifts everything after it, so it costs O(n).

```java
int[] scores = new int[5];                     // fixed size, all zeros
scores[0] = 90;
int last = scores[scores.length - 1];

List<Integer> list = new ArrayList<>();        // grows as needed
list.add(90);
int first = list.get(0);

String s = "hello";                            // immutable
char c = s.charAt(1);                          // 'e'
StringBuilder sb = new StringBuilder();
for (char x : s.toCharArray()) sb.append(Character.toUpperCase(x));
String upper = sb.toString();                  // "HELLO"
```

**Common mistake:** `a.length` (array), `s.length()` (string) and `list.size()` (list) are three different spellings. The last index is size − 1.

## The hashing pattern

### Hashing {#hashing}

**Recognise it when** the brute force is "for each element, scan the rest for a partner", or you need counts,
deduplication or grouping.

**Template:**

```java
Map<Integer, Integer> seen = new HashMap<>();      // what you'll need to look up -> what you need back
for (int i = 0; i < a.length; i++) {
    Integer hit = seen.get(complementOf(a[i]));    // 1. look up first
    if (hit != null) { /* found */ }
    seen.put(a[i], i);                              // 2. then record (avoids pairing an element with itself)
}
```

**Worked example: subarray sum equals K (prefix sums).** Count contiguous subarrays summing to `k`; values may be
negative, so a sliding window does not work. `sum(i..j) = prefix[j] - prefix[i-1]`, so for each prefix count how many
earlier prefixes equal `prefix - k`.

```java
int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    count.put(0, 1);                                  // empty prefix: subarrays starting at index 0
    int prefix = 0, result = 0;
    for (int x : nums) {
        prefix += x;
        result += count.getOrDefault(prefix - k, 0);
        count.merge(prefix, 1, Integer::sum);
    }
    return result;
}
// [1, 2, 3], k = 3 -> 2 ([1,2] and [3]). O(n) time, O(n) space
```

**Pitfalls:** forgetting the `count.put(0, 1)` seed; recording before looking up (pairs an element with itself);
mutable keys (a `List` key changed after insertion is lost); `int` prefix overflow (use `long` for big sums).

**More to practise:** two sum, contains duplicate, longest consecutive sequence, valid anagram, first unique character.

#### Q7. 🟢 When do you use a hash map to turn O(n²) into O(n)? Solve "two sum". {#hash-map-turn-o-n2}
**Answer:** Whenever the brute force is "for each element, search the rest for a partner", store what you've already
seen in a hash map keyed by what you'll need to look up. For two sum, for each number check whether `target - x` was
seen, then record `x`. One pass, O(n) time, O(n) space.

**Example:**

```java
int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();          // value -> index
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[] { j, i };
        seen.put(nums[i], i);
    }
    throw new IllegalArgumentException("no solution");
}
```

## Classic questions

#### Q8. 🟢 Find the duplicate elements in a list. {#find-duplicate-elements-list}
**Answer:** Clarify first: return every value that appears more than once (each once), or just the first duplicate? Keep input
order? The standard solution is a **`HashSet`**: iterate once, `add` returns `false` when the value was already seen. That is
O(n) time and O(n) space, against O(n²) for comparing every pair. Use a second set (or a `LinkedHashSet`) for the duplicates so
each is reported once and in first-seen order. If you may not use extra memory and the list can be sorted, sorting first
(O(n log n)) makes duplicates adjacent. If values are `1..n` you can mark visited indices in place. With streams,
`Collectors.groupingBy(identity(), counting())` is readable but builds a full count map. Edge cases: empty list, `null`
elements (`HashSet` accepts one null; `List.of` rejects it), and whether `equals`/`hashCode` are correct for custom types.

**Example:**

```java
static <T> Set<T> duplicates(Collection<T> items) {
    Set<T> seen = new HashSet<>();
    Set<T> dups = new LinkedHashSet<>();                 // keeps first-duplicate order
    for (T item : items) {
        if (!seen.add(item)) dups.add(item);            // add() == false -> seen before
    }
    return dups;
}
// duplicates(List.of(3, 1, 3, 2, 1, 3))  ->  [3, 1]      O(n) time, O(n) space
```

**Why it's a trap:** the nested-loop version works on the sample and fails on a million rows, and using a `List.contains`
inside the loop is the same O(n²) in disguise. Mutable keys with a bad `hashCode` silently break the set (see
[Java Q46](../java-core-jvm.md#mutable-object-field-based-hashcode)).

#### Q9. 🟢 Find the first non-repeating character in a string. {#find-first-non-repeating-character}
**Answer:** Two passes with a frequency map: pass 1 counts each character, pass 2 returns the first character whose count is
1. Time O(n), space O(k) where k is the alphabet size (O(1) for ASCII with an `int[256]`, larger for Unicode). A single pass is
possible with a `LinkedHashMap` that keeps insertion order, then you scan the map for the first count of 1, but the
two-pass version is simpler and just as fast. Clarify the contract before coding: case sensitivity, what to return when
none exists (`Optional<Character>`, `-1` index, or `null`), and Unicode: `char` is a UTF-16 code unit, so emojis and some
accented letters are surrogate pairs; iterate `codePoints()` if that matters. Test: empty string, all repeating (`"aabb"`),
single character, the unique character at the very end.

**Example:**

```java
static OptionalInt firstUniqueIndex(String s) {
    Map<Integer, Integer> count = new HashMap<>();
    s.codePoints().forEach(cp -> count.merge(cp, 1, Integer::sum));       // pass 1: frequencies

    int i = 0;
    for (int cp : s.codePoints().toArray()) {                              // pass 2: first with count == 1
        if (count.get(cp) == 1) return OptionalInt.of(i);
        i += Character.charCount(cp);                                      // index in chars, not code points
    }
    return OptionalInt.empty();
}
// "swiss" -> index 1 ('w');  "aabb" -> empty;  "" -> empty
```

**Why it's a trap:** using `s.indexOf(c) == s.lastIndexOf(c)` for each character is O(n²), and an `int[26]` fails as soon as
the input has capitals, digits or accents. Also, returning a magic `' '` or `0` for "not found" is ambiguous when the
string may contain it.

#### Q10. 🟢 String katas: anagrams, reversing the words of a sentence, counting occurrences with `Map.merge`, FizzBuzz. {#string-katas-anagram-reverse-words-fizzbuzz}
**Answer:** All of these are O(n). Anagram: compare lengths, count the characters of `a`, then decrement with those of `b`; a negative counter means "not an anagram". For lowercase ASCII only, an `int[26]` indexed by `c - 'a'` is faster than a map. Reversing words: `split("\\s+")` absorbs multiple spaces. Counting: `merge(c, 1, Integer::sum)`. FizzBuzz: test 15 first.

**Example:**

```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    Map<Character, Integer> counts = new HashMap<>();
    for (char c : a.toCharArray()) counts.merge(c, 1, Integer::sum);
    for (char c : b.toCharArray()) {
        if (counts.merge(c, -1, Integer::sum) < 0) return false;
    }
    return true;                                  // same length and no negative counter: all are zero
}

static String reverseWords(String s) {
    List<String> words = Arrays.asList(s.trim().split("\\s+"));  // \\s+ : absorbs multiple spaces
    Collections.reverse(words);
    return String.join(" ", words);
}

static Map<Character, Integer> countChars(String s) {
    Map<Character, Integer> counts = new TreeMap<>();            // TreeMap: sorted output, handy on a whiteboard
    for (char c : s.toCharArray()) counts.merge(c, 1, Integer::sum);
    return counts;
}
// As a stream: s.chars().mapToObj(c -> (char) c).collect(groupingBy(identity(), counting()))  → Map<Character, Long>

static String fizzBuzz(int i) {
    if (i % 15 == 0) return "FizzBuzz";           // test 15 first, otherwise you return "Fizz"
    if (i % 3 == 0) return "Fizz";
    if (i % 5 == 0) return "Buzz";
    return String.valueOf(i);
}
```

#### Q11. 🟢 Find the second highest number (or the Nth highest salary, or the top 3). {#second-nth-highest-number-salary}
**Answer:** One pass tracking the two largest values is O(n) with O(1) space (a `Set`/sort is simpler but O(n log n)). Handle duplicates and arrays with fewer than 2 distinct values:

```java
static OptionalInt secondHighest(int[] a) {
    long max = Long.MIN_VALUE, second = Long.MIN_VALUE;
    for (int x : a) {
        if (x > max) { second = max; max = x; }
        else if (x < max && x > second) second = x;   // skips duplicates of max
    }
    return second == Long.MIN_VALUE ? OptionalInt.empty() : OptionalInt.of((int) second);
}
```
For the **Nth highest** or **top 3**: keep a **min-heap of size N** (`PriorityQueue`), pushing each value and polling when size > N: O(n log N); the heap's root is the Nth highest. With streams: `list.stream().distinct().sorted(Comparator.reverseOrder()).skip(n-1).findFirst()`. In SQL: `SELECT DISTINCT salary FROM emp ORDER BY salary DESC OFFSET n-1 LIMIT 1` (or `DENSE_RANK()`).

#### Q12. 🟢 Find the common elements of two lists, and remove duplicates with streams. {#common-elements-two-lists-remove-duplicates-streams}
**Answer:** Put one list in a `HashSet` and keep the elements of the other that it contains: O(n + m) instead of O(n·m):

```java
Set<Integer> seen = new HashSet<>(a);
List<Integer> common = b.stream().filter(seen::contains).distinct().toList();
// or: Set<Integer> r = new HashSet<>(a); r.retainAll(new HashSet<>(b));

List<Integer> unique = list.stream().distinct().toList();          // keeps first occurrences, order kept
Set<Integer> uniqueOrdered = new LinkedHashSet<>(list);            // same without streams
```
`distinct()` relies on `equals`/`hashCode`, so custom objects need both. To find which values are *duplicated*, use `Collectors.groupingBy(identity(), counting())` and keep counts > 1.

#### Q13. 🟢 Find the first repeated character, and count character or word frequency while keeping insertion order. {#first-repeated-char-character-word-frequency}
**Answer:** Use a `LinkedHashMap` so iteration follows insertion order, and `merge` to count:

```java
static Character firstRepeated(String s) {
    Set<Character> seen = new HashSet<>();
    for (char c : s.toCharArray()) if (!seen.add(c)) return c;   // add() is false when already present
    return null;
}

Map<Character, Integer> freq = new LinkedHashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);

Map<String, Long> words = Arrays.stream(text.toLowerCase().split("\\W+"))
    .collect(Collectors.groupingBy(w -> w, LinkedHashMap::new, Collectors.counting()));
```
All O(n) time, O(k) space for k distinct keys. For the *first non-repeated* character, iterate the `LinkedHashMap` and return the first entry with count 1.

#### Q14. 🟢 Group Anagrams: `["eat","tea","tan","ate","nat","bat"]`. {#group-anagrams}
**Answer:** Anagrams share the same **canonical key**: the sorted letters (or a 26-count signature). Group by it in a map: O(n·k log k) with sorting (k = word length), O(n·k) with count keys.

```java
static List<List<String>> groupAnagrams(String[] words) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String w : words) {
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return new ArrayList<>(groups.values());
}
// [[eat, tea, ate], [tan, nat], [bat]]
```
The key insight is choosing a key that is equal for all members of a group, then a single hash pass does the rest.

#### Q15. 🟢 K Most Frequent Words (by frequency, then lexicographically). {#k-most-frequent-words}
**Answer:** Count with a map, then pick the top K with a heap ordered by *frequency ascending, then word descending* so the "worst" is always at the root and gets evicted: O(n log k).

```java
static List<String> topK(String[] words, int k) {
    Map<String, Integer> cnt = new HashMap<>();
    for (String w : words) cnt.merge(w, 1, Integer::sum);

    PriorityQueue<Map.Entry<String, Integer>> pq = new PriorityQueue<>(
        Comparator.<Map.Entry<String, Integer>>comparingInt(Map.Entry::getValue)
                  .thenComparing(Map.Entry::getKey, Comparator.reverseOrder()));
    for (var e : cnt.entrySet()) { pq.add(e); if (pq.size() > k) pq.poll(); }

    LinkedList<String> res = new LinkedList<>();
    while (!pq.isEmpty()) res.addFirst(pq.poll().getKey());
    return res;
}
```
The simpler alternative is `sorted(byFreqDesc.thenComparing(naturalOrder())).limit(k)`: O(n log n), fine for small inputs; mention bucket sort for O(n).

#### Q16. 🟢 Sum the even numbers from 1 to 100, and compute the final balance per account from transactions with `Map.merge()`. {#sum-even-numbers-final-balance-per-account}
**Answer:** Even sum: `IntStream.rangeClosed(1, 100).filter(n -> n % 2 == 0).sum()` = 2550 (or the formula `2 · (50·51/2)`). Balances: `merge(key, delta, Integer::sum)` inserts the delta or adds to the existing value atomically in one call, with no `containsKey`/`get`/`put` dance:

```java
record Tx(String account, int amount) {}

Map<String, Integer> balances = new HashMap<>();
for (Tx t : txs) balances.merge(t.account(), t.amount(), Integer::sum);
// [A:+100, B:+200, A:-50] -> {A=50, B=200}

// stream version
Map<String, Integer> b2 = txs.stream()
    .collect(Collectors.toMap(Tx::account, Tx::amount, Integer::sum));
```
Complexity O(n) time, O(accounts) space. Use `BigDecimal`/cents (`long`) for real money, and `ConcurrentHashMap.merge` if updated from several threads.

## 🏋️ Exercises

**Exercise 1.** Does the array contain any value twice?

<details markdown="1">
<summary>Show solution</summary>

```java
static boolean containsDuplicate(int[] a) {
    Set<Integer> seen = new HashSet<>();
    for (int x : a) if (!seen.add(x)) return true;
    return false;
}
```

</details>

**Exercise 2.** One number from 0..n is missing from an array of length n. Find it without extra memory.

<details markdown="1">
<summary>Show solution</summary>

```java
static int missing(int[] a) {
    long expected = (long) a.length * (a.length + 1) / 2;
    for (int x : a) expected -= x;
    return (int) expected;
}
```

</details>

**Exercise 3.** Length of the longest run of consecutive values, in any order: `[100,4,200,1,3,2]` gives 4.

<details markdown="1">
<summary>Show solution</summary>

```java
static int longestRun(int[] a) {
    Set<Integer> set = new HashSet<>();
    for (int x : a) set.add(x);
    int best = 0;
    for (int x : set) {
        if (set.contains(x - 1)) continue;          // only start at the beginning of a run
        int len = 1;
        while (set.contains(x + len)) len++;
        best = Math.max(best, len);
    }
    return best;
}
```

</details>
