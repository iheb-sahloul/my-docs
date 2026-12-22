# Patterns de code & katas

Les katas TDD classiques pour les sessions en binôme. Les patterns, modèles, la boîte à outils Java et le plan d'entraînement sont maintenant dans [Live coding](../interviews/coding/index.md), dans l'ordre d'apprentissage.

## Katas classiques (TDD)

Un kata est noté sur le **processus**, pas seulement sur le résultat : petites étapes rouge → vert → refactor, noms
de tests qui se lisent comme une spécification, refactoring sous tests verts. Dites « prochain test le plus simple
qui échoue » à voix haute. JUnit 5 + AssertJ ci-dessous.

### FizzBuzz {#fizzbuzz}

**Règles :** de 1 à 100, afficher le nombre, mais « Fizz » pour les multiples de 3, « Buzz » pour 5, « FizzBuzz »
pour les deux.

**Séquence de tests :** `1 → "1"`, `2 → "2"`, `3 → "Fizz"`, `5 → "Buzz"`, `6 → "Fizz"`, `15 → "FizzBuzz"`.

```java
@ParameterizedTest
@CsvSource({ "1,1", "2,2", "3,Fizz", "5,Buzz", "6,Fizz", "10,Buzz", "15,FizzBuzz", "30,FizzBuzz" })
void says(int n, String expected) {
    assertThat(FizzBuzz.say(n)).isEqualTo(expected);
}

static String say(int n) {
    String s = (n % 3 == 0 ? "Fizz" : "") + (n % 5 == 0 ? "Buzz" : "");
    return s.isEmpty() ? String.valueOf(n) : s;
}
```

**Relance de l'intervieweur :** « ajoutez 7 → Whizz ». La version par concaténation s'étend en ajoutant une règle ;
une chaîne de `if/else` explose. Une `LinkedHashMap<Integer, String>` de règles est le refactoring suivant,
**seulement** une fois qu'une troisième règle existe.

### String Calculator {#string-calculator}

**Règles (Roy Osherove) :** `add("")` → 0, `"1"` → 1, `"1,2"` → 3, un nombre quelconque de valeurs, retours à la
ligne comme séparateurs (`"1\n2,3"`), délimiteur personnalisé `"//;\n1;2"`, les négatifs lèvent une exception qui les
liste tous, les nombres > 1000 sont ignorés.

**Séquence de tests :** un test par règle, dans cet ordre ; refactor après chaque vert.

```java
class StringCalculator {
    int add(String input) {
        if (input.isEmpty()) return 0;
        String delimiters = ",|\n";
        if (input.startsWith("//")) {
            int nl = input.indexOf('\n');
            delimiters = Pattern.quote(input.substring(2, nl));
            input = input.substring(nl + 1);
        }
        List<Integer> numbers = Arrays.stream(input.split(delimiters)).map(Integer::parseInt).toList();
        List<Integer> negatives = numbers.stream().filter(n -> n < 0).toList();
        if (!negatives.isEmpty()) throw new IllegalArgumentException("negatives not allowed: " + negatives);
        return numbers.stream().filter(n -> n <= 1000).mapToInt(Integer::intValue).sum();
    }
}

@Test void emptyIsZero()            { assertThat(calc.add("")).isZero(); }
@Test void sumsManyNumbers()        { assertThat(calc.add("1,2,3,4")).isEqualTo(10); }
@Test void newlineIsADelimiter()    { assertThat(calc.add("1\n2,3")).isEqualTo(6); }
@Test void customDelimiter()        { assertThat(calc.add("//;\n1;2")).isEqualTo(3); }
@Test void ignoresAbove1000()       { assertThat(calc.add("2,1001")).isEqualTo(2); }
@Test void listsAllNegatives() {
    assertThatThrownBy(() -> calc.add("1,-2,-3")).hasMessageContaining("[-2, -3]");
}
```

**Ce qui est observé :** `Pattern.quote` pour des délimiteurs comme `*` ou `.` (métacaractères regex) ; ne pas écrire
le code du délimiteur personnalisé avant que son test existe.

### Chiffres romains {#roman-numerals}

**Règles :** convertir 1..3999 en chiffres romains (1994 → « MCMXCIV »).

**Séquence de tests :** 1 → I, 2 → II, 4 → IV, 5 → V, 9 → IX, 10 → X, 40 → XL… L'astuce apparaît après IV et IX :
mettre les **paires soustractives dans la table** au lieu d'en faire des cas particuliers.

