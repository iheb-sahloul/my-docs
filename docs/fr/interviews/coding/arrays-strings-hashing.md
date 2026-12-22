# Tableaux, chaînes & hachage

**En mots simples :** un tableau est une rangée de cases numérotées. Une chaîne est une rangée de caractères. Une table de hachage est un dictionnaire : on donne la clé, on obtient la valeur tout de suite.

**Dans la vraie vie :** un vestiaire. Vous donnez votre numéro de ticket et récupérez votre manteau sans fouiller chaque cintre.

**À utiliser quand** vous entendez : « déjà vu », « compter », « doublon », « regrouper », « trouver la paire ».

## Tableaux et chaînes depuis zéro

#### Q6. 🟢 Comment fonctionnent les tableaux, les listes et les chaînes en Java ? {#arrays-strings-basics}
**Réponse :** Un tableau a une taille fixe et un accès O(1) par indice. `ArrayList` est un tableau qui grandit. Une `String` ne change jamais : construisez du texte avec `StringBuilder`. Insérer au milieu d'un tableau ou d'une liste décale tout ce qui suit : O(n).

```java
int[] scores = new int[5];                     // fixed size, all zeros
scores[0] = 90;
int last = scores[scores.length - 1];

List<Integer> list = new ArrayList<>();        // grows as needed
list.add(90);
int first = list.get(0);

String s = "hello";                            // immutable
char c = s.charAt(1);                          // 'e'
StringBuilder sb = new StringBuilder();
for (char x : s.toCharArray()) sb.append(Character.toUpperCase(x));
String upper = sb.toString();                  // "HELLO"
```

**Erreur fréquente :** `a.length` (tableau), `s.length()` (chaîne) et `list.size()` (liste) s'écrivent différemment. Le dernier indice est taille − 1.

## Le pattern du hachage

### Hachage {#hashing}

**Reconnaissez-le quand** la force brute est « pour chaque élément, chercher un partenaire dans le reste », ou quand
il faut compter, dédoublonner ou regrouper.

**Modèle :**

```java
Map<Integer, Integer> seen = new HashMap<>();      // ce qu'on cherchera -> ce dont on a besoin en retour
for (int i = 0; i < a.length; i++) {
    Integer hit = seen.get(complementOf(a[i]));    // 1. chercher d'abord
    if (hit != null) { /* trouvé */ }
    seen.put(a[i], i);                              // 2. puis enregistrer (évite d'apparier un élément avec lui-même)
}
```

**Exemple résolu : sous-tableaux de somme K (sommes préfixes).** Compter les sous-tableaux contigus de somme `k` ;
les valeurs peuvent être négatives, donc une fenêtre glissante ne marche pas. `sum(i..j) = prefix[j] - prefix[i-1]`,
donc pour chaque préfixe on compte combien de préfixes précédents valent `prefix - k`.

```java
int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    count.put(0, 1);                                  // préfixe vide : sous-tableaux qui commencent à l'indice 0
    int prefix = 0, result = 0;
    for (int x : nums) {
        prefix += x;
        result += count.getOrDefault(prefix - k, 0);
        count.merge(prefix, 1, Integer::sum);
    }
    return result;
}
// [1, 2, 3], k = 3 -> 2 ([1,2] et [3]). O(n) en temps, O(n) en mémoire
```

**Pièges :** oublier l'amorce `count.put(0, 1)` ; enregistrer avant de chercher (apparie un élément avec lui-même) ;
clés mutables (une clé `List` modifiée après insertion est perdue) ; débordement d'un préfixe `int` (utilisez `long`
pour les grandes sommes).

**Pour aller plus loin :** two sum, contains duplicate, longest consecutive sequence, valid anagram, first unique
character.

#### Q7. 🟢 Quand utiliser une table de hachage pour passer de O(n²) à O(n) ? Résolvez « two sum ». {#hash-map-turn-o-n2}
**Réponse :** Dès que la force brute consiste à « pour chaque élément, chercher un partenaire dans le reste », stockez
ce que vous avez déjà vu dans une table de hachage indexée par ce que vous devrez rechercher. Pour two sum, pour chaque
nombre vérifiez si `target - x` a été vu, puis enregistrez `x`. Une passe, O(n) en temps, O(n) en espace.

**Exemple :**

```java
int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();          // valeur -> indice
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[] { j, i };
        seen.put(nums[i], i);
    }
    throw new IllegalArgumentException("no solution");
}
```

## Questions classiques

