# Two pointers, sliding window & prefix sums

**In plain words:** instead of testing every pair with two nested loops, move two markers along the data and never go back.

**Real life:** two people searching a sorted bookshelf from both ends; a train window that shows a few houses at a time; a bank statement whose running balance gives any month's total by one subtraction.

**Use it when** you hear: "sorted", "pair", "in place", "contiguous", "longest substring", "sum between i and j".

## Two pointers

### Two pointers {#two-pointers}

**Recognise it when** the input is **sorted** (or can be sorted), you look for a pair/triplet, compare both ends, or
must work **in place**.

**Template (opposite ends):**

```java
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    if (good(a[lo], a[hi])) { /* record */ lo++; hi--; }
    else if (needBigger(a[lo], a[hi])) lo++;
    else hi--;
}
```

**Worked example: pair with target sum in a sorted array.**

```java
int[] pairSum(int[] sorted, int target) {
    int lo = 0, hi = sorted.length - 1;
    while (lo < hi) {
        int sum = sorted[lo] + sorted[hi];
        if (sum == target) return new int[] { lo, hi };
        if (sum < target) lo++; else hi--;
    }
    return new int[0];
}
// O(n) time, O(1) space; every step discards one candidate that can't be in any answer
```

**Worked example: remove duplicates in place (same-direction pointers).** Return the new length; `slow` marks the end
of the deduplicated prefix.

```java
int removeDuplicates(int[] sorted) {
    if (sorted.length == 0) return 0;
    int slow = 0;
    for (int fast = 1; fast < sorted.length; fast++)
        if (sorted[fast] != sorted[slow]) sorted[++slow] = sorted[fast];
    return slow + 1;
}
// [1,1,2,3,3] -> 3, array starts with [1,2,3]. O(n) time, O(1) space
```

**Worked example: container with most water.** Move the shorter wall: the area is capped by it, so keeping it can
never help.

```java
int maxArea(int[] h) {
    int lo = 0, hi = h.length - 1, best = 0;
    while (lo < hi) {
        best = Math.max(best, Math.min(h[lo], h[hi]) * (hi - lo));
        if (h[lo] < h[hi]) lo++; else hi--;
    }
    return best;
}
```

**Pitfalls:** using it on unsorted input without sorting first (and losing the original indices); `lo <= hi` vs
`lo < hi`; skipping duplicates in 3-sum (`while (lo < hi && a[lo] == a[lo + 1]) lo++`).

**More to practise:** valid palindrome, 3-sum, sort colors (Dutch flag), squares of a sorted array, trapping rain water.

#### Q17. 🟢 Is a string a palindrome, ignoring case and non-alphanumeric characters? {#string-palindrome-ignoring-case-non}
**Answer:** Two pointers `i`, `j` from both ends; skip characters where `!Character.isLetterOrDigit`, compare lower-cased, move inward. O(n) time, O(1) space; do not build a cleaned copy unless asked.

## Fast and slow pointers

One pointer moves by 1, the other by 2. When the fast one reaches the end, the slow one is in the middle. In a loop, the fast one eventually catches the slow one.

### Fast & slow pointers {#fast-slow-pointers}

**Recognise it when** you work on a linked list (or a function `next = f(x)`) and need a cycle, the middle, or the
K-th from the end, in O(1) space.

```java
// ListNode is defined in the Linked lists section below
boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;   // fast gains one step per turn, so it must meet slow inside the cycle
    }
    return false;
}

ListNode middle(ListNode head) {        // 1-2-3-4-5 -> 3 ; 1-2-3-4 -> 3 (second middle)
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}
```

**Worked example: happy number** (no list, but the same cycle trick on `n -> sum of squared digits`).

```java
boolean isHappy(int n) {
    int slow = n, fast = next(n);
    while (fast != 1 && slow != fast) { slow = next(slow); fast = next(next(fast)); }
    return fast == 1;
}
int next(int n) { int s = 0; for (; n > 0; n /= 10) s += (n % 10) * (n % 10); return s; }
```