```java
private static final int[] VALUES = { 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 };
private static final String[] SYMBOLS = { "M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I" };

static String toRoman(int n) {
    if (n < 1 || n > 3999) throw new IllegalArgumentException("out of range: " + n);
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < VALUES.length; i++)
        for (; n >= VALUES[i]; n -= VALUES[i]) sb.append(SYMBOLS[i]);   // le glouton marche pour cette table
    return sb.toString();
}

static int fromRoman(String s) {
    Map<Character, Integer> v = Map.of('I', 1, 'V', 5, 'X', 10, 'L', 50, 'C', 100, 'D', 500, 'M', 1000);
    int total = 0;
    for (int i = 0; i < s.length(); i++) {
        int cur = v.get(s.charAt(i));
        boolean subtract = i + 1 < s.length() && cur < v.get(s.charAt(i + 1));   // IV, IX, XL…
        total += subtract ? -cur : cur;
    }
    return total;
}
```

**Test de propriété** à mentionner : `fromRoman(toRoman(n)) == n` pour tout n dans 1..3999.

### Bowling Game {#bowling-game}

**Règles (Uncle Bob) :** 10 frames ; un **spare** (10 quilles en deux lancers) vaut 10 + le lancer suivant ; un
**strike** (10 au premier lancer) vaut 10 + les deux lancers suivants ; la 10e frame donne des lancers bonus.

**Séquence de tests :** partie dans la rigole (tout à 0) → 0 ; que des 1 → 20 ; un spare ; un strike ; partie
parfaite (12 strikes) → 300.

```java
class BowlingGame {
    private final List<Integer> rolls = new ArrayList<>();

    void roll(int pins) { rolls.add(pins); }

    int score() {
        int score = 0, i = 0;                        // i = premier lancer de la frame courante
        for (int frame = 0; frame < 10; frame++) {
            if (rolls.get(i) == 10) {                // strike
                score += 10 + rolls.get(i + 1) + rolls.get(i + 2);
                i += 1;
            } else if (rolls.get(i) + rolls.get(i + 1) == 10) {   // spare
                score += 10 + rolls.get(i + 2);
                i += 2;
            } else {
                score += rolls.get(i) + rolls.get(i + 1);
                i += 2;
            }
        }
        return score;
    }
}

@Test void perfectGame() {
    for (int i = 0; i < 12; i++) game.roll(10);
    assertThat(game.score()).isEqualTo(300);
}
@Test void oneSpare() {
    game.roll(5); game.roll(5); game.roll(3);       // 10 + 3, puis 3
    for (int i = 0; i < 17; i++) game.roll(0);
    assertThat(game.score()).isEqualTo(16);
}
```

**Ce qui est observé :** itérer par **frame** et non par lancer (l'idée de conception clé) ; extraire
`isStrike(i)`, `isSpare(i)` une fois les tests verts ; un helper de test `rollMany(n, pins)`.

### Jeu de la vie {#game-of-life}

**Règles :** une cellule vivante avec 2 ou 3 voisines vivantes survit ; une cellule morte avec exactement 3 naît ;
tout le reste meurt ou reste mort.

**Séquence de tests :** la fonction de règle d'abord (pure, pilotée par table), puis la grille : un clignotant
oscille, un bloc reste immobile.

```java
static boolean nextState(boolean alive, int liveNeighbours) {
    return liveNeighbours == 3 || (alive && liveNeighbours == 2);
}

// Plateau infini : on ne stocke que les cellules vivantes, la grille n'a jamais besoin d'être redimensionnée
record Cell(int x, int y) {
    Stream<Cell> neighbours() {
        return IntStream.rangeClosed(-1, 1).boxed()
                .flatMap(dx -> IntStream.rangeClosed(-1, 1).mapToObj(dy -> new Cell(x + dx, y + dy)))
                .filter(c -> !c.equals(this));
    }
}

static Set<Cell> tick(Set<Cell> alive) {
    Map<Cell, Long> counts = alive.stream()
            .flatMap(Cell::neighbours)
            .collect(Collectors.groupingBy(c -> c, Collectors.counting()));
    return counts.entrySet().stream()
            .filter(e -> nextState(alive.contains(e.getKey()), e.getValue().intValue()))
            .map(Map.Entry::getKey)
            .collect(Collectors.toSet());
}

@Test void blinkerOscillates() {
    Set<Cell> horizontal = Set.of(new Cell(0, 1), new Cell(1, 1), new Cell(2, 1));
    Set<Cell> vertical = Set.of(new Cell(1, 0), new Cell(1, 1), new Cell(1, 2));
    assertThat(tick(horizontal)).isEqualTo(vertical);
    assertThat(tick(vertical)).isEqualTo(horizontal);
}
```

**Ce qui est observé :** ne jamais modifier le plateau en place (la génération suivante se calcule uniquement à
partir de la courante) ; séparer la règle du plateau ; le modèle creux `Set<Cell>` comme sujet de discussion de
conception.

### Gilded Rose (kata de refactoring) {#gilded-rose}

**Contexte :** vous recevez un `updateQuality()` legacy plein de `if` imbriqués et devez ajouter les objets
« Conjured » (qui se dégradent deux fois plus vite) sans casser le comportement existant. C'est un exercice de
**refactoring**, pas d'algorithmique.

**Étapes :**

1. **Tests de caractérisation d'abord** : figer le comportement actuel. Le plus rapide : un test golden master qui
   fait tourner chaque type d'objet sur ~30 jours et compare la sortie imprimée à un instantané stocké (approval
   testing).