#### Q8. 🟢 Trouver les éléments en double dans une liste. {#find-duplicate-elements-list}
**Réponse :** Clarifiez d'abord : renvoyer chaque valeur qui apparaît plus d'une fois (une seule fois chacune), ou seulement
le premier doublon ? Conserver l'ordre d'entrée ? La solution standard est un **`HashSet`** : parcourir une fois, `add` renvoie
`false` quand la valeur a déjà été vue. C'est O(n) en temps et O(n) en espace, contre O(n²) pour comparer toutes les paires.
Utilisez un second ensemble (ou un `LinkedHashSet`) pour les doublons afin que chacun soit signalé une fois et dans l'ordre de
première apparition. Si la mémoire supplémentaire est interdite et que la liste peut être triée, trier d'abord (O(n log n))
rend les doublons adjacents. Si les valeurs sont dans `1..n`, on peut marquer les indices visités en place. Avec les streams,
`Collectors.groupingBy(identity(), counting())` est lisible mais construit une table de comptage complète. Cas limites :
liste vide, éléments `null` (`HashSet` accepte un null ; `List.of` le refuse), et correction de `equals`/`hashCode` pour les
types personnalisés.

**Exemple :**

```java
static <T> Set<T> duplicates(Collection<T> items) {
    Set<T> seen = new HashSet<>();
    Set<T> dups = new LinkedHashSet<>();                 // conserve l'ordre du premier doublon
    for (T item : items) {
        if (!seen.add(item)) dups.add(item);            // add() == false -> déjà vu
    }
    return dups;
}
// duplicates(List.of(3, 1, 3, 2, 1, 3))  ->  [3, 1]      O(n) en temps, O(n) en espace
```

**Pourquoi c'est un piège :** la version à boucles imbriquées marche sur l'exemple et échoue sur un million de lignes, et un
`List.contains` dans la boucle est le même O(n²) déguisé. Des clés mutables avec un mauvais `hashCode` cassent silencieusement
l'ensemble (voir [Java Q46](../java-core-jvm.md#mutable-object-field-based-hashcode)).

#### Q9. 🟢 Trouver le premier caractère non répété d'une chaîne. {#find-first-non-repeating-character}
**Réponse :** Deux passes avec une table de fréquences : la passe 1 compte chaque caractère, la passe 2 renvoie le premier
caractère dont le compte vaut 1. Temps O(n), espace O(k) où k est la taille de l'alphabet (O(1) pour de l'ASCII avec un
`int[256]`, plus grand pour Unicode). Une seule passe est possible avec une `LinkedHashMap` qui garde l'ordre d'insertion, puis
on parcourt la table pour trouver le premier compte égal à 1, mais la version en deux passes est plus simple et aussi rapide.
Clarifiez le contrat avant de coder : sensibilité à la casse, que renvoyer s'il n'y en a pas (`Optional<Character>`, indice
`-1` ou `null`), et Unicode : un `char` est une unité de code UTF-16, donc les emojis et certaines lettres accentuées sont des
paires de substitution ; itérez sur `codePoints()` si cela compte. Tests : chaîne vide, tout répété (`"aabb"`), un seul
caractère, le caractère unique tout à la fin.

**Exemple :**

```java
static OptionalInt firstUniqueIndex(String s) {
    Map<Integer, Integer> count = new HashMap<>();
    s.codePoints().forEach(cp -> count.merge(cp, 1, Integer::sum));       // passe 1 : fréquences

    int i = 0;
    for (int cp : s.codePoints().toArray()) {                              // passe 2 : premier avec compte == 1
        if (count.get(cp) == 1) return OptionalInt.of(i);
        i += Character.charCount(cp);                                      // indice en chars, pas en points de code
    }
    return OptionalInt.empty();
}
// "swiss" -> indice 1 ('w');  "aabb" -> vide;  "" -> vide
```

**Pourquoi c'est un piège :** utiliser `s.indexOf(c) == s.lastIndexOf(c)` pour chaque caractère est en O(n²), et un `int[26]`
échoue dès que l'entrée contient majuscules, chiffres ou accents. De plus, renvoyer un `' '` ou `0` magique pour « non trouvé »
est ambigu quand la chaîne peut le contenir.

#### Q10. 🟢 Katas sur les chaînes : anagrammes, inverser les mots d'une phrase, compter les occurrences avec `Map.merge`, FizzBuzz. {#string-katas-anagram-reverse-words-fizzbuzz}
**Réponse :** Toutes ces solutions sont en O(n). Anagramme : comparer les longueurs, compter les caractères de `a` puis décrémenter avec ceux de `b` ; un compteur négatif signifie « pas un anagramme ». Pour des minuscules ASCII seulement, un `int[26]` indexé par `c - 'a'` est plus rapide qu'une map. Inverser les mots : `split("\\s+")` absorbe les espaces multiples. Comptage : `merge(c, 1, Integer::sum)`. FizzBuzz : tester 15 en premier.