**Pitfalls:** checking `fast.next.next` without checking `fast.next`; a `HashSet<Node>` works too but costs O(n) space,
say so.

**More to practise:** linked list cycle II (cycle start), remove N-th node from end, palindrome linked list, find the
duplicate number.

## Sliding window

### Sliding window {#sliding-window}

**Recognise it when** the answer is a **contiguous** subarray or substring, with words like "longest", "shortest",
"at most K distinct", "of size K", and the condition is **monotonic** (growing the window only makes it "more" invalid).

**Template (variable size):**

```java
int left = 0, best = 0;
for (int right = 0; right < n; right++) {
    add(a[right]);                       // 1. expand
    while (!valid()) remove(a[left++]);  // 2. shrink until valid again
    best = Math.max(best, right - left + 1);  // 3. record
}
```

**Worked example: fixed size, max sum of K consecutive elements.**

```java
long maxSumOfK(int[] a, int k) {
    long window = 0;
    for (int i = 0; i < k; i++) window += a[i];
    long best = window;
    for (int i = k; i < a.length; i++) {
        window += a[i] - a[i - k];      // slide: add the new one, drop the oldest
        best = Math.max(best, window);
    }
    return best;
}
// O(n) instead of O(n·k)
```

**Worked example: longest substring with at most K distinct characters.**

```java
int longestKDistinct(String s, int k) {
    Map<Character, Integer> count = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        count.merge(s.charAt(right), 1, Integer::sum);
        while (count.size() > k) {
            char c = s.charAt(left++);
            if (count.merge(c, -1, Integer::sum) == 0) count.remove(c);
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
// "eceba", k = 2 -> 3 ("ece"). O(n) time: each char enters and leaves the window once
```

**Worked example: minimum window containing all characters of `t`.** Shortest-window variant: shrink **while valid**
and record inside the loop.

```java
String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), left = 0, bestStart = 0, bestLen = Integer.MAX_VALUE;
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)]-- > 0) missing--;
        while (missing == 0) {
            if (right - left + 1 < bestLen) { bestLen = right - left + 1; bestStart = left; }
            if (++need[s.charAt(left++)] > 0) missing++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
// "ADOBECODEBANC", "ABC" -> "BANC". O(|s| + |t|)
```

**Pitfalls:** negative numbers break "sum ≤ K" windows (shrinking no longer lowers the sum: use prefix sums);
recording the best outside vs inside the shrink loop (longest = after, shortest = inside).

**More to practise:** longest substring without repeating characters, longest repeating character replacement, permutation
in string, max consecutive ones III, fruit into baskets.

#### Q18. 🟢 What are the two-pointer and sliding-window patterns? Solve "longest substring without repeating characters". {#two-pointer-sliding-window-patterns}
**Answer:** **Two pointers** move from both ends (sorted arrays, palindromes) or at different speeds (cycle detection).
A **sliding window** keeps a range `[left, right]` that satisfies a condition: extend `right`, and when the condition
breaks, move `left` until it holds again. Each index enters and leaves once, so it's O(n). For the longest substring
without repeats, keep the last index of each character and jump `left` past a repeat.

**Example:**

```java
int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int best = 0;
    for (int left = 0, right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (last.containsKey(c) && last.get(c) >= left) left = last.get(c) + 1;
        last.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;   // "abcabcbb" -> 3
}
```

## Prefix sums

#### Q19. 🟢 How do you answer many "sum from i to j" questions quickly? {#prefix-sums-range-queries}
**Answer:** Compute the running total once (O(n)). Then each sum is one subtraction, O(1). With a `HashMap` of totals you can also count subarrays with sum K (see the hashing page).

```java
static int[] prefix(int[] a) {
    int[] p = new int[a.length + 1];
    for (int i = 0; i < a.length; i++) p[i + 1] = p[i] + a[i];
    return p;
}
// sum of a[from..to], both included
static int rangeSum(int[] p, int from, int to) { return p[to + 1] - p[from]; }
```

