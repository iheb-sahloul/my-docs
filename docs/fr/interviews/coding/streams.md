# Streams

**En mots simples :** un stream est une chaîne de montage : on prend des éléments, on les filtre, on les transforme, on rassemble le résultat.

**Dans la vraie vie :** trier le courrier : garder les lettres pour Paris, prendre les adresses, les regrouper par rue.

**À utiliser quand** vous entendez : « regrouper par », « le meilleur par catégorie », « transformer cette liste ».

`source → filter / map / sorted → collect`. Rien ne s'exécute avant l'étape finale (`toList`, `collect`, `sum`).

#### Q63. 🟢 Exercices streams : plus haut salaire par département, employés au-dessus de la moyenne, `List<Employee>` → `Map<Id, Employee>`, partition pairs/impairs, totaux par utilisateur, tri par salaire puis nom. {#streams-employee-salary-exercises}
**Réponse :** Avec `record Employee(int id, String name, String dept, String city, double salary)` :

```java
// employé le mieux payé par département
Map<String, Optional<Employee>> top = emps.stream().collect(
    groupingBy(Employee::dept, maxBy(comparingDouble(Employee::salary))));

// regrouper par département ; noms seulement
Map<String, List<String>> names = emps.stream().collect(
    groupingBy(Employee::dept, mapping(Employee::name, toList())));

// au-dessus de la moyenne
double avg = emps.stream().mapToDouble(Employee::salary).average().orElse(0);
List<Employee> rich = emps.stream().filter(e -> e.salary() > avg).toList();

// liste -> map (la fonction de fusion gère les ids dupliqués)
Map<Integer, Employee> byId = emps.stream().collect(toMap(Employee::id, identity(), (a, b) -> a));

// stats, extrêmes, partition, totaux, filtres
DoubleSummaryStatistics st = emps.stream().mapToDouble(Employee::salary).summaryStatistics(); // somme, moyenne, min, max
String longest = emps.stream().map(Employee::name).max(comparingInt(String::length)).orElse("");
Map<Boolean, List<Integer>> evenOdd = nums.stream().collect(partitioningBy(n -> n % 2 == 0));
Map<Integer, Double> totalByUser = orders.stream().collect(groupingBy(Order::userId, summingDouble(Order::amount)));
List<Employee> inCity = emps.stream().filter(e -> "Paris".equals(e.city())).toList();
List<Employee> startsWithA = emps.stream().filter(e -> e.name().startsWith("A")).toList();

// tri par salaire décroissant puis nom
emps.sort(comparingDouble(Employee::salary).reversed().thenComparing(Employee::name));

// top 5 des salaires par département
Map<String, List<Double>> top5 = emps.stream().collect(groupingBy(Employee::dept,
    collectingAndThen(toList(), l -> l.stream().map(Employee::salary).sorted(reverseOrder()).limit(5).toList())));
```
Pièges à citer : `toMap` lève une exception sur les clés dupliquées sans fonction de fusion ; `maxBy` renvoie un `Optional` ; comparer les `double` avec `comparingDouble`, jamais par soustraction.

#### Q64. 🟢 Trier des objets `Shipment` par `packageCost` croissant, puis `city`. {#comparator-chaining-shipments-package-cost-city}
**Réponse :** Chaîner les comparateurs : `Comparator.comparingDouble(Shipment::packageCost).thenComparing(Shipment::city)` ; `list.sort(cmp)`.

```java
record Shipment(String city, double packageCost) {}

Comparator<Shipment> cmp = Comparator
    .comparingDouble(Shipment::packageCost)                 // coût croissant
    .thenComparing(Shipment::city, String.CASE_INSENSITIVE_ORDER);
shipments.sort(cmp);
// coût décroissant, ville croissante : comparingDouble(...).reversed().thenComparing(...)
```
Variantes null-safe : `Comparator.nullsLast(...)`. Ne jamais écrire `(a, b) -> (int)(a.cost - b.cost)` : cela tronque les fractions et peut déborder, donc viole le contrat du comparateur.

#### Q65. 🟡 Regrouper des rendez-vous par médecin et par date avec les streams. {#group-appointments-doctor-date-streams}
**Réponse :** `Collectors.groupingBy` avec un collecteur *aval* le fait en une passe. Pour un regroupement à deux niveaux,
imbriquez les collecteurs : médecin → date → liste. Choisissez le type de map délibérément : `TreeMap` pour des clés triées
(dates dans l'ordre), `LinkedHashMap` pour garder l'ordre de rencontre, et triez les listes internes
(`Comparator.comparing(Appointment::start)`) car `groupingBy` ne conserve l'ordre d'entrée qu'au sein de chaque groupe.
Utilisez `mapping` pour ne collecter que des identifiants, `counting()` pour des totaux et `summingInt` pour des durées ;
`toUnmodifiableList` pour des résultats en lecture seule. Modélisez la clé explicitement (un petit
`record DoctorDay(String doctorId, LocalDate day)`) si vous voulez une seule map plate. Temps O(n log n) avec tri, O(n) sans ;
mémoire proportionnelle aux données. Piège du fuseau horaire : dérivez la date de l'instant *dans le fuseau du praticien*, pas
celui par défaut du serveur, sinon les rendez-vous de fin de soirée tombent le mauvais jour. Cas limites : entrée vide (map
vide, pas `null`), champs `null`, rendez-vous annulés (filtrer d'abord). Un stream parallèle exige ici `groupingByConcurrent`,
et en vaut rarement la peine.

**Exemple :**

```java
record Appointment(String id, String doctorId, Instant start, Duration length, boolean cancelled) {}

Map<String, Map<LocalDate, List<Appointment>>> byDoctorAndDay = appointments.stream()
    .filter(a -> !a.cancelled())
    .collect(Collectors.groupingBy(
        Appointment::doctorId,
        TreeMap::new,                                                    // médecins triés
        Collectors.groupingBy(
            a -> a.start().atZone(ZoneId.of("Europe/Paris")).toLocalDate(),
            TreeMap::new,                                                // jours triés
            Collectors.collectingAndThen(Collectors.toList(), list -> {
                list.sort(Comparator.comparing(Appointment::start));     // ordre dans la journée
                return List.copyOf(list);
            }))));

// Variante : minutes réservées par médecin
Map<String, Long> minutes = appointments.stream().filter(a -> !a.cancelled())
    .collect(groupingBy(Appointment::doctorId, summingLong(a -> a.length().toMinutes())));
```

**Pourquoi c'est un piège :** oublier le fuseau horaire, supposer que `groupingBy` renvoie des clés triées (il renvoie une
`HashMap`), et modifier une liste depuis le stream. Voir aussi les pièges des streams dans
[Java Q55](../java-core-jvm.md#common-ways-stream-pipeline-goes).

## 🏋️ Exercices

**Exercice 1.** Comptez combien de mots commencent par chaque lettre.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static Map<Character, Long> byLetter(List<String> words) {
    return words.stream()
        .collect(Collectors.groupingBy(w -> w.charAt(0), TreeMap::new, Collectors.counting()));
}
```

</details>

**Exercice 2.** Aplatissez une liste de listes, gardez les nombres pairs, triez-les, sans doublons.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static List<Integer> evens(List<List<Integer>> lists) {
    return lists.stream().flatMap(List::stream).filter(n -> n % 2 == 0).distinct().sorted().toList();
}
```

</details>
