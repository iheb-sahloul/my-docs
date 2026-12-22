# Recursion & backtracking

**In plain words:** recursion is a function that solves a smaller version of the same problem. It needs a **base case** (when to stop) and a **smaller step**. Backtracking is recursion that tries a choice, looks further, then undoes it.

**Real life:** to count the people in a queue, ask the person in front "how many are ahead of you?" and add one. Backtracking is walking a maze: go on, hit a wall, step back, try another way.

**Use it when** you hear: "all combinations", "all permutations", "generate every…", and n is small (about 20 at most).

## Recursion

#### Q31. 🟢 Write factorial and Fibonacci (naive, memoized, iterative), then fast exponentiation. {#recursion-factorial-fibonacci-fast-power}
**Answer:** Naive Fibonacci recomputes the same subproblems: O(2ⁿ) time. **Memoization** brings it to O(n) time and O(n) memory (array plus stack); the **iterative** version to O(n) time and O(1) memory. **Fast exponentiation** halves the exponent at each call: O(log n). This is the natural path to dynamic programming (see Q46).

**Example:**

```java
static long factorial(int n) {
    if (n < 0) throw new IllegalArgumentException("n < 0");
    return n <= 1 ? 1 : n * factorial(n - 1);    // overflows beyond 20!: switch to BigInteger
}

static long fibNaive(int n) { return n < 2 ? n : fibNaive(n - 1) + fibNaive(n - 2); }  // O(2ⁿ): recomputes everything

static long fibMemo(int n) { return fibMemo(n, new long[n + 1]); }
private static long fibMemo(int n, long[] memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);  // O(n) time, O(n) memory
}

static long fibIter(int n) {
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }
    return a;                                     // O(n) time, O(1) memory
}

static long power(long x, int n) {                // x^n in O(log n), n >= 0
    if (n == 0) return 1;
    long half = power(x, n / 2);
    return n % 2 == 0 ? half * half : half * half * x;
}
```

**Why it's a trap:** recursion that is too deep throws a `StackOverflowError`; Java does not optimize tail calls, hence the iterative version.

## Backtracking: subsets, permutations, combinations

### Backtracking {#backtracking}

**Recognise it when** you must **generate all** combinations, permutations, subsets, or placements (N-queens,
sudoku), and n is small.

**Template: choose → explore → unchoose.**

```java
void backtrack(State state, List<Result> out) {
    if (isComplete(state)) { out.add(snapshot(state)); return; }
    for (Choice c : choices(state)) {
        if (!allowed(state, c)) continue;   // prune early
        apply(state, c);                     // choose
        backtrack(state, out);               // explore
        undo(state, c);                      // unchoose
    }
}
```

**Worked example: subsets.**

```java
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> out = new ArrayList<>();
    collect(nums, 0, new ArrayList<>(), out);
    return out;
}

void collect(int[] nums, int start, List<Integer> current, List<List<Integer>> out) {
    out.add(new ArrayList<>(current));                   // copy! current keeps changing
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);
        collect(nums, i + 1, current, out);
        current.removeLast();
    }
}
// [1,2,3] -> [], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]. O(2ⁿ · n)
```

**Worked example: permutations.**

```java
List<List<Integer>> permutations(int[] nums) {
    List<List<Integer>> out = new ArrayList<>();
    permute(nums, new boolean[nums.length], new ArrayList<>(), out);
    return out;
}

void permute(int[] nums, boolean[] used, List<Integer> current, List<List<Integer>> out) {
    if (current.size() == nums.length) { out.add(new ArrayList<>(current)); return; }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true; current.add(nums[i]);
        permute(nums, used, current, out);
        used[i] = false; current.removeLast();
    }
}
// O(n! · n)
```

**Worked example: combination sum** (reuse allowed, candidates sorted so we can stop early).

```java
void combine(int[] sortedCandidates, int start, int remaining, List<Integer> current, List<List<Integer>> out) {
    if (remaining == 0) { out.add(new ArrayList<>(current)); return; }
    for (int i = start; i < sortedCandidates.length && sortedCandidates[i] <= remaining; i++) {   // prune
        current.add(sortedCandidates[i]);
        combine(sortedCandidates, i, remaining - sortedCandidates[i], current, out);                // i, not i+1: reuse
        current.removeLast();
    }
}
```

**Pitfalls:** adding `current` instead of a copy (all results end up identical and empty); forgetting to undo;
duplicates in input (sort, then `if (i > start && a[i] == a[i - 1]) continue`).

**More to practise:** letter combinations of a phone number, generate parentheses, word search, N-queens, palindrome
partitioning.

## 🏋️ Exercises

**Exercise 1.** Generate every valid combination of `n` pairs of parentheses.

<details markdown="1">
<summary>Show solution</summary>

```java
static List<String> parens(int n) {
    List<String> out = new ArrayList<>();
    build("", 0, 0, n, out);
    return out;
}
static void build(String s, int open, int close, int n, List<String> out) {
    if (s.length() == 2 * n) { out.add(s); return; }
    if (open < n) build(s + "(", open + 1, close, n, out);
    if (close < open) build(s + ")", open, close + 1, n, out);
}
```

</details>

**Exercise 2.** Reverse a string with recursion.

<details markdown="1">
<summary>Show solution</summary>

```java
static String reverse(String s) {
    return s.isEmpty() ? "" : reverse(s.substring(1)) + s.charAt(0);
}
```

</details>