**Exemple :**

```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    Map<Character, Integer> counts = new HashMap<>();
    for (char c : a.toCharArray()) counts.merge(c, 1, Integer::sum);
    for (char c : b.toCharArray()) {
        if (counts.merge(c, -1, Integer::sum) < 0) return false;
    }
    return true;                                  // même longueur et aucun compteur négatif : tous à zéro
}

static String reverseWords(String s) {
    List<String> words = Arrays.asList(s.trim().split("\\s+"));  // \\s+ : absorbe les espaces multiples
    Collections.reverse(words);
    return String.join(" ", words);
}

static Map<Character, Integer> countChars(String s) {
    Map<Character, Integer> counts = new TreeMap<>();            // TreeMap : sortie triée, pratique au tableau
    for (char c : s.toCharArray()) counts.merge(c, 1, Integer::sum);
    return counts;
}
// En stream : s.chars().mapToObj(c -> (char) c).collect(groupingBy(identity(), counting()))  → Map<Character, Long>

static String fizzBuzz(int i) {
    if (i % 15 == 0) return "FizzBuzz";           // tester 15 en premier, sinon on renvoie "Fizz"
    if (i % 3 == 0) return "Fizz";
    if (i % 5 == 0) return "Buzz";
    return String.valueOf(i);
}
```

#### Q11. 🟢 Trouver le deuxième plus grand nombre (ou le Nième plus haut salaire, ou le top 3). {#second-nth-highest-number-salary}
**Réponse :** Un seul passage suivant les deux plus grandes valeurs : O(n) en temps, O(1) en espace (un `Set`/tri est plus simple mais en O(n log n)). Gérer les doublons et les tableaux avec moins de 2 valeurs distinctes :

```java
static OptionalInt secondHighest(int[] a) {
    long max = Long.MIN_VALUE, second = Long.MIN_VALUE;
    for (int x : a) {
        if (x > max) { second = max; max = x; }
        else if (x < max && x > second) second = x;   // ignore les doublons du max
    }
    return second == Long.MIN_VALUE ? OptionalInt.empty() : OptionalInt.of((int) second);
}
```
Pour le **Nième plus grand** ou le **top 3** : garder un **min-heap de taille N** (`PriorityQueue`), ajouter chaque valeur et retirer la tête quand la taille dépasse N : O(n log N) ; la racine est le Nième plus grand. Avec les streams : `list.stream().distinct().sorted(Comparator.reverseOrder()).skip(n-1).findFirst()`. En SQL : `SELECT DISTINCT salary FROM emp ORDER BY salary DESC OFFSET n-1 LIMIT 1` (ou `DENSE_RANK()`).

#### Q12. 🟢 Trouver les éléments communs de deux listes, et supprimer les doublons avec les streams. {#common-elements-two-lists-remove-duplicates-streams}
**Réponse :** Mettre une liste dans un `HashSet` et garder les éléments de l'autre qu'il contient : O(n + m) au lieu de O(n·m) :

```java
Set<Integer> seen = new HashSet<>(a);
List<Integer> common = b.stream().filter(seen::contains).distinct().toList();
// ou : Set<Integer> r = new HashSet<>(a); r.retainAll(new HashSet<>(b));

List<Integer> unique = list.stream().distinct().toList();          // garde les premières occurrences, ordre conservé
Set<Integer> uniqueOrdered = new LinkedHashSet<>(list);            // idem sans streams
```
`distinct()` s'appuie sur `equals`/`hashCode` : les objets personnalisés doivent définir les deux. Pour trouver les valeurs *dupliquées*, utiliser `Collectors.groupingBy(identity(), counting())` et garder les comptes > 1.

#### Q13. 🟢 Trouver le premier caractère répété, et compter la fréquence des caractères ou des mots en conservant l'ordre d'insertion. {#first-repeated-char-character-word-frequency}
**Réponse :** Utiliser une `LinkedHashMap` pour que l'itération suive l'ordre d'insertion, et `merge` pour compter :

```java
static Character firstRepeated(String s) {
    Set<Character> seen = new HashSet<>();
    for (char c : s.toCharArray()) if (!seen.add(c)) return c;   // add() renvoie false si déjà présent
    return null;
}

Map<Character, Integer> freq = new LinkedHashMap<>();
for (char c : s.toCharArray()) freq.merge(c, 1, Integer::sum);

Map<String, Long> words = Arrays.stream(text.toLowerCase().split("\\W+"))
    .collect(Collectors.groupingBy(w -> w, LinkedHashMap::new, Collectors.counting()));
```
Tout en O(n) temps, O(k) espace pour k clés distinctes. Pour le *premier caractère non répété*, parcourir la `LinkedHashMap` et renvoyer la première entrée de compte 1.