2. **Refactorer à petits pas** sous tests verts : extraire des méthodes par objet, inverser les conditions, supprimer
   la duplication.
3. Introduire le polymorphisme **une fois les branches isolées** : un updater par type d'objet.
4. **Ensuite** ajouter Conjured, test d'abord.

```java
interface Updater { void update(Item item); }

static Updater updaterFor(Item item) {
    return switch (item.name) {
        case "Aged Brie" -> i -> { i.sellIn--; i.quality = Math.min(50, i.quality + (i.sellIn < 0 ? 2 : 1)); };
        case "Sulfuras, Hand of Ragnaros" -> i -> { };                        // ne change jamais
        case "Backstage passes to a TAFKAL80ETC concert" -> i -> {
            i.sellIn--;
            i.quality = i.sellIn < 0 ? 0
                    : Math.min(50, i.quality + (i.sellIn < 5 ? 3 : i.sellIn < 10 ? 2 : 1));
        };
        default -> degrading(item.name.startsWith("Conjured") ? 2 : 1);
    };
}

static Updater degrading(int rate) {
    return i -> { i.sellIn--; i.quality = Math.max(0, i.quality - rate * (i.sellIn < 0 ? 2 : 1)); };
}
```

**Ce qui est observé :** écrivez-vous les tests **avant** de toucher au code ; committez-vous à chaque étape verte ;
laissez-vous la classe `Item` tranquille (le kata interdit de la modifier, lisez les contraintes).

### Compte bancaire {#bank-account}

**Règles :** `deposit(amount)`, `withdraw(amount)`, `printStatement()` avec date, montant et solde courant, le plus
récent en premier. Le kata porte sur la **conception** : value objects, horloge injectée, séparation du stockage et
du formatage.

```java
record Transaction(LocalDate date, BigDecimal amount) {}

class Account {
    private final List<Transaction> transactions = new ArrayList<>();
    private final Clock clock;                       // injectée : les tests contrôlent « aujourd'hui »

    Account(Clock clock) { this.clock = clock; }

    void deposit(BigDecimal amount)  { record(requirePositive(amount)); }
    void withdraw(BigDecimal amount) {
        if (balance().compareTo(amount) < 0) throw new IllegalStateException("insufficient funds");
        record(requirePositive(amount).negate());
    }

    BigDecimal balance() {
        return transactions.stream().map(Transaction::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    String statement() {
        List<String> lines = new ArrayList<>();
        BigDecimal running = BigDecimal.ZERO;
        for (Transaction t : transactions) {
            running = running.add(t.amount());
            lines.add("%s | %s | %s".formatted(t.date(), t.amount(), running));
        }
        return "date | amount | balance\n" + String.join("\n", lines.reversed());
    }

    private void record(BigDecimal amount) { transactions.add(new Transaction(LocalDate.now(clock), amount)); }

    private static BigDecimal requirePositive(BigDecimal a) {
        if (a.signum() <= 0) throw new IllegalArgumentException("amount must be positive");
        return a;
    }
}

@Test void statementIsNewestFirstWithRunningBalance() {
    Account account = new Account(Clock.fixed(Instant.parse("2026-01-10T10:00:00Z"), ZoneOffset.UTC));
    account.deposit(new BigDecimal("1000"));
    account.withdraw(new BigDecimal("400"));
    assertThat(account.statement()).isEqualTo("""
            date | amount | balance
            2026-01-10 | -400 | 600
            2026-01-10 | 1000 | 1000""");
}
```

**Ce qui est observé :** `BigDecimal` (jamais `double`) pour l'argent ; une `Clock` injectée au lieu de
`LocalDate.now()` ; la validation des montants négatifs et du découvert ; un test d'acceptation outside-in d'abord,
puis les tests unitaires.

### Autres katas à connaître

| Kata | Ce qu'il entraîne |
|---|---|
| Prime factors | De toutes petites étapes TDD où l'algorithme « émerge » des tests |
| Word wrap | Choisir le test suivant pour que le code ne fasse pas un bond géant |
| Mars Rover | Commandes, machine à états, value objects (`Position`, `Direction`) |
| Tennis (refactoring) | Transformer une fonction de score emmêlée en code lisible |
| Parking / distributeur automatique | Conception objet sous des exigences qui évoluent |
| Mastermind | Compter les bien placés et mal placés (hachage) |
| Cache LRU | `LinkedHashMap(accessOrder=true)` + `removeEldestEntry`, ou map + liste doublement chaînée |
