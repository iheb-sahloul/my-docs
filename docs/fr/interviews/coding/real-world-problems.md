# Problèmes concrets

**En mots simples :** ils ressemblent à votre travail quotidien : agendas, créneaux, gros fichiers. Ils réutilisent intervalles, hachage et tas.

**Avant de coder,** demandez les fuseaux horaires, ce qui se passe quand deux plages se touchent, et la taille des données.

#### Q66. 🔴 Étant donné les horaires de travail d'un praticien et ses rendez-vous existants, trouver les créneaux disponibles. {#given-practitioner-working-hours-existing}
**Réponse :** C'est de la « soustraction d'intervalles » : partir des intervalles libres, retirer les occupés, puis découper
le reste en créneaux réservables. Algorithme : (1) valider et **normaliser** la liste des occupés : écarter les annulés, trier
par début et **fusionner les intervalles qui se chevauchent ou se touchent** (voir [Coding Q42](greedy-intervals.md#merge-overlapping-intervals-solution-change)) pour que le
balayage soit simple ; (2) garder un curseur au début de la journée ; pour chaque intervalle occupé borné à la fenêtre de
travail, si `busy.start > cursor` alors `[cursor, busy.start)` est un trou libre ; avancer le curseur à `max(cursor,
busy.end)` ; après la boucle ajouter le trou final `[cursor, dayEnd)` ; (3) pour chaque trou, produire des créneaux de la
durée demandée (par ex. 20 min) tous les `step` minutes, tant que `slotEnd <= gap.end`, en respectant éventuellement des
marges et un préavis minimal. Temps O(n log n) pour le tri plus O(n + s) pour le balayage (s = créneaux produits). Décisions à
énoncer : intervalles semi-ouverts pour que des rendez-vous consécutifs soient acceptés, **fuseaux horaires et heure d'été**
(calculer dans le fuseau du praticien : un jour de passage à l'heure d'été a une heure manquante, un jour de retour à l'heure
d'hiver une heure répétée, donc `ZonedDateTime`), pauses déjeuner comme intervalles occupés supplémentaires, et comportement
quand des rendez-vous dépassent des horaires de travail. Dites aussi comment cela passe à l'échelle : précalculer par jour et
mettre brièvement en cache, mais revalider à la réservation (voir [Persistence Q44](../persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)).

**Exemple :**

```java
record Interval(Instant start, Instant end) {}

static List<Interval> freeSlots(Interval workDay, List<Interval> busy, Duration slot, Duration step) {
    List<Interval> merged = merge(busy.stream()
        .filter(b -> b.end().isAfter(workDay.start()) && b.start().isBefore(workDay.end()))
        .sorted(Comparator.comparing(Interval::start)).toList());

    List<Interval> gaps = new ArrayList<>();
    Instant cursor = workDay.start();
    for (Interval b : merged) {
        if (b.start().isAfter(cursor)) gaps.add(new Interval(cursor, min(b.start(), workDay.end())));
        cursor = max(cursor, b.end());
    }
    if (cursor.isBefore(workDay.end())) gaps.add(new Interval(cursor, workDay.end()));

    List<Interval> slots = new ArrayList<>();
    for (Interval g : gaps)
        for (Instant s = g.start(); !s.plus(slot).isAfter(g.end()); s = s.plus(step))
            slots.add(new Interval(s, s.plus(slot)));
    return slots;
}

static Instant min(Instant a, Instant b) { return a.isBefore(b) ? a : b; }
static Instant max(Instant a, Instant b) { return a.isAfter(b) ? a : b; }

static List<Interval> merge(List<Interval> sortedByStart) {
    List<Interval> out = new ArrayList<>();
    for (Interval i : sortedByStart) {
        if (!out.isEmpty() && !i.start().isAfter(out.getLast().end()))
            out.set(out.size() - 1, new Interval(out.getLast().start(), max(out.getLast().end(), i.end())));
        else out.add(i);
    }
    return out;
}
// 09:00-12:00, occupés 09:00-10:00 et 10:00-10:30 (fusionnés en 09:00-10:30), créneaux de 20 min toutes les 20 min :
// 10:30-10:50, 10:50-11:10, 11:10-11:30, 11:30-11:50
```

**Pourquoi c'est un piège :** oublier de fusionner les intervalles occupés (le curseur recule alors), ignorer les fuseaux
horaires, des écarts d'un aux bornes de la journée, et renvoyer des créneaux qui chevauchent le rendez-vous suivant parce que
le test de fin était `<` au lieu de `<=`. Testez : aucun rendez-vous, journée complète, rendez-vous commençant avant la
journée ou finissant après, rendez-vous consécutifs.

#### Q67. 🔴 Calculez les disponibilités d'un praticien sur les 7 prochains jours à partir d'ouvertures hebdomadaires récurrentes et de rendez-vous réservés. {#compute-practitioner-availabilities-next-7}
**Réponse :** C'est le kata classique des plateformes de prise de rendez-vous, souvent donné en take-home ou en pair programming. L'entrée est une liste d'événements : des **ouvertures** (ponctuelles, ou récurrentes chaque semaine à partir de leur date de début) et des **rendez-vous**. La sortie donne, pour chacun des 7 jours à partir d'une date, la liste des créneaux libres de 30 minutes. Algorithme par jour : (1) garder les ouvertures qui **ont lieu ce jour-là** : une ouverture ponctuelle à cette date, ou une ouverture hebdomadaire du même jour de la semaine dont la première occurrence n'est pas postérieure au jour ; (2) découper chaque ouverture en créneaux `[t, t + 30 min)` tant que `t + 30 min <= fin` ; (3) retirer chaque créneau qui **chevauche** un rendez-vous du jour (`slot.start < appt.end && slot.end > appt.start`, intervalles semi-ouverts) ; (4) dédoublonner et trier. Complexité O(D × (O + S × A)) pour D jours, O ouvertures, S créneaux, A rendez-vous. C'est suffisant pour un agenda. Ne mentionnez la version plus rapide (trier les rendez-vous et balayer, voir [Coding Q66](#given-practitioner-working-hours-existing)) que si on vous la demande. En pair programming, commencez par les cas de test, écrivez la version la plus simple, puis refactorez : on observe votre méthode plus que le code final.

**Exemple :**

```java
enum Kind { OPENING, APPOINTMENT }
record Event(Kind kind, LocalDateTime start, LocalDateTime end, boolean weeklyRecurring) {}
record DayAvailability(LocalDate date, List<LocalTime> slots) {}

static boolean occursOn(Event e, LocalDate day) {
    return e.start().toLocalDate().equals(day) ||
        (e.weeklyRecurring() && e.start().getDayOfWeek() == day.getDayOfWeek() && !e.start().toLocalDate().isAfter(day));
}

static List<DayAvailability> availabilities(LocalDate from, List<Event> events, int days, Duration slot) {
    List<DayAvailability> result = new ArrayList<>();
    for (int offset = 0; offset < days; offset++) {
        LocalDate day = from.plusDays(offset);
        List<Event> booked = events.stream()
            .filter(e -> e.kind() == Kind.APPOINTMENT && e.start().toLocalDate().equals(day)).toList();
        TreeSet<LocalDateTime> free = new TreeSet<>();                       // dédoublonnage + tri
        for (Event o : events) {
            if (o.kind() != Kind.OPENING || !occursOn(o, day)) continue;
            LocalDateTime end = day.atTime(o.end().toLocalTime());
            for (LocalDateTime s = day.atTime(o.start().toLocalTime()); !s.plus(slot).isAfter(end); s = s.plus(slot)) {
                LocalDateTime start = s, stop = s.plus(slot);               // LocalDateTime : pas de retour à zéro à minuit
                if (booked.stream().noneMatch(b -> start.isBefore(b.end()) && stop.isAfter(b.start()))) free.add(start);
            }
        }
        result.add(new DayAvailability(day, free.stream().map(LocalDateTime::toLocalTime).toList()));
    }
    return result;
}

// Ouverture chaque lundi 09:00-11:00 depuis le 2026-10-05 ; rendez-vous lundi 2026-10-19 09:30-10:00.
List<Event> events = List.of(
    new Event(Kind.OPENING, LocalDateTime.parse("2026-10-05T09:00"), LocalDateTime.parse("2026-10-05T11:00"), true),
    new Event(Kind.APPOINTMENT, LocalDateTime.parse("2026-10-19T09:30"), LocalDateTime.parse("2026-10-19T10:00"), false));
assert availabilities(LocalDate.parse("2026-10-19"), events, 7, Duration.ofMinutes(30)).getFirst().slots()
    .equals(List.of(LocalTime.of(9, 0), LocalTime.of(10, 0), LocalTime.of(10, 30)));
```

**Pourquoi c'est un piège :** les bugs habituels sont d'appliquer une ouverture récurrente à des dates **antérieures** à son début, d'écrire `<` au lieu de `<=` si bien que le dernier créneau de la journée disparaît, d'ignorer les rendez-vous qui ne chevauchent qu'une partie d'un créneau, et d'utiliser l'arithmétique de `LocalTime`, qui repasse à zéro à minuit et rend la boucle infinie. Dites quels tests vous écririez : semaine vide, ouverture sans rendez-vous, rendez-vous couvrant plusieurs créneaux, rendez-vous à la fin exacte d'une ouverture, ouverture récurrente qui commence en milieu de semaine, et changement d'heure (en production, calculez dans la `ZoneId` du praticien).

#### Q68. 🔴 Traiter un très grand flux d'événements (plus gros que la mémoire) et calculer des statistiques ou le top K. {#process-very-large-stream-events}
**Réponse :** La contrainte est la mémoire, donc la réponse est **ne jamais tout charger** : lire de façon incrémentale et ne
garder que des agrégats. Posez d'abord les questions : que calcule-t-on (comptes par clé, nombre de valeurs distinctes, top K,
percentiles, déduplication) ? L'ordre est-il garanti ? Est-ce un fichier ponctuel ou un flux vivant non borné ? Techniques :
(1) **lecture en flux** : `Files.lines(path)` ou un `BufferedReader` (paresseux, à fermer avec try-with-resources), un
consommateur Kafka, ou un `ResultSet` JDBC avec une taille de fetch / curseur côté serveur, jamais `readAllLines()` ; (2)
**agrégats courants** en mémoire O(1) par élément : compte, somme, min, max, moyenne/variance (Welford) ; (3) **structures
bornées** : top K avec un min-heap de taille K (temps O(n log K), mémoire O(K), voir [Coding Q35](trees-heaps.md#heap-right-tool-solve-top)) ; (4) **maps
bornées par la cardinalité** : compter par utilisateur convient si le nombre d'utilisateurs tient en mémoire ; sinon,
**partitionner par hachage** (regroupement externe en N fichiers, traiter chacun) ou utiliser des sketches approximatifs
(HyperLogLog pour les distincts, Count-Min Sketch pour les éléments fréquents, t-digest pour les percentiles) en échangeant de
la précision contre une mémoire fixe ; (5) **dédupliquer avec un espace de clés non borné** exige un filtre de Bloom (faux
positifs, pas de faux négatifs) ou une fenêtre temporelle ; (6) **paralléliser par partition**, pas en partageant une map
(agrégats par partition fusionnés à la fin) ; (7) **contre-pression** pour les flux vivants (files bornées) et
**points de reprise** pour qu'un plantage ne reparte pas de zéro ; (8) **tri/fusion externe** quand il faut vraiment un ordre
global. Énoncez la complexité en fonction de n (événements) et k (clés distinctes). Testez avec un gros fichier généré et un
`-Xmx` réduit pour prouver que la mémoire reste plate.

**Exemple :**

```java
// Top 3 des clients par nombre d'événements dans un énorme CSV : O(n) en temps, O(clients distincts + K) en mémoire.
static List<Map.Entry<String, Long>> topK(Path file, int k) throws IOException {
    Map<String, Long> counts = new HashMap<>();
    try (Stream<String> lines = Files.lines(file)) {                 // paresseux : une seule ligne en mémoire à la fois
        lines.skip(1)
             .map(l -> l.split(",", -1)[0])                          // identifiant client
             .forEach(id -> counts.merge(id, 1L, Long::sum));
    }
    PriorityQueue<Map.Entry<String, Long>> heap = new PriorityQueue<>(Map.Entry.comparingByValue());
    for (var e : counts.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();                            // évincer le plus petit
    }
    List<Map.Entry<String, Long>> result = new ArrayList<>(heap);
    result.sort(Map.Entry.<String, Long>comparingByValue().reversed());
    return result;
}
```

**Pourquoi c'est un piège :** `Files.readAllLines`, collecter dans une liste « juste pour trier », ou `parallel()` sur une
`HashMap` partagée échouent tous à grande échelle (OOM ou comptes faux). De plus, un stream issu de `Files.lines` doit être
fermé, sinon le descripteur de fichier fuit.

## 🎯 Scénarios réels

### S3. Votre solution fonctionne, puis l'intervieweur ajoute : « Maintenant l'entrée est un fichier de logs de 200 Go » {#input-no-longer-fits-memory}
- **Symptômes :** Votre compteur `HashMap<String, Integer>` de mots/IP passe les exemples ; la relance rend impossible de charger le fichier ou de garder toutes les clés en mémoire.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** L'intervieweur teste votre capacité à changer de modèle, pas de code : streaming plutôt que chargement, mémoire bornée, réponse exacte ou approchée. Demandez ce que doit être la sortie (top-10 exact ? approché suffisant ?) et quel matériel est disponible.
- **Exemple :**

  ```java
  // lire ligne à ligne, ne jamais charger le fichier
  try (var lines = Files.lines(path)) {
      lines.map(l -> l.split(" ")[0]).forEach(ip -> counts.merge(ip, 1, Integer::sum));
  }
  // trop de clés distinctes ? partitionner par ip.hashCode() % N dans N fichiers,
  // compter chaque partition en mémoire, garder un min-heap de taille k entre partitions
  ```

- **Résolution :** Déroulez l'échelle à voix haute : streamer l'entrée (`Files.lines`) ; si les clés distinctes ne tiennent toujours pas, partitionner par hash sur disque et traiter chaque partition ; pour un top-k, un min-heap borné ; si l'approché est acceptable, citer Count-Min Sketch / HyperLogLog ; à plus grande échelle, c'est un job MapReduce/Spark.
- **Prévention :** Pour chaque exercice, préparez les trois relances classiques : entrée plus grande (streaming/partitionnement), accès concurrent (thread safety) et distribué (sharding, étape de fusion).

</details>

## 🏋️ Exercices

**Exercice 1.** Avec des réunions `[début, fin]`, une personne peut-elle toutes les suivre ?

<details markdown="1">
<summary>Voir la solution</summary>

```java
static boolean canAttend(int[][] m) {
    Arrays.sort(m, Comparator.comparingInt(x -> x[0]));
    for (int i = 1; i < m.length; i++)
        if (m[i][0] < m[i - 1][1]) return false;
    return true;
}
```

</details>

**Exercice 2.** Comptez combien de fois chaque code HTTP apparaît dans des lignes de log de la forme `GET /a 200`.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static Map<String, Long> statuses(Stream<String> lines) {
    return lines.map(l -> l.substring(l.lastIndexOf(' ') + 1))
                .collect(Collectors.groupingBy(s -> s, Collectors.counting()));
}
```

</details>
