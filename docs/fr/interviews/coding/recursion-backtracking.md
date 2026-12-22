# Récursion & backtracking

**En mots simples :** la récursion est une fonction qui résout une version plus petite du même problème. Il lui faut un **cas de base** (quand s'arrêter) et un **pas plus petit**. Le backtracking est une récursion qui tente un choix, regarde plus loin, puis l'annule.

**Dans la vraie vie :** pour compter les gens d'une file, demandez à la personne devant « combien sont devant vous ? » et ajoutez un. Le backtracking, c'est un labyrinthe : on avance, on bute sur un mur, on recule, on essaie un autre chemin.

**À utiliser quand** vous entendez : « toutes les combinaisons », « toutes les permutations », « générer chaque… », et que n est petit (environ 20 au plus).

## Récursion

#### Q31. 🟢 Écrivez factorielle et Fibonacci (naïf, mémoïsé, itératif), puis la puissance rapide. {#recursion-factorial-fibonacci-fast-power}
**Réponse :** Fibonacci naïf recalcule les mêmes sous-problèmes : O(2ⁿ) en temps. La **mémoïsation** le ramène à O(n) en temps et O(n) en mémoire (tableau plus pile) ; la version **itérative** à O(n) en temps et O(1) en mémoire. La **puissance rapide** divise l'exposant par 2 à chaque appel : O(log n). C'est le chemin naturel vers la programmation dynamique (voir Q46).

**Exemple :**

```java
static long factorial(int n) {
    if (n < 0) throw new IllegalArgumentException("n < 0");
    return n <= 1 ? 1 : n * factorial(n - 1);    // déborde au-delà de 20! : passer à BigInteger
}

static long fibNaive(int n) { return n < 2 ? n : fibNaive(n - 1) + fibNaive(n - 2); }  // O(2ⁿ) : recalcule tout

static long fibMemo(int n) { return fibMemo(n, new long[n + 1]); }
private static long fibMemo(int n, long[] memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);  // O(n) temps, O(n) mémoire
}

static long fibIter(int n) {
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }
    return a;                                     // O(n) temps, O(1) mémoire
}

static long power(long x, int n) {                // x^n en O(log n), n >= 0
    if (n == 0) return 1;
    long half = power(x, n / 2);
    return n % 2 == 0 ? half * half : half * half * x;
}
```

**Pourquoi c'est un piège :** une récursion trop profonde provoque une `StackOverflowError` ; Java n'optimise pas la récursion terminale, d'où la version itérative.

## Backtracking : sous-ensembles, permutations, combinaisons

### Backtracking {#backtracking}

**Reconnaissez-le quand** il faut **générer toutes** les combinaisons, permutations, sous-ensembles ou placements
(N reines, sudoku), et que n est petit.

**Modèle : choisir → explorer → annuler.**

```java
void backtrack(State state, List<Result> out) {
    if (isComplete(state)) { out.add(snapshot(state)); return; }
    for (Choice c : choices(state)) {
        if (!allowed(state, c)) continue;   // élaguer tôt
        apply(state, c);                     // choisir
        backtrack(state, out);               // explorer
        undo(state, c);                      // annuler
    }
}
```

**Exemple résolu : sous-ensembles.**

```java
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> out = new ArrayList<>();
    collect(nums, 0, new ArrayList<>(), out);
    return out;
}

void collect(int[] nums, int start, List<Integer> current, List<List<Integer>> out) {
    out.add(new ArrayList<>(current));                   // copie ! current continue de changer
    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);
        collect(nums, i + 1, current, out);
        current.removeLast();
    }
}
// [1,2,3] -> [], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]. O(2ⁿ · n)
```

**Exemple résolu : permutations.**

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

**Exemple résolu : combination sum** (réutilisation autorisée, candidats triés pour pouvoir s'arrêter tôt).

```java
void combine(int[] sortedCandidates, int start, int remaining, List<Integer> current, List<List<Integer>> out) {
    if (remaining == 0) { out.add(new ArrayList<>(current)); return; }
    for (int i = start; i < sortedCandidates.length && sortedCandidates[i] <= remaining; i++) {   // élagage
        current.add(sortedCandidates[i]);
        combine(sortedCandidates, i, remaining - sortedCandidates[i], current, out);                // i, pas i+1 : réutilisation
        current.removeLast();
    }
}
```

**Pièges :** ajouter `current` au lieu d'une copie (tous les résultats finissent identiques et vides) ; oublier
d'annuler ; doublons dans l'entrée (triez, puis `if (i > start && a[i] == a[i - 1]) continue`).

**Pour aller plus loin :** letter combinations of a phone number, generate parentheses, word search, N-queens, palindrome
partitioning.

## 🏋️ Exercices

**Exercice 1.** Générez toutes les combinaisons valides de `n` paires de parenthèses.

<details markdown="1">
<summary>Voir la solution</summary>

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

**Exercice 2.** Inversez une chaîne avec la récursion.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static String reverse(String s) {
    return s.isEmpty() ? "" : reverse(s.substring(1)) + s.charAt(0);
}
```

</details>
