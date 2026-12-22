# Bien démarrer

**En mots simples :** un problème d'entretien est une petite énigme. L'intervieweur regarde *comment* vous la résolvez : suivez toujours les mêmes étapes et dites-les à voix haute.

**Dans la vraie vie :** un bon plombier demande ce qui est cassé, regarde, explique son plan, répare, puis ouvre le robinet pour vérifier.

## La méthode

#### Q1. 🟢 Comment aborder un exercice de live coding ? {#approach-live-coding-exercise}
**Réponse :** Suivez un processus visible, car l'intervieweur l'évalue autant que le résultat.

1. **Clarifier** (2–3 min) : reformulez le problème, demandez la taille de l'entrée, les entrées vides ou nulles, les
   doublons, les nombres négatifs, si c'est trié, et la sortie attendue pour un exemple.
2. **Exemples** : écrivez deux ou trois petits cas, dont un cas limite.
3. **Force brute d'abord** : énoncez-la à voix haute avec sa complexité, puis améliorez si besoin.
4. **Planifiez** la meilleure approche en une ou deux phrases avant de taper.
5. **Codez** avec des noms clairs et de petites méthodes utilitaires ; parlez en tapant.
6. **Testez** en déroulant vos exemples à la main, puis les cas limites ; corrigez les bugs calmement.
7. **Analysez** la complexité en temps et en espace, et dites ce que vous feriez avec plus de temps.

**Exemple :**

```text
"Donc l'entrée est un tableau non trié d'au plus 10^5 entiers, éventuellement négatifs, et je renvoie
les indices de deux nombres dont la somme vaut target, avec exactement une réponse garantie ? La force
brute teste O(n²) paires ; avec une HashMap valeur → indice je le fais en une passe, O(n) en temps et
O(n) en espace. Je code ça."
```

## Big-O

**En mots simples :** le Big-O répond à une question : *si l'entrée devient 10 fois plus grande, de combien mon code ralentit-il ?* Chercher un nom dans une liste papier, ligne par ligne, c'est O(n). Ouvrir un annuaire au milieu puis couper en deux, c'est O(log n).

#### Q2. 🟢 Comment expliquer le Big-O, et quelles complexités faut-il connaître par cœur ? {#big-o-complexities-know-heart}
**Réponse :** Le Big-O décrit comment le temps ou la mémoire **croît avec la taille de l'entrée** dans le pire cas, en
ignorant les constantes. À connaître : O(1) recherche dans une table de hachage et accès par indice ; O(log n)
recherche dichotomique et opérations d'arbre équilibré (`TreeMap`) ; O(n) une passe ; O(n log n) tri par comparaison
(`List.sort`, `Arrays.sort` sur des objets) ; O(n²) boucles imbriquées sur la même entrée ; O(2ⁿ) tous les
sous-ensembles. Traduisez en taille d'entrée : pour n = 10⁵, O(n²) fait 10¹⁰ opérations, trop lent ; O(n log n) environ
1,7 million, instantané. Donnez aussi la complexité en **espace** et les coûts amortis (`ArrayList.add` est en O(1)
amorti).

**Exemple :**

```text
n = 1 000 000
O(n)        1e6 ops    ✅ ~ms
O(n log n)  2e7 ops    ✅
O(n²)       1e12 ops   ⛔ des heures
```

