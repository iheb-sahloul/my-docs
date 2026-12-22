# Dynamic programming

**In plain words:** solve small problems once, write down the answers, and build bigger answers from them.

**Real life:** you know 1+1+1+1+1 = 5. Add "+1": you say 6 at once, because you kept the 5.

**Use it when** you hear: "how many ways", "minimum cost", "longest…", and plain recursion repeats the same work.

## The recipe

### Dynamic programming {#dynamic-programming}

**Recognise it when** the question is "how many ways", "minimum/maximum cost", "longest/shortest subsequence", "can
you reach", and the brute-force recursion **recomputes the same subproblems**.

**Recipe:**

1. **State**: what does `dp[i]` (or `dp[i][j]`) mean, in one sentence?
2. **Transition**: how is `dp[i]` built from smaller states?
3. **Base case** and **answer** location.
4. **Order**: fill so that dependencies are ready; then see if only the last row/values are needed (space O(1) or O(n)).

Start with the recursion + memo (top-down) if it is easier to explain, then convert to a table (bottom-up).

**Worked example: house robber (1D).** Max sum without taking two adjacent houses.
`dp[i] = max(dp[i-1], dp[i-2] + a[i])`.

```java
int rob(int[] a) {
    int prev2 = 0, prev1 = 0;                   // dp[i-2], dp[i-1]
    for (int x : a) {
        int cur = Math.max(prev1, prev2 + x);   // skip this house, or take it
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
// [2,7,9,3,1] -> 12 (2 + 9 + 1). O(n) time, O(1) space
```

**Worked example: longest common subsequence (2D).** `dp[i][j]` = LCS of the first `i` chars of `a` and first `j`
of `b`.

```java
int lcs(String a, String b) {
    int[][] dp = new int[a.length() + 1][b.length() + 1];   // row/col 0 = empty prefix
    for (int i = 1; i <= a.length(); i++)
        for (int j = 1; j <= b.length(); j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1)
                    ? dp[i - 1][j - 1] + 1
                    : Math.max(dp[i - 1][j], dp[i][j - 1]);
    return dp[a.length()][b.length()];
}
// "abcde", "ace" -> 3. O(n · m)
```

**Top-down version** of the same idea, when the recursion is the natural explanation:

```java
Map<Integer, Long> memo = new HashMap<>();
long climbStairs(int n) {                       // ways to climb n steps by 1 or 2
    if (n <= 1) return 1;
    Long cached = memo.get(n);
    if (cached != null) return cached;
    long ways = climbStairs(n - 1) + climbStairs(n - 2);
    memo.put(n, ways);
    return ways;
}
```

**Pitfalls:** `computeIfAbsent` with a recursive lambda on a `HashMap` throws `ConcurrentModificationException`
(use get/put as above); an off-by-one between "first i items" and "index i"; `Integer.MAX_VALUE + 1` as infinity
overflows.

**More to practise:** climbing stairs, maximum subarray (Kadane), longest increasing subsequence, word break, edit distance,
unique paths, 0/1 knapsack.

#### Q46. 🟡 What is dynamic programming, and how do you spot a DP problem? {#dynamic-programming-spot-dp-problem}
**Answer:** DP applies when a problem has **overlapping subproblems** and **optimal substructure**: the best answer is
built from best answers to smaller versions, and the same smaller versions are needed again and again. Signals:
"number of ways", "minimum cost", "longest/shortest ... subsequence", choices at each step. Method: define the
**state** (what `dp[i]` means), the **transition** (how `dp[i]` comes from smaller states), and the **base cases**.
Start with recursion plus memoization (top-down), then convert to a table (bottom-up) and often reduce space to a few
variables.

**Example:**

```java
// Min coins to make amount; dp[a] = min coins for amount a
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, Integer.MAX_VALUE);
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a && dp[a - c] != Integer.MAX_VALUE)
                dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] == Integer.MAX_VALUE ? -1 : dp[amount];
}
```

**Why it's a trap:** a greedy "take the biggest coin first" passes on `{1, 5, 10}` and fails on `{1, 3, 4}` for amount
6 (greedy gives 3 coins, the optimum is 2). Always test greedy ideas against a counter-example.

## Knapsack

#### Q47. 🟡 Which items give the most value without exceeding the weight limit? {#knapsack-zero-one}
**Answer:** A backpack holds 4 kg; each item has a weight and a value, and is taken or not (**0/1 knapsack**). `best[c]` is the best value with room `c`. For each item, update the room from high to low so it is used once. O(items × capacity). Greedy by value per kilo fails here.

```java
static int knapsack(int[] weight, int[] value, int capacity) {
    int[] best = new int[capacity + 1];                  // best[c] = best value with room c
    for (int i = 0; i < weight.length; i++)
        for (int c = capacity; c >= weight[i]; c--)      // backwards: each item used once
            best[c] = Math.max(best[c], best[c - weight[i]] + value[i]);
    return best[capacity];
}
```

**Common mistake:** looping the capacity upwards, which reuses the same item.

## Edit distance

#### Q48. 🔴 How many changes turn one word into another? {#edit-distance-levenshtein}
**Answer:** Allowed changes: insert, delete, replace (spell checkers use this). `dp[i][j]` is the cost for the first `i` letters of `a` and `j` of `b`: take the cheapest of replace (free if the letters match), delete or insert. O(n·m).

```java
static int editDistance(String a, String b) {
    int[][] dp = new int[a.length() + 1][b.length() + 1];
    for (int i = 0; i <= a.length(); i++) dp[i][0] = i;     // delete everything
    for (int j = 0; j <= b.length(); j++) dp[0][j] = j;     // insert everything
    for (int i = 1; i <= a.length(); i++)
        for (int j = 1; j <= b.length(); j++) {
            int replace = dp[i - 1][j - 1] + (a.charAt(i - 1) == b.charAt(j - 1) ? 0 : 1);
            dp[i][j] = Math.min(replace, 1 + Math.min(dp[i - 1][j], dp[i][j - 1]));
        }
    return dp[a.length()][b.length()];
}
```

**Common mistake:** not filling the first row and column.

## 🏋️ Exercises

**Exercise 1.** Number of paths from the top-left to the bottom-right of an `r × c` grid, moving only right or down.

<details markdown="1">
<summary>Show solution</summary>

```java
static int paths(int r, int c) {
    int[] row = new int[c];
    Arrays.fill(row, 1);
    for (int i = 1; i < r; i++)
        for (int j = 1; j < c; j++) row[j] += row[j - 1];
    return row[c - 1];
}
```

</details>

**Exercise 2.** Can the string be cut into words from a dictionary?

<details markdown="1">
<summary>Show solution</summary>

```java
static boolean wordBreak(String s, Set<String> dict) {
    boolean[] ok = new boolean[s.length() + 1];
    ok[0] = true;
    for (int end = 1; end <= s.length(); end++)
        for (int start = 0; start < end && !ok[end]; start++)
            ok[end] = ok[start] && dict.contains(s.substring(start, end));
    return ok[s.length()];
}
```

</details>

**Exercise 3.** Longest strictly increasing subsequence (length only).

<details markdown="1">
<summary>Show solution</summary>

```java
static int lis(int[] a) {
    int[] dp = new int[a.length];                  // dp[i] = best length ending at i
    int best = 0;
    for (int i = 0; i < a.length; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
```

</details>
