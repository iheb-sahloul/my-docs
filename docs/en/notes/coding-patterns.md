# Coding Patterns & Katas

Classic TDD katas for pairing sessions. The patterns, templates, Java toolbox and practice plan are now in [Live Coding](../interviews/coding/index.md), ordered for learning.

## Classic katas (TDD)

A kata is graded on **process**, not just the result: small red → green → refactor steps, test names that read as
specs, refactoring under green tests. Say "next simplest failing test" out loud. JUnit 5 + AssertJ below.

### FizzBuzz {#fizzbuzz}

**Rules:** for 1..100 print the number, but "Fizz" for multiples of 3, "Buzz" for 5, "FizzBuzz" for both.

**Test sequence:** `1 → "1"`, `2 → "2"`, `3 → "Fizz"`, `5 → "Buzz"`, `6 → "Fizz"`, `15 → "FizzBuzz"`.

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

**Interviewer follow-up:** "add 7 → Whizz". The concatenation version extends by adding one rule; an `if/else` chain
explodes. A `LinkedHashMap<Integer, String>` of rules is the next refactoring, **only** once a third rule exists.

### String Calculator {#string-calculator}

**Rules (Roy Osherove):** `add("")` → 0, `"1"` → 1, `"1,2"` → 3, any count of numbers, newlines as separators
(`"1\n2,3"`), custom delimiter `"//;\n1;2"`, negatives throw with all of them listed, numbers > 1000 ignored.

**Test sequence:** one test per rule, in that order; refactor after each green.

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

**What they watch:** `Pattern.quote` for delimiters like `*` or `.` (regex metacharacters); not writing the custom
delimiter code before its test exists.

### Roman Numerals {#roman-numerals}

**Rules:** convert 1..3999 to Roman numerals (1994 → "MCMXCIV").

**Test sequence:** 1 → I, 2 → II, 4 → IV, 5 → V, 9 → IX, 10 → X, 40 → XL… The trick appears after IV and IX: put
the **subtractive pairs in the table** instead of special-casing them.

```java
private static final int[] VALUES = { 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 };
private static final String[] SYMBOLS = { "M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I" };

static String toRoman(int n) {
    if (n < 1 || n > 3999) throw new IllegalArgumentException("out of range: " + n);
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < VALUES.length; i++)
        for (; n >= VALUES[i]; n -= VALUES[i]) sb.append(SYMBOLS[i]);   // greedy works for this table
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

**Property test** worth mentioning: `fromRoman(toRoman(n)) == n` for all n in 1..3999.

### Bowling Game {#bowling-game}

**Rules (Uncle Bob):** 10 frames; a **spare** (10 pins in two rolls) scores 10 + next roll; a **strike** (10 on the
first roll) scores 10 + next two rolls; the 10th frame grants bonus rolls.

**Test sequence:** gutter game (all 0) → 0; all ones → 20; one spare; one strike; perfect game (12 strikes) → 300.

```java
class BowlingGame {
    private final List<Integer> rolls = new ArrayList<>();

    void roll(int pins) { rolls.add(pins); }

    int score() {
        int score = 0, i = 0;                        // i = first roll of the current frame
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
    game.roll(5); game.roll(5); game.roll(3);       // 10 + 3, then 3
    for (int i = 0; i < 17; i++) game.roll(0);
    assertThat(game.score()).isEqualTo(16);
}
```

**What they watch:** iterating by **frame**, not by roll (the key design insight); extracting `isStrike(i)`,
`isSpare(i)` once the tests are green; a `rollMany(n, pins)` test helper.

### Game of Life {#game-of-life}

**Rules:** a live cell with 2 or 3 live neighbours survives; a dead cell with exactly 3 becomes alive; everything
else dies or stays dead.

**Test sequence:** the rule function first (pure, table-driven), then the grid: a blinker oscillates, a block stays
still.

```java
static boolean nextState(boolean alive, int liveNeighbours) {
    return liveNeighbours == 3 || (alive && liveNeighbours == 2);
}

// Infinite board: store only live cells, so the grid never needs resizing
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

**What they watch:** never updating the board in place (the next generation is computed from the current one only);
separating the rule from the board; the sparse `Set<Cell>` model as a design talking point.

### Gilded Rose (refactoring kata) {#gilded-rose}

**Setup:** you get a legacy `updateQuality()` full of nested `if`s and must add "Conjured" items (degrade twice as
fast) without breaking existing behaviour. This is a **refactoring** exercise, not an algorithm.

**Steps:**

1. **Characterization tests first**: pin current behaviour. Fastest route: a golden-master test that runs every
   item type for ~30 days and compares the printed output with a stored snapshot (approval testing).
2. **Refactor in tiny steps** under green tests: extract per-item methods, invert conditions, remove duplication.
3. Introduce polymorphism **once the branches are isolated**: one updater per item kind.
4. **Then** add Conjured, test-first.

```java
interface Updater { void update(Item item); }

static Updater updaterFor(Item item) {
    return switch (item.name) {
        case "Aged Brie" -> i -> { i.sellIn--; i.quality = Math.min(50, i.quality + (i.sellIn < 0 ? 2 : 1)); };
        case "Sulfuras, Hand of Ragnaros" -> i -> { };                        // never changes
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

**What they watch:** do you write tests **before** touching the code; do you commit at each green step; do you leave
the `Item` class alone (the kata forbids changing it, read the constraints).

### Bank Account {#bank-account}

**Rules:** `deposit(amount)`, `withdraw(amount)`, `printStatement()` with date, amount and running balance, newest
first. The kata is about **design**: value objects, injected clock, separating storage from formatting.

```java
record Transaction(LocalDate date, BigDecimal amount) {}

class Account {
    private final List<Transaction> transactions = new ArrayList<>();
    private final Clock clock;                       // injected: tests control "today"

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

**What they watch:** `BigDecimal` (never `double`) for money; an injected `Clock` instead of `LocalDate.now()`;
validation of negative amounts and overdraft; an outside-in acceptance test first, then unit tests.

### Other katas worth knowing

| Kata | What it trains |
|---|---|
| Prime factors | Tiny TDD steps where the algorithm "emerges" from tests |
| Word wrap | Choosing the next test so the code doesn't take a giant leap |
| Mars Rover | Commands, state machine, value objects (`Position`, `Direction`) |
| Tennis (refactoring) | Turning a tangled score function into readable code |
| Parking lot / vending machine | OOP design under evolving requirements |
| Mastermind | Counting exact and misplaced matches (hashing) |
| LRU cache | `LinkedHashMap(accessOrder=true)` + `removeEldestEntry`, or map + doubly linked list |
