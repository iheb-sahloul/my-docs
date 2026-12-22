# Live coding & algorithmes

Ce module vous mène de zéro à prêt pour l'entretien. Lisez les pages dans l'ordre : chacune n'utilise que ce qui précède. En live coding, on demande rarement des algorithmes exotiques. Il faut transformer un problème en code propre et testé en parlant, choisir la bonne structure de données et annoncer son coût.

## Parcours d'apprentissage

| Étape | Page | Vous apprenez |
|---|---|---|
| 1 | [Bien démarrer](getting-started.md) | la méthode, Big-O, les outils Java, les tests |
| 2 | [Tableaux, chaînes & hachage](arrays-strings-hashing.md) | les bases et l'astuce du `HashMap` |
| 3 | [Deux pointeurs & fenêtres](two-pointers-windows.md) | deux pointeurs, fenêtre glissante, sommes préfixes |
| 4 | [Tri & recherche](sorting-searching.md) | tris, recherche dichotomique, quickselect |
| 5 | [Piles, files & listes](stacks-queues-lists.md) | ordre de traitement, listes chaînées |
| 6 | [Récursion & backtracking](recursion-backtracking.md) | récursion, sous-ensembles, permutations |
| 7 | [Arbres & tas](trees-heaps.md) | arbres, BST, tries, top K |
| 8 | [Graphes](graphs.md) | BFS, DFS, ordonnancement, union-find, Dijkstra |
| 9 | [Glouton & intervalles](greedy-intervals.md) | choix locaux, réservations |
| 10 | [Programmation dynamique](dynamic-programming.md) | réutiliser les réponses de sous-problèmes |
| 11 | [Bits, maths & matrices](bits-math-matrix.md) | XOR, nombres premiers, grilles |
| 12 | [Conception & concurrence](design-concurrency.md) | construire une classe, les threads |
| 13 | [Streams](streams.md) | exercices sur les streams Java |
| 14 | [Problèmes concrets](real-world-problems.md) | réservations, fichiers énormes |
| 15 | [Revue de code & take-home](review-take-home.md) | revue, refactoring, exercices maison |
| 16 | [Exercices front-end](frontend-exercises.md) | tâches React et Angular |
| 17 | [Exercices SQL](sql-exercises.md) | requêtes demandées en direct |

Les katas TDD classiques sont dans [Patterns de code & katas](../../notes/coding-patterns.md).

## Quel pattern ?