**Règles de calcul :** instructions en séquence, on **additionne** puis on garde le terme dominant (O(n) + O(n²) = O(n²)) ; boucles imbriquées, on **multiplie** (n × m) ; diviser le problème par 2 à chaque étape, O(log n) ; récursion, (nombre d'appels) × (travail par appel), et l'espace est la **profondeur** maximale de la pile. Exemples : `HashMap.get` et `tab[i]` en O(1), `TreeMap.get` et la dichotomie en O(log n), `ArrayList.contains` en O(n), `List.sort` en O(n log n), Fibonacci naïf et les sous-ensembles en O(2ⁿ).

Trois solutions au problème « doublons », trois compromis (voir Q8) : deux boucles imbriquées en O(n²) temps et O(1) espace ; un `HashSet` en O(n) temps et O(n) espace (on échange de la mémoire contre du temps) ; un tri puis comparaison des voisins en O(n log n), mais on modifie le tableau. La bonne réponse dépend de la mémoire disponible, du droit de modifier l'entrée et de la taille de n.

**Pourquoi c'est un piège :** les appels cachés : `list.contains` dans une boucle = O(n²) ; `String +=` dans une boucle = O(n²) (copies), d'où `StringBuilder`. Fibonacci mémoïsé est O(n) en temps **et** en espace (tableau plus pile). Le O(1) de `HashMap` suppose un bon `hashCode` ; avec beaucoup de collisions, O(log n) (buckets en arbre).

## Les outils Java

#### Q3. 🟢 Quelles structures de données Java utiliser dans les exercices de code ? {#java-data-structures-coding-exercises}
**Réponse :** `HashMap`/`HashSet` pour la recherche en O(1), le comptage et la déduplication ; `ArrayList` pour les
listes indexées ; `ArrayDeque` comme pile (`push`/`pop`) et comme file (`offer`/`poll`) ; `PriorityQueue` comme tas
min (passez `Comparator.reverseOrder()` pour un tas max) ; `TreeMap`/`TreeSet` pour l'ordre trié et les requêtes
floor/ceiling ; `int[]`/`boolean[]` pour les compteurs de taille fixe et les drapeaux de visite (plus rapides que les
collections de types boxés) ; `StringBuilder` pour construire des chaînes en boucle. Connaissez les méthodes pratiques :
`getOrDefault`, `merge`, `computeIfAbsent`, `Arrays.fill`, `Collections.swap`.

**Exemple :**

```java
Map<Character, Integer> freq = new HashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);

Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
```

| Besoin | Utiliser | Notes |
|---|---|---|
| Recherche, comptage, dédoublonnage | `HashMap`, `HashSet` | `merge(k, 1, Integer::sum)`, `getOrDefault`, `computeIfAbsent` |
| Pile et file | `ArrayDeque` | `push/pop/peek` (pile), `offer/poll/peek` (file) ; pas de `null` |
| Tas min/max | `PriorityQueue` | `new PriorityQueue<>(Comparator.reverseOrder())` pour un max |
| Clés triées, floor/ceiling | `TreeMap`, `TreeSet` | `floorKey`, `ceilingKey`, `headMap`, `pollFirst` |
| Ordre d'insertion / LRU | `LinkedHashMap` | `accessOrder = true` + `removeEldestEntry` |
| Comptage sur un petit alphabet | `int[26]`, `int[128]` | `count[c - 'a']++`, plus rapide qu'une map |
| Construction de chaînes | `StringBuilder` | `reverse()`, `setLength(0)`, `deleteCharAt` |
| Tri | `Arrays.sort`, `List.sort` | Comparateurs : `comparingInt(...).thenComparing(...)` |
| Collections séquencées Java 21 | `getFirst()`, `getLast()`, `removeLast()`, `reversed()` | Sur `List`, `Deque`, `LinkedHashMap` |
| Grands nombres | `long`, `Math.addExact`, `BigInteger` | Le débordement est une relance classique |

Fonctionnement interne et complexités des collections : [Java Q38](../java-core-jvm.md#arraylist-linkedlist-hashmap-treemap-linkedhashmap).

**Pièges :** `Integer == Integer` au-delà de 127 ; les comparateurs `(a, b) -> a - b` débordent ; `Arrays.asList` est
de taille fixe ; `List.of` est immuable et refuse `null` ; `char + int` donne un `int` ; `s.split(".")` exige
`"\\."` ; profondeur de récursion d'environ 10⁴ frames par défaut.

#### Q4. 🟡 Quels pièges Java font perdre des points en live coding ? {#java-pitfalls-cost-candidates-points}
**Réponse :** Le **dépassement d'entier** (`(lo + hi) / 2`, sommes de grands entiers : utilisez `long`) ; comparer
des nombres boxés avec `==` (`Integer` au-delà de 127, voir [Java Q4](../java-core-jvm.md#autoboxing-trap-integer)) ; un comparateur écrit
`a - b`, qui déborde (utilisez `Integer.compare`) ; la concaténation de chaînes en boucle (O(n²) ; utilisez
`StringBuilder`) ; modifier une collection pendant un parcours for-each ; `Arrays.asList` qui renvoie une liste de
taille fixe ; la profondeur de récursion sur de grandes entrées ; oublier l'entrée vide ; et l'arithmétique sur `char`
(`c - 'a'` est correct, `c + 1` est un `int`).

**Exemple :**

```java
// ⛔ déborde pour de grandes valeurs de signes opposés
list.sort((a, b) -> a - b);
// ✅
list.sort(Integer::compare);
```

**Pourquoi c'est un piège :** l'algorithme est juste et le cas de test passe ; l'intervieweur demande alors « et si les
valeurs sont proches de `Integer.MAX_VALUE` ? », et le bug est dans la ligne à laquelle vous n'avez pas pensé.

## Tester

#### Q5. 🟡 Comment tester votre code pendant l'entretien ? {#test-code-during-interview}
**Réponse :** Ne vous contentez pas de « ça a l'air bon ». Déroulez un exemple normal ligne par ligne en suivant les
variables à voix haute. Puis passez les cas limites : entrée vide, un seul élément, tous les éléments égaux, réponse en
première ou dernière position, nombres négatifs, et la plus grande entrée pour la performance. Si l'environnement
permet d'exécuter le code, écrivez un petit `main` ou quelques assertions façon JUnit. Quand vous trouvez un bug,
expliquez la cause avant de corriger : c'est ce réflexe de débogage que l'intervieweur cherche.

**Exemple :**

```java
assert lengthOfLongestSubstring("") == 0;
assert lengthOfLongestSubstring("bbbb") == 1;
assert lengthOfLongestSubstring("abba") == 2;      // détecte le bug « left recule »
```

**Pourquoi c'est un piège :** la plupart des exercices ratés ne viennent pas d'un mauvais algorithme mais de cas limites
non testés que le candidat aurait trouvés en une minute.

## Plan d'entraînement

**Format :** 25 minutes par problème, à voix haute, chrono lancé. Bloqué après 10 minutes : écrivez la force brute et
passez à la suite ; puis relisez le pattern ci-dessus et refaites le problème le lendemain.

| Semaine | Patterns | Problèmes |
|---|---|---|
| 1 | Hachage, deux pointeurs, fenêtre glissante | Two sum, group anagrams, 3-sum, longest substring without repeats, min window |
| 2 | Dichotomie, pile, intervalles | Search rotated array, ship within D days, valid brackets, daily temperatures, merge intervals |
| 3 | Tas, BFS/DFS, tri topologique | Top K frequent, merge K lists, islands, rotting oranges, course schedule |
| 4 | Backtracking, DP, glouton | Subsets, combination sum, coin change, LCS, house robber, jump game |
| Katas | Un par session, en TDD, un commit à chaque vert | FizzBuzz → String Calculator → Romains → Bowling → Jeu de la vie → Gilded Rose → Compte bancaire |

**Avant l'entretien :** refaites de mémoire un problème par pattern, et un kata de bout en bout avec ses tests.

## 🎯 Scénarios réels

### S1. Vous êtes bloqué à mi-parcours, et l'intervieweur se tait {#stuck-halfway-problem-interviewer-silent}
- **Symptômes :** Votre approche échoue sur un exemple, il reste dix minutes, et vous ne voyez pas la correction.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le silence est le pire signal pour l'intervieweur ; il ne peut ni aider ni valoriser un raisonnement
  qu'il n'entend pas. La cause habituelle est une hypothèse fausse sur l'entrée ou un invariant manquant.
- **Exemple :**

  ```text
  "Ma fenêtre casse sur 'abba' parce que left recule quand je vois le second 'a'.
   L'invariant devrait être : left ne fait qu'augmenter. Donc left = max(left, last[c] + 1)."
  ```

- **Résolution :** Dites où vous en êtes, revenez à l'exemple qui échoue et déroulez-le à voix haute, énoncez
  l'invariant attendu. Si vous restez bloqué, proposez de faire fonctionner d'abord la force brute, puis d'optimiser.
  Acceptez les indices avec aisance : bien utiliser un indice est un signal positif.
- **Prévention :** Entraînez-vous à voix haute avec un chronomètre, énoncez toujours les invariants des fenêtres et
  des pointeurs, et gardez une solution de force brute en réserve.

</details>