**Common mistake:** forgetting the extra `0` at the start, which gives off-by-one errors.

#### Q20. 🟢 Array katas: maximum subarray (Kadane), rotation, merging two sorted arrays, majority element. {#array-katas-kadane-rotation-merge-majority}
**Answer:** **Kadane**: at each element, either extend the current subarray or restart here, O(n). **Rotation**: triple reversal (everything, then the first k, then the rest), O(n) time and O(1) memory. **Merging** two sorted arrays: two indices, O(n + m). **Majority element**: Boyer-Moore voting, O(n) and O(1). If a majority element is not guaranteed to exist, make a second pass to count the candidate. The naive solution, a `HashMap` of counters, uses O(n) memory: give it first, then optimize.

**Example:**

```java
static int maxSubarray(int[] a) {                 // Kadane, O(n), non-empty array
    int best = a[0], cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);          // extend the current subarray or restart here
        best = Math.max(best, cur);
    }
    return best;                                  // start from a[0], not 0: correct when everything is negative
}

static void rotateRight(int[] a, int k) {         // triple reversal: O(n) time, O(1) memory
    int n = a.length;
    if (n == 0) return;
    k %= n;                                       // trap: k can be larger than n
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}
private static void reverse(int[] a, int i, int j) { while (i < j) swap(a, i++, j--); }  // swap: see Sorting

static int[] mergeSorted(int[] a, int[] b) {      // O(n + m)
    int[] out = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) out[k++] = a[i] <= b[j] ? a[i++] : b[j++];
    while (i < a.length) out[k++] = a[i++];
    while (j < b.length) out[k++] = b[j++];
    return out;
}

static int majority(int[] a) {                    // Boyer-Moore: O(n), O(1)
    int candidate = 0, count = 0;
    for (int x : a) {
        if (count == 0) candidate = x;
        count += x == candidate ? 1 : -1;
    }
    return candidate;                             // valid only if an element appears more than n/2 times
}
```

## 🎯 Real-world scenarios

### S2. Your solution passes the examples, but the interviewer says it's too slow for the real input size {#solution-passes-examples-but-interviewer}
- **Symptoms:** The code is correct on small inputs; the interviewer mentions n = 10⁶.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Compute the current complexity explicitly and find the repeated work: a nested loop that searches,
  a `list.contains` or `list.remove(0)` inside a loop, string concatenation, or recomputation of the same
  subproblem.
- **Example:**

  ```text
  for each element: if (list.contains(x))   -> O(n) inside O(n) = O(n²) = 1e12 at n = 1e6
  replace with HashSet                      -> O(n)
  ```

- **Resolution:** Name the bottleneck, pick the structure that makes it O(1) or O(log n) (hash set, heap, sorted order
  plus binary search, prefix sums, memoization), and re-state the new complexity.
- **Prevention:** Ask for the input size at the start and choose the target complexity from it before coding.

</details>

## 🏋️ Exercises

**Exercise 1.** Move all zeros to the end, in place, keeping the order of the other values.

<details markdown="1">
<summary>Show solution</summary>

```java
static void moveZeros(int[] a) {
    int write = 0;
    for (int x : a) if (x != 0) a[write++] = x;
    while (write < a.length) a[write++] = 0;
}
```

</details>

**Exercise 2.** Find the pivot index: the sum on its left equals the sum on its right.

<details markdown="1">
<summary>Show solution</summary>

```java
static int pivot(int[] a) {
    int total = 0, left = 0;
    for (int x : a) total += x;
    for (int i = 0; i < a.length; i++) {
        if (left == total - left - a[i]) return i;
        left += a[i];
    }
    return -1;
}
```

</details>

**Exercise 3.** Shortest contiguous subarray with a sum of at least `target` (positive values only). Return its length, or 0.

<details markdown="1">
<summary>Show solution</summary>

```java
static int minLen(int target, int[] a) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

</details>
