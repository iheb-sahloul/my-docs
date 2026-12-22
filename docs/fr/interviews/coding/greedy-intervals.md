# Glouton & intervalles

**En mots simples :** un algorithme **glouton** prend ce qui semble le meilleur maintenant et ne revient jamais dessus. Un **intervalle** est une plage comme 10h00–11h00.

**Dans la vraie vie :** rendre la monnaie avec les plus grosses pièces d'abord ; remplir l'agenda d'un médecin avec le plus de visites possible.

**À utiliser quand** vous entendez : « nombre maximal de… », « nombre minimal de salles », « chevauchement », « réservations ».

## Le glouton est-il correct ?

Le glouton est rapide mais souvent faux. Avant de le coder : **(1)** essayez de le casser avec un petit exemple (pièces `{1,3,4}`, montant 6 : le glouton donne 3 pièces, le mieux est 2) ; **(2)** expliquez pourquoi remplacer votre choix par un autre ne pourrait jamais aider. Sinon, utilisez la [programmation dynamique](dynamic-programming.md).

### Glouton {#greedy}

**Reconnaissez-le quand** on peut prouver qu'un choix local ne nuit jamais (« prendre l'intervalle qui finit en
premier », « aller le plus loin possible »). Si vous ne savez pas justifier pourquoi, c'est probablement de la DP.

**Exemple résolu : jump game.** Peut-on atteindre le dernier indice (chaque valeur = longueur de saut max) ?

```java
boolean canJump(int[] nums) {
    int reach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > reach) return false;            // bloqué avant i
        reach = Math.max(reach, i + nums[i]);
    }
    return true;
}
// [2,3,1,1,4] -> true, [3,2,1,0,4] -> false. O(n)
```

**Exemple résolu : nombre max d'intervalles disjoints** (ordonnancement d'intervalles). Triez par **fin**, prenez
chaque intervalle qui commence après la fin du dernier retenu.

```java
int maxNonOverlapping(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(iv -> iv[1]));
    int count = 0, lastEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals)
        if (iv[0] >= lastEnd) { count++; lastEnd = iv[1]; }
    return count;
}
// Finir en premier laisse le plus de place au reste : argument d'échange
```

