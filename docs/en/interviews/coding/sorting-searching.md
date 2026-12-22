# Sorting & searching

**In plain words:** sorting puts things in order. Once they are in order, you can find things by halving.

**Real life:** guessing a number between 1 and 100 with "higher / lower" takes at most 7 guesses.

**Use it when** you hear: "sorted", "smallest value such that…", "k-th smallest", "arrange by".

## Binary search

### Binary search {#binary-search}

**Recognise it when** the input is sorted, **or** the answer is a number in a range and a predicate `ok(x)` is
monotonic (false…false true…true): "minimum capacity", "smallest speed", "earliest day".

**Template (lower bound: first index where `ok` is true).** One template, no off-by-one guessing:

```java
int lowerBound(int lo, int hi) {         // search in [lo, hi); returns hi if never true
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;    // no (lo + hi) / 2 overflow
        if (ok(mid)) hi = mid;           // mid may be the answer: keep it
        else lo = mid + 1;               // mid is not: drop it
    }
    return lo;
}
```

**Worked example: first position of `target` in a sorted array with duplicates.**

```java
int firstIndexOf(int[] a, int target) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid; else lo = mid + 1;
    }
    return lo < a.length && a[lo] == target ? lo : -1;
}
```

**Worked example: binary search on the answer, ship packages within D days.** The capacity is between the heaviest
package and the total weight; "can ship in D days with capacity c" is monotonic in `c`.

```java
int shipWithinDays(int[] weights, int days) {
    int lo = Arrays.stream(weights).max().orElseThrow();
    int hi = Arrays.stream(weights).sum() + 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (daysNeeded(weights, mid) <= days) hi = mid; else lo = mid + 1;
    }
    return lo;
}

int daysNeeded(int[] weights, int capacity) {
    int days = 1, load = 0;
    for (int w : weights) {
        if (load + w > capacity) { days++; load = 0; }
        load += w;
    }
    return days;
}
// [1..10], 5 days -> 15. O(n log(sum)) time, O(1) space
```

**Pitfalls:** `(lo + hi) / 2` overflow; infinite loop with `lo = mid` (only safe with an upper-mid); a predicate that
is not monotonic; forgetting to check the returned index is in range and actually matches.

**More to practise:** search insert position, search in rotated sorted array, find minimum in rotated array, Koko eating
bananas, median of two sorted arrays (hard).

#### Q21. 🟢 How do you write a binary search without off-by-one bugs? {#write-binary-search-off-one}
**Answer:** Use one consistent template: a half-open or closed interval, a loop condition that matches it, and
`mid = lo + (hi - lo) / 2` to avoid overflow. The most reusable form searches for the **first index where a condition
becomes true** (lower bound), which also covers "search insert position", "first bad version" and binary search on
the answer (minimum capacity, minimum speed).

**Example:**

```java
// first index i in [0, n] with a[i] >= target (n if none)
int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;               // half-open [lo, hi)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid; else lo = mid + 1;
    }
    return lo;
}
```

#### Q22. 🟡 How do you search in a sorted array that was rotated? {#search-rotated-sorted-array}
**Answer:** `[4,5,6,1,2]` is a sorted array cut and swapped. At any middle point, **one of the two halves is still sorted**. Check whether the target lies inside that half: if yes, search there, otherwise search the other. O(log n).

```java
static int searchRotated(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                                   // left half is sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                                 // right half is sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

**Common mistake:** `<` instead of `<=` in `a[lo] <= a[mid]`, which breaks two-element arrays.

## Sorting

#### Q23. 🟢 Implement bubble sort, merge sort and quicksort, and compare their complexity and stability. {#sorting-bubble-merge-quick-sort}
**Answer:** Be able to write these on paper in 15 minutes. **Bubble sort** (O(n²), stable, in place) is mostly there so you can explain it; with a `swapped` flag it is O(n) on an already sorted array. **Merge sort** splits in two, sorts each half and merges: O(n log n) in every case, **stable**, but O(n) extra memory. **Quicksort** partitions around a pivot: O(n log n) on average, **O(n²)** in the worst case, in place (O(log n) stack), **not stable**; a random pivot avoids the worst case on an already sorted array. `Arrays.sort(int[])` uses a dual-pivot quicksort (stability is meaningless for primitives); `Arrays.sort(Object[])` and `List.sort` use TimSort, which is stable, because two objects equal for the comparator remain distinguishable.

**Example:**

```java
static void bubbleSort(int[] a) {
    for (int end = a.length - 1; end > 0; end--) {
        boolean swapped = false;
        for (int i = 0; i < end; i++) {
            if (a[i] > a[i + 1]) { swap(a, i, i + 1); swapped = true; }
        }
        if (!swapped) return;                     // already sorted: O(n) in the best case
    }
}

