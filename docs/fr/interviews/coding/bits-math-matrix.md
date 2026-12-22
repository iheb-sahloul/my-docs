# Bits, maths & matrices

**En mots simples :** un nombre est une rangée d'interrupteurs (**bits**). Une **matrice** est un tableau avec des lignes et des colonnes.

**Dans la vraie vie :** des droits utilisateur stockés comme des interrupteurs ; un tableur ; la rotation d'une photo.

**À utiliser quand** vous entendez : « chaque nombre apparaît deux fois sauf un », « sans mémoire en plus », « divisible », « premier », « grille », « pivoter ».

## Bits

#### Q49. 🟢 Quelles astuces sur les bits faut-il connaître ? {#bit-manipulation-tricks}
**Réponse :** `&` garde les bits à 1 des deux côtés, `|` d'au moins un, `^` d'un seul, `<<` décale à gauche. `x ^ x == 0` et `x ^ 0 == x` : un XOR de tout laisse la valeur sans paire. Un `int` peut contenir un ensemble de 32 drapeaux oui/non.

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

**Erreur fréquente :** parenthèses oubliées : `x & 1 == 0` signifie `x & (1 == 0)` et ne compile pas.

## Maths

#### Q50. 🟢 PGCD et nombres premiers : qu'attend-on ? {#gcd-primes-sieve}
**Réponse :** **PGCD** (Euclide) : remplacer la paire par (b, a mod b) jusqu'à b = 0. **n est-il premier ?** essayer les diviseurs jusqu'à √n. **Tous les premiers jusqu'à n :** le **crible** raye les multiples, O(n log log n).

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

**Erreur fréquente :** `d * d` qui déborde un `int`.

## Matrices

#### Q51. 🟡 Comment pivoter une matrice ou la lire en spirale ? {#matrix-rotate-spiral}
**Réponse :** **Rotation de 90° :** échanger par rapport à la diagonale, puis inverser chaque ligne. **Spirale :** garder quatre bords (haut, bas, gauche, droite), parcourir un côté, rentrer ce bord, recommencer.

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

**Erreur fréquente :** lire deux fois la ligne du milieu quand la matrice n'est pas carrée.

## 🏋️ Exercices

**Exercice 1.** Comptez les bits à 1 d'un `int`, sans `Integer.bitCount`.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int ones(int x) {
    int count = 0;
    while (x != 0) { x &= x - 1; count++; }        // removes the lowest 1
    return count;
}
```

</details>

**Exercice 2.** Transposez une matrice `lignes × colonnes`.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int[][] transpose(int[][] m) {
    int[][] t = new int[m[0].length][m.length];
    for (int r = 0; r < m.length; r++)
        for (int c = 0; c < m[0].length; c++) t[c][r] = m[r][c];
    return t;
}
```

</details>