#### Q14. 🟢 Group Anagrams : `["eat","tea","tan","ate","nat","bat"]`. {#group-anagrams}
**Réponse :** Les anagrammes partagent la même **clé canonique** : les lettres triées (ou une signature de 26 compteurs). Regrouper par cette clé dans une map : O(n·k log k) avec tri (k = longueur du mot), O(n·k) avec des clés de comptage.

```java
static List<List<String>> groupAnagrams(String[] words) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String w : words) {
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return new ArrayList<>(groups.values());
}
// [[eat, tea, ate], [tan, nat], [bat]]
```
L'idée clé est de choisir une clé identique pour tous les membres d'un groupe ; un seul passage par hachage fait le reste.

#### Q15. 🟢 K mots les plus fréquents (par fréquence, puis ordre lexicographique). {#k-most-frequent-words}
**Réponse :** Compter avec une map, puis garder les K meilleurs avec un tas ordonné par *fréquence croissante, puis mot décroissant* pour que le « pire » soit toujours à la racine et évincé : O(n log k).

```java
static List<String> topK(String[] words, int k) {
    Map<String, Integer> cnt = new HashMap<>();
    for (String w : words) cnt.merge(w, 1, Integer::sum);

    PriorityQueue<Map.Entry<String, Integer>> pq = new PriorityQueue<>(
        Comparator.<Map.Entry<String, Integer>>comparingInt(Map.Entry::getValue)
                  .thenComparing(Map.Entry::getKey, Comparator.reverseOrder()));
    for (var e : cnt.entrySet()) { pq.add(e); if (pq.size() > k) pq.poll(); }

    LinkedList<String> res = new LinkedList<>();
    while (!pq.isEmpty()) res.addFirst(pq.poll().getKey());
    return res;
}
```
L'alternative plus simple est `sorted(parFréquenceDesc.thenComparing(naturalOrder())).limit(k)` : O(n log n), suffisant pour de petites entrées ; mentionner le tri par seaux pour O(n).

#### Q16. 🟢 Calculer la somme des nombres pairs de 1 à 100, et le solde final par compte à partir de transactions avec `Map.merge()`. {#sum-even-numbers-final-balance-per-account}
**Réponse :** Somme des pairs : `IntStream.rangeClosed(1, 100).filter(n -> n % 2 == 0).sum()` = 2550 (ou la formule `2 · (50·51/2)`). Soldes : `merge(clé, delta, Integer::sum)` insère le delta ou l'ajoute à la valeur existante en un seul appel, sans le triptyque `containsKey`/`get`/`put` :

```java
record Tx(String account, int amount) {}

Map<String, Integer> balances = new HashMap<>();
for (Tx t : txs) balances.merge(t.account(), t.amount(), Integer::sum);
// [A:+100, B:+200, A:-50] -> {A=50, B=200}

// version stream
Map<String, Integer> b2 = txs.stream()
    .collect(Collectors.toMap(Tx::account, Tx::amount, Integer::sum));
```
Complexité O(n) en temps, O(comptes) en espace. Utiliser `BigDecimal`/centimes (`long`) pour de l'argent réel, et `ConcurrentHashMap.merge` si mis à jour par plusieurs threads.

## 🏋️ Exercices

**Exercice 1.** Le tableau contient-il une valeur en double ?

<details markdown="1">
<summary>Voir la solution</summary>

```java
static boolean containsDuplicate(int[] a) {
    Set<Integer> seen = new HashSet<>();
    for (int x : a) if (!seen.add(x)) return true;
    return false;
}
```

</details>

**Exercice 2.** Il manque un nombre de 0..n dans un tableau de longueur n. Trouvez-le sans mémoire supplémentaire.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int missing(int[] a) {
    long expected = (long) a.length * (a.length + 1) / 2;
    for (int x : a) expected -= x;
    return (int) expected;
}
```

</details>

**Exercice 3.** Longueur de la plus longue suite de valeurs consécutives, dans n'importe quel ordre : `[100,4,200,1,3,2]` donne 4.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int longestRun(int[] a) {
    Set<Integer> set = new HashSet<>();
    for (int x : a) set.add(x);
    int best = 0;
    for (int x : set) {
        if (set.contains(x - 1)) continue;          // only start at the beginning of a run
        int len = 1;
        while (set.contains(x + len)) len++;
        best = Math.max(best, len);
    }
    return best;
}
```

</details>