static void mergeSort(int[] a) {
    if (a.length > 1) mergeSort(a, new int[a.length], 0, a.length - 1);
}
private static void mergeSort(int[] a, int[] tmp, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;                 // not (lo + hi) / 2: int overflow
    mergeSort(a, tmp, lo, mid);
    mergeSort(a, tmp, mid + 1, hi);
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi) tmp[k++] = a[i] <= a[j] ? a[i++] : a[j++];  // <= : guarantees stability
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi) tmp[k++] = a[j++];
    System.arraycopy(tmp, lo, a, lo, hi - lo + 1);
}

static void quickSort(int[] a) {
    quickSort(a, 0, a.length - 1);
}
private static void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    swap(a, ThreadLocalRandom.current().nextInt(lo, hi + 1), hi);  // random pivot: avoids O(n²) on an already sorted array
    int pivot = a[hi], i = lo;
    for (int j = lo; j < hi; j++) if (a[j] < pivot) swap(a, i++, j);  // Lomuto partition
    swap(a, i, hi);
    quickSort(a, lo, i - 1);
    quickSort(a, i + 1, hi);
}

static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

| Sort | Average | Worst case | Memory | Stable |
|---|---|---|---|---|
| Bubble | O(n²) | O(n²) | O(1) | yes |
| Merge | O(n log n) | O(n log n) | O(n) | yes |
| Quick | O(n log n) | O(n²) | O(log n) (call stack) | no |

#### Q24. 🟡 How do you find the k-th smallest value without sorting everything? {#quickselect-kth-element}
**Answer:** **Quickselect**: partition like quicksort, then continue only in the side that holds position k. Average O(n), worst O(n²), no extra memory. Finding the 3rd best score does not require ranking all players.

```java
static int kthSmallest(int[] a, int k) {          // k starts at 1; reorders a
    int lo = 0, hi = a.length - 1, target = k - 1;
    while (true) {
        int r = ThreadLocalRandom.current().nextInt(lo, hi + 1);
        int t = a[r]; a[r] = a[hi]; a[hi] = t;
        int pivot = a[hi], i = lo;
        for (int j = lo; j < hi; j++)
            if (a[j] < pivot) { int x = a[i]; a[i] = a[j]; a[j] = x; i++; }
        t = a[i]; a[i] = a[hi]; a[hi] = t;
        if (i == target) return a[i];
        if (i < target) lo = i + 1; else hi = i - 1;
    }
}
```

**Common mistake:** forgetting that the method reorders the input array.

#### Q25. 🟡 Can you sort faster than O(n log n)? {#counting-bucket-sort}
**Answer:** Yes, when values come from a small range. **Counting sort** counts each value (ages 0–150) and writes them back: O(n + range). **Bucket sort** puts items into numbered buckets, for example "seen f times", which solves top K in O(n).

```java
static void countingSort(int[] ages) {            // values must be in 0..150
    int[] count = new int[151];
    for (int age : ages) count[age]++;
    int i = 0;
    for (int age = 0; age <= 150; age++)
        while (count[age]-- > 0) ages[i++] = age;
}

static List<Integer> topKByBuckets(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    List<List<Integer>> buckets = new ArrayList<>();     // index = how many times seen
    for (int i = 0; i <= nums.length; i++) buckets.add(new ArrayList<>());
    freq.forEach((n, f) -> buckets.get(f).add(n));
    List<Integer> out = new ArrayList<>();
    for (int f = nums.length; f > 0 && out.size() < k; f--) out.addAll(buckets.get(f));
    return out.subList(0, Math.min(k, out.size()));
}
```

**Common mistake:** using it when the range is huge (one counter per possible `int`).

## 🏋️ Exercises

**Exercise 1.** Integer square root of `n` (rounded down), without `Math.sqrt`.

<details markdown="1">
<summary>Show solution</summary>

```java
static int sqrt(int n) {
    long lo = 0, hi = (long) n + 1;                 // first value whose square is > n
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (mid * mid > n) hi = mid; else lo = mid + 1;
    }
    return (int) (lo - 1);
}
```

</details>

**Exercise 2.** Find the minimum of a sorted array that was rotated (no duplicates).

<details markdown="1">
<summary>Show solution</summary>

```java
static int min(int[] a) {
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1; else hi = mid;
    }
    return a[lo];
}
```

</details>
