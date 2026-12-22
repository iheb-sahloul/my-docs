# Java Core & JVM

Ce module est ordonné comme un **parcours d'apprentissage** : commencez par le haut si vous débutez, sautez à un thème si vous révisez. Chaque thème s'ouvre sur une analogie en langage simple, puis va de la question de base (🟢) au piège demandé aux seniors (🟡) et à la question experte / internes (🔴).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel, `R` = question posée en entretien réel.

## 🧭 Parcours d'étude

Suivez les thèmes dans cet ordre ; chacun s'appuie sur le précédent.

1. [Java et la JVM : vue d’ensemble](#topic-big-picture) — Q1–Q2
2. [Bases du langage : types, opérateurs, tableaux](#topic-language-basics) — Q3–Q8
3. [Chaînes de caractères et texte](#topic-strings) — Q9–Q13
4. [Programmation orientée objet](#topic-oop) — Q14–Q27
5. [Exceptions et ressources](#topic-exceptions) — Q28–Q34
6. [Génériques](#topic-generics) — Q35–Q37
7. [Collections](#topic-collections) — Q38–Q48
8. [Java moderne : lambdas, streams, records](#topic-modern-java) — Q49–Q57
9. [Argent, dates et fichiers](#topic-money-time-io) — Q58–Q61
10. [Annotations et réflexion](#topic-annotations-reflection) — Q62–Q63
11. [Concurrence](#topic-concurrency) — Q64–Q81
12. [Mémoire de la JVM et ramasse-miettes](#topic-memory-gc) — Q82–Q87
13. [Internes de la JVM et performance](#topic-jvm-internals) — Q88–Q95
14. [Outils de build : Maven et Gradle](#topic-build-tools) — Q96–Q99

## 📘 Thèmes essentiels (du débutant à l’expert)

### 1. Java et la JVM : vue d’ensemble {#topic-big-picture}

**Pensez-y ainsi :** vous écrivez une recette en français (code source) ; `javac` la traduit en sténographie universelle (bytecode) ; chaque cuisine (JVM) a un cuisinier qui lit cette sténographie et cuisine avec ses propres fourneaux. C'est pourquoi Java tourne partout.

```bash
javac Hello.java && java Hello     # compiler, puis exécuter
```

#### Q1. 🟢 Comment un programme Java passe-t-il du code source à l'exécution ? {#source-to-running-javac-bytecode-jvm}
**Réponse :** Trois étapes. (1) `javac` compile vos fichiers `.java` en **bytecode** (fichiers `.class`) : un jeu
d'instructions compact et portable, *non lié* à un processeur. (2) La **JVM** charge ces classes (class loader), les
vérifie (verifier) et commence à les exécuter : d'abord un **interpréteur** lit le bytecode instruction par instruction.
(3) Le **compilateur JIT** repère les méthodes « chaudes » (appelées des milliers de fois) et les compile en code machine
natif à l'exécution, ce qui rend rapides les programmes qui tournent longtemps. C'est pourquoi le même `.jar` tourne sous
Linux, macOS et Windows (« écrire une fois, exécuter partout ») : seule la JVM dépend de la plateforme, pas le bytecode.

**Exemple :**

```java
// Hello.java
public class Hello {
    public static void main(String[] args) { System.out.println("Hello"); }
}
```

```bash
javac Hello.java        # -> Hello.class (bytecode)
javap -c Hello          # lire le bytecode : getstatic, ldc, invokevirtual ...
java Hello              # la JVM charge Hello.class, l'interprète, compile en JIT le code chaud
java Hello.java         # Java 11+ : compile en mémoire et exécute en une étape
```

**Pourquoi c'est important :** « JDK = outils de build (`javac`, `jar`, `jcmd`) + JRE ; JRE = JVM + bibliothèque standard ;
JVM = le moteur qui exécute le bytecode ». Kotlin, Scala et Groovy compilent aussi en bytecode, d'où leur exécution sur la
même JVM.

#### Q2. 🟢 Quelles sont les versions LTS de Java et leurs nouveautés phares, et quelle différence entre JDK, JRE et JVM ? {#java-lts-versions-features-jdk-jre-jvm}
**Réponse :** **LTS** : 8 (lambdas, streams, `Optional`, `java.time`, méthodes `default`) ; 11 (`HttpClient`, `var` dans les lambdas, `String.isBlank`/`strip`/`lines`, lancement direct d'un fichier `.java`, retrait des modules Java EE) ; 17 (records, classes `sealed`, pattern matching pour `instanceof`, text blocks, expressions `switch`) ; 21 (virtual threads, pattern matching dans `switch`, record patterns, sequenced collections, ZGC générationnel) ; 25 (méthodes `main` d'instance et fichiers source compacts, `import module`, instructions avant `super(...)` dans les constructeurs, scoped values, en-têtes d'objets compacts). **Cadence** : une version tous les 6 mois (mars et septembre), une LTS tous les 2 ans depuis Java 17 ; en entreprise on monte de LTS en LTS. **JVM** : exécute le bytecode ; **JRE** = JVM + bibliothèques standard ; **JDK** = JRE + outils (`javac`, `jar`, `jcmd`, `jfr`…). Depuis Java 11, il n'y a plus de JRE séparé chez Oracle : on construit un runtime minimal avec `jlink`. **OpenJDK vs Oracle JDK** : même code source ; OpenJDK est l'implémentation de référence, Temurin (Eclipse Adoptium), Corretto (Amazon) ou Zulu (Azul) en sont des builds gratuits avec support long, tandis que l'Oracle JDK impose une licence payante en production selon les versions. **JCP et JEP** : le JCP fait évoluer les spécifications ; une JEP décrit une évolution précise d'OpenJDK (JEP 444 pour les virtual threads).

**Exemple :**

```java
// Java 8 : lambdas, streams, Optional, java.time
List<String> desks = trades.stream()
        .filter(t -> t.notional().signum() > 0)
        .map(Trade::desk).distinct().collect(Collectors.toList());
LocalDate valueDate = LocalDate.of(2026, 10, 29).plusDays(2);   // immuable et thread-safe, contrairement à Date

// Java 11 : HttpClient, nouvelles méthodes de String
HttpClient http = HttpClient.newHttpClient();
HttpResponse<String> resp = http.send(
        HttpRequest.newBuilder(URI.create("https://api.example.com/rates")).build(),
        HttpResponse.BodyHandlers.ofString());
"  ".isBlank();                        // true ; et "a\nb".lines(), " x ".strip()
// $ java Hello.java                   → lance un fichier source sans passer par javac

// Java 17 : records, sealed, pattern matching pour instanceof, switch expression
if (obj instanceof Trade t && t.notional().signum() > 0) { /* t déjà typé */ }
String label = switch (day) { case SATURDAY, SUNDAY -> "week-end"; default -> "semaine"; };

// Java 21 : virtual threads, pattern matching dans switch, sequenced collections
Thread.startVirtualThread(() -> System.out.println("hello"));
List<String> l = List.of("a", "b", "c");
l.getFirst(); l.getLast(); l.reversed();   // SequencedCollection : enfin une API commune

// Java 25 : fichier source compact et main d'instance (le fichier entier)
void main() {
    IO.println("Bonjour");                 // ni classe, ni static, ni String[] args
}
```

Runtime minimal avec `jlink` :

```bash
jdeps --print-module-deps app.jar                      # → java.base,java.net.http,java.sql
jlink --add-modules java.base,java.net.http,java.sql \
      --strip-debug --no-header-files --no-man-pages --output runtime
./runtime/bin/java -jar app.jar                        # une image de quelques dizaines de Mo au lieu d'un JDK complet
```


**Avantages d'une LTS :**
- **Sécurité** : patchs trimestriels pendant des années (builds gratuits Temurin, Corretto, Zulu).
- **Écosystème** : frameworks, serveurs d'applications et outils sont certifiés sur les LTS (Spring Boot, Hibernate,
  agents APM).
- **Moins de migrations** : une tous les 2 ans au lieu de tous les 6 mois, ce qui compte quand chaque montée de version
  passe par une homologation.
- **Stabilité** : une LTS regroupe les fonctionnalités finalisées des versions précédentes ; les fonctionnalités en
  *preview* restent désactivées par défaut.

**Ce qu'apporte Java 25 (septembre 2025) par rapport à 21.** Fonctionnalités finalisées de 22 à 25 :

| Fonctionnalité | JEP | Intérêt |
|---|---|---|
| Variables anonymes `_` | 456 (22) | ignorer un paramètre ou une exception inutilisés |
| API Foreign Function & Memory | 454 (22) | appeler du natif sans JNI |
| Stream gatherers | 485 (24) | opérations intermédiaires sur mesure (fenêtres, regroupements) |
| Virtual threads sans pinning sur `synchronized` | 491 (24) | plus besoin de remplacer `synchronized` par `ReentrantLock` |
| Scoped values | 506 (25) | remplace `ThreadLocal`, adapté aux virtual threads |
| `import module` | 511 (25) | importer tous les packages d'un module en une ligne |
| Fichiers source compacts, `main` d'instance | 512 (25) | scripts et apprentissage sans boilerplate |
| Instructions avant `super(...)` | 513 (25) | valider les arguments avant d'appeler le constructeur parent |
| En-têtes d'objets compacts | 519 (25) | en-tête de 12 à 8 octets : moins de heap, meilleure localité |
| Cache AOT (ergonomie, profilage) | 514, 515 (25) | démarrage et montée en charge plus rapides |
| Shenandoah générationnel | 521 (25) | GC basse latence plus efficace |

**Exemple Java 22–25 :**

```java
// Variables anonymes (22)
try { Integer.parseInt(s); } catch (NumberFormatException _) { return false; }
switch (payment) {
    case Card _, Cash _ -> handleSimple();
    case Transfer t -> handleTransfer(t);
}

// Stream gatherers (24)
Stream.of(1, 2, 3, 4, 5).gather(Gatherers.windowFixed(2)).toList();   // [[1, 2], [3, 4], [5]]

// Instructions avant super(...) (25)
class Trade extends Entity {
    Trade(String id, Instant createdAt) {
        if (id.isBlank()) throw new IllegalArgumentException("id vide");   // interdit avant Java 25
        super(createdAt);
    }
}

// Scoped values (25) : un contexte immuable, visible dans toute la pile d'appels, libéré à la sortie
static final ScopedValue<String> USER = ScopedValue.newInstance();
ScopedValue.where(USER, "u123").run(() -> paymentService.handle());   // USER.get() dans handle()

// import module (25)
import module java.base;              // java.util, java.io, java.time... en une ligne
```

```bash
# En-têtes compacts : à activer explicitement en 25
java -XX:+UseCompactObjectHeaders -jar app.jar
```

**Ce qui reste en preview dans 25** (à ne pas présenter comme finalisé) : structured concurrency, patterns sur les types
primitifs, *stable values*.

**À dire en conclusion :** « Passer de 21 à 25, c'est un gain gratuit en mémoire et en démarrage, des virtual threads enfin
utilisables avec du code `synchronized` existant, et plusieurs années de support en plus. »

### 2. Bases du langage : types, opérateurs, tableaux {#topic-language-basics}

**Pensez-y ainsi :** un primitif est un nombre écrit sur un post-it que l'on remet ; un objet est l'adresse d'une maison que l'on remet. Les copies de l'adresse mènent toujours à la même maison.

```java
int age = 30;            // primitif : la valeur elle-même
String name = "Alice";   // référence : pointe vers un objet String
```

#### Q3. 🟢 Quels sont les types primitifs, en quoi diffèrent-ils des types enveloppes, et que sont le cast et le dépassement ? {#primitives-wrappers-casting-overflow}
**Réponse :** Java a 8 primitifs : `byte` (8 bits), `short` (16), `int` (32), `long` (64), `float` (32), `double` (64),
`char` (16, une unité UTF-16) et `boolean`. Ils vivent directement dans la variable (pile ou intérieur d'un objet), ne
sont jamais `null` et sont rapides. Chacun a une classe **enveloppe** (`Integer`, `Long`, `Double`, `Boolean`...) qui est un
vrai objet : nécessaire pour les génériques (`List<Integer>`, jamais `List<int>`), peut valoir `null`, mais coûte de la
mémoire et des allocations. Les champs valent par défaut `0`/`false`/`null` ; **les variables locales n'ont pas de valeur
par défaut** et doivent être affectées avant usage. L'élargissement (`int` → `long`) est automatique ; le
**rétrécissement** (`long` → `int`) exige un cast explicite et peut perdre des données en silence. L'arithmétique ne lève
jamais d'exception au dépassement : `Integer.MAX_VALUE + 1` revient à `Integer.MIN_VALUE`.

**Exemple :**

```java
int big = Integer.MAX_VALUE;          // 2_147_483_647
System.out.println(big + 1);          // -2147483648  (dépassement silencieux)
Math.addExact(big, 1);                // lève ArithmeticException : à utiliser pour les compteurs sensibles

long total = 3_000_000_000L;          // suffixe L : sinon c'est un littéral int et ça ne compile pas
int small = (int) total;              // -1294967296 : le cast ne garde que les 32 bits de poids faible
System.out.println(7 / 2);            // 3   (division entière)
System.out.println(7 / 2.0);          // 3.5
System.out.println((byte) 200);       // -56

int count;                            // variable locale : pas de valeur par défaut
// System.out.println(count);         // erreur de compilation : might not have been initialized
```

**Pourquoi c'est un piège :** la division entière et le dépassement donnent des résultats faux sans aucune erreur. Utilisez
`long` pour les identifiants et compteurs cumulés, `Math.*Exact` quand un dépassement doit échouer bruyamment, et
`BigDecimal` pour l'argent (voir la question sur l'argent plus bas).

#### Q4. 🟡 Quel est le piège de `==` avec l'autoboxing sur `Integer` ? {#autoboxing-trap-integer}
**Réponse :** La JVM met en cache les `Integer` boxés de -128 à 127 (le cache interne de `Integer.valueOf`,
rempli à l'initialisation de la classe et garanti par la JLS, pas seulement un détail d'implémentation sur
lequel on ne pourrait pas compter), donc `Integer a = 100; Integer b = 100; a == b` vaut `true` — les deux
pointent vers le même objet en cache, conformément à la spec — alors que le code identique avec `200` au lieu de
`100` vaut `false`, car les valeurs hors de la plage du cache allouent à chaque fois un nouvel objet. C'est un
piège d'entretien classique précisément parce qu'il « marche » sur de petits exemples et échoue silencieusement
en production dès que les données réelles dépassent 127 — les fixtures de test et les données de démo utilisent
de façon disproportionnée de petits nombres (ids, quantités, scores dans un test unitaire), ce qui explique
exactement pourquoi ce bug survit à la code review et passe les tests avant de casser en production avec des
valeurs réelles. La correction est inconditionnelle : utiliser `.equals()` (ou unboxer en `int` et comparer des
primitives) pour comparer des types boxés, jamais `==` — il n'existe aucun seuil au-delà duquel `==` devient
« assez sûr ».

**Exemple :**

```java
Integer a = 100, b = 100;
Integer x = 200, y = 200;

System.out.println(a == b); // true  — both in the cached [-128, 127] range
System.out.println(x == y); // false — outside the cache, two distinct objects

// The actual fix, independent of the value:
System.out.println(a.equals(b)); // true
System.out.println(x.equals(y)); // true
System.out.println(a.intValue() == b.intValue()); // true — unboxed primitive compare
```

**Pourquoi c'est un piège :** c'est l'un des rares bugs Java qui relève d'un comportement *spécifié*, et non
d'une bizarrerie de la JVM — la JLS impose explicitement le cache de -128..127, ce qui signifie que compter sur
le fait que `==` « marche » dans cette plage n'est même pas un comportement indéfini sur lequel vous avez eu de
la chance ; il est garanti de continuer à marcher jusqu'à ce qu'une valeur réelle franchisse la frontière.

#### Q5. 🟢 Java passe-t-il les arguments par valeur ou par référence ? {#java-pass-by-value-or-reference}
**Réponse :** Toujours **par valeur**. Pour un primitif, la méthode reçoit une copie de la valeur. Pour un objet, la méthode
reçoit une copie de la **référence** (l'« adresse ») : la variable de l'appelant et le paramètre pointent vers le même objet.
La méthode **peut donc modifier l'objet** reçu (`list.add(...)`), mais **ne peut pas faire pointer la variable de
l'appelant vers un autre objet** (`list = new ArrayList<>()` ne change que la copie locale de la référence).

**Exemple :**

```java
static void rename(User u)  { u.setName("Bob"); }          // modifie l'objet partagé : l'appelant le voit
static void replace(User u) { u = new User("Carol"); }     // réaffecte la copie locale : l'appelant ne voit rien
static void inc(int n)      { n++; }                        // modifie une copie : l'int de l'appelant est intact

User user = new User("Alice");
rename(user);   System.out.println(user.getName());  // Bob
replace(user);  System.out.println(user.getName());  // Bob (toujours)
```

**Pourquoi c'est important :** modifier un argument est un effet de bord caché. Préférez renvoyer une nouvelle valeur ou
passer des objets immuables (records, `List.copyOf`). C'est aussi pourquoi une méthode `swap(a, b)` ne peut pas marcher sur
deux `int` ou deux `String`.

#### Q6. 🟢 Quels opérateurs et structures de contrôle tout développeur Java doit-il maîtriser, et quels pièges y sont cachés ? {#operators-control-flow-loops-ternary}
**Réponse :** Arithmétique (`+ - * / %`), comparaison (`== != < >`), logique (`&& || !`, qui **court-circuitent** : la
partie droite est ignorée quand la gauche décide du résultat), bit à bit (`& | ^ ~ << >>`), affectation (`+=`, `++`) et le
ternaire `cond ? a : b`. Contrôle : `if/else`, `switch` (préférez la forme moderne à flèche, sans fall-through), `for`,
`for (T x : iterable)`, `while`, `do/while`, et `break`/`continue` (avec une étiquette pour sortir de boucles imbriquées).
Pièges : `=` vs `==` ; `i++` (utilise puis incrémente) vs `++i` ; `%` garde le signe du dividende (`-7 % 3 == -1`) ; `&`
sur des booléens ne court-circuite **pas** ; un ternaire mélangeant `int` et `Integer` peut dé-encapsuler un `null` et lever
une NPE.

**Exemple :**

```java
String user = null;
if (user != null && user.length() > 3) { /* sûr : && court-circuite, pas de NPE */ }

String label = age >= 18 ? "adult" : "minor";

String size = switch (items.size()) {          // forme à flèche : ni break, ni fall-through, renvoie une valeur
    case 0 -> "empty";
    case 1, 2, 3 -> "small";
    default -> "large";
};

outer:
for (int row = 0; row < grid.length; row++)
    for (int col = 0; col < grid[row].length; col++)
        if (grid[row][col] == target) { System.out.println(row + "," + col); break outer; }

Integer maybe = null;
int x = flag ? maybe : 0;     // NPE : le ternaire dé-encapsule `maybe` en int
```

#### Q7. 🟢 Comment fonctionnent les tableaux, qu'apporte `java.util.Arrays`, et que sont les varargs ? {#arrays-arrays-class-varargs}
**Réponse :** Un tableau est un bloc de taille fixe, indexé à partir de zéro, d'éléments du même type ; c'est un objet (a
`.length`, vit sur le tas) et sa taille ne change jamais. Les éléments reçoivent des valeurs par défaut (`0`, `false`,
`null`). Un accès hors limites lève `ArrayIndexOutOfBoundsException`. Afficher directement un tableau donne un inutile
`[I@1b6d3586` ; utilisez `Arrays.toString` (`deepToString` pour 2D). `Arrays` fournit aussi `sort`, `binarySearch`
(entrée triée uniquement), `fill`, `copyOf`, `equals` (contenu) et `asList` (une **vue** de taille fixe sur le tableau :
`set` possible, `add` impossible). Besoin de grandir ? Utilisez `ArrayList`. Les **varargs** (`String... names`)
permettent de passer zéro argument ou plus ; dans la méthode c'est simplement un tableau, et ce doit être le dernier
paramètre.

**Exemple :**

```java
int[] scores = {90, 72, 85};
Arrays.sort(scores);                              // [72, 85, 90]
System.out.println(Arrays.toString(scores));
int[] copy = Arrays.copyOf(scores, 5);            // [72, 85, 90, 0, 0]
System.out.println(scores.equals(copy));          // false : identité ! utilisez Arrays.equals(a, b)

List<String> fixed = Arrays.asList("a", "b");
fixed.add("c");                                   // UnsupportedOperationException

static int sum(int... nums) { int s = 0; for (int n : nums) s += n; return s; }
sum();            // 0
sum(1, 2, 3);     // 6
```

**Pourquoi c'est un piège :** les tableaux sont covariants (`Object[] o = new String[1]; o[0] = 1;` compile et échoue à
l'exécution avec `ArrayStoreException`), et `array.equals` / `array.hashCode` utilisent l'identité. Dans le code
applicatif, préférez `List`.

#### Q8. 🟢 Que sont `var`, les conventions de nommage Java, et comment fonctionnent packages et imports ? {#var-naming-conventions-packages-imports}
**Réponse :** `var` (Java 10) laisse le compilateur **inférer le type d'une variable locale** à partir de la partie droite ;
la variable reste typée statiquement. Cela ne marche que pour les locales avec initialiseur, jamais pour les champs,
paramètres ou types de retour. Utilisez-le quand le type est évident sur la ligne (`var users = new ArrayList<User>()`),
évitez-le quand il masque l'information (`var x = compute()`). Conventions : classes/records/enums en `PascalCase`,
méthodes et variables en `camelCase`, constantes en `UPPER_SNAKE_CASE`, packages en minuscules avec domaine inversé
(`com.acme.orders`). Un **package** regroupe des classes et leur donne un espace de noms ; `import` évite seulement de
taper le nom complet (il ne charge rien). `java.lang.*` est importé automatiquement ; `static import` amène des membres
statiques ; deux classes de même nom simple (`java.util.Date` et `java.sql.Date`) imposent le nom qualifié pour l'une
d'elles.

**Exemple :**

```java
package com.acme.orders;                       // le fichier doit se trouver dans com/acme/orders/

import java.time.LocalDate;
import java.util.*;
import static java.lang.Math.max;

public class OrderService {
    private static final int MAX_RETRIES = 3;  // constante : UPPER_SNAKE_CASE

    void run() {
        var orders = new ArrayList<String>();  // inféré : ArrayList<String>
        var today = LocalDate.now();           // évident à droite
        int best = max(3, 7);
        java.sql.Date legacy = null;           // nom qualifié : java.util.* a déjà amené Date
    }
}
```

### 3. Chaînes de caractères et texte {#topic-strings}

**Pensez-y ainsi :** une `String` est une page imprimée : on ne la modifie pas, on en imprime une nouvelle. Un `StringBuilder` est un tableau blanc : on le modifie librement, puis on recopie le résultat une fois.

```java
String s = "hello".toUpperCase();   // nouvelle String ; "hello" n'est pas modifiée
```

#### Q9. 🟡 Pourquoi `String` est-elle immuable, et qu'est-ce que le string pool ? {#string-immutable-string-pool}
**Réponse :** Une fois créé, le stockage interne des caractères d'une `String` n'est jamais modifié — chaque
méthode « modifiante » (`concat`, `substring`, `replace`) retourne une nouvelle `String`. Cela apporte la
thread safety sans synchronisation (partage sûr entre threads), permet d'utiliser une `String` sans risque comme
clé de `HashMap` (son hash peut être mis en cache, calculé une fois et stocké dans l'objet — voir la discussion
sur la performance à la [Q45](#happens-inside-hashmap-put-get)), et rend possible le **string pool** — les chaînes littérales (et les chaînes
internées) sont dédupliquées dans un pool partagé, de sorte que `"abc" == "abc"` vaut `true` (même référence
poolée) alors que `new String("abc") == "abc"` vaut `false` (un objet distinct du heap contourne le pool sauf si
vous appelez `.intern()`). Une nuance historique à connaître : avant Java 7, le string pool vivait dans
PermGen, une région de métadonnées de taille fixe — appeler `.intern()` sur de nombreuses chaînes uniques à
l'exécution (par ex. interner chaque token parsé depuis une saisie utilisateur) pouvait épuiser PermGen et
faire planter la JVM avec `OutOfMemoryError: PermGen space`. Depuis Java 7 le pool a été déplacé dans le heap
ordinaire, donc le même mauvais usage aujourd'hui ne fait que gonfler l'usage du heap au lieu de se heurter à
un plafond dur et séparé — le problème est moindre qu'avant, mais « interner chaque chaîne que je croise » reste
une mauvaise habitude qui va à l'encontre de l'objectif du pool : dédupliquer un ensemble *borné* de littéraux
récurrents.

**Exemple :**

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

System.out.println(a == b);           // true  — both resolve to the same pooled literal
System.out.println(a == c);           // false — c is a distinct heap object
System.out.println(a == c.intern());  // true  — intern() returns the pooled reference
```

**Pourquoi c'est un piège :** les candidats disent souvent « les chaînes sont poolées » de façon générale, sans
la réserve sur `new String(...)` — un recruteur enchaînera immédiatement avec exactement cette ligne pour voir
si la distinction est réellement comprise, et pas mémorisée comme un fait isolé.

**Compléments sur le pool :** `String d = "hel" + "lo";` est une constante calculée à la compilation, donc `a == d` est
`true`, alors que `String part = "hel"; a == part + "lo"` est `false` (concaténation à l'exécution, donc nouvel objet).
`new String("hello")` crée 1 ou 2 objets : celui du heap, plus le littéral `"hello"` dans le pool s'il n'y est pas encore.

#### Q10. 🟢 Quelle est la différence entre `==` et `.equals()` ? {#double-equals-vs-equals}
**Réponse :** `==` compare ce que les variables *contiennent* : pour les primitifs c'est la valeur, pour les références
c'est l'identité de l'objet (les deux variables pointent-elles vers exactement le même objet du tas ?). `.equals()` est
une méthode qui demande à l'objet s'il se considère *logiquement* égal à un autre. `Object.equals()` se comporte par
défaut comme `==`, donc une classe qui ne la redéfinit pas a une sémantique d'identité ; `String`, les types enveloppes,
`List`, `Set`, `LocalDate` et les records la redéfinissent pour comparer le contenu. Règle pratique : `==` pour les
primitifs, les enums et les tests de `null` ; `.equals()` (ou `Objects.equals(a, b)` quand `a` peut être `null`) pour le
reste. Placez toujours l'opérande non nul connu à gauche (`"PAID".equals(status)`) ou utilisez `Objects.equals` pour
éviter une `NullPointerException`.

**Exemple :**

```java
String a = new String("rdv");
String b = new String("rdv");
System.out.println(a == b);        // false : deux objets différents
System.out.println(a.equals(b));   // true : mêmes caractères
System.out.println(a == "rdv");    // false : le littéral "rdv" vit dans le pool de chaînes
System.out.println(a.intern() == "rdv"); // true, mais ne bâtissez pas de logique dessus

record Slot(String doctorId, LocalDateTime start) {}
new Slot("d1", t).equals(new Slot("d1", t)); // true : un record génère equals sur tous ses composants
```

**Pourquoi c'est un piège :** les littéraux de chaîne sont mis en pool, donc `"a" == "a"` vaut `true` et un test rapide
donne l'impression que `==` est correct, jusqu'à ce qu'une valeur vienne d'une saisie, d'une base de données ou de
`new String(...)` et que la comparaison échoue silencieusement en production. C'est pareil avec les nombres encapsulés
(voir [Java Q4](java-core-jvm.md#autoboxing-trap-integer)). Et redéfinir `equals` sans `hashCode` casse les collections à hachage
(voir [Java Q27](java-core-jvm.md#equals-hashcode-contract-breaks-override)).

#### Q11. 🟢 Quand utiliser `StringBuilder` plutôt que `+`, et qu'est-ce que `StringBuffer` ? {#stringbuilder-vs-string-concat-stringbuffer}
**Réponse :** `String` est immuable, donc chaque `+` crée une nouvelle chaîne. Un seul `a + b` convient (le compilateur
l'optimise), mais **dans une boucle** chaque itération recopie tout ce qui est déjà construit : `O(n²)`. `StringBuilder`
est un tampon modifiable : `append` sur place, puis un seul `toString()`. `StringBuffer` est l'ancienne version
synchronisée (thread-safe, plus lente) ; personne ne partage un builder entre threads, donc utilisez `StringBuilder`.
Pour joindre des collections, `String.join(", ", list)` ou `Collectors.joining` est encore plus simple.

**Exemple :**

```java
// Lent : une nouvelle String par itération
String csv = "";
for (String id : ids) csv += id + ",";

// Rapide
StringBuilder sb = new StringBuilder();
for (String id : ids) sb.append(id).append(',');
if (sb.length() > 0) sb.setLength(sb.length() - 1);   // retire la virgule finale
String result = sb.toString();

String joined = String.join(",", ids);                // le plus simple ici
```

**Pourquoi c'est important :** avec 100 000 identifiants, la version `+=` peut prendre des secondes et allouer des gigaoctets de
déchets ; le builder prend des millisecondes.

#### Q12. 🟢 Comment formater des chaînes et utiliser les expressions régulières en Java ? {#string-format-text-blocks-regex}
**Réponse :** Pour formater : `String.format("%s a payé %.2f EUR", name, amount)` ou `"...".formatted(args)` (`%s` chaîne,
`%d` entier, `%.2f` deux décimales, `%n` saut de ligne). Les **blocs de texte** (`"""`, Java 15) contiennent du texte
multiligne (JSON, SQL) sans échappements. Pour les regex, `Pattern.compile` une seule fois (coûteux) et réutilisez le
`Pattern` ; `Matcher.matches()` teste la chaîne **entière**, `find()` cherche une correspondance n'importe où, et les
groupes `(...)` extraient des morceaux ; les groupes nommés `(?<year>\d{4})` sont plus lisibles. Utiles : `split`,
`replaceAll`, `strip`, `isBlank`, `repeat`, `lines`.

**Exemple :**

```java
String msg = "%s a payé %.2f EUR".formatted("Alice", 12.5);     // Alice a payé 12,50 EUR (selon la Locale)

String json = """
    {"user": "%s", "active": true}
    """.formatted("alice");

private static final Pattern ORDER_ID = Pattern.compile("ORD-(?<year>\\d{4})-(?<seq>\\d+)");  // compilé une fois

Matcher m = ORDER_ID.matcher("ORD-2025-0042");
if (m.matches()) {
    System.out.println(m.group("year"));   // 2025
    System.out.println(m.group("seq"));    // 0042
}
"a1b22c333".replaceAll("\\d+", "#");       // a#b#c#
```

**Pourquoi c'est un piège :** `String.matches(regex)` recompile le motif à chaque appel, et un motif mal écrit (`(a+)+$`)
peut provoquer un retour arrière catastrophique sur une entrée forgée (ReDoS). N'exécutez jamais une regex fournie par
l'utilisateur sur de grandes entrées.

#### Q13. 🟡 Quels bugs causent les jeux de caractères, les encodages et `Locale`, et comment les éviter ? {#charset-utf8-locale-traps}
**Réponse :** Une `String` contient des caractères ; les octets n'apparaissent que lors de la lecture/écriture d'un fichier,
d'un socket ou d'un corps HTTP, et **un encodage doit convertir entre les deux**. Depuis Java 18 le charset par défaut est
UTF-8, mais les JDK plus anciens utilisaient celui de l'OS (`windows-1252` sur beaucoup de machines Windows), donc le même
code produisait des octets différents selon les serveurs. Nommez toujours le charset (`StandardCharsets.UTF_8`). De plus,
`char`/`length()` comptent des *unités* UTF-16 : un emoji a une longueur de 2, utilisez `codePointCount` pour les vrais
caractères. **`Locale`** change le format des nombres/dates/casse : `String.format("%.2f", 1.5)` affiche `1,50` sur une
machine française, et `"TITLE".toLowerCase()` en locale turque transforme `I` en `ı` sans point.

**Exemple :**

```java
byte[] bytes = "café".getBytes(StandardCharsets.UTF_8);      // 5 octets : é en prend 2
String back = new String(bytes, StandardCharsets.UTF_8);    // "café"
String broken = new String(bytes, StandardCharsets.ISO_8859_1); // "cafÃ©" : mojibake classique

"😀".length();                         // 2 (paire de substitution UTF-16)
"😀".codePointCount(0, 2);             // 1

String.format(Locale.ROOT, "%.2f", 1.5);   // toujours "1.50" : pour logs, CSV, JSON
"TITLE".toLowerCase(Locale.ROOT);          // "title" quelle que soit la locale
```

**Pourquoi c'est important :** « ça marche chez moi, illisible sur le serveur » et `1,50` dans un JSON sont deux bugs de
locale/charset. Passez `Locale.ROOT` (sortie machine) ou `Locale.FRANCE` (sortie destinée à l'utilisateur) explicitement.

### 4. Programmation orientée objet {#topic-oop}

**Pensez-y ainsi :** une classe est un emporte-pièce, les objets sont les biscuits. L'héritage dit « est un » (un Chien est un Animal) ; la composition dit « a un » (une Voiture a un Moteur), et « a un » est en général le choix le plus sûr.

```java
class Dog extends Animal { }               // est-un
class Car { private final Engine engine; } // a-un
```

#### Q14. 🟢 Que sont une classe, un objet et un constructeur, et dans quel ordre Java initialise-t-il un objet ? {#class-object-constructor-init-order}
**Réponse :** Une **classe** est le plan (champs + méthodes) ; un **objet** est une instance créée avec `new`. Un
**constructeur** porte le nom de la classe, n'a pas de type de retour et initialise le nouvel objet ; si vous n'en écrivez
aucun, le compilateur ajoute un constructeur par défaut sans argument (et le retire dès que vous en écrivez un).
`this(...)` appelle un autre constructeur de la même classe, `super(...)` appelle celui du parent et doit être la première
instruction. Ordre d'initialisation pour `new Child()` : init statique du parent → init statique de l'enfant (une fois par
classe) → puis, par instance : champs/blocs d'initialisation du parent → constructeur du parent → champs/blocs de
l'enfant → constructeur de l'enfant.

**Exemple :**

```java
class Account {
    private final String id;
    private long balanceCents;

    Account(String id) { this(id, 0); }                      // chaîne vers le constructeur principal
    Account(String id, long initial) {
        this.id = Objects.requireNonNull(id);                // valider à la construction : pas d'objet à moitié construit
        this.balanceCents = initial;
    }
}

class Parent { Parent() { System.out.println("1 parent ctor"); } }
class Child extends Parent {
    private String name = "child";                           // s'exécute après Parent()
    Child() { super(); System.out.println("2 child ctor, name=" + name); }
}
new Child();
```

**Pourquoi c'est important :** un champ n'est pas encore initialisé pendant l'exécution du constructeur parent, c'est le piège
du « constructeur qui appelle une méthode redéfinissable » (voir la question rapportée sur ce sujet). Préférez des
constructeurs qui rendent les états invalides impossibles plutôt que des setters.

#### Q15. 🟢 Quels sont les quatre piliers de la POO ? {#four-pillars-oop}
**Réponse :** **Encapsulation** (l'état n'est modifié que par des méthodes qui valident), **abstraction** (le contrat, pas
le comment), **héritage** (le code commun est écrit une fois) et **polymorphisme** (un seul appel, l'implémentation est
choisie à l'exécution). À l'entretien, donner un exemple de code pour chacun.

**Exemple :**

```java
interface PaymentMethod {                         // abstraction : le contrat, pas le comment
    BigDecimal fee(BigDecimal amount);
}

final class Account {                             // encapsulation : l'état ne change que via des méthodes qui valident
    private BigDecimal balance = BigDecimal.ZERO;
    void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) throw new IllegalArgumentException("montant <= 0");
        balance = balance.add(amount);
    }
    BigDecimal balance() { return balance; }
}

abstract class Card implements PaymentMethod {    // héritage : le code commun est écrit une fois
    protected abstract BigDecimal rate();
    public BigDecimal fee(BigDecimal amount) { return amount.multiply(rate()); }
}
class Visa extends Card { protected BigDecimal rate() { return new BigDecimal("0.015"); } }
class Amex extends Card { protected BigDecimal rate() { return new BigDecimal("0.025"); } }

// polymorphisme : un seul appel, l'implémentation est choisie à l'exécution
for (PaymentMethod p : List.of(new Visa(), new Amex())) System.out.println(p.fee(amount));
```

**Pourquoi c'est un piège :** l'encapsulation ne se résume pas à des getters/setters. Un setter public sur `balance`
ruine l'invariant.

#### Q16. 🟢 Surcharge vs redéfinition : quelle différence ? {#overloading-vs-overriding}
**Réponse :** La **surcharge** (*overloading*) est résolue à la **compilation**, d'après la signature et le type
**statique** des arguments. La **redéfinition** (*overriding*) est résolue à l'**exécution** (liaison dynamique), d'après
le type **réel** de l'objet. Autour : `@Override` fait vérifier la redéfinition par le compilateur, le type de retour
peut être covariant, et une méthode `static` est **masquée** et non redéfinie.

**Exemple :**

```java
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }           // surcharge : autre signature
    static String kind() { return "Printer"; }
    Number value() { return 1; }
}
class ColorPrinter extends Printer {
    @Override void print(String s) { System.out.println("Color"); }  // redéfinition
    static String kind() { return "ColorPrinter"; }                  // masquage, pas redéfinition
    @Override Integer value() { return 2; }                          // type de retour covariant
}

Printer p = new ColorPrinter();
Object o = "hi";
p.print(o);     // "Object" : la surcharge est choisie à la compilation, sur le type statique de o
p.print("hi");  // "Color"  : la redéfinition est choisie à l'exécution, sur le type réel de p
p.kind();       // "Printer" : une méthode static dépend du type déclaré
```

#### Q17. 🟢 Interface vs classe abstraite — comment choisir ? {#interface-abstract-class}
**Réponse :** Une **interface** définit une capacité ou un contrat que promet un type (`Comparable`,
`PaymentGateway`). Une classe peut en implémenter plusieurs, et depuis Java 8 les interfaces peuvent porter des
méthodes `default` et `static`, mais aucun état d'instance. Une **classe abstraite** est une implémentation partielle
partagée par une famille de types proches : elle peut avoir des champs, des constructeurs et des helpers `protected`,
et une classe ne peut en étendre qu'une. Choisissez l'interface par défaut, car elle laisse les implémentations libres
d'étendre autre chose et se simule facilement en test. Utilisez une classe abstraite quand les sous-classes partagent
réellement un état et un squelette d'algorithme fixe (Template Method), et gardez la hiérarchie peu profonde. Depuis
Java 17, une **interface sealed** avec des records est souvent meilleure que les deux pour un ensemble fermé de
variantes.

**Exemple :**

```java
public interface PaymentGateway {              // contrat : nombreuses implémentations sans lien
    PaymentResult charge(Money amount, CardToken card);
}

public abstract class BaseImporter {           // état partagé + squelette fixe
    protected final Clock clock;
    protected BaseImporter(Clock clock) { this.clock = clock; }
    public final ImportReport run(Path file) { var rows = parse(file); return store(validate(rows)); }
    protected abstract List<Row> parse(Path file);
    // validate() et store() partagés par tous les importeurs
}
```

**Piège : conflit de méthodes `default`.** Si une classe implémente deux interfaces qui fournissent la même méthode
`default`, elle doit la redéfinir et choisir explicitement.

```java
interface Entity    { default String label() { return "entity"; } }
interface Auditable { default String label() { return "audited"; } }

class Account implements Entity, Auditable {
    @Override public String label() {
        return Auditable.super.label();      // choix explicite ; sans cela : erreur de compilation
    }
}
```

#### Q18. 🟢 Que sont les méthodes `default`, `static` et `private` d'une interface, et pourquoi ont-elles été ajoutées ? {#interface-default-static-private-methods}
**Réponse :** Avant Java 8, ajouter une méthode à une interface cassait tous les implémenteurs. Une **méthode `default`** a un
corps que les implémenteurs héritent (et peuvent redéfinir), ce qui permet aux bibliothèques d'évoluer : `List.sort`,
`Collection.removeIf`, `Map.getOrDefault` ont été ajoutées ainsi. Une méthode **`static`** est un utilitaire qui vit avec
l'interface (`List.of`, `Comparator.comparing`) et n'est pas héritée. Une méthode **`private`** (Java 9) partage du code
entre méthodes default sans l'exposer. Si deux interfaces fournissent la même méthode default, la classe doit la redéfinir
et peut en choisir une explicitement avec `Interface.super.method()` (la solution au « problème du diamant »). Les
interfaces ne peuvent toujours pas porter d'état d'instance.

**Exemple :**

```java
interface Notifier {
    void send(String to, String body);                         // abstraite : à implémenter

    default void sendAll(List<String> tos, String body) {      // default : comportement offert
        tos.forEach(t -> send(t, normalize(body)));
    }
    private String normalize(String s) { return s.strip(); }   // aide privée, Java 9
    static Notifier noop() { return (to, body) -> {}; }        // fabrique statique
}
```

#### Q19. 🟢 Composition ou héritage : lequel choisir ? {#composition-vs-inheritance}
**Réponse :** « Favor composition over inheritance ». L'héritage exprime une relation « est un » et couple la sous-classe
à l'implémentation de son parent ; la composition exprime « a un » et n'expose que ce qui a du sens. Contre-exemple du JDK :
`Stack` hérite de `Vector` et en expose toutes les méthodes. Voir aussi
[Préférez la composition à l'héritage](../best-practices/java.md) pour l'exemple `HashSet`.

**Exemple :**

```java
// Contre-exemple du JDK : Stack hérite de Vector et en expose toutes les méthodes
Stack<Integer> s = new Stack<>();
s.push(1);
s.add(0, 99);   // insère au fond de la pile : l'invariant LIFO est cassé

// Composition : on n'expose que ce qui a du sens
final class LifoStack<E> {
    private final Deque<E> items = new ArrayDeque<>();
    void push(E e) { items.push(e); }
    E pop() { return items.pop(); }
    boolean isEmpty() { return items.isEmpty(); }
}
```

#### Q20. 🟢 Couplage, cohésion et loi de Déméter : que faut-il savoir dire ? {#coupling-cohesion-law-of-demeter}
**Réponse :** On vise un **couplage faible** (peu de dépendances entre classes) et une **cohésion forte** (une classe
regroupe ce qui change ensemble). La **loi de Déméter** (« ne parle qu'à tes amis proches ») en est la règle pratique :
on ne traverse pas la structure interne d'un objet, on demande à celui qui détient l'information.

**Exemple :**

```java
// Couplage fort : l'appelant dépend de toute la structure interne
String city = order.getCustomer().getAddress().getCity();

// Mieux : on demande à l'objet qui détient l'information
String city = order.shippingCity();
```

Cohésion forte : `Order` porte les règles qui portent sur ses propres données (total, statut), au lieu de les laisser dans
un `OrderService`.

#### Q21. 🟢 Comment les modificateurs d'accès et les packages servent-ils l'encapsulation en pratique ? {#access-modifiers-packages-support-encapsulation}
**Réponse :** Quatre niveaux : `private` (la classe seule), package-private (sans mot-clé : même package), `protected`
(package plus sous-classes) et `public`. Utilisez la **visibilité la plus restreinte qui fonctionne** : champs privés,
helpers privés ou package-private, et seule la vraie API publique. Le package-private est sous-utilisé : dans une
organisation par fonctionnalité (`order/`, `payment/`), seuls la façade de service et les DTO doivent être publics, et
le repository et les classes internes restent package-private, pour que les autres packages ne puissent pas
contourner le service. Pour l'imposer entre modules, utilisez les `exports` JPMS (voir la section expert) ou des règles
ArchUnit.

**Les quatre niveaux en détail :**

| Modificateur | Même classe | Même package | Sous-classe (autre package) | Partout |
|---|:-:|:-:|:-:|:-:|
| `private` | oui | | | |
| *(défaut)* | oui | oui | | |
| `protected` | oui | oui | oui (par héritage) | |
| `public` | oui | oui | oui | oui |

```java
package com.bank.core;

public class Account {
    private BigDecimal balance;        // seulement Account
    String branchCode;                 // tout le package com.bank.core
    protected void audit() { }         // package + sous-classes, même ailleurs
    public BigDecimal balance() { return balance; }
}

package com.bank.savings;

class SavingsAccount extends Account {
    void close() {
        audit();                       // OK : accès hérité via this
        // new Account().audit();      // erreur : autre package, et pas via l'héritage
        // branchCode = "X";           // erreur : package-private
    }
}
```

**Pièges :**
- `protected` est **plus ouvert** que le défaut : il inclut tout le package. Beaucoup de candidats pensent « classe +
  sous-classes seulement ».
- Une classe de premier niveau ne peut être que `public` ou package-private. `private` et `protected` ne s'appliquent
  qu'aux membres et aux classes imbriquées.
- Une redéfinition ne peut pas réduire la visibilité : une méthode `public` reste `public` dans la sous-classe.
- Les modules (Java 9+) ajoutent un niveau au-dessus : une classe `public` d'un package non exporté reste invisible hors
  du module.

**Usage réel :** tout `private` par défaut, puis ouvrir au besoin. Le package-private est idéal pour les classes
d'implémentation et pour tester sans tout rendre `public`.

#### Q22. 🟢 Que signifient `final` et `static` sur une variable, une méthode et une classe ? {#final-static-variable-method-class}
**Réponse :** Variable `final` : affectée exactement une fois. Pour une référence, la référence ne peut pas changer,
mais l'objet pointé le peut encore (`final List` n'est pas une liste immuable). Méthode `final` : ne peut pas être
redéfinie. Classe `final` : ne peut pas être étendue (`String`, records). `static` signifie que le membre appartient à
la **classe**, pas à une instance : une seule copie partagée par toutes les instances, accessible sans objet.
`static final` avec une valeur immuable est une constante. Attention à **l'état statique mutable** : il est partagé
entre threads et entre tests, survit d'une classe de test à l'autre dans la même JVM, et cause souvent fuites et tests
instables.

**Exemple :**

```java
final List<String> names = new ArrayList<>();
names.add("Ada");                 // ok : la liste est mutable
// names = new ArrayList<>();     // erreur de compilation : la référence est final
static final List<String> ROLES = List.of("ADMIN", "USER");   // une vraie constante : valeur immuable
```

**Méthode `static` en détail :** une méthode `static` appartient à la classe, pas à une instance : elle n'a ni `this` ni
`super`. Elle ne peut donc pas accéder **directement** aux champs et méthodes d'instance, mais elle peut tout à fait les
utiliser **via une référence d'objet**. Formulation à éviter, trop forte : « une méthode static ne peut contenir que des
attributs static et appeler des méthodes static ».

```java
class Counter {
    private int value;                 // membre d'instance
    private static int created;        // membre de classe

    static Counter create() {
        created++;                     // OK : membre static
        // value++;                    // erreur : quel objet ? il n'y a pas de this
        Counter c = new Counter();
        c.value = 10;                  // OK : accès via une référence explicite
        return c;
    }

    void inc() {
        value++;
        created++;                     // une méthode d'instance voit aussi les membres static
    }
}
```

**Pièges :**
- Une méthode `static` n'est **pas redéfinie** mais **masquée** : l'appel dépend du type déclaré, pas du type réel (voir
  l'exemple `Printer.kind()` dans la question sur la surcharge et la redéfinition).
- `counter.create()` compile (avec un avertissement) mais appelle bien la méthode de classe : écrire `Counter.create()`.
- Un champ `static` mutable est un état global partagé entre threads : à éviter, ou à protéger.

**Usage réel :** fabriques (`List.of`, `Optional.of`, `Money.of`), utilitaires sans état (`Math`, `Objects`,
`Collections`), constantes `static final`.

#### Q23. 🟢 Qu'est-ce qu'un bloc `static`, et quand s'exécute-t-il ? {#static-block-init-order}
**Réponse :** Un bloc `static { ... }` est exécuté **une seule fois**, à l'initialisation de la classe, c'est-à-dire à sa
première utilisation active : `new`, appel d'une méthode `static`, lecture d'un champ `static` non constant,
`Class.forName(...)`, ou initialisation d'une sous-classe. Il sert à initialiser des champs `static` qui demandent plus
qu'une expression. Ordre à retenir : **static parent → static enfant**, puis à chaque `new` : **instance parent →
constructeur parent → instance enfant → constructeur enfant**. Dans une classe, champs `static` et blocs `static`
s'exécutent dans l'ordre du fichier.

**Exemple :**

```java
class Parent {
    static { System.out.println("1. static Parent"); }
    { System.out.println("3. bloc d'instance Parent"); }
    Parent() { System.out.println("4. constructeur Parent"); }
}

class Child extends Parent {
    static { System.out.println("2. static Child"); }
    { System.out.println("5. bloc d'instance Child"); }
    Child() { System.out.println("6. constructeur Child"); }
}

new Child();   // 1, 2, 3, 4, 5, 6
new Child();   // 3, 4, 5, 6 : les blocs static ne repassent jamais

class Rates {
    static final Map<String, BigDecimal> FX;
    static {
        Map<String, BigDecimal> m = new HashMap<>();
        m.put("USD", new BigDecimal("1.0850"));
        m.put("GBP", new BigDecimal("0.8420"));
        FX = Map.copyOf(m);            // immuable une fois publié
    }
}
```

**Pièges :**
- Si le bloc lève une exception : `ExceptionInInitializerError` au premier accès, puis `NoClassDefFoundError` à **chaque**
  accès suivant. La classe est inutilisable jusqu'au redémarrage (voir [Java Q73](java-core-jvm.md#class-initialization-itself-deadlock-static)).
- Lire une constante de compilation (`static final String NAME = "x"`) ne déclenche pas l'initialisation : la valeur est
  recopiée par le compilateur.
- L'initialisation est thread-safe (verrou de la JVM), c'est ce qu'exploite le *holder idiom* du Singleton. Mais deux
  classes qui s'initialisent mutuellement depuis deux threads peuvent se bloquer.

**Usage réel :** charger un driver JDBC (historique : `Class.forName`), remplir une table de correspondance, enregistrer
des plugins. Aujourd'hui, on préfère souvent `Map.of(...)` ou un bean Spring.

#### Q24. 🟢 Que sont les classes imbriquées, internes, locales et anonymes, et quand utiliser chacune ? {#nested-inner-local-anonymous-classes}
**Réponse :** Une classe déclarée dans une autre. Classe **imbriquée statique** : simple espace de noms, sans lien avec une
instance externe (`Map.Entry`, builders). Classe **interne** (non statique) : chaque instance garde une référence cachée
vers son instance externe et peut lire ses champs ; cette référence cachée est une source classique de fuite mémoire.
Classe **locale** : déclarée dans une méthode. Classe **anonyme** : implémentation ponctuelle sans nom d'une interface ou
classe abstraite ; aujourd'hui une lambda la remplace quand le type est une interface fonctionnelle. Par défaut, imbriquée
`static` ; ne rendez une classe interne que si elle a vraiment besoin de l'instance externe.

**Exemple :**

```java
class Order {
    private final List<Line> lines = new ArrayList<>();

    static class Builder {                       // imbriquée statique : pas besoin d'instance d'Order
        Order build() { return new Order(); }
    }
    class Line {                                 // interne : capture Order.this
        int index() { return lines.indexOf(this); }
    }
}
Order.Builder b = new Order.Builder();
Order.Line l = new Order().new Line();           // nécessite une instance externe

Comparator<String> byLen = new Comparator<>() {  // anonyme
    @Override public int compare(String a, String c) { return Integer.compare(a.length(), c.length()); }
};
Comparator<String> byLen2 = Comparator.comparingInt(String::length);   // la lambda la remplace
```

**Pourquoi c'est un piège :** une classe interne/anonyme créée dans un endroit à longue durée de vie (listener, cache) garde
tout l'objet externe en vie, qui n'est alors jamais collecté.

#### Q25. 🟢 Que peut faire un `enum` Java au-delà d'une liste de constantes ? {#enums-fields-methods-enummap}
**Réponse :** Un enum est une classe dont les instances sont en nombre fixe. Il peut avoir des champs, un constructeur, des
méthodes, implémenter des interfaces, et même donner à chaque constante son propre corps de méthode. Il est typé (un
paramètre `Status` ne peut pas recevoir une chaîne arbitraire), fonctionne dans `switch`, fournit `values()`,
`valueOf(String)` (lève une exception si le nom est inconnu), `ordinal()` et `name()`, et c'est un singleton parfait.
`EnumMap`/`EnumSet` reposent sur des tableaux et sont bien plus rapides que `HashMap`/`HashSet` pour des clés enum.
Comparez les enums avec `==`. Ne persistez pas `ordinal()` (réordonner les constantes corrompt silencieusement les
données) ; stockez le nom ou un code explicite.

**Exemple :**

```java
enum OrderStatus {
    NEW("N", true), PAID("P", true), SHIPPED("S", false), CANCELLED("C", false);

    private final String code;
    private final boolean cancellable;
    OrderStatus(String code, boolean cancellable) { this.code = code; this.cancellable = cancellable; }

    boolean canCancel() { return cancellable; }
    static OrderStatus fromCode(String c) {
        return Arrays.stream(values()).filter(s -> s.code.equals(c)).findFirst()
                     .orElseThrow(() -> new IllegalArgumentException("Unknown status " + c));
    }
}
Map<OrderStatus, Integer> countByStatus = new EnumMap<>(OrderStatus.class);
countByStatus.merge(OrderStatus.PAID, 1, Integer::sum);
```

**Pourquoi c'est important :** `@Enumerated(EnumType.ORDINAL)` de JPA est le défaut et casse le jour où quelqu'un insère une
constante au milieu ; utilisez `EnumType.STRING`.

#### Q26. 🟢 Quelles méthodes tout objet hérite-t-il de `Object`, et lesquelles faut-il redéfinir ? {#object-methods-tostring-clone-getclass}
**Réponse :** `toString()` (défaut `Classe@hash`, inutile dans les logs : redéfinissez-la), `equals()` et `hashCode()`
(à redéfinir ensemble), `getClass()` (type à l'exécution ; final), `wait/notify/notifyAll` (coordination de threads,
final), `clone()` (protégée) et `finalize()` (dépréciée pour suppression : à ne jamais utiliser). **`clone()` est cassée par
conception** : `Cloneable` est une interface marqueur vide, `clone()` fait une copie superficielle et lève une exception
vérifiée. Préférez un constructeur de copie, une fabrique statique ou une méthode de type `with` sur un record. Ne mettez
jamais de secrets (mots de passe, jetons) dans `toString()`, car ils finissent dans les logs.

**Exemple :**

```java
class Customer {
    private final String name; private final List<String> tags;
    Customer(String name, List<String> tags) { this.name = name; this.tags = List.copyOf(tags); }

    Customer(Customer other) { this(other.name, other.tags); }          // constructeur de copie : clair et sûr

    @Override public String toString() { return "Customer[name=" + name + ", tags=" + tags + "]"; }
}
// Piège de la copie superficielle avec clone() ou une copie naïve : les deux objets partagent la même liste interne.
int[][] a = {{1}, {2}};
int[][] b = a.clone();
b[0][0] = 99;                 // a[0][0] vaut aussi 99 : seul le tableau externe a été copié
```

**Pourquoi c'est important :** avec Lombok ou les records, `toString`/`equals`/`hashCode` sont générés, mais vous devez
quand même décider quels champs y participent (excluez les collections JPA paresseuses et les données sensibles).

#### Q27. 🟢 Quel est le contrat `equals`/`hashCode`, et que se passe-t-il si on n'en redéfinit qu'un ? {#equals-hashcode-contract-breaks-override}
**Réponse :** Si `a.equals(b)` est vrai, alors `a.hashCode() == b.hashCode()` doit aussi être vrai. Des hash codes
égaux n'impliquent pas l'égalité (les collisions sont permises). `equals` doit être réflexive, symétrique, transitive,
cohérente et renvoyer false pour `null`. Redéfinir `equals` sans `hashCode` casse les collections à hachage : deux
objets « égaux » tombent dans des buckets différents, donc `set.contains(copie)` renvoie false et un `HashSet` accepte
des doublons. Basez les deux méthodes sur les mêmes champs immuables. Les records génèrent les deux à partir de tous
leurs composants. Pour ce que cela donne à l'intérieur d'une `HashMap`, voir [Q45](#happens-inside-hashmap-put-get) et [Q46](#mutable-object-field-based-hashcode).

**Exemple :**

```java
class Email {
    private final String value;
    Email(String v) { value = v.toLowerCase(); }
    @Override public boolean equals(Object o) { return o instanceof Email e && value.equals(e.value); }
    // hashCode() manquant !
}
Set<Email> set = new HashSet<>(List.of(new Email("a@x.io")));
set.contains(new Email("A@x.io"));   // false — hash d'identité différent, mauvais bucket
```

### 5. Exceptions et ressources {#topic-exceptions}

**Pensez-y ainsi :** une exception est une alarme incendie. Soit on la traite là où l'on peut vraiment agir (évacuer), soit on la laisse remonter à quelqu'un qui le peut. Ne jamais débrancher l'alarme (`catch` vide).

```java
try (var in = Files.newBufferedReader(path)) { /* fermé automatiquement */ }
```

#### Q28. 🟢 Décrivez la hiérarchie des exceptions {#exception-hierarchy-error-vs-exception}
**Réponse :** Tout part de `Throwable`, qui a deux branches. `Error` : problèmes graves de la JVM, qu'on n'attrape pas.
`Exception` : problèmes que l'application peut traiter. Parmi les `Exception`, `RuntimeException` et ses sous-classes sont
**unchecked** (le compilateur n'impose rien) ; toutes les autres sont **checked** (il faut les attraper ou les déclarer
avec `throws`). Techniquement on peut attraper une `Error` (`catch (Throwable t)`), mais elle signale un état de la JVM dont
on ne peut pas se remettre de façon fiable (`OutOfMemoryError`, `StackOverflowError`). Seule exception tolérée : un
gestionnaire de dernier niveau qui journalise puis laisse mourir le thread ou le processus. En production :
`-XX:+HeapDumpOnOutOfMemoryError` et redémarrage par l'orchestrateur.

```text
Throwable
├── Error                                   unchecked : ne pas attraper
│   ├── VirtualMachineError
│   │   ├── OutOfMemoryError
│   │   └── StackOverflowError
│   ├── LinkageError
│   │   ├── NoClassDefFoundError
│   │   └── ExceptionInInitializerError
│   └── AssertionError
└── Exception                               checked
    ├── IOException
    │   ├── FileNotFoundException
    │   └── FileSystemException → NoSuchFileException
    ├── SQLException
    ├── InterruptedException
    ├── ReflectiveOperationException → ClassNotFoundException
    └── RuntimeException                    unchecked
        ├── NullPointerException
        ├── IllegalArgumentException → NumberFormatException
        ├── IllegalStateException
        ├── ArithmeticException
        ├── ClassCastException
        ├── IndexOutOfBoundsException → ArrayIndexOutOfBoundsException
        ├── UnsupportedOperationException
        ├── ConcurrentModificationException
        └── (Spring) DataAccessException, (JPA) PersistenceException
```

**À dire :**
- **Checked** : échec prévisible et récupérable, hors du contrôle du programme (fichier absent, réseau). Le compilateur
  force l'appelant à décider.
- **Unchecked** : bug ou contrat violé (`null`, argument invalide). Le corriger plutôt que l'attraper.
- Dans une application Spring, les erreurs métier sont en général des `RuntimeException` : elles traversent les couches et
  déclenchent le rollback de `@Transactional` (qui, par défaut, **ne fait pas** de rollback sur une checked, sauf avec
  `@Transactional(rollbackFor = Exception.class)`).

**Exemple :**

```java
// Exception métier : unchecked, avec le contexte utile au diagnostic
class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(String accountId, BigDecimal requested) {
        super("Solde insuffisant sur " + accountId + " pour " + requested);
    }
}

// Envelopper sans perdre la cause
try {
    return Files.readString(path);
} catch (IOException e) {
    throw new UncheckedIOException("Lecture impossible : " + path, e);   // la cause est conservée
}
```

**Pièges :**
- `ClassNotFoundException` (checked, chargement dynamique par nom) vs `NoClassDefFoundError` (`Error`, classe présente à la
  compilation mais absente ou cassée à l'exécution).
- Ne jamais avaler une exception (`catch (Exception e) {}`) ni perdre la cause (`throw new X(e.getMessage())` au lieu de
  `new X(msg, e)`).
- `catch (InterruptedException e)` : restaurer le statut avec `Thread.currentThread().interrupt()`.

Voir [Java Q29, checked vs unchecked](java-core-jvm.md#checked-unchecked-exceptions-design-trade).

#### Q29. 🟡 Exceptions checked vs unchecked — quel est le véritable compromis de conception ? {#checked-unchecked-exceptions-design-trade}
**Réponse :** Les exceptions checked (sous-classes de `Exception` mais pas de `RuntimeException`) doivent être
déclarées ou attrapées — le compilateur force l'appelant à reconnaître un mode de défaillance spécifique et
récupérable (par ex. `IOException`). Les exceptions unchecked (`RuntimeException` et ses sous-classes)
n'exigent aucune déclaration et signalent typiquement des erreurs de programmation (`NullPointerException`,
`IllegalArgumentException`) dont on ne s'attend pas à ce que les appelants se remettent localement. Le
compromis en pratique : les exceptions checked documentent et imposent la gestion de conditions réellement
récupérables, mais surutilisées (ou utilisées pour des choses dont un appelant ne peut pas se remettre de
façon significative) elles poussent les équipes vers du boilerplate `catch (Exception e) {}` qui avale toute la valeur
de l'exception — c'est pourquoi la plupart des frameworks Java modernes (y compris la hiérarchie `DataAccessException` de Spring)
privilégient délibérément les exceptions unchecked et réservent les checked aux défaillances réellement récupérables
et exploitables par l'appelant. Un piège connexe à nommer explicitement : `catch (Exception e) {}`
(ou pire, `catch (Throwable t) {}`) avale aussi silencieusement les exceptions unchecked et même les
`Error` qui n'étaient jamais censées être attrapées, donc l'instinct « attrapons tout »
ne cache pas seulement le boilerplate des exceptions checked — il peut cacher un vrai bug ou même masquer une
`OutOfMemoryError` qui aurait dû faire planter le processus bruyamment.

**Exemple :**

```java
// Checked: caller is forced to decide how to handle a recoverable failure.
void readConfig() throws IOException {
    Files.readString(Path.of("config.yml"));
}

// The lazy "fix" that defeats the point of checked exceptions:
try {
    readConfig();
} catch (Exception e) {
    // swallows IOException *and* any RuntimeException *and* would even
    // catch an AssertionError if the catch clause used Throwable instead
}
```

**Pourquoi c'est un piège :** la « solution » à laquelle les candidats recourent sous la pression de l'entretien —
`catch (Exception e) {}` — est exactement l'anti-pattern que la question cherche à débusquer ; une réponse senior
explique pourquoi c'est pire que des exceptions checked ou unchecked bien utilisées.

#### Q30. 🟢 Comment concevoir ses propres exceptions, et que signifient `throw`, `throws` et le chaînage d'exceptions ? {#custom-exceptions-throw-throws-cause}
**Réponse :** `throw` lève un objet exception maintenant ; `throws` dans une signature déclare les exceptions *vérifiées*
qu'une méthode peut propager. Une exception personnalisée étend `RuntimeException` (non vérifiée, le défaut moderne) ou
`Exception` (vérifiée, seulement si l'appelant peut réalistement récupérer). Donnez-lui un nom parlant, des champs de
contexte (l'id introuvable) et un constructeur acceptant une **cause**. Quand vous attrapez une exception de bas niveau
pour en lancer une de plus haut niveau, passez toujours l'originale en cause (**chaînage**), sinon la stack trace
d'origine est perdue. N'avalez pas l'exception, et ne faites pas catch-log-rethrow (la même erreur apparaît alors 3 fois
dans les logs).

**Exemple :**

```java
public class OrderNotFoundException extends RuntimeException {
    private final long orderId;
    public OrderNotFoundException(long orderId) {
        super("Order " + orderId + " not found");
        this.orderId = orderId;
    }
    public long getOrderId() { return orderId; }
}

Order load(long id) {
    try {
        return repository.findById(id).orElseThrow(() -> new OrderNotFoundException(id));
    } catch (SQLException e) {
        throw new DataAccessException("Cannot load order " + id, e);   // cause conservée : "Caused by: SQLException"
    }
}
```

#### Q31. 🟢 L'ordre des blocs `catch` a-t-il de l'importance ? {#catch-block-order-multi-catch}
**Réponse :** Oui. Les blocs `catch` sont testés **de haut en bas** et seul le **premier** qui correspond s'exécute. Il faut
donc aller du **plus spécifique au plus général**. Si un `catch` parent précède un `catch` enfant, l'enfant est
inatteignable : c'est une **erreur de compilation**, pas un simple avertissement. Entre types sans lien d'héritage, l'ordre
n'a aucune importance.

**Exemple :**

```java
try {
    String content = Files.readString(path);
    int qty = Integer.parseInt(content.trim());
} catch (NoSuchFileException e) {              // le plus spécifique d'abord
    log.warn("Fichier absent : {}", path);
} catch (IOException e) {                      // puis son parent
    throw new UncheckedIOException(e);
} catch (NumberFormatException e) {            // sans lien avec IOException : position libre
    throw new IllegalArgumentException("Quantité invalide dans " + path, e);
}

// Inversé :
// catch (IOException e) { ... }
// catch (NoSuchFileException e) { ... }       // erreur : exception NoSuchFileException has already been caught
```

**Multi-catch (Java 7).** Factorise le traitement de types **sans lien d'héritage**.

```java
catch (NoSuchFileException | NumberFormatException e) { ... }   // OK
// catch (NoSuchFileException | IOException e)                   // erreur : types liés par héritage
// Dans un multi-catch, e est implicitement final
```

**Pièges :**
- `catch (Exception e)` en premier rend tous les suivants inatteignables (erreur de compilation).
- Le `finally` s'exécute après le `catch` choisi, que le `catch` relance ou non.
- Le compilateur refuse aussi un `catch` d'une exception checked que le bloc `try` ne peut pas lever (`catch (IOException e)`
  autour d'un code sans I/O).

#### Q32. 🟢 `final`, `finally`, `finalize` : quelles différences, et que renvoie une méthode avec un `return` dans `try` et `finally` ? {#final-finally-finalize-return-in-finally}
**Réponse :** `final` est un **mot-clé** : variable affectée une seule fois, méthode non redéfinissable, classe non
héritable. `finally` est un **bloc** toujours exécuté après `try`/`catch`, pour libérer une ressource (remplacé le plus
souvent par try-with-resources). `finalize()` est une **méthode** d'`Object` appelée par le GC avant la destruction, sans
garantie de moment ni d'exécution ; dépréciée pour suppression depuis Java 18 (JEP 421), on utilise try-with-resources ou
`java.lang.ref.Cleaner`. Le `finally` ne s'exécute pas si la JVM s'arrête : `System.exit()`, crash, `kill -9`.

**Exemple :**

```java
static int a() {
    try { return 1; }
    finally { System.out.println("finally"); }   // affiché AVANT que la méthode ne rende 1
}

static int b() {
    int x = 1;
    try { return x; }                          // la valeur 1 est déjà évaluée et mise de côté
    finally { x = 2; }                         // sans effet sur la valeur renvoyée : b() renvoie 1
}

static int c() {
    try { throw new IllegalStateException(); }
    finally { return 3; }                      // renvoie 3 et AVALE l'exception : à proscrire
}
```

#### Q33. 🟡 Que garantit réellement `try-with-resources`, et sur quelle interface repose-t-il ? {#try-resources-guarantee-interface-rely}
**Réponse :** Toute ressource implémentant `AutoCloseable` (ou `Closeable`, qui l'étend et
restreint `close()` à ne lever que `IOException`) déclarée dans les parenthèses du `try(...)` voit son
`close()` appelé automatiquement à la sortie du bloc — normale ou par exception — dans l'ordre **inverse**
de déclaration, sans avoir besoin d'un bloc `finally`. Si le bloc try et `close()` lèvent tous les deux une exception,
c'est celle du bloc try qui est propagée, et l'exception de `close()` lui est rattachée comme exception **suppressed** (récupérable via `getSuppressed()`), plutôt que l'une masque silencieusement
l'autre comme le fait souvent un `try/finally` écrit à la main — une version manuelle qui appelle
`close()` dans `finally` et laisse cet appel lever perdra entièrement l'exception d'origine si
`close()` lève aussi, ce qui est un bug réel et courant dans le code écrit avant Java 7.

**Exemple :**

```java
class Resource implements AutoCloseable {
    private final String name;
    Resource(String name) { this.name = name; System.out.println("open " + name); }
    @Override public void close() { System.out.println("close " + name); }
}

try (Resource r1 = new Resource("A"); Resource r2 = new Resource("B")) {
    System.out.println("using both");
}
// Output: open A, open B, using both, close B, close A — reverse declaration order.
```

**Pourquoi c'est un piège :** les candidats comprennent bien la partie « fermeture automatique » mais connaissent rarement le
mécanisme des exceptions suppressed, qui est exactement le détail qui compte lors du debug d'une
stack trace de production contenant une section « Suppressed: » qu'un lecteur a survolée.

#### Q34. 🟡 Comment journaliser correctement une exception ? {#logging-exceptions-slf4j}
**Réponse :** Utilisez une façade de logs (SLF4J) avec un logger par classe, jamais `System.out` ni `e.printStackTrace()`.
Passez l'exception en **dernier argument** pour que la stack trace complète soit affichée ; `log.error("failed: " +
e.getMessage())` jette la stack trace. Utilisez des placeholders `{}` plutôt que la concaténation (le message n'est
construit que si le niveau est actif). Journalisez une exception **une seule fois**, à la couche qui la traite
(généralement la frontière : contrôleur ou consommateur), pas à chaque couche traversée. Choisissez les niveaux avec soin :
`ERROR` = besoin d'un humain, `WARN` = inattendu mais géré, `INFO` = événements métier, `DEBUG` = diagnostic. Ne journalisez
jamais de secrets ni de données personnelles complètes.

**Exemple :**

```java
private static final Logger log = LoggerFactory.getLogger(PaymentService.class);

try {
    gateway.charge(orderId, amount);
} catch (GatewayTimeoutException e) {
    log.error("Charge failed for order {} amount {}", orderId, amount, e);   // e en dernier : stack trace incluse
    throw new PaymentFailedException(orderId, e);                            // pas de log en plus : traité en amont
}
log.debug("Computed price {}", () -> expensiveToString());                   // forme avec supplier paresseux
```

### 6. Génériques {#topic-generics}

**Pensez-y ainsi :** un générique est une boîte étiquetée : `Box<Pomme>` ne peut contenir que des pommes, et le compilateur vérifie l'étiquette pour qu'aucune surprise ne vous attende à l'ouverture.

```java
List<String> names = new ArrayList<>();   // names.add(42) ne compile pas
```

#### Q35. 🟢 Que sont les génériques, et comment écrire une classe ou une méthode générique ? {#generics-basics-bounded-types}
**Réponse :** Les génériques permettent à une classe ou méthode de travailler avec un type choisi par l'appelant, vérifié à la
compilation : plus de casts, plus de `ClassCastException` à l'exécution : une `List<String>` ne peut contenir que des
chaînes. On déclare un paramètre de type entre chevrons : `class Box<T>` ou une méthode générique `static <T> T
first(List<T> l)`. Les paramètres **bornés** restreignent le type : `<T extends Comparable<T>>` signifie « tout type
comparable à lui-même », donc on peut appeler `compareTo`. Le diamant `new ArrayList<>()` laisse le compilateur inférer le
type. Les primitifs sont interdits comme arguments de type (`List<int>` est illégal : utilisez `List<Integer>`).

**Exemple :**

```java
public class Pair<A, B> {
    private final A left; private final B right;
    public Pair(A left, B right) { this.left = left; this.right = right; }
    public A left() { return left; }
    public B right() { return right; }
}
Pair<String, Integer> p = new Pair<>("age", 30);
int age = p.right();                        // pas de cast

static <T extends Comparable<T>> T max(List<T> list) {
    T best = list.get(0);
    for (T t : list) if (t.compareTo(best) > 0) best = t;
    return best;
}
max(List.of(3, 9, 4));        // 9
max(List.of("b", "z", "a"));  // "z"
```

#### Q36. 🟡 Que signifient `? extends` et `? super`, et comment PECS indique-t-il lequel utiliser ? {#wildcards-extends-super-pecs}
**Réponse :** `List<Dog>` n'est **pas** une `List<Animal>` (les génériques sont invariants), sinon on pourrait ajouter un
`Cat` à une liste de chiens. Les jokers (wildcards) rendent la souplesse. `List<? extends Animal>` = « une liste d'un
certain sous-type d'Animal » : on peut **lire** des `Animal` mais **pas ajouter** (le type exact est inconnu).
`List<? super Dog>` = « une liste de Dog ou d'un parent » : on peut **ajouter** des `Dog` mais lire seulement des `Object`.
**PECS** : *Producer Extends, Consumer Super*. Si le paramètre produit des valeurs pour vous, `extends` ; s'il consomme des
valeurs que vous lui donnez, `super`. `List<?>` signifie « n'importe quoi, en lecture seule comme `Object` ».

**Exemple :**

```java
// La source produit -> extends ; la destination consomme -> super
static <T> void copy(List<? extends T> src, List<? super T> dest) {
    for (T t : src) dest.add(t);
}
List<Integer> ints = List.of(1, 2);
List<Number> nums = new ArrayList<>();
copy(ints, nums);                       // fonctionne : Integer est un Number

static double sum(Collection<? extends Number> c) {   // accepte List<Integer>, Set<Double>...
    double s = 0; for (Number n : c) s += n.doubleValue(); return s;
}
```

**Pourquoi c'est important :** c'est ainsi que sont déclarés `Collections.copy`, `Comparator<? super T>` dans `sort` et
`Stream.map(Function<? super T, ? extends R>)` ; lire les signatures du JDK devient facile une fois PECS compris.

#### Q37. 🟡 Qu'est-ce que le type erasure, et qu'est-ce que cela casse réellement ? {#type-erasure-break}
**Réponse :** L'information de type générique (`List<String>` vs `List<Integer>`) n'existe qu'à la compilation
pour le contrôle de types ; le compilateur l'efface vers des raw types (`List`) avec des casts insérés, donc à
l'exécution les deux ne sont que des `List`. Cela casse : la surcharge de deux méthodes qui ne diffèrent que par
le paramètre de type générique (`void f(List<String>)` et `void f(List<Integer>)` entrent en collision, même
erasure) ; la création d'un tableau générique (`new T[10]` ne compile pas, puisque la JVM a besoin d'un type de
composant concret au point d'allocation) ; et les vérifications `instanceof` contre un type paramétré
(`x instanceof List<String>` n'est pas autorisé — seulement `x instanceof List<?>`). Le mécanisme concret que
le compilateur utilise pour masquer une conséquence de l'erasure est la **bridge method** : lorsqu'une
sous-classe redéfinit une méthode générique avec un type plus spécifique
(`class IntBox extends Box<Integer> { void set(Integer v) { ... } }` redéfinissant
`void set(T v)`), le compilateur génère une bridge method synthétique `set(Object)` qui caste et
délègue à `set(Integer)`, car au niveau du bytecode la signature effacée de la superclasse est
`set(Object)` et il faut bien que quelque chose la satisfasse pour que le polymorphisme (virtual dispatch)
fonctionne correctement. C'est la même raison pour laquelle `List<String>.class` n'existe pas comme objet
distinct de `List<Integer>.class` — il n'y a qu'un seul `List.class` à l'exécution.

**Exemple :**

```java
class Box<T> {
    void set(T value) { }
}
class IntBox extends Box<Integer> {
    @Override void set(Integer value) { } // your source-level override
    // compiler also generates: void set(Object value) { set((Integer) value); }
    // — a synthetic bridge method, visible via IntBox.class.getDeclaredMethods()
}
```

**Pourquoi c'est un piège :** les candidats savent en général dire que l'erasure « supprime l'information de
type générique à l'exécution », mais peu savent expliquer le mécanisme de bridge method qui permet au
polymorphisme de continuer à fonctionner malgré cela — c'est la différence entre réciter le terme et comprendre
ce que le compilateur a dû faire.

### 7. Collections {#topic-collections}

**Pensez-y ainsi :** une `List` est une file numérotée (ordre, doublons permis) ; un `Set` est une liste d'invités (pas de doublons) ; une `Map` est un annuaire (recherche par nom).

```java
Map<String, Integer> stock = new HashMap<>();
stock.merge("apple", 5, Integer::sum);
```

#### Q38. 🟢 `ArrayList` vs `LinkedList`, `HashMap` vs `TreeMap` vs `LinkedHashMap` — comment choisir une collection ? {#arraylist-linkedlist-hashmap-treemap-linkedhashmap}
**Réponse :** Par défaut **`ArrayList`** : mémoire contiguë, accès par index en O(1) et itération rapide grâce aux
caches CPU. `LinkedList` ne gagne qu'en théorie (insertion en O(1) sur un nœud connu) ; en pratique atteindre le nœud
coûte O(n) et chaque nœud est un objet séparé, donc elle est presque toujours plus lente. Pour une file ou une pile,
utilisez **`ArrayDeque`**. Pour les maps : **`HashMap`** pour une recherche en O(1) sans ordre ; **`LinkedHashMap`**
pour garder l'ordre d'insertion (ou d'accès, pour un cache LRU) ; **`TreeMap`** pour des clés triées et des requêtes
par plage (`headMap`, `ceilingKey`) en O(log n). Même logique pour `HashSet`, `LinkedHashSet`, `TreeSet`. En
concurrence, utilisez `ConcurrentHashMap`, pas `Collections.synchronizedMap`. Préférez `List.of`/`Map.of` pour des
données fixes et immuables.

**Exemple :**

```java
Deque<Task> stack = new ArrayDeque<>();                    // ni Stack, ni LinkedList
NavigableMap<LocalDate, Rate> rates = new TreeMap<>();
Rate applicable = rates.floorEntry(invoiceDate).getValue(); // dernier taux à la date ou avant
```

**Pour aller plus loin sur le choix :** `HashSet` est une `HashMap` dont les éléments sont les clés (valeur factice
partagée). `Hashtable` est l'ancêtre synchronisé (chaque méthode verrouille toute la table) et refuse les `null` : à
remplacer par `ConcurrentHashMap`.

| Collection | Accès / recherche | Ajout | Ordre | Quand l'utiliser |
|---|---|---|---|---|
| `ArrayList` | `get(i)` O(1), `contains` O(n) | fin O(1) amorti, milieu O(n) | insertion | le choix par défaut pour une liste |
| `LinkedList` | `get(i)` O(n) | extrémités O(1) | insertion | presque jamais : `ArrayDeque` fait mieux |
| `ArrayDeque` | extrémités O(1) | O(1) | insertion | pile ou file |
| `HashMap` / `HashSet` | O(1) en moyenne | O(1) | aucun | recherche par clé |
| `LinkedHashMap` | O(1) | O(1) | insertion (ou accès : cache LRU) | ordre prévisible |
| `TreeMap` / `TreeSet` | O(log n) | O(log n) | trié | plages : `floorKey`, `subMap`, `headMap` |
| `PriorityQueue` | `peek` O(1) | `offer`/`poll` O(log n) | tas | top K, planification |

Exemple de raisonnement : « Je dois trouver le dernier cours connu à une date donnée » → `TreeMap<LocalDate, BigDecimal>`
puis `floorEntry(date)` en O(log n).

#### Q39. 🟢 Quelles sont les complexités des principales collections, et comment lire la notation Big-O ? {#collections-big-o-complexity}
**Réponse :** Big-O indique comment le coût croît avec le nombre d'éléments `n` : `O(1)` constant, `O(log n)` croissance
minuscule, `O(n)` linéaire, `O(n²)` explosif. En entretien, connaissez ce tableau (cas moyen) :

| Structure | get / contains | add | remove | Remarques |
|---|---|---|---|---|
| `ArrayList` | `O(1)` par index, `O(n)` recherche | `O(1)` amorti en fin, `O(n)` au milieu | `O(n)` | copie de tableau |
| `LinkedList` | `O(n)` | `O(1)` aux extrémités | `O(1)` si on tient le nœud | rarement le bon choix |
| `HashMap` / `HashSet` | `O(1)` | `O(1)` | `O(1)` | pire cas `O(log n)` avec buckets arborescents |
| `TreeMap` / `TreeSet` | `O(log n)` | `O(log n)` | `O(log n)` | trié, requêtes par intervalle |
| `ArrayDeque` | `O(1)` aux extrémités | `O(1)` | `O(1)` | pile et file |
| `PriorityQueue` | `O(1)` peek | `O(log n)` | `O(log n)` | min-heap |

**Exemple :**

```java
// O(n^2) : List.contains est O(n) dans une boucle de n
for (String id : ids) if (!seen.contains(id)) seen.add(id);        // seen est une ArrayList
// O(n) : HashSet.contains est O(1)
Set<String> seenSet = new HashSet<>();
for (String id : ids) seenSet.add(id);                             // add renvoie false pour un doublon
```

**Pourquoi c'est important :** le bug de performance le plus courant en production est un `List.contains`/`indexOf` dans une
boucle ; passez à un `Set` ou une `Map` et 10 minutes deviennent 10 millisecondes.

#### Q40. 🟢 List ou Set : comment choisir ? {#list-vs-set-choose}
**Réponse :** Une `List` est une séquence **ordonnée, indexée, qui accepte les doublons**. Un `Set` est un ensemble **sans
doublons**, sans index, dont l'ordre dépend de l'implémentation. On choisit `Set` quand l'unicité compte ou quand on teste
souvent l'appartenance (`contains` en O(1) pour un `HashSet`, contre O(n) pour une `ArrayList`).

| | `ArrayList` | `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|---|---|
| Doublons | oui | non | non | non |
| Ordre | insertion | aucun | insertion | trié |
| `get(i)` | O(1) | n/a | n/a | n/a |
| `contains` | O(n) | O(1) moyen | O(1) moyen | O(log n) |
| `null` | oui | un seul | un seul | non (NPE) |
| Égalité basée sur | `equals` | `hashCode` + `equals` | `hashCode` + `equals` | `compareTo` / `Comparator` |

**Exemple :**

```java
List<String> isins = List.of("FR001", "US002", "FR001");
Set<String> unique = new HashSet<>(isins);              // [US002, FR001] : ordre imprévisible
Set<String> ordered = new LinkedHashSet<>(isins);       // [FR001, US002] : dédoublonné, ordre conservé
List<String> back = new ArrayList<>(ordered);           // retour à une List si on a besoin d'un index
List<String> viaStream = isins.stream().distinct().toList();   // même résultat en stream

Set<String> blocked = Set.of("RU123", "IR456");
boolean ok = !blocked.contains(isin);                   // O(1) : liste noire, contrôle d'appartenance
```

**Pièges :**
- Un `HashSet` est en réalité une `HashMap` dont les éléments sont les clés : sans `equals`/`hashCode` corrects, les
  doublons passent (voir [Java Q27](java-core-jvm.md#equals-hashcode-contract-breaks-override)).
- Modifier un champ utilisé par `hashCode` après l'insertion rend l'élément introuvable.
- `TreeSet` utilise `compareTo` et non `equals` : `new BigDecimal("2.0")` et `"2.00"` y sont un seul élément, mais deux dans
  un `HashSet`.
- `List.remove(int index)` vs `List.remove(Object o)` : sur une `List<Integer>`, `remove(1)` supprime l'index 1, pas la
  valeur 1.

**Usage réel :** avec JPA, une association `@OneToMany` en `Set` évite la `MultipleBagFetchException`, mais exige un
`equals`/`hashCode` stable sur l'entité.

#### Q41. 🟢 Que sont `Queue`, `Deque` et `PriorityQueue`, et quelle implémentation choisir ? {#queue-deque-priorityqueue-stack}
**Réponse :** `Queue` est FIFO (premier entré, premier sorti) : `offer` ajoute en queue, `poll` retire la tête (renvoie
`null` si vide ; `add`/`remove` lèvent une exception à la place), `peek` regarde sans retirer. `Deque` (« deck ») travaille
aux deux extrémités et remplace la classe héritée `Stack` : utilisez-la comme pile avec `push`/`pop`. `ArrayDeque` est le
choix par défaut pour les deux (rapide, basée sur un tableau, sans null) ; `LinkedList` les implémente aussi mais est plus
lente et plus lourde. `PriorityQueue` est un tas binaire : `poll` renvoie toujours le **plus petit** élément (ou celui
ordonné en premier par votre `Comparator`), en `O(log n)` ; l'itérer ne donne *pas* un ordre trié. Entre threads, utilisez
`BlockingQueue` (voir la question sur les collections concurrentes).

**Exemple :**

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("a"); stack.push("b");
stack.pop();                                     // "b" (LIFO)

Queue<String> queue = new ArrayDeque<>();
queue.offer("first"); queue.offer("second");
queue.poll();                                    // "first" (FIFO)

PriorityQueue<Task> pq = new PriorityQueue<>(Comparator.comparingInt(Task::priority).reversed());
pq.add(new Task("low", 1)); pq.add(new Task("urgent", 9));
pq.poll();                                       // urgent : la plus haute priorité d'abord
// « Les 3 plus grands d'un énorme flux » : garder un min-heap de taille 3 -> O(n log 3)
```

**Pourquoi c'est important :** `Stack` et `Vector` sont des classes héritées synchronisées ; les recruteurs attendent
`ArrayDeque`.

#### Q42. 🟢 Quelles sont les façons d'itérer sur une collection, et laquelle choisir ? {#ways-to-iterate-collection}
**Réponse :** Il y en a six principales : la boucle indexée, la boucle for-each, l'`Iterator` explicite, `ListIterator`,
`forEach` avec une lambda, et les streams. Pour une `Map`, on itère sur `entrySet()`. **Par défaut : la boucle for-each**,
la plus lisible et sûre pour toutes les collections. Les autres répondent à un besoin précis.

**Exemple :**

```java
List<Trade> trades = repo.findAll();

// 1. Boucle indexée : seulement si on a besoin de l'index, et seulement sur une liste à accès direct
for (int i = 0; i < trades.size(); i++) {
    System.out.println(i + " : " + trades.get(i));
}

// 2. For-each : le choix par défaut (compilé en Iterator pour une collection)
for (Trade t : trades) {
    process(t);
}

// 3. Iterator explicite : pour supprimer pendant le parcours
for (Iterator<Trade> it = trades.iterator(); it.hasNext(); ) {
    if (it.next().isCancelled()) it.remove();
}
trades.removeIf(Trade::isCancelled);   // équivalent moderne, plus court

// 4. ListIterator : parcours dans les deux sens, remplacement ou insertion en place
for (ListIterator<String> it = codes.listIterator(); it.hasNext(); ) {
    it.set(it.next().toUpperCase());
}
codes.replaceAll(String::toUpperCase); // équivalent moderne

// 5. forEach + lambda : une action simple par élément
trades.forEach(this::publish);

// 6. Stream : pour transformer, filtrer, agréger
List<String> fxIds = trades.stream()
        .filter(t -> t.desk().equals("FX"))
        .map(Trade::id)
        .toList();
```

**Pour une `Map` :**

```java
// Bien : une seule recherche par entrée
for (Map.Entry<String, BigDecimal> e : balances.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
balances.forEach((account, balance) -> System.out.println(account + " = " + balance));

// Moins bien : keySet + get = une recherche supplémentaire par clé
for (String account : balances.keySet()) {
    System.out.println(account + " = " + balances.get(account));
}
```

**Quelle option choisir ?**

| Besoin | Meilleure option |
|---|---|
| Parcourir simplement | for-each |
| Besoin de l'index | boucle indexée (sur `ArrayList` ou tableau uniquement) |
| Supprimer pendant le parcours | `removeIf`, ou `Iterator.remove()` |
| Modifier chaque élément en place | `replaceAll`, ou `ListIterator.set()` |
| Transformer, filtrer, agréger | stream |
| Clés et valeurs d'une `Map` | `entrySet()` ou `Map.forEach` |
| Sortie anticipée (`break`, `return`) ou exception checked | for-each (impossible dans une lambda `forEach`) |

**Pièges :**
- `list.remove(x)` dans un for-each → `ConcurrentModificationException` (voir [Java Q47](java-core-jvm.md#causes-concurrentmodificationexception-correct-fix)).
- Boucle indexée sur une `LinkedList` : `get(i)` est en O(n), donc le parcours devient O(n²).
- `forEach` avec une lambda n'accepte ni `break` ni `continue` (`return` = `continue`), ni variable locale modifiée.
- Les performances des boucles sont équivalentes sur une `ArrayList` : on choisit pour la lisibilité, pas pour la vitesse.
- Les collections concurrentes (`CopyOnWriteArrayList`, `ConcurrentHashMap`) ont des itérateurs *weakly consistent* : pas de
  `ConcurrentModificationException`, mais pas forcément les dernières modifications.

#### Q43. 🟢 `Comparable` vs `Comparator`, et que signifie PECS pour les génériques ? {#comparable-comparator-pecs-generics}
**Réponse :** `Comparable` définit l'**ordre naturel** d'un type dans la classe elle-même (`compareTo`), et il n'y en a
qu'un. `Comparator` définit un **ordre externe**, on peut donc en avoir plusieurs
(`Comparator.comparing(Order::total).reversed().thenComparing(Order::id)`). Gardez `compareTo` cohérent avec `equals`,
sinon les sets et maps triés se comportent bizarrement (`BigDecimal("1.0")` et `BigDecimal("1.00")` sont égaux selon
`compareTo` mais pas selon `equals`). **PECS** (« Producer Extends, Consumer Super ») indique quel joker utiliser : un
paramètre dans lequel on ne fait que **lire** est un producteur, donc `? extends T` ; un paramètre dans lequel on ne
fait qu'**écrire** est un consommateur, donc `? super T`. C'est pourquoi `Collections.sort(List<T>, Comparator<? super T>)`
accepte un `Comparator<Object>` pour une `List<String>`.

**Exemple :**

```java
static double sum(Collection<? extends Number> nums) {        // producteur : on lit des Number
    return nums.stream().mapToDouble(Number::doubleValue).sum();
}
static void fill(List<? super Integer> out) { out.add(42); }  // consommateur : on écrit des Integer
sum(List.of(1, 2.5, 3L));
fill(new ArrayList<Number>());
```

#### Q44. 🟡 Quelle différence entre `List.of`, `Collections.unmodifiableList` et `List.copyOf` ? {#immutable-collections-listof-unmodifiable-copyof}
**Réponse :** `List.of(...)` (aussi `Set.of`, `Map.of`, Java 9+) crée une collection réellement **immuable** : toute
modification lève `UnsupportedOperationException`, les nulls sont refusés, et `Set.of`/`Map.of` lèvent une exception sur
les doublons. `Collections.unmodifiableList(l)` n'est qu'une **vue** en lecture seule : si quelqu'un détient encore la liste
d'origine et la modifie, votre liste « non modifiable » change aussi. `List.copyOf(l)` crée un **instantané** immuable
(et renvoie la même instance si elle est déjà immuable). Le `toList()` des streams (Java 16) est lui aussi non modifiable.
Immuabilité = pas de copies défensives, partage sûr entre threads.

**Exemple :**

```java
List<String> source = new ArrayList<>(List.of("a", "b"));
List<String> view = Collections.unmodifiableList(source);
List<String> snapshot = List.copyOf(source);

source.add("c");
System.out.println(view);        // [a, b, c]  <- la liste « non modifiable » a changé
System.out.println(snapshot);    // [a, b]     <- stable

List.of("x").add("y");           // UnsupportedOperationException
List.of("x", null);              // NullPointerException

class Team {
    private final List<String> members;
    Team(List<String> members) { this.members = List.copyOf(members); }   // copie défensive une seule fois
    List<String> members() { return members; }                            // exposition sûre
}
```

#### Q45. 🟡 Décrivez ce qui se passe réellement dans `HashMap.put()` et `.get()`, et expliquez pourquoi un mauvais `hashCode()` est un vrai bug de performance. {#happens-inside-hashmap-put-get}
**Réponse :** `put()` calcule `hashCode()`, le disperse avec une fonction de mix interne
(`h ^ (h >>> 16)`, pour replier les bits de poids fort dans les bits de poids faible afin que les tailles de table qui sont de petites puissances de
deux gardent une bonne distribution), et choisit un index de bucket à partir de ce hash modulo la capacité
de la table. Si le bucket est vide, l'entrée y va directement ; sinon, elle est ajoutée à la chaîne de collisions de ce
bucket (une liste chaînée, ou — depuis Java 8, dès qu'un bucket dépasse
`TREEIFY_THRESHOLD` (8) entrées *et* que la table a au moins `MIN_TREEIFY_CAPACITY` (64)
buckets — convertie en arbre rouge-noir équilibré indexé par hash puis par une comparaison de départage)
et comparée via `equals()` pour détecter les clés dupliquées. `get()` fait le même calcul de hash pour
sauter au bon bucket, puis le parcourt/le recherche — O(log n) dans un bucket treeifié, O(n) dans un
bucket en liste. L'arbre repasse aussi en liste à la suppression une fois que le bucket descend sous
`UNTREEIFY_THRESHOLD` (6), donc un bucket ne reste pas un arbre pour toujours s'il n'était qu'un
pic transitoire. Un `hashCode()` qui retourne la même valeur pour de nombreux objets différents (ou pire, une
constante) force chaque clé dans le même bucket, dégradant les lookups de O(1) en moyenne vers
O(log n), la treeification vous sauvant en partie — mais une violation du contrat `hashCode()`/`equals()`
(deux objets égaux avec des hashes différents) est pire que lente : elle produit silencieusement des entrées
*dupliquées* pour des clés logiquement égales, puisque `put()` ne trouve jamais l'existante à
écraser.

**Exemple :**

```java
class BadKey {
    final String id;
    BadKey(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        return o instanceof BadKey k && k.id.equals(id);
    }
    // hashCode() not overridden -> falls back to Object's identity hash.
    // equals() says two BadKeys with the same id are equal, but hashCode()
    // disagrees -> contract violation.
}

Map<BadKey, String> map = new HashMap<>();
map.put(new BadKey("42"), "first");
map.put(new BadKey("42"), "second"); // different identity hash -> different bucket
System.out.println(map.size()); // 2, not 1 — "duplicate" entries for an equal key
```

**Pourquoi c'est un piège :** les candidats récitent « redéfinissez `hashCode()` pour la performance » mais oublient qu'un
contrat `equals()`/`hashCode()` rompu n'est pas un ralentissement — c'est un bug de correction qui
duplique silencieusement les données.

#### Q46. 🟡 Pourquoi un objet mutable avec un `hashCode()` basé sur ses champs est-il dangereux comme clé de `HashMap` ou élément de `HashSet` ? {#mutable-object-field-based-hashcode}
**Réponse :** Une `HashMap`/`HashSet` range une entrée dans un bucket en utilisant le `hashCode()` de la clé *au
moment de l'insertion* et ne le recalcule jamais ([Q45](#happens-inside-hashmap-put-get)). Si un champ qui participe à `hashCode()` /
`equals()` est muté ensuite, l'entrée reste dans l'ancien bucket alors que chaque lookup ultérieur
hashe vers un *autre* — donc `contains()`, `get()` et `remove()` ratent tous un élément qui est
manifestement toujours dans la collection (l'itération le trouve encore). Rien ne lève d'exception : l'entrée est
simplement orpheline. C'est à la fois un bug de correction (l'élément « supprimé » est toujours là, un
`Set` accepte un doublon logique) et une fuite mémoire (l'orphelin ne peut plus jamais être supprimé par clé, donc
il vit aussi longtemps que la collection). Le même échec touche `TreeMap`/`TreeSet` quand le
champ muté participe à `compareTo()`, et il ne touche pas du tout les *valeurs* de `HashMap` — seules
les clés et les membres de set comptent. Les conceptions sûres sont : utiliser des clés immuables (un `record`, une `String`, un
`UUID`, ou l'id immuable de l'entité plutôt que l'entité entière), ou, si vous devez muter,
retirer l'élément d'abord, le muter, puis le réinsérer.

**Exemple :**

```java
class Session {
    final String id;
    String state = "OPEN";             // mutable, and used in hashCode()
    Session(String id) { this.id = id; }

    @Override public boolean equals(Object o) {
        return o instanceof Session s && s.id.equals(id) && s.state.equals(state);
    }
    @Override public int hashCode() { return Objects.hash(id, state); }
}

Set<Session> active = new HashSet<>();
Session s = new Session("a1");
active.add(s);

s.state = "CLOSED";                    // hashCode changes, bucket does not

System.out.println(active.contains(s)); // false — looks in the "CLOSED" bucket
System.out.println(active.remove(s));   // false — cannot be removed by key any more
System.out.println(active.size());      // 1     — still there, and now unreachable by lookup

// Fix: key on the immutable part only.
@Override public boolean equals(Object o) { return o instanceof Session s && s.id.equals(id); }
@Override public int hashCode() { return id.hashCode(); }
```

**Pourquoi c'est un piège :** la classe passe tous les tests unitaires qui construisent l'objet une fois et le recherchent
immédiatement — le bug n'apparaît que lorsque quelque chose mute l'objet *alors qu'il est dans une
collection hashée*, souvent loin de l'endroit où il a été inséré, et le symptôme (un élément « fantôme »)
apparaît bien après la mutation.

#### Q47. 🟡 Qu'est-ce qui cause `ConcurrentModificationException`, et quelle est la bonne correction ? {#causes-concurrentmodificationexception-correct-fix}
**Réponse :** Les collections Java utilisent un itérateur fail-fast reposant sur un champ `modCount` ;
l'itérateur capture `modCount` à sa création et le vérifie à chaque `next()`. Modifier structurellement
la collection (add/remove, pas seulement mettre à jour une valeur via `set()`) en dehors de la propre méthode
`remove()` de l'itérateur — le plus souvent, en appelant `list.remove(x)` dans une
boucle `for (x : list)` — incrémente `modCount` et déclenche la vérification au prochain appel de `next()`. La
vérification n'est volontairement *pas* infaillible : c'est un détecteur au mieux, pas une garantie, donc une
boucle mono-thread remove-puis-break immédiat peut parfois passer sans lever d'exception,
c'est pourquoi « ça a marché dans mon test » n'est pas une preuve de correction ici. La bonne correction est
d'utiliser le propre `Iterator.remove()` de l'itérateur, ou `Collection.removeIf(predicate)`, ou (pour
l'accès concurrent) une collection concurrente comme `CopyOnWriteArrayList` ou `ConcurrentHashMap`,
qui ne lèvent pas cette exception parce qu'elles ne suivent pas les modifications de la même façon — elles
offrent plutôt une itération faiblement cohérente qui peut ou non refléter les changements concurrents, ce qui
est un compromis différent, pas un compromis strictement plus sûr.

**Exemple :**

```java
List<String> names = new ArrayList<>(List.of("Ann", "Bob", "Cid"));

for (String name : names) {
    if (name.equals("Bob")) {
        names.remove(name); // throws ConcurrentModificationException on next()
    }
}

// Fix: drive removal through the iterator itself.
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().equals("Bob")) {
        it.remove(); // safe — updates modCount through the same iterator
    }
}
// Or, more idiomatically:
names.removeIf(n -> n.equals("Bob"));
```

**Pourquoi c'est un piège :** il est facile de « corriger » cela en enveloppant la boucle dans un `try/catch` ou en la convertissant
en boucle par index qui saute un élément après la suppression — les deux cachent un vrai bug au lieu de
le corriger (la version par index saute silencieusement l'élément qui suit celui supprimé).

#### Q48. 🟡 Concevez un cache LRU thread-safe et borné from scratch. Quels sont les vrais compromis ? {#design-thread-safe-bounded-lru}
**Réponse :** Une `LinkedHashMap` en mode access-order (`new LinkedHashMap<>(cap, 0.75f, true)`) avec
`removeEldestEntry` redéfini pour évincer au-delà d'un seuil de taille vous donne la sémantique LRU presque
gratuitement, car le mode access-order re-lie une entrée en queue de la liste doublement chaînée interne
à chaque `get()`, si bien que la tête est toujours l'entrée la moins récemment utilisée — mais elle n'est pas thread-safe
par elle-même, donc on enveloppe l'accès dans un lock unique (`synchronized` ou un `ReentrantReadWriteLock`) ou
on utilise `Collections.synchronizedMap`. Le compromis à ce stade est un lock global unique qui sérialise
chaque lecture, ce qui convient pour une contention faible à modérée mais devient le goulot d'étranglement sous forte
concurrence, puisque même un simple `get()` mute la liste chaînée interne (pour enregistrer l'accès)
et ne peut donc pas être une pure lecture concurrente. Pour un meilleur débit, la vraie réponse est de
segmenter le cache (striped locks, comme l'ancien interne de `ConcurrentHashMap`) ou de recourir à une
bibliothèque dédiée (Caffeine) qui implémente un LRU/LFU approximatif avec des lectures lock-free via un journal
d'accès basé sur un ring buffer et une éviction par échantillonnage — à ce stade vous échangez l'ordre LRU parfait
contre de la concurrence, ce qui est presque toujours le bon compromis pour un cache de production. Le
signal recherché en entretien n'est pas de réciter les internes de Caffeine ; c'est de reconnaître *pourquoi* un LRU naïf et une forte
concurrence sont en tension (chaque lecture est aussi une écriture dans la structure d'ordre).

**Exemple :**

```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LruCache(int capacity) {
        super(capacity, 0.75f, true); // true = access-order, not insertion-order
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity; // evict the head once we exceed capacity
    }

    // Not thread-safe on its own — every public method must go through a lock:
    synchronized V getSafe(K key) { return get(key); }
    synchronized void putSafe(K key, V value) { put(key, value); }
}
```

**Pourquoi c'est un piège :** les candidats s'arrêtent souvent à « utiliser `LinkedHashMap` avec `removeEldestEntry` » comme
si cela répondait à lui seul à « thread-safe » — la question demandait explicitement du thread-safe, et la
solution naïve du lock partout est elle-même l'amorce de la relance sur les compromis de concurrence.

### 8. Java moderne : lambdas, streams, records {#topic-modern-java}

**Pensez-y ainsi :** un stream est une chaîne de montage : les éléments entrent, chaque poste (`filter`, `map`) les transforme, et rien ne bouge tant que le dernier poste (`collect`) ne réclame pas le résultat.

```java
List<String> names = users.stream().filter(User::active).map(User::name).toList();
```

#### Q49. 🟢 Interface fonctionnelle ou lambda : quelle différence ? {#functional-interface-vs-lambda}
**Réponse :** Ce ne sont pas deux choses du même niveau. Une **interface fonctionnelle** est un **type** : une interface
avec **une seule méthode abstraite**. Une **lambda** est une **expression** qui fournit une **implémentation** de cette
méthode. Une lambda n'existe jamais seule : elle a toujours pour type cible une interface fonctionnelle.

**Exemple :**

```java
@FunctionalInterface                  // facultatif, mais le compilateur vérifie qu'il n'y a qu'une méthode abstraite
interface FeeRule {
    BigDecimal apply(BigDecimal amount);                         // la méthode abstraite unique

    default FeeRule capped(BigDecimal max) {                     // autorisé : méthode default
        return amount -> apply(amount).min(max);
    }

    static FeeRule rate(String rate) {                           // autorisé : méthode static
        return amount -> amount.multiply(new BigDecimal(rate));
    }

    boolean equals(Object o);                                    // autorisé : les méthodes d'Object ne comptent pas
}

// Trois façons d'implémenter la même interface
FeeRule anonymous = new FeeRule() {                              // avant Java 8 : classe anonyme
    public BigDecimal apply(BigDecimal amount) { return BigDecimal.ONE; }
};
FeeRule lambda = amount -> amount.multiply(new BigDecimal("0.015"));
FeeRule methodRef = BigDecimal::negate;                          // référence de méthode : lambda abrégée

FeeRule card = FeeRule.rate("0.015").capped(new BigDecimal("50"));
card.apply(new BigDecimal("10000"));                             // 50 : plafonné
```

**Les interfaces fonctionnelles du JDK** (`java.util.function`) : `Function<T, R>` (`T -> R`), `Predicate<T>` (`T ->
boolean`), `Supplier<T>` (`() -> T`), `Consumer<T>` (`T -> void`), `UnaryOperator<T>`, `BinaryOperator<T>`, leurs variantes
`Bi…` et primitives (`IntPredicate`, sans boxing). Et les historiques : `Runnable`, `Callable`, `Comparator`.

**Lambda vs classe anonyme :**

| | Lambda | Classe anonyme |
|---|---|---|
| Cible | interface fonctionnelle uniquement | interface ou classe, plusieurs méthodes possibles |
| `this` | l'instance englobante | l'instance anonyme |
| État | aucun champ propre | peut avoir des champs |
| Compilation | `invokedynamic`, pas de fichier `.class` | un fichier `Outer$1.class` |

**Pièges :**
- Variables capturées : elles doivent être *effectively final*. `int count = 0; list.forEach(x -> count++);` ne compile pas →
  `AtomicInteger`, ou mieux, `list.size()` / un stream.
- Une lambda ne peut pas lever d'exception checked si la méthode de l'interface ne la déclare pas (`Function.apply` ne
  déclare rien).
- `var f = x -> x * 2;` ne compile pas : sans type cible, le compilateur ne sait pas quelle interface implémenter.
- `Comparator` déclare `equals` en abstrait et reste fonctionnelle : les méthodes publiques d'`Object` ne comptent pas.

#### Q50. 🟢 L'annotation `@FunctionalInterface` est-elle obligatoire ? {#functional-interface-annotation-optional}
**Réponse :** Non. Toute interface qui a **exactement une méthode abstraite** est fonctionnelle et accepte une lambda,
annotée ou pas. `@FunctionalInterface` est une **bonne pratique** : elle documente l'intention (« cette interface est faite
pour des lambdas ») et demande au **compilateur de vérifier** la règle. Si quelqu'un ajoute plus tard une deuxième méthode
abstraite, l'erreur tombe sur l'interface elle-même, au lieu de casser toutes les lambdas qui l'utilisent. C'est le même
principe qu'`@Override` : facultatif, mais le compilateur transforme une erreur silencieuse en erreur explicite. Le JDK la
met sur `Function`, `Predicate` ou `Runnable`.

**Exemple :**

```java
// Sans annotation : fonctionne quand même
interface Validator {
    boolean validate(Trade t);
}
Validator positive = t -> t.notional().signum() > 0;      // compile

// Six mois plus tard, quelqu'un ajoute une méthode abstraite :
interface Validator {
    boolean validate(Trade t);
    String errorMessage();                                // l'interface compile toujours...
}
// ... mais chaque lambda, partout dans le code (et chez les équipes qui utilisent la librairie), casse :
// error: incompatible types: Validator is not a functional interface

// Avec annotation : l'erreur est immédiate, au bon endroit
@FunctionalInterface
interface Validator {
    boolean validate(Trade t);
    String errorMessage();
    // error: Unexpected @FunctionalInterface annotation
    //   Validator is not a functional interface: multiple non-overriding abstract methods found
}

// La bonne évolution : une méthode default ne casse rien
@FunctionalInterface
interface Validator {
    boolean validate(Trade t);
    default String errorMessage() { return "invalid trade"; }
}
```

**Pièges :**
- Ne comptent pas comme méthodes abstraites : les méthodes `default`, `static`, et les méthodes publiques d'`Object`
  redéclarées (`equals`, `toString`).
- L'annotation sur une classe, une classe abstraite ou une enum est une erreur de compilation : seules les interfaces
  peuvent être fonctionnelles.
- Une interface qui étend une interface fonctionnelle reste fonctionnelle tant qu'elle n'ajoute pas de méthode abstraite.
- L'annotation est `@Documented` : elle apparaît dans la Javadoc, ce qui informe les utilisateurs de l'API.

#### Q51. 🟢 `map` ou `flatMap` ? Et que sont les méthodes `default`, `var` et les text blocks ? {#default-methods-var-text-blocks}
**Réponse :** `map` transforme chaque élément en **un** résultat ; `flatMap` transforme chaque élément en un **stream** (ou
un `Optional`) puis **aplatit** le tout d'un niveau. Même logique pour `Optional` : `opt.flatMap(this::findOwner)` quand
`findOwner` renvoie déjà un `Optional`. Les méthodes `default` permettent de faire évoluer une interface sans casser ses
implémentations (`List.sort`, `Collection.stream` en Java 8). `var` est une inférence de type locale. Les text blocks
(`"""`) écrivent des chaînes multi-lignes.

**Exemple :**

```java
List<List<String>> byDesk = List.of(List.of("T1", "T2"), List.of("T3"));
byDesk.stream().map(List::stream);                        // Stream<Stream<String>> : un niveau de trop
byDesk.stream().flatMap(List::stream).toList();           // [T1, T2, T3] : aplati

// default : faire évoluer une interface sans casser ses implémentations
interface Priced {
    BigDecimal price();
    default BigDecimal priceWithVat() { return price().multiply(new BigDecimal("1.20")); }
}

var trades = new HashMap<String, List<Trade>>();   // inférence locale ; interdit en champ, en paramètre, avec null
var list = new ArrayList<>();                      // piège : ArrayList<Object>

String json = """
        {"id": "T1", "amount": 100.50}
        """;                                         // indentation commune retirée, saut de ligne final inclus
```

#### Q52. 🟡 Qu'apporte le compact canonical constructor d'un record que `@Data` de Lombok ne garantit pas structurellement ? {#record-compact-canonical-constructor-buy}
**Réponse :** Le compact constructor d'un record (`record Range(int lo, int hi) { Range { if (lo > hi)
throw new IllegalArgumentException(); } }`) exécute la validation *avant* l'affectation des champs, comme partie
intrinsèque de l'unique façon de construire le type — il n'y a ni setter, ni second constructeur, ni builder
basé sur la réflexion capable de le contourner, car les champs d'un record sont `private final` et il n'existe
qu'un seul chemin de constructeur canonique. `@Data` génère une classe mutable avec des setters par défaut ; on
peut toujours obtenir l'immutabilité avec Lombok (`@Value`), mais le record offre cette garantie comme une
fonctionnalité du langage imposée par le compilateur, et non comme une convention qu'un futur mainteneur peut
violer discrètement en ajoutant un setter ou un second constructeur qui saute la validation.

**Exemple :**

```java
record Range(int lo, int hi) {
    Range { // compact constructor — runs before field assignment
        if (lo > hi) throw new IllegalArgumentException("lo > hi");
    }
}

Range r = new Range(5, 1); // throws immediately — no way to construct an invalid Range

@Data
class LombokRange {
    private int lo, hi; // mutable — setLo(999) after construction bypasses any validation
                          // that only lived in a constructor
}
```

**Pourquoi c'est un piège :** « les records et les classes `@Data` sont à peu près la même chose, avec juste
moins de boilerplate » est le mauvais modèle mental — la garantie du record est structurelle (le compilateur
l'impose), alors que l'immutabilité de `@Data` (si tant est qu'on ait pensé à `@Value` à la place) est une
convention qu'un appel de setter ultérieur ou un framework basé sur la réflexion peut violer silencieusement.

#### Q53. 🟡 Comment le pattern matching pour `switch` se combine-t-il avec les sealed types, et pourquoi est-ce important pour l'exhaustivité ? {#pattern-matching-switch-combine-sealed}
**Réponse :** Depuis Java 21, `switch` peut faire du pattern-matching directement sur les sous-types permis d'un
sealed type : `switch (shape) { case Circle c -> ...; case Square s -> ...; case Triangle t -> ...; }`.
Comme `Shape` est `sealed permits Circle, Square, Triangle`, le compilateur connaît l'ensemble complet des
sous-types possibles et peut vérifier que chaque cas est traité *sans* branche `default` — si une nouvelle
forme est ajoutée à `permits` plus tard, chaque switch exhaustif sur `Shape` dans le codebase devient une
erreur de compilation au cas manquant, et non un trou à l'exécution. Cela transforme ce qui était un risque à
l'exécution (oublier de mettre à jour une chaîne de `instanceof`, ou une branche `default` dans un switch à
l'ancienne qui fait silencieusement la mauvaise chose pour un cas auquel personne n'a pensé) en une garantie à
la compilation. La version piège de cette question demande ce qui se passe si vous *ajoutez* une branche
`default` « au cas où » — cela jette entièrement la vérification d'exhaustivité, car le compilateur considère
désormais le switch comme complet, que chaque sous-type permis ait ou non son propre cas, de sorte qu'un
sous-type nouvellement ajouté tombe silencieusement dans `default` au lieu de faire échouer la compilation.

**Exemple :**

```java
sealed interface Shape permits Circle, Square, Triangle {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}
record Triangle(double base, double height) implements Shape {}

double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.r() * c.r();
        case Square s -> s.side() * s.side();
        case Triangle t -> 0.5 * t.base() * t.height();
        // no default needed — compiler proves every permitted subtype is handled
    };
}
// Adding `record Rectangle(...) implements Shape {}` to `permits` now makes
// this switch fail to compile until a Rectangle case is added.
```

**Pourquoi c'est un piège :** ajouter un `default -> throw new IllegalStateException()` défensif ressemble à
une bonne pratique, mais cela réintroduit silencieusement exactement le trou à l'exécution que les sealed types

+ le switch exhaustif ont été conçus pour éliminer à la compilation.

#### Q54. 🟡 Où `Optional` aide-t-il, et où son usage dégrade-t-il le code ? {#optional-help-using-make-code}
**Réponse :** `Optional<T>` a été conçu pour exactement une tâche : un *type de retour* qui dit « il peut ne pas
y avoir de résultat » afin que l'appelant ne puisse pas oublier de gérer l'absence. Il n'est pas destiné à
remplacer `null` partout. Mauvais usages que les seniors doivent savoir signaler : (1) comme **champ** ou **paramètre de méthode** — il n'est pas `Serializable`, ajoute une allocation et un troisième état (`null` *ou*
vide *ou* présent) à un type censé supprimer des états ; préférer la surcharge ou `@Nullable` ; (2) **`Optional.get()`
sans vérification** — il ne fait que déplacer la `NullPointerException` vers une
`NoSuchElementException`, donc préférer `orElseThrow(...)`, `ifPresentOrElse`, ou des chaînes
`map`/`flatMap` ; (3) **`orElse(expensive())`** — l'argument est évalué *de façon eager* que la valeur soit
présente ou non, donc tout ce qui a un coût ou un effet de bord (un appel DB, une création d'objet)
doit aller dans `orElseGet(() -> ...)`, qui est lazy ; (4) **`Optional<List<T>>`** — retourner plutôt une
collection vide, puisque « aucun élément » est déjà représentable ; (5) **`Optional.of(x)` avec un `x`
potentiellement null** lève immédiatement une exception — `ofNullable` est le pont depuis le code legacy nullable.
Souvenez-vous aussi qu'un retour `Optional` dans un hot path alloue, sauf si l'escape analysis le supprime, ce
qui compte dans des boucles serrées mais pas dans du code de service ordinaire.

**Exemple :**

```java
// Eager: loadDefaultFromDb() runs EVERY time, even when the user is present.
User u = repo.findById(id).orElse(loadDefaultFromDb());

// Lazy: only runs when the Optional is empty.
User u2 = repo.findById(id).orElseGet(() -> loadDefaultFromDb());

// Absence is an error here — say so, don't call get().
User u3 = repo.findById(id)
        .orElseThrow(() -> new NotFoundException("user " + id));

// Chain instead of if (opt.isPresent()) { ... opt.get() ... }
String city = repo.findById(id)
        .flatMap(User::address)      // address() returns Optional<Address>
        .map(Address::city)
        .orElse("unknown");
```

**Pourquoi c'est un piège :** les candidats disent « `Optional` évite la `NullPointerException` » puis écrivent
`opt.get()` — l'exception ne fait que changer de nom. La question `orElse` vs `orElseGet` est la relance
classique parce que la version eager est invisible jusqu'à ce que l'argument ait un effet de bord
(un insert en double, une requête lente à chaque requête).

#### Q55. 🟡 Quelles sont les façons courantes dont un pipeline `Stream` tourne mal, même lorsqu'il compile et « marche » dans un test ? {#common-ways-stream-pipeline-goes}
**Réponse :** Cinq cas récurrents. (1) **Laziness** : les opérations intermédiaires (`map`, `filter`,
`peek`) ne font rien tant qu'une opération terminale ne s'exécute pas, donc un pipeline sans opération terminale
ne fait silencieusement rien, et `peek` est une aide au debug, pas un endroit pour de la logique (il peut être
entièrement sauté, par ex. par `count()` sur une source dimensionnée depuis Java 9). (2) **Usage unique** : un
`Stream` ne peut être parcouru qu'une fois ; une seconde opération terminale lève `IllegalStateException: stream has already
been operated upon or closed` — conserver plutôt un `Supplier<Stream<T>>` ou la collection source.
(3) **Effets de bord avec les parallel streams** : `forEach(list::add)` depuis un stream parallèle mute
une `ArrayList` non thread-safe depuis plusieurs threads — éléments perdus, `null`s ou
`ArrayIndexOutOfBoundsException` ; le bon outil est `collect(...)`/`toList()`, qui construit des conteneurs par
thread et les fusionne (et voir la [Q78](#parallel-streams-when-worth-it) pour comprendre pourquoi du travail bloquant dans un stream parallèle
affame le common pool). (4) **Les variantes de List diffèrent** : `Stream.toList()` (Java 16) retourne une
liste *non modifiable* qui accepte les `null`s ; `Collectors.toList()` retourne une `ArrayList` non spécifiée,
en pratique mutable ; `Collectors.toUnmodifiableList()` rejette les `null`s — le code qui appelle ensuite
`.add()` sur le résultat casse quand quelqu'un « modernise » l'un vers l'autre.
(5) **`Collectors.toMap` sur des clés dupliquées** lève `IllegalStateException: Duplicate key` sauf si
vous fournissez une merge function, et lève `NullPointerException` sur une valeur `null` — un bug qui
n'apparaît que lorsque les données de production contiennent enfin un doublon.

**Exemple :**

```java
// (3) Broken: ArrayList is not thread-safe, parallel forEach races on it.
List<Integer> out = new ArrayList<>();
IntStream.range(0, 100_000).parallel().forEach(out::add);   // size < 100000, or an exception

// Correct: let the stream collect.
List<Integer> ok = IntStream.range(0, 100_000).parallel().boxed().toList();

// (4) Surprise when a caller mutates the result:
List<String> a = Stream.of("x", "y").toList();
a.add("z");                                   // UnsupportedOperationException

// (5) Works in tests, throws the day two users share an email:
Map<String, User> byEmail = users.stream()
        .collect(Collectors.toMap(User::email, u -> u));               // Duplicate key!
Map<String, User> safe = users.stream()
        .collect(Collectors.toMap(User::email, u -> u, (first, second) -> first));
```

**Pourquoi c'est un piège :** chacun de ces cas passe un test sur le happy path avec des données petites et propres.
Les recruteurs utilisent `toMap` avec doublons et `forEach` parallèle précisément parce qu'ils montrent
si vous avez déjà débuggé des streams en production plutôt que seulement lu un tutoriel.

#### Q56. 🟡 Comment grouper des éléments avec les streams ? {#stream-grouping-groupingby}
**Réponse :** Avec `Collectors.groupingBy(classifier)`, qui renvoie une `Map<K, List<T>>`. Sa force est le **collector
aval** (*downstream*) en second argument : au lieu d'une liste, on peut compter, sommer, extraire un champ, garder le
maximum… Et une variante à trois arguments choisit le type de `Map` (par exemple `TreeMap` pour un résultat trié).
`groupingBy` est l'équivalent du `GROUP BY` SQL : le classificateur est la clause `GROUP BY`, le collector aval est la
fonction d'agrégation (`COUNT`, `SUM`, `MAX`). Mais si les données sont en base, on fait le `GROUP BY` en SQL plutôt que de
tout charger en mémoire.

**Exemple :**

```java
record Trade(String id, String desk, String currency, BigDecimal notional, Status status) {}

// 1. Grouper simplement : Map<String, List<Trade>>
Map<String, List<Trade>> byDesk = trades.stream()
        .collect(groupingBy(Trade::desk));

// 2. Compter par groupe : Map<String, Long>
Map<String, Long> countByDesk = trades.stream()
        .collect(groupingBy(Trade::desk, counting()));

// 3. Sommer des BigDecimal par groupe (jamais summingDouble pour de l'argent)
Map<String, BigDecimal> notionalByDesk = trades.stream()
        .collect(groupingBy(Trade::desk,
                 reducing(BigDecimal.ZERO, Trade::notional, BigDecimal::add)));

// 4. Extraire un champ : Map<String, Set<String>>, les devises traitées par desk
Map<String, Set<String>> currenciesByDesk = trades.stream()
        .collect(groupingBy(Trade::desk, mapping(Trade::currency, toSet())));

// 5. Le plus gros trade par desk : Map<String, Optional<Trade>>
Map<String, Optional<Trade>> biggest = trades.stream()
        .collect(groupingBy(Trade::desk, maxBy(comparing(Trade::notional))));

// 6. Résultat trié par clé : 3e argument = fabrique de Map
TreeMap<String, Long> sorted = trades.stream()
        .collect(groupingBy(Trade::desk, TreeMap::new, counting()));

// 7. Deux niveaux : desk, puis statut
Map<String, Map<Status, List<Trade>>> byDeskAndStatus = trades.stream()
        .collect(groupingBy(Trade::desk, groupingBy(Trade::status)));

// 8. Deux groupes seulement (true / false) : partitioningBy
Map<Boolean, List<Trade>> bigOrNot = trades.stream()
        .collect(partitioningBy(t -> t.notional().compareTo(new BigDecimal("1000000")) > 0));
```

Imports utilisés : `import static java.util.stream.Collectors.*;` et `import static java.util.Comparator.comparing;`.

**`groupingBy` vs `toMap` :**

```java
// Une valeur par clé (pas une liste) : toMap
Map<String, Trade> byId = trades.stream().collect(toMap(Trade::id, Function.identity()));
// Clé en double → IllegalStateException ; fournir une fonction de fusion si c'est attendu :
Map<String, BigDecimal> totals = trades.stream()
        .collect(toMap(Trade::desk, Trade::notional, BigDecimal::add));   // équivalent du cas 3
```

**Pièges :**
- La `Map` renvoyée par `groupingBy` est une `HashMap` : **aucun ordre** garanti. Utiliser `TreeMap::new` ou
  `LinkedHashMap::new`.
- `counting()` renvoie des `Long`, pas des `Integer`.
- `summingDouble` / `averagingDouble` sur des montants : erreurs d'arrondi. Pour l'argent, `reducing` avec `BigDecimal::add`.
- Une clé `null` renvoyée par le classificateur → `NullPointerException`. `partitioningBy` renvoie toujours les deux clés,
  même vides.
- En parallèle, `groupingByConcurrent` évite la fusion coûteuse des maps (au prix de l'ordre).
- Pour lire le résultat trié par valeur (top 3 des desks) :
  `countByDesk.entrySet().stream().sorted(Map.Entry.comparingByValue(Comparator.reverseOrder())).limit(3)`.

#### Q57. 🟡 Quelles fonctionnalités récentes de Java (21 à 25) valent la peine d'être connues, et que remplacent-elles ? {#java-21-25-features-recap}
**Réponse :** Java 21 (LTS) : **virtual threads**, **record patterns** et pattern matching pour `switch`, et
**collections séquencées** (`getFirst()`, `getLast()`, `reversed()` sur `List`, `Deque`, `LinkedHashMap`/`LinkedHashSet`,
qui remplacent `list.get(list.size() - 1)`). Java 22 : **variables et patterns non nommés** (`_`) pour les valeurs à
déclarer mais jamais utilisées, et l'**API Foreign Function & Memory** (finale), le remplaçant sûr de JNI et `Unsafe`.
Java 24 : **Stream Gatherers** (opérations intermédiaires personnalisées, par exemple le fenêtrage). Java 25 (LTS) :
**fichiers source compacts avec `main` d'instance** (un premier programme façon script), **`ScopedValue`** (final) et les
**en-têtes d'objet compacts** en option. L'**API Vector** est encore en incubation et la **concurrence structurée** encore
en préversion : ne vous appuyez pas sur des fonctionnalités en préversion en production. Règle : migrez entre versions LTS
(17 → 21 → 25) et vérifiez dans les notes de version ce qui est final ou en préversion.

**Exemple :**

```java
List<String> steps = new ArrayList<>(List.of("validate", "charge", "ship"));
String last = steps.getLast();                 // Java 21 : au lieu de steps.get(steps.size() - 1)
List<String> rollback = steps.reversed();      // une vue inversée

try { Integer.parseInt(input); }
catch (NumberFormatException _) { return 0; }  // Java 22 : la variable d'exception est inutilisée

// Java 25 : un programme complet, sans classe ni String[] args
void main() { System.out.println("Hello"); }
```

**Pourquoi c'est important :** cela montre que vous suivez le langage ; mais la réponse qui compte en entretien est *ce que
vous migreriez en premier* (voir la question rapportée « Qu'est-ce qui a changé de Java 8 à Java 21 »).

### 9. Argent, dates et fichiers {#topic-money-time-io}

**Pensez-y ainsi :** `double` est une règle aux graduations floues : correcte pour mesurer une table, fausse pour compter des centimes. Pour l'argent, utilisez des décimaux exacts ; pour le temps, gardez un instant exact et ne convertissez en heure locale qu'à l'affichage.

```java
new BigDecimal("0.10").add(new BigDecimal("0.20"));   // exactement 0.30
```

#### Q58. 🟡 Pourquoi `double` est-il inadapté à l'argent, et quels sont les pièges de `BigDecimal` une fois qu'on change ? {#double-wrong-money-bigdecimal-traps}
**Réponse :** `double` est une virgule flottante binaire : `0.1` n'a pas de représentation exacte, donc
`0.1 + 0.2 == 0.30000000000000004` et les erreurs s'accumulent à travers les sommes, remises et lignes de taxe —
un centime d'écart çà et là, ce dont les équipes de réconciliation et les auditeurs se soucient *bel et bien*.
`BigDecimal` (ou des unités mineures entières dans un `long`, c'est-à-dire des centimes) est la solution, mais
il a ses propres pièges : (1)
**`new BigDecimal(0.1)`** capture la valeur exacte du *double* (`0.1000000000000000055…`) — construire
depuis une `String` ou avec `BigDecimal.valueOf(0.1)` ; (2) **`equals()` compare le scale**, donc
`new BigDecimal("2.0").equals(new BigDecimal("2.00"))` vaut `false` — utiliser `compareTo() == 0`, et
ne jamais utiliser `BigDecimal` comme clé de `HashMap` ou dans un `HashSet` sans normaliser le scale ([Q45](#happens-inside-hashmap-put-get)) ;
(3) **`divide()` sans `MathContext` ni scale** lève `ArithmeticException: Non-terminating
decimal expansion` sur `1/3` ; (4) **le mode d'arrondi est une règle métier**, pas une valeur par défaut — `HALF_UP`
est ce que la plupart des gens apprennent, `HALF_EVEN` (« arrondi du banquier ») est le standard comptable parce
qu'il ne biaise pas les sommes vers le haut — et l'arrondi doit avoir lieu au point *défini* (par ligne vs.
sur le total de facture donne des résultats différents par construction, donc à convenir avec le domaine) ; (5) le
scale de la devise est une donnée (`JPY` a 0 décimale, `KWD` en a 3), donc ne pas coder en dur `setScale(2)`.

**Exemple :**

```java
System.out.println(0.1 + 0.2);                                   // 0.30000000000000004
System.out.println(new BigDecimal(0.1));                         // 0.1000000000000000055511151231257827...
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2"))); // 0.3

BigDecimal a = new BigDecimal("2.0"), b = new BigDecimal("2.00");
System.out.println(a.equals(b));         // false — different scale
System.out.println(a.compareTo(b) == 0); // true

BigDecimal.ONE.divide(new BigDecimal(3));                        // ArithmeticException
BigDecimal third = BigDecimal.ONE.divide(new BigDecimal(3), 2, RoundingMode.HALF_EVEN); // 0.33

// 3 items at 0.125 each, rounding rule matters:
new BigDecimal("0.125").setScale(2, RoundingMode.HALF_UP);       // 0.13
new BigDecimal("0.125").setScale(2, RoundingMode.HALF_EVEN);     // 0.12
```

**Pourquoi c'est un piège :** « utilisez `BigDecimal` » est la demi-réponse que tout le monde donne. Les relances —
`new BigDecimal(double)`, `equals` vs `compareTo`, et *quel* mode d'arrondi à *quelle* étape —
sont là où naissent réellement les bugs financiers.

#### Q59. 🟢 Comment manipuler correctement dates et heures avec `java.time` ? {#java-time-localdate-instant-zoneddatetime}
**Réponse :** Oubliez `Date`, `Calendar` et `SimpleDateFormat` (modifiables, non thread-safe, déroutants). `java.time`
(Java 8) est immuable et thread-safe, avec un type par sens : `LocalDate` (un jour calendaire, sans fuseau),
`LocalDateTime` (jour + heure, **sans fuseau : ce n'est pas un instant**), `Instant` (un moment exact sur la ligne de
temps UTC, temps machine), `ZonedDateTime` (date-heure + `ZoneId`, gère l'heure d'été), `Duration` (durée en temps) et
`Period` (durée en dates). `DateTimeFormatter` est thread-safe. Règle : **stockez et transmettez des `Instant`/UTC**,
convertissez vers un `ZoneId` seulement pour l'affichage ou les règles métier dépendant d'un jour local (« avant minuit à
Paris »).

**Exemple :**

```java
LocalDate due = LocalDate.of(2025, 3, 31).plusMonths(1);          // 2025-04-30 : plafonné à la fin du mois
Instant now = Instant.now();                                       // injecter un Clock.systemUTC() dans les tests
ZonedDateTime paris = now.atZone(ZoneId.of("Europe/Paris"));
Duration took = Duration.between(start, now);                      // took.toMillis()
long days = ChronoUnit.DAYS.between(LocalDate.of(2025, 1, 1), due);

DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/MM/yyyy");   // constante partagée : thread-safe
LocalDate parsed = LocalDate.parse("21/12/2026", f);

// Heure d'été : le 2025-03-30 02:30 n'existe pas à Paris
ZonedDateTime gap = ZonedDateTime.of(LocalDateTime.of(2025, 3, 30, 2, 30), ZoneId.of("Europe/Paris")); // décalé à 03:30
```

**Pourquoi c'est un piège :** `LocalDateTime.now()` utilise silencieusement le fuseau du serveur : le même code donne des
résultats différents sur un portable et dans un conteneur UTC. Injectez un `Clock` pour rendre le temps testable.

#### Q60. 🟢 Comment lire et écrire des fichiers en Java moderne ? {#nio-files-path-read-write}
**Réponse :** Utilisez `java.nio.file` : `Path` représente un emplacement, `Files` offre des opérations en une ligne. Pour
les petits fichiers : `Files.readString`, `Files.readAllLines`, `Files.writeString`. Pour les gros fichiers, **lisez en flux
paresseux** avec `Files.lines(path)` ou un `BufferedReader`, et fermez toujours (try-with-resources), sinon vous fuyez des
descripteurs de fichiers et le fichier reste verrouillé. L'ancien `java.io` (`File`, `FileReader`) fonctionne encore mais
rapporte moins bien les erreurs. Passez toujours un charset (`UTF_8`). Parcourez un répertoire avec
`Files.walk`/`Files.list` (aussi des flux à fermer). Pour une mise à jour atomique, écrivez dans un fichier temporaire puis
`Files.move(tmp, target, ATOMIC_MOVE)`.

**Exemple :**

```java
Path path = Path.of("data", "orders.csv");

String all = Files.readString(path, StandardCharsets.UTF_8);                  // petit fichier : tout le contenu
Files.writeString(Path.of("out.txt"), "done\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);

try (Stream<String> lines = Files.lines(path)) {                              // gros fichier : paresseux, fermé ensuite
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}

try (BufferedReader r = Files.newBufferedReader(path)) {
    for (String line; (line = r.readLine()) != null; ) process(line);
}
```

**Pourquoi c'est un piège :** `Files.readAllLines` sur un log de 4 Go, c'est une `OutOfMemoryError` ; et oublier de fermer
`Files.lines`/`Files.walk` fuit des descripteurs (« Too many open files » après quelques heures).

#### Q61. 🟡 Qu'est-ce que la sérialisation Java, et pourquoi la plupart des équipes l'évitent-elles ? {#java-serialization-avoid}
**Réponse :** `Serializable` permet à `ObjectOutputStream` de transformer un graphe d'objets en octets et inversement. C'est
pratique mais dangereux : le format est propre à Java et lié à la structure de la classe (`serialVersionUID`), il casse
quand les classes évoluent, il contourne les constructeurs (donc les invariants peuvent être violés), et **désérialiser
des données non fiables permet l'exécution de code à distance** (un vecteur d'attaque majeur, les « gadget chains »).
Marquez `transient` les champs non persistés. Préférez un format de données explicite avec schéma : JSON (Jackson),
Protobuf, Avro. Si vous devez l'utiliser, appliquez une liste d'autorisation avec `ObjectInputFilter` et ne
désérialisez jamais des données que vous ne maîtrisez pas.

**Exemple :**

```java
class Session implements Serializable {
    private static final long serialVersionUID = 1L;     // version de la forme de la classe
    private String userId;
    private transient String password;                   // non écrit dans le flux
}

// Plus sûr : contrat JSON explicite, lisible, indépendant du langage, évolutif
String json = objectMapper.writeValueAsString(new SessionDto("u1"));
SessionDto back = objectMapper.readValue(json, SessionDto.class);

// Si inévitable : restreindre ce qui peut être désérialisé
ObjectInputStream in = new ObjectInputStream(src);
in.setObjectInputFilter(ObjectInputFilter.Config.createFilter("com.acme.dto.*;!*"));
```

**Pourquoi c'est important :** la réplication de sessions HTTP et les caches qui utilisent `Serializable` sont là où cela
mord encore ; records et `Serializable` interagissent aussi de façon particulière (le constructeur canonique est utilisé
à la désérialisation).

### 10. Annotations et réflexion {#topic-annotations-reflection}

**Pensez-y ainsi :** une annotation est une étiquette collée sur votre code (« cette méthode est chronométrée »). La réflexion est un ouvrier qui parcourt le bâtiment à l'exécution, lit les étiquettes et agit. Des frameworks comme Spring font exactement cela.

```java
@Timed void generate() { }   // l'étiquette seule ne fait rien
```

#### Q62. 🟢 Qu'est-ce qu'une annotation, et comment créer et lire les siennes ? {#annotations-custom-retention}
**Réponse :** Une annotation est une **métadonnée** attachée au code (`@Override`, `@Deprecated`, `@Entity`, `@Test`). Elle
ne fait rien par elle-même : un outil la lit, soit le **compilateur** (`@Override` vérifie que la méthode redéfinit bien),
soit un **processeur d'annotations** au build (Lombok, MapStruct), soit un framework **à l'exécution par réflexion**
(Spring, JPA, JUnit). Une annotation personnalisée se déclare avec `@interface` plus deux méta-annotations : `@Target` (où
on peut la placer) et `@Retention` (combien de temps elle survit) : `SOURCE` (compilation seulement), `CLASS` (dans le
`.class`, défaut) ou `RUNTIME` (lisible par réflexion : nécessaire aux frameworks d'exécution).

**Exemple :**

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Timed {
    String name() default "";
}

class ReportService {
    @Timed(name = "report.generate")
    public void generate() { /* ... */ }
}

for (Method m : ReportService.class.getDeclaredMethods()) {
    Timed t = m.getAnnotation(Timed.class);
    if (t != null) System.out.println("Timed method: " + m.getName() + " as " + t.name());
}
```

**Pourquoi c'est important :** c'est exactement ainsi que fonctionnent `@Transactional`, `@Cacheable` ou `@GetMapping` : Spring
lit l'annotation et enveloppe le bean dans un proxy ; l'annotation seule ne fait rien (c'est aussi pourquoi
`@Transactional` sur une méthode `private` ou lors d'un appel interne est ignorée).

#### Q63. 🟡 Qu'est-ce que la réflexion, à quoi sert-elle, et quelles sont ses limites ? {#reflection-basics-use-cases}
**Réponse :** La réflexion permet au code d'inspecter et d'utiliser des classes **à l'exécution**, sans les connaître à la
compilation : lire champs/méthodes/annotations, créer des instances, appeler des méthodes (`Class`, `Method`, `Field`,
`Constructor`). Elle alimente les frameworks : injection de dépendances, mapping JSON, ORM, lanceurs de tests. Coûts et
limites : plus lente qu'un appel direct (même si les `MethodHandle` et le JIT réduisent l'écart), aucune vérification à la
compilation (les fautes de frappe échouent à l'exécution), elle peut briser l'encapsulation (`setAccessible(true)`), et
depuis Java 17 le JDK **encapsule fortement** ses internes : `setAccessible` sur des classes du JDK lève
`InaccessibleObjectException` sauf ajout de `--add-opens`. Elle exige aussi une configuration supplémentaire dans une image
native GraalVM, car l'analyse en monde fermé ne voit pas l'usage réflexif.

**Exemple :**

```java
Class<?> type = Class.forName("com.acme.Invoice");
Object invoice = type.getDeclaredConstructor().newInstance();

Method setter = type.getMethod("setNumber", String.class);
setter.invoke(invoice, "INV-1");

Field secret = type.getDeclaredField("internalId");
secret.setAccessible(true);                       // brise l'encapsulation : permis pour vos propres classes
Object id = secret.get(invoice);

// Mauvais usage typique : réflexion dans une boucle chaude. Mettez en cache le Method/Field, ou évitez-la.
```

**Pourquoi c'est important :** « Spring au démarrage scanne, réfléchit et crée des proxys » explique les démarrages lents et
pourquoi AOT/image native déplacent ce travail au build.

### 11. Concurrence {#topic-concurrency}

**Pensez-y ainsi :** les threads sont des cuisiniers qui partagent une cuisine. Sans règles, deux cuisiniers attrapent la même poêle (race condition). Verrous, atomiques et ingrédients immuables sont les règles ; les executors sont le chef de cuisine qui limite le nombre de cuisiniers simultanés.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> System.out.println("salut depuis " + Thread.currentThread().getName()));
```

#### Q64. 🟢 Multithreading : comment créer et coordonner des threads en Java ? {#create-coordinate-threads-basics}
**Réponse :** Un **processus** a sa propre mémoire ; ses **threads** partagent le heap et ont chacun leur stack. Le
multithreading sert à exécuter plusieurs tâches en parallèle (CPU) ou à ne pas bloquer pendant les attentes (I/O). En
pratique, on ne crée pas de threads à la main : on soumet des **tâches** à un **pool** (`ExecutorService`), et on protège
l'état partagé.

**Les façons de lancer du travail concurrent, de la plus ancienne à la plus moderne :**

```java
// 1. Hériter de Thread : à éviter (on gaspille l'héritage, on mélange tâche et mécanisme)
class Worker extends Thread { public void run() { /* ... */ } }
new Worker().start();

// 2. Runnable : la tâche sans résultat, séparée du thread
Thread t = new Thread(() -> System.out.println("hello"));
t.start();                             // start() crée un nouveau thread ; run() s'exécuterait dans le thread courant
t.join();                              // attendre la fin

// 3. Callable + Future : une tâche qui renvoie un résultat et peut lever une exception checked
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    Future<BigDecimal> price = pool.submit(() -> pricer.price("FR0000131104"));
    BigDecimal p = price.get(2, TimeUnit.SECONDS);   // bloquant, avec timeout
}

// 4. CompletableFuture : composer des tâches asynchrones sans bloquer
CompletableFuture.supplyAsync(() -> clientApi.get(id), pool)
        .thenApply(Client::name)
        .exceptionally(ex -> "inconnu");

// 5. Virtual threads (Java 21) : un thread léger par tâche, idéal pour l'I/O bloquante
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    ids.forEach(id -> executor.submit(() -> clientApi.get(id)));
}
```

**Cycle de vie d'un thread** (`Thread.State`) : `NEW` → `RUNNABLE` → (`BLOCKED` en attente d'un moniteur, `WAITING` /
`TIMED_WAITING` sur `join`, `wait`, `sleep`, `park`) → `TERMINATED`.

**Coordonner et protéger :**

| Besoin | Outil |
|---|---|
| Exclusion mutuelle | `synchronized`, `ReentrantLock` |
| Visibilité d'un drapeau | `volatile` |
| Compteur, référence atomique | `AtomicInteger`, `AtomicReference`, `LongAdder` |
| Map partagée | `ConcurrentHashMap` (`merge`, `computeIfAbsent`) |
| Producteur / consommateur | `BlockingQueue` (`ArrayBlockingQueue`) |
| Attendre N tâches | `CountDownLatch`, `invokeAll`, `CompletableFuture.allOf` |
| Limiter l'accès concurrent | `Semaphore` (ex. 10 appels simultanés à une API) |

**Pièges :**
- `run()` au lieu de `start()` : aucun nouveau thread.
- `sleep` garde les verrous ; `wait` relâche le moniteur (et s'appelle dans un `synchronized`, dans une boucle `while`).
- Oublier de fermer un `ExecutorService` : la JVM ne s'arrête pas (threads non démons).
- Une exception dans une tâche soumise par `submit` est capturée dans le `Future` : sans `get()`, elle passe inaperçue.
- Race condition (`count++`), deadlock (verrous pris dans un ordre différent) : voir [Java Q66](java-core-jvm.md#race-condition-deadlock-thread-starvation).

**Usage réel :** paralléliser des appels à plusieurs services (`CompletableFuture` + pool dédié), batchs CPU (pool de la
taille du nombre de cœurs), serveur web à forte concurrence I/O (virtual threads). Voir
[Java Q76, `ExecutorService`](java-core-jvm.md#using-executorservice-creating-raw-thread) et
[Java Q80, virtual threads](java-core-jvm.md#problem-virtual-threads-project-loom).

#### Q65. 🟢 Quel est le cycle de vie d'un thread, et quels sont ses états ? {#thread-lifecycle-states}
**Réponse :** Un `Thread` passe par `NEW` (créé, non démarré) → `RUNNABLE` (en cours ou prêt à s'exécuter) → éventuellement
`BLOCKED` (attend d'entrer dans un bloc `synchronized` détenu par un autre thread), `WAITING` (attente sans délai :
`wait()`, `join()`, `park()`), `TIMED_WAITING` (`sleep(ms)`, `wait(ms)`) → `TERMINATED`. On appelle `start()` pour exécuter
sur un **nouveau** thread (appeler `run()` exécute simplement le code sur le thread courant), et un thread ne peut pas être
démarré deux fois. `interrupt()` est une demande polie d'arrêt : un thread bloqué reçoit une `InterruptedException`, que
vous devez soit propager soit compenser en rétablissant le drapeau avec `Thread.currentThread().interrupt()` ; ne
l'avalez jamais. Les threads `daemon` ne maintiennent pas la JVM en vie.

**Exemple :**

```java
Thread worker = new Thread(() -> {
    try {
        while (!Thread.currentThread().isInterrupted()) {
            doWork();
            Thread.sleep(1000);                       // TIMED_WAITING ; lève une exception si interrompu
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();           // rétablir le drapeau, puis sortir proprement
    }
}, "report-worker");
System.out.println(worker.getState());   // NEW
worker.start();                          // RUNNABLE
worker.interrupt();                      // lui demander de s'arrêter
worker.join();                           // attendre TERMINATED
```

**Pourquoi c'est un piège :** un `catch (InterruptedException e) {}` qui ignore l'interruption rend le thread impossible à
arrêter, donc le service ne peut pas s'éteindre proprement. Un thread dump montre ces états : beaucoup de threads
`BLOCKED` indiquent de la contention sur un verrou.

#### Q66. 🟡 Qu'est-ce qu'une race condition, un deadlock et une famine de threads, et comment reconnaître et prévenir chacun ? {#race-condition-deadlock-thread-starvation}
**Réponse :** Ce sont les trois façons classiques dont la concurrence sur état partagé tourne mal, et elles échouent
différemment. Une **race condition** est un bug où le résultat dépend d'un entrelacement malchanceux des threads : la
forme typique est *check-then-act* (`if (slot.isFree()) slot.book()`) ou *read-modify-write* (`count++`, qui fait trois
étapes, pas une). Elle produit des données fausses, pas un plantage, et seulement sous charge. On la corrige en rendant
l'action composée atomique : un verrou (`synchronized`, `ReentrantLock`), une classe atomique
(`AtomicLong.incrementAndGet`, `ConcurrentHashMap.compute`), ou en ne partageant tout simplement pas d'état mutable. Un
**deadlock** est un cycle de threads qui détiennent chacun un verrou dont le suivant a besoin, si bien que personne
n'avance ; il faut exclusion mutuelle, détention-attente, absence de préemption et attente circulaire, et en briser une
suffit, le plus simplement en acquérant toujours les verrous dans un ordre global unique, ou avec `tryLock` et un délai.
La **famine** (starvation) est un thread exécutable qui n'obtient jamais la ressource : un verrou non équitable toujours
gagné par les autres, un thread de faible priorité derrière des threads occupés, ou un pool fixe dont tous les threads
attendent des tâches placées derrière eux (*deadlock de pool*). On la prévient avec des verrous équitables là où c'est
utile, des files bornées, des pools séparés par type de charge et des délais. Diagnostic : une race ne laisse aucune trace
sauf des résultats faux (reproduire avec des tests de stress, par ex. jcstress) ; un deadlock apparaît dans un thread
dump (`jstack <pid>` affiche « Found one Java-level deadlock ») ; la famine se voit par des threads `WAITING`/`BLOCKED`,
une file qui grossit et peu de CPU.

**Exemple :**

```java
// Race condition : deux requêtes peuvent toutes deux voir le créneau libre.
if (!slot.isBooked()) { slot.book(patientId); }          // check-then-act, non atomique

// Deadlock : ordre de verrouillage inversé.
void transfer(Account a, Account b) {
    synchronized (a) { synchronized (b) { /* déplacer */ } } // T1 : (x, y)  T2 : (y, x) -> deadlock
}

// Correctif : un ordre global unique, ici par id.
void transfer(Account a, Account b) {
    Account first = a.id() < b.id() ? a : b, second = first == a ? b : a;
    synchronized (first) { synchronized (second) { /* déplacer */ } }
}
```

**Pourquoi c'est un piège :** une race condition peut survivre des années car elle exige une vraie concurrence et un
timing rare ; « ça marche sur ma machine » ne prouve rien. Et `volatile` ou une `ConcurrentHashMap` ne rendent pas une
*séquence* d'opérations atomique (voir [Java Q67](java-core-jvm.md#real-synchronized-volatile)). Les équivalents côté base de données sont traités
dans [Persistence Q41](persistence-sql-postgres.md#optimistic-pessimistic-locking-terms-contention).

#### Q67. 🟡 Quelle est la vraie différence entre `synchronized` et `volatile` ? {#real-synchronized-volatile}
**Réponse :** `synchronized` fournit l'exclusion mutuelle (un seul thread exécute le bloc à la
fois) **et** une arête happens-before : tout ce qu'un thread a fait avant de relâcher un lock est visible
pour le thread suivant qui acquiert ce même lock, y compris les écritures simples (non volatile) faites
plus tôt dans le bloc. `volatile` ne fournit que *la moitié visibilité* de cela — chaque lecture d'un
champ volatile voit l'écriture la plus récente qui y a été faite, à travers les threads, et la JVM ne peut pas
réordonner d'autres opérations mémoire de part et d'autre d'une lecture/écriture volatile — sans exclusion mutuelle ; deux
threads peuvent encore se disputer pour incrémenter un `volatile int` et perdre une mise à jour, car `i++` est un
read-modify-write qui n'est pas atomique même quand le champ est volatile. Le piège senior consiste à les traiter
comme interchangeables : utiliser `volatile` pour un simple flag ou une référence quand on veut de la visibilité
sans contention (un flag d'arrêt, une référence d'instance en double-checked locking — voir [Q74](#name-thread-safe-singleton-implementation)), et
`synchronized` (ou un `Lock` explicite, ou une classe atomique) quand il faut protéger un invariant en plusieurs
étapes, c'est-à-dire lorsque plus d'un champ/opération doit être observé ou mis à jour comme un tout.

**Exemple :**

```java
class Counter {
    private volatile int count = 0; // visibility only — no atomicity

    void increment() {
        count++; // read, add, write — three steps, not one; a lost update is possible
    }
}

class SafeCounter {
    private int count = 0; // plain field is fine — synchronized supplies visibility too

    synchronized void increment() {
        count++; // mutual exclusion makes the three steps effectively atomic
    }
}
```

Deux threads appelant `Counter.increment()` 100 000 fois chacun peuvent terminer avec un total nettement
inférieur à 200 000 — `volatile` garantit que chaque thread finit par voir la dernière valeur, pas qu'aucun
autre thread ne s'intercale entre la lecture et l'écriture.

**Pourquoi c'est un piège :** « volatile rend thread-safe » est la réponse fausse la plus courante à
cette question — volatile ne supprime que les bugs de lecture périmée, il ne fait rien contre les race conditions sur
les opérations composées.

#### Q68. 🟡 Que sont `AtomicInteger`, `AtomicReference` et `LongAdder`, et quand remplacent-ils `synchronized` ? {#atomic-classes-longadder-cas}
**Réponse :** `count++` fait trois étapes (lire, ajouter, écrire), donc deux threads peuvent perdre une mise à jour.
`AtomicInteger`/`AtomicLong`/`AtomicReference` font la lecture-modification-écriture en **une seule opération sans
verrou** grâce au compare-and-swap (CAS) du processeur : « mettre la valeur à `new` seulement si elle vaut encore
`expected`, sinon réessayer ». Utilisez-les pour un compteur ou un drapeau partagé unique. `compareAndSet` et
`updateAndGet` donnent un test-puis-action sûr sur une seule variable. Sous forte contention, beaucoup de threads
réessaient le CAS en boucle : **`LongAdder`** répartit les mises à jour sur plusieurs cellules et les additionne à la
lecture, bien plus rapide pour des compteurs de métriques (mais `sum()` n'est pas un instantané exact). Les atomiques ne
protègent qu'**une** variable : quand deux champs doivent changer ensemble, il faut un verrou ou un objet immuable
échangé atomiquement.

**Exemple :**

```java
AtomicInteger hits = new AtomicInteger();
hits.incrementAndGet();                                  // count++ thread-safe

AtomicReference<Config> config = new AtomicReference<>(Config.defaults());
config.updateAndGet(c -> c.withTimeout(5));              // objet immuable échangé atomiquement

LongAdder requests = new LongAdder();                    // métrique à forte contention
requests.increment();
long total = requests.sum();

// Initialisation unique : seul le premier appelant gagne
AtomicBoolean started = new AtomicBoolean();
if (started.compareAndSet(false, true)) start();
```

**Pourquoi c'est important :** c'est la réponse à « comment rendre `count++` thread-safe sans verrou », et un `volatile int`
seul n'est *pas* suffisant, car `volatile` donne la visibilité mais pas l'atomicité.

#### Q69. 🟡 Qu'est-ce que l'immuabilité, et pourquoi les objets immuables sont-ils si utiles dans les applications concurrentes ? {#immutability-immutable-objects-useful-concurrent}
**Réponse :** Un objet immuable ne peut plus changer après sa construction : tous les champs sont `final`, affectés dans le
constructeur, la classe ne peut pas être étendue (ou est un `record`), et aucune méthode n'expose d'état interne mutable.
Comme rien ne peut jamais changer, il n'y a rien à synchroniser : un nombre quelconque de threads peuvent lire la même
instance en même temps sans verrou, sans problème de visibilité (les champs `final` sont publiés en sécurité, voir
[Java Q70](java-core-jvm.md#safe-publication-java-memory-model)) et sans copies défensives à chaque frontière. Cela supprime des familles entières de bugs
(races, lectures déchirées, `ConcurrentModificationException`), rend les objets sûrs comme clés de `HashMap` et valeurs de
cache, et rend le raisonnement local. Le coût est l'allocation : chaque « modification » crée un nouvel objet
(`LocalDate.plusDays`, `String.concat`), ce que la JVM gère bien pour de petites valeurs mais qui est inadapté à de grosses
structures modifiées dans une boucle chaude ; on utilise alors un builder, une structure persistante ou un état mutable
confiné. Les *composants* mutables sont la fuite habituelle : `final List<Slot> slots` n'est pas immuable si la liste peut
encore être modifiée, donc on enveloppe avec `List.copyOf` en entrée et on expose `List.copyOf`/
`Collections.unmodifiableList` en sortie.

**Exemple :**

```java
public record Appointment(String id, String doctorId, Instant start, List<String> notes) {
    public Appointment {                       // constructeur compact
        notes = List.copyOf(notes);            // copie défensive : l'appelant ne pourra plus muter notre état
    }
    Appointment reschedule(Instant newStart) { // la « mutation » renvoie une nouvelle valeur
        return new Appointment(id, doctorId, newStart, notes);
    }
}
```

**Pourquoi c'est un piège :** `final` ne gèle que la *référence*, pas l'objet pointé, et un record contenant une `List` ou
une `Date` mutable n'est immuable qu'en surface. De plus, l'immuabilité protège l'objet, pas la *variable* : un
`volatile Appointment current` exige encore un remplacement atomique (`AtomicReference.compareAndSet`) quand plusieurs
threads le mettent à jour.

#### Q70. 🟡 Qu'est-ce que la « safe publication » dans le Java Memory Model, et pourquoi un autre thread peut-il voir un objet à moitié construit ? {#safe-publication-java-memory-model}
**Réponse :** Sans arête happens-before entre le thread qui construit un objet et le
thread qui lit la référence, le JMM permet au lecteur de voir la *référence* comme non nulle alors que
certains *champs de l'objet contiennent encore leurs valeurs par défaut* — le compilateur et le CPU sont libres de
réordonner les écritures de champs dans le constructeur par rapport à l'écriture de publication vers la variable partagée.
« Safe publication » signifie transmettre la référence via quelque chose qui établit un
happens-before : un initialiseur `static`, un champ `volatile` ou `AtomicReference`, un champ `final`
d'un objet correctement construit, un lock (un bloc `synchronized` ou un `Lock` utilisé par
*à la fois* l'écrivain et le lecteur), ou une collection concurrente / `BlockingQueue`. Les champs `final` bénéficient d'une
garantie spéciale — une fois le constructeur terminé, tout thread qui voit la référence voit aussi
les valeurs correctes de ses champs `final` (et de tout ce qui n'est accessible que par eux) même
à travers une data race — mais seulement si `this` ne *s'échappe* pas pendant la construction (enregistrer un
listener, démarrer un thread, ou stocker `this` dans un static depuis le constructeur donne
aux autres threads un objet partiellement construit). C'est la même règle de visibilité sur laquelle s'appuient la [Q74](#name-thread-safe-singleton-implementation)
pour le double-checked locking et la [Q67](#real-synchronized-volatile) pour `volatile` ; sur x86 l'anomalie est rare à observer, ce qui est
exactement pourquoi le bug survit aux tests et apparaît sur des serveurs ARM.

**Exemple :**

```java
class Config {
    int timeout;                         // non-final, non-volatile
    Config(int timeout) { this.timeout = timeout; }
}

class Holder {
    static Config config;                // racy publication: no volatile, no lock

    static void init()  { config = new Config(30); }
    static int  read()  { Config c = config; return c == null ? -1 : c.timeout; }
    // The JMM allows read() to return 0: the reference was seen before the field write.
}

// Fixes — any one of these is enough:
static volatile Config config;           // volatile publication
// or:  final int timeout;               // final-field freeze guarantee
// or:  private static final Config CONFIG = new Config(30);  // class-init publication

// `this` escape — also unsafe, even with final fields:
Listener(EventBus bus) { bus.register(this); this.state = load(); } // bus thread may run first
```

**Pourquoi c'est un piège :** « ça marche sur ma machine » est *précisément* à quoi ressemble une publication non sûre,
car le réordonnancement dépend du matériel et du JIT. Les candidats qui disent « volatile ne sert que pour les
flags » ratent que son vrai rôle est l'arête happens-before qui rend visible le *reste* d'un objet.

#### Q71. 🟡 Quand choisiriez-vous `ReentrantLock` (ou `StampedLock`) plutôt que `synchronized` ? {#pick-reentrantlock-stampedlock-synchronized}
**Réponse :** `synchronized` est le bon choix par défaut : il relâche le monitor automatiquement même sur
une exception, ne peut pas être oublié, et la JVM l'optimise fortement. Ne recourez à
`java.util.concurrent.locks` que lorsque vous avez besoin de quelque chose qu'il ne peut pas exprimer : **`tryLock()` /
`tryLock(timeout)`** pour éviter d'attendre indéfiniment (l'outil pratique pour casser les deadlocks, S8),
**`lockInterruptibly()`** pour qu'un thread en attente puisse être annulé, une politique d'ordonnancement **fair**,
plusieurs files **`Condition`** sur un même lock (un bounded buffer avec des `notFull` et
`notEmpty` séparés), ou un locking **hand-over-hand** qui ne rentre pas dans un bloc lexical. Le prix est
la discipline : le unlock *doit* être dans un `finally`, sinon une seule exception laisse le lock détenu pour toujours.
`ReadWriteLock` et `StampedLock` ciblent les données à lecture majoritaire : `StampedLock` ajoute une **lecture
optimiste** (lire sans verrouiller, puis `validate(stamp)` ; réessayer sous un vrai read lock si un écrivain
est intervenu), ce qui peut battre un read-write lock sous forte contention en lecture — mais il n'est **pas
réentrant**, n'a pas de `Condition`s, et le ré-entrer depuis le même thread provoque un deadlock avec lui-même. Sur
JDK 21–23, `synchronized` autour d'un I/O bloquant épingle aussi un virtual thread à son carrier ([Q80](#problem-virtual-threads-project-loom),
S11), ce qui est une raison d'utiliser `ReentrantLock` dans ce cas ; JDK 24 (JEP 491) a supprimé l'essentiel de ce
pinning, donc l'argument s'est affaibli sur les JDK actuels.

**Exemple :**

```java
// Deadlock-avoiding transfer: give up and retry instead of waiting forever.
boolean transfer(Account a, Account b, long amount) throws InterruptedException {
    if (a.lock.tryLock(50, TimeUnit.MILLISECONDS)) {
        try {
            if (b.lock.tryLock(50, TimeUnit.MILLISECONDS)) {
                try { a.debit(amount); b.credit(amount); return true; }
                finally { b.lock.unlock(); }
            }
        } finally { a.lock.unlock(); }
    }
    return false;                         // caller retries with backoff
}

// StampedLock optimistic read: no lock taken on the fast path.
double distance() {
    long stamp = sl.tryOptimisticRead();
    double x = this.x, y = this.y;        // copy to locals
    if (!sl.validate(stamp)) {            // a writer intervened -> fall back
        stamp = sl.readLock();
        try { x = this.x; y = this.y; } finally { sl.unlockRead(stamp); }
    }
    return Math.hypot(x, y);
}
```

**Pourquoi c'est un piège :** « `ReentrantLock` est plus rapide » est le mauvais titre — la différence de
débit est généralement négligeable sur les JVM modernes. La réponse senior porte sur les *capacités*
(timeouts, interruption, conditions) et sur la responsabilité accrue de déverrouiller correctement.

#### Q72. 🟡 Quelles collections thread-safe existent, et comment construire un producteur-consommateur avec `BlockingQueue` ? {#concurrent-collections-blockingqueue}
**Réponse :** `Collections.synchronizedList/Map` enveloppent chaque appel dans un verrou unique (et l'itération exige
toujours un verrouillage manuel). Préférez les collections de `java.util.concurrent` : **`ConcurrentHashMap`** (lectures
sans verrou, écritures à granularité fine, `compute`/`merge`/`putIfAbsent` atomiques ; pas de clés ni valeurs `null`),
**`CopyOnWriteArrayList`** (copie le tableau à chaque écriture : idéale pour des listes rarement modifiées comme les
listeners, désastreuse pour des écritures fréquentes), **`ConcurrentLinkedQueue`**, et la famille **`BlockingQueue`**
(`ArrayBlockingQueue`, `LinkedBlockingQueue`) dont `put` bloque quand elle est pleine et `take` bloque quand elle est
vide : la façon standard de passer du travail de threads producteurs à des threads consommateurs avec de la
**contre-pression** (une file bornée ralentit les producteurs au lieu d'épuiser la mémoire).

**Exemple :**

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);       // bornée : contre-pression

Runnable producer = () -> { try { queue.put(readOrder()); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } };
Runnable consumer = () -> {
    try { while (true) process(queue.take()); }                   // bloque tant qu'elle est vide
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};

ConcurrentHashMap<String, LongAdder> perUser = new ConcurrentHashMap<>();
perUser.computeIfAbsent("alice", k -> new LongAdder()).increment();   // atomique par clé, sans verrou externe
```

**Pourquoi c'est un piège :** `if (!map.containsKey(k)) map.put(k, v)` sur une `ConcurrentHashMap` reste une course entre les
deux appels ; utilisez `putIfAbsent`, `computeIfAbsent` ou `merge`. Une `LinkedBlockingQueue` *non bornée* cache un
consommateur lent jusqu'à l'`OutOfMemoryError`.

#### Q73. 🟡 L'initialisation de classe peut-elle elle-même provoquer un deadlock, et comment se comporte l'échec d'un static initializer par la suite ? {#class-initialization-itself-deadlock-static}
**Réponse :** Oui. La JVM garantit que chaque classe est initialisée exactement une fois en détenant un
lock d'initialisation pendant l'exécution des initialiseurs `static` (JLS §12.4.2). Si l'initialiseur static de la classe `A`
a besoin de la classe `B`, et celui de `B` a besoin de `A`, et que deux threads différents déclenchent `A` et `B`
en premier presque au même moment, chacun détient le lock d'init d'une classe et attend l'autre —
un deadlock fait de *class loading*, et non d'un quelconque `synchronized` dans votre code. Il est intermittent
parce qu'il exige cet entrelacement exact, et il est facile à manquer dans un thread dump : le détecteur classique de
deadlock ne rapporte souvent rien, mais les deux stacks se trouvent dans des frames `<clinit>`. Un piège connexe
est le comportement en cas d'échec : si un static initializer lève une exception, le premier utilisateur voit
`ExceptionInInitializerError`, et **chaque utilisation ultérieure dans cette JVM** voit
`NoClassDefFoundError: Could not initialize class X` — la classe est définitivement empoisonnée jusqu'au
redémarrage, et la seconde erreur masque la cause d'origine (chercher dans les logs la *première*).
Règles qui préviennent les deux : garder les static initializers triviaux, ne jamais y démarrer de threads ni y faire d'I/O,
et casser les références statiques cycliques avec un lazy holder ([Q74](#name-thread-safe-singleton-implementation)).

**Exemple :**

```java
class A { static final B PARTNER = new B(); static void touch() {} }
class B { static final A PARTNER = new A(); static void touch() {} }

// Thread 1: A.touch();  -> holds A's init lock, needs B initialized
// Thread 2: B.touch();  -> holds B's init lock, needs A initialized
// Both block forever inside <clinit>; no synchronized keyword appears anywhere.

// Poisoned class:
class Settings {
    static final int PORT = Integer.parseInt(System.getenv("PORT")); // env var missing
}
// 1st use: ExceptionInInitializerError (cause: NumberFormatException)
// 2nd use onward: NoClassDefFoundError: Could not initialize class Settings
```

**Pourquoi c'est un piège :** les candidats supposent que les deadlocks exigent deux locks explicites. Le second
`NoClassDefFoundError` est le faux indice habituel lors d'un incident : les ingénieurs poursuivent un « jar manquant »
qui est en réalité présent, alors que le vrai bug est la première erreur d'initialiseur, depuis longtemps sortie du scroll.

#### Q74. 🟡 Nommez les stratégies d'implémentation d'un Singleton thread-safe, et expliquez pourquoi Bill Pugh / static inner class est généralement préféré. {#name-thread-safe-singleton-implementation}
**Réponse :** Quatre approches courantes : (1) l'initialisation eager — un champ `static final`,
instancié au chargement de la classe, simple et thread-safe mais qui paie toujours le coût de construction
même s'il n'est pas utilisé ; (2) un `getInstance()` synchronized — correct mais sérialise chaque appel pour toujours,
même après l'existence de l'instance ; (3) le double-checked locking avec un champ `volatile` — lazy et
rapide après le premier appel, mais facile à rater sans `volatile` (voir [Q67](#real-synchronized-volatile)) ; (4) la
holder class interne statique de Bill Pugh — une classe imbriquée statique privée détient l'instance `static final`, et
la JVM ne charge (et donc n'initialise) cette classe imbriquée que la première fois qu'elle est référencée,
ce qui donne une initialisation lazy sans aucune synchronisation, garantie par la thread-safety
du class loading de la JVM. Elle est préférée au double-checked locking parce qu'elle obtient la laziness et la thread
safety gratuitement, sans la subtilité qu'exige ce pattern. Un `enum` à valeur unique est l'
autre approche couramment citée, et elle n'est *pas* simplement équivalente à Bill Pugh : elle est aussi
thread-safe et lazy par construction, mais elle protège en plus contre deux attaques que Bill Pugh
ne couvre pas — la réflexion (un appelant peut forcer un constructeur privé à s'exécuter deux fois via
`Constructor.setAccessible(true)`, mais la JVM garantit qu'un constructeur d'enum s'exécute exactement une fois
par constante) et la désérialisation (un singleton écrit à la main qui implémente `Serializable` peut être
désérialisé en une toute nouvelle seconde instance sauf si vous ajoutez explicitement `readResolve()` ; les enums
gèrent cela correctement sans code supplémentaire). Donc le vrai classement pour une réponse senior n'est pas « Bill
Pugh et enum conviennent tous les deux » — c'est « l'enum est strictement plus robuste face à une duplication malveillante ou
accidentelle ; Bill Pugh est le bon choix principalement quand le singleton ne peut pas être un enum
(par ex. il doit étendre une autre classe). »

**Exemple :**

```java
public class Registry {
    private Registry() { /* ... */ }

    private static class Holder {
        static final Registry INSTANCE = new Registry();
    }

    public static Registry getInstance() {
        return Holder.INSTANCE; // Holder class loads lazily, on first call, no lock needed
    }
}

// Reflection can still break Registry:
Constructor<Registry> c = Registry.class.getDeclaredConstructor();
c.setAccessible(true);
Registry second = c.newInstance(); // succeeds — a second, distinct instance

// An enum singleton closes that hole:
public enum EnumRegistry {
    INSTANCE;
}
// EnumRegistry.class.getDeclaredConstructor() throws NoSuchMethodException —
// enum constructors aren't invocable via reflection this way.
```

**Pourquoi c'est un piège :** traiter Bill Pugh et `enum` comme des « meilleures » réponses interchangeables — un
recruteur qui creuse (« et la réflexion ? ») teste si vous connaissez réellement la
faille, et pas seulement le nom du pattern.

*Voir aussi :* [Design Patterns Q8](design-patterns.md#problem-singleton-solve-implement-thread) (quand un Singleton est vraiment justifié) et [Design Patterns Q9](design-patterns.md#many-senior-engineers-treat-singleton) (pourquoi c'est souvent un anti-pattern).

#### Q75. 🟡 Pourquoi les `ThreadLocal`s conviennent-ils mal au code concurrent moderne, et que change `ScopedValue` ? {#threadlocal-poor-fit-modern-concurrent}
**Réponse :** Un `ThreadLocal` est un emplacement par thread, mutable et sans portée : n'importe qui peut le `set()`, il
vit jusqu'à ce que quelqu'un pense à le `remove()`, et sur un thread poolé il fait fuiter silencieusement la
valeur de la requête précédente dans la suivante ([Q75](#threadlocal-poor-fit-modern-concurrent)). Il coûte aussi de la mémoire par thread, ce qui cesse
d'être anodin à l'échelle des virtual threads ([Q80](#problem-virtual-threads-project-loom)) — un million de virtual threads signifie jusqu'à un million
de copies de chaque valeur de `ThreadLocal` — et `InheritableThreadLocal` copie les valeurs dans chaque thread
enfant de façon eager. `ScopedValue` (une API preview dans JDK 21–24, finale dans JDK 25) corrige la conception
plutôt que le symptôme : la valeur est **immuable**, **liée pour une portée bornée**
(`ScopedValue.where(KEY, v).run(...)`), automatiquement disparue à la sortie de cette portée (pas de fuite, pas de
`finally { remove(); }`), et **héritée à faible coût** par les threads forkés dans la portée via la
structured concurrency, sans copie. Le coût du changement : c'est à sens unique (un appelé ne peut pas
`set` une valeur que l'appelant relit — il ne peut que la re-lier pour une portée imbriquée), donc un
*contexte* par requête (utilisateur, trace id, tenant) convient parfaitement alors que des *caches mutables* par thread non. Tant que
vous ne pouvez pas migrer, gardez l'usage de `ThreadLocal` minuscule, encapsulez-le dans une seule classe avec un `try/finally` qui
le vide toujours, et n'y stockez jamais d'objets lourds.

**Exemple :**

```java
// ThreadLocal: must be cleared manually or it leaks into the next task on a pooled thread.
static final ThreadLocal<User> CURRENT = new ThreadLocal<>();

void handle(Request r) {
    CURRENT.set(auth(r));
    try { service.process(r); }
    finally { CURRENT.remove(); }         // forget this line -> data bleeds between requests
}

// ScopedValue (JDK 25): bound for the lifetime of run(), then automatically unbound.
static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();

void handle(Request r) {
    ScopedValue.where(CURRENT_USER, auth(r))
               .run(() -> service.process(r));   // service can call CURRENT_USER.get()
}
```

**Pourquoi c'est un piège :** la réponse qui sonne solide « ThreadLocal, ça va, il suffit d'appeler `remove()` »
ignore que la correction dépend alors de chaque chemin de code qui doit y penser — tout l'intérêt de la
question est de savoir si vous pouvez expliquer *pourquoi* un global mutable sans portée par thread est la mauvaise
abstraction, et pas seulement réciter la fuite.

#### Q76. 🟡 Quelle est la différence entre utiliser `ExecutorService` et créer des objets `Thread` bruts, et quel est un piège courant avec le common fork-join pool ? {#using-executorservice-creating-raw-thread}
**Réponse :** `ExecutorService` découple la soumission des tâches de la gestion des threads — vous soumettez
des `Runnable`s ou `Callable`s à un pool de taille bornée (ou un virtual-thread-per-task), récupérez des
`Future`s, et le pool gère la réutilisation, la mise en file et l'arrêt ; la création brute de `Thread` ne vous donne rien
de tout cela et ne passe pas à l'échelle au-delà d'une poignée de threads. Le piège courant : `parallelStream()` et
les méthodes async par défaut de `CompletableFuture` (`thenApplyAsync` sans executor explicite, etc.)
utilisent toutes deux le `ForkJoinPool.commonPool()` partagé, dimensionné par défaut à
`availableProcessors() - 1` — y soumettre un appel I/O bloquant (une requête JDBC, un appel HTTP)
peut affamer *tous les autres* parallel streams et `CompletableFuture` async par défaut de l'ensemble du processus
JVM, puisqu'ils partagent tous ce seul pool, y compris ceux de bibliothèques sans rapport que vous ne
contrôlez pas. Le travail bloquant appartient à son propre executor dédié, dimensionné pour la charge bloquante
(souvent bien plus grand que le nombre de CPU, puisque les threads bloqués ne consomment pas de CPU).

**Exemple :**

```java
// Dangerous: a slow HTTP call inside parallelStream() eats a commonPool thread
// that every other parallelStream() call in the JVM is also competing for.
List<String> results = urls.parallelStream()
    .map(url -> httpClient.get(url)) // blocking call on the shared commonPool
    .toList();

// Fix: give blocking work its own dedicated, sized-for-blocking pool.
ExecutorService ioPool = Executors.newFixedThreadPool(50);
List<Future<String>> futures = urls.stream()
    .map(url -> ioPool.submit(() -> httpClient.get(url)))
    .toList();
```

**Pourquoi c'est un piège :** le bug n'apparaît pas dans le code qui le contient — il apparaît sous la forme d'un
ralentissement sans rapport apparent, apparemment aléatoire, dans une partie complètement différente de l'application qui
utilise elle aussi `parallelStream()` ou des `CompletableFuture` async par défaut.

#### Q77. 🟡 Quelle est la différence entre une charge CPU-bound et I/O-bound, et comment cela change-t-il le dimensionnement des pools de threads ? {#cpu-bound-o-bound-workloads}
**Réponse :** Une tâche **CPU-bound** occupe un cœur à calculer (parsing, hachage, compression, génération de rapports) :
sa vitesse est limitée par le nombre de cœurs, donc plus de threads que de cœurs n'ajoute que des changements de contexte.
Une tâche **I/O-bound** passe l'essentiel de son temps à *attendre* (appel HTTP, requête SQL, disque, broker de
messages) : le thread est bloqué et le CPU inactif, on peut donc lancer beaucoup plus de threads que de cœurs pour occuper
le matériel. La formule classique est `threads ≈ cœurs × (1 + temps d'attente / temps de calcul)` : avec 8 cœurs et une
tâche qui attend 90 ms pour 10 ms de calcul, on obtient environ 80 threads, alors qu'une tâche purement CPU en reçoit
environ 8 (ou `cœurs + 1`). En pratique on ne mélange pas : on donne au calcul un petit pool fixe (ou
`ForkJoinPool.commonPool()` / streams parallèles) et aux I/O bloquantes leur propre pool, plus grand mais *borné*, pour
qu'une dépendance lente ne puisse ni affamer le calcul ni épuiser tous les threads. Les threads virtuels changent le côté
I/O : on peut en créer un par tâche bloquante et cesser de dimensionner le pool à la main (voir
[Java Q80](java-core-jvm.md#problem-virtual-threads-project-loom)), mais ils n'apportent rien au CPU-bound, toujours limité par les cœurs. Mesurez avant de
régler : CPU proche de 100 % avec une courte file d'exécution signale du CPU-bound ; CPU bas avec beaucoup de threads
`WAITING` et une latence croissante signale de l'I/O-bound (voir [Java Q90](java-core-jvm.md#profile-slow-cpu-hungry-java) pour le profilage).

**Exemple :**

```java
int cores = Runtime.getRuntime().availableProcessors();
ExecutorService cpuPool = Executors.newFixedThreadPool(cores);           // calcul : ~cœurs
ThreadPoolExecutor ioPool = new ThreadPoolExecutor(                       // appels bloquants : plus grand mais borné
        50, 50, 60, TimeUnit.SECONDS, new ArrayBlockingQueue<>(500),
        new ThreadPoolExecutor.CallerRunsPolicy());                       // contre-pression plutôt qu'une file non bornée

CompletableFuture.supplyAsync(() -> patientApi.fetch(id), ioPool)         // attente réseau
                 .thenApplyAsync(this::computeRiskScore, cpuPool);        // puis calcul
```

**Pourquoi c'est un piège :** un seul pool partagé pour tout laisse une rafale d'appels HTTP lents occuper tous les threads
et affamer le calcul (et les health checks) ; et `newCachedThreadPool` pour de l'I/O n'a aucune borne, si bien qu'un aval
lent finit en `OutOfMemoryError: unable to create native thread`. Voir [Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread) pour les pièges des
executors.

#### Q78. 🟡 Les parallel streams : comment ça marche, et quand les utiliser ? {#parallel-streams-when-worth-it}
**Réponse :** `parallelStream()` (ou `.parallel()`) découpe la source en morceaux (via un `Spliterator`), les traite sur
plusieurs threads du **`ForkJoinPool.commonPool()`** (taille = nombre de cœurs − 1, plus le thread appelant), puis combine
les résultats. C'est rentable **seulement** pour un gros volume de calcul **CPU**, sur une source facile à découper, avec
des opérations **sans état partagé**. Dans tous les autres cas, c'est plus lent ou faux. Par défaut on reste en séquentiel :
on passe en parallèle pour un calcul CPU lourd sur une grosse collection, après mesure, et jamais pour des appels réseau.

**Exemple :**

```java
// Bon candidat : beaucoup d'éléments, calcul CPU, source découpable, aucune mutation partagée
BigDecimal totalRisk = positions.parallelStream()          // ArrayList : découpage en O(1)
        .map(riskEngine::computeVaR)                         // calcul lourd et pur
        .reduce(BigDecimal.ZERO, BigDecimal::add);           // opération associative, identité correcte

// Faux : état partagé non thread-safe
List<String> out = new ArrayList<>();
names.parallelStream().map(String::toUpperCase).forEach(out::add);   // pertes ou ArrayIndexOutOfBoundsException
List<String> ok = names.parallelStream().map(String::toUpperCase).toList();   // le collector gère la fusion

// Ordre : forEach ne respecte pas l'ordre en parallèle
IntStream.range(0, 5).parallel().forEach(System.out::print);         // ex. 31042
IntStream.range(0, 5).parallel().forEachOrdered(System.out::print);  // 01234, mais on perd une partie du gain
```

**Quand c'est rentable : la grille à donner.**

| Critère | Favorable | Défavorable |
|---|---|---|
| Volume × coût par élément | grand (règle empirique : N × Q > 10 000) | quelques centaines d'éléments simples |
| Nature du travail | CPU pur | I/O bloquante (HTTP, base, fichiers) |
| Source | `ArrayList`, tableau, `IntStream.range` | `LinkedList`, `Stream.iterate`, `BufferedReader.lines` |
| Opérations | sans état, associatives | `sorted`, `distinct`, `limit`, `findFirst` sur source ordonnée |
| Contexte | batch, calcul isolé | serveur web : le common pool est partagé par toute la JVM |

**Pièges :**
- **I/O dans un parallel stream** : les quelques threads du common pool restent bloqués, et tous les autres parallel
  streams et `CompletableFuture` sans pool explicite de l'application attendent.
- **`reduce` mal écrit** : l'identité doit être neutre. `reduce(1, Integer::sum)` en parallèle ajoute 1 par morceau. La
  fonction doit être associative (pas de soustraction).
- **Contexte de thread perdu** : `@Transactional`, `SecurityContext`, MDC des logs et `ThreadLocal` ne suivent pas sur les
  threads du pool.
- **Mesurer** avant de conclure (JMH) : le coût du découpage et de la fusion dépasse souvent le gain.
- Pool personnalisé : `customPool.submit(() -> list.parallelStream()...).get()` fonctionne, mais c'est un détail
  d'implémentation. Pour de l'I/O, utiliser plutôt des `CompletableFuture` sur un pool dédié ou des virtual threads.

Voir [Java Q55, pièges des streams](java-core-jvm.md#common-ways-stream-pipeline-goes) et
[R34, pool par défaut](java-core-jvm.md#completablefuture-create-own-thread-pool).

#### Q79. 🟡 Décrivez `thenApply` vs `thenCompose` vs `thenCombine` sur `CompletableFuture`, et nommez un piège courant. {#thenapply-thencompose-thencombine-completablefuture-name}
**Réponse :** `thenApply` transforme le résultat avec une fonction simple (`T -> U`) — à utiliser quand
l'étape suivante n'est pas elle-même async. `thenCompose` aplatit une étape qui *retourne* un autre
`CompletableFuture` (`T -> CompletableFuture<U>`) — l'équivalent async de `flatMap` ; utiliser
`thenApply` ici vous donnerait un `CompletableFuture<CompletableFuture<U>>`, ce qui signifie presque toujours
que celui qui le consomme a oublié de déballer une couche. `thenCombine` joint deux futures *indépendants*
une fois les deux terminés, en exécutant une `BiFunction` sur les deux résultats. Le piège courant est d'appeler
`.get()` ou `.join()` sur un future à l'intérieur du callback d'un autre future (ou pire, sur un thread
de requête) — cela bloque un thread en attente d'un travail async, ce qui va à l'encontre de l'objectif et, sur le
common pool, risque la même famine qu'à la [Q78](#parallel-streams-when-worth-it). Composez la chaîne au lieu de bloquer en cours de route.

**Exemple :**

```java
CompletableFuture<User> userFuture = fetchUser(id);

// Wrong shape: thenApply on a step that returns a future -> nested future.
CompletableFuture<CompletableFuture<Order>> nested =
    userFuture.thenApply(user -> fetchLatestOrder(user)); // fetchLatestOrder returns a CF<Order>

// Correct: thenCompose flattens it.
CompletableFuture<Order> flat =
    userFuture.thenCompose(user -> fetchLatestOrder(user));

// Combining two independent futures:
CompletableFuture<Profile> profileFuture = fetchProfile(id);
CompletableFuture<Dashboard> dashboard =
    flat.thenCombine(profileFuture, (order, profile) -> new Dashboard(order, profile));
```

**Pourquoi c'est un piège :** le compilateur accepte sans problème la version `thenApply` avec un future imbriqué —
c'est un bug de forme de type, pas une erreur de syntaxe, donc il n'apparaît que lorsqu'un appelant essaie d'utiliser le
résultat et obtient un `CompletableFuture` là où il attendait la vraie valeur.

**Délais et repli :** `future.orTimeout(2, TimeUnit.SECONDS).exceptionally(ex -> fallback)` borne l'attente et fournit une
valeur de repli si l'appel échoue ou expire.

#### Q80. 🟡 Quel problème les virtual threads (Project Loom) résolvent-ils réellement, et où échouent-ils encore ? {#problem-virtual-threads-project-loom}
**Réponse :** Les platform threads sont de fines enveloppes autour de threads OS — coûteux à créer
(stacks de l'ordre du mégaoctet) et limités en nombre (des milliers, pas des millions), ce qui explique pourquoi
les serveurs I/O-bound à forte concurrence se sont historiquement tournés vers la programmation réactive/async
(callbacks, chaînes de `CompletableFuture`, WebFlux) pour éviter de bloquer un thread rare sur un appel
réseau lent. Les virtual threads sont gérés par la JVM, bon marché (kilooctets, des millions possibles), et quand un
virtual thread bloque sur de l'I/O, la JVM le démonte de son platform thread carrier et libère ce
platform thread pour exécuter d'autres virtual threads — on peut donc écrire du code ordinaire bloquant et séquentiel
(`InputStream.read()`, appels JDBC) et obtenir quand même une scalabilité de type réactif en coulisses,
sans restructurer le code en callbacks. Les deux endroits où cela pose encore problème en production : (1)
un virtual thread qui bloque *à l'intérieur* d'un bloc `synchronized` ne peut pas être démonté — il épingle
son carrier thread à la place, reproduisant silencieusement l'ancien problème de famine de threads (voir S11) ; et (2)
comme les virtual threads sont si bon marché que les gens en lancent des millions, tout état par thread
qui était « gratuit » à l'échelle des platform threads — le plus souvent un `ThreadLocal` contenant un gros
objet — cesse de l'être, puisqu'il est maintenant multiplié par des ordres de grandeur de threads en plus, et
`ThreadLocal` n'a jamais été conçu avec cette cardinalité en tête.

**Exemple :**

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        executor.submit(() -> {
            // Ordinary blocking JDBC/HTTP call here — the JVM unmounts this
            // virtual thread from its carrier while it waits, instead of
            // parking a whole OS thread.
            Thread.sleep(Duration.ofMillis(50));
        });
    }
} // platform threads would never scale to 100,000 concurrent blocking tasks like this
```

**Pourquoi c'est un piège :** « les virtual threads rendent le code bloquant gratuit » n'est vrai que jusqu'à ce qu'un
bloc `synchronized` ou un `ThreadLocal` surdimensionné soit sur le hot path — un recruteur qui demande
« qu'est-ce qui pourrait mal tourner ? » vérifie si vous connaissez les deux modes de défaillance concrets, pas seulement le
bénéfice affiché.

#### Q81. 🟡 Quand choisiriez-vous des virtual threads plutôt qu'une stack réactive (WebFlux) pour un service I/O-bound à forte concurrence, et inversement ? {#virtual-threads-reactive-stack-webflux}
**Réponse :** Les virtual threads ([Q80](#problem-virtual-threads-project-loom)) l'emportent quand le codebase, ses bibliothèques et son outillage de debug
supposent du code bloquant et synchrone — la plupart des drivers JDBC, la plupart de la logique métier existante, des stack traces
qui se lisent de haut en bas — et que vous voulez une concurrence à l'échelle réactive sans réécriture réactive
complète ; vous obtenez cette scalabilité essentiellement « gratuitement » sur du code bloquant non modifié, et les thread
dumps restent lisibles. Reactive/WebFlux l'emporte encore quand vous avez besoin d'une vraie sémantique de backpressure (un
consommateur lent signalant explicitement à un producteur rapide de ralentir — les virtual threads ne vous donnent pas
cela, puisque chaque virtual thread exécute toujours le code synchrone que vous avez écrit, sans signal au
producteur pour ralentir), ou quand vos sources de données sont déjà entièrement non bloquantes de bout en bout
(R2DBC, Mongo réactif) et les réécrire en bloquant reviendrait à jeter cet acquis. En pratique : par défaut,
préférer les virtual threads pour les services CRUD/proxy/orchestration typiques maintenant qu'ils sont stables et que les
bibliothèques bloquantes « fonctionnent simplement » dessus ; recourir au réactif spécifiquement quand la backpressure ou un
pipeline entièrement non bloquant est l'exigence réelle, pas un choix par défaut fait parce que
« le réactif, c'est la manière moderne ».

**Exemple :**

```java
// Virtual-thread style: ordinary blocking code, scales via cheap threads.
@GetMapping("/orders/{id}")
String getOrder(@PathVariable String id) {
    return jdbcTemplate.queryForObject(
        "select * from orders where id = ?", String.class, id); // blocks the virtual thread only
}

// Reactive style: explicit backpressure-aware pipeline, no thread blocks at all.
@GetMapping("/orders/{id}")
Mono<String> getOrderReactive(@PathVariable String id) {
    return r2dbcTemplate.selectOne(Query.query(where("id").is(id)), String.class);
}
```

**Pourquoi c'est un piège :** « utilisez des virtual threads partout, le réactif est obsolète maintenant » est une
surcorrection — c'est vrai pour le cas CRUD courant mais faux dès que la backpressure ou un aval
déjà réactif est une exigence réelle, et une réponse senior nomme cette frontière
au lieu de choisir un vainqueur universel.

### 12. Mémoire de la JVM et ramasse-miettes {#topic-memory-gc}

**Pensez-y ainsi :** la pile (stack) est votre bureau (petit, rapide, vidé à la fin d'une tâche) ; le tas (heap) est un grand entrepôt ; le ramasse-miettes est l'équipe de nettoyage qui jette les cartons que plus personne ne désigne. Une « fuite » est un carton qu'on désigne encore par erreur.

```java
Order o = new Order();   // `o` sur la pile (bureau), l'objet Order sur le tas (entrepôt)
```

#### Q82. 🟢 Heap ou stack : qu'est-ce qui vit où ? {#heap-vs-stack}
**Réponse :** La **stack** est propre à chaque thread : elle contient une *frame* par appel de méthode, avec les variables
locales, les primitifs et les **références**. Elle est libérée automatiquement au retour de la méthode. Le **heap** est
partagé par tous les threads : il contient **tous les objets** (et les tableaux), et c'est le garbage collector qui le
libère.

| | Stack | Heap |
|---|---|---|
| Contenu | frames : variables locales, primitifs, références, adresse de retour | objets, tableaux, string pool (depuis Java 7) |
| Portée | un thread | toute la JVM |
| Durée de vie | celle de l'appel de méthode | jusqu'à ce que l'objet ne soit plus accessible |
| Libération | automatique, au dépilement | garbage collector |
| Taille | petite, `-Xss` (souvent 512 Ko à 1 Mo) | grande, `-Xms` / `-Xmx` |
| Vitesse | allocation quasi gratuite | allocation rapide (TLAB), mais coût du GC |
| Thread-safety | naturelle : rien n'est partagé | à gérer |
| Erreur si plein | `StackOverflowError` | `OutOfMemoryError: Java heap space` |

**Exemple :**

```java
void book(int qty) {                   // qty : primitif, dans la frame de book (stack)
    Trade t = new Trade("T1", qty);    // t : référence sur la stack ; l'objet Trade : sur le heap
    List<Trade> batch = List.of(t);    // une 2e référence vers le même objet du heap
    repo.save(t);                      // nouvelle frame empilée pour save, dépilée au retour
}                                      // frame de book dépilée : l'objet Trade devient éligible au GC
```

**Pièges :**
- « Les primitifs sont sur la stack » n'est vrai que pour les **variables locales**. Un champ `int` d'un objet vit dans
  l'objet, donc sur le heap.
- Java passe tout **par valeur** : pour un objet, c'est la référence qui est copiée. Réaffecter le paramètre ne change rien
  chez l'appelant ; modifier l'objet, si.
- Le JIT peut éviter une allocation sur le heap grâce à l'*escape analysis* (objet qui ne sort pas de la méthode).

**Usage réel :** diagnostiquer : `StackOverflowError` → récursion ; `OutOfMemoryError` → heap dump et Eclipse MAT. Dans un
conteneur, la mémoire totale = heap + metaspace + stacks des threads + mémoire native : d'où `-XX:MaxRAMPercentage=75`
plutôt que 100 %. Détail des zones : [R48](java-core-jvm.md#java-memory-management-different-jvm).

#### Q83. 🟡 Que sont les références fortes, soft, weak et phantom, et quand sont-elles utiles ? {#strong-soft-weak-phantom-references}
**Réponse :** Une variable normale est une référence **forte** : l'objet ne peut pas être collecté tant qu'elle existe.
`WeakReference` n'empêche pas la collecte : le prochain GC l'efface dès que plus rien de fort ne pointe vers l'objet, ce
qui convient aux maps de canonicalisation (`WeakHashMap`, registres de listeners) et à « ne le garde pas en vie pour moi ».
`SoftReference` n'est effacée que lorsque la mémoire est tendue, une stratégie de cache (désormais rarement
recommandée) ; de vrais caches (Caffeine) avec limites de taille/durée sont préférables. `PhantomReference` + `Cleaner`
exécutent un nettoyage après la collecte d'un objet, le remplaçant moderne de `finalize()`. Vérifiez toujours que `get()`
n'est pas `null`, car le référent peut disparaître à tout moment.

**Exemple :**

```java
WeakReference<byte[]> ref = new WeakReference<>(new byte[10_000_000]);
System.gc();
System.out.println(ref.get());          // très probablement null : rien d'autre ne tenait le tableau

Map<Session, Metadata> meta = new WeakHashMap<>();   // l'entrée disparaît quand la clé Session est collectée

Cleaner cleaner = Cleaner.create();
Cleaner.Cleanable c = cleaner.register(resourceOwner, () -> nativeFree(handle));   // simple filet de sécurité
```

**Pourquoi c'est important :** une `HashMap` ordinaire utilisée comme cache garde chaque clé à jamais : une « fuite mémoire
malgré le GC » classique (voir la question sur les fuites). `WeakHashMap` ne corrige le problème que si la *valeur* ne
référence pas fortement sa clé.

#### Q84. 🟡 Expliquez l'analyse d'accessibilité (reachability) et les GC roots, et nommez deux algorithmes de garbage collection. {#reachability-analysis-gc-roots-name}
**Réponse :** La JVM n'utilise pas de comptage de références ; elle trace périodiquement l'accessibilité depuis un
ensemble fixe de **GC roots** — variables locales et paramètres sur la stack de chaque thread vivant,
champs statiques, références JNI détenues par du code natif, et quelques autres (monitors actifs, références
internes de la JVM) — en suivant chaque référence transitivement. Tout ce qui n'est pas accessible depuis une
root est du garbage, quel que soit le nombre d'objets qui se référencent mutuellement (c'est pourquoi les
cycles de références ne sont pas une fuite en Java, contrairement au comptage de références naïf — deux objets qui ne se référencent que
entre eux mais que rien d'autre n'atteint sont quand même collectés ensemble). Deux algorithmes nommés :
**G1 (Garbage First)**, le défaut depuis Java 9, qui divise le heap en régions de taille fixe
et collecte en premier celles qui contiennent le plus de garbage, visant un objectif de temps de pause configurable
plutôt qu'une disposition fixe en générations ; et **ZGC**, un collector concurrent à faible latence
(pauses cibles inférieures à la milliseconde même sur de très grands heaps, utilisant des colored pointers et des load barriers
pour faire le marquage et la relocalisation en concurrence avec les threads applicatifs) dont le temps de pause reste
à peu près plat quelle que soit la taille du heap, contrairement aux pauses de G1 qui croissent encore quelque peu avec la taille
du live set.

**Exemple :**

```java
class Node {
    Node other;
}

void demo() {
    Node a = new Node();
    Node b = new Node();
    a.other = b;
    b.other = a; // a and b reference each other — a reference-counting GC would leak this

    a = null;
    b = null;
    // Neither local variable is a GC root anymore, so the a<->b cycle
    // is unreachable as a whole and gets collected on the next cycle,
    // despite the objects still referencing each other.
}
```

**Pourquoi c'est un piège :** les candidats issus d'un langage à comptage de références (Python, Swift,
Objective-C) supposent parfois que Java a le même problème de fuite par cycle que ces langages ont sans
collector de cycles — le GC tracing de Java n'a jamais eu ce problème.

#### Q85. 🟡 Décrivez comment choisir entre G1, ZGC et Shenandoah pour un service sensible à la latence. {#choosing-g1-zgc-shenandoah-latency}
**Réponse :** Partez de la contrainte réelle, pas du nom du collector : G1 est le défaut sûr —
mature, bien compris, basé sur des régions, avec des objectifs de temps de pause ajustables (`-XX:MaxGCPauseMillis`) — et
convient à la plupart des services où « une pause occasionnelle de quelques dizaines de millisecondes » est acceptable. Si le
service a un budget de pause strict inférieur à 10 ms (ou à la milliseconde) quelle que soit la taille du heap — un système
de trading, un chemin de real-time bidding — ZGC et Shenandoah sont les collectors concurrents à faible pause,
qui font le marquage et le compactage en concurrence avec les threads applicatifs au lieu de stopper le monde
pour cela ; ZGC en particulier fait évoluer le temps de pause indépendamment de la taille du heap (via colored pointers
et load barriers, voir [Q85](#choosing-g1-zgc-shenandoah-latency)), donc il reste plat même sur de très grands heaps (des centaines de Go), alors que
les pauses stop-the-world de G1 augmentent encore quelque peu avec un live set plus grand. Le compromis pour les deux
collectors concurrents est un overhead CPU un peu plus élevé (le travail concurrent entre en compétition avec les threads
applicatifs pour les cœurs) et, historiquement, un coût en débit par rapport à G1 — même si cet écart s'est réduit
de façon significative dans les versions récentes du JDK. La réponse digne d'un entretien énonce d'abord l'exigence réelle de
latence (un nombre, en millisecondes, lié à un SLO), puis choisit le collector qui y correspond,
plutôt que de partir par défaut sur « ZGC est plus récent donc meilleur » — un job ETL batch sans exigence de
latence côté utilisateur ne tire rien des faibles pauses de ZGC et paie son overhead CPU sans aucun bénéfice.

**Exemple :**

```yaml
# G1 — safe default, tunable pause goal:
-XX:+UseG1GC -XX:MaxGCPauseMillis=200

# ZGC — sub-millisecond pauses, flat regardless of heap size, more CPU overhead:
-XX:+UseZGC

# Choosing between them isn't a flag decision, it's an SLO decision:
# "p99 request latency must stay under 15ms" -> ZGC is a candidate.
# "occasional 100ms pause is acceptable, we care more about throughput" -> G1.
```

**Pourquoi c'est un piège :** choisir un collector sur sa réputation (« ZGC est le plus rapide ») plutôt que sur le
SLO de latence réel du service est un signal d'alarme — un job batch sans exigence de latence ne gagne
rien avec ZGC et en paie l'overhead pour rien, alors qu'un service avec un budget réel inférieur à 10 ms
qui reste sur G1 « parce que c'est le défaut » ne satisfait pas sa propre exigence.

#### Q86. 🟡 Java a un garbage collection — comment une fuite mémoire peut-elle encore se produire ? {#java-has-garbage-collection-memory}
**Réponse :** Le GC ne récupère que les objets *inaccessibles* ; une « fuite » en Java est en réalité une accessibilité
involontaire — quelque chose détient encore une référence vers des objets dont plus personne n'a besoin, donc ils ne
deviennent jamais éligibles à la collecte. Causes classiques : une collection `static` (cache, liste de listeners) qui
ne fait que grossir et n'est jamais élaguée ; des listeners/callbacks enregistrés jamais désenregistrés, maintenant en vie
tout le graphe d'objets qu'ils capturent ; et des valeurs de `ThreadLocal` non vidées avant qu'un thread ne soit
rendu à un pool — comme les threads poolés vivent indéfiniment, tout ce qui reste dans leur map `ThreadLocal`
vit avec eux, ce qui est une fuite particulièrement vicieuse dans les thread pools d'app-server car elle est
invisible jusqu'à ce que le heap grossisse depuis des jours. Les virtual threads ([Q80](#problem-virtual-threads-project-loom)) ne suppriment pas ce risque ;
ils peuvent l'aggraver en volume, car un mauvais usage de `ThreadLocal` qui était borné par « quelques centaines de
platform threads dans le pool » devient non borné par « autant de virtual threads qui se trouvent être vivants
en ce moment » si la valeur n'est jamais vidée.

**Exemple :**

```java
class RequestContext {
    private static final ThreadLocal<byte[]> BUFFER = ThreadLocal.withInitial(() -> new byte[1_000_000]);

    void handle() {
        BUFFER.get(); // do work with a per-thread scratch buffer
        // missing: BUFFER.remove();
        // On a pooled platform thread, this 1 MB buffer lives forever, tied to
        // that thread — multiply by pool size and it's a slow, steady leak.
    }
}
```

**Pourquoi c'est un piège :** « le GC gère la mémoire pour moi » est l'hypothèse qui est remise en cause ici —
le recruteur veut entendre qu'une fuite est un bug d'accessibilité dont l'*application* est responsable, et non
quelque chose qu'on pourrait attendre d'un garbage collector qu'il détecte ou corrige.

**Diagnostiquer une fuite :** `jcmd <pid> GC.heap_dump /tmp/heap.hprof`, puis Eclipse MAT (*dominator tree* et *Leak
Suspects*). Signal typique : l'Old Gen remonte après chaque full GC.

#### Q87. 🟡 Quelle est la différence entre `StackOverflowError` et `OutOfMemoryError`, et d'où vient réellement chacune ? {#stackoverflowerror-outofmemoryerror-each-come}
**Réponse :** Les deux sont des `Error`s (pas des `Exception`s — la JVM signale quelque chose dont l'application
ne devrait généralement pas essayer de se remettre), mais elles viennent de régions mémoire différentes.
`StackOverflowError` se produit quand la call stack d'un seul thread dépasse sa taille fixe — presque
toujours une récursion non bornée ou excessivement profonde ; augmenter `-Xss` la retarde mais un vrai bug de
récursion infinie l'atteindra quand même tôt ou tard, simplement plus tard. `OutOfMemoryError` se produit sur
le heap (`OutOfMemoryError: Java heap space`, quand les objets vivants plus le garbage dépassent le
heap configuré et que le GC ne peut pas en libérer assez), ou dans le metaspace (`OutOfMemoryError: Metaspace`, dû au
chargement de trop de classes — un symptôme classique de fuite de classloader, voir S12), ou même à cause de trop de
threads (`OutOfMemoryError: unable to create new native thread`, atteignant une limite de threads OS,
ce qui est une raison de plus pour laquelle les virtual threads ([Q80](#problem-virtual-threads-project-loom)) ont changé le mode de défaillance du code à forte concurrence —
cette erreur précise devient bien moins probable quand les threads sont bon marché) — le message spécifique après
les deux-points est la première chose à lire, puisque la correction diffère complètement selon la région.

**Exemple :**

```java
// StackOverflowError — unbounded recursion, not a heap problem at all.
long factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1); // no base-case bug needed —
                                               // a large enough n alone overflows the stack
}

// OutOfMemoryError: Java heap space — a genuinely unbounded live set.
List<byte[]> leak = new ArrayList<>();
while (true) {
    leak.add(new byte[1_000_000]); // never removed, always reachable via `leak`
}
```

**Pourquoi c'est un piège :** les candidats recourent parfois à « augmenter le heap » ou « augmenter la taille de
la stack » comme correction universelle pour les deux — cela traite le symptôme, pas la cause racine propre à chaque région,
et les deux erreurs continuent de se reproduire (simplement plus tard) si l'algorithme sous-jacent est réellement non borné.

**Les causes typiques d'un `StackOverflowError` :**

```java
// 1. Récursion sans cas d'arrêt
static int depth(int n) { return depth(n + 1); }

// 2. Récursion correcte mais trop profonde : une liste chaînée d'un million de nœuds
static int length(ListNode n) { return n == null ? 0 : 1 + length(n.next); }

// Correction : version itérative, profondeur de stack constante
static int lengthIter(ListNode n) {
    int len = 0;
    for (; n != null; n = n.next) len++;
    return len;
}

// 3. Le cas réel le plus fréquent : relation bidirectionnelle JPA + toString/equals/JSON générés
@Entity class Order  { @OneToMany(mappedBy = "order") List<OrderLine> lines; /* toString() inclut lines */ }
@Entity class OrderLine { @ManyToOne Order order; /* toString() inclut order */ }
// order.toString() → line.toString() → order.toString() → ... → StackOverflowError
// Jackson : "Infinite recursion (StackOverflowError)" → @JsonManagedReference / @JsonBackReference, ou un DTO
```

- Java n'optimise **pas** la récursion terminale : même une récursion « en queue » consomme une frame par appel.
- Augmenter `-Xss` repousse le problème sans le régler, et multiplie la mémoire réservée par le nombre de threads.
- La trace de pile est tronquée (1 024 lignes par défaut) : chercher le motif qui se répète.
- Lombok `@Data` / `@ToString` sur des entités bidirectionnelles : exclure le côté inverse (`@ToString.Exclude`). Parcours
  d'arbres profonds : pile explicite (`ArrayDeque`). Voir aussi [Scénario S10](java-core-jvm.md#newly-deployed-feature-crashes-stackoverflowerror).

### 13. Internes de la JVM et performance {#topic-jvm-internals}

**Pensez-y ainsi :** la JVM observe quelles recettes vous cuisinez le plus souvent et en fait une routine mémorisée et rapide (JIT). Pour savoir pourquoi la cuisine est lente, on mesure d'abord (profileur), on ne devine pas.

```bash
jcmd <pid> Thread.print     # que fait chaque thread en ce moment ?
```

#### Q88. 🔴 Comment fonctionne le chargement de classes, et qu'apporte JPMS (les modules) ? {#class-loading-jpms-modules-add}
**Réponse :** Les classes sont chargées paresseusement par une hiérarchie de class loaders : **bootstrap** (cœur du
JDK), **platform** et **application** (votre classpath), avec **délégation au parent** (on demande d'abord au parent).
Les serveurs d'applications, les fat jars Spring Boot et les systèmes de plugins ajoutent leurs propres loaders. Une
classe est identifiée par son nom **et** son loader, d'où les « `ClassCastException`: com.acme.Foo cannot be cast to
com.acme.Foo » (deux loaders ont chargé la même classe), et d'où les fuites mémoire au redéploiement dans un conteneur,
via un class loader maintenu en vie par un thread ou une référence statique. **JPMS** (modules Java 9) ajoute une
**encapsulation forte** : un `module-info.java` déclare ce qu'il `requires` et quels packages il `exports` ; les packages
non exportés sont inaccessibles même s'ils sont publics, et la réflexion exige `opens`. Il détecte au démarrage les
packages scindés et les dépendances manquantes. La plupart des applications Spring tournent encore sur le classpath,
mais c'est JPMS qui garde les internes du JDK fermés (d'où les options `--add-opens`) et permet des runtimes minimaux
avec `jlink`.

**Exemple :**

```java
module com.acme.billing {
    requires java.sql;
    exports com.acme.billing.api;          // API publique
    opens com.acme.billing.model to com.fasterxml.jackson.databind;   // réflexion pour Jackson seulement
}
```

#### Q89. 🔴 Que fait le compilateur JIT, et que sont l'escape analysis et la désoptimisation ? {#jit-compiler-escape-analysis-deoptimization}
**Réponse :** La JVM commence par **interpréter** le bytecode en le profilant. Les méthodes chaudes sont compilées par
**C1** (rapide, optimisation légère), puis les plus chaudes par **C2** (ou Graal) avec des optimisations agressives
fondées sur le profil observé : **inlining** (la plus importante, elle permet toutes les autres), déroulage de boucles,
et dévirtualisation des appels d'interface qui n'ont jamais vu qu'une implémentation. L'**escape analysis** vérifie si
un objet peut sortir de la méthode ou du thread ; sinon, le JIT peut éviter de l'allouer sur le tas (**scalar
replacement**) et supprimer ses verrous. Quand une hypothèse tombe (une deuxième implémentation est chargée, une
branche « impossible » est prise), la JVM **désoptimise** vers l'interpréteur et recompile plus tard. Conséquences : la
performance demande un **warm-up** ; les micro-benchmarks sans **JMH** sont trompeurs (élimination de code mort, pas de
warm-up) ; et les sites d'appel mégamorphiques (nombreuses implémentations) sont plus lents.

**Exemple :**

```yaml
-XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation
   1203  412   4   com.acme.Pricing::finalPrice (58 bytes)        <- C2 (tier 4)
   1890  412   4   com.acme.Pricing::finalPrice   made not entrant   <- désoptimisée
```

#### Q90. 🔴 Comment profiler un service Java lent ou gourmand en CPU en production ? {#profile-slow-cpu-hungry-java}
**Réponse :** Partez des métriques (CPU, temps de pause GC, taux d'allocation, pools de threads) pour savoir quelle
ressource sature. Utilisez ensuite des **profileurs à faible surcoût** utilisables en production : **Java Flight
Recorder** (intégré au JDK, environ 1 % de surcoût : `jcmd <pid> JFR.start duration=60s filename=rec.jfr`, puis
ouverture dans JDK Mission Control) donne échantillons CPU, allocations, verrous, GC et I/O ; **async-profiler** donne
des **flame graphs** CPU, allocation et verrous précis, sans biais de safepoint. Lisez le flame graph du large vers
l'étroit : les cadres larges sont là où passe le temps. Pour « c'est lent mais le CPU est bas », regardez les profils
en temps réel (wall-clock), la contention de verrous et les thread dumps (`jcmd <pid> Thread.print`) à la recherche de
threads qui attendent le pool, la base ou des verrous. Comparez avant et après un changement plutôt que de vous fier à
l'intuition.

**Exemple :**

```text
./asprof -e cpu -d 30 -f cpu.html <pid>
flame graph : 41 % dans com.fasterxml.jackson...serialize  <- sérialisation d'une réponse de 5 Mo par requête
./asprof -e alloc -d 30 -f alloc.html <pid>
```

#### Q91. 🔴 Comment mesurer correctement les performances de code Java (benchmark) ? {#benchmark-jmh-microbenchmark}
**Réponse :** Un `System.nanoTime()` naïf autour d'une boucle ment : le JIT n'est pas encore chaud, l'élimination de code
mort supprime le travail dont le résultat n'est pas utilisé, le « constant folding » précalcule les entrées, et le GC ou
la fréquence CPU ajoutent du bruit. Utilisez **JMH** (Java Microbenchmark Harness), qui exécute des itérations de
chauffe, plusieurs forks (JVM neuves) et fournit un `Blackhole` pour consommer les résultats. Rapportez les marges
d'erreur, comparez des chiffres *relatifs* sur la même machine, et testez avec des tailles d'entrée réalistes. Pour la
performance d'un service entier, le micro-benchmark est le mauvais outil : utilisez tests de charge et profilage.

**Exemple :**

```java
@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime) @OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5) @Measurement(iterations = 5) @Fork(2)
public class ConcatBench {
    String a = "order-", b = "42";

    @Benchmark public String plus()    { return a + b; }
    @Benchmark public String builder() { return new StringBuilder().append(a).append(b).toString(); }
}
// exécution : java -jar target/benchmarks.jar   (généré par le jmh-java-benchmark-archetype)
```

**Pourquoi c'est important :** un résultat du type « la version A est 3 fois plus rapide » sans chauffe ni forks est
généralement une erreur de mesure ; et le vrai goulot d'étranglement n'est presque jamais ce que vous avez
micro-benchmarké.

#### Q92. 🔴 GraalVM native image vs une JVM classique — quand cela en vaut-il la peine ? {#graalvm-native-image-regular-jvm}
**Réponse :** Native image compile l'application à l'avance en un exécutable autonome, sous une **hypothèse de monde
fermé** : tout ce qui est atteignable doit être connu au build. Gains : démarrage en dizaines de millisecondes et
empreinte mémoire bien plus faible, ce qui convient aux fonctions serverless, aux CLI et aux charges qui descendent à
zéro. Coûts : builds longs, réflexion, proxies et ressources à déclarer (l'AOT de Spring Boot 3 génère la plupart des
hints, mais les bibliothèques sans métadonnées demandent une configuration manuelle), débit maximal inférieur à un JIT
C2 chaud sauf avec l'optimisation guidée par profil, et un runtime différent à déboguer et superviser. Pour des
services longue durée sur Kubernetes, une JVM classique avec **Class Data Sharing (AppCDS)**, le checkpoint/restore
**CRaC**, ou le cache AOT de Leyden dans les JDK récents apporte souvent l'essentiel du gain au démarrage avec moins de
contraintes.

#### Q93. 🔴 Pourquoi les images natives consomment-elles si peu de mémoire et démarrent-elles si vite, et que sacrifie-t-on ? {#native-images-little-memory-start}
**Réponse :** Une JVM classique fait à l'exécution ce qu'une image native a fait une seule fois au build. Au démarrage,
la JVM charge et vérifie les classes, interprète le bytecode, le profile, puis compile les méthodes chaudes avec C1/C2
sur des threads d'arrière-plan ; cela coûte du temps (de centaines de ms à plusieurs secondes) et de la mémoire
(Metaspace pour les métadonnées de classes, code cache du JIT, données de profilage, threads du compilateur et leur
mémoire de travail, souvent 100-300 Mo en plus du heap). **Native Image** déplace ce travail au build : une **analyse de
points-to** trouve tout ce qui est atteignable depuis `main` (le *monde fermé*) et **supprime le reste** (classes,
méthodes inutilisées, même des parties du JDK) ; certaines classes sont **initialisées au build** et le graphe d'objets
obtenu est écrit dans l'exécutable sous forme de **snapshot du heap de l'image**, donc l'application démarre avec son état
déjà construit ; le code est du code machine dès le départ (ni interpréteur, ni JIT, ni warm-up), et un petit runtime
(« Substrate VM ») avec un **Serial GC** simple et un petit heap par défaut remplace HotSpot. Résultat : typiquement
~20-50 ms de démarrage et une mémoire résidente plusieurs fois plus faible que la même application sur JVM.
Ce que l'on sacrifie : le **débit maximal** (C2 optimise avec de vrais profils d'exécution ; le code natif est compilé à
l'aveugle sauf si on lui fournit un profil via la **PGO**, Oracle GraalVM), le **temps et la RAM de build** (minutes et
plusieurs Go par build), les **fonctionnalités dynamiques** (réflexion, proxies, ressources et JNI doivent être connus au
build) et l'**outillage** (pas de parité JFR/attach/`jcmd`, débogage différent). C'est une optimisation de démarrage et
d'empreinte, pas une accélération générale.

**Exemple :**

```bash
# Même service Spring Boot, mesuré après démarrage + une requête (valeurs indicatives)
java -jar app.jar          # démarrage ~2,5 s   RSS ~380 Mo
./target/app               # démarrage ~0,05 s  RSS ~70 Mo
ps -o rss= -p <pid>        # mémoire résidente en Ko
```

#### Q94. 🔴 Comment construit-on une application Spring Boot 3 en image native, étape par étape ? {#build-spring-boot-3-application}
**Réponse :**

1. **Installer un JDK GraalVM** (21+ pour Boot 3.x) et le vérifier : `sdk install java <version-graalvm>`, puis
   `java -version` et `native-image --version` (Oracle GraalVM pour la PGO et G1 ; GraalVM CE sinon).
2. **Utiliser le build AOT de Spring Boot.** `spring-boot-starter-parent` définit déjà le profil `native` et enregistre
   `native-maven-plugin` ; Gradle demande le plugin `org.graalvm.buildtools.native`. Au build, Spring exécute le
   **traitement AOT** : il évalue les conditions et génère le code des définitions de beans ainsi que les **hints**
   de réflexion/proxy/ressources, au lieu de les découvrir à l'exécution.
3. **Construire l'exécutable :** `mvn -Pnative native:compile` (Gradle : `./gradlew nativeCompile`). Le binaire arrive
   dans `target/` ; comptez quelques minutes et 4-8 Go de RAM.
4. **Ou construire directement une image de conteneur** avec les Cloud Native Buildpacks, sans GraalVM local :
   `mvn -Pnative spring-boot:build-image` (Gradle : `./gradlew bootBuildImage`).
5. **Corriger les métadonnées manquantes.** Tout ce qui est résolu dynamiquement (réflexion, mapping JSON de vos propres
   classes, resource bundles, `Class.forName`, proxies JDK) doit être déclaré. Premier choix : les hints de Spring
   (`@RegisterReflectionForBinding`, `@ImportRuntimeHints` avec un `RuntimeHintsRegistrar`) ; pour les bibliothèques,
   le **dépôt de métadonnées d'atteignabilité GraalVM** (récupéré automatiquement par le plugin) ; en dernier recours :
   lancer l'application sur la JVM avec l'**agent de traçage** pour générer la config JSON, puis ne garder que
   l'utile.
6. **Tester en mode natif**, pas seulement sur la JVM : `mvn -PnativeTest test` (Gradle : `./gradlew nativeTest`)
   exécute la suite de tests compilée en image native ; lancer le binaire produit avec un smoke test en CI.
7. **L'expédier léger.** Un Dockerfile multi-étapes qui copie le binaire dans une base minimale (distroless/`scratch`
   avec liaison statique ou quasi statique : `--static --libc=musl` ou `--static-nolibc`). Limiter la mémoire avec les
   options natives (`-Xmx`, `-Xms` sont supportées par le Serial GC de l'image) et comparer RSS et démarrage à la
   référence JVM.
8. **Ne régler que si nécessaire :** mode build rapide `-Ob` en dev, `-O3`/**PGO** en production pour le débit
   (`--pgo-instrument`, charge représentative, rebuild avec `--pgo=default.iprof`), `--gc=G1` sur Oracle GraalVM quand
   les pauses du Serial GC gênent sur de plus gros heaps.

**Exemple :**

```xml
<!-- pom.xml : le parent fournit déjà le profil "native" ; les arguments de build supplémentaires vont ici -->
<plugin>
  <groupId>org.graalvm.buildtools</groupId>
  <artifactId>native-maven-plugin</artifactId>
  <configuration>
    <buildArgs>
      <buildArg>-Ob</buildArg>   <!-- builds de dev plus rapides ; à retirer en production -->
    </buildArgs>
  </configuration>
</plugin>
```

```java
@Configuration
@ImportRuntimeHints(AcmeHints.class)
class NativeConfig {}

class AcmeHints implements RuntimeHintsRegistrar {
    public void registerHints(RuntimeHints hints, ClassLoader cl) {
        hints.reflection().registerType(InvoiceDto.class, MemberCategory.values()); // lu par Jackson via la réflexion
        hints.resources().registerPattern("templates/*.html");                      // chargé depuis le classpath
    }
}
```

```bash
# Générer les hints d'une bibliothèque sans métadonnées : exercer l'application sur la JVM avec l'agent
java -agentlib:native-image-agent=config-output-dir=src/main/resources/META-INF/native-image -jar app.jar
```

#### Q95. 🔴 Comment réduire le temps de démarrage et de chauffe de la JVM sans passer à une image native ? {#reduce-jvm-startup-cds-crac}
**Réponse :** Options de la moins chère à la plus invasive : (1) **moins de travail au démarrage** : beans paresseux, moins
de scans du classpath, dépendances allégées ; (2) **Class Data Sharing (CDS / AppCDS)** : archiver la forme analysée de vos
classes chargées pour que la JVM les mappe au lieu de les recharger (`-XX:ArchiveClassesAtExit`, puis
`-XX:SharedArchiveFile` ; archivage dynamique automatique dans les JDK récents), un gain de démarrage souvent notable sans
changer le code ; (3) **réglage de la compilation par paliers** pour les processus de courte durée ; (4) **CRaC**
(Coordinated Restore at Checkpoint) : prendre un instantané d'une JVM chauffée et la restaurer en millisecondes (nécessite
un JDK compatible CRaC, et les ressources comme les sockets doivent être fermées/rouvertes autour du checkpoint) ; (5)
**image native GraalVM** pour le meilleur démarrage/mémoire, mais avec un coût de build et des compromis à l'exécution
(voir les questions sur l'image native).

**Exemple :**

```bash
# AppCDS : entraîner une fois, puis réutiliser
java -XX:ArchiveClassesAtExit=app.jsa -jar app.jar          # exécuter une charge typique, puis quitter
java -XX:SharedArchiveFile=app.jsa -jar app.jar             # démarrage plus rapide, même code

# Spring Boot 3.3+ : extraire d'abord le fat jar, puis entraîner l'archive CDS depuis la structure extraite
java -Djarmode=tools -jar app.jar extract --destination app
```

**Pourquoi c'est important :** pour le serverless ou les jobs de courte durée, « CDS d'abord, image native seulement si ce
n'est pas assez » est une réponse pragmatique qui évite les difficultés du monde fermé de l'image native.

### 14. Outils de build : Maven et Gradle {#topic-build-tools}

**Pensez-y ainsi :** un outil de build est un chef de projet : il télécharge les bibliothèques déclarées, compile, teste et package dans le bon ordre, de la même manière sur toutes les machines.

```bash
mvn clean verify     # compile + test + package, depuis zéro
```

#### Q96. 🟢 Maven ou Gradle : quelles différences, et à quoi ressemble la même dépendance ? {#maven-vs-gradle}
**Réponse :** Maven est déclaratif (XML, cycle de vie fixe, conventions fortes) ; Gradle est programmable (DSL Kotlin ou Groovy), incrémental et doté d'un cache de build, donc plus rapide sur les gros projets mais plus libre. Maven suit un cycle de vie fixe (`validate → compile → test → package → verify → install → deploy`), et `mvn verify` exécute tout jusqu'à `verify`. Gradle exécute un graphe de tâches (`./gradlew build`), ne relance que ce qui a changé, et distingue `api` (dépendance exposée aux consommateurs) de `implementation` (dépendance cachée).

**Exemple :**

```xml
<!-- pom.xml -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <scope>test</scope>
</dependency>
```

```kotlin
// build.gradle.kts
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    testImplementation("org.junit.jupiter:junit-jupiter")
}
```

**Comparator en pratique :** pour trier sur plusieurs critères, on chaîne les comparateurs ; un piège classique est la
soustraction.

```java
record Trade(String desk, BigDecimal notional, Instant time) {}

trades.sort(Comparator.comparing(Trade::desk)
        .thenComparing(Trade::notional, Comparator.reverseOrder())
        .thenComparing(Trade::time));
// Comparable : l'ordre naturel, écrit dans la classe (compareTo) ; Comparator : des ordres externes, autant qu'on veut

// Piège : (a, b) -> a.qty - b.qty déborde avec de grands entiers ou des négatifs → Integer.compare(a.qty, b.qty)

// PECS : Producer Extends, Consumer Super
static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (T t : src) dest.add(t);       // src produit des T (extends), dest consomme des T (super)
}
List<Number> numbers = new ArrayList<>();
copy(numbers, List.of(1, 2, 3));       // T = Integer, et une List<Number> accepte des Integer
// List<? extends Number> : on peut y lire des Number, mais pas y ajouter (sauf null)
```

#### Q97. 🟢 À quoi sert Maven, et que vous apporte-t-il par rapport à un build manuel ? {#maven-what-is-it-for}
**Réponse :** Maven est un **outil de build et de gestion des dépendances** piloté par un `pom.xml` déclaratif. Il apporte : (1) la **résolution des dépendances** : on déclare `groupId:artifactId:version` et Maven télécharge l'artefact et ses dépendances transitives depuis un dépôt (Central, ou votre Nexus/Artifactory) vers `~/.m2` ; (2) une **structure standard** (`src/main/java`, `src/test/java`, `target/`) et un **cycle de vie standard**, si bien que n'importe quel développeur ou la CI lance `mvn verify` sur n'importe quel projet ; (3) des **plugins** pour compiler, tester, packager, etc. (Surefire, Failsafe, plugin Spring Boot, JaCoCo) ; (4) **héritage et BOM** (`<parent>`, `<dependencyManagement>`) pour aligner les versions entre modules ; (5) des **releases reproductibles** et la publication d'artefacts. Il suit la *convention plutôt que la configuration*. Face à Gradle : XML plus rigide et verbeux, mais très prévisible. Commandes utiles au quotidien : `mvn dependency:tree` pour déboguer les conflits de versions, et le Maven Wrapper (`./mvnw`) pour figer la version de Maven.

**Exemple :**

```xml
<project>
  <parent><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-parent</artifactId><version>3.4.0</version></parent>
  <groupId>com.acme</groupId><artifactId>orders</artifactId><version>1.0.0-SNAPSHOT</version>
  <dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>   <!-- version issue du BOM parent -->
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
  </dependencies>
</project>
```

#### Q98. 🟢 Expliquez le cycle de vie Maven : phases, goals, et ce que lance réellement `mvn clean install`. {#maven-lifecycle-phases-goals}
**Réponse :** Maven a trois cycles de vie intégrés : **`clean`** (`clean` : supprime `target/`), **`default`** (build et déploiement) et **`site`** (documentation). Les phases du cycle `default` s'exécutent **dans l'ordre**, et lancer une phase lance toutes les précédentes : `validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy` (avec d'autres entre elles, comme `process-resources`, `test-compile`, `integration-test`). Une **phase** est une étape ; un **goal** est une tâche fournie par un plugin (`compiler:compile`, `surefire:test`) **liée** à une phase (par défaut selon le type de packaging, ou dans vos `<executions>`). Donc `mvn clean install` = d'abord le cycle `clean`, puis tout jusqu'à `install` (compilation, tests unitaires, jar, tests d'intégration, copie dans `~/.m2` local). `package` construit l'artefact, `verify` lance les contrôles (tests d'intégration Failsafe, quality gates), `install` publie en local, `deploy` envoie vers le dépôt distant. Les tests unitaires tournent dans Surefire à `test`, les tests d'intégration dans Failsafe à `integration-test`/`verify`.

**Exemple :**

```xml
<!-- lier un goal à une phase : lancer les tests d'intégration à `verify` -->
<plugin>
  <artifactId>maven-failsafe-plugin</artifactId>
  <executions><execution><goals><goal>integration-test</goal><goal>verify</goal></goals></execution></executions>
</plugin>
```
```bash
mvn clean package -DskipTests   # saute les tests unitaires, construit quand même le jar
mvn verify                      # compile + tests unitaires + intégration, sans install
mvn surefire:test               # lance un goal directement, hors cycle de vie
```

#### Q99. 🟢 Que sont les scopes de dépendance Maven, et comment se comportent-ils en transitivité ? {#maven-dependency-scopes}
**Réponse :** Le scope contrôle **sur quels classpaths** une dépendance est présente et si elle est transmise aux consommateurs. **`compile`** (défaut) : partout, et transitive. **`provided`** : nécessaire pour compiler et tester mais fournie à l'exécution par le conteneur (API Servlet, Lombok) ; non packagée, non transitive. **`runtime`** : inutile pour compiler, seulement à l'exécution (un driver JDBC) ; transitive. **`test`** : seulement pour compiler et exécuter les tests (JUnit, Mockito, Testcontainers) ; jamais transitive. **`system`** : un jar local par chemin, déprécié, à éviter. **`import`** : uniquement dans `<dependencyManagement>` avec `<type>pom</type>`, pour importer la table de versions d'un BOM (`spring-boot-dependencies`). Notions liées : `<optional>true</optional>` signifie « j'en ai besoin mais mes consommateurs ne l'héritent pas », et `<exclusions>` retire une dépendance transitive indésirable. Bug typique : une bibliothèque de scope `test` utilisée dans `src/main` (erreur de compilation), ou une dépendance `provided` absente à l'exécution dans un jar simple (`NoClassDefFoundError`).

**Exemple :**

```xml
<dependencyManagement><dependencies>
  <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-dependencies</artifactId>
    <version>3.4.0</version><type>pom</type><scope>import</scope></dependency>   <!-- import d'un BOM -->
</dependencies></dependencyManagement>

<dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope></dependency>
<dependency><groupId>jakarta.servlet</groupId><artifactId>jakarta.servlet-api</artifactId><scope>provided</scope></dependency>
<dependency><groupId>org.mockito</groupId><artifactId>mockito-core</artifactId><scope>test</scope></dependency>
```

## 🎯 Scénarios réels

### S1. Un service de production lève `OutOfMemoryError: Java heap space` après un pic de trafic {#production-service-throws-outofmemoryerror-java}
- **Symptômes :** Le service était sain pendant des semaines, puis lors d'un pic de trafic lié à une campagne marketing
  il se met à lever `OutOfMemoryError: Java heap space` et est OOMKilled ou redémarré par
  l'orchestrateur.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Récupérer un heap dump à la prochaine occurrence (`-XX:+HeapDumpOnOutOfMemoryError` devrait
  déjà être positionné en prod) et le charger dans un analyseur mémoire pour trouver le dominator tree — ce qui
  retient le plus de mémoire. Recouper avec le monitoring : cette taille de heap était-elle toujours limite et
  le pic l'a-t-il simplement exposée (augmenter le heap ou ajouter des replicas), ou la mémoire retenue a-t-elle crû
  sans borne avec le volume de requêtes (une vraie fuite, probablement un cache ou une collection non bornée liée
  au nombre de requêtes) ?
- **Exemple :**

  ```java
  // A classic accidental leak: caching per-request data in a static map that's
  // sized fine at low traffic but scales unboundedly with the traffic spike.
  static final Map<String, Response> responseCache = new HashMap<>(); // never evicted

  Response handle(Request req) {
      return responseCache.computeIfAbsent(req.key(), k -> compute(req));
  }
  ```

- **Résolution :** Si le heap est réellement sous-dimensionné, augmenter `-Xmx` et/ou ajouter de la capacité horizontale. Si
  c'est une fuite, corriger la référence qui retient (ajouter de l'éviction/une borne à la
  collection/au cache fautif, par ex. le remplacer par un cache Caffeine borné) et redéployer ; vérifier que le heap
  atteint maintenant un plateau sous charge soutenue au lieu de grimper.
- **Prévention :** Faire des tests de charge avec un trafic représentatif de la production avant les événements très visibles,
  alerter sur la tendance d'usage du heap (pas seulement sur un seuil — une montée régulière est la signature de la fuite), et
  utiliser par défaut pour les nouveaux caches une implémentation bornée (Caffeine avec une taille max) plutôt qu'une simple
  `HashMap`.

</details>

### S2. L'application se fige plusieurs secondes d'affilée, apparemment au hasard {#app-freezes-several-seconds-time}
- **Symptômes :** Pas d'erreurs, pas de crashs, mais les graphes de latence montrent des pics périodiques où chaque
  requête se bloque pendant 2 à 5 secondes simultanément, puis récupère.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Ce schéma — tout se met en pause en même temps — est la signature d'une pause GC
  stop-the-world, pas de la logique applicative. Activer/consulter les logs GC (`-Xlog:gc*`) et corréler les
  horodatages des pauses avec les pics de latence ; s'ils coïncident, c'est confirmé.
- **Exemple :**

  ```text
  [12.481s][info][gc] GC(42) Pause Full (Allocation Failure) 1998M->1950M(2048M) 2412.331ms
  ```

  Une ligne `Pause Full` de plus de 2 secondes coïncidant exactement avec un pic de latence de requête au même
  horodatage est la preuve qui confirme — pas une coïncidence à balayer.

- **Résolution :** Selon ce que montre le log GC : si les pauses sont corrélées à des full GCs, la
  young generation est peut-être sous-dimensionnée (trop d'objets promus trop tôt) — ajuster le
  dimensionnement des générations avant de changer de collector. Si les pauses sont fréquentes mais que l'objectif de temps de pause
  lui-même est trop lâche, resserrer `-XX:MaxGCPauseMillis`. Si le service a un budget de latence réellement strict
  que le collector actuel ne peut atteindre même ajusté, c'est le cas pour passer à ZGC/Shenandoah ([Q85](#choosing-g1-zgc-shenandoah-latency)).
- **Prévention :** Envoyer les métriques de pauses GC sur le même dashboard que la latence des requêtes pour que cette
  corrélation soit une vérification de cinq secondes la prochaine fois, et non une nouvelle investigation ; définir un SLO de temps de
  pause GC à côté du SLO de latence des requêtes.

</details>

### S3. `ConcurrentModificationException` apparaît par intermittence dans les logs de production {#concurrentmodificationexception-appears-intermittently-production-logs}
- **Symptômes :** Un job en arrière-plan ou un handler de requête lève occasionnellement
  `ConcurrentModificationException`, mais ce n'est pas reproductible en local et cela n'arrive pas à
  chaque exécution.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Trouver chaque endroit où la collection de la stack trace est itérée et chaque endroit où
  elle est modifiée structurellement ; intermittent signifie que cela n'échoue que lorsqu'une modification tombe
  par hasard pendant une itération active ailleurs — souvent un champ partagé itéré dans un thread pendant qu'un
  autre thread (une tâche planifiée, un event listener) y ajoute/retire concurremment.
- **Exemple :**

  ```java
  class SubscriptionRegistry {
      private final List<Listener> listeners = new ArrayList<>();

      void notifyAll(Event e) {
          for (Listener l : listeners) l.onEvent(e); // thread A iterating
      }

      void unregister(Listener l) {
          listeners.remove(l); // thread B mutating concurrently — CME if they overlap
      }
  }
  ```

- **Résolution :** Si c'est une logique réellement mono-thread avec un mauvais schéma de remove-pendant-l'itération,
  passer à `Iterator.remove()` ou `removeIf` ([Q47](#causes-concurrentmodificationexception-correct-fix)). Si c'est un accès inter-threads à un état mutable partagé,
  c'est le vrai bug — soit rendre l'accès mono-thread (en passant par un seul
  executor), soit passer à une collection concurrente adaptée au schéma d'accès
  (`ConcurrentHashMap`, `CopyOnWriteArrayList` pour lecture majoritaire/écriture rare, ce qui convient bien à une liste de
  listeners puisque l'enregistrement est rare et la notification fréquente).
- **Prévention :** Traiter toute collection mutable accessible depuis plus d'un thread comme un
  point d'attention en code review ; documenter la propriété (quel thread/composant a le droit de la muter) directement
  dans la déclaration du champ.

</details>

### S4. Une recherche basée sur `HashMap` qui était rapide est devenue de plus en plus lente au fil des mois {#hashmap-backed-lookup-used-fast}
- **Symptômes :** Un cache ou un index indexé par un type d'objet personnalisé était rapide au lancement ; les temps de réponse
  de cette recherche ont dérivé à mesure que le jeu de données grossissait, de façon disproportionnée par rapport à la croissance du nombre
  d'entrées.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier l'implémentation de `hashCode()` du type de clé ([Q45](#happens-inside-hashmap-put-get)). Un bug courant :
  `hashCode()` n'a jamais été redéfini (retombe sur le hash d'identité de `Object`, qui convient pour la
  distribution mais casse l'égalité logique entre instances construites séparément) *ou* a été
  redéfini incorrectement — par ex. basé sur un champ constant ou de faible cardinalité pour la plupart des
  entrées, ce qui regroupe la plupart des clés dans une poignée de buckets.
- **Exemple :**

  ```java
  class OrderKey {
      final String region; // only 4 possible values across millions of orders
      final String orderId;

      @Override public int hashCode() { return region.hashCode(); } // ignores orderId — bad!
      @Override public boolean equals(Object o) {
          return o instanceof OrderKey k && region.equals(k.region) && orderId.equals(k.orderId);
      }
  }
  // Every key in the same region collapses into the same bucket — O(n) lookups.
  ```

- **Résolution :** Corriger `hashCode()` pour qu'il incorpore tous les champs utilisés dans `equals()` avec une bonne
  distribution (`Objects.hash(region, orderId)` est le défaut sûr), et s'assurer que `equals()`
  et `hashCode()` restent cohérents (des objets égaux doivent avoir des hashes égaux). Vérifier en contrôlant la
  distribution des buckets avant/après, ou simplement en re-mesurant la latence de recherche au même volume
  de données.
- **Prévention :** Générer `equals()`/`hashCode()` avec l'IDE ou `record`/Lombok plutôt que de les
  écrire à la main, et ajouter un test qui vérifie une distribution de hash raisonnable pour tout type de clé
  personnalisé utilisé dans une map sur un hot path.

</details>

### S5. L'usage du heap grimpe régulièrement et ne redescend jamais, même sous faible charge {#heap-usage-climbs-steadily-never}
- **Symptômes :** L'usage du heap après chaque cycle GC tend à monter sur plusieurs jours, sans lien avec le trafic
  actuel — un classique motif en dents de scie qui ne se réinitialise jamais sur le graphe mémoire.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est une fuite, pas un problème de dimensionnement (le scénario de pic de S1 récupère entre les GCs ;
  celui-ci non). Heap dump plus analyse du dominator tree pour trouver ce qui grossit ; le coupable le plus courant
  est une `Map`/`List` `static` utilisée comme cache ad hoc avec des entrées ajoutées à chaque requête et
  jamais retirées — vérifier d'abord tout ce qui est `static`.
- **Exemple :**

  ```java
  static final Map<String, Session> activeSessions = new HashMap<>();

  void onLogin(String userId, Session session) {
      activeSessions.put(userId, session); // added on login...
      // ...but the logout handler was never wired up to remove it, so every
      // session that ever logged in stays reachable via this static map.
  }
  ```

- **Voir aussi :** [Design Patterns S2](design-patterns.md#heap-usage-climbs-steadily-days), même symptôme avec une autre cause (une liste d'Observers jamais désabonnés).
- **Résolution :** Ajouter une borne/de l'éviction à la collection fautive (plafond de taille, TTL, ou passage à
  une vraie bibliothèque de cache), ou corriger la logique sous-jacente si les entrées auraient dû être retirées sur
  un événement de cycle de vie qui ne se déclenche pas (par ex. un listener jamais désenregistré — voir [Q86](#java-has-garbage-collection-memory)).
- **Prévention :** Interdire par défaut en code review les collections mutables `static` non bornées ; exiger que
  tout cache en mémoire intentionnel énonce explicitement sa borne et sa politique d'éviction.

</details>

### S6. Le CPU reste collé près de 100 % sans augmentation proportionnelle du volume de requêtes {#cpu-sits-pegged-near-100}
- **Symptômes :** L'utilisation CPU monte et reste haute alors que le débit de requêtes reste plat ou
  baisse ; le service répond toujours techniquement, mais lentement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Prendre un thread dump (ou plusieurs, à quelques secondes d'intervalle) et chercher des threads
  `RUNNABLE` dans la même méthode chaude d'un échantillon à l'autre — c'est une attente active ou une boucle de retry serrée, pas
  de l'attente I/O (qui apparaîtrait `WAITING`/`TIMED_WAITING`). Une cause courante : une boucle de retry sans
  backoff qui tourne contre une dépendance en échec, ou une boucle de polling avec un intervalle trop court.
- **Exemple :**

  ```java
  while (true) {
      try {
          return call(dependency);
      } catch (Exception e) {
          // no backoff, no attempt cap — a failing dependency turns this into
          // a tight CPU-burning loop, retried thousands of times per second
      }
  }
  ```

- **Résolution :** Ajouter un backoff exponentiel (avec jitter) à la boucle de retry/polling, et plafonner les
  tentatives de retry ; s'il s'agit d'une vraie boucle chaude algorithmique, la profiler (async-profiler / JFR) pour trouver
  l'inefficacité réelle plutôt que de deviner.
- **Prévention :** Ne jamais livrer une boucle de retry sans backoff ni limite de tentatives maximale ; ajouter une
  étape de runbook de thread dump sur CPU élevé pour que ce diagnostic soit routinier, et non un exercice d'urgence.

</details>

### S7. Sous charge, les requêtes commencent à expirer alors que les dépendances aval sont saines {#under-load-requests-start-timing}
- **Symptômes :** La latence et le taux d'erreurs grimpent fortement au-delà d'un certain seuil de requêtes concurrentes,
  alors que la base de données/les services aval affichent des temps de réponse normaux sur leurs propres
  dashboards.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Thread dump pendant le ralentissement ; chercher de nombreux threads `WAITING` sur la file de l'executor
  plutôt qu'en exécution active — c'est de l'épuisement de thread pool, des requêtes qui font la queue derrière un
  pool de taille fixe plutôt qu'un aval lent. Comparer la taille configurée du pool à la
  demande concurrente réelle, et vérifier si un handler fait du travail bloquant sur un pool dimensionné
  pour autre chose (le piège du common pool de la [Q78](#parallel-streams-when-worth-it), ou le pool de traitement des requêtes d'un serveur web utilisé
  pour un appel bloquant lent).
- **Exemple :**

  ```java
  @Async // uses a small default executor sized for lightweight tasks
  CompletableFuture<Report> generateReport() {
      return CompletableFuture.completedFuture(slowJdbcQuery()); // blocks that small pool's thread
  }
  ```

- **Résolution :** Dimensionner le pool selon le besoin réel de concurrence (avec une file et une politique de
  rejet, pas non bornée), ou déplacer le travail bloquant hors du pool de traitement des requêtes vers un pool dédié
  dimensionné pour cela, ou passer aux virtual threads là où la « taille du pool » cesse d'être la contrainte pour
  le travail I/O-bound ([Q80](#problem-virtual-threads-project-loom)).
- **Prévention :** Exposer la profondeur de la file de l'executor et le nombre de threads actifs comme métriques, pas seulement la
  latence des requêtes — une profondeur de file qui grimpe alors que la latence aval est plate est le signal spécifique
  de ce mode de défaillance, et il est invisible sans cette métrique.

</details>

### S8. Deux services (ou deux chemins de code) se bloquent occasionnellement en deadlock et cessent de progresser {#two-services-two-code-paths}
- **Symptômes :** Un sous-ensemble de requêtes se bloque simplement pour toujours — pas d'erreur, aucun timeout ne se déclenche, pas de
  crash — jusqu'au redémarrage du processus.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Prendre un thread dump ; la JVM détecte et rapporte explicitement les deadlocks dans la sortie de
  `jstack` (« Found one Java-level deadlock »), en nommant les deux threads et les locks que chacun
  détient en attendant l'autre.
- **Exemple :**

  ```java
  // Thread A:                          // Thread B:
  synchronized (accountA) {             synchronized (accountB) {
      synchronized (accountB) { ... }       synchronized (accountA) { ... } // opposite order -> deadlock
  }                                      }
  ```

- **Résolution :** L'atténuation immédiate est de redémarrer l'instance bloquée (avec de l'alerting pour que ce ne soit
  pas silencieux). La vraie correction est d'établir un ordre d'acquisition des locks cohérent partout
  (toujours acquérir le lock A avant le lock B, jamais l'inverse dans aucun chemin de code — par ex. toujours verrouiller
  les comptes dans un ordre fixe comme par id de compte), ou de remplacer plusieurs locks par un seul lock plus grossier,
  ou d'utiliser `tryLock()` avec un timeout pour qu'un deadlock devienne un timeout récupérable au lieu de
  blocage permanent.
- **Prévention :** Garder l'ordre des locks documenté et imposé par convention (ou par une règle d'analyse
  statique) ; préférer des utilitaires de concurrence de plus haut niveau (classes `java.util.concurrent`,
  `synchronized` sur un unique objet bien défini) aux schémas multi-locks faits main.

</details>

### S9. Une comparaison de deux montants est correcte en test mais silencieusement fausse en production {#comparison-two-amounts-correct-testing}
- **Symptômes :** Une comparaison entre deux valeurs `Integer` se comporte correctement en test (petites
  valeurs) mais se comporte mal par intermittence en production avec des nombres réels (plus grands) — une logique qui
  devrait être équivalente à une comparaison numérique prend silencieusement la mauvaise branche.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Faire un grep du chemin de code pour `==` entre types boxés (`Integer`, `Long`) ; c'est le
  piège du cache d'autoboxing de la [Q4](#autoboxing-trap-integer) — les valeurs dans `[-128, 127]` sont par hasard `==`-égales par
  spécification, celles hors de cette plage ne le sont pas, et des données de test qui restent commodément dans cette
  plage (petits prix unitaires, petites quantités) expliquent exactement pourquoi cela a passé la review et les tests.
- **Exemple :**

  ```java
  class Invoice {
      Integer amountDue; // boxed — comes from a DB row mapper as an Integer
  }

  boolean isFullyPaid(Invoice invoice, Integer amountPaid) {
      return invoice.amountDue == amountPaid; // "works" in tests with small amounts like 50
                                               // silently wrong once a real invoice hits 200+
  }
  ```

- **Résolution :** Remplacer `==` par `.equals()` pour les comparaisons de types boxés, ou unboxer en primitif
  `int`/`long` et comparer directement ceux-ci ; ajouter un test de non-régression utilisant spécifiquement une valeur hors de la plage
  du cache (par ex. un montant de facture de 500, pas 50).
- **Prévention :** Activer une règle d'analyse statique (Error Prone, SonarQube) qui signale `==` entre
  types boxés — cette classe de bug est assez courante pour valoir la peine d'être interdite mécaniquement plutôt que
  de compter sur la review.

</details>

### S10. Une fonctionnalité fraîchement déployée plante avec `StackOverflowError` pour un sous-ensemble d'utilisateurs {#newly-deployed-feature-crashes-stackoverflowerror}
- **Symptômes :** Des erreurs n'apparaissent que pour certaines entrées (par ex. fils de commentaires profondément imbriqués, grands
  arbres de catégories) juste après la livraison d'une fonctionnalité qui traite un arbre ou un graphe récursivement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** La stack trace elle-même est l'outil de diagnostic — elle montre les mêmes quelques frames
  répétées des centaines de fois, identifiant exactement quel appel récursif est non borné ; corréler
  les entrées en échec avec un imbriquement anormalement profond.
- **Exemple :**

  ```java
  int countDescendants(Comment comment) {
      int total = comment.replies().size();
      for (Comment reply : comment.replies()) {
          total += countDescendants(reply); // no depth guard — a 50,000-deep reply
      }                                     // chain from one abusive thread overflows the stack
      return total;
  }
  ```

- **Résolution :** Ajouter une limite de profondeur explicite avec une erreur claire avant que la propre limite de stack de la JVM
  ne soit atteinte (un `400 Bad Request` contrôlé vaut mieux qu'un crash incontrôlé), ou convertir la
  récursion en approche itérative avec une structure de données explicite pile/file si une profondeur
  arbitraire doit être supportée.
- **Prévention :** Tout algorithme récursif sur des données influencées par l'utilisateur (arbres de commentaires, hiérarchies
  de catégories, parsing JSON) a besoin d'une borne de profondeur explicite et testée dès la conception
  initiale, pas comme une réflexion après coup une fois que ça plante.

</details>

### S11. Après la migration d'un service vers les virtual threads, le débit de type thread-pool se dégrade en réalité sous charge {#after-migrating-service-virtual-threads}
- **Symptômes :** Après la migration vers les virtual threads, le service dont on attendait une meilleure scalabilité
  montre au contraire de la contention sur les carrier threads — le débit plafonne bien en dessous des attentes, et
  les thread dumps montrent de nombreux virtual threads bloqués plutôt qu'en progression.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Chercher des blocs ou méthodes `synchronized` sur le hot path ([Q80](#problem-virtual-threads-project-loom)). Tant que le pinning
  n'avait pas été substantiellement amélioré dans les JDK récents, un virtual thread bloquant *à l'intérieur* d'un bloc `synchronized`
  ne peut pas être démonté de son platform thread carrier — il épingle le carrier, donc un appel
  I/O bloquant dans `synchronized` bloque ce carrier thread exactement comme l'ancien modèle, ce qui annule
  l'intérêt. Les événements de pinning de virtual threads de JFR (`jdk.VirtualThreadPinned`) le confirmeront.
- **Exemple :**

  ```java
  synchronized void processOrder(Order order) {
      paymentClient.charge(order); // blocking network call while holding the monitor
      // this virtual thread pins its carrier platform thread for the whole
      // duration of the network call — no unmounting happens inside synchronized
  }
  ```

- **Résolution :** Remplacer `synchronized` par `java.util.concurrent.locks.ReentrantLock` autour de
  toute section qui fait aussi de l'I/O bloquant — `ReentrantLock` n'épingle pas le carrier thread de la
  même façon. Ne garder `synchronized` que pour des sections critiques courtes et non bloquantes.

  ```java
  private final ReentrantLock lock = new ReentrantLock();

  void processOrder(Order order) {
      lock.lock();
      try {
          paymentClient.charge(order); // no pinning — the carrier is free while this blocks
      } finally {
          lock.unlock();
      }
  }
  ```

- **Prévention :** Lors de l'adoption des virtual threads, auditer l'usage de `synchronized` sur tout chemin qui
  effectue aussi de l'I/O dans le cadre de la migration, et non après l'apparition d'une régression.

</details>

### S12. L'usage du metaspace grossit à chaque redéploiement de l'application sur un app server de longue durée {#metaspace-usage-grows-every-time}
- **Symptômes :** `OutOfMemoryError: Metaspace` après plusieurs redéploiements sur la même instance JVM
  (une configuration d'app server à hot-redeploy), alors que le code applicatif lui-même n'a pas
  visiblement grossi.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est une fuite de classloader — chaque redéploiement devrait laisser le classloader de l'ancienne application
  (et chaque classe qu'il a chargée) devenir du garbage une fois la nouvelle version en ligne, mais
  quelque chose détient encore une référence vers l'ancien classloader, donc aucune de ses classes n'est jamais
  déchargée et le metaspace accumule une copie complète des métadonnées de classes par redéploiement. Suspects
  habituels : un driver JDBC enregistré via `DriverManager` et jamais désenregistré, un `ThreadLocal`
  contenant une instance d'une classe applicative sur un thread de pool de longue durée ([Q75](#threadlocal-poor-fit-modern-concurrent)), ou une
  référence statique dans une bibliothèque qui survit au redéploiement.
- **Exemple :**

  ```java
  // In a servlet context listener, on application shutdown:
  Enumeration<Driver> drivers = DriverManager.getDrivers();
  while (drivers.hasMoreElements()) {
      Driver d = drivers.nextElement();
      if (d.getClass().getClassLoader() == this.getClass().getClassLoader()) {
          DriverManager.deregisterDriver(d); // without this, the driver keeps the
      }                                      // old webapp classloader reachable forever
  }
  ```

- **Résolution :** Désenregistrer explicitement les drivers JDBC et vider les `ThreadLocal`s dans un shutdown hook,
  ou — la correction pragmatique que la plupart des équipes adoptent réellement — arrêter les hot redeploys et redémarrer le
  processus JVM à chaque déploiement, ce qui est de toute façon la pratique standard dans les déploiements
  à base de conteneurs.
- **Prévention :** Dans un monde conteneurisé, éviter entièrement le pattern de hot-redeploy — un processus
  par version déployée, remplacé en bloc, évite toute cette classe de fuites.

</details>

### S13. Sous charge, un service « singleton » est parfois construit plus d'une fois, causant des effets de bord en double {#under-load-singleton-service-occasionally}
- **Symptômes :** Un composant censé être une instance partagée unique (par ex. l'initialisation d'un registre de métriques,
  l'ouverture d'un connection pool) logue parfois son message « initializing » deux fois sous charge
  de démarrage concurrent, et des symptômes de ressources en double s'ensuivent en aval (métriques enregistrées deux fois,
  connection pool doublé).

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier l'implémentation du singleton pour le pattern double-checked-locking
  *sans* champ `volatile`, ou un `getInstance()` lazy sans aucune synchronisation — lors du premier accès
  concurrent, deux threads peuvent tous deux voir le champ à `null`, tous deux procéder à la
  construction d'une instance, et la seconde écriture écrase silencieusement la première (ou, sans
  `volatile`, un thread peut observer un objet partiellement construit à cause du réordonnancement d'instructions).
- **Exemple :**

  ```java
  class MetricsRegistry {
      private static MetricsRegistry instance; // missing volatile

      static MetricsRegistry getInstance() {
          if (instance == null) {
              synchronized (MetricsRegistry.class) {
                  if (instance == null) {
                      instance = new MetricsRegistry(); // reordering can publish a
                  }                                      // partially-constructed reference
              }
          }
          return instance;
      }
  }
  ```

- **Résolution :** Passer au pattern static-holder-class de Bill Pugh ([Q74](#name-thread-safe-singleton-implementation)), dont la JVM
  garantit qu'il est thread-safe sans aucune synchronisation nécessaire, ou ajouter `volatile` si le double-checked
  locking doit être conservé pour une raison quelconque.
- **Prévention :** Adopter par défaut le pattern static-holder (ou un singleton `enum`) pour tout
  singleton fait main plutôt que le double-checked locking — c'est strictement plus simple et supprime
  toute cette classe de défaillances.

</details>

### S14. Les temps de pause GC se dégradent nettement juste après une mise à niveau du JDK/du collector {#gc-pause-times-get-noticeably}
- **Symptômes :** Après la mise à niveau de la version du JDK (ou le changement de collector par défaut), la latence p99
  régresse alors que le débit et le CPU semblent similaires à avant.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Comparer les logs GC avant et après ; une cause courante est que les flags de dimensionnement du heap
  (`-Xmx`, `-Xms`, ratios de générations) réglés pour le comportement de l'ancien collector ne se transposent pas
  proprement aux défauts du nouveau — par ex. la taille de région de G1 et l'objectif de temps de pause interagissent
  différemment avec une taille de heap donnée que le collector qu'il a remplacé.
- **Exemple :**

  ```text
  # Old flags, tuned for an older collector's defaults, carried over verbatim:
  -Xmx4g -XX:NewRatio=2 -XX:MaxGCPauseMillis=500
  # New collector's own recommended starting point, re-tuned instead of copied:
  -Xmx4g -XX:MaxGCPauseMillis=100
  ```

- **Résolution :** Re-régler à partir du point de départ recommandé par le collector lui-même plutôt que de
  reporter les anciens flags tels quels ; définir un objectif `-XX:MaxGCPauseMillis` explicite correspondant au
  SLO réel et laisser G1 (ou le nouveau collector) adapter le dimensionnement des régions pour l'atteindre, puis mesurer de nouveau
  sous charge représentative.
- **Prévention :** Traiter un changement de collector ou de version majeure du JDK comme un
  déploiement sensible à la performance exigeant un test de charge et une comparaison de logs GC avant d'atteindre la production, et non un
  simple bump de dépendance de routine.

</details>

### S15. Les `NullPointerException`s explosent juste après la mise à niveau d'une dépendance de bibliothèque {#nullpointerexception-spike-sharply-right-after}
- **Symptômes :** Un service auparavant stable commence à lever des `NullPointerException` à plusieurs
  endroits d'appel sans rapport immédiatement après le bump de version d'une dépendance, sans aucun changement de code
  applicatif.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier le changelog de la dépendance pour une méthode qui retournait auparavant une sentinelle
  (une collection vide, une chaîne vide) et retourne maintenant `null` dans certains cas, ou — de plus en plus
  courant — une méthode qui a changé son type de retour en `Optional<T>`, et des appelants qui faisaient un
  accès direct à un champ/une méthode sur l'ancien type de retour appellent maintenant directement à travers l'enveloppe
  `Optional` ou la déballent incorrectement (`.get()` sans vérifier `.isPresent()`).
- **Exemple :**

  ```java
  // Old library version: findById returned User, or null if not found.
  User user = repository.findById(id);
  user.getEmail(); // worked fine — call sites already null-checked `user` where needed

  // New library version: findById now returns Optional<User> instead.
  Optional<User> maybeUser = repository.findById(id);
  maybeUser.get().getEmail(); // .get() without .isPresent() throws NoSuchElementException,
                              // or a lazy caller casts/ignores the change and gets an NPE
                              // from treating the Optional itself as the User
  ```

- **Résolution :** Corriger chaque site d'appel pour gérer correctement le nouveau contrat — un `Optional` doit être
  consommé avec `.map()`/`.orElse()`/`.ifPresent()`, et non avec un `.get()` appelé à l'aveugle ; figer la
  version de la dépendance en attendant la correction si le problème se propage plus vite qu'on ne peut le patcher.
- **Prévention :** Figer les versions des dépendances et relire les changelogs (en particulier les changements de type de retour/nullabilité)
  avant de les bumper, plutôt que de faire des mises à niveau automatiques ; activer un analyseur statique de vérification de nullabilité
  là où les conventions du codebase le permettent.

</details>

### S16. Le débit plafonne sous forte concurrence alors que le CPU a de la marge {#throughput-flattens-under-high-concurrency}
- **Symptômes :** Ajouter plus de charge concurrente n'augmente pas le débit au-delà d'un certain point, et
  l'utilisation CPU reste bien en dessous de 100 % — le système n'est pas limité par le calcul, mais il ne
  passe pas non plus à l'échelle.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Thread dump sous charge ; chercher de nombreux threads `BLOCKED` (pas `WAITING` sur de l'I/O,
  spécifiquement `BLOCKED` à l'entrée d'un monitor) tous en file sur la même méthode `synchronized` — c'est de la
  contention de lock sur une section critique trop grossière, sérialisant du travail qui n'avait pas besoin
  de l'être.
- **Exemple :**

  ```java
  class RequestCounter {
      private long total = 0;
      private final Map<String, Object> unrelatedCache = new HashMap<>();

      synchronized void recordRequest(String endpoint) { // the whole method is one lock
          total++;
          unrelatedCache.computeIfAbsent(endpoint, k -> loadMetadata(k)); // slow, unrelated work
      }                                                                   // serialized behind
  }                                                                       // the same monitor
  ```

- **Résolution :** Réduire la section critique au seul état mutable réellement partagé (ne pas
  synchroniser toute la méthode si seule la mise à jour d'un compteur doit être protégée), passer à une
  structure à grain plus fin ou lock-free — ici, un `AtomicLong` pour `total` et une
  `ConcurrentHashMap` pour le cache supprime entièrement le lock partagé :

  ```java
  class RequestCounter {
      private final AtomicLong total = new AtomicLong();
      private final Map<String, Object> unrelatedCache = new ConcurrentHashMap<>();

      void recordRequest(String endpoint) {
          total.incrementAndGet();
          unrelatedCache.computeIfAbsent(endpoint, k -> loadMetadata(k));
      }
  }
  ```

  Si la ressource disputée est réellement une dépendance séquentielle unique partagée, c'est un vrai
  goulot d'étranglement architectural à repenser (par ex. en partitionnant la charge pour que différentes
  requêtes ne se disputent pas du tout le même lock).

- **Prévention :** Garder les blocs `synchronized` aussi petits que possible par défaut, et tester en charge le nouveau
  code à état partagé sous une concurrence réaliste avant sa livraison — ce mode de défaillance n'apparaît souvent pas
  avant que le trafic n'atteigne l'échelle de production.

</details>

### S17. La latence grimpe à plusieurs minutes pendant un ralentissement aval, puis le service meurt avec `OutOfMemoryError` {#latency-climbs-minutes-during-downstream}
- **Symptômes :** Un service de notification de paiement répond normalement en 40 ms. Quand une API partenaire
  se met à répondre en 3 s au lieu de 100 ms, le p99 de *notre* endpoint dépasse 60 s en quelques
  minutes — bien après que le partenaire a récupéré — et finalement les pods sont OOMKilled. Le CPU est bas
  tout du long, et le nombre de threads ne grossit jamais.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** CPU bas plus nombre de threads plat signifie que le travail *attend*, sans s'exécuter. Un thread
  dump (`jcmd <pid> Thread.print`, pris deux fois à ~10 s d'intervalle) montre les 8 threads du pool bloqués dans le
  même appel HTTP partenaire. L'indice est la file : exposer
  `ThreadPoolExecutor.getQueue().size()` (ou `ExecutorServiceMetrics` de Micrometer, c'est-à-dire
  `executor.queued`) montre des centaines de milliers et en croissance, et un histogramme du heap
  (`jmap -histo:live <pid>`) est dominé par des instances de `FutureTask` / lambda. La cause est
  `Executors.newFixedThreadPool(8)` : sa file est une `LinkedBlockingQueue` *non bornée*, donc il ne
  dit jamais « non » — chaque tâche soumise attend son tour derrière tout ce qui la précède, ce qui transforme un
  ralentissement transitoire en minutes de latence puis en épuisement du heap ([Q78](#parallel-streams-when-worth-it)).
- **Exemple :**

  ```java
  // The unbounded queue is the hidden default — no back-pressure anywhere.
  ExecutorService pool = Executors.newFixedThreadPool(8);
  void onPayment(Payment p) { pool.submit(() -> partner.notify(p)); }  // always accepted
  ```

- **Résolution :** Atténuer d'abord : délester la charge ou scaler horizontalement, et redémarrer pour vider la file. Correction de fond —
  une file bornée avec une politique de rejet explicite, plus un timeout sur l'appel partenaire pour qu'une
  dépendance lente ne puisse pas retenir un thread indéfiniment :

  ```java
  ThreadPoolExecutor pool = new ThreadPoolExecutor(
      8, 8, 0L, TimeUnit.SECONDS,
      new ArrayBlockingQueue<>(200),                    // bounded: ~200 waiting tasks max
      new ThreadPoolExecutor.CallerRunsPolicy());       // or AbortPolicy -> return 503 upstream
  ```

  `CallerRunsPolicy` ralentit le producteur (back-pressure naturelle) ; `AbortPolicy` échoue rapidement pour que
  l'appelant puisse réessayer ou dégrader. Vérifier en rejouant le ralentissement du partenaire lors d'un test de charge
  (retarder le stub à 3 s) et en contrôlant que la latence atteint un plateau, que la file reste à son plafond, et que
  le heap reste plat.

- **Prévention :** Interdire `Executors.newFixedThreadPool`/`newCachedThreadPool` en code review au profit
  d'un `ThreadPoolExecutor` explicite (ou d'un bean partagé et configuré) ; alerter sur la profondeur de file et le
  temps d'attente des tâches, pas seulement sur le CPU ; chaque appel sortant reçoit un timeout (connect + read).

</details>

### S18. Les dates sont parfois fausses, ou le parsing lève de bizarres `NumberFormatException`s, uniquement sous charge {#dates-occasionally-wrong-parsing-throws}
- **Symptômes :** Un job d'import et une API partagent un utilitaire qui formate et parse des dates.
  Parfois une facture est estampillée avec la date d'une *autre* ligne, et les logs montrent
  `NumberFormatException: multiple points`, `ArrayIndexOutOfBoundsException`, ou
  `NumberFormatException: For input string: ""`. Cela ne se reproduit jamais avec une seule requête.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Des erreurs bizarres, non déterministes et *corrélées à la charge* sont la
  signature d'un état mutable partagé. Faire un grep de `SimpleDateFormat` (et `DecimalFormat`,
  `NumberFormat`) dans un champ `static final` — ils contiennent un `Calendar` interne et des buffers de travail
  réécrits à chaque appel, donc deux threads appelant `format()`/`parse()`
  concurremment corrompent l'état intermédiaire l'un de l'autre. `SimpleDateFormat` est documenté comme non
  thread-safe ; le bug n'apparaît que lorsque deux appels se chevauchent réellement ([Q67](#real-synchronized-volatile)).
- **Exemple :**

  ```java
  class DateUtil {
      static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd"); // shared, mutable
      static String format(Date d) { return FMT.format(d); }                 // racy
  }
  ```

- **Résolution :** Le remplacer par l'API `java.time`, immuable et thread-safe — un seul
  `DateTimeFormatter` partagé convient :

  ```java
  static final DateTimeFormatter FMT = DateTimeFormatter.ISO_LOCAL_DATE;
  static String format(LocalDate d) { return FMT.format(d); }
  ```

  Si un appelant legacy doit garder `SimpleDateFormat`, créer une nouvelle instance par appel (assez peu coûteux)
  plutôt que d'ajouter `synchronized`, qui sérialise chaque opération de date de l'application. Vérifier avec
  un test qui martèle la méthode depuis 32 threads pendant quelques secondes et vérifie que chaque résultat
  correspond à une baseline mono-thread.

- **Prévention :** Ajouter une règle d'analyse statique qui signale un `SimpleDateFormat`/`Calendar` `static`
  (vérifications Error Prone `JdkObsolete`/`SimpleDateFormat`, SonarQube), et standardiser sur `java.time`.

</details>

### S19. Le pod est OOMKilled alors que le dashboard du heap n'en montre qu'environ 40 % utilisé {#pod-oomkilled-although-heap-dashboard}
- **Symptômes :** Une gateway basée sur Netty avec `-Xmx2g` dans un conteneur de 3 GiB redémarre toutes les quelques
  heures avec `OOMKilled` (exit 137, Kubernetes affiche `Reason: OOMKilled`). Pas d'
  `OutOfMemoryError` dans les logs, aucun heap dump écrit, et le graphe du heap est confortablement
  en dessous de la limite à chaque redémarrage.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le kernel a tué le *processus* pour dépassement de la limite du conteneur, qui compte
  tout ce que la JVM mappe — pas seulement le heap. Comparer le RSS du conteneur au heap : un grand écart signifie
  de la mémoire native. Activer le Native Memory Tracking (`-XX:NativeMemoryTracking=summary`) et exécuter
  `jcmd <pid> VM.native_memory summary`, en comparant deux snapshots avec `summary.diff` ; la
  catégorie qui grossit est ici *Other/Internal* — les **`ByteBuffer`s directs**. Les direct buffers ne sont récupérés que
  quand leurs petits objets wrapper Java sont collectés par le GC, donc avec un grand heap inactif le GC
  s'exécute rarement et la mémoire off-heap derrière les buffers non référencés s'accumule jusqu'au plafond
  du conteneur. Autres consommateurs natifs à écarter avec le même outil : Metaspace (S12), stacks de threads
  (nombre de `Thread` × `-Xss`), et le code cache.
- **Exemple :**

  ```java
  // Off-heap allocation whose lifetime is tied to a tiny on-heap wrapper.
  ByteBuffer buf = ByteBuffer.allocateDirect(8 * 1024 * 1024);  // 8 MiB, invisible to -Xmx
  // Thousands of these per minute + a heap that rarely needs collecting = native growth.
  ```

- **Résolution :** Le plafonner et le budgéter : définir `-XX:MaxDirectMemorySize` explicitement, et dimensionner le
  conteneur comme heap + Metaspace + direct + (threads × stack) + ~10–20 % de marge, plutôt que de
  régler `-Xmx` près de la limite du conteneur. Préférer `-XX:MaxRAMPercentage=60` à un
  `-Xmx` codé en dur pour que le heap s'adapte au conteneur. Poolér et réutiliser les buffers (le
  `PooledByteBufAllocator` de Netty) au lieu d'allouer par requête. Vérifier que le RSS atteint maintenant un plateau lors d'un
  soak test de plusieurs heures.
- **Prévention :** Mettre le *RSS du conteneur* et les pools non-heap de la JVM (`jvm.buffer.memory.used`,
  Metaspace) sur un dashboard à côté du heap ; activer NMT dans un soak test de staging ; documenter la formule du budget mémoire dans le
  runbook du service.

</details>

### S20. Un job planifié se déclenche une heure trop tôt, deux fois, ou pas du tout le week-end du changement d'heure {#scheduled-job-fires-hour-early}
- **Symptômes :** Un job de règlement quotidien à 02:30 et une fonctionnalité « expire dans 24 heures » fonctionnent toute l'année,
  puis le dernier dimanche de mars il ne s'exécute pas du tout, et le dernier dimanche d'octobre il
  s'exécute deux fois. Des clients d'une région voient aussi des heures d'expiration décalées d'une heure.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Corréler les dates de l'incident avec les transitions DST — un indice fort en soi.
  Puis chercher `LocalDateTime` utilisé pour représenter un *instant* ou pour ajouter des durées :
  `LocalDateTime` n'a pas de zone, donc il ne peut pas savoir que 02:30 n'existe pas la nuit du passage à l'heure d'été
  (l'horloge saute de 02:00 à 03:00) ou existe deux fois la nuit du retour à l'heure d'hiver. Chercher aussi
  « 24 heures » implémenté avec `plusDays(1)` vs `plus(Duration.ofHours(24))`, qui diffèrent d'une
  heure à travers une transition.
- **Exemple :**

  ```java
  ZoneId paris = ZoneId.of("Europe/Paris");

  // Gap: 02:30 does not exist on 2026-03-29 in Paris; java.time silently shifts it forward.
  ZonedDateTime gap = LocalDateTime.of(2026, 3, 29, 2, 30).atZone(paris);   // 03:30+02:00

  // "24 hours later" vs "the same wall-clock time tomorrow":
  ZonedDateTime day = ZonedDateTime.of(2026, 3, 28, 12, 0, 0, 0, paris);
  day.plusDays(1);                     // 2026-03-29T12:00+02:00 — same wall-clock time
  day.plus(Duration.ofHours(24));      // 2026-03-29T13:00+02:00 — exactly 24 elapsed hours
  ```

- **Résolution :** Décider pour chaque champ s'il s'agit d'un **instant** ou d'une **règle d'heure murale**. Stocker et
  comparer les instants en `Instant`/UTC (`timestamptz` dans PostgreSQL). Pour « chaque jour à 02:30
  heure locale », conserver la règle (`LocalTime` + `ZoneId`) et *calculer* chaque occurrence avec
  `ZonedDateTime`, en gérant explicitement le gap (exécuter au premier instant valide) et l'overlap
  (exécuter une seule fois — choisir l'offset le plus tôt via `ZonedDateTime.withEarlierOffsetAtOverlap()`), ou
  planifier le job en UTC s'il n'a pas à suivre l'heure locale. Vérifier avec des tests qui injectent
  une `Clock` fixe pour les deux dates de transition et les deux sens.
- **Prévention :** Convention : `Instant` pour les événements, `ZonedDateTime` pour les planifications côté utilisateur,
  `LocalDateTime` uniquement pour les données sans signification de zone (un datetime de type anniversaire). Injecter
  `java.time.Clock` au lieu d'appeler `now()` pour que les tests du jour de DST soient triviaux, et garder les dates DST
  de chaque région d'exploitation dans la suite de tests.

</details>

### S21. Un job de « nettoyage » dit avoir supprimé les sessions expirées, pourtant la mémoire continue de croître et des sessions périmées apparaissent encore {#cleanup-job-says-removed-expired}
- **Symptômes :** Un `HashSet<Session>` suit les sessions actives. Une tâche planifiée appelle
  `remove()` sur les expirées et logue `removed=true`, mais le `size()` du set continue de monter, l'usage du heap
  grimpe régulièrement, et certains utilisateurs sont encore traités comme connectés après déconnexion. Aucune exception
  nulle part.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `size()` grossit alors que `remove()` ne réussit que pour *certains* éléments, donc
  suspecter le hashing : un élément qui ne peut plus être retrouvé par son propre hash. Un heap dump montre le
  set contenant bien plus d'objets `Session` que n'en justifie toute logique métier ; itérer et
  appeler `set.contains(each)` dessus renvoie `false` pour beaucoup. C'est le motif de la [Q46](#mutable-object-field-based-hashcode) —
  `hashCode()` inclut un champ mutable (`state`, `lastSeen`) qui a changé *après* l'insertion, donc
  l'entrée se trouve dans le mauvais bucket et `contains` comme `remove` la ratent.
- **Exemple :**

  ```java
  Set<Session> active = new HashSet<>();
  active.add(session);                // hashed with state = "OPEN"
  session.state = "EXPIRED";          // mutated while inside the set
  active.remove(session);             // false — looks in the "EXPIRED" bucket, entry is orphaned
  ```

- **Résolution :** Immédiat : reconstruire le set (`new HashSet<>(old)` re-hashe chaque élément avec
  ses champs actuels) ou le vider via `iterator().remove()` / `removeIf`, qui parcourent les buckets
  au lieu de hasher. Correction de fond : faire dépendre l'identité uniquement de données immuables — implémenter
  `equals`/`hashCode` sur l'id de session, ou indexer une `Map<SessionId, Session>` et garder l'état mutable
  dans la valeur. Vérifier avec un test unitaire qui mute l'état après insertion et vérifie que
  `contains`/`remove` réussissent toujours, et contrôler que le heap atteint un plateau après le déploiement.
- **Prévention :** Préférer des `record`s ou des classes à champs `final` comme clés ; une règle de code review pratique —
  si une classe est utilisée dans un `HashSet` ou comme clé de `HashMap`, chaque champ de `hashCode()` doit être
  `final`. Certains analyseurs statiques (vérifications de type `MutableKey` d'Error Prone) peuvent l'imposer.

</details>

### S22. Le service se bloque au démarrage environ un déploiement sur vingt, sans erreur et sans usage CPU {#service-hangs-startup-roughly-one}
- **Symptômes :** Après un déploiement, une instance reste « starting » pour toujours : la readiness probe ne
  passe jamais, le CPU est proche de 0, et les logs s'arrêtent en plein démarrage sans exception. Redémarrer le pod règle le problème,
  ce qui en fait une légende de déploiement instable plutôt qu'un ticket. Cela arrive plus souvent quand
  l'instance démarre avec plus de CPU disponibles (plus de threads de démarrage parallèles).

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Prendre deux thread dumps (`jcmd <pid> Thread.print`) à quelques secondes d'intervalle et les comparer.
  Deux threads applicatifs sont bloqués avec la frame `at com.acme.Catalog.<clinit>` /
  `at com.acme.Pricing.<clinit>`, chacun attendant que la classe de l'autre finisse de s'initialiser.
  `<clinit>` est l'indice : c'est le deadlock d'initialisation de classe de la [Q73](#class-initialization-itself-deadlock-static), et le rapport standard de la JVM
  « Found one Java-level deadlock » ne le liste souvent *pas*, donc un rapport vide n'est
  pas une preuve d'innocence. Il est intermittent parce qu'il exige que les deux classes soient touchées en premier par deux threads de
  démarrage parallèles (par ex. un initialiseur de beans parallèle) dans la même fenêtre.
- **Exemple :**

  ```java
  class Catalog { static final Pricing PRICING = new Pricing(); /* ... */ }
  class Pricing { static final Catalog CATALOG = new Catalog(); /* needs Catalog.<clinit> to finish */ }
  // Thread 1 initializes Catalog, needs Pricing; thread 2 initializes Pricing, needs Catalog.
  ```

- **Résolution :** Casser le cycle pour qu'aucun static initializer ne dépende de l'initialisation d'une autre
  classe : rendre un côté lazy (un holder Bill Pugh, [Q74](#name-thread-safe-singleton-implementation)) ou injecter la dépendance à l'exécution
  au lieu de la résoudre dans un bloc `static` ; sortir tout I/O ou câblage de `<clinit>`. En
  palliatif, forcer un ordre d'initialisation fixe au démarrage depuis un seul thread (toucher `Catalog`
  avant de démarrer le travail parallèle). Vérifier en exécutant le démarrage 200 fois en boucle dans la CI avec
  l'init parallèle activée — un deadlock qui apparaît 1 fois sur 20 se manifestera en quelques exécutions.
- **Prévention :** Les static initializers doivent être triviaux : constantes et construction pure uniquement, pas de
  références statiques inter-classes en cycle, pas de threads, pas d'I/O. Ajouter un test de watchdog de démarrage qui
  échoue si l'application n'est pas prête dans une limite donnée, et capturer un thread dump automatiquement quand
  la readiness expire pour que la prochaine occurrence s'explique d'elle-même.

</details>

### S23. Le service fonctionne sur la JVM mais échoue en image native avec `NoSuchMethodException` ou un JSON vide {#service-jvm-but-fails-native}
- **Symptômes :** Après le passage du build en image native, l'application démarre vite mais un endpoint renvoie `{}`
  ou une `500` avec `NoSuchMethodException` / `ClassNotFoundException` / « no serializer found ». Le même code et les
  mêmes tests passent sur une JVM classique, et le chemin en échec n'est emprunté que par certaines requêtes.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** L'analyse en monde fermé a supprimé ou n'a pas enregistré un élément uniquement atteint par
  **réflexion**, **proxy dynamique**, **recherche de ressource** ou `Class.forName` ; la JVM le résout à l'exécution,
  l'image native ne le peut pas. Lire la première ligne de la stack trace : la classe ou le membre manquant y est nommé.
  Reproduire sur la JVM avec l'agent de traçage (`-agentlib:native-image-agent=...`) en exerçant cet endpoint, et
  comparer le `reflect-config.json` généré avec ce que le build contient déjà.
- **Exemple :**

  ```java
  record InvoiceDto(String id, BigDecimal total) {}      // uniquement touché par Jackson, via la réflexion

  // Correctif : en informer le moteur AOT
  @RegisterReflectionForBinding(InvoiceDto.class)
  @RestController class InvoiceController { /* ... */ }
  ```

- **Résolution :** Enregistrer le type avec les hints de Spring (`@RegisterReflectionForBinding`,
  `RuntimeHintsRegistrar`) ou les métadonnées de la bibliothèque ; mettre à jour la bibliothèque si une version plus
  récente fournit des métadonnées d'atteignabilité. Éviter `Class.forName` avec des noms calculés et le scan du
  classpath dans son propre code.
- **Prévention :** Exécuter les tests d'intégration en mode natif en CI (`mvn -PnativeTest test`) avec un smoke test qui
  appelle chaque endpoint, afin qu'un hint manquant fasse échouer le build plutôt que la production. Préférer les
  bibliothèques connues pour supporter le natif.

</details>

### S24. Le build natif manque de mémoire ou dure plus de 20 minutes en CI {#native-build-runs-out-memory}
- **Symptômes :** `mvn -Pnative native:compile` est tué dans le pipeline (code 137 ou « OutOfMemoryError during image
  generation »), ou réussit mais chaque build prend 15-25 minutes et bloque chaque merge.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** Le compilateur natif fait une analyse de programme entier puis la génération de code dans un processus
  séparé, qui demande plusieurs Go de RAM et est limité par le CPU. Comparer la limite mémoire du runner au pic RSS
  rapporté par le builder (`--emit build-report`, ou `-H:+PrintAnalysisCallTree` pour creuser) et vérifier si un arbre de
  dépendances énorme gonfle l'atteignabilité.
- **Exemple :**

  ```bash
  # pom.xml <buildArgs> : plafonner le heap du builder, mode rapide pour les builds hors release
  <buildArg>-J-Xmx8g</buildArg>
  <buildArg>-Ob</buildArg>
  mvn -Pnative native:compile
  ```

- **Résolution :** Donner au job un runner avec 8 Go+ et plus de cœurs ; utiliser `-Ob` (build rapide) pour les builds
  de PR et le build entièrement optimisé seulement pour la release ; ne construire l'image native **que sur main/tag**,
  les PR exécutant les tests JVM et `nativeTest` de façon planifiée ; mettre en cache le dépôt Maven/Gradle. Retirer les
  dépendances inutilisées, chacune agrandit l'analyse.
- **Prévention :** Traiter le natif comme un artefact de release : un build optimisé par release candidate, une taille de
  runner dédiée et un budget de temps de build suivi comme n'importe quel SLO de pipeline.

</details>

### S25. Après le passage au natif, la mémoire a baissé mais le débit et la latence de queue sous charge soutenue se sont dégradés {#after-moving-native-memory-dropped}
- **Symptômes :** Une API très sollicitée en image native utilise 5x moins de mémoire et démarre instantanément, mais à
  charge élevée stable son p99 et ses requêtes/seconde sont pires que l'ancien déploiement JVM, et des pauses GC
  apparaissent sur un heap plus grand.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** C'est le compromis attendu, pas un bug. Le compilateur **C2** d'une JVM chaude optimise avec de vrais
  profils d'exécution (inlining, spéculation), alors que l'image native a été compilée à l'avance sans ces données. Côté
  GC, GraalVM CE utilise le **Serial GC** (mono-thread, stop-the-world), qui souffre quand le heap et le taux
  d'allocation augmentent. Comparer le **même test de charge** sur les deux artefacts et regarder les logs GC
  (`-XX:+PrintGC` dans l'image) et le CPU.
- **Exemple :**

  ```bash
  # Oracle GraalVM : optimisation guidée par profil + collecteur parallèle (<buildArg> du pom.xml)
  --pgo-instrument                     # build 1 : binaire instrumenté
  ./target/app                         # charge représentative -> default.iprof
  --pgo=default.iprof  --gc=G1         # build 2 : optimisé avec le profil
  ```

- **Résolution :** Si le service est longue durée et limité par le débit, **rester sur la JVM** (éventuellement avec
  AppCDS ou CRaC pour le démarrage). Si le natif reste souhaité pour l'empreinte, ajouter la PGO et `--gc=G1`, et
  dimensionner le heap explicitement.
- **Prévention :** Décider avec un benchmark de votre propre charge avant de migrer ; adopter le natif pour des problèmes
  de démarrage/d'empreinte (serverless, scale-to-zero, nombreuses petites instances), pas comme accélération générique.

</details>

### S26. Les cold starts Lambda atteignent 6 secondes : faut-il passer la fonction Spring Boot en image native ? {#lambda-cold-starts-hit-6}
- **Symptômes :** Une Lambda Java derrière API Gateway affiche des cold starts de 5-6 s et les utilisateurs remarquent la
  première requête après inactivité. L'équipe propose de réécrire en Go ; vous suggérez de garder Java.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** Cold start = init du runtime + chargement de classes + démarrage du framework + warm-up du JIT.
  Mesurer la durée d'init dans les logs Lambda (`Init Duration`) et ce que fait le framework au démarrage (scan de
  beans, clients du SDK AWS, gros classpath). Les options échangent effort contre gain : classpath réduit et init
  paresseuse (faible effort) ; **SnapStart** (restaure un snapshot de la JVM initialisée, sans changement de build, avec
  ses propres précautions sur l'unicité et les connexions) ; **image native** (meilleur cold start et mémoire, coût de
  build et de compatibilité le plus élevé).
- **Exemple :**

  ```yaml
  # SAM : essayer SnapStart d'abord, il ne demande pas de build natif
  Resources:
    Fn:
      Type: AWS::Serverless::Function
      Properties:
        Runtime: java21
        SnapStart: { ApplyOn: PublishedVersions }
  ```

- **Résolution :** Mesurer, puis escalader : init paresseuse et dépendances plus légères, puis SnapStart ; passer au natif
  quand le démarrage doit tenir en dizaines de ms ou quand la mémoire allouée (facturée au Go-s) peut baisser nettement.
  Pour le natif, utiliser un runtime personnalisé ou le Lambda web adapter et exécuter `nativeTest` en CI.
- **Prévention :** Suivre le cold start et le p99 comme métriques de release, garder des fonctions petites et
  mono-usage, et réévaluer la décision quand le JDK livre de meilleures fonctions de démarrage (CRaC, cache AOT Leyden).

</details>

## 🗣️ Questions posées en entretien

Questions rapportées d'entretiens réels, regroupées par sujet. Chacune a une courte réponse type : approfondissez avec les questions et scénarios détaillés ci-dessus, et dites la réponse à voix haute.

### Java de base & POO

#### R1. Expliquer les principes SOLID avec des exemples concrets. {#solid-principles-real-examples}
**Réponse :** **S**ingle responsibility : une seule raison de changer (un `InvoiceService` qui envoie aussi des e-mails la viole). **O**pen/closed : on étend en ajoutant du code, pas en modifiant l'existant (une nouvelle implémentation de `DiscountPolicy` plutôt qu'un `if` de plus). **L**iskov : un sous-type doit pouvoir remplacer le parent sans surprendre l'appelant (un `Square` qui casse la sémantique de `Rectangle.setWidth` ne le peut pas). **I**nterface segregation : de petites interfaces par rôle plutôt qu'une interface obèse. **D**ependency inversion : dépendre d'abstractions et injecter les implémentations (injection par constructeur dans Spring), ce qui facilite aussi le mock.

#### R2. Abstraction vs encapsulation : quelle différence, avec un exemple concret ? {#abstraction-vs-encapsulation}
**Réponse :** L'**abstraction** cache la *complexité* en n'exposant que ce dont l'appelant a besoin (l'interface `PaymentGateway` : `charge(order)` ; l'appelant ignore si c'est Stripe ou un mock). L'**encapsulation** cache l'*état* et protège ses invariants (champs privés modifiés uniquement via des méthodes qui valident, donc un `Account` ne devient jamais négatif). L'abstraction est une décision de conception (quoi exposer) ; l'encapsulation est le mécanisme qui garde l'intérieur cohérent (modificateurs d'accès, immutabilité).

#### R3. Composition vs agrégation : quelle différence ? {#composition-vs-aggregation}
**Réponse :** Les deux sont des relations *a-un*. Dans l'**agrégation**, la partie peut exister seule et être partagée (une `Team` a des `Player` ; supprimer l'équipe ne supprime pas les joueurs). Dans la **composition**, le cycle de vie de la partie appartient au tout (une `Order` a des `OrderLine` ; supprimer la commande supprime les lignes). En code, la composition signifie en général que le tout crée et garde la partie sans la laisser fuiter ; en JPA : `cascade = ALL` + `orphanRemoval = true`. À ne pas confondre avec le principe « composition plutôt qu'héritage » ([Q19](#composition-vs-inheritance)), qui concerne la réutilisation.

#### R4. Qu'est-ce que le problème du diamant en Java, et comment est-il géré ? {#diamond-problem-java}
**Réponse :** Avec l'héritage multiple de *comportement ou d'état*, une classe héritant de deux parents qui définissent tous deux `greet()` ne sait pas lequel appeler. Java l'évite pour les classes (héritage simple) et les champs, mais depuis Java 8 les méthodes `default` le réintroduisent pour les interfaces. Règle : si deux interfaces fournissent la même méthode par défaut, la classe **doit la redéfinir** et peut choisir explicitement avec `A.super.greet()` ; une méthode de classe l'emporte toujours sur un défaut d'interface, et une interface plus spécifique l'emporte sur une moins spécifique.

```java
interface A { default String greet() { return "A"; } }
interface B { default String greet() { return "B"; } }
class C implements A, B {
    public String greet() { return A.super.greet() + B.super.greet(); }  // obligatoire, sinon erreur de compilation
}
```

#### R5. Que se passe-t-il si un constructeur appelle une méthode redéfinissable ? {#constructor-calls-overridable-method}
**Réponse :** L'appel est dynamique : il exécute la redéfinition de la **sous-classe** *avant que le corps du constructeur et les initialiseurs de champs de la sous-classe aient tourné* (le constructeur parent s'exécute d'abord). La redéfinition voit donc `null`, `0` ou `false` dans les champs de la sous-classe. Symptôme typique : un `NullPointerException` dans une méthode qui « ne peut pas » voir `null`. Correction : ne pas appeler de méthode redéfinissable depuis un constructeur ; seulement `private`/`final`/`static`, ou passer par une fabrique statique / une méthode `init()` appelée après la construction.

#### R6. Que se passe-t-il en interne quand on crée un objet avec `new` ? {#what-happens-when-object-created}
**Réponse :** (1) La classe est **chargée, liée et initialisée** si ce n'est pas déjà fait (les initialiseurs statiques s'exécutent une fois). (2) La mémoire est allouée sur le tas, en général dans un buffer d'allocation propre au thread dans Eden (simple incrément de pointeur). (3) Les champs reçoivent leurs valeurs par défaut (`0`, `null`, `false`). (4) L'en-tête est initialisé (pointeur de classe, hash d'identité, bits GC). (5) La chaîne de constructeurs s'exécute : constructeur parent, puis initialiseurs d'instance et de champs, puis corps du constructeur. (6) La référence est retournée. Si l'analyse d'échappement prouve que l'objet ne s'échappe pas, le JIT peut supprimer l'allocation (scalar replacement).

#### R7. Comment Java gère-t-il les exceptions en interne ? {#how-java-handles-exceptions-internally}
**Réponse :** Le compilateur ne génère pas de `if` : chaque méthode a une **table d'exceptions** (plage de bytecode début/fin → adresse du handler → type d'exception). Quand `athrow` s'exécute, la JVM cherche une entrée correspondante dans la méthode courante ; sinon elle **dépile le frame** et recommence chez l'appelant, jusqu'à trouver un handler ou tuer le thread. `finally` est compilé en dupliquant son code sur chaque chemin de sortie. Coût : le chemin nominal est gratuit ; c'est la **création** de l'exception qui coûte, car `fillInStackTrace()` parcourt toute la pile. D'où le mauvais usage des exceptions comme flux de contrôle, et les exceptions préallouées ou le `fillInStackTrace` surchargé dans le code très haut débit.

#### R8. Comment la JVM gère-t-elle la réflexion, quel est son coût, et est-ce toujours mauvais ? {#reflection-jvm-cost}
**Réponse :** La réflexion lit les métadonnées de classe à l'exécution (`Class`, `Method`, `Field`) et invoque les membres dynamiquement. Coût : pas d'inlining, boxing des arguments, contrôles d'accès et de sécurité, recherche au premier appel ; les JVM modernes accélèrent les appels répétés (method handles, accesseurs générés), donc un `Method` mis en cache est à peine plus lent qu'un appel direct. Ce n'est pas mauvais en soi : c'est ce qui fait tourner l'injection Spring, Hibernate, Jackson et JUnit. Les vrais problèmes : perte de la sécurité à la compilation, encapsulation contournée (`setAccessible`, restreint par JPMS), hostilité aux images natives GraalVM (hints de réflexion). Règle : mettre en cache les recherches, l'éviter dans les boucles chaudes, préférer `MethodHandle` ou la génération de code si ça compte.

#### R9. Comment Java garantit-il l'indépendance de plateforme ? {#java-platform-independence}
**Réponse :** Le compilateur produit du **bytecode**, pas du code machine ; chaque OS/CPU a sa propre JVM qui interprète ou compile (JIT) ce bytecode en instructions natives. Le même `.class`/`.jar` tourne donc partout où il y a une JVM (« write once, run anywhere »). Le langage fixe aussi la taille des primitives (`int` fait toujours 32 bits) et le modèle mémoire, donc le comportement ne change pas selon la plateforme. La dépendance à la plateforme se déplace dans la JVM et dans les bibliothèques natives (JNI), les chemins de fichiers, les fins de ligne et le charset par défaut, qui sont les bugs de portabilité habituels.

#### R10. Quelles sont les erreurs les plus fréquentes dans les applications Java à forte charge ? {#common-mistakes-high-scale-java}
**Réponse :** (1) Ressources non bornées : files, caches et pools de threads sans limite, qui mènent à l'OOM. (2) Pas de timeout sur les appels distants, donc une dépendance lente épuise les threads. (3) I/O bloquantes dans des pools partagés (`parallelStream`, pool ForkJoin commun, boucles d'événements). (4) Requêtes N+1 et chargement de tables entières. (5) Contention : `synchronized` trop large, clés chaudes, un seul pool de connexions pour tout. (6) `hashCode` défaillant/clés mutables, `double` pour l'argent, `SimpleDateFormat` partagé entre threads. (7) Logs dans les chemins chauds et exceptions avalées. (8) Retries sans backoff ni idempotence : tempêtes de retries et doublons. (9) Régler le GC avant de mesurer. (10) Pas de métriques : chaque incident devient une devinette.

### Java 8 à 21 & Streams

#### R11. Expliquer en détail les principales nouveautés de Java 8. {#java-8-features-in-detail}
**Réponse :** Les **lambdas** et **interfaces fonctionnelles** (`Function`, `Predicate`, `Supplier`, `Consumer`) permettent de passer un comportement comme valeur. Les **streams** offrent des pipelines déclaratifs, paresseux et éventuellement parallèles sur les collections. Les **références de méthode** (`String::trim`) sont un raccourci de lambda. **`Optional`** rend l'absence explicite dans les types de retour. Les méthodes **`default` et `static` d'interface** permettent de faire évoluer une interface sans casser les implémenteurs (c'est ainsi que `List.sort` et `forEach` ont été ajoutés). La nouvelle API **`java.time`** (immuable, thread-safe) remplace `Date`/`Calendar`. Aussi : `CompletableFuture`, `Collectors`, et les helpers de `Map` (`computeIfAbsent`, `merge`).

#### R12. Records : peut-on les étendre, quels constructeurs peuvent-ils avoir, et en quoi diffèrent-ils d'un POJO ? {#records-extend-constructors-vs-pojo}
**Réponse :** Un record est un porteur de données **final**, immuable (superficiellement) : il ne peut pas étendre une classe (il étend implicitement `java.lang.Record`) ni être étendu, mais il peut implémenter des interfaces. Constructeurs : le constructeur **canonique** (implicite ou explicite), un constructeur canonique **compact** (sans liste de paramètres, pour valider/normaliser avant l'affectation des champs) et des constructeurs **personnalisés** qui doivent déléguer au canonique via `this(...)`. Le compilateur génère les accesseurs (`name()`, pas `getName()`), `equals`, `hashCode` et `toString`. Face à un POJO : pas de boilerplate, pas de setters, égalité par valeur ; mais pas de champs mutables ni de getters JavaBean, donc certains frameworks (anciennes entités JPA, bibliothèques de binding) demandent une adaptation. Idéal pour les DTO, réponses d'API et clés de map.

#### R13. Classes `sealed` vs classes `final` : quelle différence ? {#sealed-classes-vs-final-classes}
**Réponse :** Une classe `final` interdit **toute** sous-classe. Une classe `sealed` (Java 17) n'autorise que les sous-classes d'une liste `permits` explicite (même module/package) ; chaque sous-classe autorisée doit être `final`, `sealed` ou `non-sealed`. `sealed` modélise donc une **hiérarchie fermée** (`Shape` = `Circle | Square`) : le compilateur connaît tous les cas, ce qui permet un `switch` exhaustif sans `default` et transforme l'ajout d'un sous-type en erreur de compilation là où c'est utile. `final` quand aucune variation n'est voulue, `sealed` pour un type algébrique, classes ouvertes/abstraites pour de vrais points d'extension.

#### R14. Qu'est-ce que le pattern matching pour `instanceof` ? {#pattern-matching-instanceof}
**Réponse :** Depuis Java 16, on teste et on lie en une étape : `if (obj instanceof String s && s.length() > 3) { use(s); }`. La variable `s` n'est visible que là où le test est forcément vrai : plus de cast explicite ni de répétition du type. Cela supprime le couple `instanceof` + cast (source classique de `ClassCastException`) et sert de base à la déconstruction de records et au `switch` à patterns. Usage typique : `equals(Object o)` → `return o instanceof Point p && x == p.x && y == p.y;`.

#### R15. Switch expression vs switch statement : qu'est-ce qui a changé ? {#switch-expressions-vs-statements}
**Réponse :** Une **instruction** `switch` exécute du code avec fall-through et `break`. Une **expression** `switch` (Java 14) *retourne une valeur* : `int days = switch (m) { case FEB -> 28; case APR, JUN -> 30; default -> 31; };`. Les cas en flèche ne tombent pas dans le suivant, peuvent lister plusieurs libellés et utilisent `yield` dans les blocs. Le compilateur exige l'**exhaustivité** (un `default`, ou tous les cas d'enum/sealed) : ajouter une constante d'enum casse la compilation au lieu de tomber silencieusement dans un autre cas. Elle se combine avec le pattern matching (`case Circle c when c.r() > 0 ->`).

#### R16. Qu'est-ce qui a changé entre Java 8 et Java 21, et que migreriez-vous en premier ? {#migrate-java-8-to-21-first}
**Réponse :** Gros changements : modules (9), `var` (10), client HTTP (11), text blocks (15), records (16), classes scellées (17), pattern matching (16–21), switch expressions (14), threads virtuels (21), collections séquencées (21), ainsi que de nouveaux GC (G1 par défaut, ZGC générationnel) et une meilleure prise en compte des conteneurs. Ordre de migration le moins risqué : (1) monter le JDK vers la dernière LTS **sans changer le code** (corriger les API supprimées comme `javax.xml.bind`, les accès réflexifs illégaux, les vieilles bibliothèques et plugins de build), exécuter toute la suite de tests ; (2) adopter les gains locaux et peu coûteux : `var`, `List.of`, text blocks, nettoyage d'`Optional`, records pour les DTO ; (3) puis les changements structurels (sealed + pattern matching, threads virtuels) là où le profilage montre un gain. Migrer les frameworks (Spring Boot 3 exige Java 17) comme une étape séparée.

#### R17. Stream vs Collection : quelle différence ? {#stream-vs-collection}
**Réponse :** Une **Collection** est une structure de données qui *stocke* des éléments (en mémoire, réutilisable, remplie immédiatement, modifiable). Un **Stream** est une *vue d'un calcul* sur une source : il ne stocke rien, est **paresseux** (rien ne s'exécute avant une opération terminale), **à usage unique**, ne modifie pas sa source et peut être infini (`Stream.iterate`). La collection est la donnée ; le stream est le pipeline qu'on exécute une fois dessus.

#### R18. `filter()` vs `map()` vs `peek()` : que fait chacun ? {#filter-vs-map-vs-peek}
**Réponse :** `filter(p)` garde les éléments qui satisfont un prédicat (même type, moins d'éléments). `map(f)` transforme chaque élément en un autre (même nombre, type éventuellement différent). `peek(c)` exécute un consommateur sur chaque élément qui passe *sans modifier le flux* : réservé au débogage, car il peut être ignoré (ex. `count()` sur une source dimensionnée, court-circuit) et ne doit jamais porter d'effet de bord métier.

#### R19. `findFirst()` vs `findAny()` : quand diffèrent-ils ? {#findfirst-vs-findany}
**Réponse :** Ce sont deux opérations terminales court-circuitantes qui retournent un `Optional`. `findFirst()` respecte l'**ordre de rencontre** : toujours le premier élément d'un flux ordonné. `findAny()` peut retourner *n'importe quel* élément, ce qui ne diffère qu'en **parallèle**, où il évite la coordination entre threads et va plus vite. En séquentiel, ils se comportent pareil en pratique. `findAny()` quand on veut juste un élément qui convient et que l'ordre est sans importance.

#### R20. `reduce()` vs `collect()` : quand utiliser lequel ? {#reduce-vs-collect}
**Réponse :** `reduce` replie les éléments en **une seule valeur immuable** avec une opération associative (`sum`, `max`). `collect` fait une **réduction mutable** dans un conteneur (liste, map, `StringBuilder`) via un fournisseur, un accumulateur et un combinateur, donc sans recopier un nouveau conteneur à chaque élément. Utiliser `reduce` pour construire une liste (`reduce(new ArrayList<>(), …)`) est faux : O(n²) ou dangereux en parallèle. Règle : nombres → `reduce`/`sum` ; conteneurs et regroupements → `collect`.

#### R21. Que se passe-t-il si on modifie la collection source pendant le streaming ? {#modify-source-while-streaming}
**Réponse :** Les sources de stream sont à **liaison tardive** : la source est lue au démarrage de l'opération terminale, et le comportement est indéfini si elle est modifiée structurellement *pendant* le pipeline. En pratique, les streams d'`ArrayList` et de `HashMap` lèvent `ConcurrentModificationException` (détectée en fin de parcours), et les collections concurrentes donnent des résultats faiblement cohérents. La modifier *avant* l'opération terminale est correct, mais les lambdas doivent être **non interférentes** et **sans état**. Collecter dans une nouvelle liste ou itérer sur un instantané plutôt que modifier la source.

#### R22. Comment fonctionnent `distinct()` et `sorted()` en interne ? {#distinct-sorted-internally}
**Réponse :** Ce sont deux opérations intermédiaires **à état**. `distinct()` garde un `HashSet` des éléments déjà vus (il s'appuie sur `equals`/`hashCode` ; en flux ordonné il garde la première occurrence, en parallèle ordonné c'est plus coûteux et `unordered()` aide). `sorted()` doit **tamponner tout le flux** puis trier (tri stable TimSort pour des objets `Comparable` ou avec un `Comparator`), donc il casse la paresse et le court-circuit : `sorted().limit(3)` trie quand même tout. Conséquences : mémoire proportionnelle à la taille du flux, et jamais sur des flux infinis.

#### R23. Comment gère-t-on les exceptions dans les streams ? {#exceptions-in-streams}
**Réponse :** Les lambdas de `Function`, `Predicate`, etc. ne peuvent pas lever d'exception vérifiée, et une exception non vérifiée levée à n'importe quelle étape interrompt tout le pipeline. Options : (1) un petit utilitaire qui attrape et relance en non vérifiée (ou retourne `Optional`/`Either`/un record de résultat) pour qu'un mauvais élément ne tue pas les autres ; (2) faire le travail risqué dans un `flatMap` qui retourne `Stream.empty()` en cas d'échec ; (3) dans `collect`, séparer succès et échecs (`partitioningBy`) ; (4) en parallèle, l'exception remonte depuis l'appel terminal, pas dans le thread de la lambda. Éviter de l'avaler silencieusement : la journaliser ou la collecter.

#### R24. Quels sont les avantages des streams et du style fonctionnel, et quand les boucles classiques sont-elles préférables ? {#streams-vs-loops-benefits}
**Réponse :** Avantages : code déclaratif (*quoi* plutôt que *comment*), pipelines composables, parallélisme facile, moins d'état mutable, et pipelines sûrs vis-à-vis du `null` avec `Optional`. Les boucles sont préférables quand : la performance est critique sur de petites données primitives (pas de surcoût de lambda/boxing, le JIT aime les boucles simples), il faut un `break`/`continue`/plusieurs `return` anticipés, on modifie un état local ou lève des exceptions vérifiées, on itère par index, ou si le stream serait une longue chaîne difficile à déboguer. La lisibilité est le critère principal : un pipeline en trois étapes est plus clair qu'une boucle ; un en dix étapes avec des `flatMap` imbriqués ne l'est pas.

### Collections & concurrence

#### R25. Différence entre `HashMap` et `ConcurrentHashMap`. {#hashmap-concurrenthashmap}
**Réponse :** `HashMap` n'est pas thread-safe : des écritures concurrentes peuvent perdre des mises à jour, corrompre les buckets ou (avant Java 8) boucler indéfiniment au redimensionnement.

`ConcurrentHashMap` est sûre : CAS plus verrou par bin pour les écritures, lectures sans verrou, pas de clé ni valeur `null`, itérateurs faiblement cohérents, opérations composées atomiques (`computeIfAbsent`, `merge`).

Elle ne rend pas atomique une séquence *check-then-act* faite en plusieurs appels.

#### R26. Votre `HashMap` est accédée par plusieurs threads. Quels problèmes peuvent survenir, et comment les corriger ? {#hashmap-accessed-multiple-threads-problems}
**Réponse :** Mises à jour perdues, lectures obsolètes (pas de happens-before), structure corrompue au redimensionnement, `ConcurrentModificationException`, `size()` incohérent.

Corrections, dans l'ordre : éviter le partage (confinement à un thread ou immuabilité), `ConcurrentHashMap` avec des méthodes atomiques, ou un verrou explicite quand plusieurs opérations doivent être atomiques ensemble.

`Collections.synchronizedMap` en dernier recours : l'itération exige encore un verrou manuel.

#### R27. L'application a une race condition qui provoque des paiements en double. Comment l'identifier et la résoudre ? {#application-has-race-condition-causing}
**Réponse :** Identifier : reproduire avec un test concurrent, chercher un check-then-act (`if (!paid) pay()`), comparer logs et lignes en base par clé de paiement/idempotence. Résoudre côté données, pas avec un verrou JVM (inefficace avec plusieurs instances) : **contrainte d'unicité** sur la clé d'idempotence, en-tête d'idempotency key, `SELECT … FOR UPDATE` ou `@Version` optimiste, et machine à états (`PENDING → PAID`) avec un `UPDATE … WHERE status='PENDING'` conditionnel.

#### R28. Plusieurs threads mettent à jour le même enregistrement. Comment garantir la cohérence ? {#multiple-threads-update-same-record}
**Réponse :** En mémoire : `AtomicXxx`/`LongAdder`, `synchronized`/`ReentrantLock` ou `ConcurrentHashMap.compute`. En base : **verrouillage optimiste** (`@Version`, nouvel essai en cas de conflit) quand les conflits sont rares, **pessimiste** (`FOR UPDATE`) quand ils sont fréquents ou que les essais coûtent cher, ou un `UPDATE … SET x = x + 1` atomique. Entre instances, seule la base (ou un verrou distribué) fait foi.

#### R29. Dans une `HashMap`, que se passe-t-il si deux clés différentes ont le même hash, si on insère deux fois la même clé, et quand la table est redimensionnée ? {#hashmap-same-key-resize-load-factor}
**Réponse :** **Même `hashCode`, clés différentes** : les deux sont stockées, dans le même bucket (chaîne de collisions ; arbre si la chaîne s'allonge) et retrouvées via `equals()`. **Même clé deux fois** : `put` retrouve l'entrée via `equals()` et *remplace la valeur*, en retournant l'ancienne : pas de seconde entrée. **Redimensionnement** : quand `size > capacité × loadFactor` (0,75 par défaut), la table double et les entrées sont redistribuées ; comme la capacité est une puissance de deux, chaque entrée reste à son index ou passe à `index + ancienneCapacité`. Le resize est en O(n) et, sur une map partagée, un risque de concurrence : prédimensionner avec `new HashMap<>(attendu / 0.75 + 1)` si la taille est connue.

#### R30. Comment `ArrayList` grandit-elle, et pourquoi l'accès est-il en O(1) mais l'insertion au milieu en O(n) ? {#arraylist-growth-complexity}
**Réponse :** `ArrayList` encapsule un `Object[]`. La capacité par défaut est 10 (allouée paresseusement) ; quand elle est pleine, un nouveau tableau environ **1,5× plus grand** est alloué (`old + old >> 1`) et les éléments sont copiés avec `Arrays.copyOf`, donc `add` en fin est en **O(1) amorti**. `get(i)` est un accès direct au tableau : O(1). Insérer ou supprimer au milieu décale tous les éléments suivants via `System.arraycopy` : O(n). Prédimensionner avec `new ArrayList<>(n)` ou `ensureCapacity` pour éviter les copies répétées quand la taille est connue.

#### R31. Que sont les itérateurs fail-fast et fail-safe ? Quelles collections sont thread-safe ? {#fail-fast-vs-fail-safe-iterators}
**Réponse :** **Fail-fast** (`ArrayList`, `HashMap`, `HashSet`) : l'itérateur vérifie un `modCount` et lève `ConcurrentModificationException` si la collection est modifiée structurellement pendant l'itération autrement que par l'itérateur lui-même ; au mieux, ce n'est pas une garantie de thread-safety. **Fail-safe / faiblement cohérents** (`CopyOnWriteArrayList`, `ConcurrentHashMap`, `ConcurrentSkipListMap`) : itèrent sur un instantané ou une structure vivante sans lever d'exception, mais peuvent ne pas refléter les changements concurrents. Options thread-safe : `ConcurrentHashMap`, `CopyOnWriteArrayList` (lecture majoritaire), `ConcurrentLinkedQueue`, `BlockingQueue`, `Collections.synchronizedX` (verrouillage manuel nécessaire pendant l'itération) et les historiques `Vector`/`Hashtable`.

### Threads & asynchrone

#### R32. Votre application crée des milliers de threads et le CPU explose. Que faites-vous ? {#application-creates-thousands-threads-cpu}
**Réponse :** Prendre un thread dump (`jcmd <pid> Thread.print`) et un profil pour voir si les threads sont runnable, bloqués ou en attente. La cause est souvent `new Thread`/`newCachedThreadPool` non bornés et le changement de contexte.

Correction : `ThreadPoolExecutor` borné avec file bornée et politique de rejet, dimensionné selon la charge (CPU : ≈ cœurs ; E/S : plus), et **threads virtuels** en Java 21 pour les E/S bloquantes. Ajouter métriques et alertes sur les pools.

#### R33. Différence entre `ExecutorService` et `CompletableFuture`. {#executorservice-completablefuture}
**Réponse :** `ExecutorService` est un pool qui exécute des tâches et renvoie un `Future` simple (`get()` bloquant, pas de composition). `CompletableFuture` est un conteneur de résultat avec une API de composition non bloquante (`thenApply`, `thenCompose`, `allOf`, `exceptionally`). Ils se combinent : `supplyAsync(task, executor)`.

#### R34. `CompletableFuture` crée-t-il son propre pool de threads ? Lequel utilise-t-il par défaut ? {#completablefuture-create-own-thread-pool}
**Réponse :** Pas de pool propre. Les méthodes `*Async` sans executor utilisent `ForkJoinPool.commonPool()` (ou un thread par tâche si le parallélisme du pool commun est 1). Il est partagé avec les streams parallèles et dimensionné pour le CPU : y faire des E/S bloquantes affame tout. Toujours passer un executor dédié pour les appels bloquants.

#### R35. Une API REST prend 30 secondes car elle appelle trois services. Comment l'optimiser ? {#rest-api-takes-30-seconds}
**Réponse :** Mesurer d'abord (traçage : quel appel domine ?).

Si les appels sont indépendants, les lancer **en parallèle** (`CompletableFuture.allOf` avec executor dédié, ou concurrence structurée/threads virtuels) : la latence devient le *max* et non la *somme*.

Puis : timeouts par appel, cache des données stables, endpoints en lot au lieu de N appels, circuit breaker avec repli, ou passage en asynchrone (202 + polling/webhook) si le travail est intrinsèquement long.

#### R36. Processus vs thread, `start()` vs `run()`, et que se passe-t-il dans la JVM à la création d'un thread ? {#process-vs-thread-start-vs-run}
**Réponse :** Un **processus** a son propre espace d'adressage ; les **threads** partagent le tas du processus et ont leur propre pile et compteur de programme : moins chers mais nécessitent une synchronisation. `thread.start()` demande à la JVM de créer un thread OS (plateforme) et d'y appeler `run()` ; appeler `run()` directement exécute simplement la méthode dans le thread **courant**, sans concurrence. Créer un thread de plateforme réserve une pile (≈ 512 Ko–1 Mo) et un thread natif, d'où le coût de milliers de threads (les threads virtuels règlent ça). Un thread ne se démarre qu'une fois : un second `start()` lève `IllegalThreadStateException`.

#### R37. Callable vs Runnable, et Future vs CompletableFuture ? {#callable-vs-runnable-future-vs-completablefuture}
**Réponse :** `Runnable.run()` ne retourne rien et ne peut pas lever d'exception vérifiée ; `Callable<V>.call()` retourne une valeur et peut lever. Soumettre un `Callable` à un `ExecutorService` donne un **`Future<V>`**, dont le seul moyen d'obtenir le résultat est le `get()` bloquant (plus `cancel`/`isDone`) : pas de composition ni de callbacks. **`CompletableFuture`** est un `Future` qu'on peut aussi compléter manuellement et **chaîner** sans bloquer (`thenApply`, `thenCompose`, `thenCombine`, `allOf`, `exceptionally`), exécuter sur un executor choisi et combiner avec d'autres.

#### R38. `wait()` vs `sleep()`, et pourquoi `wait()`/`notify()` doivent-ils être appelés dans un bloc synchronisé ? {#wait-vs-sleep-notify-synchronized}
**Réponse :** `sleep(ms)` met en pause le thread courant mais **garde les moniteurs qu'il détient** ; c'est une méthode statique de `Thread`. `wait()` est une méthode d'`Object` qui **libère le moniteur** et parque le thread jusqu'à `notify()`/`notifyAll()` (ou un timeout), puis il doit reprendre le verrou. `wait`/`notify` exigent de détenir le moniteur de l'objet car la *vérification de la condition et l'attente doivent être atomiques* ; sinon une notification peut se perdre entre le test et l'attente (réveil perdu). Toujours appeler `wait()` dans une boucle `while (!condition)` (réveils spurieux). Risques de deadlock : un `sleep` en tenant un verrou affame les autres ; un `wait` sur le mauvais moniteur ou sans notificateur bloque indéfiniment. Préférer `BlockingQueue`, `Condition` ou `CompletableFuture`.

#### R39. Deadlock vs livelock vs famine : quelle différence ? {#livelock-vs-deadlock-starvation}
**Réponse :** **Deadlock** : des threads sont bloqués pour toujours, chacun détenant un verrou dont l'autre a besoin (cycle). **Livelock** : les threads ne sont *pas* bloqués mais réagissent sans cesse les uns aux autres sans progresser (deux personnes qui s'écartent en miroir dans un couloir ; des transactions qui se réessaient et s'annulent mutuellement) : le CPU travaille, pas le résultat. **Famine** : un thread n'obtient jamais la ressource car d'autres (priorité, verrous non équitables) passent toujours devant. Remèdes : ordre de verrouillage cohérent ou `tryLock` avec timeout pour le deadlock ; backoff aléatoire pour le livelock ; verrous équitables, files bornées et pas de jeu de priorités pour la famine.

#### R40. Qu'est-ce que le false sharing ? {#false-sharing}
**Réponse :** Les CPU déplacent la mémoire par **lignes de cache** (typiquement 64 octets). Si deux threads écrivent dans des variables *différentes* situées sur la même ligne, chaque écriture invalide la copie de l'autre cœur : la ligne fait des allers-retours entre cœurs et les performances s'effondrent alors qu'il n'y a aucun partage logique. Cas typique : des compteurs par thread dans des cases voisines d'un tableau. Parades : espacer/aligner les champs chauds pour que chaque propriétaire ait sa ligne (`@Contended`, avec `-XX:-RestrictContended`, comme dans `LongAdder`/`Striped64`), utiliser `LongAdder` plutôt qu'un seul `AtomicLong`, ou garder l'état par thread en local. Diagnostic : un profileur montrant beaucoup de cache-misses sur des compteurs apparemment indépendants.

#### R41. `CountDownLatch` vs `CyclicBarrier`, `Semaphore` et `Phaser` : quand utiliser chacun ? {#synchronizers-latch-barrier-semaphore-phaser}
**Réponse :** **`CountDownLatch(n)`** : à usage unique ; les threads `await()` jusqu'à ce que `n` `countDown()` aient eu lieu (porte de démarrage, attendre N workers) ; non réinitialisable. **`CyclicBarrier(n)`** : n threads s'attendent *mutuellement* à un point puis repartent ensemble ; **réutilisable** d'un tour à l'autre, avec une action de barrière optionnelle (phases parallèles d'une simulation). **`Semaphore(permits)`** : limite l'accès concurrent à une ressource (10 appels d'API simultanés ; un pool de type connexions) ; `acquire`/`release`, peut être équitable. **`Phaser`** : une barrière flexible et réutilisable avec un **nombre de participants dynamique** et plusieurs phases (inscription/désinscription à la volée). Le code courant n'a besoin que des trois premiers, et `CompletableFuture.allOf` ou la concurrence structurée remplace souvent un latch aujourd'hui.

#### R42. Comment rendre une classe thread-safe ? {#make-class-thread-safe}
**Réponse :** Par ordre de préférence : (1) la rendre **immuable** (champs final, pas de setters, copies défensives) : rien à synchroniser ; (2) **ne pas partager d'état** (sans état, confiné à un thread/`ThreadLocal`, passage de messages) ; (3) utiliser des **briques thread-safe** (`ConcurrentHashMap`, `AtomicLong`/`LongAdder`, `BlockingQueue`) ; (4) **protéger l'état mutable avec un seul verrou** de façon cohérente (`synchronized` ou `ReentrantLock`), couvrant *tous* les accès, lectures et actions composées (vérifier-puis-agir) comprises, avec une section critique courte ; (5) `volatile` seulement pour un drapeau indépendant. Documenter la politique de thread-safety, et utiliser des singletons `enum` pour les instances partagées.

#### R43. `ExecutorService` vs `ForkJoinPool` : qu'est-ce que le framework Fork/Join et quand l'utiliser ? {#forkjoin-pool-vs-executorservice}
**Réponse :** Un `ThreadPoolExecutor` classique utilise une seule file partagée ; **`ForkJoinPool`** donne à chaque worker sa propre deque et fait du **work-stealing** : les workers inactifs volent des tâches aux occupés. Il est conçu pour le **diviser-pour-régner, CPU-bound** : une `RecursiveTask` fait des `fork()` de sous-tâches jusqu'à un seuil, puis `join()` les résultats (somme parallèle sur un tableau, tri parallèle). Il alimente les streams parallèles (`commonPool`) et les `CompletableFuture` par défaut. À éviter pour les I/O bloquantes (les workers se bloquent ; utiliser un pool dédié ou des threads virtuels), et choisir un seuil de découpage raisonnable.

#### R44. Comment fonctionne `ThreadPoolExecutor`, et que se passe-t-il quand la file est pleine ? {#threadpoolexecutor-queue-full-sizing}
**Réponse :** Ordre de soumission : si moins de `corePoolSize` threads tournent, on en démarre un ; sinon la tâche est **mise en file** ; ce n'est que si la file est *pleine* qu'on démarre des threads jusqu'à `maximumPoolSize` ; si tout est plein, le **`RejectedExecutionHandler`** intervient (`AbortPolicy` lève, `CallerRunsPolicy` exécute la tâche chez l'appelant comme contre-pression, `DiscardPolicy`/`DiscardOldestPolicy` abandonnent). Conséquence : avec une file *non bornée*, le pool ne dépasse jamais le core et la mémoire croît sans limite ; donc file **bornée** et politique de rejet explicite. Dimensionnement : CPU-bound ≈ nombre de cœurs (+1) ; I/O-bound ≈ cœurs × (1 + attente/calcul), puis valider par mesure.

#### R45. `CompletableFuture` vs streams parallèles : lequel est préférable ? {#completablefuture-vs-parallel-streams}
**Réponse :** Ce sont deux outils différents. Un **stream parallèle** parallélise du travail *data-parallel, CPU-bound* sur une collection via le pool commun partagé, sans contrôle de l'executor, peu adapté aux appels bloquants et aux tâches de coût inégal. **`CompletableFuture`** compose des *tâches asynchrones* (souvent des I/O : plusieurs appels de services), sur un executor de votre choix, avec gestion d'erreurs, timeouts et combinaison (`allOf`, `thenCombine`). Streams parallèles pour du gros calcul en mémoire ; `CompletableFuture` (avec un pool dédié, ou des threads virtuels) pour orchestrer des I/O. Ne jamais bloquer dans le pool commun.

#### R46. Que se passe-t-il si une étape `thenApply()` lève une exception, et comment récupérer sans casser la chaîne ? {#completablefuture-exception-recover}
**Réponse :** L'exception complète cette étape **exceptionnellement**, toutes les étapes dépendantes sont sautées et se terminent aussi en erreur (enveloppée dans `CompletionException`), et `join()` la relance. Pour récupérer : `exceptionally(ex -> valeurDeRepli)` (seulement en cas d'erreur, retourne une valeur), `handle((valeur, ex) -> …)` (toujours appelée, gère les deux cas) ou `whenComplete` (observer sans changer le résultat, pour les logs). Placer la récupération au bon endroit : juste après l'étape risquée pour que le reste de la chaîne continue avec une valeur de repli, ou en fin de chaîne pour un unique chemin d'erreur. Ajouter `orTimeout`/`completeOnTimeout` pour les étapes lentes, et déballer `CompletionException` pour lire la vraie cause.

#### R47. Vous avez 200 threads mais seulement 10 connexions à la base. Quels problèmes surviennent ? {#200-threads-10-db-connections}
**Réponse :** 190 threads se bloquent en attendant une connexion (le `getConnection` de Hikari expire après `connectionTimeout`, 30 s par défaut) : la latence et le nombre de threads explosent, les threads gardent leurs autres ressources pendant l'attente, et une requête lente peut provoquer une cascade (pool de threads épuisé → timeouts en amont → retries → plus de charge). Cela masque aussi la vraie limite : la base ne traite efficacement que quelques requêtes à la fois, et *plus* de connexions la ralentit souvent. Remèdes : dimensionner le pool à ce que la base supporte (petit, ex. cœurs × 2 + disques), aligner le pool de threads dessus ou utiliser un bulkhead/sémaphore, timeouts courts, transactions courtes (ne pas tenir une connexion pendant des appels distants), cache/batching, et surveiller les métriques du pool (actives, en attente, timeouts).

### Mémoire & chaînes

#### R48. Expliquez la gestion mémoire de Java et les différentes zones mémoire de la JVM. {#java-memory-management-different-jvm}
**Réponse :** **Heap** (young : eden + survivors ; old ; géré par le GC), **Metaspace** (métadonnées de classes, mémoire native), **piles de threads** (frames, variables locales), **registre PC** (par thread), **pile des méthodes natives**, plus buffers directs et code cache hors heap. Les objets vivent sur le heap ; références et primitifs dans les frames ; le GC récupère les objets inaccessibles.

#### R49. Qu'est-ce que le registre PC ? {#pc-register}
**Réponse :** Une petite zone par thread qui contient l'adresse de l'instruction JVM en cours (indéfinie pendant une méthode native). C'est ce qui permet à un thread de reprendre après un changement de contexte.

#### R50. Expliquez String Pool vs mémoire Heap. {#string-pool-heap-memory}
**Réponse :** Le string pool (chaînes internées) fait partie du heap depuis Java 7. Les littéraux et les chaînes `intern()` y sont partagés ; `new String(...)` crée un objet distinct sur le heap, hors du pool sauf s'il est interné.

#### R51. Que se passe-t-il avec `new String("hello")` si "hello" existe déjà dans le String Pool ? {#happens-new-string-hello-hello}
**Réponse :** Le littéral `"hello"` reste dans le pool, et `new` alloue quand même un **second objet distinct** sur le heap avec les mêmes caractères. Donc `"hello" == new String("hello")` vaut `false`, et deux objets existent. `.intern()` renvoie celui du pool.

#### R52. Différence entre `==` et `.equals()` pour `String`. {#equals-string}
**Réponse :** `==` compare les références (même objet ?), `.equals()` compare le contenu. Les littéraux peuvent être `==` car poolés, ce qui cache le bug dans les tests. Toujours `.equals()` (ou `Objects.equals` pour la gestion du null).

#### R53. Que sont les pauses stop-the-world, pourquoi surviennent-elles et comment les réduire ? {#stop-the-world-pauses-reduce}
**Réponse :** Une pause stop-the-world (STW) est un moment où la JVM arrête **tous les threads applicatifs** à un safepoint pour que le collecteur (ou une autre opération : redéfinition de classe, retrait de verrou biaisé, heap dump) s'exécute en sécurité. Les collectes young sont courtes ; un Full GC ou des phases comme le remark/evacuation de G1 peuvent être longs. Pour les réduire : un collecteur à faible pause (G1 avec un objectif `-XX:MaxGCPauseMillis`, ZGC ou Shenandoah pour des pauses sous la milliseconde), produire moins de déchets (moins d'allocations, réutiliser les buffers), dimensionner correctement le tas (trop petit → GC fréquents, trop grand avec Parallel GC → pauses longues), éviter les allocations humongous avec G1, et lire les logs GC (`-Xlog:gc*`) avant de régler.

#### R54. Le GC se déclenche toutes les 30 secondes et met l'application en pause 2 secondes. Comment corriger ? {#gc-every-30s-pause-2s-fix}
**Réponse :** D'abord **lire le log GC** (`-Xlog:gc*`) pour savoir *quel* GC, pourquoi il se déclenche (échec d'allocation, échec de promotion, Metaspace, `System.gc()` explicite) et le tas avant/après. Si c'est un Full GC : la génération old se remplit, soit une **fuite** (le tas après GC ne cesse de monter → heap dump), soit un tas sous-dimensionné. Si c'est une longue pause young : trop de survivants/promotions, ou une young generation surdimensionnée. Options : réduire le taux d'allocation et la durée de vie des objets (caches, grosses collections, objets par requête), redimensionner tas/générations, passer de Parallel à **G1** (ou ZGC/Shenandoah pour une latence stricte), fixer un objectif de pause, supprimer les `System.gc()` explicites (`-XX:+DisableExplicitGC`). Valider par des métriques avant/après.

## 🎤 Quiz oral

Dix questions réparties sur les thèmes. Répondez à chacune **à voix haute en 2–3 minutes**, sans regarder, en structurant : contexte → options → décision → compromis. Ouvrez ensuite la question liée et notez-vous.

1. [Q66. Qu'est-ce qu'une race condition, un deadlock et une famine de threads, et comment reconnaître et prévenir chacun ?](#race-condition-deadlock-thread-starvation)
2. [Q53. Comment le pattern matching pour `switch` se combine-t-il avec les sealed types, et pourquoi est-ce important pour l'exhaustivité ?](#pattern-matching-switch-combine-sealed)
3. [Q27. Quel est le contrat `equals`/`hashCode`, et que se passe-t-il si on n'en redéfinit qu'un ?](#equals-hashcode-contract-breaks-override)
4. [Q47. Qu'est-ce qui cause `ConcurrentModificationException`, et quelle est la bonne correction ?](#causes-concurrentmodificationexception-correct-fix)
5. [Q70. Qu'est-ce que la « safe publication » dans le Java Memory Model, et pourquoi un autre thread peut-il voir un objet à moitié construit ?](#safe-publication-java-memory-model)
6. [Q90. Comment profiler un service Java lent ou gourmand en CPU en production ?](#profile-slow-cpu-hungry-java)
7. [Q81. Quand choisiriez-vous des virtual threads plutôt qu'une stack réactive (WebFlux) pour un service I/O-bound à forte concurrence, et inversement ?](#virtual-threads-reactive-stack-webflux)
8. [Q87. Quelle est la différence entre `StackOverflowError` et `OutOfMemoryError`, et d'où vient réellement chacune ?](#stackoverflowerror-outofmemoryerror-each-come)
9. [S1. Un service de production lève `OutOfMemoryError: Java heap space` après un pic de trafic](#production-service-throws-outofmemoryerror-java)
10. [S22. Le service se bloque au démarrage environ un déploiement sur vingt, sans erreur et sans usage CPU](#service-hangs-startup-roughly-one)

## 📌 Cheat-sheet

### Bases du langage, chaînes et E/S

*À retenir d'abord :* (1) Java est toujours en passage par valeur (objets : la référence est copiée) ; (2) `StringBuilder` dans les boucles, `String.join` pour les listes ; (3) nommez toujours le charset et la `Locale` ; (4) stockez des `Instant`/UTC, convertissez vers un fuseau seulement pour l'affichage.

- **Dépassement** — l'arithmétique `int` boucle silencieusement (`MAX_VALUE + 1` est négatif). *Utilisez `long` pour ids et totaux, `Math.addExact` quand cela doit échouer bruyamment.*
- **Division entière** — `7 / 2` vaut `3`. *Castez un opérande en `double` ou utilisez `BigDecimal` quand la fraction compte.*
- **Tableaux** — taille fixe, `==`/`equals` comparent l'identité. *Utilisez `Arrays.equals`/`Arrays.toString` ; préférez `List` dans le code applicatif.*
- **`List.of` vs `unmodifiableList`** — `of`/`copyOf` sont des instantanés immuables ; `unmodifiableList` est une *vue* en lecture seule d'une liste qui peut encore changer.
- **`java.time`** — `LocalDate`/`LocalDateTime` n'ont pas de fuseau ; `Instant` est un vrai moment ; `ZonedDateTime` applique l'heure d'été. *Injectez un `Clock` pour tester le temps.*
- **Fichiers** — `Files.readString` pour les petits fichiers, `Files.lines` dans un try-with-resources pour les gros. *Les flux non fermés fuient des descripteurs de fichiers.*
- **Sérialisation** — `Serializable` est fragile et un risque de sécurité avec des données non fiables. *Préférez JSON/Protobuf avec un schéma explicite.*
- **Annotations** — métadonnées qui ne font rien seules ; un compilateur, un processeur ou un framework (par réflexion, rétention `RUNTIME`) agit dessus.


### Collections et égalité

*À retenir d'abord :* (1) redéfinir `equals()` et `hashCode()` ensemble ; (2) ne jamais comparer des objets avec `==` ; (3) ne jamais retirer d'une liste pendant qu'on la parcourt ; (4) utiliser des clés immuables dans les maps.

- **Bucket de `HashMap`** — un emplacement qui contient les entrées dont les clés ont le même hash. Dès qu'un bucket a plus de 8 entrées et que la table a au moins 64 buckets, Java transforme la chaîne en arbre ; retour en liste sous 6 entrées. *Un mauvais `hashCode()` dégrade O(1) vers O(log n).*
- **Contrat `equals()`/`hashCode()`** — deux objets égaux doivent renvoyer le même hash. *Si on le rompt, la map *duplique* silencieusement les clés, ce qui est pire que lent.*
- **Clés de hash mutables** — si un champ utilisé dans `hashCode()` change après l'insertion, l'entrée se retrouve dans le mauvais bucket. *`contains`/`remove` ne la trouvent plus et elle fuit ; indexer sur des ids ou records immuables.*
- **`ConcurrentModificationException`** — levée par les itérateurs *fail-fast* (ils vérifient un compteur de modifications, `modCount`, à chaque pas) quand la collection change pendant la boucle. *Correction : `Iterator.remove()` ou `removeIf`, pas un remove manuel pendant l'itération ni un contournement par index.*

  ```java
  list.removeIf(x -> x.isExpired());   // sûr
  ```

- **Cache d'`Integer`** — Java réutilise les objets `Integer` de -128 à 127 (c'est *spécifié*, pas une coïncidence). *`==` « marche » par contrat dans cette plage, casse (aussi par contrat) en dehors ; toujours utiliser `.equals()` ou unboxer.*
- **`Optional`** — un conteneur pour « peut-être pas de valeur ». *À utiliser uniquement comme type de retour, pas pour un champ ni un paramètre.*
- **`Optional.orElse` vs `orElseGet`** — `orElse(x)` évalue toujours `x` (eager) ; `orElseGet(() -> x)` seulement si vide (lazy). *`get()` ne fait que déplacer l'exception : préférer `orElseThrow`, `map` ou `flatMap`.*
- **Streams** — un pipeline lazy (rien ne s'exécute avant une opération *terminale* comme `collect`) et à usage unique. *Ne jamais muter d'état partagé depuis `parallel().forEach`.*
- **`Stream.toList()` vs `Collectors.toMap`** — `toList()` renvoie une liste non modifiable. *`toMap` lève une exception sur des clés dupliquées sans merge function.*

### Design patterns et fonctionnalités du langage

*À retenir d'abord :* (1) préférer un `enum` pour un singleton ; (2) attraper des exceptions précises, jamais un `catch (Exception e) {}` vide ; (3) utiliser try-with-resources pour tout ce qui se ferme.

- **Singleton, classé du meilleur au pire** — `enum` (bloque aussi les attaques par réflexion/désérialisation) ≈ static holder de Bill Pugh (une classe interne statique privée qui porte l'instance ; le meilleur quand ce ne peut pas être un enum) > double-checked locking avec `volatile` > accesseur `synchronized` > `static final` eager.
- **try-with-resources** — ferme automatiquement les ressources, dans l'ordre inverse de l'ouverture. *Si le bloc try et `close()` lèvent tous deux, l'exception du try l'emporte et celle de `close()` est rattachée comme « suppressed » ; un `finally` écrit à la main perd souvent silencieusement l'une des deux.*
- **Exceptions checked vs unchecked** — checked = conditions récupérables que le compilateur impose de gérer ; unchecked = erreurs de programmation. *`catch (Exception e) {}` est l'anti-pattern que ces deux conceptions cherchent à empêcher.*
- **Type erasure** — les generics sont effacés à la compilation, la JVM ne voit plus `List<String>`. *Ça casse la surcharge par paramètre générique, la création de tableau générique et `instanceof ParameterizedType` ; le compilateur rafistole le polymorphisme avec des bridge methods synthétiques.* *(avancé)*
- **Sealed + pattern matching de `switch`** — le compilateur vérifie que tous les cas sont couverts (exhaustivité). *Ajouter une branche `default` défensive jette cette garantie.*
- **Argent** — jamais `double`. Construire `BigDecimal` depuis une `String` ou `valueOf`. *Comparer avec `compareTo`, pas `equals` (qui compare aussi le scale : `2.0` vs `2.00`).*
- **`BigDecimal.divide` et arrondi** — `divide` exige un scale ou un `MathContext`. *Le mode d'arrondi (`HALF_EVEN` vs `HALF_UP`) et le point d'arrondi sont des règles métier, pas des détails techniques.*
- **`SimpleDateFormat`/`DecimalFormat` partagé** — non thread-safe. *Sous charge, la sortie est corrompue ; utiliser les formatters immuables de `java.time`.*
- **DST (heure d'été/hiver)** — `LocalDateTime` n'a pas de fuseau, donc les gaps et overlaps cassent les planifications en heure murale. *Stocker un `Instant`, calculer les planifications locales avec `ZonedDateTime`, injecter une `Clock` pour les tests.*

### Concurrence

*À retenir d'abord :* (1) `volatile` = visibilité, pas atomicité ; (2) `synchronized` = lock + visibilité ; (3) ne pas bloquer le common pool ; (4) borner les files des pools de threads.

- **`synchronized`** — exclusion mutuelle (un seul thread à la fois) plus une arête *happens-before* : tout ce qui est écrit avant le relâchement du lock est visible du thread suivant qui le prend.
- **`volatile`** — garantit que les autres threads voient la dernière valeur, rien de plus. *Pas d'atomicité pour les opérations composées comme `i++` (lecture-modification-écriture).*
- **Safe publication** — transmettre correctement un objet à un autre thread. *Sans happens-before, l'autre thread peut voir la référence mais des valeurs de champs par défaut (`0`/`null`). Utiliser `volatile`, `final`, init statique ou locks, et ne jamais laisser fuiter `this` depuis un constructeur.*
- **Piège du common pool** — `parallelStream()` et les `CompletableFuture` async par défaut partagent un unique pool à l'échelle de la JVM, `ForkJoinPool.commonPool()`. *Un appel bloquant dans l'un ou l'autre peut affamer du code sans rapport ailleurs dans le processus.*
- **`thenCompose` vs `thenApply`** — `thenApply` transforme une valeur ; `thenCompose` enchaîne une étape qui retourne elle-même un `CompletableFuture`. *Utiliser `thenApply` à cet endroit donne un future imbriqué par erreur.*
- **File d'executor non bornée** (`newFixedThreadPool`) — la file grandit sans limite, donc pas de back-pressure (aucun signal pour ralentir les appelants). *La latence grimpe pendant des minutes, puis OOM (`OutOfMemoryError`) ; utiliser un `ThreadPoolExecutor` borné + politique de rejet + timeouts.*
- **Virtual threads** — des threads bon marché gérés par la JVM, démontés de leur carrier thread (thread OS) pendant un I/O bloquant. *Pièges : `synchronized` autour d'I/O épingle le carrier thread ; une habitude de `ThreadLocal` inoffensive avec les platform threads ne l'est pas à l'échelle des virtual threads.*
- **`ThreadLocal` vs `ScopedValue`** — `ThreadLocal` est mutable et sans portée (fuit sur les threads poolés, lourd avec les virtual threads). *`ScopedValue` (final en JDK 25) est immuable, borné et nettoyé automatiquement.*
- **`ReentrantLock`/`StampedLock`** — à choisir pour les timeouts de `tryLock`, l'interruptibilité, plusieurs `Condition`s ou les lectures optimistes. *Toujours `unlock()` dans `finally` ; `StampedLock` n'est pas réentrant. Le pinning de virtual threads par `synchronized` a été en grande partie supprimé dans JDK 24.* *(avancé)*
- **Deadlock d'initialisation de classe** — des static initializers cycliques entre threads se bloquent dans `<clinit>` (la méthode d'initialisation de classe), souvent invisibles au détecteur de deadlock. *Un initialiseur en échec empoisonne la classe (`NoClassDefFoundError` ensuite) : lire la *première* erreur.* *(avancé)*

### Mémoire, GC et JVM

*À retenir d'abord :* (1) le GC libère ce qui est *inaccessible*, pas ce qui est inutilisé ; (2) `StackOverflowError` = récursion trop profonde, `OutOfMemoryError` = mémoire épuisée dans une région ; (3) un conteneur peut être OOMKilled même avec un heap sain.

- **GC roots** — les points de départ que le GC suit pour trouver les objets vivants : locales de stack, champs statiques, références JNI (code natif). *Il se base sur l'accessibilité, pas sur le comptage de références : les cycles ne sont pas des fuites.*
- **Fuite malgré le GC** — accessibilité involontaire. *Causes typiques : collections statiques, listeners non retirés, `ThreadLocal` non vidé sur des threads poolés (pire à l'échelle des virtual threads).*
- **`StackOverflowError`** — la région stack est pleine, en général à cause d'une récursion non bornée.
- **`OutOfMemoryError`** — région heap, metaspace ou native-thread épuisée : lire le message après les deux-points. *Relever `-Xmx`/`-Xss` (taille max du heap / de la stack d'un thread) retarde, sans le corriger, un algorithme réellement non borné.*
- **Collectors** — G1 = défaut sûr, objectif de pause ajustable. ZGC/Shenandoah = concurrents, pauses sub-ms plates quelle que soit la taille du heap, avec un certain coût CPU/débit. *Choisir selon le SLO (objectif) de latence réel du service, pas selon la réputation.*
- **OOMKilled avec un heap sain** — le coupable est la mémoire native (direct buffers, Metaspace, stacks de threads). *Budgéter heap + non-heap dans la limite du conteneur et inspecter avec NMT (Native Memory Tracking) : `jcmd VM.native_memory`.*
- **Native image vs JVM** — Native Image compile à l'avance sous une hypothèse de monde fermé : le code mort est supprimé, les classes sont initialisées au build, ni JIT/interpréteur/Metaspace à l'exécution. *Gains : démarrage en dizaines de ms, RSS plusieurs fois plus faible. Coûts : débit maximal inférieur (utiliser la PGO), builds longs, réflexion/proxies à déclarer, outillage plus faible. À choisir pour serverless/CLI/scale-to-zero ; garder la JVM (plus AppCDS/CRaC) pour les services longue durée limités par le débit.*
- **Race, deadlock, famine** — race = résultat dépendant du timing (lecture-modification-écriture non synchronisée) ; deadlock = des threads s'attendent en cycle sur leurs verrous ; famine = un thread n'obtient jamais son tour. *Prévention : immuabilité, ordre global des verrous, `tryLock` avec timeout, files équitables ; diagnostic des deadlocks avec `jstack`/`jcmd Thread.print`.*