**Pièges :** trier par début au lieu de fin pour l'ordonnancement d'intervalles ; le rendu de monnaie n'est **pas**
glouton pour des pièces arbitraires (`[1,3,4]`, 6 → le glouton donne 4+1+1, l'optimum est 3+3).

**Pour aller plus loin :** best time to buy and sell stock, gas station, partition labels, assign cookies, minimum arrows
to burst balloons.

## Intervalles

### Intervalles {#intervals}

**Reconnaissez-les quand** vous voyez des plages `[début, fin]` : réunions, réservations, créneaux. **Triez par
début** d'abord, presque toujours.

**Exemple résolu : nombre minimal de salles de réunion.** Tri par début ; un tas-min contient les heures de fin des
salles occupées.

```java
int minRooms(int[][] meetings) {
    Arrays.sort(meetings, Comparator.comparingInt(m -> m[0]));
    PriorityQueue<Integer> ends = new PriorityQueue<>();
    for (int[] m : meetings) {
        if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();   // réutiliser la salle qui se libère en premier
        ends.offer(m[1]);
    }
    return ends.size();
}
// [[0,30],[5,10],[15,20]] -> 2
```

**Test de chevauchement** de deux intervalles semi-ouverts `[a1, a2)` et `[b1, b2)` : `a1 < b2 && b1 < a2`.

**Pièges :** clarifiez **fermé ou semi-ouvert** (`[1,2]` touche-t-il `[2,3]` ?) ; le comparateur `a[0] - b[0]` déborde
(utilisez `Integer.compare` / `comparingInt`) ; modifier le tableau d'entrée alors que l'appelant en a encore besoin.

**Pour aller plus loin :** insert interval, non-overlapping intervals (glouton), interval list intersections, employee
free time, créneaux libres dans un agenda ([Live coding Q66](real-world-problems.md#given-practitioner-working-hours-existing)).

#### Q42. 🔴 Fusionnez des intervalles qui se chevauchent ; comment la solution change-t-elle pour un flux d'intervalles ? {#merge-overlapping-intervals-solution-change}
**Réponse :** Pour une liste, **triez par début** (O(n log n)), puis parcourez : si l'intervalle suivant commence avant
ou à la fin courante, prolongez la fin ; sinon fermez l'intervalle courant et en commencez un nouveau. Pour un **flux**
(intervalles arrivant un par un, comme des réservations d'agenda), gardez les intervalles fusionnés dans une
`TreeMap<début, fin>` et, à chaque insertion, regardez `floorEntry` et les entrées suivantes pour fusionner en
O(log n + fusionnés). C'est un bon exemple de la relance qu'aiment les intervieweurs : « maintenant les données ne
tiennent plus dans un seul appel ».

**Exemple :**

```java
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(i -> i[0]));
    List<int[]> out = new ArrayList<>();
    for (int[] cur : intervals) {
        if (!out.isEmpty() && cur[0] <= out.getLast()[1])
            out.getLast()[1] = Math.max(out.getLast()[1], cur[1]);
        else out.add(cur);
    }
    return out.toArray(int[][]::new);
}
```

#### Q43. 🟡 Détecter des réservations qui se chevauchent. {#detect-overlapping-bookings}
**Réponse :** Deux plages horaires se chevauchent exactement quand `a.start < b.end && b.start < a.end`. Traitez les plages
comme **semi-ouvertes** `[début, fin)` pour que des rendez-vous consécutifs (10:00–10:30 et 10:30–11:00) n'entrent *pas* en
conflit ; cette seule décision cause la plupart des bugs d'écart d'un, dites-la à voix haute. Pour une nouvelle réservation
face à une liste existante, testez la condition contre chaque réservation, O(n), ou O(log n) si les réservations sont gardées
dans une `TreeMap<Instant, Booking>` indexée par début : regardez `floorEntry(start)` (la précédente doit finir avant `start`)
et `ceilingEntry(start)` (la suivante doit commencer à `end` ou après). Pour trouver *tous* les conflits d'un lot, **triez par
début et balayez** : gardez la fin la plus tardive vue jusque-là et signalez un conflit chaque fois que le début suivant lui
est antérieur. Temps O(n log n), espace supplémentaire O(1). Utilisez `Instant` ou `ZonedDateTime`, jamais `LocalDateTime` à
travers fuseaux horaires ou changements d'heure, et validez `start < end`. En production, le contrôle doit être imposé par la
base (contrainte d'exclusion, voir [Persistence Q44](../persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)), car une vérification en mémoire
est en concurrence avec les autres requêtes.

**Exemple :**

```java
record Booking(String id, Instant start, Instant end) {
    boolean overlaps(Booking o) { return start.isBefore(o.end) && o.start.isBefore(end); }
}

static List<Booking[]> conflicts(List<Booking> bookings) {
    List<Booking> sorted = bookings.stream().sorted(Comparator.comparing(Booking::start)).toList();
    List<Booking[]> result = new ArrayList<>();
    Booking latest = null;                                   // réservation dont la fin est la plus tardive
    for (Booking b : sorted) {
        if (latest != null && b.start().isBefore(latest.end())) result.add(new Booking[]{latest, b});
        if (latest == null || b.end().isAfter(latest.end())) latest = b;
    }
    return result;                                           // chaque réservation est comparée à celle qui va le plus loin
}
// A 10:00-11:00, B 10:30-10:45, C 10:50-11:30 : signale (A,B) et (A,C) ; B dans A n'est pas manqué.
```

**Pourquoi c'est un piège :** utiliser `<=` au lieu de `<` signale les créneaux consécutifs, un cas d'inclusion (une
réservation à l'intérieur d'une longue) est manqué si l'on ne compare que les voisines, et comparer des `LocalDateTime`
ignore les fuseaux horaires. Testez les trois formes : chevauchement partiel, inclusion et extrémités qui se touchent.

## Autres questions gloutonnes

#### Q44. 🟢 Valider une expression avec `{`, `}` et `*` (joker) équilibrés. {#balanced-braces-with-wildcard-star}
**Réponse :** Une pile seule échoue car `*` peut valoir `{`, `}` ou rien. Suivre **l'intervalle des nombres d'ouvertures possibles** : `lo` (minimum si chaque `*` ferme) et `hi` (maximum si chaque `*` ouvre). Pour `{` les deux +1 ; pour `}` les deux −1 ; pour `*` `lo−1`, `hi+1` ; borner `lo` à 0 ; si `hi < 0`, il y a plus de fermetures que d'appariements possibles : échec. Valide ssi `lo == 0` à la fin. O(n), O(1) en espace.

```java
static boolean valid(String s) {
    int lo = 0, hi = 0;
    for (char c : s.toCharArray()) {
        if (c == '{')      { lo++; hi++; }
        else if (c == '}') { lo--; hi--; }
        else               { lo--; hi++; }          // '*'
        if (hi < 0) return false;
        lo = Math.max(lo, 0);
    }
    return lo == 0;
}
```
C'est LeetCode 678 (« Valid Parenthesis String ») avec des accolades au lieu de parenthèses.

#### Q45. 🟡 Résoudre le task scheduler et Minimum Platforms (glouton). {#task-scheduler-minimum-platforms-greedy}
**Réponse :** **Minimum Platforms** : trier séparément arrivées et départs et balayer avec deux pointeurs ; chaque arrivée avant le premier départ non terminé exige une nouvelle voie, sinon une voie se libère. Le maximum de trains simultanés est la réponse. O(n log n).

```java
static int minPlatforms(int[] arr, int[] dep) {
    Arrays.sort(arr); Arrays.sort(dep);
    int need = 0, best = 0, i = 0, j = 0;
    while (i < arr.length) {
        if (arr[i] <= dep[j]) { need++; i++; best = Math.max(best, need); }
        else { need--; j++; }
    }
    return best;
}
```
**Task scheduler** (tâches CPU avec un intervalle de refroidissement `n` entre tâches identiques, minimiser le temps total) : la tâche la plus fréquente dicte le cadre. Avec `maxFreq` et `countOfMax` tâches ayant cette fréquence, `réponse = max(tasks.length, (maxFreq-1)*(n+1) + countOfMax)`. Les créneaux libres sont remplis par d'autres tâches. Pour un « ordonnancement par priorité », utiliser une `PriorityQueue` ordonnée par priorité (puis ordre d'arrivée) et retirer la prochaine tâche à exécuter.

## 🏋️ Exercices

**Exercice 1.** Meilleur gain avec un achat suivi d'une vente.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int profit(int[] prices) {
    int cheapest = Integer.MAX_VALUE, best = 0;
    for (int p : prices) {
        cheapest = Math.min(cheapest, p);
        best = Math.max(best, p - cheapest);
    }
    return best;
}
```

</details>

**Exercice 2.** Nombre minimal de flèches pour éclater tous les ballons, chacun donné par `[début, fin]`.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int arrows(int[][] b) {
    Arrays.sort(b, Comparator.comparingInt(x -> x[1]));
    int count = 0; long at = Long.MIN_VALUE;
    for (int[] x : b)
        if (x[0] > at) { count++; at = x[1]; }
    return count;
}
```

</details>