| L'énoncé dit… | Essayez |
|---|---|
| « trouver une paire / compter les occurrences / déjà vu / doublons » | [Hachage](arrays-strings-hashing.md#hashing) |
| « tableau trié », « paire de somme », « en place », « palindrome » | [Deux pointeurs](two-pointers-windows.md#two-pointers) |
| « sous-tableau / sous-chaîne contiguë », « plus long / plus court / au plus K » | [Fenêtre glissante](two-pointers-windows.md#sliding-window) |
| « sous-tableau de somme K » (avec négatifs) | [Sommes préfixes + hachage](arrays-strings-hashing.md#hashing) |
| « cycle dans une liste chaînée », « milieu de la liste » | [Pointeurs lent & rapide](two-pointers-windows.md#fast-slow-pointers) |
| « trié », « le plus petit X tel que… », « le plus grand X tel que… » | [Recherche dichotomique](sorting-searching.md#binary-search) |
| « parenthèses équilibrées », « prochain plus grand / plus petit », « annuler » | [Pile / pile monotone](stacks-queues-lists.md#stack-monotonic-stack) |
| « intervalles », « réunions », « réservations », « chevauchement » | [Intervalles](greedy-intervals.md#intervals) |
| « top K », « K plus proches », « K-ième plus grand », « fusionner K listes triées » | [Tas](trees-heaps.md#heap-top-k) |
| « grille », « îles », « plus court chemin (non pondéré) », « dépendances » | [BFS / DFS / tri topologique](graphs.md#bfs-dfs-graphs-grids) |
| « toutes les combinaisons / permutations / sous-ensembles », « générer chaque… » | [Backtracking](recursion-backtracking.md#backtracking) |
| « nombre de façons », « coût min / max », « plus longue sous-séquence » | [Programmation dynamique](dynamic-programming.md#dynamic-programming) |
| « nombre minimal d'étapes / d'intervalles », le choix local semble sûr | [Glouton](greedy-intervals.md#greedy) |
| « inverser / fusionner / réordonner une liste » | [Listes chaînées](stacks-queues-lists.md#linked-lists) |
| « arbre », « profondeur », « chemin », « ABR », « niveau par niveau » | [Arbres](trees-heaps.md#trees) |

## Taille de l'entrée → complexité visée

Demandez **n** en premier : il indique quel pattern l'intervieweur attend.

| n | Cible | Patterns typiques |
|---|---|---|
| ≤ 10–12 | O(n!) / O(2ⁿ·n) | Backtracking sur permutations ou sous-ensembles |
| ≤ 20–25 | O(2ⁿ) | Sous-ensembles, DP sur bitmask |
| ≤ 500 | O(n³) | Triple boucle, DP sur intervalles |
| ≤ 5 000 | O(n²) | DP 2D, toutes les paires |
| ≤ 10⁶ | O(n log n) / O(n) | Tri + parcours, tas, hachage, deux pointeurs, fenêtre glissante |
| ≥ 10⁹ (plage de valeurs) | O(log n) | Recherche dichotomique, maths |

## 🎤 Quiz oral

Répondez à chacune **à voix haute en 2–3 minutes** sans regarder : contexte → options → décision → compromis. Ouvrez ensuite la question et notez-vous : **0** rien · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège. Sous 24/30, refaites les points faibles deux semaines plus tard.

1. [Q1. 🟢 Comment aborder un exercice de live coding ?](getting-started.md#approach-live-coding-exercise)
2. [Q66. 🔴 Étant donné les horaires de travail d'un praticien et ses rendez-vous existants, trouver les créneaux disponibles.](real-world-problems.md#given-practitioner-working-hours-existing)
3. [Q7. 🟢 Quand utiliser une table de hachage pour passer de O(n²) à O(n) ? Résolvez « two sum ».](arrays-strings-hashing.md#hash-map-turn-o-n2)
4. [Q18. 🟢 Que sont les patterns two pointers et sliding window ? Résolvez « plus longue sous-chaîne sans caractère répété ».](two-pointers-windows.md#two-pointer-sliding-window-patterns)
5. [Q38. 🟢 BFS ou DFS — quand utiliser chacun ? Résolvez « nombre d'îles ».](graphs.md#bfs-dfs-each-solve-number)
6. [Q4. 🟡 Quels pièges Java font perdre des points en live coding ?](getting-started.md#java-pitfalls-cost-candidates-points)
7. [Q46. 🟡 Qu'est-ce que la programmation dynamique, et comment repérer un problème de DP ?](dynamic-programming.md#dynamic-programming-spot-dp-problem)
8. [Q52. 🟡 Implémentez un cache LRU avec `get` et `put` en O(1).](design-concurrency.md#implement-lru-cache-o-1)
9. [Q54. 🔴 Concevez et codez une classe de rate limiter pour une seule instance de service.](design-concurrency.md#design-code-rate-limiter-class)
10. [S2. Votre solution passe les exemples, mais l'intervieweur dit qu'elle est trop lente pour la vraie taille d'entrée](two-pointers-windows.md#solution-passes-examples-but-interviewer)

## 📌 Cheat-sheet

### Processus

> **Pour commencer :** clarifier → exemples → force brute → plan → code → test → complexité, tout à voix haute.

- **Clarifier** — taille, vide/null, doublons, négatifs, trié ? *Demandez n d'abord, il fixe la complexité cible.*
- **Tester** — dérouler un exemple, puis vide, un seul élément, tous égaux, extrêmes.
- **Bloqué** — le dire, dérouler le cas qui échoue, énoncer l'invariant, revenir à la force brute.

### Patterns

> **Pour commencer :** associez la forme du problème à un pattern avant d'écrire du code.

- **Recherche/paires/comptages** — `HashMap`/`HashSet`, O(n).
- **Intervalle contigu** — fenêtre glissante ; **paires triées** — two pointers.
- **Réponse triée ou monotone** — dichotomie (modèle lower bound).
- **Plus court chemin, non pondéré** — BFS ; **composantes, cycles, backtracking** — DFS.
- **Top K, fusion de K, ordonnancement** — tas (`PriorityQueue`).
- **Nombre de façons/coût min/sous-séquence** — DP : état, transition, cas de base.
- **Intervalles** — trier par début, puis fusionner ; `TreeMap` pour les flux.

### Java

> **Pour commencer :** prenez la bonne collection et évitez les dépassements classiques.

- **Collections** — `ArrayDeque` (pile/file), `PriorityQueue`, `TreeMap` (floor/ceiling), `int[]` pour les compteurs.
- **Idiomes** — `merge`, `getOrDefault`, `computeIfAbsent`, `Integer.compare`, `StringBuilder`.
- **Pièges** — dépassement d'`int`, `Integer ==`, comparateurs `a - b`, profondeur de récursion, `Arrays.asList` de taille fixe.
- **Créneaux libres** — triez les rendez-vous par début, parcourez depuis le début des horaires et émettez chaque trou `>=` durée du créneau ; bornez aux horaires. *O(n log n) ; demandez pour les fuseaux, chevauchements et adjacences.*
