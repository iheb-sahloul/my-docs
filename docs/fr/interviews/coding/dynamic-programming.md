# Programmation dynamique

**En mots simples :** résoudre les petits problèmes une seule fois, noter les réponses, et construire les grandes réponses à partir d'elles.

**Dans la vraie vie :** vous savez que 1+1+1+1+1 = 5. Ajoutez « +1 » : vous dites 6 aussitôt, car vous avez gardé le 5.

**À utiliser quand** vous entendez : « combien de façons », « coût minimal », « plus long… », et que la récursion simple refait le même travail.

## La recette

### Programmation dynamique {#dynamic-programming}

**Reconnaissez-la quand** la question est « combien de façons », « coût minimal/maximal », « plus longue/courte
sous-séquence », « peut-on atteindre », et que la récursion brute **recalcule les mêmes sous-problèmes**.

**Recette :**

1. **État** : que signifie `dp[i]` (ou `dp[i][j]`), en une phrase ?
2. **Transition** : comment `dp[i]` se construit-il à partir d'états plus petits ?
3. **Cas de base** et emplacement de la **réponse**.
4. **Ordre** : remplir pour que les dépendances soient prêtes ; puis voir si seules la dernière ligne/les dernières
   valeurs servent (mémoire O(1) ou O(n)).

Commencez par la récursion + mémo (top-down) si c'est plus simple à expliquer, puis passez à une table (bottom-up).

**Exemple résolu : house robber (1D).** Somme max sans prendre deux maisons adjacentes.
`dp[i] = max(dp[i-1], dp[i-2] + a[i])`.

```java
int rob(int[] a) {
    int prev2 = 0, prev1 = 0;                   // dp[i-2], dp[i-1]
    for (int x : a) {
        int cur = Math.max(prev1, prev2 + x);   // sauter cette maison, ou la prendre
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
// [2,7,9,3,1] -> 12 (2 + 9 + 1). O(n) en temps, O(1) en mémoire
```

**Exemple résolu : plus longue sous-séquence commune (2D).** `dp[i][j]` = LCS des `i` premiers caractères de `a` et
des `j` premiers de `b`.

```java
int lcs(String a, String b) {
    int[][] dp = new int[a.length() + 1][b.length() + 1];   // ligne/colonne 0 = préfixe vide
    for (int i = 1; i <= a.length(); i++)
        for (int j = 1; j <= b.length(); j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1)
                    ? dp[i - 1][j - 1] + 1
                    : Math.max(dp[i - 1][j], dp[i][j - 1]);
    return dp[a.length()][b.length()];
}
// "abcde", "ace" -> 3. O(n · m)
```

**Version top-down** de la même idée, quand la récursion est l'explication naturelle :

```java
Map<Integer, Long> memo = new HashMap<>();
long climbStairs(int n) {                       // façons de monter n marches par 1 ou 2
    if (n <= 1) return 1;
    Long cached = memo.get(n);
    if (cached != null) return cached;
    long ways = climbStairs(n - 1) + climbStairs(n - 2);
    memo.put(n, ways);
    return ways;
}
```

**Pièges :** `computeIfAbsent` avec une lambda récursive sur une `HashMap` lève `ConcurrentModificationException`
(utilisez get/put comme ci-dessus) ; un off-by-one entre « les i premiers éléments » et « l'indice i » ;
`Integer.MAX_VALUE + 1` comme infini déborde.

**Pour aller plus loin :** climbing stairs, maximum subarray (Kadane), longest increasing subsequence, word break, edit
distance, unique paths, sac à dos 0/1.

#### Q46. 🟡 Qu'est-ce que la programmation dynamique, et comment repérer un problème de DP ? {#dynamic-programming-spot-dp-problem}
**Réponse :** La DP s'applique quand un problème a des **sous-problèmes qui se recouvrent** et une **sous-structure
optimale** : la meilleure réponse se construit à partir des meilleures réponses à des versions plus petites, et ces
mêmes versions reviennent sans cesse. Signaux : « nombre de façons », « coût minimal », « plus longue/courte ...
sous-séquence », des choix à chaque étape. Méthode : définissez l'**état** (ce que signifie `dp[i]`), la
**transition** (comment `dp[i]` découle d'états plus petits) et les **cas de base**. Commencez par une récursion avec
mémoïsation (top-down), puis passez à un tableau (bottom-up) et réduisez souvent l'espace à quelques variables.

**Exemple :**

```java
// Nombre minimal de pièces pour un montant ; dp[a] = minimum de pièces pour le montant a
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

**Pourquoi c'est un piège :** un algorithme glouton « prendre d'abord la plus grosse pièce » passe sur `{1, 5, 10}` et
échoue sur `{1, 3, 4}` pour un montant de 6 (le glouton donne 3 pièces, l'optimum est 2). Testez toujours une idée
gloutonne contre un contre-exemple.

## Sac à dos

#### Q47. 🟡 Quels objets donnent le plus de valeur sans dépasser la limite de poids ? {#knapsack-zero-one}
**Réponse :** Un sac porte 4 kg ; chaque objet a un poids et une valeur, on le prend ou non (**sac à dos 0/1**). `best[c]` est la meilleure valeur avec la place `c`. Pour chaque objet, mettez à jour la place de haut en bas pour ne l'utiliser qu'une fois. O(objets × capacité). Le glouton par valeur au kilo échoue ici.

```java
static int knapsack(int[] weight, int[] value, int capacity) {
    int[] best = new int[capacity + 1];                  // best[c] = best value with room c
    for (int i = 0; i < weight.length; i++)
        for (int c = capacity; c >= weight[i]; c--)      // backwards: each item used once
            best[c] = Math.max(best[c], best[c - weight[i]] + value[i]);
    return best[capacity];
}
```

**Erreur fréquente :** parcourir la capacité en montant, ce qui réutilise le même objet.

## Distance d'édition

#### Q48. 🔴 Combien de changements transforment un mot en un autre ? {#edit-distance-levenshtein}
**Réponse :** Changements permis : insérer, supprimer, remplacer (les correcteurs orthographiques s'en servent). `dp[i][j]` est le coût pour les `i` premières lettres de `a` et les `j` de `b` : prendre le moins cher entre remplacer (gratuit si les lettres sont égales), supprimer ou insérer. O(n·m).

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

**Erreur fréquente :** ne pas remplir la première ligne et la première colonne.

## 🏋️ Exercices

**Exercice 1.** Nombre de chemins du coin haut gauche au coin bas droit d'une grille `r × c`, en allant seulement à droite ou en bas.

<details markdown="1">
<summary>Voir la solution</summary>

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

**Exercice 2.** La chaîne peut-elle être découpée en mots d'un dictionnaire ?

<details markdown="1">
<summary>Voir la solution</summary>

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

**Exercice 3.** Plus longue sous-séquence strictement croissante (longueur seulement).

<details markdown="1">
<summary>Voir la solution</summary>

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
