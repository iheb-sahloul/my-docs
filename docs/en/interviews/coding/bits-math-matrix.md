# Bits, maths & matrices

**In plain words:** a number is a row of switches (**bits**). A **matrix** is a table with rows and columns.

**Real life:** user permissions stored as on/off switches; a spreadsheet; rotating a photo.

**Use it when** you hear: "every number appears twice except one", "without extra memory", "divisible", "prime", "grid", "rotate".

## Bits

#### Q49. 🟢 Which bit tricks should you know? {#bit-manipulation-tricks}
**Answer:** `&` keeps bits set in both, `|` in either, `^` in exactly one, `<<` shifts left. `x ^ x == 0` and `x ^ 0 == x`, so XOR-ing everything leaves the value that has no pair. An `int` can hold a set of up to 32 yes/no flags.

```java
static boolean isOdd(int x)          { return (x & 1) != 0; }
static boolean has(int mask, int i)  { return (mask & (1 << i)) != 0; }
static int add(int mask, int i)      { return mask | (1 << i); }
static int remove(int mask, int i)   { return mask & ~(1 << i); }
static boolean isPowerOfTwo(int x)   { return x > 0 && (x & (x - 1)) == 0; }

static int single(int[] a) {                       // every value appears twice except one
    int r = 0;
    for (int x : a) r ^= x;                        // x ^ x == 0
    return r;
}
```

**Common mistake:** missing brackets: `x & 1 == 0` means `x & (1 == 0)` and does not compile.

## Maths

#### Q50. 🟢 GCD and prime numbers: what is expected? {#gcd-primes-sieve}
**Answer:** **GCD** (Euclid): replace the pair by (b, a mod b) until b is 0. **Is n prime?** try divisors up to √n. **All primes up to n:** the **sieve** crosses out multiples, O(n log log n).

```java
static int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int d = 2; (long) d * d <= n; d++)
        if (n % d == 0) return false;
    return true;
}

static List<Integer> primesUpTo(int n) {           // sieve of Eratosthenes
    boolean[] composite = new boolean[n + 1];
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= n; i++) {
        if (composite[i]) continue;
        primes.add(i);
        for (long j = (long) i * i; j <= n; j += i) composite[(int) j] = true;
    }
    return primes;
}
```

**Common mistake:** `d * d` overflowing an `int`.

## Matrices

#### Q51. 🟡 How do you rotate a matrix or read it in a spiral? {#matrix-rotate-spiral}
**Answer:** **Rotate 90°:** swap across the diagonal, then reverse each row. **Spiral:** keep four borders (top, bottom, left, right), walk one side, move that border inwards, repeat.

```java
static void rotate90(int[][] m) {                  // square matrix, clockwise, in place
    int n = m.length;
    for (int r = 0; r < n; r++)
        for (int c = r + 1; c < n; c++) { int t = m[r][c]; m[r][c] = m[c][r]; m[c][r] = t; }
    for (int[] row : m)
        for (int i = 0, j = n - 1; i < j; i++, j--) { int t = row[i]; row[i] = row[j]; row[j] = t; }
}

static List<Integer> spiral(int[][] m) {
    List<Integer> out = new ArrayList<>();
    int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; c++) out.add(m[top][c]);
        top++;
        for (int r = top; r <= bottom; r++) out.add(m[r][right]);
        right--;
        if (top <= bottom) { for (int c = right; c >= left; c--) out.add(m[bottom][c]); bottom--; }
        if (left <= right) { for (int r = bottom; r >= top; r--) out.add(m[r][left]); left++; }
    }
    return out;
}
```

**Common mistake:** reading the same middle row twice when the matrix is not square.

## 🏋️ Exercises

**Exercise 1.** Count the bits set to 1 in an `int`, without `Integer.bitCount`.

<details markdown="1">
<summary>Show solution</summary>

```java
static int ones(int x) {
    int count = 0;
    while (x != 0) { x &= x - 1; count++; }        // removes the lowest 1
    return count;
}
```

</details>

**Exercise 2.** Transpose a `rows × cols` matrix.

<details markdown="1">
<summary>Show solution</summary>

```java
static int[][] transpose(int[][] m) {
    int[][] t = new int[m[0].length][m.length];
    for (int r = 0; r < m.length; r++)
        for (int c = 0; c < m[0].length; c++) t[c][r] = m[r][c];
    return t;
}
```

</details>
