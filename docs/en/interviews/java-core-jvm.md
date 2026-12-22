# Java Core & JVM

This module is ordered as a **learning path**: start at the top if you are new, jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the expert / internals question (🔴).

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario, `R` = question reported from real interviews.

## 🧭 Study path

Follow the topics in this order; each one builds on the previous.

1. [Java & the JVM: the big picture](#topic-big-picture) — Q1–Q2
2. [Language basics: types, operators, arrays](#topic-language-basics) — Q3–Q8
3. [Strings & text](#topic-strings) — Q9–Q13
4. [Object-oriented programming](#topic-oop) — Q14–Q27
5. [Exceptions & resources](#topic-exceptions) — Q28–Q34
6. [Generics](#topic-generics) — Q35–Q37
7. [Collections](#topic-collections) — Q38–Q48
8. [Modern Java: lambdas, streams, records](#topic-modern-java) — Q49–Q57
9. [Money, dates & files](#topic-money-time-io) — Q58–Q61
10. [Annotations & reflection](#topic-annotations-reflection) — Q62–Q63
11. [Concurrency](#topic-concurrency) — Q64–Q81
12. [JVM memory & garbage collection](#topic-memory-gc) — Q82–Q87
13. [JVM internals & performance](#topic-jvm-internals) — Q88–Q95
14. [Build tools: Maven & Gradle](#topic-build-tools) — Q96–Q99

## 📘 Core topics (beginner → expert)

### 1. Java & the JVM: the big picture {#topic-big-picture}

**Think of it like this:** you write a recipe in English (source code); `javac` translates it to a universal shorthand (bytecode); every kitchen (JVM) has a cook that reads the shorthand and cooks with the local stove. That is why Java runs everywhere.

```bash
javac Hello.java && java Hello     # compile, then run
```

#### Q1. 🟢 How does a Java program go from source code to running on a machine? {#source-to-running-javac-bytecode-jvm}
**Answer:** Three steps. (1) `javac` compiles your `.java` files into **bytecode** (`.class` files): a compact, portable
instruction set that is *not* tied to any CPU. (2) The **JVM** loads those classes (class loader), checks them
(verifier), and starts executing them: first an **interpreter** reads the bytecode instruction by instruction. (3) The
**JIT compiler** spots the "hot" methods (called thousands of times) and compiles them to native machine code at
runtime, so long-running programs get fast. That is why the same `.jar` runs on Linux, macOS and Windows ("write once,
run anywhere"): only the JVM is platform-specific, the bytecode is not.

**Example:**

```java
// Hello.java
public class Hello {
    public static void main(String[] args) { System.out.println("Hello"); }
}
```

```bash
javac Hello.java        # -> Hello.class (bytecode)
javap -c Hello          # read the bytecode: getstatic, ldc, invokevirtual ...
java Hello              # JVM loads Hello.class, interprets it, JIT-compiles hot code
java Hello.java         # Java 11+: compile in memory and run in one step
```

**Why it matters:** "JDK = tools to build (`javac`, `jar`, `jcmd`) + JRE; JRE = JVM + standard library; JVM = the engine
that runs bytecode". Kotlin, Scala and Groovy also compile to bytecode, which is why they run on the same JVM.

#### Q2. 🟢 What are the Java LTS versions and their headline features, and what is the difference between JDK, JRE and JVM? {#java-lts-versions-features-jdk-jre-jvm}
**Answer:** **LTS**: 8 (lambdas, streams, `Optional`, `java.time`, `default` methods); 11 (`HttpClient`, `var` in lambdas, `String.isBlank`/`strip`/`lines`, launching a `.java` file directly, removal of the Java EE modules); 17 (records, `sealed` classes, pattern matching for `instanceof`, text blocks, `switch` expressions); 21 (virtual threads, pattern matching in `switch`, record patterns, sequenced collections, generational ZGC); 25 (instance `main` methods and compact source files, `import module`, statements before `super(...)` in constructors, scoped values, compact object headers). **Cadence**: a release every 6 months (March and September), an LTS every 2 years since Java 17; companies move from LTS to LTS. **JVM**: runs the bytecode; **JRE** = JVM + standard libraries; **JDK** = JRE + tools (`javac`, `jar`, `jcmd`, `jfr`…). Since Java 11 Oracle no longer ships a separate JRE: you build a minimal runtime with `jlink`. **OpenJDK vs Oracle JDK**: same source code; OpenJDK is the reference implementation, and Temurin (Eclipse Adoptium), Corretto (Amazon) or Zulu (Azul) are free builds with long support, whereas the Oracle JDK requires a paid licence in production for some versions. **JCP and JEP**: the JCP evolves the specifications; a JEP describes a specific OpenJDK change (JEP 444 for virtual threads).

**Example:**

```java
// Java 8: lambdas, streams, Optional, java.time
List<String> desks = trades.stream()
        .filter(t -> t.notional().signum() > 0)
        .map(Trade::desk).distinct().collect(Collectors.toList());
LocalDate valueDate = LocalDate.of(2026, 10, 29).plusDays(2);   // immutable and thread-safe, unlike Date

// Java 11: HttpClient, new String methods
HttpClient http = HttpClient.newHttpClient();
HttpResponse<String> resp = http.send(
        HttpRequest.newBuilder(URI.create("https://api.example.com/rates")).build(),
        HttpResponse.BodyHandlers.ofString());
"  ".isBlank();                        // true; and "a\nb".lines(), " x ".strip()
// $ java Hello.java                   → runs a source file without going through javac

// Java 17: records, sealed, pattern matching for instanceof, switch expression
if (obj instanceof Trade t && t.notional().signum() > 0) { /* t already typed */ }
String label = switch (day) { case SATURDAY, SUNDAY -> "weekend"; default -> "weekday"; };

// Java 21: virtual threads, pattern matching in switch, sequenced collections
Thread.startVirtualThread(() -> System.out.println("hello"));
List<String> l = List.of("a", "b", "c");
l.getFirst(); l.getLast(); l.reversed();   // SequencedCollection: finally a common API

// Java 25: compact source file and instance main (the whole file)
void main() {
    IO.println("Hello");                   // no class, no static, no String[] args
}
```

Minimal runtime with `jlink`:

```bash
jdeps --print-module-deps app.jar                      # → java.base,java.net.http,java.sql
jlink --add-modules java.base,java.net.http,java.sql \
      --strip-debug --no-header-files --no-man-pages --output runtime
./runtime/bin/java -jar app.jar                        # an image of a few tens of MB instead of a full JDK
```


**Advantages of an LTS:**
- **Security**: quarterly patches for years (free builds from Temurin, Corretto, Zulu).
- **Ecosystem**: frameworks, application servers and tools are certified on LTS releases (Spring Boot, Hibernate, APM
  agents).
- **Fewer migrations**: one every 2 years instead of every 6 months, which matters when each upgrade goes through
  approval.
- **Stability**: an LTS bundles the finalized features of the previous releases; *preview* features stay disabled by
  default.

**What Java 25 (September 2025) brings compared to 21.** Features finalized in 22 to 25:

| Feature | JEP | Benefit |
|---|---|---|
| Unnamed variables `_` | 456 (22) | ignore an unused parameter or exception |
| Foreign Function & Memory API | 454 (22) | call native code without JNI |
| Stream gatherers | 485 (24) | custom intermediate operations (windows, groupings) |
| Virtual threads without pinning on `synchronized` | 491 (24) | no need to replace `synchronized` with `ReentrantLock` |
| Scoped values | 506 (25) | replaces `ThreadLocal`, suited to virtual threads |
| `import module` | 511 (25) | import all packages of a module in one line |
| Compact source files, instance `main` | 512 (25) | scripts and learning without boilerplate |
| Statements before `super(...)` | 513 (25) | validate arguments before calling the parent constructor |
| Compact object headers | 519 (25) | header from 12 to 8 bytes: less heap, better locality |
| AOT cache (ergonomics, profiling) | 514, 515 (25) | faster startup and warm-up |
| Generational Shenandoah | 521 (25) | more efficient low-latency GC |

**Java 22–25 example:**

```java
// Unnamed variables (22)
try { Integer.parseInt(s); } catch (NumberFormatException _) { return false; }
switch (payment) {
    case Card _, Cash _ -> handleSimple();
    case Transfer t -> handleTransfer(t);
}

// Stream gatherers (24)
Stream.of(1, 2, 3, 4, 5).gather(Gatherers.windowFixed(2)).toList();   // [[1, 2], [3, 4], [5]]

// Statements before super(...) (25)
class Trade extends Entity {
    Trade(String id, Instant createdAt) {
        if (id.isBlank()) throw new IllegalArgumentException("empty id");   // forbidden before Java 25
        super(createdAt);
    }
}

// Scoped values (25): an immutable context, visible in the whole call stack, released on exit
static final ScopedValue<String> USER = ScopedValue.newInstance();
ScopedValue.where(USER, "u123").run(() -> paymentService.handle());   // USER.get() inside handle()

// import module (25)
import module java.base;              // java.util, java.io, java.time... in one line
```

```bash
# Compact headers: must be enabled explicitly in 25
java -XX:+UseCompactObjectHeaders -jar app.jar
```

**Still preview in 25** (do not present as finalized): structured concurrency, primitive type patterns, *stable values*.

**To say in conclusion:** "Going from 21 to 25 is a free gain in memory and startup, virtual threads finally usable
with existing `synchronized` code, and several more years of support."

### 2. Language basics: types, operators, arrays {#topic-language-basics}

**Think of it like this:** a primitive is a number written on a sticky note you hand over; an object is a house address you hand over. Copies of the address still lead to the same house.

```java
int age = 30;            // primitive: the value itself
String name = "Alice";   // reference: points to a String object
```

#### Q3. 🟢 What are the primitive types, how do they differ from wrapper types, and what are casting and overflow? {#primitives-wrappers-casting-overflow}
**Answer:** Java has 8 primitives: `byte` (8 bits), `short` (16), `int` (32), `long` (64), `float` (32), `double` (64),
`char` (16, one UTF-16 unit) and `boolean`. They live directly in the variable (stack or inside an object), are never
`null`, and are fast. Each has a **wrapper** class (`Integer`, `Long`, `Double`, `Boolean`...) that is a real object:
needed for generics (`List<Integer>`, never `List<int>`), can be `null`, but costs memory and allocation. Fields default
to `0`/`false`/`null`; **local variables have no default** and must be assigned before use. Widening (`int` → `long`) is
automatic; **narrowing** (`long` → `int`) needs an explicit cast and can silently lose data. Arithmetic never throws on
overflow: `Integer.MAX_VALUE + 1` wraps to `Integer.MIN_VALUE`.

**Example:**

```java
int big = Integer.MAX_VALUE;          // 2_147_483_647
System.out.println(big + 1);          // -2147483648  (silent overflow)
Math.addExact(big, 1);                // throws ArithmeticException: use it for money-like counters

long total = 3_000_000_000L;          // L suffix: otherwise it is an int literal and does not compile
int small = (int) total;              // -1294967296: the cast keeps only the low 32 bits
System.out.println(7 / 2);            // 3   (integer division)
System.out.println(7 / 2.0);          // 3.5
System.out.println((byte) 200);       // -56

int count;                            // local variable: no default value
// System.out.println(count);         // compile error: might not have been initialized
```

**Why it's a trap:** integer division and overflow produce wrong results with no error. Use `long` for ids and
cumulative counters, `Math.*Exact` where overflow must fail loudly, and `BigDecimal` for money (see the money question
below).

#### Q4. 🟡 What's the autoboxing `==` trap with `Integer`? {#autoboxing-trap-integer}
**Answer:** The JVM caches boxed `Integer` values from -128 to 127 (`Integer.valueOf`'s internal
cache, populated at class-init time and guaranteed by the JLS, not just an implementation detail
you can't rely on), so `Integer a = 100; Integer b = 100; a == b` is `true` — both point at the
same cached object, per spec — while the identical code with `200` instead of `100` is `false`,
because values outside the cache range allocate a fresh object each time. This is a classic
interview trap precisely because it "works" in small examples and fails silently in production
once real data exceeds 127 — test fixtures and demo data are disproportionately likely to use
small numbers (ids, quantities, scores in a unit test), which is exactly why this bug survives
code review and passes tests before breaking in production with real values. The fix is
unconditional: use `.equals()` (or unbox to `int` and compare primitives) for boxed-type
comparison, never `==` — there's no threshold above which `==` becomes "safe enough."

**Example:**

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

**Why it's a trap:** it's one of the few Java bugs that is *specified* behavior, not a JVM
quirk — the JLS explicitly requires caching -128..127, which means relying on `==` "working" in
that range isn't even undefined behavior you got lucky with; it's guaranteed to keep working
right up until a real value crosses the boundary.

#### Q5. 🟢 Is Java pass-by-value or pass-by-reference? {#java-pass-by-value-or-reference}
**Answer:** Always **pass-by-value**. For a primitive, the method receives a copy of the value. For an object, the method
receives a copy of the **reference** (the "address"): both the caller's variable and the parameter point to the same
object. So the method **can mutate the object** it was given (`list.add(...)`), but **cannot make the caller's variable
point to another object** (`list = new ArrayList<>()` only changes the local copy of the reference).

**Example:**

```java
static void rename(User u)  { u.setName("Bob"); }          // mutates the shared object: caller sees it
static void replace(User u) { u = new User("Carol"); }     // rebinds the local copy only: caller does not see it
static void inc(int n)      { n++; }                        // changes a copy: caller's int is untouched

User user = new User("Alice");
rename(user);   System.out.println(user.getName());  // Bob
replace(user);  System.out.println(user.getName());  // Bob (still)
```

**Why it matters:** mutating an argument is a hidden side effect. Prefer returning a new value or passing immutable
objects (records, `List.copyOf`). This is also why a `swap(a, b)` method cannot work on two `int`s or two `String`s.

#### Q6. 🟢 What operators and control-flow statements should every Java developer master, and what traps hide in them? {#operators-control-flow-loops-ternary}
**Answer:** Arithmetic (`+ - * / %`), comparison (`== != < >`), logical (`&& || !`, which **short-circuit**: the right side
is skipped when the left decides the result), bitwise (`& | ^ ~ << >>`), assignment (`+=`, `++`) and the ternary
`cond ? a : b`. Control flow: `if/else`, `switch` (prefer the modern arrow form that has no fall-through), `for`,
enhanced `for (T x : iterable)`, `while`, `do/while`, and `break`/`continue` (optionally with a label to leave nested
loops). Traps: `=` vs `==`; `i++` (use then increment) vs `++i`; `%` keeps the sign of the dividend (`-7 % 3 == -1`);
`&` on booleans does **not** short-circuit; a ternary mixing `int` and `Integer` can unbox a `null` and throw an NPE.

**Example:**

```java
String user = null;
if (user != null && user.length() > 3) { /* safe: && short-circuits, no NPE */ }

String label = age >= 18 ? "adult" : "minor";

String size = switch (items.size()) {          // arrow form: no break, no fall-through, returns a value
    case 0 -> "empty";
    case 1, 2, 3 -> "small";
    default -> "large";
};

outer:
for (int row = 0; row < grid.length; row++)
    for (int col = 0; col < grid[row].length; col++)
        if (grid[row][col] == target) { System.out.println(row + "," + col); break outer; }

Integer maybe = null;
int x = flag ? maybe : 0;     // NPE: the ternary unboxes `maybe` to int
```

#### Q7. 🟢 How do arrays work, what does `java.util.Arrays` give you, and what are varargs? {#arrays-arrays-class-varargs}
**Answer:** An array is a fixed-size, zero-indexed block of same-typed elements; it is an object (has `.length`, lives on
the heap) and its size can never change. Elements get default values (`0`, `false`, `null`). Out-of-range access throws
`ArrayIndexOutOfBoundsException`. Printing an array directly shows a useless `[I@1b6d3586`; use `Arrays.toString`
(`deepToString` for 2D). `Arrays` also provides `sort`, `binarySearch` (sorted input only), `fill`, `copyOf`, `equals`
(content) and `asList` (a fixed-size **view** over the array: you can `set` but not `add`). Need to grow? Use
`ArrayList`. **Varargs** (`String... names`) let a caller pass zero or more arguments; inside the method it is just an
array, and it must be the last parameter.

**Example:**

```java
int[] scores = {90, 72, 85};
Arrays.sort(scores);                              // [72, 85, 90]
System.out.println(Arrays.toString(scores));
int[] copy = Arrays.copyOf(scores, 5);            // [72, 85, 90, 0, 0]
System.out.println(scores.equals(copy));          // false: identity! use Arrays.equals(a, b)

List<String> fixed = Arrays.asList("a", "b");
fixed.add("c");                                   // UnsupportedOperationException

static int sum(int... nums) { int s = 0; for (int n : nums) s += n; return s; }
sum();            // 0
sum(1, 2, 3);     // 6
```

**Why it's a trap:** arrays are covariant (`Object[] o = new String[1]; o[0] = 1;` compiles and fails at runtime with
`ArrayStoreException`), and `array.equals` / `array.hashCode` use identity. In application code prefer `List`.

#### Q8. 🟢 What are `var`, Java naming conventions, and how do packages and imports work? {#var-naming-conventions-packages-imports}
**Answer:** `var` (Java 10) lets the compiler **infer a local variable's type** from the right-hand side; the variable
is still statically typed. It only works for locals with an initializer, never for fields, parameters or return types.
Use it when the type is obvious from the line (`var users = new ArrayList<User>()`), avoid it when it hides information
(`var x = compute()`). Conventions: classes/records/enums `PascalCase`, methods and variables `camelCase`, constants
`UPPER_SNAKE_CASE`, packages all-lowercase reversed-domain (`com.acme.orders`). A **package** groups classes and gives
them a namespace; `import` just saves typing the full name (it does not load anything). `java.lang.*` is imported
automatically; `static import` brings in static members; two classes with the same simple name (`java.util.Date` vs
`java.sql.Date`) need the fully-qualified name for one of them.

**Example:**

```java
package com.acme.orders;                       // file must live in com/acme/orders/

import java.time.LocalDate;
import java.util.*;
import static java.lang.Math.max;

public class OrderService {
    private static final int MAX_RETRIES = 3;  // constant: UPPER_SNAKE_CASE

    void run() {
        var orders = new ArrayList<String>();  // inferred: ArrayList<String>
        var today = LocalDate.now();           // obvious from the right-hand side
        int best = max(3, 7);
        java.sql.Date legacy = null;           // fully-qualified: java.util.* already brought Date in
    }
}
```

### 3. Strings & text {#topic-strings}

**Think of it like this:** a `String` is a printed page: you cannot edit it, you can only print a new page. A `StringBuilder` is a whiteboard: you edit freely, then copy the result once.

```java
String s = "hello".toUpperCase();   // new String; "hello" is untouched
```

#### Q9. 🟡 Why is `String` immutable, and what is the string pool? {#string-immutable-string-pool}
**Answer:** Once created, a `String`'s backing character storage is never mutated — every
"modifying" method (`concat`, `substring`, `replace`) returns a new `String`. This buys thread
safety without synchronization (safe to share across threads), lets `String` be safely used as a
`HashMap` key (its hash can be cached, computed once and stored in the object — see [Q45](#happens-inside-hashmap-put-get)'s
performance discussion), and enables the **string pool** — literal strings (and interned strings)
are deduplicated in a shared pool, so `"abc" == "abc"` is `true` (same pooled reference) while
`new String("abc") == "abc"` is `false` (a distinct heap object bypasses the pool unless you call
`.intern()`). One historical nuance worth knowing: before Java 7, the string pool lived in
PermGen, a fixed-size metadata region — calling `.intern()` on many unique runtime strings (e.g.
interning every parsed token from user input) could exhaust PermGen and crash the JVM with
`OutOfMemoryError: PermGen space`. Since Java 7 the pool moved to the regular heap, so the same
misuse today just bloats heap usage instead of hitting a hard, separate ceiling — it's a smaller
problem than it used to be, but "interning every string I see" is still a bad habit that defeats
the pool's purpose of deduplicating a *bounded* set of recurring literals.

**Example:**

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

System.out.println(a == b);           // true  — both resolve to the same pooled literal
System.out.println(a == c);           // false — c is a distinct heap object
System.out.println(a == c.intern());  // true  — intern() returns the pooled reference
```

**Why it's a trap:** candidates often say "strings are pooled" as a blanket statement without
the `new String(...)` caveat — an interviewer will immediately follow up with exactly that line
to see if the distinction is actually understood, not memorized as one fact.

**Pool details:** `String d = "hel" + "lo";` is a compile-time constant, so `a == d` is `true`, whereas
`String part = "hel"; a == part + "lo"` is `false` (runtime concatenation, so a new object). `new String("hello")`
creates 1 or 2 objects: the heap one, plus the `"hello"` literal in the pool if it is not there yet.

#### Q10. 🟢 What is the difference between `==` and `.equals()`? {#double-equals-vs-equals}
**Answer:** `==` compares what the variables *hold*: for primitives that is the value, for references it is the
object's identity (are both variables pointing at the very same object in the heap?). `.equals()` is a method that asks
the object whether it considers itself *logically* equal to another one. `Object.equals()` defaults to `==`, so a class
that does not override it gets identity semantics; `String`, the wrapper types, `List`, `Set`, `LocalDate` and records
override it to compare content. Rule of thumb: use `==` for primitives, enums and `null` checks; use `.equals()` (or
`Objects.equals(a, b)` when `a` may be `null`) for everything else. Always put the known non-null operand on the left
(`"PAID".equals(status)`) or use `Objects.equals` to avoid a `NullPointerException`.

**Example:**

```java
String a = new String("rdv");
String b = new String("rdv");
System.out.println(a == b);        // false: two different objects
System.out.println(a.equals(b));   // true: same characters
System.out.println(a == "rdv");    // false: "rdv" literal lives in the string pool
System.out.println(a.intern() == "rdv"); // true, but don't build logic on it

record Slot(String doctorId, LocalDateTime start) {}
new Slot("d1", t).equals(new Slot("d1", t)); // true: records generate equals on all components
```

**Why it's a trap:** string literals are pooled, so `"a" == "a"` is `true` and a quick test makes `==` look correct, until a
value comes from user input, a database or `new String(...)` and the comparison silently fails in production. The same
happens with boxed numbers (see [Java Q4](java-core-jvm.md#autoboxing-trap-integer)). And overriding `equals` without `hashCode` breaks
hash-based collections (see [Java Q27](java-core-jvm.md#equals-hashcode-contract-breaks-override)).

#### Q11. 🟢 When do you use `StringBuilder` instead of `+`, and what is `StringBuffer`? {#stringbuilder-vs-string-concat-stringbuffer}
**Answer:** `String` is immutable, so every `+` creates a new string. One `a + b` is fine (the compiler optimizes it), but
**in a loop** each iteration copies everything built so far: `O(n²)`. `StringBuilder` is a mutable buffer: `append` in
place, then `toString()` once. `StringBuffer` is the old synchronized version (thread-safe, slower); nobody shares a
builder between threads, so use `StringBuilder`. For joining collections, `String.join(", ", list)` or
`Collectors.joining` is even simpler.

**Example:**

```java
// Slow: new String each iteration
String csv = "";
for (String id : ids) csv += id + ",";

// Fast
StringBuilder sb = new StringBuilder();
for (String id : ids) sb.append(id).append(',');
if (sb.length() > 0) sb.setLength(sb.length() - 1);   // drop the trailing comma
String result = sb.toString();

String joined = String.join(",", ids);                // simplest for this case
```

**Why it matters:** with 100,000 ids, the `+=` version can take seconds and allocate gigabytes of garbage; the builder
takes milliseconds.

#### Q12. 🟢 How do you format strings and use regular expressions in Java? {#string-format-text-blocks-regex}
**Answer:** For formatting use `String.format("%s paid %.2f EUR", name, amount)` or `"...".formatted(args)` (`%s` string,
`%d` integer, `%.2f` two decimals, `%n` newline). **Text blocks** (`"""`, Java 15) hold multi-line text such as JSON or
SQL without escapes. For regex, `Pattern.compile` once (it is costly) and reuse the `Pattern`; `Matcher.matches()` tests
the **whole** string, `find()` looks for a match anywhere, and groups `(...)` extract parts; named groups
`(?<year>\d{4})` read better. Useful helpers: `split`, `replaceAll`, `strip`, `isBlank`, `repeat`, `lines`.

**Example:**

```java
String msg = "%s paid %.2f EUR".formatted("Alice", 12.5);     // Alice paid 12.50 EUR

String json = """
    {"user": "%s", "active": true}
    """.formatted("alice");

private static final Pattern ORDER_ID = Pattern.compile("ORD-(?<year>\\d{4})-(?<seq>\\d+)");  // compile once

Matcher m = ORDER_ID.matcher("ORD-2025-0042");
if (m.matches()) {
    System.out.println(m.group("year"));   // 2025
    System.out.println(m.group("seq"));    // 0042
}
"a1b22c333".replaceAll("\\d+", "#");       // a#b#c#
```

**Why it's a trap:** `String.matches(regex)` recompiles the pattern at every call, and a badly written pattern
(`(a+)+$`) can backtrack catastrophically on crafted input (ReDoS). Never run user-supplied regex on large inputs.

#### Q13. 🟡 What bugs do charsets, encodings and `Locale` cause, and how do you avoid them? {#charset-utf8-locale-traps}
**Answer:** A `String` holds characters; bytes only appear when you read/write a file, socket or HTTP body, and **an
encoding must convert between them**. Since Java 18 the default charset is UTF-8, but older JDKs used the OS default
(`windows-1252` on many Windows machines), so the same code produced different bytes on different servers. Always name
the charset explicitly (`StandardCharsets.UTF_8`). Also, `char`/`length()` count UTF-16 *units*, so an emoji has length 2:
use `codePointCount` for real characters. **`Locale`** changes number/date/case formatting: `String.format("%.2f", 1.5)`
prints `1,50` on a French machine, and `"TITLE".toLowerCase()` in a Turkish locale turns `I` into dotless `ı`.

**Example:**

```java
byte[] bytes = "café".getBytes(StandardCharsets.UTF_8);      // 5 bytes: é takes 2
String back = new String(bytes, StandardCharsets.UTF_8);    // "café"
String broken = new String(bytes, StandardCharsets.ISO_8859_1); // "cafÃ©": classic mojibake

"😀".length();                         // 2 (UTF-16 surrogate pair)
"😀".codePointCount(0, 2);             // 1

String.format(Locale.ROOT, "%.2f", 1.5);   // always "1.50": use for logs, CSV, JSON
"TITLE".toLowerCase(Locale.ROOT);          // "title" in any locale
```

**Why it matters:** "works on my machine, garbled on the server" and `1,50` inside a JSON payload are both
locale/charset bugs. Pass `Locale.ROOT` (machine-readable output) or `Locale.FRANCE` (user-facing output) explicitly.

### 4. Object-oriented programming {#topic-oop}

**Think of it like this:** a class is a cookie cutter, objects are the cookies. Inheritance says "is a" (a Dog is an Animal); composition says "has a" (a Car has an Engine), and "has a" is usually the safer choice.

```java
class Dog extends Animal { }               // is-a
class Car { private final Engine engine; } // has-a
```

#### Q14. 🟢 What are a class, an object and a constructor, and in what order does Java initialize an object? {#class-object-constructor-init-order}
**Answer:** A **class** is the blueprint (fields + methods); an **object** is one instance created with `new`. A
**constructor** has the class name, no return type, and sets up the new object; if you write none, the compiler adds a
no-arg default one (and removes it as soon as you write any constructor). `this(...)` calls another constructor of the
same class, `super(...)` calls the parent's constructor and must be the first statement. Initialization order for
`new Child()`: parent static init → child static init (once per class) → then per instance: parent fields/initializer
blocks → parent constructor → child fields/initializer blocks → child constructor.

**Example:**

```java
class Account {
    private final String id;
    private long balanceCents;

    Account(String id) { this(id, 0); }                      // chain to the main constructor
    Account(String id, long initial) {
        this.id = Objects.requireNonNull(id);                // validate at construction: no half-built object
        this.balanceCents = initial;
    }
}

class Parent { Parent() { System.out.println("1 parent ctor"); } }
class Child extends Parent {
    private String name = "child";                           // runs after Parent()
    Child() { super(); System.out.println("2 child ctor, name=" + name); }
}
new Child();
```

**Why it matters:** a field is not yet initialized while the parent constructor runs, which is the trap behind "constructor
calls an overridable method" (see the reported question on that topic). Prefer constructors that make invalid states
impossible over setters.

#### Q15. 🟢 What are the four pillars of OOP? {#four-pillars-oop}
**Answer:** **Encapsulation** (state is only changed through methods that validate), **abstraction** (the contract, not
the how), **inheritance** (common code is written once) and **polymorphism** (one call, the implementation is chosen at
runtime). In an interview, give a code example for each.

**Example:**

```java
interface PaymentMethod {                         // abstraction: the contract, not the how
    BigDecimal fee(BigDecimal amount);
}

final class Account {                             // encapsulation: state changes only through methods that validate
    private BigDecimal balance = BigDecimal.ZERO;
    void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) throw new IllegalArgumentException("amount <= 0");
        balance = balance.add(amount);
    }
    BigDecimal balance() { return balance; }
}

abstract class Card implements PaymentMethod {    // inheritance: common code is written once
    protected abstract BigDecimal rate();
    public BigDecimal fee(BigDecimal amount) { return amount.multiply(rate()); }
}
class Visa extends Card { protected BigDecimal rate() { return new BigDecimal("0.015"); } }
class Amex extends Card { protected BigDecimal rate() { return new BigDecimal("0.025"); } }

// polymorphism: one call, the implementation is chosen at runtime
for (PaymentMethod p : List.of(new Visa(), new Amex())) System.out.println(p.fee(amount));
```

**Why it's a trap:** encapsulation is not just getters/setters. A public setter on `balance` ruins the invariant.

#### Q16. 🟢 Overloading vs overriding: what is the difference? {#overloading-vs-overriding}
**Answer:** **Overloading** is resolved at **compile time**, from the signature and the **static** type of the
arguments. **Overriding** is resolved at **runtime** (dynamic dispatch), from the **actual** type of the object. Around
it: `@Override` makes the compiler check the override, the return type can be covariant, and a `static` method is
**hidden**, not overridden.

**Example:**

```java
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }           // overload: different signature
    static String kind() { return "Printer"; }
    Number value() { return 1; }
}
class ColorPrinter extends Printer {
    @Override void print(String s) { System.out.println("Color"); }  // override
    static String kind() { return "ColorPrinter"; }                  // hiding, not overriding
    @Override Integer value() { return 2; }                          // covariant return type
}

Printer p = new ColorPrinter();
Object o = "hi";
p.print(o);     // "Object": the overload is chosen at compile time, on the static type of o
p.print("hi");  // "Color":  the override is chosen at runtime, on the actual type of p
p.kind();       // "Printer": a static method depends on the declared type
```

#### Q17. 🟢 Interface vs abstract class — how do you choose? {#interface-abstract-class}
**Answer:** An **interface** defines a capability or contract a type promises (`Comparable`, `PaymentGateway`). A class
can implement many, and since Java 8 interfaces can carry `default` and `static` methods, but they hold no instance
state. An **abstract class** is a partial implementation shared by a family of closely related types: it can hold
fields, constructors and `protected` helpers, and a class can extend only one. Choose an interface by default, because
it keeps implementations free to extend something else and is easy to fake in tests. Use an abstract class when
subclasses genuinely share state and a fixed algorithm skeleton (Template Method), and keep the hierarchy shallow.
Since Java 17, a **sealed interface** with records is often better than either for a closed set of variants.

**Example:**

```java
public interface PaymentGateway {              // contract: many unrelated implementations
    PaymentResult charge(Money amount, CardToken card);
}

public abstract class BaseImporter {           // shared state + fixed skeleton
    protected final Clock clock;
    protected BaseImporter(Clock clock) { this.clock = clock; }
    public final ImportReport run(Path file) { var rows = parse(file); return store(validate(rows)); }
    protected abstract List<Row> parse(Path file);
    // validate() and store() shared by all importers
}
```

**Pitfall: conflicting `default` methods.** If a class implements two interfaces that provide the same `default` method,
it must override it and choose explicitly.

```java
interface Entity    { default String label() { return "entity"; } }
interface Auditable { default String label() { return "audited"; } }

class Account implements Entity, Auditable {
    @Override public String label() {
        return Auditable.super.label();      // explicit choice; without it: compile error
    }
}
```

#### Q18. 🟢 What are `default`, `static` and `private` methods in an interface, and why were they added? {#interface-default-static-private-methods}
**Answer:** Before Java 8 adding a method to an interface broke every implementer. A **`default` method** has a body that
implementers inherit (and may override), so libraries can evolve: `List.sort`, `Collection.removeIf`, `Map.getOrDefault`
were all added this way. A **`static` method** is a utility that lives with the interface (`List.of`, `Comparator.comparing`)
and is not inherited. A **`private` method** (Java 9) shares code between default methods without exposing it. If two
interfaces provide the same default method, the class must override it and may pick one explicitly with
`Interface.super.method()` (the "diamond problem" solution). Interfaces still cannot hold instance state.

**Example:**

```java
interface Notifier {
    void send(String to, String body);                         // abstract: must implement

    default void sendAll(List<String> tos, String body) {      // default: free behaviour
        tos.forEach(t -> send(t, normalize(body)));
    }
    private String normalize(String s) { return s.strip(); }   // private helper, Java 9
    static Notifier noop() { return (to, body) -> {}; }        // static factory
}
```

#### Q19. 🟢 Composition or inheritance: which to choose? {#composition-vs-inheritance}
**Answer:** "Favor composition over inheritance". Inheritance expresses an "is-a" relationship and couples the subclass
to its parent's implementation; composition expresses "has-a" and only exposes what makes sense. JDK counter-example:
`Stack` extends `Vector` and exposes all its methods. See also
[Prefer composition over inheritance](../best-practices/java.md) for the `HashSet` example.

**Example:**

```java
// JDK counter-example: Stack extends Vector and exposes all its methods
Stack<Integer> s = new Stack<>();
s.push(1);
s.add(0, 99);   // inserts at the bottom of the stack: the LIFO invariant is broken

// Composition: only expose what makes sense
final class LifoStack<E> {
    private final Deque<E> items = new ArrayDeque<>();
    void push(E e) { items.push(e); }
    E pop() { return items.pop(); }
    boolean isEmpty() { return items.isEmpty(); }
}
```

#### Q20. 🟢 Coupling, cohesion and the Law of Demeter: what should you be able to say? {#coupling-cohesion-law-of-demeter}
**Answer:** Aim for **loose coupling** (few dependencies between classes) and **high cohesion** (a class groups what
changes together). The **Law of Demeter** ("only talk to your close friends") is the practical rule: do not walk through
an object's internal structure, ask the object that holds the information.

**Example:**

```java
// Tight coupling: the caller depends on the whole internal structure
String city = order.getCustomer().getAddress().getCity();

// Better: ask the object that holds the information
String city = order.shippingCity();
```

High cohesion: `Order` carries the rules about its own data (total, status), instead of leaving them in an
`OrderService`.

#### Q21. 🟢 How do access modifiers and packages support encapsulation in practice? {#access-modifiers-packages-support-encapsulation}
**Answer:** Four levels: `private` (the class only), package-private (no keyword: same package), `protected` (package
plus subclasses) and `public`. Use the **narrowest visibility that works**: fields private, helpers private or
package-private, and only the real API public. Package-private is underused: in a feature-based package layout
(`order/`, `payment/`), only the service facade and DTOs need to be public, and the repository and internal classes
stay package-private, so other packages can't bypass the service. For enforcement across modules, use JPMS
`exports` (see the expert section) or ArchUnit rules.

**The four levels in detail:**

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|:-:|:-:|:-:|:-:|
| `private` | yes | | | |
| *(default)* | yes | yes | | |
| `protected` | yes | yes | yes (via inheritance) | |
| `public` | yes | yes | yes | yes |

```java
package com.bank.core;

public class Account {
    private BigDecimal balance;        // Account only
    String branchCode;                 // the whole com.bank.core package
    protected void audit() { }         // package + subclasses, even elsewhere
    public BigDecimal balance() { return balance; }
}

package com.bank.savings;

class SavingsAccount extends Account {
    void close() {
        audit();                       // OK: inherited access through this
        // new Account().audit();      // error: other package, and not through inheritance
        // branchCode = "X";           // error: package-private
    }
}
```

**Pitfalls:**
- `protected` is **more open** than the default: it includes the whole package. Many candidates think "class +
  subclasses only".
- A top-level class can only be `public` or package-private. `private` and `protected` apply only to members and nested
  classes.
- An override cannot reduce visibility: a `public` method stays `public` in the subclass.
- Modules (Java 9+) add a level above: a `public` class in a non-exported package stays invisible outside the module.

**Real use:** everything `private` by default, then open up as needed. Package-private is ideal for implementation
classes and for testing without making everything `public`.

#### Q22. 🟢 What do `final` and `static` mean on a variable, a method and a class? {#final-static-variable-method-class}
**Answer:** `final` **variable**: assigned exactly once. For a reference, the reference can't change, but the object
it points to still can (`final List` is not an immutable list). `final` **method**: can't be overridden. `final`
**class**: can't be extended (`String`, records). `static` means the member belongs to the **class**, not an
instance: one copy shared by all instances, accessible without an object. `static final` with an immutable value is a
constant. Watch out for **mutable static state**: it is shared across threads and tests, survives between test
classes in the same JVM, and is a common source of leaks and flaky tests.

**Example:**

```java
final List<String> names = new ArrayList<>();
names.add("Ada");                 // fine: the list is mutable
// names = new ArrayList<>();     // compile error: the reference is final
static final List<String> ROLES = List.of("ADMIN", "USER");   // a real constant: immutable value
```

**`static` methods in detail:** a `static` method belongs to the class, not to an instance: it has neither `this` nor
`super`. So it cannot access instance fields and methods **directly**, but it can perfectly well use them **through an
object reference**. A formulation to avoid, because it is too strong: "a static method can only contain static
attributes and call static methods".

```java
class Counter {
    private int value;                 // instance member
    private static int created;        // class member

    static Counter create() {
        created++;                     // OK: static member
        // value++;                    // error: which object? there is no this
        Counter c = new Counter();
        c.value = 10;                  // OK: access through an explicit reference
        return c;
    }

    void inc() {
        value++;
        created++;                     // an instance method also sees static members
    }
}
```

**Pitfalls:**
- A `static` method is **not overridden** but **hidden**: the call depends on the declared type, not the actual type (see
  the `Printer.kind()` example in the overloading vs overriding question).
- `counter.create()` compiles (with a warning) but does call the class method: write `Counter.create()`.
- A mutable `static` field is global state shared between threads: avoid it, or protect it.

**Real use:** factories (`List.of`, `Optional.of`, `Money.of`), stateless utilities (`Math`, `Objects`, `Collections`),
`static final` constants.

#### Q23. 🟢 What is a `static` block, and when does it run? {#static-block-init-order}
**Answer:** A `static { ... }` block runs **exactly once**, when the class is initialized, i.e. on its first active use:
`new`, a call to a `static` method, a read of a non-constant `static` field, `Class.forName(...)`, or the initialization
of a subclass. It initializes `static` fields that need more than a single expression. Order to remember: **parent static
-> child static**, then on every `new`: **parent instance -> parent constructor -> child instance -> child constructor**.
Within one class, `static` fields and `static` blocks run in file order.

**Example:**

```java
class Parent {
    static { System.out.println("1. static Parent"); }
    { System.out.println("3. instance block Parent"); }
    Parent() { System.out.println("4. constructor Parent"); }
}

class Child extends Parent {
    static { System.out.println("2. static Child"); }
    { System.out.println("5. instance block Child"); }
    Child() { System.out.println("6. constructor Child"); }
}

new Child();   // 1, 2, 3, 4, 5, 6
new Child();   // 3, 4, 5, 6: static blocks never run again

class Rates {
    static final Map<String, BigDecimal> FX;
    static {
        Map<String, BigDecimal> m = new HashMap<>();
        m.put("USD", new BigDecimal("1.0850"));
        m.put("GBP", new BigDecimal("0.8420"));
        FX = Map.copyOf(m);            // immutable once published
    }
}
```

**Pitfalls:**
- If the block throws: `ExceptionInInitializerError` on first access, then `NoClassDefFoundError` on **every** later
  access. The class is unusable until restart (see [Java Q73](java-core-jvm.md#class-initialization-itself-deadlock-static)).
- Reading a compile-time constant (`static final String NAME = "x"`) does not trigger initialization: the compiler
  inlines the value.
- Initialization is thread-safe (JVM lock), which is what the Singleton *holder idiom* relies on. But two classes that
  initialize each other from two threads can deadlock.

**Real use:** loading a JDBC driver (historically `Class.forName`), filling a lookup table, registering plugins. Today
`Map.of(...)` or a Spring bean is often preferred.

#### Q24. 🟢 What are nested, inner, local and anonymous classes, and when do you use each? {#nested-inner-local-anonymous-classes}
**Answer:** A class declared inside another. **Static nested** class: just namespaced, no link to an outer instance
(`Map.Entry`, builders). **Inner** (non-static) class: each instance holds a hidden reference to its outer instance and
can read its fields; this hidden reference is a classic memory-leak source. **Local** class: declared inside a method.
**Anonymous** class: an unnamed one-off implementation of an interface or abstract class; today a lambda replaces it
when the type is a functional interface. Default to `static` nested; make a class inner only when it really needs the
outer instance.

**Example:**

```java
class Order {
    private final List<Line> lines = new ArrayList<>();

    static class Builder {                       // static nested: no Order instance needed
        Order build() { return new Order(); }
    }
    class Line {                                 // inner: captures Order.this
        int index() { return lines.indexOf(this); }
    }
}
Order.Builder b = new Order.Builder();
Order.Line l = new Order().new Line();           // needs an outer instance

Comparator<String> byLen = new Comparator<>() {  // anonymous
    @Override public int compare(String a, String c) { return Integer.compare(a.length(), c.length()); }
};
Comparator<String> byLen2 = Comparator.comparingInt(String::length);   // lambda replaces it
```

**Why it's a trap:** an inner/anonymous class created in a long-lived place (a listener, a cache) keeps the whole outer
object alive, so the outer object is never garbage-collected.

#### Q25. 🟢 What can a Java `enum` do beyond a list of constants? {#enums-fields-methods-enummap}
**Answer:** An enum is a class with a fixed set of instances. It can have fields, a constructor, methods, implement
interfaces, and even give each constant its own method body. It is type-safe (a `Status` parameter cannot receive an
arbitrary string), works in `switch`, comes with `values()`, `valueOf(String)` (throws on unknown names), `ordinal()`
and `name()`, and is a perfect singleton. `EnumMap`/`EnumSet` are array-backed and much faster than `HashMap`/`HashSet`
for enum keys. Compare enums with `==`. Do not persist `ordinal()` (reordering constants silently corrupts data); store
the name or an explicit code.

**Example:**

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

**Why it matters:** JPA `@Enumerated(EnumType.ORDINAL)` is the default and breaks the day someone inserts a constant in
the middle; use `EnumType.STRING`.

#### Q26. 🟢 What methods does every object inherit from `Object`, and which should you override? {#object-methods-tostring-clone-getclass}
**Answer:** `toString()` (default `Class@hash`, useless in logs: override it), `equals()` and `hashCode()` (override
together), `getClass()` (runtime type; final), `wait/notify/notifyAll` (thread coordination, final), `clone()` (protected)
and `finalize()` (deprecated for removal: never use it). **`clone()` is broken by design**: `Cloneable` is an empty marker
interface, `clone()` makes a shallow copy and throws a checked exception. Prefer a copy constructor, a static factory or a
record `with`-style method. Never put secrets (passwords, tokens) in `toString()`, since it ends up in logs.

**Example:**

```java
class Customer {
    private final String name; private final List<String> tags;
    Customer(String name, List<String> tags) { this.name = name; this.tags = List.copyOf(tags); }

    Customer(Customer other) { this(other.name, other.tags); }          // copy constructor: clear and safe

    @Override public String toString() { return "Customer[name=" + name + ", tags=" + tags + "]"; }
}
// Shallow-copy pitfall with clone() or a naive copy: both objects share the same inner list.
int[][] a = {{1}, {2}};
int[][] b = a.clone();
b[0][0] = 99;                 // a[0][0] is now 99 too: only the outer array was copied
```

**Why it matters:** with Lombok or records `toString`/`equals`/`hashCode` are generated, but you must still decide which
fields take part (exclude lazy JPA collections and sensitive data).

#### Q27. 🟢 What is the `equals`/`hashCode` contract, and what breaks if you override only one? {#equals-hashcode-contract-breaks-override}
**Answer:** If `a.equals(b)` is true, then `a.hashCode() == b.hashCode()` must also be true. Equal hash codes do not
imply equality (collisions are allowed). `equals` must be reflexive, symmetric, transitive, consistent and return false
for `null`. Override `equals` without `hashCode` and hash-based collections break: two "equal" objects land in
different buckets, so `set.contains(copy)` returns false and a `HashSet` accepts duplicates. Base both methods on the
same immutable fields. Records generate both for you from all components. For how this plays out inside `HashMap`, see
[Q45](#happens-inside-hashmap-put-get) and [Q46](#mutable-object-field-based-hashcode).

**Example:**

```java
class Email {
    private final String value;
    Email(String v) { value = v.toLowerCase(); }
    @Override public boolean equals(Object o) { return o instanceof Email e && value.equals(e.value); }
    // hashCode() missing!
}
Set<Email> set = new HashSet<>(List.of(new Email("a@x.io")));
set.contains(new Email("A@x.io"));   // false — different identity hash, wrong bucket
```

### 5. Exceptions & resources {#topic-exceptions}

**Think of it like this:** an exception is a fire alarm. You either handle it where you can really act (evacuate), or let it ring up to someone who can. Never just unplug the alarm (empty `catch`).

```java
try (var in = Files.newBufferedReader(path)) { /* auto-closed */ }
```

#### Q28. 🟢 Describe the exception hierarchy {#exception-hierarchy-error-vs-exception}
**Answer:** Everything starts at `Throwable`, which has two branches. `Error`: serious JVM problems, not to be caught.
`Exception`: problems the application can handle. Among `Exception`s, `RuntimeException` and its subclasses are
**unchecked** (the compiler enforces nothing); all the others are **checked** (you must catch them or declare them with
`throws`). Technically you can catch an `Error` (`catch (Throwable t)`), but it signals a JVM state you cannot reliably
recover from (`OutOfMemoryError`, `StackOverflowError`). The only tolerated exception: a top-level handler that logs and
then lets the thread or process die. In production: `-XX:+HeapDumpOnOutOfMemoryError` and a restart by the orchestrator.

```text
Throwable
├── Error                                   unchecked: do not catch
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

**What to say:**
- **Checked**: a foreseeable, recoverable failure outside the program's control (missing file, network). The compiler
  forces the caller to decide.
- **Unchecked**: a bug or violated contract (`null`, invalid argument). Fix it rather than catch it.
- In a Spring application, business errors are usually `RuntimeException`s: they cross layers and trigger the
  `@Transactional` rollback (which, by default, does **not** roll back on a checked exception, unless
  `@Transactional(rollbackFor = Exception.class)`).

**Example:**

```java
// Business exception: unchecked, with the context useful for diagnosis
class InsufficientFundsException extends RuntimeException {
    InsufficientFundsException(String accountId, BigDecimal requested) {
        super("Insufficient funds on " + accountId + " for " + requested);
    }
}

// Wrap without losing the cause
try {
    return Files.readString(path);
} catch (IOException e) {
    throw new UncheckedIOException("Cannot read: " + path, e);   // the cause is kept
}
```

**Pitfalls:**
- `ClassNotFoundException` (checked, dynamic loading by name) vs `NoClassDefFoundError` (an `Error`: class present at
  compile time but missing or broken at runtime).
- Never swallow an exception (`catch (Exception e) {}`) nor lose the cause (`throw new X(e.getMessage())` instead of
  `new X(msg, e)`).
- `catch (InterruptedException e)`: restore the status with `Thread.currentThread().interrupt()`.

See [Java Q29, checked vs unchecked](java-core-jvm.md#checked-unchecked-exceptions-design-trade).

#### Q29. 🟡 Checked vs unchecked exceptions — what's the actual design trade-off? {#checked-unchecked-exceptions-design-trade}
**Answer:** Checked exceptions (subclasses of `Exception` but not `RuntimeException`) must be
declared or caught — the compiler forces the caller to acknowledge a specific, recoverable
failure mode (e.g. `IOException`). Unchecked exceptions (`RuntimeException` and its subclasses)
need no declaration and typically signal programming errors (`NullPointerException`,
`IllegalArgumentException`) that callers shouldn't be expected to recover from locally. The
trade-off in practice: checked exceptions document and enforce handling of genuinely recoverable
conditions, but overused (or used for things a caller can't meaningfully recover from) they push
teams toward `catch (Exception e) {}` boilerplate that swallows the exception's whole value —
which is why most modern Java frameworks (Spring's `DataAccessException` hierarchy included)
deliberately favor unchecked exceptions and reserve checked ones for truly recoverable,
caller-actionable failures. A related trap worth naming explicitly: `catch (Exception e) {}`
(or worse, `catch (Throwable t) {}`) also silently swallows unchecked exceptions and even
`Error`s that were never meant to be caught at all, so the "just catch everything" instinct
doesn't just hide checked-exception boilerplate — it can hide a real bug or even mask an
`OutOfMemoryError` that should have crashed the process loudly.

**Example:**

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

**Why it's a trap:** the "solution" candidates reach for under interview pressure —
`catch (Exception e) {}` — is the exact anti-pattern the question is probing for; a senior answer
names why that's worse than either checked or unchecked exceptions done properly.

#### Q30. 🟢 How do you design your own exceptions, and what do `throw`, `throws` and exception chaining mean? {#custom-exceptions-throw-throws-cause}
**Answer:** `throw` raises an exception object now; `throws` in a method signature declares which *checked* exceptions it
may propagate. A custom exception extends `RuntimeException` (unchecked, the modern default) or `Exception` (checked,
only when the caller can realistically recover). Give it a meaningful name, context fields (the id that was missing) and
a constructor taking a **cause**. When you catch a low-level exception and throw a higher-level one, always pass the
original as the cause (**chaining**), otherwise the root stack trace is lost. Do not catch-and-ignore, and do not
catch-log-rethrow (the same error then appears 3 times in the logs).

**Example:**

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
        throw new DataAccessException("Cannot load order " + id, e);   // cause preserved: "Caused by: SQLException"
    }
}
```

#### Q31. 🟢 Does the order of `catch` blocks matter? {#catch-block-order-multi-catch}
**Answer:** Yes. `catch` blocks are tested **top to bottom** and only the **first** match runs. So go from the **most
specific to the most general**. If a parent `catch` comes before a child `catch`, the child is unreachable: that is a
**compile error**, not just a warning. Between unrelated types, order does not matter.

**Example:**

```java
try {
    String content = Files.readString(path);
    int qty = Integer.parseInt(content.trim());
} catch (NoSuchFileException e) {              // most specific first
    log.warn("File missing: {}", path);
} catch (IOException e) {                      // then its parent
    throw new UncheckedIOException(e);
} catch (NumberFormatException e) {            // unrelated to IOException: free position
    throw new IllegalArgumentException("Invalid quantity in " + path, e);
}

// Reversed:
// catch (IOException e) { ... }
// catch (NoSuchFileException e) { ... }       // error: exception NoSuchFileException has already been caught
```

**Multi-catch (Java 7).** Factors the handling of **unrelated** types.

```java
catch (NoSuchFileException | NumberFormatException e) { ... }   // OK
// catch (NoSuchFileException | IOException e)                   // error: types related by inheritance
// In a multi-catch, e is implicitly final
```

**Pitfalls:**
- `catch (Exception e)` first makes all following ones unreachable (compile error).
- `finally` runs after the chosen `catch`, whether or not the `catch` rethrows.
- The compiler also rejects a `catch` of a checked exception that the `try` block cannot throw (`catch (IOException e)`
  around code with no I/O).

#### Q32. 🟢 `final`, `finally`, `finalize`: what are the differences, and what does a method return with a `return` in both `try` and `finally`? {#final-finally-finalize-return-in-finally}
**Answer:** `final` is a **keyword**: variable assigned once, method that cannot be overridden, class that cannot be
extended. `finally` is a **block** always executed after `try`/`catch`, to release a resource (mostly replaced by
try-with-resources). `finalize()` is an `Object` **method** called by the GC before destruction, with no guarantee of
when or whether it runs; deprecated for removal since Java 18 (JEP 421), use try-with-resources or
`java.lang.ref.Cleaner`. `finally` does not run if the JVM stops: `System.exit()`, crash, `kill -9`.

**Example:**

```java
static int a() {
    try { return 1; }
    finally { System.out.println("finally"); }   // printed BEFORE the method returns 1
}

static int b() {
    int x = 1;
    try { return x; }                          // the value 1 is already evaluated and set aside
    finally { x = 2; }                         // no effect on the returned value: b() returns 1
}

static int c() {
    try { throw new IllegalStateException(); }
    finally { return 3; }                      // returns 3 and SWALLOWS the exception: never do this
}
```

#### Q33. 🟡 What does `try-with-resources` actually guarantee, and what interface does it rely on? {#try-resources-guarantee-interface-rely}
**Answer:** Any resource implementing `AutoCloseable` (or `Closeable`, which extends it and
narrows `close()` to throw only `IOException`) declared in the `try(...)` parentheses has its
`close()` called automatically when the block exits — normally or via exception — in **reverse**
declaration order, without needing a `finally` block. If both the try block and `close()` throw,
the try block's exception is the one propagated, and the `close()` exception is attached to it as
a **suppressed** exception (retrievable via `getSuppressed()`), rather than one silently masking
the other the way a hand-written `try/finally` often does — a hand-written version that calls
`close()` in `finally` and lets that call throw will lose the original exception entirely if
`close()` also throws, which is a real and common bug in code written before Java 7.

**Example:**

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

**Why it's a trap:** candidates get the "automatic close" part right but rarely know the
suppressed-exception mechanism, which is exactly the detail that matters when debugging a
production stack trace that has a "Suppressed:" section a reader skipped past.

#### Q34. 🟡 How should you log an exception properly? {#logging-exceptions-slf4j}
**Answer:** Use a logging facade (SLF4J) with one logger per class, never `System.out` or `e.printStackTrace()`.
Pass the exception as the **last argument** so the full stack trace is printed; `log.error("failed: " + e.getMessage())`
throws the stack trace away. Use `{}` placeholders instead of string concatenation (the message is built only if the
level is enabled). Log an exception **once**, at the layer that handles it (usually the edge: controller or consumer),
not at every layer it crosses. Pick levels deliberately: `ERROR` = needs a human, `WARN` = unexpected but handled,
`INFO` = business events, `DEBUG` = diagnostics. Never log secrets or full personal data.

**Example:**

```java
private static final Logger log = LoggerFactory.getLogger(PaymentService.class);

try {
    gateway.charge(orderId, amount);
} catch (GatewayTimeoutException e) {
    log.error("Charge failed for order {} amount {}", orderId, amount, e);   // e last: stack trace included
    throw new PaymentFailedException(orderId, e);                            // no extra log: handled upstream
}
log.debug("Computed price {}", () -> expensiveToString());                   // lazy supplier form
```

### 6. Generics {#topic-generics}

**Think of it like this:** a generic is a labelled box: `Box<Apple>` can only hold apples, and the compiler checks the label so you never open it to find a surprise.

```java
List<String> names = new ArrayList<>();   // names.add(42) does not compile
```

#### Q35. 🟢 What are generics, and how do you write a generic class or method? {#generics-basics-bounded-types}
**Answer:** Generics let a class or method work with a type chosen by the caller, checked at compile time, so no casts and
no `ClassCastException` at runtime: `List<String>` can only hold strings. Declare a type parameter in angle brackets:
`class Box<T>` or a generic method `static <T> T first(List<T> l)`. **Bounded** parameters restrict the type:
`<T extends Comparable<T>>` means "any type that can be compared with itself", so you may call `compareTo`. The diamond
`new ArrayList<>()` lets the compiler infer the type. Primitives are not allowed as type arguments (`List<int>` is
illegal: use `List<Integer>`).

**Example:**

```java
public class Pair<A, B> {
    private final A left; private final B right;
    public Pair(A left, B right) { this.left = left; this.right = right; }
    public A left() { return left; }
    public B right() { return right; }
}
Pair<String, Integer> p = new Pair<>("age", 30);
int age = p.right();                        // no cast

static <T extends Comparable<T>> T max(List<T> list) {
    T best = list.get(0);
    for (T t : list) if (t.compareTo(best) > 0) best = t;
    return best;
}
max(List.of(3, 9, 4));        // 9
max(List.of("b", "z", "a"));  // "z"
```

#### Q36. 🟡 What do `? extends` and `? super` mean, and how does PECS tell you which one to use? {#wildcards-extends-super-pecs}
**Answer:** `List<Dog>` is **not** a `List<Animal>` (generics are invariant), otherwise you could add a `Cat` to a list of
dogs. Wildcards restore flexibility. `List<? extends Animal>` = "a list of some subtype of Animal": you can **read**
`Animal`s from it but **not add** (you don't know the exact type). `List<? super Dog>` = "a list of Dog or any parent":
you can **add** `Dog`s but only read `Object`. **PECS**: *Producer Extends, Consumer Super*. If the parameter produces
values for you, use `extends`; if it consumes values you give it, use `super`. `List<?>` means "anything, read-only as
`Object`".

**Example:**

```java
// Source produces -> extends; destination consumes -> super
static <T> void copy(List<? extends T> src, List<? super T> dest) {
    for (T t : src) dest.add(t);
}
List<Integer> ints = List.of(1, 2);
List<Number> nums = new ArrayList<>();
copy(ints, nums);                       // works: Integer is a Number

static double sum(Collection<? extends Number> c) {   // accepts List<Integer>, Set<Double>...
    double s = 0; for (Number n : c) s += n.doubleValue(); return s;
}
```

**Why it matters:** this is how `Collections.copy`, `Comparator<? super T>` in `sort` and `Stream.map(Function<? super T, ? extends R>)`
are declared; reading JDK signatures becomes easy once PECS clicks.

#### Q37. 🟡 What is type erasure, and what does it actually break? {#type-erasure-break}
**Answer:** Generic type information (`List<String>` vs `List<Integer>`) exists only at compile
time for type-checking; the compiler erases it to raw types (`List`) with inserted casts, so at
runtime both are just `List`. This breaks: overloading two methods that differ only by generic
type parameter (`void f(List<String>)` and `void f(List<Integer>)` collide, same erasure);
creating a generic array (`new T[10]` doesn't compile, since the JVM needs a concrete component
type at the allocation site); and `instanceof` checks against a parameterized type
(`x instanceof List<String>` isn't allowed — only `x instanceof List<?>`). The concrete mechanism
the compiler uses to paper over one consequence of erasure is the **bridge method**: when a
subclass overrides a generic method with a more specific type
(`class IntBox extends Box<Integer> { void set(Integer v) { ... } }` overriding
`void set(T v)`), the compiler generates a synthetic bridge method `set(Object)` that casts and
delegates to `set(Integer)`, because at the bytecode level the erased superclass signature is
`set(Object)` and something has to satisfy it for polymorphism (virtual dispatch) to work
correctly. It's the same reason `List<String>.class` doesn't exist as a distinct object from
`List<Integer>.class` — there is exactly one `List.class` at runtime.

**Example:**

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

**Why it's a trap:** candidates can usually name that erasure "removes generic type info at
runtime" but few can explain the bridge-method mechanism that makes polymorphism still work
correctly despite that — it's the difference between reciting the term and understanding what
the compiler had to do about it.

### 7. Collections {#topic-collections}

**Think of it like this:** a `List` is a numbered queue of people (order, duplicates allowed); a `Set` is a guest list (no duplicates); a `Map` is a phone book (look up by name).

```java
Map<String, Integer> stock = new HashMap<>();
stock.merge("apple", 5, Integer::sum);
```

#### Q38. 🟢 `ArrayList` vs `LinkedList`, `HashMap` vs `TreeMap` vs `LinkedHashMap` — how do you choose a collection? {#arraylist-linkedlist-hashmap-treemap-linkedhashmap}
**Answer:** Default to **`ArrayList`**: contiguous memory, O(1) index access and fast iteration thanks to CPU caches.
`LinkedList` wins only in theory (O(1) insert at a known node); in practice reaching the node is O(n) and every node
is a separate object, so it is almost always slower. For a queue or stack use **`ArrayDeque`**. For maps: **`HashMap`**
for O(1) lookup with no order; **`LinkedHashMap`** to keep insertion order (or access order, for an LRU cache);
**`TreeMap`** for sorted keys and range queries (`headMap`, `ceilingKey`) in O(log n). Same logic for `HashSet`,
`LinkedHashSet`, `TreeSet`. For concurrency, use `ConcurrentHashMap`, not `Collections.synchronizedMap`. Prefer
`List.of`/`Map.of` for fixed, immutable data.

**Example:**

```java
Deque<Task> stack = new ArrayDeque<>();                    // not Stack, not LinkedList
NavigableMap<LocalDate, Rate> rates = new TreeMap<>();
Rate applicable = rates.floorEntry(invoiceDate).getValue(); // latest rate on or before the date
```

**Going further on the choice:** `HashSet` is a `HashMap` whose elements are the keys (shared dummy value). `Hashtable` is
the synchronized ancestor (every method locks the whole table) and rejects `null`: replace it with `ConcurrentHashMap`.

| Collection | Access / search | Add | Order | When to use |
|---|---|---|---|---|
| `ArrayList` | `get(i)` O(1), `contains` O(n) | end O(1) amortized, middle O(n) | insertion | the default list |
| `LinkedList` | `get(i)` O(n) | ends O(1) | insertion | almost never: `ArrayDeque` does better |
| `ArrayDeque` | ends O(1) | O(1) | insertion | stack or queue |
| `HashMap` / `HashSet` | O(1) average | O(1) | none | lookup by key |
| `LinkedHashMap` | O(1) | O(1) | insertion (or access: LRU cache) | predictable order |
| `TreeMap` / `TreeSet` | O(log n) | O(log n) | sorted | ranges: `floorKey`, `subMap`, `headMap` |
| `PriorityQueue` | `peek` O(1) | `offer`/`poll` O(log n) | heap | top K, scheduling |

Example of reasoning: "I need the last known rate at a given date" -> `TreeMap<LocalDate, BigDecimal>` then
`floorEntry(date)` in O(log n).

#### Q39. 🟢 What are the time complexities of the main collections, and how do you read Big-O? {#collections-big-o-complexity}
**Answer:** Big-O says how cost grows with the number of elements `n`: `O(1)` constant, `O(log n)` tiny growth, `O(n)`
linear, `O(n²)` explodes. For interviews, know this table (average case):

| Structure | get / contains | add | remove | Notes |
|---|---|---|---|---|
| `ArrayList` | `O(1)` by index, `O(n)` search | `O(1)` amortized at the end, `O(n)` in the middle | `O(n)` | array copy |
| `LinkedList` | `O(n)` | `O(1)` at the ends | `O(1)` if you hold the node | rarely the right choice |
| `HashMap` / `HashSet` | `O(1)` | `O(1)` | `O(1)` | worst case `O(log n)` with treeified buckets |
| `TreeMap` / `TreeSet` | `O(log n)` | `O(log n)` | `O(log n)` | sorted, range queries |
| `ArrayDeque` | `O(1)` ends | `O(1)` | `O(1)` | stack and queue |
| `PriorityQueue` | `O(1)` peek | `O(log n)` | `O(log n)` | min-heap |

**Example:**

```java
// O(n^2): List.contains is O(n) inside a loop of n
for (String id : ids) if (!seen.contains(id)) seen.add(id);        // seen is an ArrayList
// O(n): HashSet.contains is O(1)
Set<String> seenSet = new HashSet<>();
for (String id : ids) seenSet.add(id);                             // add returns false for duplicates
```

**Why it matters:** the most common production performance bug is a `List.contains`/`indexOf` inside a loop; switch to a
`Set` or `Map` and 10 minutes become 10 milliseconds.

#### Q40. 🟢 List or Set: how do you choose? {#list-vs-set-choose}
**Answer:** A `List` is an **ordered, indexed sequence that accepts duplicates**. A `Set` is a collection **without
duplicates**, without an index, whose order depends on the implementation. Choose `Set` when uniqueness matters or when
you often test membership (`contains` is O(1) for a `HashSet`, O(n) for an `ArrayList`).

| | `ArrayList` | `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|---|---|
| Duplicates | yes | no | no | no |
| Order | insertion | none | insertion | sorted |
| `get(i)` | O(1) | n/a | n/a | n/a |
| `contains` | O(n) | O(1) average | O(1) average | O(log n) |
| `null` | yes | one | one | no (NPE) |
| Equality based on | `equals` | `hashCode` + `equals` | `hashCode` + `equals` | `compareTo` / `Comparator` |

**Example:**

```java
List<String> isins = List.of("FR001", "US002", "FR001");
Set<String> unique = new HashSet<>(isins);              // [US002, FR001]: unpredictable order
Set<String> ordered = new LinkedHashSet<>(isins);       // [FR001, US002]: deduplicated, order kept
List<String> back = new ArrayList<>(ordered);           // back to a List if you need an index
List<String> viaStream = isins.stream().distinct().toList();   // same result with a stream

Set<String> blocked = Set.of("RU123", "IR456");
boolean ok = !blocked.contains(isin);                   // O(1): blacklist, membership check
```

**Pitfalls:**
- A `HashSet` is really a `HashMap` whose elements are the keys: without correct `equals`/`hashCode`, duplicates slip
  through (see [Java Q27](java-core-jvm.md#equals-hashcode-contract-breaks-override)).
- Changing a field used by `hashCode` after insertion makes the element unfindable.
- `TreeSet` uses `compareTo`, not `equals`: `new BigDecimal("2.0")` and `"2.00"` are one element there, but two in a
  `HashSet`.
- `List.remove(int index)` vs `List.remove(Object o)`: on a `List<Integer>`, `remove(1)` removes index 1, not the value 1.

**Real use:** with JPA, a `@OneToMany` association as a `Set` avoids the `MultipleBagFetchException`, but requires a
stable `equals`/`hashCode` on the entity.

#### Q41. 🟢 What are `Queue`, `Deque` and `PriorityQueue`, and which implementation do you pick? {#queue-deque-priorityqueue-stack}
**Answer:** `Queue` is FIFO (first in, first out): `offer` adds at the tail, `poll` removes the head (returns `null` if
empty; `add`/`remove` throw instead), `peek` looks without removing. `Deque` ("deck") works at both ends and replaces the
legacy `Stack` class: use it as a stack with `push`/`pop`. `ArrayDeque` is the default for both (fast, array-based,
no nulls); `LinkedList` also implements them but is slower and heavier. `PriorityQueue` is a binary heap: `poll` always
returns the **smallest** element (or the one ordered first by your `Comparator`), in `O(log n)`; iterating it does *not*
give sorted order. For threads use `BlockingQueue` (see the concurrent collections question).

**Example:**

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("a"); stack.push("b");
stack.pop();                                     // "b" (LIFO)

Queue<String> queue = new ArrayDeque<>();
queue.offer("first"); queue.offer("second");
queue.poll();                                    // "first" (FIFO)

PriorityQueue<Task> pq = new PriorityQueue<>(Comparator.comparingInt(Task::priority).reversed());
pq.add(new Task("low", 1)); pq.add(new Task("urgent", 9));
pq.poll();                                       // urgent: highest priority first
// "Top 3 largest of a huge stream": keep a min-heap of size 3 -> O(n log 3)
```

**Why it matters:** `Stack` and `Vector` are legacy synchronized classes; interviewers expect `ArrayDeque`.

#### Q42. 🟢 What are the ways to iterate over a collection, and which to choose? {#ways-to-iterate-collection}
**Answer:** There are six main ones: the indexed loop, the for-each loop, an explicit `Iterator`, `ListIterator`,
`forEach` with a lambda, and streams. For a `Map`, iterate over `entrySet()`. **Default: the for-each loop**, the most
readable and safe for all collections. The others answer a specific need.

**Example:**

```java
List<Trade> trades = repo.findAll();

// 1. Indexed loop: only if you need the index, and only on a random-access list
for (int i = 0; i < trades.size(); i++) {
    System.out.println(i + ": " + trades.get(i));
}

// 2. For-each: the default choice (compiled to an Iterator for a collection)
for (Trade t : trades) {
    process(t);
}

// 3. Explicit Iterator: to remove during traversal
for (Iterator<Trade> it = trades.iterator(); it.hasNext(); ) {
    if (it.next().isCancelled()) it.remove();
}
trades.removeIf(Trade::isCancelled);   // modern equivalent, shorter

// 4. ListIterator: traverse both ways, replace or insert in place
for (ListIterator<String> it = codes.listIterator(); it.hasNext(); ) {
    it.set(it.next().toUpperCase());
}
codes.replaceAll(String::toUpperCase); // modern equivalent

// 5. forEach + lambda: a simple action per element
trades.forEach(this::publish);

// 6. Stream: to transform, filter, aggregate
List<String> fxIds = trades.stream()
        .filter(t -> t.desk().equals("FX"))
        .map(Trade::id)
        .toList();
```

**For a `Map`:**

```java
// Good: a single lookup per entry
for (Map.Entry<String, BigDecimal> e : balances.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
balances.forEach((account, balance) -> System.out.println(account + " = " + balance));

// Worse: keySet + get = one extra lookup per key
for (String account : balances.keySet()) {
    System.out.println(account + " = " + balances.get(account));
}
```

**Which option to choose?**

| Need | Best option |
|---|---|
| Simple traversal | for-each |
| Need the index | indexed loop (on `ArrayList` or array only) |
| Remove during traversal | `removeIf`, or `Iterator.remove()` |
| Modify each element in place | `replaceAll`, or `ListIterator.set()` |
| Transform, filter, aggregate | stream |
| Keys and values of a `Map` | `entrySet()` or `Map.forEach` |
| Early exit (`break`, `return`) or checked exception | for-each (impossible in a `forEach` lambda) |

**Pitfalls:**
- `list.remove(x)` inside a for-each -> `ConcurrentModificationException` (see [Java Q47](java-core-jvm.md#causes-concurrentmodificationexception-correct-fix)).
- Indexed loop on a `LinkedList`: `get(i)` is O(n), so the traversal becomes O(n²).
- `forEach` with a lambda accepts neither `break` nor `continue` (`return` = `continue`), nor a modified local variable.
- Loop performance is equivalent on an `ArrayList`: choose for readability, not speed.
- Concurrent collections (`CopyOnWriteArrayList`, `ConcurrentHashMap`) have *weakly consistent* iterators: no
  `ConcurrentModificationException`, but not necessarily the latest changes.

#### Q43. 🟢 `Comparable` vs `Comparator`, and what does PECS mean for generics? {#comparable-comparator-pecs-generics}
**Answer:** `Comparable` defines a type's **natural order** inside the class (`compareTo`), and there is only one.
`Comparator` defines an **external order**, so you can have many (`Comparator.comparing(Order::total).reversed()
.thenComparing(Order::id)`). Keep `compareTo` consistent with `equals`, or sorted sets and maps behave oddly
(`BigDecimal("1.0")` and `BigDecimal("1.00")` are equal by `compareTo` but not by `equals`). **PECS** ("Producer
Extends, Consumer Super") tells you which wildcard to use: a parameter you only **read** from is a producer, so use
`? extends T`; one you only **write** into is a consumer, so use `? super T`. That's why
`Collections.sort(List<T>, Comparator<? super T>)` accepts a `Comparator<Object>` for a `List<String>`.

**Example:**

```java
static double sum(Collection<? extends Number> nums) {        // producer: read Numbers
    return nums.stream().mapToDouble(Number::doubleValue).sum();
}
static void fill(List<? super Integer> out) { out.add(42); }  // consumer: write Integers
sum(List.of(1, 2.5, 3L));
fill(new ArrayList<Number>());
```

#### Q44. 🟡 What is the difference between `List.of`, `Collections.unmodifiableList` and `List.copyOf`? {#immutable-collections-listof-unmodifiable-copyof}
**Answer:** `List.of(...)` (also `Set.of`, `Map.of`, Java 9+) creates a truly **immutable** collection: any mutation throws
`UnsupportedOperationException`, nulls are rejected, and `Set.of`/`Map.of` throw on duplicates. `Collections.unmodifiableList(l)`
is only a read-only **view**: if someone still holds the original list and changes it, your "unmodifiable" list changes
too. `List.copyOf(l)` makes an immutable **snapshot** (and returns the same instance if it's already immutable). Streams'
`toList()` (Java 16) is unmodifiable too. Immutability = no defensive copies, safe to share between threads.

**Example:**

```java
List<String> source = new ArrayList<>(List.of("a", "b"));
List<String> view = Collections.unmodifiableList(source);
List<String> snapshot = List.copyOf(source);

source.add("c");
System.out.println(view);        // [a, b, c]  <- the "unmodifiable" list changed
System.out.println(snapshot);    // [a, b]     <- stable

List.of("x").add("y");           // UnsupportedOperationException
List.of("x", null);              // NullPointerException

class Team {
    private final List<String> members;
    Team(List<String> members) { this.members = List.copyOf(members); }   // defensive copy once
    List<String> members() { return members; }                            // safe to expose
}
```

#### Q45. 🟡 Walk through what actually happens inside `HashMap.put()` and `.get()`, and explain why a bad `hashCode()` is a real performance bug. {#happens-inside-hashmap-put-get}
**Answer:** `put()` computes `hashCode()`, spreads it with an internal mix function
(`h ^ (h >>> 16)`, to fold high bits into the low bits so table sizes that are small powers of
two still get good distribution), and picks a bucket index from that hash modulo the table
capacity. If the bucket is empty, the entry goes there directly; if not, it's appended to that
bucket's collision chain (a linked list, or — since Java 8, once a bucket exceeds
`TREEIFY_THRESHOLD` (8) entries *and* the table has at least `MIN_TREEIFY_CAPACITY` (64)
buckets — converted to a balanced red-black tree keyed by hash then by a tie-break comparison)
and compared via `equals()` to detect duplicate keys. `get()` does the same hash computation to
jump to the right bucket, then walks/searches it — O(log n) in a treeified bucket, O(n) in a
list bucket. The tree also un-treeifies back to a list on removal once the bucket shrinks below
`UNTREEIFY_THRESHOLD` (6), so a bucket doesn't stay a tree forever if it was just a transient
spike. A `hashCode()` that returns the same value for many different objects (or worse, a
constant) forces every key into the same bucket, degrading lookups from average O(1) toward
O(log n) with treeification saving you somewhat — but a `hashCode()`/`equals()` contract
violation (two equal objects with different hashes) is worse than slow: it silently produces
*duplicate* entries for logically-equal keys, since `put()` never finds the existing one to
overwrite.

**Example:**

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

**Why it's a trap:** candidates recite "override `hashCode()` for performance" but miss that a
broken `equals()`/`hashCode()` contract isn't a slowdown — it's a correctness bug that silently
duplicates data.

#### Q46. 🟡 Why is a mutable object with a field-based `hashCode()` dangerous as a `HashMap` key or `HashSet` element? {#mutable-object-field-based-hashcode}
**Answer:** A `HashMap`/`HashSet` files an entry into a bucket using the key's `hashCode()` *at
insertion time* and never recomputes it ([Q45](#happens-inside-hashmap-put-get)). If a field that participates in `hashCode()` /
`equals()` is mutated afterwards, the entry stays in the old bucket while every later lookup
hashes to a *different* one — so `contains()`, `get()` and `remove()` all miss an element that is
demonstrably still in the collection (iteration still finds it). Nothing throws: the entry is
simply orphaned. It is both a correctness bug (the "removed" element is still there, a
`Set` accepts a logical duplicate) and a memory leak (the orphan can never be removed by key, so
it lives as long as the collection does). The same failure hits `TreeMap`/`TreeSet` when the
mutated field participates in `compareTo()`, and it hits `HashMap` *values* not at all — only
keys and set members matter. The safe designs are: use immutable keys (a `record`, a `String`, a
`UUID`, or the entity's immutable id rather than the whole entity), or, if you must mutate,
remove the element first, mutate, then re-insert.

**Example:**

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

**Why it's a trap:** the class passes every unit test that builds the object once and looks it
up immediately — the bug only appears when something mutates the object *while it is inside a
hashed collection*, often far from where it was inserted, and the symptom (a "ghost" element)
shows up long after the mutation.

#### Q47. 🟡 What causes `ConcurrentModificationException`, and what's the correct fix? {#causes-concurrentmodificationexception-correct-fix}
**Answer:** Java's collections use a fail-fast iterator backed by a `modCount` field; the
iterator snapshots `modCount` when created and checks it on every `next()`. Structurally
modifying the collection (add/remove, not just updating a value via `set()`) outside the
iterator's own `remove()` method — most commonly, calling `list.remove(x)` inside a
`for (x : list)` loop — bumps `modCount` and trips the check on the following `next()` call. The
check is deliberately *not* bulletproof: it's a best-effort detector, not a guarantee, so a
single-threaded remove-then-immediately-break loop can sometimes slip through without throwing,
which is why "it worked in my test" is not evidence of correctness here. The correct fix is to
use the iterator's own `Iterator.remove()`, or `Collection.removeIf(predicate)`, or (for
concurrent access) a concurrent collection like `CopyOnWriteArrayList` or `ConcurrentHashMap`,
which don't throw this exception because they don't track modifications the same way — they
instead offer weakly consistent iteration that may or may not reflect concurrent changes, which
is a different trade-off, not a strictly safer one.

**Example:**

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

**Why it's a trap:** it's easy to "fix" this by wrapping the loop in a `try/catch` or converting
to an index-based loop that skips an element after removal — both hide a real bug instead of
fixing it (the index-based version silently skips the element after the removed one).

#### Q48. 🟡 Design a thread-safe, bounded, LRU cache from scratch. What are the real trade-offs? {#design-thread-safe-bounded-lru}
**Answer:** A `LinkedHashMap` in access-order mode (`new LinkedHashMap<>(cap, 0.75f, true)`) with
`removeEldestEntry` overridden to evict past a size threshold gives you LRU semantics almost for
free, because access-order mode re-links an entry to the tail of the internal doubly-linked list
on every `get()`, so the head is always the least-recently-used entry — but it's not thread-safe
on its own, so you wrap access in a single lock (`synchronized` or a `ReentrantReadWriteLock`) or
use `Collections.synchronizedMap`. The trade-off at that point is a single global lock serializing
every read, which is fine for low-to-moderate contention but becomes the bottleneck under high
concurrency, since even a plain `get()` mutates the internal linked list (to record the access)
and therefore can't be a pure concurrent read. For higher throughput, the real answer is
segmenting the cache (striped locks, like old `ConcurrentHashMap` internals) or reaching for a
purpose-built library (Caffeine) that implements approximate LRU/LFU with lock-free reads via a
ring-buffer-based access log and sampling-based eviction — at that point you're trading perfect
LRU ordering for concurrency, which is almost always the right trade for a production cache. The
interview signal isn't reciting Caffeine's internals; it's recognizing *why* naive LRU and high
concurrency are in tension (every read is also a write to the ordering structure).

**Example:**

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

**Why it's a trap:** candidates often stop at "use `LinkedHashMap` with `removeEldestEntry`" as
if that alone answers "thread-safe" — the question explicitly asked for thread-safe, and the
naive lock-everything fix is itself the setup for the follow-up about concurrency trade-offs.

### 8. Modern Java: lambdas, streams, records {#topic-modern-java}

**Think of it like this:** a stream is an assembly line: items go in, each station (`filter`, `map`) transforms them, and nothing moves until the last station (`collect`) asks for the result.

```java
List<String> names = users.stream().filter(User::active).map(User::name).toList();
```

#### Q49. 🟢 Functional interface or lambda: what is the difference? {#functional-interface-vs-lambda}
**Answer:** They are not two things at the same level. A **functional interface** is a **type**: an interface with
**a single abstract method**. A **lambda** is an **expression** that provides an **implementation** of that method. A
lambda never exists alone: its target type is always a functional interface.

**Example:**

```java
@FunctionalInterface                  // optional, but the compiler checks there is only one abstract method
interface FeeRule {
    BigDecimal apply(BigDecimal amount);                         // the single abstract method

    default FeeRule capped(BigDecimal max) {                     // allowed: default method
        return amount -> apply(amount).min(max);
    }

    static FeeRule rate(String rate) {                           // allowed: static method
        return amount -> amount.multiply(new BigDecimal(rate));
    }

    boolean equals(Object o);                                    // allowed: Object's methods do not count
}

// Three ways to implement the same interface
FeeRule anonymous = new FeeRule() {                              // before Java 8: anonymous class
    public BigDecimal apply(BigDecimal amount) { return BigDecimal.ONE; }
};
FeeRule lambda = amount -> amount.multiply(new BigDecimal("0.015"));
FeeRule methodRef = BigDecimal::negate;                          // method reference: shortened lambda

FeeRule card = FeeRule.rate("0.015").capped(new BigDecimal("50"));
card.apply(new BigDecimal("10000"));                             // 50: capped
```

**The JDK's functional interfaces** (`java.util.function`): `Function<T, R>` (`T -> R`), `Predicate<T>` (`T ->
boolean`), `Supplier<T>` (`() -> T`), `Consumer<T>` (`T -> void`), `UnaryOperator<T>`, `BinaryOperator<T>`, their `Bi…`
and primitive variants (`IntPredicate`, no boxing). And the historical ones: `Runnable`, `Callable`, `Comparator`.

**Lambda vs anonymous class:**

| | Lambda | Anonymous class |
|---|---|---|
| Target | functional interface only | interface or class, several methods possible |
| `this` | the enclosing instance | the anonymous instance |
| State | no fields of its own | can have fields |
| Compilation | `invokedynamic`, no `.class` file | an `Outer$1.class` file |

**Pitfalls:**
- Captured variables must be *effectively final*. `int count = 0; list.forEach(x -> count++);` does not compile ->
  `AtomicInteger`, or better, `list.size()` / a stream.
- A lambda cannot throw a checked exception if the interface method does not declare it (`Function.apply` declares none).
- `var f = x -> x * 2;` does not compile: without a target type, the compiler does not know which interface to implement.
- `Comparator` declares `equals` as abstract and is still functional: public `Object` methods do not count.

#### Q50. 🟢 Is the `@FunctionalInterface` annotation mandatory? {#functional-interface-annotation-optional}
**Answer:** No. Any interface with **exactly one abstract method** is functional and accepts a lambda, annotated or not.
`@FunctionalInterface` is a **good practice**: it documents the intent ("this interface is meant for lambdas") and asks
the **compiler to check** the rule. If someone later adds a second abstract method, the error lands on the interface
itself, instead of breaking every lambda that uses it. It is the same principle as `@Override`: optional, but the
compiler turns a silent mistake into an explicit error. The JDK puts it on `Function`, `Predicate` or `Runnable`.

**Example:**

```java
// Without the annotation: it works anyway
interface Validator {
    boolean validate(Trade t);
}
Validator positive = t -> t.notional().signum() > 0;      // compiles

// Six months later, someone adds an abstract method:
interface Validator {
    boolean validate(Trade t);
    String errorMessage();                                // the interface still compiles...
}
// ... but every lambda, everywhere in the code (and in teams using the library), breaks:
// error: incompatible types: Validator is not a functional interface

// With the annotation: the error is immediate, in the right place
@FunctionalInterface
interface Validator {
    boolean validate(Trade t);
    String errorMessage();
    // error: Unexpected @FunctionalInterface annotation
    //   Validator is not a functional interface: multiple non-overriding abstract methods found
}

// The right evolution: a default method breaks nothing
@FunctionalInterface
interface Validator {
    boolean validate(Trade t);
    default String errorMessage() { return "invalid trade"; }
}
```

**Pitfalls:**
- Not counted as abstract methods: `default` methods, `static` methods, and redeclared public `Object` methods
  (`equals`, `toString`).
- The annotation on a class, abstract class or enum is a compile error: only interfaces can be functional.
- An interface extending a functional interface stays functional as long as it adds no abstract method.
- The annotation is `@Documented`: it appears in the Javadoc, which informs API users.

#### Q51. 🟢 `map` or `flatMap`? And what are `default` methods, `var` and text blocks? {#default-methods-var-text-blocks}
**Answer:** `map` turns each element into **one** result; `flatMap` turns each element into a **stream** (or an
`Optional`) and then **flattens** everything by one level. Same logic for `Optional`: `opt.flatMap(this::findOwner)` when
`findOwner` already returns an `Optional`. `default` methods let an interface evolve without breaking its
implementations (`List.sort`, `Collection.stream` in Java 8). `var` is local type inference. Text blocks (`"""`) write
multi-line strings.

**Example:**

```java
List<List<String>> byDesk = List.of(List.of("T1", "T2"), List.of("T3"));
byDesk.stream().map(List::stream);                        // Stream<Stream<String>>: one level too many
byDesk.stream().flatMap(List::stream).toList();           // [T1, T2, T3]: flattened

// default: evolve an interface without breaking its implementations
interface Priced {
    BigDecimal price();
    default BigDecimal priceWithVat() { return price().multiply(new BigDecimal("1.20")); }
}

var trades = new HashMap<String, List<Trade>>();   // local inference; not allowed on fields, parameters, with null
var list = new ArrayList<>();                      // pitfall: ArrayList<Object>

String json = """
        {"id": "T1", "amount": 100.50}
        """;                                         // common indentation stripped, final newline included
```

#### Q52. 🟡 What does a record's compact canonical constructor buy you that a Lombok `@Data` class doesn't structurally guarantee? {#record-compact-canonical-constructor-buy}
**Answer:** A record's compact constructor (`record Range(int lo, int hi) { Range { if (lo > hi)
throw new IllegalArgumentException(); } }`) runs validation *before* fields are assigned, as an
intrinsic part of the type's only way to be constructed — there's no setter, no second
constructor, no reflection-based builder that can bypass it, because a record's fields are
`private final` and there is exactly one canonical constructor path. `@Data` generates a mutable
class with setters by default; you can still get immutability from Lombok (`@Value`), but the
record gives you that guarantee as a language feature the compiler enforces, not a convention a
future maintainer can quietly violate by adding a setter or a second constructor that skips
validation.

**Example:**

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

**Why it's a trap:** "records and `@Data` classes are basically the same thing, just less
boilerplate" is the wrong mental model — the record's guarantee is structural (the compiler
enforces it), while `@Data`'s immutability (if you even remembered `@Value` instead) is a
convention that a later setter call or reflection-based framework can silently violate.

#### Q53. 🟡 How does pattern matching for `switch` combine with sealed types, and why does that matter for exhaustiveness? {#pattern-matching-switch-combine-sealed}
**Answer:** Since Java 21, `switch` can pattern-match on a sealed type's permitted subtypes
directly: `switch (shape) { case Circle c -> ...; case Square s -> ...; case Triangle t -> ...; }`.
Because `Shape` is `sealed permits Circle, Square, Triangle`, the compiler knows the complete set
of possible subtypes and can verify every case is handled *without* a `default` branch — if a new
shape is added to `permits` later, every exhaustive switch over `Shape` across the codebase
becomes a compile error at the missing case, not a runtime gap. This turns what used to be a
runtime risk (forgetting to update a chain of `instanceof` checks, or a `default` branch in an
old-style switch that silently does the wrong thing for a case nobody thought to add) into a
compile-time guarantee. The trap version of this question asks what happens if you *do* add a
`default` branch "just in case" — doing so throws away the exhaustiveness check entirely, because
the compiler now considers the switch complete regardless of whether every permitted subtype has
its own case, so a newly added subtype silently falls into `default` instead of failing to
compile.

**Example:**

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

**Why it's a trap:** adding a defensive `default -> throw new IllegalStateException()` feels
like good practice, but it silently reintroduces the exact runtime gap sealed types + exhaustive
switch were designed to eliminate at compile time.

#### Q54. 🟡 Where does `Optional` help, and where does using it make the code worse? {#optional-help-using-make-code}
**Answer:** `Optional<T>` was designed for exactly one job: a *return type* that says "there may
be no result" so the caller cannot forget to handle absence. It is not meant to replace `null`
everywhere. Misuses seniors are expected to flag: (1) as a **field** or **method parameter** — it
isn't `Serializable`, adds an allocation and a third state (`null` *or* empty *or* present) to a
type that was supposed to remove states; overload or use `@Nullable` instead; (2) **`Optional.get()`
without a check** — it just relocates the `NullPointerException` into a
`NoSuchElementException`, so prefer `orElseThrow(...)`, `ifPresentOrElse`, or `map`/`flatMap`
chains; (3) **`orElse(expensive())`** — the argument is evaluated *eagerly* whether or not the
value is present, so anything with a cost or a side effect (a DB call, an object creation)
belongs in `orElseGet(() -> ...)`, which is lazy; (4) **`Optional<List<T>>`** — return an empty
collection instead, since "no elements" is already representable; (5) **`Optional.of(x)` with a
possibly-null `x`** throws immediately — `ofNullable` is the bridge from legacy nullable code.
Also remember that an `Optional` return in a hot path allocates unless escape analysis removes
it, which matters in tight loops but not in ordinary service code.

**Example:**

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

**Why it's a trap:** candidates say "`Optional` avoids `NullPointerException`" and then write
`opt.get()` — the exception just changes name. The `orElse` vs `orElseGet` question is the
classic follow-up because the eager version is invisible until the argument has a side effect
(a duplicate insert, a slow query on every request).

#### Q55. 🟡 What are the common ways a `Stream` pipeline goes wrong, even when it compiles and "works" in a test? {#common-ways-stream-pipeline-goes}
**Answer:** Five recurring ones. (1) **Laziness**: intermediate operations (`map`, `filter`,
`peek`) do nothing until a terminal operation runs, so a pipeline with no terminal op silently
does nothing, and `peek` is a debugging aid, not a place for logic (it can be skipped entirely,
e.g. by `count()` on a sized source since Java 9). (2) **Single use**: a `Stream` can be
traversed once; a second terminal operation throws `IllegalStateException: stream has already
been operated upon or closed` — keep a `Supplier<Stream<T>>` or the source collection instead.
(3) **Side effects with parallel streams**: `forEach(list::add)` from a parallel stream mutates
a non-thread-safe `ArrayList` from several threads — lost elements, `null`s or
`ArrayIndexOutOfBoundsException`; the correct tool is `collect(...)`/`toList()`, which builds
per-thread containers and merges them (and see [Q78](#parallel-streams-when-worth-it) for why blocking work in a parallel stream
starves the common pool). (4) **List flavours differ**: `Stream.toList()` (Java 16) returns an
*unmodifiable* list that permits `null`s; `Collectors.toList()` returns an unspecified,
in practice mutable `ArrayList`; `Collectors.toUnmodifiableList()` rejects `null`s — code that
later calls `.add()` on the result breaks when someone "modernizes" one to the other.
(5) **`Collectors.toMap` on duplicate keys** throws `IllegalStateException: Duplicate key` unless
you supply a merge function, and it throws `NullPointerException` on a `null` value — a bug that
appears only when production data finally contains a duplicate.

**Example:**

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

**Why it's a trap:** every one of these passes a happy-path test with small, clean data.
Interviewers use `toMap`-with-duplicates and parallel-`forEach` specifically because they show
whether you've debugged streams in production rather than only read a tutorial.

#### Q56. 🟡 How do you group elements with streams? {#stream-grouping-groupingby}
**Answer:** With `Collectors.groupingBy(classifier)`, which returns a `Map<K, List<T>>`. Its strength is the
**downstream collector** as the second argument: instead of a list, you can count, sum, extract a field, keep the
maximum… And a three-argument variant chooses the `Map` type (for example `TreeMap` for a sorted result). `groupingBy`
is the equivalent of SQL's `GROUP BY`: the classifier is the `GROUP BY` clause, the downstream collector is the
aggregate function (`COUNT`, `SUM`, `MAX`). But if the data is in a database, do the `GROUP BY` in SQL rather than
loading everything in memory.

**Example:**

```java
record Trade(String id, String desk, String currency, BigDecimal notional, Status status) {}

// 1. Simple grouping: Map<String, List<Trade>>
Map<String, List<Trade>> byDesk = trades.stream()
        .collect(groupingBy(Trade::desk));

// 2. Count per group: Map<String, Long>
Map<String, Long> countByDesk = trades.stream()
        .collect(groupingBy(Trade::desk, counting()));

// 3. Sum BigDecimals per group (never summingDouble for money)
Map<String, BigDecimal> notionalByDesk = trades.stream()
        .collect(groupingBy(Trade::desk,
                 reducing(BigDecimal.ZERO, Trade::notional, BigDecimal::add)));

// 4. Extract a field: Map<String, Set<String>>, the currencies traded per desk
Map<String, Set<String>> currenciesByDesk = trades.stream()
        .collect(groupingBy(Trade::desk, mapping(Trade::currency, toSet())));

// 5. The biggest trade per desk: Map<String, Optional<Trade>>
Map<String, Optional<Trade>> biggest = trades.stream()
        .collect(groupingBy(Trade::desk, maxBy(comparing(Trade::notional))));

// 6. Result sorted by key: 3rd argument = Map factory
TreeMap<String, Long> sorted = trades.stream()
        .collect(groupingBy(Trade::desk, TreeMap::new, counting()));

// 7. Two levels: desk, then status
Map<String, Map<Status, List<Trade>>> byDeskAndStatus = trades.stream()
        .collect(groupingBy(Trade::desk, groupingBy(Trade::status)));

// 8. Only two groups (true / false): partitioningBy
Map<Boolean, List<Trade>> bigOrNot = trades.stream()
        .collect(partitioningBy(t -> t.notional().compareTo(new BigDecimal("1000000")) > 0));
```

Imports used: `import static java.util.stream.Collectors.*;` and `import static java.util.Comparator.comparing;`.

**`groupingBy` vs `toMap`:**

```java
// One value per key (not a list): toMap
Map<String, Trade> byId = trades.stream().collect(toMap(Trade::id, Function.identity()));
// Duplicate key -> IllegalStateException; provide a merge function if expected:
Map<String, BigDecimal> totals = trades.stream()
        .collect(toMap(Trade::desk, Trade::notional, BigDecimal::add));   // equivalent of case 3
```

**Pitfalls:**
- The `Map` returned by `groupingBy` is a `HashMap`: **no order** guaranteed. Use `TreeMap::new` or `LinkedHashMap::new`.
- `counting()` returns `Long`, not `Integer`.
- `summingDouble` / `averagingDouble` on amounts: rounding errors. For money, `reducing` with `BigDecimal::add`.
- A `null` key returned by the classifier -> `NullPointerException`. `partitioningBy` always returns both keys, even
  empty.
- In parallel, `groupingByConcurrent` avoids the costly map merge (at the cost of order).
- To read the result sorted by value (top 3 desks):
  `countByDesk.entrySet().stream().sorted(Map.Entry.comparingByValue(Comparator.reverseOrder())).limit(3)`.

#### Q57. 🟡 Which recent Java features (21 to 25) are worth knowing, and what do they replace? {#java-21-25-features-recap}
**Answer:** Java 21 (LTS): **virtual threads**, **record patterns** and pattern matching for `switch`, and **sequenced
collections** (`getFirst()`, `getLast()`, `reversed()` on `List`, `Deque`, `LinkedHashMap`/`LinkedHashSet`, replacing
`list.get(list.size() - 1)`). Java 22: **unnamed variables and patterns** (`_`) for values you must declare but never
use, and the **Foreign Function & Memory API** (final), the safe replacement for JNI and `Unsafe`. Java 24: **Stream
Gatherers** (custom intermediate stream operations such as windowing). Java 25 (LTS): **compact source files with
instance `main`** (a script-like first program), **`ScopedValue`** (final), and **compact object headers** as an option.
The **Vector API** is still incubating and **structured concurrency** is still a preview: do not rely on preview
features in production. Rule: upgrade between LTS versions (17 → 21 → 25) and check the release notes for what is
final vs preview.

**Example:**

```java
List<String> steps = new ArrayList<>(List.of("validate", "charge", "ship"));
String last = steps.getLast();                 // Java 21: instead of steps.get(steps.size() - 1)
List<String> rollback = steps.reversed();      // a reversed view

try { Integer.parseInt(input); }
catch (NumberFormatException _) { return 0; }  // Java 22: the exception variable is unused

// Java 25: a complete program, no class, no String[] args
void main() { System.out.println("Hello"); }
```

**Why it matters:** these show you follow the language; but the interview answer that matters is *what you would migrate
first* (see the reported question "What changed from Java 8 to Java 21").

### 9. Money, dates & files {#topic-money-time-io}

**Think of it like this:** `double` is a ruler with blurry marks: fine for measuring a table, wrong for counting cents. For money use exact decimals; for time, keep an exact instant and only convert to a local clock when displaying.

```java
new BigDecimal("0.10").add(new BigDecimal("0.20"));   // exactly 0.30
```

#### Q58. 🟡 Why is `double` wrong for money, and what are the `BigDecimal` traps once you switch? {#double-wrong-money-bigdecimal-traps}
**Answer:** `double` is binary floating point: `0.1` has no exact representation, so
`0.1 + 0.2 == 0.30000000000000004` and errors accumulate across sums, discounts and tax lines —
a cent off here and there, which reconcilers and auditors *do* care about. `BigDecimal` (or
integer minor units in a `long`, i.e. cents) is the fix, but it has its own traps: (1)
**`new BigDecimal(0.1)`** captures the *double's* exact value (`0.1000000000000000055…`) — build
from a `String` or `BigDecimal.valueOf(0.1)`; (2) **`equals()` compares scale**, so
`new BigDecimal("2.0").equals(new BigDecimal("2.00"))` is `false` — use `compareTo() == 0`, and
never use `BigDecimal` as a `HashMap` key or in a `HashSet` without normalizing scale ([Q45](#happens-inside-hashmap-put-get));
(3) **`divide()` without a `MathContext` or scale** throws `ArithmeticException: Non-terminating
decimal expansion` on `1/3`; (4) **rounding mode is a business rule**, not a default — `HALF_UP`
is what most people learn, `HALF_EVEN` ("banker's rounding") is the accounting standard because
it doesn't bias sums upward — and rounding must happen at the *defined* point (per line item vs.
per invoice total gives different results by design, so agree it with the domain); (5) the
currency's scale is data (`JPY` has 0 decimals, `KWD` has 3), so don't hard-code `setScale(2)`.

**Example:**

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

**Why it's a trap:** "use `BigDecimal`" is the half-answer everybody gives. The follow-ups —
`new BigDecimal(double)`, `equals` vs `compareTo`, and *which* rounding mode at *which* step —
are where financial bugs actually come from.

#### Q59. 🟢 How do you work with dates and times correctly using `java.time`? {#java-time-localdate-instant-zoneddatetime}
**Answer:** Forget `Date`, `Calendar` and `SimpleDateFormat` (mutable, not thread-safe, confusing). `java.time` (Java 8)
is immutable and thread-safe, with one type per meaning: `LocalDate` (a calendar day, no zone), `LocalDateTime` (day +
time, **no zone: not a point in time**), `Instant` (an exact moment on the UTC timeline, machine time), `ZonedDateTime`
(date-time + `ZoneId`, handles DST), `Duration` (time-based amount) and `Period` (date-based amount).
`DateTimeFormatter` is thread-safe. Rule: **store and transmit `Instant`/UTC**, convert to a `ZoneId` only for display or
for business rules that depend on a local day ("before midnight in Paris").

**Example:**

```java
LocalDate due = LocalDate.of(2025, 3, 31).plusMonths(1);          // 2025-04-30: clamps to month end
Instant now = Instant.now();                                       // use Clock.systemUTC() injected in tests
ZonedDateTime paris = now.atZone(ZoneId.of("Europe/Paris"));
Duration took = Duration.between(start, now);                      // took.toMillis()
long days = ChronoUnit.DAYS.between(LocalDate.of(2025, 1, 1), due);

DateTimeFormatter f = DateTimeFormatter.ofPattern("dd/MM/yyyy");   // shared constant: thread-safe
LocalDate parsed = LocalDate.parse("21/12/2026", f);

// Daylight saving: 2025-03-30 02:30 does not exist in Paris
ZonedDateTime gap = ZonedDateTime.of(LocalDateTime.of(2025, 3, 30, 2, 30), ZoneId.of("Europe/Paris")); // shifted to 03:30
```

**Why it's a trap:** `LocalDateTime.now()` silently uses the server's time zone: the same code gives different results on
a laptop and in a UTC container. Inject a `Clock` so time is testable.

#### Q60. 🟢 How do you read and write files in modern Java? {#nio-files-path-read-write}
**Answer:** Use `java.nio.file`: `Path` represents a location, `Files` has one-line operations. For small files
`Files.readString`, `Files.readAllLines`, `Files.writeString`. For large files **stream lazily** with
`Files.lines(path)` or a `BufferedReader` and always close them (try-with-resources), otherwise you leak file handles
and the file stays locked. The old `java.io` (`File`, `FileReader`) still works but has weaker error reporting. Always
pass a charset (`UTF_8`). Walk a directory with `Files.walk`/`Files.list` (also closeable streams). For atomic updates
write to a temp file then `Files.move(tmp, target, ATOMIC_MOVE)`.

**Example:**

```java
Path path = Path.of("data", "orders.csv");

String all = Files.readString(path, StandardCharsets.UTF_8);                  // small file: whole content
Files.writeString(Path.of("out.txt"), "done\n", StandardOpenOption.CREATE, StandardOpenOption.APPEND);

try (Stream<String> lines = Files.lines(path)) {                              // big file: lazy, closed after
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}

try (BufferedReader r = Files.newBufferedReader(path)) {
    for (String line; (line = r.readLine()) != null; ) process(line);
}
```

**Why it's a trap:** `Files.readAllLines` on a 4 GB log file means an `OutOfMemoryError`; and forgetting to close
`Files.lines`/`Files.walk` leaks descriptors ("Too many open files" after a few hours).

#### Q61. 🟡 What is Java serialization, and why do most teams avoid it? {#java-serialization-avoid}
**Answer:** `Serializable` lets `ObjectOutputStream` turn an object graph into bytes and back. It is convenient but
dangerous: the format is Java-only and tied to the class structure (`serialVersionUID`), it breaks when classes
evolve, it bypasses constructors (so invariants can be violated), and **deserializing untrusted data allows remote code
execution** (a top attack vector, "gadget chains"). Mark non-persisted fields `transient`. Prefer an explicit data
format with a schema: JSON (Jackson), Protobuf, Avro. If you must use it, use an `ObjectInputFilter` allow-list and
never deserialize data you do not control.

**Example:**

```java
class Session implements Serializable {
    private static final long serialVersionUID = 1L;     // version of the class shape
    private String userId;
    private transient String password;                   // not written to the stream
}

// Safer: explicit JSON contract, readable, language-neutral, evolvable
String json = objectMapper.writeValueAsString(new SessionDto("u1"));
SessionDto back = objectMapper.readValue(json, SessionDto.class);

// If unavoidable: restrict what can be deserialized
ObjectInputStream in = new ObjectInputStream(src);
in.setObjectInputFilter(ObjectInputFilter.Config.createFilter("com.acme.dto.*;!*"));
```

**Why it matters:** Java's own HTTP-session replication and caches that use `Serializable` are where this still bites;
records and `Serializable` also interact specially (the canonical constructor is used on deserialization).

### 10. Annotations & reflection {#topic-annotations-reflection}

**Think of it like this:** an annotation is a sticky label on your code ("this method is timed"). Reflection is a worker who walks the building at runtime, reads the labels and acts on them. Frameworks like Spring do exactly this.

```java
@Timed void generate() { }   // the label alone does nothing
```

#### Q62. 🟢 What is an annotation, and how do you create and read your own? {#annotations-custom-retention}
**Answer:** An annotation is **metadata** attached to code (`@Override`, `@Deprecated`, `@Entity`, `@Test`). It does
nothing by itself: a tool reads it, either the **compiler** (`@Override` checks the method really overrides),
an **annotation processor** at build time (Lombok, MapStruct), or a framework **at runtime through reflection**
(Spring, JPA, JUnit). A custom annotation is declared with `@interface` plus two meta-annotations: `@Target` (where it
may be put) and `@Retention` (how long it survives): `SOURCE` (compile only), `CLASS` (in the `.class`, default) or
`RUNTIME` (readable through reflection: required for runtime frameworks).

**Example:**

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

**Why it matters:** this is exactly how `@Transactional`, `@Cacheable` or `@GetMapping` work: Spring reads the annotation
and wraps the bean in a proxy; the annotation alone does nothing (also why `@Transactional` on a `private` method or on a
self-call is ignored).

#### Q63. 🟡 What is reflection, what is it used for, and what are its limits? {#reflection-basics-use-cases}
**Answer:** Reflection lets code inspect and use classes **at runtime**, without knowing them at compile time: read
fields/methods/annotations, create instances, call methods (`Class`, `Method`, `Field`, `Constructor`). It powers
frameworks: dependency injection, JSON mapping, ORMs, test runners. Costs and limits: slower than direct calls (though
`MethodHandle`s and JIT narrow the gap), no compile-time checking (typos fail at runtime), it can break encapsulation
(`setAccessible(true)`), and since Java 17 the JDK **strongly encapsulates** its internals so `setAccessible` on JDK classes
throws `InaccessibleObjectException` unless you add `--add-opens`. It also needs extra configuration in a GraalVM native
image because the closed-world analysis cannot see reflective use.

**Example:**

```java
Class<?> type = Class.forName("com.acme.Invoice");
Object invoice = type.getDeclaredConstructor().newInstance();

Method setter = type.getMethod("setNumber", String.class);
setter.invoke(invoice, "INV-1");

Field secret = type.getDeclaredField("internalId");
secret.setAccessible(true);                       // breaks encapsulation: allowed for your own classes
Object id = secret.get(invoice);

// Typical wrong use: calling reflection in a hot loop. Cache the Method/Field, or avoid it.
```

**Why it matters:** "Spring at startup scans, reflects and proxies" explains slow starts and why AOT/native image rewrite
that work at build time.

### 11. Concurrency {#topic-concurrency}

**Think of it like this:** threads are cooks sharing one kitchen. Without rules two cooks grab the same pan (race condition). Locks, atomics and immutable ingredients are the rules; executors are the kitchen manager who limits how many cooks work at once.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> System.out.println("hi from " + Thread.currentThread().getName()));
```

#### Q64. 🟢 Multithreading: how do you create and coordinate threads in Java? {#create-coordinate-threads-basics}
**Answer:** A **process** has its own memory; its **threads** share the heap and each has its own stack. Multithreading
is used to run several tasks in parallel (CPU) or to avoid blocking while waiting (I/O). In practice you do not create
threads by hand: you submit **tasks** to a **pool** (`ExecutorService`), and you protect shared state.

**Ways to launch concurrent work, from the oldest to the most modern:**

```java
// 1. Extend Thread: avoid (wastes inheritance, mixes task and mechanism)
class Worker extends Thread { public void run() { /* ... */ } }
new Worker().start();

// 2. Runnable: the task without a result, separated from the thread
Thread t = new Thread(() -> System.out.println("hello"));
t.start();                             // start() creates a new thread; run() would execute in the current thread
t.join();                              // wait for completion

// 3. Callable + Future: a task that returns a result and may throw a checked exception
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
    Future<BigDecimal> price = pool.submit(() -> pricer.price("FR0000131104"));
    BigDecimal p = price.get(2, TimeUnit.SECONDS);   // blocking, with a timeout
}

// 4. CompletableFuture: compose asynchronous tasks without blocking
CompletableFuture.supplyAsync(() -> clientApi.get(id), pool)
        .thenApply(Client::name)
        .exceptionally(ex -> "unknown");

// 5. Virtual threads (Java 21): one lightweight thread per task, ideal for blocking I/O
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    ids.forEach(id -> executor.submit(() -> clientApi.get(id)));
}
```

**Thread lifecycle** (`Thread.State`): `NEW` -> `RUNNABLE` -> (`BLOCKED` waiting for a monitor, `WAITING` /
`TIMED_WAITING` on `join`, `wait`, `sleep`, `park`) -> `TERMINATED`.

**Coordinate and protect:**

| Need | Tool |
|---|---|
| Mutual exclusion | `synchronized`, `ReentrantLock` |
| Visibility of a flag | `volatile` |
| Counter, atomic reference | `AtomicInteger`, `AtomicReference`, `LongAdder` |
| Shared map | `ConcurrentHashMap` (`merge`, `computeIfAbsent`) |
| Producer / consumer | `BlockingQueue` (`ArrayBlockingQueue`) |
| Wait for N tasks | `CountDownLatch`, `invokeAll`, `CompletableFuture.allOf` |
| Limit concurrent access | `Semaphore` (e.g. 10 simultaneous calls to an API) |

**Pitfalls:**
- `run()` instead of `start()`: no new thread.
- `sleep` keeps locks; `wait` releases the monitor (and is called inside `synchronized`, in a `while` loop).
- Forgetting to close an `ExecutorService`: the JVM does not exit (non-daemon threads).
- An exception in a task submitted with `submit` is captured in the `Future`: without `get()`, it goes unnoticed.
- Race condition (`count++`), deadlock (locks taken in different orders): see [Java Q66](java-core-jvm.md#race-condition-deadlock-thread-starvation).

**Real use:** parallelizing calls to several services (`CompletableFuture` + dedicated pool), CPU batches (pool sized to
the number of cores), a high-concurrency I/O web server (virtual threads). See
[Java Q76, `ExecutorService`](java-core-jvm.md#using-executorservice-creating-raw-thread) and
[Java Q80, virtual threads](java-core-jvm.md#problem-virtual-threads-project-loom).

#### Q65. 🟢 What is the lifecycle of a thread, and what are its states? {#thread-lifecycle-states}
**Answer:** A `Thread` goes through `NEW` (created, not started) → `RUNNABLE` (running or ready to run) → possibly
`BLOCKED` (waiting to enter a `synchronized` block held by another thread), `WAITING` (waiting with no timeout:
`wait()`, `join()`, `park()`), `TIMED_WAITING` (`sleep(ms)`, `wait(ms)`) → `TERMINATED`. You call `start()` to run it
on a **new** thread (calling `run()` just runs the code on the current thread), and a thread cannot be started twice.
`interrupt()` is a polite request to stop: a blocked thread gets an `InterruptedException`, and you should either
propagate it or restore the flag with `Thread.currentThread().interrupt()`; never swallow it. `daemon` threads do not
keep the JVM alive.

**Example:**

```java
Thread worker = new Thread(() -> {
    try {
        while (!Thread.currentThread().isInterrupted()) {
            doWork();
            Thread.sleep(1000);                       // TIMED_WAITING; throws if interrupted
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();           // restore the flag, then exit cleanly
    }
}, "report-worker");
System.out.println(worker.getState());   // NEW
worker.start();                          // RUNNABLE
worker.interrupt();                      // ask it to stop
worker.join();                           // wait for TERMINATED
```

**Why it's a trap:** a `catch (InterruptedException e) {}` that ignores the interrupt makes the thread unstoppable, so
the service cannot shut down gracefully. A thread dump shows these states, so `BLOCKED` on many threads points to lock
contention.

#### Q66. 🟡 What are a race condition, a deadlock and thread starvation, and how do you recognise and prevent each? {#race-condition-deadlock-thread-starvation}
**Answer:** They are the three classic ways shared-state concurrency goes wrong, and they fail differently.
A **race condition** is a bug where the result depends on the unlucky interleaving of threads: the typical shape is
*check-then-act* (`if (slot.isFree()) slot.book()`) or *read-modify-write* (`count++`, which is three steps, not one).
It produces wrong data, not a crash, and only under load. Fix it by making the compound action atomic: a lock
(`synchronized`, `ReentrantLock`), an atomic class (`AtomicLong.incrementAndGet`, `ConcurrentHashMap.compute`), or by not
sharing mutable state at all. A **deadlock** is a cycle of threads each holding a lock the next one needs, so nobody ever
progresses; it needs mutual exclusion, hold-and-wait, no pre-emption and a circular wait, and breaking any one removes
it, most simply by always acquiring locks in a single global order, or by using `tryLock` with a timeout. **Starvation**
is a thread that is runnable but never gets the resource: an unfair lock always won by others, a low-priority thread
behind busy ones, or a fixed pool whose threads are all blocked waiting for tasks queued behind them (*thread-pool
deadlock*). Prevent it with fair locks where it matters, bounded queues, separate pools for separate workloads and
timeouts. Diagnosis: a race leaves no trace except wrong results (reproduce with stress tests, e.g. jcstress); a deadlock
shows in a thread dump (`jstack <pid>` prints "Found one Java-level deadlock"); starvation shows as threads in
`WAITING`/`BLOCKED` with a growing queue and low CPU.

**Example:**

```java
// Race condition: two requests can both see the slot as free.
if (!slot.isBooked()) { slot.book(patientId); }          // check-then-act, not atomic

// Deadlock: opposite lock order.
void transfer(Account a, Account b) {
    synchronized (a) { synchronized (b) { /* move */ } } // T1: (x, y)  T2: (y, x) -> deadlock
}

// Fix: one global order, here by id.
void transfer(Account a, Account b) {
    Account first = a.id() < b.id() ? a : b, second = first == a ? b : a;
    synchronized (first) { synchronized (second) { /* move */ } }
}
```

**Why it's a trap:** a race condition can survive for years because it needs real concurrency and rare timing; "it works
on my machine" proves nothing. And `volatile` or a `ConcurrentHashMap` do not make a *sequence* of operations atomic
(see [Java Q67](java-core-jvm.md#real-synchronized-volatile)). Database-level equivalents are covered in
[Persistence Q41](persistence-sql-postgres.md#optimistic-pessimistic-locking-terms-contention).

#### Q67. 🟡 What's the real difference between `synchronized` and `volatile`? {#real-synchronized-volatile}
**Answer:** `synchronized` provides mutual exclusion (only one thread executes the block at a
time) **and** a happens-before edge: everything a thread did before releasing a lock is visible
to the next thread that acquires that same lock, including plain (non-volatile) writes made
earlier in the block. `volatile` provides *only* the visibility half of that — every read of a
volatile field sees the most recent write to it across threads, and the JVM is barred from
reordering other memory operations across a volatile read/write — with no mutual exclusion; two
threads can still race to increment a `volatile int` and lose an update, because `i++` is a
read-modify-write that isn't atomic even when the field is volatile. The senior trap is treating
them as interchangeable: use `volatile` for a single flag or reference where you need visibility
without contention (a shutdown flag, a double-checked-locking instance reference — see [Q74](#name-thread-safe-singleton-implementation)), and
`synchronized` (or an explicit `Lock`, or an atomic class) when you need to protect a multi-step
invariant, i.e. more than one field/operation must be observed or updated as a unit.

**Example:**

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

Two threads calling `Counter.increment()` 100,000 times each can finish with a total noticeably
below 200,000 — `volatile` guarantees each thread eventually sees the latest value, not that no
other thread interleaves between the read and the write.

**Why it's a trap:** "volatile makes it thread-safe" is the single most common wrong answer to
this question — volatile only removes stale-read bugs, it does nothing about race conditions on
compound operations.

#### Q68. 🟡 What are `AtomicInteger`, `AtomicReference` and `LongAdder`, and when do they replace `synchronized`? {#atomic-classes-longadder-cas}
**Answer:** `count++` is three steps (read, add, write) so two threads can lose an update. `AtomicInteger`/`AtomicLong`/
`AtomicReference` do the read-modify-write as **one lock-free operation** using the CPU's compare-and-swap (CAS): "set
the value to `new` only if it is still `expected`, else retry". Use them for a single shared counter or flag.
`compareAndSet` and `updateAndGet` give safe check-then-act on one variable. Under heavy contention many threads retry
CAS in a loop: **`LongAdder`** spreads updates over several cells and sums them on read, far faster for metrics-style
counters (but `sum()` is not a precise snapshot). Atomics protect **one** variable only: when two fields must change
together, you need a lock or an immutable object swapped atomically.

**Example:**

```java
AtomicInteger hits = new AtomicInteger();
hits.incrementAndGet();                                  // thread-safe count++

AtomicReference<Config> config = new AtomicReference<>(Config.defaults());
config.updateAndGet(c -> c.withTimeout(5));              // immutable object swapped atomically

LongAdder requests = new LongAdder();                    // high-contention metric
requests.increment();
long total = requests.sum();

// One-time initialization: only the first caller wins
AtomicBoolean started = new AtomicBoolean();
if (started.compareAndSet(false, true)) start();
```

**Why it matters:** this is the answer to "how do you make `count++` thread-safe without a lock", and `volatile int` alone
is *not* enough, because `volatile` gives visibility but not atomicity.

#### Q69. 🟡 What is immutability, and why are immutable objects so useful in concurrent applications? {#immutability-immutable-objects-useful-concurrent}
**Answer:** An immutable object cannot change after construction: all fields are `final`, set in the constructor, the class
cannot be subclassed (or is a `record`), and no method exposes internal mutable state. Because nothing can ever change,
there is nothing to synchronise: any number of threads can read the same instance concurrently without locks, without
visibility problems (`final` fields are safely published, see [Java Q70](java-core-jvm.md#safe-publication-java-memory-model)) and without defensive copies at
every boundary. That removes whole bug classes (races, torn reads, `ConcurrentModificationException`), makes objects safe
as `HashMap` keys and cache values, and makes reasoning local. The cost is allocation: every "change" creates a new
object (`LocalDate.plusDays`, `String.concat`), which the JVM handles well for small values but which is wrong for large
structures updated in a hot loop; there you use a builder, a persistent data structure or confined mutable state. Mutable
*components* are the usual leak: `final List<Slot> slots` is not immutable if the list can still be modified, so wrap
with `List.copyOf` on the way in and expose `List.copyOf`/`Collections.unmodifiableList` on the way out.

**Example:**

```java
public record Appointment(String id, String doctorId, Instant start, List<String> notes) {
    public Appointment {                       // compact constructor
        notes = List.copyOf(notes);            // defensive copy: caller can't mutate our state later
    }
    Appointment reschedule(Instant newStart) { // "mutation" returns a new value
        return new Appointment(id, doctorId, newStart, notes);
    }
}
```

**Why it's a trap:** `final` only freezes the *reference*, not the object it points to, and a record holding a mutable
`List` or `Date` is shallowly immutable only. Also, immutability protects the object, not the *variable*: a
`volatile Appointment current` still needs atomic replacement (`AtomicReference.compareAndSet`) when several threads
update it.

#### Q70. 🟡 What is "safe publication" in the Java Memory Model, and why can another thread see a half-constructed object? {#safe-publication-java-memory-model}
**Answer:** Without a happens-before edge between the thread that constructs an object and the
thread that reads the reference, the JMM lets the reader see the *reference* as non-null while
some of the object's *fields still hold their default values* — the compiler and CPU are free to
reorder the field writes in the constructor with the publishing write to the shared variable.
"Safe publication" means handing the reference over through something that establishes
happens-before: a `static` initializer, a `volatile` field or `AtomicReference`, a `final`
field of a properly constructed object, a lock (a `synchronized` block or a `Lock` used by
*both* writer and reader), or a concurrent collection / `BlockingQueue`. `final` fields get a
special guarantee — once the constructor finishes, every thread that sees the reference also sees
the correct values of its `final` fields (and of anything reachable only through them) even
across a data race — but only if `this` does not *escape* during construction (registering a
listener, starting a thread, or storing `this` in a static from inside the constructor hands
other threads a partially built object). This is the same visibility rule [Q74](#name-thread-safe-singleton-implementation) relies on for
double-checked locking and [Q67](#real-synchronized-volatile) for `volatile`; on x86 the anomaly is rare to observe, which is
exactly why the bug survives testing and appears on ARM servers.

**Example:**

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

**Why it's a trap:** "it works on my machine" is *precisely* what unsafe publication looks like,
because the reordering is hardware- and JIT-dependent. Candidates who say "volatile is only for
flags" miss that its real role is the happens-before edge that makes the *rest* of an object
visible.

#### Q71. 🟡 When would you pick `ReentrantLock` (or `StampedLock`) over `synchronized`? {#pick-reentrantlock-stampedlock-synchronized}
**Answer:** `synchronized` is the right default: it releases the monitor automatically even on
an exception, cannot be forgotten, and the JVM optimizes it heavily. Reach for
`java.util.concurrent.locks` only when you need something it cannot express: **`tryLock()` /
`tryLock(timeout)`** to avoid waiting forever (the practical tool for breaking deadlocks, S8),
**`lockInterruptibly()`** so a waiting thread can be cancelled, a **fair** ordering policy,
several **`Condition`** queues on one lock (a bounded buffer with separate `notFull` and
`notEmpty`), or **hand-over-hand** locking that doesn't fit a lexical block. The price is
discipline: the unlock *must* be in a `finally`, or one exception leaves the lock held forever.
`ReadWriteLock` and `StampedLock` target read-heavy data: `StampedLock` adds an **optimistic
read** (read without locking, then `validate(stamp)`; retry under a real read lock if a writer
intervened), which can beat a read-write lock under high read contention — but it is **not
reentrant**, has no `Condition`s, and re-entering it from the same thread deadlocks itself. On
JDK 21–23, `synchronized` around blocking I/O also pins a virtual thread to its carrier ([Q80](#problem-virtual-threads-project-loom),
S11), which is a reason to use `ReentrantLock` there; JDK 24 (JEP 491) removed most of that
pinning, so the argument has weakened on current JDKs.

**Example:**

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

**Why it's a trap:** "`ReentrantLock` is faster" is the wrong headline — the throughput
difference is usually negligible on modern JVMs. The senior answer is about *capabilities*
(timeouts, interruption, conditions) and the added responsibility of unlocking correctly.

#### Q72. 🟡 Which thread-safe collections exist, and how do you build a producer-consumer with `BlockingQueue`? {#concurrent-collections-blockingqueue}
**Answer:** `Collections.synchronizedList/Map` wrap every call in one lock (and iteration still needs manual locking).
Prefer the `java.util.concurrent` collections: **`ConcurrentHashMap`** (lock-free reads, fine-grained writes, atomic
`compute`/`merge`/`putIfAbsent`; no `null` keys or values), **`CopyOnWriteArrayList`** (copies the array on every write: ideal
for rarely-changed lists such as listeners, terrible for frequent writes), **`ConcurrentLinkedQueue`**, and the
**`BlockingQueue`** family (`ArrayBlockingQueue`, `LinkedBlockingQueue`) whose `put` blocks when full and `take` blocks
when empty: the standard way to hand work from producer threads to consumer threads with **back-pressure** (a bounded
queue slows producers instead of exhausting memory).

**Example:**

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);       // bounded: back-pressure

Runnable producer = () -> { try { queue.put(readOrder()); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } };
Runnable consumer = () -> {
    try { while (true) process(queue.take()); }                   // blocks while empty
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};

ConcurrentHashMap<String, LongAdder> perUser = new ConcurrentHashMap<>();
perUser.computeIfAbsent("alice", k -> new LongAdder()).increment();   // atomic per key, no external lock
```

**Why it's a trap:** `if (!map.containsKey(k)) map.put(k, v)` on a `ConcurrentHashMap` is still a race between the two
calls; use `putIfAbsent`, `computeIfAbsent` or `merge`. An *unbounded* `LinkedBlockingQueue` hides a slow consumer until
`OutOfMemoryError`.

#### Q73. 🟡 Can class initialization itself deadlock, and how does a static initializer failure behave afterwards? {#class-initialization-itself-deadlock-static}
**Answer:** Yes. The JVM guarantees each class is initialized exactly once by holding an
initialization lock while the `static` initializers run (JLS §12.4.2). If class `A`'s static
initializer needs class `B`, and `B`'s needs `A`, and two different threads trigger `A` and `B`
first at nearly the same moment, each holds one class's init lock and waits for the other —
a deadlock made of *class loading*, not of any `synchronized` in your code. It is intermittent
because it needs that exact interleaving, and it is easy to miss in a thread dump: the classic
deadlock detector often reports nothing, but both stacks sit in `<clinit>` frames. A related trap
is failure behaviour: if a static initializer throws, the first user sees
`ExceptionInInitializerError`, and **every later use in that JVM** sees
`NoClassDefFoundError: Could not initialize class X` — the class is permanently poisoned until
restart, and the second error hides the original cause (search the logs for the *first* one).
Rules that prevent both: keep static initializers trivial, never start threads or do I/O in them,
and break cyclic static references with a lazy holder ([Q74](#name-thread-safe-singleton-implementation)).

**Example:**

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

**Why it's a trap:** candidates assume deadlocks require two explicit locks. The second
`NoClassDefFoundError` is the usual red herring in an incident: engineers chase a "missing jar"
that is actually present, when the real bug is the first, long-scrolled-away initializer error.

#### Q74. 🟡 Name the thread-safe Singleton implementation strategies, and explain why Bill Pugh / static inner class is generally preferred. {#name-thread-safe-singleton-implementation}
**Answer:** Four common approaches: (1) eager initialization — a `static final` field,
instantiated at class-load time, simple and thread-safe but always pays the construction cost
even if unused; (2) synchronized `getInstance()` — correct but serializes every call forever,
even after the instance exists; (3) double-checked locking with a `volatile` field — lazy and
fast after the first call, but easy to get wrong without `volatile` (see [Q67](#real-synchronized-volatile)); (4) Bill Pugh's
static inner holder class — a private static nested class holds the `static final` instance, and
the JVM only loads (and thus initializes) that nested class the first time it's referenced,
giving lazy initialization with no synchronization at all, guaranteed by the JVM's class-loading
thread-safety. It's preferred over double-checked locking because it gets laziness and thread
safety for free, without the subtlety that pattern requires. An `enum` with a single value is the
other commonly cited approach, and it is *not* simply equivalent to Bill Pugh: it's also
thread-safe and lazy by construction, but it additionally protects against two attacks Bill Pugh
does not — reflection (a caller can force a private constructor to run twice via
`Constructor.setAccessible(true)`, but the JVM guarantees an enum constructor runs exactly once
per constant) and deserialization (a hand-written singleton that implements `Serializable` can be
deserialized into a brand-new second instance unless you explicitly add `readResolve()`; enums
handle this correctly with no extra code). So the real ranking for a senior answer isn't "Bill
Pugh and enum are both fine" — it's "enum is strictly more robust against adversarial or
accidental duplication; Bill Pugh is the right choice mainly when the singleton can't be an enum
(e.g. it needs to extend another class)."

**Example:**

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

**Why it's a trap:** treating Bill Pugh and `enum` as interchangeably "the best" answer — an
interviewer probing further ("what about reflection?") is testing whether you actually know the
gap, not just the name of the pattern.

*See also:* [Design Patterns Q8](design-patterns.md#problem-singleton-solve-implement-thread) (when a Singleton is the right call at all) and [Design Patterns Q9](design-patterns.md#many-senior-engineers-treat-singleton) (why it is often an anti-pattern).

#### Q75. 🟡 Why are `ThreadLocal`s a poor fit for modern concurrent code, and what does `ScopedValue` change? {#threadlocal-poor-fit-modern-concurrent}
**Answer:** A `ThreadLocal` is a mutable, unscoped per-thread slot: anything can `set()` it, it
lives until someone remembers to `remove()` it, and on a pooled thread it silently leaks the
previous request's value into the next one ([Q75](#threadlocal-poor-fit-modern-concurrent)). It also costs memory per thread, which stops
being harmless at virtual-thread scale ([Q80](#problem-virtual-threads-project-loom)) — a million virtual threads means up to a million
copies of every `ThreadLocal` value — and `InheritableThreadLocal` copies values into every child
thread eagerly. `ScopedValue` (a preview API in JDK 21–24, final in JDK 25) fixes the design
rather than the symptom: the value is **immutable**, **bound for a bounded scope**
(`ScopedValue.where(KEY, v).run(...)`), automatically gone when that scope exits (no leak, no
`finally { remove(); }`), and **inherited cheaply** by threads forked inside the scope via
structured concurrency, without copying. The cost of switching: it is one-way (a callee can't
`set` a value the caller reads back — it can only rebind for a nested scope), so per-request
*context* (user, trace id, tenant) fits perfectly while per-thread *mutable caches* do not. Until
you can move, keep `ThreadLocal` usage tiny, wrap it in one class with a `try/finally` that
always clears it, and never store heavy objects in it.

**Example:**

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

**Why it's a trap:** the strong-sounding answer "ThreadLocal is fine, just call `remove()`"
ignores that correctness then depends on every code path remembering — the whole point of the
question is whether you can articulate *why* an unscoped mutable global-per-thread is the wrong
abstraction, not just recite the leak.

#### Q76. 🟡 What's the difference between using `ExecutorService` and creating raw `Thread` objects, and what's a common pitfall with the common fork-join pool? {#using-executorservice-creating-raw-thread}
**Answer:** `ExecutorService` decouples task submission from thread management — you submit
`Runnable`s or `Callable`s to a pool with a bounded (or virtual-thread-per-task) size, get back
`Future`s, and the pool handles reuse, queuing, and shutdown; raw `Thread` creation gives you none
of that and doesn't scale past a handful of threads. The common pitfall: `parallelStream()` and
`CompletableFuture`'s default async methods (`thenApplyAsync` without an explicit executor, etc.)
both use the shared `ForkJoinPool.commonPool()`, sized by default to
`availableProcessors() - 1` — submitting a blocking I/O call into it (a JDBC query, an HTTP call)
can starve *every other* parallel stream and default-async `CompletableFuture` in the entire JVM
process, since they all share that one pool, including ones in unrelated libraries you don't
control. Blocking work belongs in its own dedicated executor, sized for the blocking workload
(often much larger than CPU count, since blocked threads aren't consuming CPU).

**Example:**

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

**Why it's a trap:** the bug doesn't show up in the code that has it — it shows up as an
unrelated, seemingly random slowdown in a completely different part of the application that also
happens to use `parallelStream()` or default-async `CompletableFuture`.

#### Q77. 🟡 What is the difference between CPU-bound and I/O-bound workloads, and how does it change your thread-pool sizing? {#cpu-bound-o-bound-workloads}
**Answer:** A **CPU-bound** task keeps a core busy computing (parsing, hashing, compression, report generation): its
speed is limited by the number of cores, so more threads than cores only adds context-switching. An **I/O-bound** task
spends most of its time *waiting* (HTTP call, SQL query, disk, message broker): the thread is blocked and the CPU idle, so
you can run many more threads than cores to keep the hardware busy. The classic sizing formula is
`threads ≈ cores × (1 + wait time / compute time)`: with 8 cores and a task that waits 90 ms for every 10 ms of compute you
get about 80 threads, whereas a pure CPU task gets about 8 (or `cores + 1`). In practice you do not mix them: give CPU work
a small fixed pool (or `ForkJoinPool.commonPool()` / parallel streams) and blocking I/O its own, larger, *bounded* pool, so a
slow dependency cannot starve computation or exhaust every thread. Virtual threads change the I/O side: you can create one
per blocking task and stop sizing the pool by hand (see [Java Q80](java-core-jvm.md#problem-virtual-threads-project-loom)), but they do nothing for CPU-bound
work, which is still limited by cores. Measure before tuning: CPU near 100% with a short run queue means CPU-bound; low CPU
with many `WAITING` threads and growing latency means I/O-bound (see [Java Q90](java-core-jvm.md#profile-slow-cpu-hungry-java) for profiling).

**Example:**

```java
int cores = Runtime.getRuntime().availableProcessors();
ExecutorService cpuPool = Executors.newFixedThreadPool(cores);           // compute: ~cores
ThreadPoolExecutor ioPool = new ThreadPoolExecutor(                       // blocking calls: bigger but bounded
        50, 50, 60, TimeUnit.SECONDS, new ArrayBlockingQueue<>(500),
        new ThreadPoolExecutor.CallerRunsPolicy());                       // back-pressure instead of unbounded queue

CompletableFuture.supplyAsync(() -> patientApi.fetch(id), ioPool)         // wait on network
                 .thenApplyAsync(this::computeRiskScore, cpuPool);        // then crunch numbers
```

**Why it's a trap:** using one shared pool for everything lets a burst of slow HTTP calls occupy every thread so that
CPU work (and health checks) starve; and `newCachedThreadPool` for I/O has no upper bound, so a slow downstream turns into
an `OutOfMemoryError: unable to create native thread`. See [Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread) for the executor pitfalls.

#### Q78. 🟡 Parallel streams: how do they work, and when should you use them? {#parallel-streams-when-worth-it}
**Answer:** `parallelStream()` (or `.parallel()`) splits the source into chunks (via a `Spliterator`), processes them on
several threads of the **`ForkJoinPool.commonPool()`** (size = number of cores − 1, plus the calling thread), then
combines the results. It pays off **only** for a large amount of **CPU** work, on an easily split source, with
operations that have **no shared state**. In every other case it is slower or wrong. By default stay sequential: go
parallel for heavy CPU work on a large collection, after measuring, and never for network calls.

**Example:**

```java
// Good candidate: many elements, CPU work, splittable source, no shared mutation
BigDecimal totalRisk = positions.parallelStream()          // ArrayList: O(1) splitting
        .map(riskEngine::computeVaR)                         // heavy, pure computation
        .reduce(BigDecimal.ZERO, BigDecimal::add);           // associative operation, correct identity

// Wrong: non-thread-safe shared state
List<String> out = new ArrayList<>();
names.parallelStream().map(String::toUpperCase).forEach(out::add);   // lost elements or ArrayIndexOutOfBoundsException
List<String> ok = names.parallelStream().map(String::toUpperCase).toList();   // the collector handles the merge

// Order: forEach does not respect order in parallel
IntStream.range(0, 5).parallel().forEach(System.out::print);         // e.g. 31042
IntStream.range(0, 5).parallel().forEachOrdered(System.out::print);  // 01234, but you lose part of the gain
```

**When it pays off: the grid to give.**

| Criterion | Favorable | Unfavorable |
|---|---|---|
| Volume × cost per element | large (rule of thumb: N × Q > 10,000) | a few hundred simple elements |
| Nature of the work | pure CPU | blocking I/O (HTTP, database, files) |
| Source | `ArrayList`, array, `IntStream.range` | `LinkedList`, `Stream.iterate`, `BufferedReader.lines` |
| Operations | stateless, associative | `sorted`, `distinct`, `limit`, `findFirst` on an ordered source |
| Context | batch, isolated computation | web server: the common pool is shared by the whole JVM |

**Pitfalls:**
- **I/O in a parallel stream**: the few common-pool threads stay blocked, and all other parallel streams and
  `CompletableFuture`s without an explicit application pool wait.
- **Badly written `reduce`**: the identity must be neutral. `reduce(1, Integer::sum)` in parallel adds 1 per chunk. The
  function must be associative (no subtraction).
- **Lost thread context**: `@Transactional`, `SecurityContext`, log MDC and `ThreadLocal` do not follow onto the pool
  threads.
- **Measure** before concluding (JMH): the cost of splitting and merging often exceeds the gain.
- Custom pool: `customPool.submit(() -> list.parallelStream()...).get()` works, but it is an implementation detail. For
  I/O, use `CompletableFuture`s on a dedicated pool or virtual threads instead.

See [Java Q55, stream pitfalls](java-core-jvm.md#common-ways-stream-pipeline-goes) and
[R34, default pool](java-core-jvm.md#completablefuture-create-own-thread-pool).

#### Q79. 🟡 Walk through `thenApply` vs `thenCompose` vs `thenCombine` on `CompletableFuture`, and name a common pitfall. {#thenapply-thencompose-thencombine-completablefuture-name}
**Answer:** `thenApply` transforms the result with a plain function (`T -> U`) — use it when the
next step isn't itself async. `thenCompose` flattens a step that *returns* another
`CompletableFuture` (`T -> CompletableFuture<U>`) — the async equivalent of `flatMap`; using
`thenApply` here would give you a `CompletableFuture<CompletableFuture<U>>`, which almost always
means whoever consumes it forgot to unwrap a layer. `thenCombine` joins two *independent* futures
once both complete, running a `BiFunction` over both results. The common pitfall is calling
`.get()` or `.join()` on a future inside another future's callback (or worse, on a request
thread) — that blocks a thread waiting on async work, which defeats the purpose and, on the
common pool, risks the same starvation as [Q78](#parallel-streams-when-worth-it). Compose the chain instead of blocking mid-chain.

**Example:**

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

**Why it's a trap:** the compiler happily accepts the `thenApply` version with a nested future —
it's a type-shape bug, not a syntax error, so it only surfaces when a caller tries to use the
result and gets a `CompletableFuture` where they expected the actual value.

**Timeouts and fallback:** `future.orTimeout(2, TimeUnit.SECONDS).exceptionally(ex -> fallback)` bounds the wait and
supplies a fallback value if the call fails or times out.

#### Q80. 🟡 What problem do virtual threads (Project Loom) actually solve, and where do they still fall over? {#problem-virtual-threads-project-loom}
**Answer:** Platform threads are thin wrappers around OS threads — expensive to create
(megabyte-scale stacks) and limited in number (thousands, not millions), which is why
high-concurrency I/O-bound servers historically reached for reactive/async programming
(callbacks, `CompletableFuture` chains, WebFlux) to avoid blocking a scarce thread on a slow
network call. Virtual threads are JVM-managed, cheap (kilobytes, millions possible), and when a
virtual thread blocks on I/O, the JVM unmounts it from its carrier platform thread and frees that
platform thread to run other virtual threads — so you get to write ordinary blocking, sequential
code (`InputStream.read()`, JDBC calls) and still get reactive-style scalability under the hood,
without restructuring the code into callbacks. The two places this still bites in production: (1)
a virtual thread that blocks *inside* a `synchronized` block cannot be unmounted — it pins its
carrier thread instead, silently reproducing the old thread-starvation problem (see S11); and (2)
because virtual threads are so cheap that people spin up millions of them, any per-thread state
that used to be "free" at platform-thread scale — most commonly a `ThreadLocal` holding a large
object — stops being free, since it's now multiplied by orders of magnitude more threads, and
`ThreadLocal` was never designed with that cardinality in mind.

**Example:**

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

**Why it's a trap:** "virtual threads make blocking code free" is only true until a
`synchronized` block or an oversized `ThreadLocal` is on the hot path — an interviewer asking
"what could go wrong?" is checking whether you know the two concrete failure modes, not just the
headline benefit.

#### Q81. 🟡 When would you choose virtual threads over a reactive stack (WebFlux) for a high-concurrency I/O-bound service, and vice versa? {#virtual-threads-reactive-stack-webflux}
**Answer:** Virtual threads ([Q80](#problem-virtual-threads-project-loom)) win when the codebase, its libraries, and its debugging tooling
assume blocking, synchronous code — most JDBC drivers, most existing business logic, stack traces
that read top-to-bottom — and you want reactive-scale concurrency without a full reactive
rewrite; you get that scalability essentially "for free" on unmodified blocking code, and thread
dumps stay readable. Reactive/WebFlux still wins when you need actual backpressure semantics (a
slow consumer explicitly signaling a fast producer to slow down — virtual threads don't give you
this, since each virtual thread still runs whatever synchronous code you wrote, with no signal to
the producer to slow down), or when your data sources are already fully non-blocking end-to-end
(R2DBC, reactive Mongo) and rewriting them as blocking would throw that away. In practice: default
to virtual threads for typical CRUD/proxy/orchestration services now that they're stable and
blocking libraries "just work" on them; reach for reactive specifically when backpressure or a
fully non-blocking pipeline is the actual requirement, not a default choice made because
"reactive is the modern way."

**Example:**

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

**Why it's a trap:** "just use virtual threads everywhere, reactive is obsolete now" is an
overcorrection — it's right for the common CRUD case but wrong the moment backpressure or an
already-reactive downstream is a genuine requirement, and a senior answer names that boundary
instead of picking a universal winner.

### 12. JVM memory & garbage collection {#topic-memory-gc}

**Think of it like this:** the stack is your desk (small, fast, cleared when you finish a task); the heap is a big warehouse; the garbage collector is the cleaning crew that throws away boxes nobody points to anymore. A "leak" is a box that something still points to by mistake.

```java
Order o = new Order();   // `o` on the stack (desk), the Order object on the heap (warehouse)
```

#### Q82. 🟢 Heap or stack: what lives where? {#heap-vs-stack}
**Answer:** The **stack** is per thread: it holds one *frame* per method call, with local variables, primitives and
**references**. It is freed automatically when the method returns. The **heap** is shared by all threads: it holds **all
objects** (and arrays), and the garbage collector frees it.

| | Stack | Heap |
|---|---|---|
| Content | frames: local variables, primitives, references, return address | objects, arrays, string pool (since Java 7) |
| Scope | one thread | the whole JVM |
| Lifetime | that of the method call | until the object is unreachable |
| Release | automatic, on pop | garbage collector |
| Size | small, `-Xss` (often 512 KB to 1 MB) | large, `-Xms` / `-Xmx` |
| Speed | near-free allocation | fast allocation (TLAB), but GC cost |
| Thread-safety | natural: nothing is shared | to be managed |
| Error when full | `StackOverflowError` | `OutOfMemoryError: Java heap space` |

**Example:**

```java
void book(int qty) {                   // qty: primitive, in book's frame (stack)
    Trade t = new Trade("T1", qty);    // t: reference on the stack; the Trade object: on the heap
    List<Trade> batch = List.of(t);    // a 2nd reference to the same heap object
    repo.save(t);                      // new frame pushed for save, popped on return
}                                      // book's frame popped: the Trade object becomes eligible for GC
```

**Pitfalls:**
- "Primitives are on the stack" is only true for **local variables**. An `int` field of an object lives in the object,
  hence on the heap.
- Java passes everything **by value**: for an object, the reference is copied. Reassigning the parameter changes nothing
  for the caller; modifying the object does.
- The JIT can avoid a heap allocation thanks to *escape analysis* (an object that does not leave the method).

**Real use:** diagnosing: `StackOverflowError` -> recursion; `OutOfMemoryError` -> heap dump and Eclipse MAT. In a
container, total memory = heap + metaspace + thread stacks + native memory: hence `-XX:MaxRAMPercentage=75` rather than
100%. Memory area details: [R48](java-core-jvm.md#java-memory-management-different-jvm).

#### Q83. 🟡 What are strong, soft, weak and phantom references, and when are they useful? {#strong-soft-weak-phantom-references}
**Answer:** A normal variable is a **strong** reference: the object cannot be collected while one exists. `WeakReference`
does not prevent collection: the next GC clears it as soon as nothing strong points to the object, which suits
canonicalizing maps (`WeakHashMap`, listener registries) and "don't keep this alive for me". `SoftReference` is cleared
only when memory is tight, a (now rarely recommended) cache strategy; real caches (Caffeine) with size/time limits are
better. `PhantomReference` + `Cleaner` run cleanup after an object is collected, the modern replacement for
`finalize()`. Always check `get()` for `null`, since the referent may be gone at any time.

**Example:**

```java
WeakReference<byte[]> ref = new WeakReference<>(new byte[10_000_000]);
System.gc();
System.out.println(ref.get());          // very likely null: nothing else held the array

Map<Session, Metadata> meta = new WeakHashMap<>();   // entry disappears when the Session key is collected

Cleaner cleaner = Cleaner.create();
Cleaner.Cleanable c = cleaner.register(resourceOwner, () -> nativeFree(handle));   // safety net only
```

**Why it matters:** an ordinary `HashMap` used as a cache keeps every key forever: a classic "memory leak despite GC"
(see the leak question). `WeakHashMap` is fixed only if the *value* does not strongly reference its key.

#### Q84. 🟡 Explain reachability analysis and GC roots, and name two garbage collection algorithms. {#reachability-analysis-gc-roots-name}
**Answer:** The JVM doesn't use reference counting; it periodically traces reachability from a
fixed set of **GC roots** — local variables and parameters on the stack of each live thread,
static fields, JNI references held by native code, and a few others (active monitors, JVM
internal references) — following every reference transitively. Anything not reachable from a
root is garbage, regardless of how many objects reference each other (which is why reference
cycles aren't a leak in Java, unlike naive reference counting — two objects that only reference
each other but that nothing else reaches are still collected together). Two named algorithms:
**G1 (Garbage First)**, the default since Java 9, which divides the heap into fixed-size regions
and collects the ones with the most garbage first, aiming for a configurable pause-time goal
rather than a fixed generation layout; and **ZGC**, a low-latency concurrent collector
(sub-millisecond target pauses even on very large heaps, using colored pointers and load barriers
to do marking and relocation concurrently with application threads) whose pause time stays
roughly flat regardless of heap size, unlike G1's pauses which still grow somewhat with live-set
size.

**Example:**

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

**Why it's a trap:** candidates from a reference-counted-language background (Python, Swift,
Objective-C) sometimes assume Java has the same cycle-leak problem those languages have without
a cycle collector — Java's tracing GC never had that problem in the first place.

#### Q85. 🟡 Walk through choosing between G1, ZGC, and Shenandoah for a latency-sensitive service. {#choosing-g1-zgc-shenandoah-latency}
**Answer:** Start from the actual constraint, not the collector name: G1 is the safe default —
mature, well-understood, region-based, tunable pause-time goals (`-XX:MaxGCPauseMillis`) — and is
fine for most services where "occasional tens-of-milliseconds pause" is acceptable. If the
service has a hard sub-10ms (or sub-millisecond) pause budget regardless of heap size — a trading
system, a real-time bidding path — ZGC and Shenandoah are the concurrent, low-pause collectors,
doing marking and compaction concurrently with application threads instead of stopping the world
for them; ZGC in particular scales pause time independently of heap size (via colored pointers
and load barriers, see [Q85](#choosing-g1-zgc-shenandoah-latency)), so it stays flat even on very large (hundreds of GB) heaps, whereas
G1's stop-the-world pauses still creep up somewhat with a larger live set. The trade-off for both
concurrent collectors is somewhat higher CPU overhead (concurrent work competes with application
threads for cores) and, historically, a throughput cost versus G1 — though that gap has narrowed
significantly in recent JDK versions. The interview-worthy answer states the actual latency
requirement first (a number, in milliseconds, tied to an SLO), then picks the collector that fits
it, rather than defaulting to "ZGC is newer so it's better" — a batch ETL job with no user-facing
latency requirement gets nothing from ZGC's low pauses and pays its CPU overhead for no benefit.

**Example:**

```yaml
# G1 — safe default, tunable pause goal:
-XX:+UseG1GC -XX:MaxGCPauseMillis=200

# ZGC — sub-millisecond pauses, flat regardless of heap size, more CPU overhead:
-XX:+UseZGC

# Choosing between them isn't a flag decision, it's an SLO decision:
# "p99 request latency must stay under 15ms" -> ZGC is a candidate.
# "occasional 100ms pause is acceptable, we care more about throughput" -> G1.
```

**Why it's a trap:** picking a collector by reputation ("ZGC is the fastest") instead of by the
service's actual latency SLO is a red flag — a batch job with no latency requirement gains
nothing from ZGC and pays its overhead for free, while a service with a genuine sub-10ms budget
that stays on G1 "because it's the default" is under-serving its own requirement.

#### Q86. 🟡 Java has garbage collection — how does a memory leak still happen? {#java-has-garbage-collection-memory}
**Answer:** GC only reclaims *unreachable* objects; a "leak" in Java is really unintentional
reachability — something still holds a reference to objects no one needs anymore, so they never
become eligible for collection. Classic causes: a `static` collection (cache, listener list) that
only grows and is never pruned; registered listeners/callbacks never unregistered, keeping the
whole object graph they close over alive; and `ThreadLocal` values not cleared before a thread is
returned to a pool — since pooled threads live indefinitely, anything left in their `ThreadLocal`
map lives with them, which is a particularly nasty leak in app-server thread pools because it's
invisible until the heap has been growing for days. Virtual threads ([Q80](#problem-virtual-threads-project-loom)) don't remove this risk;
they can make it worse in volume, since a `ThreadLocal` misuse that was bounded by "a few hundred
platform threads in the pool" is unbounded by "however many virtual threads happen to be alive
right now" if the value is never cleared.

**Example:**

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

**Why it's a trap:** "GC handles memory for me" is the assumption that gets challenged here —
the interviewer wants to hear that a leak is a reachability bug the *application* owns, not
something a garbage collector could ever be expected to detect or fix.

**Diagnosing a leak:** `jcmd <pid> GC.heap_dump /tmp/heap.hprof`, then Eclipse MAT (*dominator tree* and *Leak Suspects*).
Typical signal: Old Gen rising after every full GC.

#### Q87. 🟡 What's the difference between `StackOverflowError` and `OutOfMemoryError`, and where does each actually come from? {#stackoverflowerror-outofmemoryerror-each-come}
**Answer:** Both are `Error`s (not `Exception`s — the JVM is signaling something the application
generally shouldn't try to recover from), but they come from different memory regions.
`StackOverflowError` happens when a single thread's call stack exceeds its fixed size — almost
always unbounded or excessively deep recursion; increasing `-Xss` delays it but a genuine
infinite-recursion bug will still hit it eventually, just later. `OutOfMemoryError` happens on
the heap (`OutOfMemoryError: Java heap space`, when live objects plus garbage exceed the
configured heap and GC can't free enough), or in metaspace (`OutOfMemoryError: Metaspace`, from
loading too many classes — a classic classloader leak symptom, see S12), or even from too many
threads (`OutOfMemoryError: unable to create new native thread`, hitting an OS thread limit,
which is one more reason virtual threads ([Q80](#problem-virtual-threads-project-loom)) changed the failure mode of high-concurrency code —
that specific error becomes far less likely when threads are cheap) — the specific message after
the colon is the first thing to read, since the fix differs completely by region.

**Example:**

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

**Why it's a trap:** candidates sometimes reach for "increase the heap" or "increase the stack
size" as a universal fix for both — that treats the symptom, not the region-specific root cause,
and both errors keep recurring (just later) if the underlying algorithm is genuinely unbounded.

**Typical causes of a `StackOverflowError`:**

```java
// 1. Recursion without a base case
static int depth(int n) { return depth(n + 1); }

// 2. Correct recursion that is too deep: a linked list of a million nodes
static int length(ListNode n) { return n == null ? 0 : 1 + length(n.next); }

// Fix: iterative version, constant stack depth
static int lengthIter(ListNode n) {
    int len = 0;
    for (; n != null; n = n.next) len++;
    return len;
}

// 3. The most frequent real case: JPA bidirectional relationship + generated toString/equals/JSON
@Entity class Order  { @OneToMany(mappedBy = "order") List<OrderLine> lines; /* toString() includes lines */ }
@Entity class OrderLine { @ManyToOne Order order; /* toString() includes order */ }
// order.toString() -> line.toString() -> order.toString() -> ... -> StackOverflowError
// Jackson: "Infinite recursion (StackOverflowError)" -> @JsonManagedReference / @JsonBackReference, or a DTO
```

- Java does **not** optimize tail recursion: even "tail" recursion consumes one frame per call.
- Raising `-Xss` only postpones the problem, and multiplies the reserved memory by the number of threads.
- The stack trace is truncated (1,024 lines by default): look for the repeating pattern.
- Lombok `@Data` / `@ToString` on bidirectional entities: exclude the inverse side (`@ToString.Exclude`). Deep tree
  traversal: explicit stack (`ArrayDeque`). See also [Scenario S10](java-core-jvm.md#newly-deployed-feature-crashes-stackoverflowerror).

### 13. JVM internals & performance {#topic-jvm-internals}

**Think of it like this:** the JVM watches which recipes you cook most often and writes them as a fast, memorized routine (JIT). To find why the kitchen is slow, you measure first (profiler), you do not guess.

```bash
jcmd <pid> Thread.print     # what is every thread doing right now?
```

#### Q88. 🔴 How does class loading work, and what does JPMS (modules) add? {#class-loading-jpms-modules-add}
**Answer:** Classes are loaded lazily by a hierarchy of class loaders: **bootstrap** (core JDK), **platform**, and
**application** (your classpath), using **parent delegation** (ask the parent first). Application servers, Spring Boot
fat jars and plugin systems add their own loaders. A class is identified by its name **and** its loader, which is why
"`ClassCastException`: com.acme.Foo cannot be cast to com.acme.Foo" happens (two loaders loaded the same class), and
why redeploying in a container can leak memory through a class loader kept alive by a thread or a static reference.
**JPMS** (Java 9 modules) adds **strong encapsulation**: a `module-info.java` declares what it `requires` and which
packages it `exports`; non-exported packages are inaccessible even if public, and reflection needs `opens`. It
detects split packages and missing dependencies at startup. Most Spring applications still run on the classpath, but
JPMS is what keeps JDK internals closed (hence `--add-opens` flags) and enables custom minimal runtimes with `jlink`.

**Example:**

```java
module com.acme.billing {
    requires java.sql;
    exports com.acme.billing.api;          // public API
    opens com.acme.billing.model to com.fasterxml.jackson.databind;   // reflection for Jackson only
}
```

#### Q89. 🔴 What does the JIT compiler do, and what are escape analysis and deoptimization? {#jit-compiler-escape-analysis-deoptimization}
**Answer:** The JVM starts by **interpreting** bytecode and profiling it. Hot methods are compiled by **C1** (fast,
light optimization), then the hottest by **C2** (or Graal) with aggressive optimizations based on the observed
profile: **inlining** (the most important one, it enables the rest), loop unrolling, and devirtualizing interface calls
that only ever saw one implementation. **Escape analysis** checks whether an object can leave the method or thread; if
not, the JIT can avoid allocating it on the heap (**scalar replacement**) and remove its locks. When an assumption
breaks (a second implementation gets loaded, an "impossible" branch is taken), the JVM **deoptimizes** back to the
interpreter and recompiles later. Consequences: performance needs **warm-up**; microbenchmarks without **JMH** are
misleading (dead-code elimination, no warm-up); and megamorphic call sites (many implementations) are slower.

**Example:**

```yaml
-XX:+UnlockDiagnosticVMOptions -XX:+PrintCompilation
   1203  412   4   com.acme.Pricing::finalPrice (58 bytes)        <- C2 (tier 4)
   1890  412   4   com.acme.Pricing::finalPrice   made not entrant   <- deoptimized
```

#### Q90. 🔴 How do you profile a slow or CPU-hungry Java service in production? {#profile-slow-cpu-hungry-java}
**Answer:** Start from metrics (CPU, GC pause time, allocation rate, thread pools) to know which resource is
saturated. Then use **low-overhead profilers** you can run in production: **Java Flight Recorder** (built into the
JDK, about 1% overhead: `jcmd <pid> JFR.start duration=60s filename=rec.jfr`, then open it in JDK Mission Control)
gives CPU samples, allocations, locks, GC and I/O; **async-profiler** gives accurate CPU, allocation and lock
**flame graphs** without safepoint bias. Read the flame graph from wide to narrow: wide frames are where time goes.
For "it's slow but CPU is low", look at wall-clock profiles, lock contention and thread dumps (`jcmd <pid>
Thread.print`) for threads waiting on the pool, the database or locks. Compare before and after a change rather than
trusting intuition.

**Example:**

```text
./asprof -e cpu -d 30 -f cpu.html <pid>
flame graph: 41% in com.fasterxml.jackson...serialize  <- serializing a 5 MB response per request
./asprof -e alloc -d 30 -f alloc.html <pid>
```

#### Q91. 🔴 How do you benchmark Java code correctly? {#benchmark-jmh-microbenchmark}
**Answer:** A naive `System.nanoTime()` around a loop lies: the JIT hasn't warmed up yet, dead-code elimination removes
work whose result is unused, constant folding precomputes inputs, and GC/CPU frequency add noise. Use **JMH** (Java
Microbenchmark Harness), which runs warm-up iterations, several forks (fresh JVMs), and provides a `Blackhole` to
consume results. Report error bars, compare *relative* numbers on the same machine, and benchmark with realistic input
sizes. For whole-service performance, microbenchmarks are the wrong tool: use load tests and profiling.

**Example:**

```java
@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime) @OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 5) @Measurement(iterations = 5) @Fork(2)
public class ConcatBench {
    String a = "order-", b = "42";

    @Benchmark public String plus()    { return a + b; }
    @Benchmark public String builder() { return new StringBuilder().append(a).append(b).toString(); }
}
// run: java -jar target/benchmarks.jar   (generated by the jmh-java-benchmark-archetype)
```

**Why it matters:** a result like "version A is 3x faster" without warm-up and forks is usually a measuring mistake; also
the real-world bottleneck is almost never the thing you microbenchmarked.

#### Q92. 🔴 GraalVM native image vs a regular JVM — when is it worth it? {#graalvm-native-image-regular-jvm}
**Answer:** Native image compiles the application ahead of time into a standalone executable under a **closed-world
assumption**: everything reachable must be known at build time. Gains: startup in tens of milliseconds and a much lower
memory footprint, which fits serverless functions, CLIs and scale-to-zero workloads. Costs: long builds, reflection,
proxies and resources must be declared (Spring Boot 3 AOT generates most hints, but libraries without metadata need
manual configuration), weaker peak throughput than a warmed-up C2 JIT unless you use profile-guided optimization, and
a different runtime to debug and monitor. For long-running services on Kubernetes, a regular JVM with **Class Data
Sharing (AppCDS)**, **CRaC** checkpoint/restore, or the Leyden AOT cache in recent JDKs often gives most of the
startup win with fewer constraints.

#### Q93. 🔴 Why do native images use so little memory and start so fast, and what do you give up? {#native-images-little-memory-start}
**Answer:** A normal JVM does at runtime what a native image did once at build time. At startup the JVM loads and
verifies classes, interprets bytecode, profiles it, and compiles hot methods with C1/C2 on background threads; that
costs time (hundreds of ms to seconds) and memory (Metaspace for class metadata, the JIT code cache, profiling data,
compiler threads and their scratch memory, often 100-300 MB on top of the heap). **Native Image** moves that work to the
build: a **points-to analysis** finds everything reachable from `main` (the *closed world*) and **drops the rest**
(unused classes, methods, even JDK parts); selected classes are **initialized at build time** and the resulting object
graph is written into the executable as an **image heap snapshot**, so the app starts with its state already built; the
code is machine code from the start (no interpreter, no JIT, no warm-up), and a small runtime ("Substrate VM") with a
simple **Serial GC** and a small default heap replaces the full HotSpot. Result: typically ~20-50 ms startup and a
resident set several times smaller than the same app on a JVM.
What you give up: **peak throughput** (C2 optimizes with real runtime profiles; native code is compiled blind unless you
feed it a profile with **PGO**, Oracle GraalVM), **build time and RAM** (minutes and several GB per build), **dynamic
features** (reflection, proxies, resources and JNI must be known at build time), and **tooling** (no JFR/attach/`jcmd`
parity, different debugging). It is a startup-and-footprint optimization, not a general speed-up.

**Example:**

```bash
# Same Spring Boot service, measured after startup + one request (indicative numbers)
java -jar app.jar          # startup ~2.5 s   RSS ~380 MB
./target/app               # startup ~0.05 s  RSS ~70 MB
ps -o rss= -p <pid>        # resident memory in KB
```

#### Q94. 🔴 How do you build a Spring Boot 3 application as a native image, step by step? {#build-spring-boot-3-application}
**Answer:**

1. **Install a GraalVM JDK** (21+ for Boot 3.x) and check it: `sdk install java <graalvm-version>`, then
   `java -version` and `native-image --version` (use Oracle GraalVM for PGO and G1; GraalVM CE otherwise).
2. **Use the Spring Boot AOT build.** `spring-boot-starter-parent` already defines the `native` profile and registers
   `native-maven-plugin`; Gradle needs the `org.graalvm.buildtools.native` plugin. At build time Spring runs **AOT
   processing**: it evaluates conditions and generates bean-definition code plus the reflection/proxy/resource **hints**
   instead of discovering them at runtime.
3. **Build the executable:** `mvn -Pnative native:compile` (Gradle: `./gradlew nativeCompile`). The binary lands in
   `target/`; expect a few minutes and 4-8 GB of RAM.
4. **Or build a container image directly** with Cloud Native Buildpacks, no local GraalVM needed:
   `mvn -Pnative spring-boot:build-image` (Gradle: `./gradlew bootBuildImage`).
5. **Fix missing metadata.** Anything resolved dynamically (reflection, JSON mapping of your own classes, resource
   bundles, `Class.forName`, JDK proxies) must be declared. First choice: Spring's hints (`@RegisterReflectionForBinding`,
   `@ImportRuntimeHints` with a `RuntimeHintsRegistrar`); for libraries, check the **GraalVM reachability metadata
   repository** (pulled in automatically by the plugin); last resort: run the app on the JVM with the **tracing agent**
   to generate the JSON config, then keep only what you need.
6. **Test in native mode**, not only on the JVM: `mvn -PnativeTest test` (Gradle: `./gradlew nativeTest`) runs the test
   suite compiled as a native image; run the produced binary against a smoke test in CI.
7. **Ship it small.** A multi-stage Dockerfile copying the binary into a minimal base (distroless/`scratch` with a
   static or mostly-static link: `--static --libc=musl` or `--static-nolibc`). Set `-Xmx`-style limits with native flags
   (`-Xmx`, `-Xms` are supported by the Serial GC in the image) and verify RSS and startup against the JVM baseline.
8. **Tune only if needed:** quick-build mode `-Ob` for dev, `-O3`/**PGO** for production throughput
   (`--pgo-instrument`, run a representative load, rebuild with `--pgo=default.iprof`), `--gc=G1` on Oracle GraalVM when
   Serial GC pauses hurt on larger heaps.

**Example:**

```xml
<!-- pom.xml: parent already provides the "native" profile; extra build args go here -->
<plugin>
  <groupId>org.graalvm.buildtools</groupId>
  <artifactId>native-maven-plugin</artifactId>
  <configuration>
    <buildArgs>
      <buildArg>-Ob</buildArg>   <!-- faster dev builds; remove for production -->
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
        hints.reflection().registerType(InvoiceDto.class, MemberCategory.values()); // read by Jackson via reflection
        hints.resources().registerPattern("templates/*.html");                      // loaded from the classpath
    }
}
```

```bash
# Generate hints for a library without metadata: exercise the app on the JVM with the agent
java -agentlib:native-image-agent=config-output-dir=src/main/resources/META-INF/native-image -jar app.jar
```

#### Q95. 🔴 How can you reduce JVM startup time and warm-up without moving to a native image? {#reduce-jvm-startup-cds-crac}
**Answer:** Options from cheapest to most invasive: (1) **less work at startup**: lazy beans, fewer classpath scans,
trimmed dependencies; (2) **Class Data Sharing (CDS / AppCDS)**: archive the parsed form of your loaded classes so the JVM
maps them instead of reloading (`-XX:ArchiveClassesAtExit`, then `-XX:SharedArchiveFile`; automatic dynamic archiving
in recent JDKs), typically a sizeable startup gain at no code change; (3) **tiered compilation tuning** for short-lived
processes; (4) **CRaC** (Coordinated Restore at Checkpoint): snapshot a warmed-up JVM and restore it in milliseconds
(needs a CRaC-enabled JDK, and resources like sockets must be closed/reopened around the checkpoint); (5) **GraalVM native
image** for the best startup/memory but with build-time cost and runtime trade-offs (see the native image questions).

**Example:**

```bash
# AppCDS: train once, then reuse
java -XX:ArchiveClassesAtExit=app.jsa -jar app.jar          # run a typical workload, then exit
java -XX:SharedArchiveFile=app.jsa -jar app.jar             # faster startup, same code

# Spring Boot 3.3+: extract the fat jar first, then train the CDS archive from the extracted layout
java -Djarmode=tools -jar app.jar extract --destination app
```

**Why it matters:** for serverless or short-lived jobs, "CDS first, native image only if you still need more" is a pragmatic
answer that avoids the native image's closed-world pain.

### 14. Build tools: Maven & Gradle {#topic-build-tools}

**Think of it like this:** a build tool is a project manager: it downloads the libraries you declare, compiles, tests and packages in the right order, the same way on every machine.

```bash
mvn clean verify     # compile + test + package, from scratch
```

#### Q96. 🟢 Maven or Gradle: what are the differences, and what does the same dependency look like? {#maven-vs-gradle}
**Answer:** Maven is declarative (XML, fixed lifecycle, strong conventions); Gradle is programmable (Kotlin or Groovy DSL), incremental and has a build cache, so it is faster on large projects but gives more freedom. Maven follows a fixed lifecycle (`validate → compile → test → package → verify → install → deploy`), and `mvn verify` runs everything up to `verify`. Gradle runs a task graph (`./gradlew build`), only reruns what changed, and distinguishes `api` (dependency exposed to consumers) from `implementation` (hidden dependency).

**Example:**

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

**Comparator in practice:** to sort on several criteria, chain comparators; a classic pitfall is subtraction.

```java
record Trade(String desk, BigDecimal notional, Instant time) {}

trades.sort(Comparator.comparing(Trade::desk)
        .thenComparing(Trade::notional, Comparator.reverseOrder())
        .thenComparing(Trade::time));
// Comparable: the natural order, written in the class (compareTo); Comparator: external orders, as many as you like

// Pitfall: (a, b) -> a.qty - b.qty overflows with large integers or negatives -> Integer.compare(a.qty, b.qty)

// PECS: Producer Extends, Consumer Super
static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (T t : src) dest.add(t);       // src produces Ts (extends), dest consumes Ts (super)
}
List<Number> numbers = new ArrayList<>();
copy(numbers, List.of(1, 2, 3));       // T = Integer, and a List<Number> accepts Integers
// List<? extends Number>: you can read Numbers from it, but not add to it (except null)
```

#### Q97. 🟢 What is Maven for, and what does it give you over building by hand? {#maven-what-is-it-for}
**Answer:** Maven is a **build and dependency-management tool** driven by a declarative `pom.xml`. It gives you: (1) **dependency resolution**: you declare `groupId:artifactId:version` and Maven downloads it and its transitive dependencies from a repository (Central, or your Nexus/Artifactory) into `~/.m2`; (2) a **standard layout** (`src/main/java`, `src/test/java`, `target/`) and a **standard lifecycle**, so any developer or CI can run `mvn verify` on any project; (3) **plugins** for compiling, testing, packaging, and more (Surefire, Failsafe, Spring Boot plugin, JaCoCo); (4) **inheritance and BOMs** (`<parent>`, `<dependencyManagement>`) to align versions across modules; (5) **reproducible releases** and publishing artifacts. It follows *convention over configuration*. Compared with Gradle: more rigid and verbose XML, but very predictable. Useful daily commands: `mvn dependency:tree` to debug version conflicts, and the Maven Wrapper (`./mvnw`) to pin the Maven version.

**Example:**

```xml
<project>
  <parent><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-parent</artifactId><version>3.4.0</version></parent>
  <groupId>com.acme</groupId><artifactId>orders</artifactId><version>1.0.0-SNAPSHOT</version>
  <dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>   <!-- version from the parent BOM -->
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
  </dependencies>
</project>
```

#### Q98. 🟢 Explain the Maven lifecycle: phases, goals, and what `mvn clean install` actually runs. {#maven-lifecycle-phases-goals}
**Answer:** Maven has three built-in lifecycles: **`clean`** (`clean`: delete `target/`), **`default`** (build and deploy) and **`site`** (documentation). The default lifecycle phases run **in order**, and running a phase runs all the earlier ones: `validate` → `compile` → `test` → `package` → `verify` → `install` → `deploy` (with others in between, such as `process-resources`, `test-compile`, `integration-test`). A **phase** is a stage; a **goal** is a task provided by a plugin (`compiler:compile`, `surefire:test`) that is **bound** to a phase (by default for the packaging type, or in your `<executions>`). So `mvn clean install` = `clean` lifecycle first, then everything up to `install` (compile, unit tests, jar, integration tests, copy to local `~/.m2`). `package` builds the artifact, `verify` runs checks (Failsafe integration tests, quality gates), `install` publishes locally, `deploy` uploads to the remote repository. Unit tests run in Surefire at `test`, integration tests in Failsafe at `integration-test`/`verify`.

**Example:**

```xml
<!-- bind a goal to a phase: run integration tests at `verify` -->
<plugin>
  <artifactId>maven-failsafe-plugin</artifactId>
  <executions><execution><goals><goal>integration-test</goal><goal>verify</goal></goals></execution></executions>
</plugin>
```
```bash
mvn clean package -DskipTests   # skip unit tests, still builds the jar
mvn verify                      # compile + unit + integration tests, no install
mvn surefire:test               # run one goal directly, without the lifecycle
```

#### Q99. 🟢 What are Maven dependency scopes, and how do they behave transitively? {#maven-dependency-scopes}
**Answer:** The scope controls **on which classpaths** a dependency is present and whether it is passed on to consumers. **`compile`** (default): everywhere, and transitive. **`provided`**: needed to compile and test but supplied at runtime by the container (Servlet API, Lombok); not packaged, not transitive. **`runtime`**: not needed to compile, only at run time (a JDBC driver); transitive. **`test`**: only for test compilation and execution (JUnit, Mockito, Testcontainers); never transitive. **`system`**: a local jar by path, deprecated, avoid. **`import`**: only inside `<dependencyManagement>` with `<type>pom</type>`, to import a BOM's version table (`spring-boot-dependencies`). Related: `<optional>true</optional>` means "I need it but my consumers don't inherit it", and `<exclusions>` removes an unwanted transitive dependency. Typical bug: a `test`-scoped library used in `src/main` (compile error), or a `provided` dependency missing at runtime in a plain jar (`NoClassDefFoundError`).

**Example:**

```xml
<dependencyManagement><dependencies>
  <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-dependencies</artifactId>
    <version>3.4.0</version><type>pom</type><scope>import</scope></dependency>   <!-- BOM import -->
</dependencies></dependencyManagement>

<dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope></dependency>
<dependency><groupId>jakarta.servlet</groupId><artifactId>jakarta.servlet-api</artifactId><scope>provided</scope></dependency>
<dependency><groupId>org.mockito</groupId><artifactId>mockito-core</artifactId><scope>test</scope></dependency>
```

## 🎯 Real-world scenarios

### S1. Production service throws `OutOfMemoryError: Java heap space` after a traffic spike {#production-service-throws-outofmemoryerror-java}
- **Symptoms:** The service was healthy for weeks, then during a marketing-driven traffic spike
  it starts throwing `OutOfMemoryError: Java heap space` and gets OOMKilled or restarted by the
  orchestrator.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Pull a heap dump on the next occurrence (`-XX:+HeapDumpOnOutOfMemoryError` should
  already be set in prod) and load it in a memory analyzer to find the dominator tree — what's
  retaining the most memory. Cross-check with monitoring: was this heap size always marginal and
  the spike just exposed it (scale the heap or add replicas), or did retained memory grow
  unboundedly with request volume (an actual leak, likely an unbounded cache or collection tied
  to request count)?
- **Example:**

  ```java
  // A classic accidental leak: caching per-request data in a static map that's
  // sized fine at low traffic but scales unboundedly with the traffic spike.
  static final Map<String, Response> responseCache = new HashMap<>(); // never evicted

  Response handle(Request req) {
      return responseCache.computeIfAbsent(req.key(), k -> compute(req));
  }
  ```

- **Resolution:** If it's genuinely undersized, raise `-Xmx` and/or add horizontal capacity. If
  it's a leak, fix the retaining reference (add eviction/bounding to the offending
  collection/cache, e.g. swap it for a bounded Caffeine cache) and redeploy; verify the heap now
  plateaus under sustained load instead of climbing.
- **Prevention:** Load-test with production-representative traffic before high-visibility events,
  alert on heap-usage trend (not just a threshold — a steady climb is the leak signature), and
  default new caches to a bounded implementation (Caffeine with a max size) rather than a plain
  `HashMap`.

</details>

### S2. The app freezes for several seconds at a time, seemingly at random {#app-freezes-several-seconds-time}
- **Symptoms:** No errors, no crashes, but latency graphs show periodic spikes where every
  request stalls for 2–5 seconds simultaneously, then recovers.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This pattern — everything pausing at once — is the signature of a stop-the-world
  GC pause, not application logic. Enable/check GC logs (`-Xlog:gc*`) and correlate pause
  timestamps against the latency spikes; if they line up, it's confirmed.
- **Example:**

  ```text
  [12.481s][info][gc] GC(42) Pause Full (Allocation Failure) 1998M->1950M(2048M) 2412.331ms
  ```

  A `Pause Full` line at 2+ seconds lining up exactly with a request-latency spike on the same
  timestamp is the confirming evidence — not a coincidence to explain away.

- **Resolution:** Depending on what the GC log shows: if pauses correlate with full GCs, the
  young generation may be undersized (too many objects promoted too early) — tune generation
  sizing before switching collectors. If pauses are frequent but the pause-time goal itself is
  too loose, tighten `-XX:MaxGCPauseMillis`. If the service has a genuinely strict latency budget
  the current collector can't hit even tuned, that's the case for moving to ZGC/Shenandoah ([Q85](#choosing-g1-zgc-shenandoah-latency)).
- **Prevention:** Ship GC pause metrics to the same dashboard as request latency so this
  correlation is a five-second check next time, not a fresh investigation; set a GC pause-time
  SLO alongside the request latency SLO.

</details>

### S3. `ConcurrentModificationException` appears intermittently in production logs {#concurrentmodificationexception-appears-intermittently-production-logs}
- **Symptoms:** A background job or request handler occasionally throws
  `ConcurrentModificationException`, but it's not reproducible locally and doesn't happen on
  every run.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Find every place the collection in the stack trace is iterated and every place
  it's structurally modified; intermittent means it only fails when a modification happens to
  land during an active iteration elsewhere — often a shared field iterated in one thread while
  another thread (a scheduled task, an event listener) adds/removes from it concurrently.
- **Example:**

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

- **Resolution:** If it's genuinely single-threaded logic with a bad remove-during-iterate
  pattern, switch to `Iterator.remove()` or `removeIf` ([Q47](#causes-concurrentmodificationexception-correct-fix)). If it's cross-thread access to shared
  mutable state, that's the real bug — either make access single-threaded (route through one
  executor), or move to a concurrent collection appropriate to the access pattern
  (`ConcurrentHashMap`, `CopyOnWriteArrayList` for read-heavy/write-light, which fits a listener
  list well since registration is rare and notification is frequent).
- **Prevention:** Treat any mutable collection reachable from more than one thread as a
  code-review flag; document ownership (which thread/component is allowed to mutate it) directly
  in the field's declaration.

</details>

### S4. A `HashMap`-backed lookup that used to be fast has gotten steadily slower over months {#hashmap-backed-lookup-used-fast}
- **Symptoms:** A cache or index keyed by a custom object type was fast at launch; response times
  for that lookup have crept up as the dataset grew, disproportionately to the growth in entry
  count.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check the key type's `hashCode()` implementation ([Q45](#happens-inside-hashmap-put-get)). A common bug:
  `hashCode()` was never overridden (falls back to `Object`'s identity hash, which is fine for
  distribution but breaks logical equality across separately-constructed instances) *or* was
  overridden incorrectly — e.g. based on a field that's constant or low-cardinality across most
  entries, collapsing most keys into a handful of buckets.
- **Example:**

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

- **Resolution:** Fix `hashCode()` to incorporate all fields used in `equals()` with good
  distribution (`Objects.hash(region, orderId)` is the safe default), and make sure `equals()`
  and `hashCode()` stay consistent (equal objects must have equal hashes). Verify by checking
  bucket distribution before/after, or simply re-measuring lookup latency at the same data
  volume.
- **Prevention:** Generate `equals()`/`hashCode()` with the IDE or `record`/Lombok rather than
  hand-writing them, and add a test that asserts reasonable hash distribution for any custom key
  type used in a hot-path map.

</details>

### S5. Heap usage climbs steadily and never comes back down, even under light load {#heap-usage-climbs-steadily-never}
- **Symptoms:** Heap usage after each GC cycle trends upward over days, unrelated to current
  traffic — a classic sawtooth-that-never-resets pattern on the memory graph.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is a leak, not a sizing problem (S1's spike scenario recovers between GCs;
  this doesn't). Heap dump plus dominator-tree analysis to find what's growing; the most common
  culprit is a `static` `Map`/`List` used as an ad-hoc cache with entries added on every request
  and never removed — check anything `static` first.
- **Example:**

  ```java
  static final Map<String, Session> activeSessions = new HashMap<>();

  void onLogin(String userId, Session session) {
      activeSessions.put(userId, session); // added on login...
      // ...but the logout handler was never wired up to remove it, so every
      // session that ever logged in stays reachable via this static map.
  }
  ```

- **See also:** [Design Patterns S2](design-patterns.md#heap-usage-climbs-steadily-days), same symptom with a different cause (an Observer list nobody unsubscribes from).
- **Resolution:** Add bounding/eviction to the offending collection (size cap, TTL, or switch to
  a proper cache library), or fix the underlying logic if entries should have been removed on
  some lifecycle event that isn't firing (e.g. a listener never unregistered — see [Q86](#java-has-garbage-collection-memory)).
- **Prevention:** Ban unbounded `static` mutable collections in code review as a default; require
  any intentional in-memory cache to state its bound and eviction policy explicitly.

</details>

### S6. CPU sits pegged near 100% with no proportional increase in request volume {#cpu-sits-pegged-near-100}
- **Symptoms:** CPU utilization spikes and stays high even as request throughput stays flat or
  drops; the service is still technically responding, just slowly.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Take a thread dump (or several, a few seconds apart) and look for threads
  `RUNNABLE` in the same hot method across samples — that's a busy-wait or tight retry loop, not
  I/O wait (which would show `WAITING`/`TIMED_WAITING`). A common cause: a retry loop with no
  backoff spinning against a failing dependency, or a polling loop with too short an interval.
- **Example:**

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

- **Resolution:** Add exponential backoff (with jitter) to the retry/poll loop, and cap retry
  attempts; if it's a genuine algorithmic hot loop, profile it (async-profiler / JFR) to find the
  actual inefficiency rather than guessing.
- **Prevention:** Never ship a retry loop without backoff and a max-attempts limit; add a
  thread-dump-on-high-CPU runbook step so this diagnosis is routine, not a fire drill.

</details>

### S7. Under load, requests start timing out even though downstream dependencies are healthy {#under-load-requests-start-timing}
- **Symptoms:** Latency and error rate climb sharply past a certain concurrent-request threshold,
  even though the database/downstream services show normal response times on their own
  dashboards.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Thread dump during the slowdown; look for many threads `WAITING` on the executor
  queue rather than actively running — that's thread-pool exhaustion, requests queuing behind a
  fixed-size pool rather than a downstream being slow. Check the pool's configured size against
  actual concurrent demand, and check whether any handler is doing blocking work on a pool sized
  for something else ([Q78](#parallel-streams-when-worth-it)'s common-pool trap, or a web server's request-handling pool being used
  for a slow blocking call).
- **Example:**

  ```java
  @Async // uses a small default executor sized for lightweight tasks
  CompletableFuture<Report> generateReport() {
      return CompletableFuture.completedFuture(slowJdbcQuery()); // blocks that small pool's thread
  }
  ```

- **Resolution:** Size the pool to the actual concurrency need (with a queue and rejection
  policy, not unbounded), or move blocking work off the request-handling pool onto a dedicated
  one sized for it, or move to virtual threads where "pool size" stops being the constraint for
  I/O-bound work ([Q80](#problem-virtual-threads-project-loom)).
- **Prevention:** Expose executor queue depth and active-thread count as metrics, not just
  request latency — queue depth climbing while downstream latency is flat is the specific signal
  for this failure mode, and it's invisible without that metric.

</details>

### S8. Two services (or two code paths) occasionally deadlock and stop making progress {#two-services-two-code-paths}
- **Symptoms:** A subset of requests simply hang forever — no error, no timeout fires, no
  crash — until the process is restarted.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Take a thread dump; the JVM explicitly detects and reports deadlocks in
  `jstack` output ("Found one Java-level deadlock"), naming the two threads and the locks each
  holds while waiting on the other.
- **Example:**

  ```java
  // Thread A:                          // Thread B:
  synchronized (accountA) {             synchronized (accountB) {
      synchronized (accountB) { ... }       synchronized (accountA) { ... } // opposite order -> deadlock
  }                                      }
  ```

- **Resolution:** Immediate mitigation is restarting the stuck instance (with alerting so it's
  not silent). The real fix is establishing a consistent lock acquisition order everywhere
  (always acquire lock A before lock B, never the reverse in any code path — e.g. always lock
  accounts in a fixed order such as by account id), or replacing multiple locks with one coarser
  lock, or using `tryLock()` with a timeout so a deadlock becomes a recoverable timeout instead of
  a permanent hang.
- **Prevention:** Keep lock ordering documented and enforced by convention (or a static analysis
  rule); prefer higher-level concurrency utilities (`java.util.concurrent` classes,
  `synchronized` on a single well-defined object) over hand-rolled multi-lock schemes.

</details>

### S9. A comparison of two amounts is correct in testing but silently wrong in production {#comparison-two-amounts-correct-testing}
- **Symptoms:** A comparison between two `Integer` values behaves correctly in testing (small
  values) but intermittently misbehaves in production with real (larger) numbers — logic that
  should be equivalent to a numeric comparison silently takes the wrong branch.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Grep the code path for `==` between boxed types (`Integer`, `Long`); this is the
  autoboxing cache trap from [Q4](#autoboxing-trap-integer) — values in `[-128, 127]` happen to be `==`-equal by
  specification, values outside that range aren't, and test data conveniently staying inside that
  range (small unit prices, small quantities) is exactly why it passed review and testing.
- **Example:**

  ```java
  class Invoice {
      Integer amountDue; // boxed — comes from a DB row mapper as an Integer
  }

  boolean isFullyPaid(Invoice invoice, Integer amountPaid) {
      return invoice.amountDue == amountPaid; // "works" in tests with small amounts like 50
                                               // silently wrong once a real invoice hits 200+
  }
  ```

- **Resolution:** Replace `==` with `.equals()` for boxed comparisons, or unbox to primitive
  `int`/`long` and compare those directly; add a regression test using a value outside the cache
  range specifically (e.g. an invoice amount of 500, not 50).
- **Prevention:** Enable a static-analysis rule (Error Prone, SonarQube) that flags `==` between
  boxed types — this bug class is common enough to be worth banning mechanically rather than
  relying on review.

</details>

### S10. A newly deployed feature crashes with `StackOverflowError` for a subset of users {#newly-deployed-feature-crashes-stackoverflowerror}
- **Symptoms:** Errors appear only for certain inputs (e.g. deeply nested comment threads, large
  category trees) right after a feature ships that processes a tree or graph recursively.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The stack trace itself is the diagnosis tool — it shows the same few frames
  repeating hundreds of times, identifying exactly which recursive call is unbounded; correlate
  the failing inputs with unusually deep nesting.
- **Example:**

  ```java
  int countDescendants(Comment comment) {
      int total = comment.replies().size();
      for (Comment reply : comment.replies()) {
          total += countDescendants(reply); // no depth guard — a 50,000-deep reply
      }                                     // chain from one abusive thread overflows the stack
      return total;
  }
  ```

- **Resolution:** Add an explicit depth limit with a clear error before the JVM's own stack
  limit is hit (a controlled `400 Bad Request` beats an uncontrolled crash), or convert the
  recursion to an iterative approach with an explicit stack/queue data structure if arbitrary
  depth must be supported.
- **Prevention:** Any recursive algorithm over user-influenced data (comment trees, category
  hierarchies, JSON parsing) needs an explicit, tested depth bound as part of the original
  design, not an afterthought once it crashes.

</details>

### S11. After migrating a service to virtual threads, thread-pool-style throughput actually gets worse under load {#after-migrating-service-virtual-threads}
- **Symptoms:** Post-migration to virtual threads, the service that was expected to scale better
  instead shows carrier-thread contention — throughput plateaus well below expectations, and
  thread dumps show many virtual threads stuck rather than progressing.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Look for `synchronized` blocks or methods on the hot path ([Q80](#problem-virtual-threads-project-loom)). Until pinning
  was substantially improved in recent JDKs, a virtual thread blocking *inside* a `synchronized`
  block can't be unmounted from its carrier platform thread — it pins the carrier, so a blocking
  I/O call inside `synchronized` blocks that carrier thread exactly like the old model, defeating
  the point. JFR's virtual thread pinning events (`jdk.VirtualThreadPinned`) will confirm it.
- **Example:**

  ```java
  synchronized void processOrder(Order order) {
      paymentClient.charge(order); // blocking network call while holding the monitor
      // this virtual thread pins its carrier platform thread for the whole
      // duration of the network call — no unmounting happens inside synchronized
  }
  ```

- **Resolution:** Replace `synchronized` with `java.util.concurrent.locks.ReentrantLock` around
  any section that also does blocking I/O — `ReentrantLock` doesn't pin the carrier thread the
  same way. Keep `synchronized` only for short, non-blocking critical sections.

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

- **Prevention:** When adopting virtual threads, audit `synchronized` usage on any path that also
  performs I/O as part of the migration, not after a regression shows up.

</details>

### S12. Metaspace usage grows every time the application is redeployed on a long-lived app server {#metaspace-usage-grows-every-time}
- **Symptoms:** `OutOfMemoryError: Metaspace` after several redeploys on the same JVM instance
  (a hot-redeploy application server setup), even though the application code itself hasn't
  obviously grown.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is a classloader leak — each redeploy should let the old application's
  classloader (and every class it loaded) become garbage once the new version is live, but
  something is still holding a reference to the old classloader, so none of its classes are ever
  unloaded and metaspace accumulates one full copy of the class metadata per redeploy. Usual
  suspects: a JDBC driver registered via `DriverManager` and never deregistered, a `ThreadLocal`
  holding an instance of an application class on a long-lived thread pool thread ([Q75](#threadlocal-poor-fit-modern-concurrent)), or a
  static reference in a library that outlives the redeploy.
- **Example:**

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

- **Resolution:** Explicitly deregister JDBC drivers and clear `ThreadLocal`s in a shutdown hook,
  or — the pragmatic fix most teams actually take — stop doing hot redeploys and restart the JVM
  process per deployment instead, which is standard practice in container-based deployments
  anyway.
- **Prevention:** In a containerized world, avoid the hot-redeploy pattern entirely — one process
  per deployed version, replaced wholesale, sidesteps this entire class of leak.

</details>

### S13. Under load, a "singleton" service occasionally gets constructed more than once, causing duplicate side effects {#under-load-singleton-service-occasionally}
- **Symptoms:** A component meant to be a single shared instance (e.g. initializing a metrics
  registry, opening a connection pool) occasionally logs its "initializing" message twice under
  concurrent startup load, and downstream duplicate-resource symptoms follow (double-registered
  metrics, doubled connection pool).

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check the singleton's implementation for the double-checked-locking pattern
  *without* a `volatile` field, or a lazy `getInstance()` with no synchronization at all — under
  concurrent first access, two threads can both see the field as `null`, both proceed to
  construct an instance, and the second write silently overwrites the first (or, without
  `volatile`, a thread can observe a partially-constructed object due to instruction reordering).
- **Example:**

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

- **Resolution:** Switch to the Bill Pugh static-holder-class pattern ([Q74](#name-thread-safe-singleton-implementation)), which the JVM
  guarantees is thread-safe with no synchronization needed, or add `volatile` if double-checked
  locking must be kept for some reason.
- **Prevention:** Default to the static-holder pattern (or an `enum` singleton) for any
  hand-rolled singleton rather than double-checked locking — it's strictly simpler and removes
  this whole failure class.

</details>

### S14. GC pause times get noticeably worse right after a JDK/collector upgrade {#gc-pause-times-get-noticeably}
- **Symptoms:** After upgrading the JDK version (or switching the default collector), p99 latency
  regresses even though throughput and CPU look similar to before.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Compare GC logs before and after; a common cause is that heap-sizing flags
  (`-Xmx`, `-Xms`, generation ratios) tuned for the old collector's behavior don't transfer
  cleanly to the new one's defaults — e.g. G1's region size and pause-time goal interact
  differently with a given heap size than the collector it replaced.
- **Example:**

  ```text
  # Old flags, tuned for an older collector's defaults, carried over verbatim:
  -Xmx4g -XX:NewRatio=2 -XX:MaxGCPauseMillis=500
  # New collector's own recommended starting point, re-tuned instead of copied:
  -Xmx4g -XX:MaxGCPauseMillis=100
  ```

- **Resolution:** Re-tune from the collector's own recommended starting point rather than
  carrying over old flags verbatim; set an explicit `-XX:MaxGCPauseMillis` goal matching the
  actual SLO and let G1 (or the new collector) adapt region sizing to hit it, then measure again
  under representative load.
- **Prevention:** Treat a collector or major JDK version change as a performance-sensitive
  deployment requiring a load test and GC-log comparison before it reaches production, not a
  routine dependency bump.

</details>

### S15. `NullPointerException`s spike sharply right after a library dependency upgrade {#nullpointerexception-spike-sharply-right-after}
- **Symptoms:** A previously stable service starts throwing `NullPointerException` in several
  unrelated call sites immediately after bumping a dependency version, with no application code
  changes.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check the dependency's changelog for a method that used to return a sentinel
  (an empty collection, an empty string) and now returns `null` in some case, or — increasingly
  common — a method that changed its return type to `Optional<T>`, and callers that were doing a
  direct field/method access on the old return type are now calling straight through the
  `Optional` wrapper or unwrapping it incorrectly (`.get()` without checking `.isPresent()`).
- **Example:**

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

- **Resolution:** Fix each call site to handle the new contract properly — `Optional` should be
  consumed with `.map()`/`.orElse()`/`.ifPresent()`, not called `.get()` on blindly; pin the
  dependency version pending the fix if the issue is spreading faster than it can be patched.
- **Prevention:** Pin dependency versions and review changelogs (especially return-type/nullability
  changes) before bumping, rather than auto-upgrading; enable a nullability-checking static
  analyzer where the codebase's conventions support it.

</details>

### S16. Throughput flattens under high concurrency even though CPU has headroom {#throughput-flattens-under-high-concurrency}
- **Symptoms:** Adding more concurrent load doesn't increase throughput past a certain point, and
  CPU utilization stays well under 100% — the system isn't compute-bound, but it's also not
  scaling.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Thread dump under load; look for many threads `BLOCKED` (not `WAITING` on I/O,
  specifically `BLOCKED` on monitor entry) all queued on the same `synchronized` method — that's
  lock contention on an overly coarse-grained critical section, serializing work that didn't need
  to be serialized.
- **Example:**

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

- **Resolution:** Narrow the critical section to only the actually-shared mutable state (don't
  synchronize the whole method if only a counter update needs protecting), switch to a
  finer-grained or lock-free structure — here, an `AtomicLong` for `total` and a
  `ConcurrentHashMap` for the cache removes the shared lock entirely:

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

  If the contended resource is genuinely a single shared sequential dependency, that's a real
  architectural bottleneck to redesign around (e.g. partitioning the workload so different
  requests don't contend on the same lock at all).

- **Prevention:** Keep `synchronized` blocks as small as possible by default, and load-test new
  shared-state code under realistic concurrency before it ships — this failure mode often doesn't
  show up until traffic reaches production scale.

</details>

### S17. Latency climbs to minutes during a downstream slowdown, then the service dies with `OutOfMemoryError` {#latency-climbs-minutes-during-downstream}
- **Symptoms:** A payment-notification service normally answers in 40 ms. When a partner API
  starts responding in 3 s instead of 100 ms, the p99 of *our* endpoint climbs past 60 s within
  minutes — long after the partner recovers — and eventually the pods are OOMKilled. CPU is low
  throughout, and the thread count never grows.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Low CPU plus flat thread count means work is *waiting*, not running. A thread
  dump (`jcmd <pid> Thread.print`, taken twice ~10 s apart) shows all 8 pool threads parked in the
  same partner-HTTP call. The tell is the queue: exposing
  `ThreadPoolExecutor.getQueue().size()` (or Micrometer's `ExecutorServiceMetrics`, i.e.
  `executor.queued`) shows hundreds of thousands and growing, and a heap histogram
  (`jmap -histo:live <pid>`) is dominated by `FutureTask` / lambda instances. The cause is
  `Executors.newFixedThreadPool(8)`: its queue is an *unbounded* `LinkedBlockingQueue`, so it never
  says "no" — every submitted task waits its turn behind everything before it, which converts a
  transient slowdown into minutes of latency and then into heap exhaustion ([Q78](#parallel-streams-when-worth-it)).
- **Example:**

  ```java
  // The unbounded queue is the hidden default — no back-pressure anywhere.
  ExecutorService pool = Executors.newFixedThreadPool(8);
  void onPayment(Payment p) { pool.submit(() -> partner.notify(p)); }  // always accepted
  ```

- **Resolution:** Mitigate first: shed load or scale out, and restart to clear the queue. Root fix —
  a bounded queue with an explicit rejection policy, plus a timeout on the partner call so a slow
  dependency can't hold a thread indefinitely:

  ```java
  ThreadPoolExecutor pool = new ThreadPoolExecutor(
      8, 8, 0L, TimeUnit.SECONDS,
      new ArrayBlockingQueue<>(200),                    // bounded: ~200 waiting tasks max
      new ThreadPoolExecutor.CallerRunsPolicy());       // or AbortPolicy -> return 503 upstream
  ```

  `CallerRunsPolicy` slows the producer down (natural back-pressure); `AbortPolicy` fails fast so
  the caller can retry or degrade. Verify by replaying the partner slowdown in a load test
  (delay the stub to 3 s) and checking that latency plateaus, the queue stays at its cap, and
  the heap remains flat.

- **Prevention:** Ban `Executors.newFixedThreadPool`/`newCachedThreadPool` in code review in favour
  of an explicit `ThreadPoolExecutor` (or a shared, configured bean); alert on queue depth and
  task wait time, not just CPU; every outbound call gets a timeout (connect + read).

</details>

### S18. Dates are occasionally wrong, or parsing throws bizarre `NumberFormatException`s, only under load {#dates-occasionally-wrong-parsing-throws}
- **Symptoms:** An import job and an API share a utility that formats and parses dates.
  Occasionally an invoice is stamped with a date from a *different* row, and the logs show
  `NumberFormatException: multiple points`, `ArrayIndexOutOfBoundsException`, or
  `NumberFormatException: For input string: ""`. It never reproduces with a single request.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Errors that are bizarre, non-deterministic and *load-correlated* are the
  signature of shared mutable state. Grep for `SimpleDateFormat` (and `DecimalFormat`,
  `NumberFormat`) in a `static final` field — they hold an internal `Calendar` and scratch
  buffers that are rewritten on every call, so two threads calling `format()`/`parse()`
  concurrently corrupt each other's intermediate state. `SimpleDateFormat` is documented as not
  thread-safe; the bug only appears when two calls genuinely overlap ([Q67](#real-synchronized-volatile)).
- **Example:**

  ```java
  class DateUtil {
      static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd"); // shared, mutable
      static String format(Date d) { return FMT.format(d); }                 // racy
  }
  ```

- **Resolution:** Replace it with the immutable, thread-safe `java.time` API — one shared
  `DateTimeFormatter` is fine:

  ```java
  static final DateTimeFormatter FMT = DateTimeFormatter.ISO_LOCAL_DATE;
  static String format(LocalDate d) { return FMT.format(d); }
  ```

  If a legacy caller must keep `SimpleDateFormat`, create a new instance per call (cheap enough)
  rather than adding `synchronized`, which serializes every date operation in the app. Verify with
  a test that hammers the method from 32 threads for a few seconds and asserts every result
  matches a single-threaded baseline.

- **Prevention:** Add a static-analysis rule that flags a `static` `SimpleDateFormat`/`Calendar`
  (Error Prone `JdkObsolete`/`SimpleDateFormat` checks, SonarQube), and standardize on `java.time`.

</details>

### S19. The pod is OOMKilled although the heap dashboard shows only ~40% used {#pod-oomkilled-although-heap-dashboard}
- **Symptoms:** A Netty-based gateway with `-Xmx2g` in a 3 GiB container restarts every few
  hours with `OOMKilled` (exit 137, Kubernetes shows `Reason: OOMKilled`). No
  `OutOfMemoryError` in the logs, no heap dump was written, and the heap graph is comfortably
  below the limit at every restart.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The kernel killed the *process* for exceeding the container limit, which counts
  everything the JVM maps — not just heap. Compare container RSS against heap: a wide gap means
  native memory. Enable Native Memory Tracking (`-XX:NativeMemoryTracking=summary`) and run
  `jcmd <pid> VM.native_memory summary`, comparing two snapshots with `summary.diff`; the growing
  category is here *Other/Internal* — **direct `ByteBuffer`s**. Direct buffers are reclaimed only
  when their small Java wrapper objects are garbage-collected, so with a large, idle heap the GC
  runs rarely and the off-heap memory behind unreferenced buffers piles up until the container
  ceiling. Other native consumers to rule out with the same tool: Metaspace (S12), thread stacks
  (`Thread` count × `-Xss`), and the code cache.
- **Example:**

  ```java
  // Off-heap allocation whose lifetime is tied to a tiny on-heap wrapper.
  ByteBuffer buf = ByteBuffer.allocateDirect(8 * 1024 * 1024);  // 8 MiB, invisible to -Xmx
  // Thousands of these per minute + a heap that rarely needs collecting = native growth.
  ```

- **Resolution:** Cap it and budget it: set `-XX:MaxDirectMemorySize` explicitly, and size the
  container as heap + Metaspace + direct + (threads × stack) + ~10–20% headroom, rather than
  setting `-Xmx` near the container limit. Prefer `-XX:MaxRAMPercentage=60` over a hard-coded
  `-Xmx` so the heap scales with the container. Pool and reuse buffers (Netty's
  `PooledByteBufAllocator`) instead of allocating per request. Verify that RSS now plateaus over
  a multi-hour soak test.
- **Prevention:** Dashboard *container RSS* and JVM non-heap pools (`jvm.buffer.memory.used`,
  Metaspace) next to heap; enable NMT in a staging soak test; document the memory budget formula in the
  service's runbook.

</details>

### S20. A scheduled job fires an hour early, twice, or not at all the weekend the clocks change {#scheduled-job-fires-hour-early}
- **Symptoms:** A daily 02:30 settlement job and an "expires in 24 hours" feature work all year,
  then on the last Sunday of March it doesn't run at all, and on the last Sunday of October it
  runs twice. Customers in one region also see expiry times an hour off.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Correlate the incident dates with the DST transitions — a strong hint by itself.
  Then look for `LocalDateTime` used to represent an *instant* or to add durations:
  `LocalDateTime` has no zone, so it can't know that 02:30 doesn't exist on the spring-forward
  night (the clock jumps 02:00 → 03:00) or exists twice on the fall-back night. Also look for
  "24 hours" implemented as `plusDays(1)` vs `plus(Duration.ofHours(24))`, which differ by an
  hour across a transition.
- **Example:**

  ```java
  ZoneId paris = ZoneId.of("Europe/Paris");

  // Gap: 02:30 does not exist on 2026-03-29 in Paris; java.time silently shifts it forward.
  ZonedDateTime gap = LocalDateTime.of(2026, 3, 29, 2, 30).atZone(paris);   // 03:30+02:00

  // "24 hours later" vs "the same wall-clock time tomorrow":
  ZonedDateTime day = ZonedDateTime.of(2026, 3, 28, 12, 0, 0, 0, paris);
  day.plusDays(1);                     // 2026-03-29T12:00+02:00 — same wall-clock time
  day.plus(Duration.ofHours(24));      // 2026-03-29T13:00+02:00 — exactly 24 elapsed hours
  ```

- **Resolution:** Decide per field whether it's an **instant** or a **wall-clock rule**. Store and
  compare instants as `Instant`/UTC (`timestamptz` in PostgreSQL). For "every day at 02:30
  local", keep the rule (`LocalTime` + `ZoneId`) and *compute* each occurrence with
  `ZonedDateTime`, handling the gap explicitly (run at the first valid moment) and the overlap
  (run once — pick the earlier offset via `ZonedDateTime.withEarlierOffsetAtOverlap()`), or
  schedule the job in UTC if it doesn't have to follow local time. Verify with tests that inject
  a fixed `Clock` for both transition dates and both directions.
- **Prevention:** Convention: `Instant` for events, `ZonedDateTime` for user-facing schedules,
  `LocalDateTime` only for data with no zone meaning (a birthday-style datetime). Inject
  `java.time.Clock` instead of calling `now()` so DST-day tests are trivial, and keep the DST dates
  of every operating region in the test suite.

</details>

### S21. A "cleanup" job says it removed the expired sessions, yet memory keeps growing and stale sessions still appear {#cleanup-job-says-removed-expired}
- **Symptoms:** A `HashSet<Session>` tracks active sessions. A scheduled task calls
  `remove()` on expired ones and logs `removed=true`, but the set's `size()` keeps rising, heap
  usage climbs steadily, and some users are still treated as logged in after logout. No exception
  anywhere.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `size()` grows while `remove()` claims success only for *some* items, so
  suspect hashing: an element that can no longer be found by its own hash. A heap dump shows the
  set holding far more `Session` objects than any business logic accounts for; iterating and
  calling `set.contains(each)` on them returns `false` for many. That is the [Q46](#mutable-object-field-based-hashcode) pattern —
  `hashCode()` includes a mutable field (`state`, `lastSeen`) that changed *after* insertion, so
  the entry sits in the wrong bucket and both `contains` and `remove` miss it.
- **Example:**

  ```java
  Set<Session> active = new HashSet<>();
  active.add(session);                // hashed with state = "OPEN"
  session.state = "EXPIRED";          // mutated while inside the set
  active.remove(session);             // false — looks in the "EXPIRED" bucket, entry is orphaned
  ```

- **Resolution:** Immediate: rebuild the set (`new HashSet<>(old)` re-hashes every element with
  its current fields) or drain it via `iterator().remove()` / `removeIf`, which walk buckets
  instead of hashing. Root fix: make identity depend only on immutable data — implement
  `equals`/`hashCode` on the session id, or key a `Map<SessionId, Session>` and keep mutable state
  in the value. Verify with a unit test that mutates state after insertion and asserts
  `contains`/`remove` still succeed, and check the heap plateaus after deploy.
- **Prevention:** Prefer `record`s or `final`-field classes as keys; a code-review rule of thumb —
  if a class is used in a `HashSet` or as a `HashMap` key, every field in `hashCode()` must be
  `final`. Some static analyzers (Error Prone `MutableKey`-style checks) can enforce it.

</details>

### S22. The service hangs on startup roughly one deploy in twenty, with no error and no CPU usage {#service-hangs-startup-roughly-one}
- **Symptoms:** After a deploy, an instance stays "starting" forever: the readiness probe never
  passes, CPU is near 0, and logs stop mid-startup without an exception. Restarting the pod fixes it,
  which makes it a flaky-deploy legend rather than a ticket. It happens more when the
  instance starts with more CPUs available (more parallel startup threads).

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Take two thread dumps (`jcmd <pid> Thread.print`) a few seconds apart and compare.
  Two application threads are parked with the frame `at com.acme.Catalog.<clinit>` /
  `at com.acme.Pricing.<clinit>`, each waiting for the other's class to finish initializing.
  `<clinit>` is the giveaway: this is the class-initialization deadlock from [Q73](#class-initialization-itself-deadlock-static), and the JVM's
  standard "Found one Java-level deadlock" report often *doesn't* list it, so a clean report is
  not exoneration. It's intermittent because it needs both classes first-touched by two parallel
  startup threads (e.g. a parallel bean initializer) within the same window.
- **Example:**

  ```java
  class Catalog { static final Pricing PRICING = new Pricing(); /* ... */ }
  class Pricing { static final Catalog CATALOG = new Catalog(); /* needs Catalog.<clinit> to finish */ }
  // Thread 1 initializes Catalog, needs Pricing; thread 2 initializes Pricing, needs Catalog.
  ```

- **Resolution:** Break the cycle so no static initializer depends on another class's
  initialization: make one side lazy (a Bill-Pugh holder, [Q74](#name-thread-safe-singleton-implementation)) or inject the dependency at runtime
  instead of resolving it in a `static` block; move any I/O or wiring out of `<clinit>`. As a
  stopgap, force a fixed initialization order at startup from a single thread (touch `Catalog`
  before starting parallel work). Verify by running the startup 200 times in a loop in CI with
  parallel init enabled — a deadlock that appears 1-in-20 will surface within a few runs.
- **Prevention:** Static initializers must be trivial: constants and pure construction only, no
  cross-class static references in a cycle, no threads, no I/O. Add a startup watchdog test that
  fails if the app isn't ready within a bound, and capture a thread dump automatically when
  readiness times out so the next occurrence explains itself.

</details>

### S23. The service works on the JVM but fails in the native image with `NoSuchMethodException` or empty JSON {#service-jvm-but-fails-native}
- **Symptoms:** After switching the build to a native image, the app starts fast but an endpoint returns `{}` or a
  `500` with `NoSuchMethodException` / `ClassNotFoundException` / "no serializer found". The same code and tests pass on
  a regular JVM, and the failing path is one only some requests hit.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The closed-world analysis removed or did not register something that is only reached through
  **reflection**, a **dynamic proxy**, a **resource lookup** or `Class.forName`; the JVM resolves it at runtime, the
  native image cannot. Read the first stack trace line: the missing class or member is named. Reproduce on the JVM
  with the tracing agent (`-agentlib:native-image-agent=...`) while exercising that endpoint and diff the generated
  `reflect-config.json` against what the build already has.
- **Example:**

  ```java
  record InvoiceDto(String id, BigDecimal total) {}      // only touched by Jackson, via reflection

  // Fix: tell the AOT engine about it
  @RegisterReflectionForBinding(InvoiceDto.class)
  @RestController class InvoiceController { /* ... */ }
  ```

- **Resolution:** Register the type with Spring's hints (`@RegisterReflectionForBinding`, `RuntimeHintsRegistrar`) or
  the library's own metadata; upgrade the library if a newer version ships reachability metadata. Avoid
  `Class.forName` with computed names and classpath scanning in your own code.
- **Prevention:** Run the integration tests in native mode in CI (`mvn -PnativeTest test`) with a smoke test that
  hits every endpoint, so a missing hint fails the build instead of production. Prefer libraries known to support native.

</details>

### S24. The native build runs out of memory or takes 20+ minutes in CI {#native-build-runs-out-memory}
- **Symptoms:** `mvn -Pnative native:compile` is killed in the pipeline (exit 137 or "OutOfMemoryError during image
  generation"), or it passes but each build takes 15-25 minutes and blocks every merge.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The native compiler does whole-program analysis and code generation in a separate process, which needs
  several GB of RAM and is CPU-bound. Check the runner's memory limit against the builder's reported peak RSS (the
  build prints it with `--emit build-report` or `-H:+PrintAnalysisCallTree` for deep dives), and whether a huge
  dependency tree inflates reachability.
- **Example:**

  ```bash
  # pom.xml <buildArgs>: cap the builder heap, quick mode for non-release builds
  <buildArg>-J-Xmx8g</buildArg>
  <buildArg>-Ob</buildArg>
  mvn -Pnative native:compile
  ```

- **Resolution:** Give the job a runner with 8+ GB and more cores; use `-Ob` (quick build) for PR builds and the full
  optimized build only for release; build the native image **only on main/tag**, while PRs run JVM tests plus
  `nativeTest` on a schedule; cache the Maven/Gradle repository. Remove unused dependencies, since each one grows the
  analysis.
- **Prevention:** Treat native as a release artifact: one optimized build per release candidate, a dedicated runner
  size, and a build-time budget tracked like any other pipeline SLO.

</details>

### S25. After moving to native, memory dropped but throughput and tail latency under sustained load got worse {#after-moving-native-memory-dropped}
- **Symptoms:** A busy API on a native image uses 5x less memory and starts instantly, but at steady high load its p99
  and requests/second are worse than the old JVM deployment, and GC pauses show up on a larger heap.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is the expected trade-off, not a bug. A warmed-up JVM's **C2** compiler optimizes with real
  runtime profiles (inlining, speculation), while the native image was compiled ahead of time without that data. On the
  GC side, GraalVM CE uses the **Serial GC** (single-threaded, stop-the-world), which suffers as the heap and allocation
  rate grow. Compare the **same load test** on both artifacts and look at GC logs (`-XX:+PrintGC` in the image) and CPU.
- **Example:**

  ```bash
  # Oracle GraalVM: profile-guided optimization + a parallel collector (pom.xml <buildArg>s)
  --pgo-instrument                     # build 1: instrumented binary
  ./target/app                         # run a representative load -> default.iprof
  --pgo=default.iprof  --gc=G1         # build 2: optimized with the profile
  ```

- **Resolution:** If the service is long-running and throughput-bound, **stay on the JVM** (optionally with AppCDS or
  CRaC for startup). If native is still wanted for footprint, add PGO and `--gc=G1`, and size the heap explicitly.
- **Prevention:** Decide with a benchmark of your own workload before migrating; adopt native for startup/footprint
  problems (serverless, scale-to-zero, many small instances), not as a generic speed-up.

</details>

### S26. Lambda cold starts hit 6 seconds: do you move the Spring Boot function to a native image? {#lambda-cold-starts-hit-6}
- **Symptoms:** A Java Lambda behind an API Gateway shows 5-6 s cold starts and users notice the first request after
  idle. The team proposes rewriting in Go; you suggest keeping Java.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Cold start = runtime init + class loading + framework startup + JIT warm-up. Measure the init duration
  in the Lambda logs (`Init Duration`) and what the framework does at startup (bean scanning, AWS SDK clients, large
  classpath). The options trade effort for gain: smaller classpath and lazy init (low effort); **SnapStart** (restores a
  snapshot of the initialized JVM, no build change, with its own caveats on uniqueness and connections); **native
  image** (best cold start and memory, highest build and compatibility cost).
- **Example:**

  ```yaml
  # SAM: try SnapStart first, it needs no native build
  Resources:
    Fn:
      Type: AWS::Serverless::Function
      Properties:
        Runtime: java21
        SnapStart: { ApplyOn: PublishedVersions }
  ```

- **Resolution:** Measure, then escalate: lazy init and slimmer dependencies, then SnapStart; go native when startup must
  be tens of ms or the memory size (billed per GB-s) can drop sharply. For native, use a custom runtime or the
  Lambda web adapter and run `nativeTest` in CI.
- **Prevention:** Track cold-start and p99 as release metrics, keep functions small and single-purpose, and revisit the
  decision when the JDK ships better startup features (CRaC, Leyden AOT cache).

</details>

## 🗣️ Reported interview questions

Questions reported from real interviews, grouped by topic. Each has a short model answer: expand it with the detailed questions and scenarios above, and say the answer aloud.

### Core Java & OOP

#### R1. Explain the SOLID principles with real examples. {#solid-principles-real-examples}
**Answer:** **S**ingle responsibility: one reason to change (an `InvoiceService` that also sends emails violates it). **O**pen/closed: extend by adding code, not editing it (a new `DiscountPolicy` implementation instead of another `if` branch). **L**iskov: a subtype must be usable wherever the parent is, without surprising callers (a `Square` that breaks `Rectangle.setWidth` semantics does not). **I**nterface segregation: small role-specific interfaces rather than one fat one. **D**ependency inversion: depend on abstractions and inject implementations (constructor injection in Spring), which also makes mocking easy.

#### R2. Abstraction vs encapsulation: what is the difference, with a real-world example? {#abstraction-vs-encapsulation}
**Answer:** **Abstraction** hides *complexity* by exposing only what a caller needs (the `PaymentGateway` interface: `charge(order)`; the caller doesn't care whether it is Stripe or a mock). **Encapsulation** hides *state* and protects its invariants (private fields, changed only through methods that validate, so an `Account` can never go negative). Abstraction is a design-level decision (what to expose); encapsulation is the mechanism that keeps the inside consistent (access modifiers, immutability).

#### R3. Composition vs aggregation: what is the difference? {#composition-vs-aggregation}
**Answer:** Both are *has-a* relationships. In **aggregation** the part can exist on its own and be shared (a `Team` has `Player`s; delete the team and the players still exist). In **composition** the part's lifecycle is owned by the whole (an `Order` has `OrderLine`s; delete the order and the lines go with it). In code, composition usually means the whole creates and holds the part and never leaks it; in JPA it maps to `cascade = ALL` + `orphanRemoval = true`. Do not confuse it with the design principle "composition over inheritance" ([Q19](#composition-vs-inheritance)), which is about reuse.

#### R4. What is the diamond problem in Java, and how is it handled? {#diamond-problem-java}
**Answer:** With multiple inheritance of *state or behaviour*, a class inheriting from two parents that both define `greet()` has no way to know which to call. Java avoids it for classes (single inheritance) and for fields, but since Java 8 `default` methods bring it back for interfaces. The rule: if two interfaces provide the same default method, the class **must override** it and can choose explicitly with `A.super.greet()`; a class method always wins over an interface default, and a more specific interface wins over a less specific one.

```java
interface A { default String greet() { return "A"; } }
interface B { default String greet() { return "B"; } }
class C implements A, B {
    public String greet() { return A.super.greet() + B.super.greet(); }  // mandatory, otherwise compile error
}
```

#### R5. What happens if a constructor calls an overridable method? {#constructor-calls-overridable-method}
**Answer:** The call is dispatched dynamically, so it runs the **subclass** override *before the subclass constructor body and field initializers have run*: the override sees `null`, `0` or `false` in the subclass's fields (the parent constructor runs first). Typical symptom: a `NullPointerException` in a method that "can't" see `null`. Fix: don't call overridable methods from constructors; call only `private`/`final`/`static` methods, or use a static factory / `init()` method called after construction.

#### R6. What happens internally when you create an object with `new`? {#what-happens-when-object-created}
**Answer:** (1) The class is **loaded, linked and initialized** if it isn't yet (static initializers run once). (2) Memory is allocated on the heap, usually in a thread-local allocation buffer in Eden (fast pointer bump). (3) Fields are set to default values (`0`, `null`, `false`). (4) The header is set (class pointer, identity hash space, GC bits). (5) The constructor chain runs: parent constructor first, then instance initializers and field initializers, then the constructor body. (6) The reference is returned. If escape analysis proves the object doesn't escape, the JIT may skip the allocation entirely (scalar replacement).

#### R7. How does Java handle exceptions internally? {#how-java-handles-exceptions-internally}
**Answer:** The compiler doesn't generate `if` checks: each method has an **exception table** (start/end bytecode range → handler address → exception type). When `athrow` executes, the JVM looks for a matching entry in the current method; if none, it **unwinds the frame** and repeats in the caller, until a handler is found or the thread dies. `finally` is compiled by duplicating its code on every exit path. Cost: the happy path is free; the expensive part is **creating** the exception, because `fillInStackTrace()` walks the whole stack. That's why exceptions are poor control flow, and why high-throughput code sometimes uses preallocated exceptions or overrides `fillInStackTrace`.

#### R8. How does the JVM handle reflection, what does it cost, and is it always bad? {#reflection-jvm-cost}
**Answer:** Reflection reads class metadata at runtime (`Class`, `Method`, `Field`) and invokes members dynamically. Cost: no inlining, boxing of arguments, access checks and security checks, and a first-call lookup; modern JVMs speed up repeated calls (method handles, generated accessors), so a cached `Method` is only slightly slower than a direct call. It is not bad in itself: it powers Spring DI, Hibernate, Jackson and JUnit. Problems are elsewhere: lost compile-time safety, breaking encapsulation (`setAccessible`, restricted by JPMS), and hostility to GraalVM native images (needs reflection hints). Rule: cache lookups, avoid it in hot loops, prefer `MethodHandle`s or code generation when it matters.

#### R9. How does Java ensure platform independence? {#java-platform-independence}
**Answer:** The compiler produces **bytecode**, not machine code; each OS/CPU has its own JVM that interprets or JIT-compiles that bytecode to native instructions. The same `.class`/`.jar` therefore runs anywhere a JVM exists ("write once, run anywhere"). The language also fixes primitive sizes (`int` is always 32 bits) and the memory model, so behaviour doesn't change per platform. The platform dependence moves into the JVM and into native libraries (JNI), file paths, line endings and default charset, which are the usual portability bugs.

#### R10. What are the most common mistakes in high-scale Java applications? {#common-mistakes-high-scale-java}
**Answer:** (1) Unbounded resources: unbounded queues, caches and thread pools, leading to OOM. (2) Missing timeouts on every remote call, so one slow dependency exhausts threads. (3) Blocking I/O inside shared pools (`parallelStream`, common ForkJoin pool, event loops). (4) N+1 queries and loading whole tables. (5) Contention: coarse `synchronized`, hot keys, a single DB connection pool for everything. (6) Bad `hashCode`/mutable keys, `double` for money, `SimpleDateFormat` shared across threads. (7) Logging in hot paths and swallowing exceptions. (8) Retries without backoff or idempotency, creating retry storms and duplicates. (9) Tuning the GC before measuring. (10) No metrics, so every incident is a guess.

### Java 8–21 & Streams

#### R11. Explain the main Java 8 features in detail. {#java-8-features-in-detail}
**Answer:** **Lambdas** and **functional interfaces** (`Function`, `Predicate`, `Supplier`, `Consumer`) let you pass behaviour as a value. **Streams** give declarative, lazy, optionally parallel pipelines over collections. **Method references** (`String::trim`) are shorthand for lambdas. **`Optional`** makes absence explicit in return types. **`default` and `static` interface methods** allow evolving interfaces without breaking implementers (how `List.sort` and `forEach` were added). The new **`java.time`** API (immutable, thread-safe) replaces `Date`/`Calendar`. Also `CompletableFuture`, `Collectors`, and `Map` helpers (`computeIfAbsent`, `merge`).

#### R12. Records: can they be extended, what constructors can they have, and how do they differ from a POJO? {#records-extend-constructors-vs-pojo}
**Answer:** A record is a **final**, shallowly immutable data carrier: it cannot extend a class (it implicitly extends `java.lang.Record`) and cannot be extended, but it can implement interfaces. Constructors: the **canonical** one (implicit, or explicit), a **compact** canonical constructor (no parameter list, for validation/normalisation before fields are assigned), and **custom** constructors that must delegate to the canonical one with `this(...)`. The compiler generates accessors (`name()`, not `getName()`), `equals`, `hashCode` and `toString`. Versus a POJO: no boilerplate, no setters, value-based equality; but no mutable fields and no JavaBean getters, so some frameworks (older JPA entities, binding libraries) need adaptation. Ideal for DTOs, API responses and map keys.

#### R13. Sealed classes vs final classes: what is the difference? {#sealed-classes-vs-final-classes}
**Answer:** A `final` class forbids **all** subclassing. A `sealed` class (Java 17) allows subclassing only by an explicit `permits` list (same module/package); each permitted subclass must be `final`, `sealed` or `non-sealed`. So `sealed` models a **closed hierarchy** (`Shape` = `Circle | Square`): the compiler knows every case, which gives exhaustive `switch` without `default` and makes adding a new subtype a compile error wherever it matters. Use `final` when no variation is intended, `sealed` for an algebraic data type, and plain `abstract`/open classes for real extension points.

#### R14. What is pattern matching for `instanceof`? {#pattern-matching-instanceof}
**Answer:** Since Java 16 you can test and bind in one step: `if (obj instanceof String s && s.length() > 3) { use(s); }`. The binding variable `s` is in scope only where the test is definitely true, so no explicit cast and no repeated type name. It removes the classic `instanceof` + cast pair (a common source of `ClassCastException` typos) and is the basis of record deconstruction and pattern `switch`. Typical use: `equals(Object o)` → `return o instanceof Point p && x == p.x && y == p.y;`.

#### R15. Switch expressions vs switch statements: what changed? {#switch-expressions-vs-statements}
**Answer:** A **statement** executes code with fall-through and `break`. A **switch expression** (Java 14) *returns a value*: `int days = switch (m) { case FEB -> 28; case APR, JUN -> 30; default -> 31; };`. Arrow cases don't fall through, can list several labels, and use `yield` in block bodies. The compiler requires the expression to be **exhaustive** (a `default`, or all enum/sealed cases), so adding an enum constant breaks compilation instead of silently falling through. It also pairs with pattern matching (`case Circle c when c.r() > 0 ->`).

#### R16. What changed from Java 8 to Java 21, and what would you migrate first? {#migrate-java-8-to-21-first}
**Answer:** Big changes: modules (9), `var` (10), HTTP client (11), text blocks (15), records (16), sealed classes (17), pattern matching (16–21), switch expressions (14), virtual threads (21), sequenced collections (21), plus new GCs (G1 default, ZGC generational) and better container awareness. Migration order that minimises risk: (1) upgrade the JDK to the latest LTS first with **no code change** (fix removed APIs such as `javax.xml.bind`, illegal reflective access, old libraries and the build plugins), run the full test suite; (2) adopt cheap, local wins: `var`, `List.of`, text blocks, `Optional` cleanup, records for DTOs; (3) then structural ones (sealed + pattern matching, virtual threads) where profiling shows a benefit. Move the frameworks (Spring Boot 3 needs Java 17) as a separate step.

#### R17. Stream vs Collection: what is the difference? {#stream-vs-collection}
**Answer:** A **Collection** is a data structure that *stores* elements (in memory, reusable, eagerly populated, can be modified). A **Stream** is a *view of a computation* over a source: it stores nothing, is **lazy** (nothing runs until a terminal operation), is **single-use**, doesn't modify its source, and can be infinite (`Stream.iterate`). Think of the collection as the data and the stream as the pipeline you run once over it.

#### R18. `filter()` vs `map()` vs `peek()`: what does each do? {#filter-vs-map-vs-peek}
**Answer:** `filter(p)` keeps the elements matching a predicate (same type, fewer elements). `map(f)` transforms each element into another (same count, possibly another type). `peek(c)` runs a consumer on each element as it flows past *without changing the stream*: intended for debugging only, because it may be skipped (e.g. `count()` on a sized source, short-circuiting) and must never carry business side effects.

#### R19. `findFirst()` vs `findAny()`: when do they differ? {#findfirst-vs-findany}
**Answer:** Both are short-circuiting terminal operations returning an `Optional`. `findFirst()` respects the **encounter order**: always the first element of an ordered stream. `findAny()` may return *any* element, which is only different in a **parallel** stream, where it avoids coordination between threads and is faster. In sequential streams they behave the same in practice. Use `findAny()` when you just need one match and order is irrelevant.

#### R20. `reduce()` vs `collect()`: when to use which? {#reduce-vs-collect}
**Answer:** `reduce` folds elements into a **single immutable value** with an associative operation (`sum`, `max`, `String::concat` as a toy). `collect` does a **mutable reduction** into a container (list, map, `StringBuilder`) using a supplier, accumulator and combiner, so it avoids copying a new container for each element. Using `reduce` to build a list (`reduce(new ArrayList<>(), …)`) is wrong: it is O(n²) or unsafe in parallel. Rule: numbers → `reduce`/`sum`; containers and groupings → `collect`.

#### R21. What happens if you modify the source collection while streaming? {#modify-source-while-streaming}
**Answer:** Stream sources are **late-binding**: the source is read when the terminal operation starts, and the behaviour is undefined if it is structurally modified *during* the pipeline. In practice `ArrayList` and `HashMap` streams throw `ConcurrentModificationException` (detected at the end of traversal), and concurrent collections give weakly consistent results. Modifying it *before* the terminal operation is fine, but lambdas must be **non-interfering** and **stateless**. Collect into a new list, or iterate over a snapshot, instead of mutating the source.

#### R22. How do `distinct()` and `sorted()` work internally? {#distinct-sorted-internally}
**Answer:** Both are **stateful** intermediate operations. `distinct()` keeps a `HashSet` of seen elements (relying on `equals`/`hashCode`; ordered streams preserve first occurrence, parallel + ordered is costlier and `unordered()` helps). `sorted()` must **buffer the whole stream**, then sorts (a stable `Arrays.sort`/TimSort for objects with `Comparable` or a `Comparator`), so it breaks laziness and short-circuiting: `sorted().limit(3)` still sorts everything. Consequences: memory proportional to the stream size, and never use them on infinite streams.

#### R23. How are exceptions handled in streams? {#exceptions-in-streams}
**Answer:** Lambdas for `Function`, `Predicate`, etc. can't throw checked exceptions, and an unchecked exception thrown in any stage aborts the whole pipeline. Options: (1) wrap in a small helper that catches and rethrows unchecked (or returns `Optional`/`Either`/a result record) so one bad element doesn't kill the rest; (2) do the risky work in a `flatMap` returning `Stream.empty()` for failures; (3) in `collect`, gather successes and failures separately (`partitioningBy`); (4) in parallel streams, remember the exception surfaces from the terminal call, not in the lambda's thread. Avoid swallowing silently: log or collect the error.

#### R24. What are the benefits of streams and functional style, and when are plain loops better? {#streams-vs-loops-benefits}
**Answer:** Benefits: declarative code that states *what* not *how*, composable pipelines, easy parallelism, less mutable state, and null-safe pipelines with `Optional`. Loops are better when: performance is critical on small primitive data (no lambda/boxing overhead, JIT likes simple loops), you need early `break`/`continue`/multiple returns, you mutate local state or throw checked exceptions, you iterate with an index, or the stream would be a long, hard-to-debug chain. Readability is the main criterion: a three-step pipeline is clearer than a loop; a 10-step one with nested `flatMap` is not.

### Collections & concurrency

#### R25. Difference between `HashMap` and `ConcurrentHashMap`. {#hashmap-concurrenthashmap}
**Answer:** `HashMap` is not thread-safe: concurrent writes can lose updates, corrupt buckets, or (pre-Java 8) loop forever on resize. `ConcurrentHashMap` is safe: CAS plus per-bin locking for writes, lock-free reads, no `null` keys or values, weakly consistent iterators, and atomic compound operations (`computeIfAbsent`, `merge`). It does not make *check-then-act* sequences on separate calls atomic.

#### R26. Your `HashMap` is accessed by multiple threads. What problems can occur, and how do you fix them? {#hashmap-accessed-multiple-threads-problems}
**Answer:** Lost updates, stale reads (no happens-before), corrupted structure during resize, `ConcurrentModificationException`, inconsistent `size()`. Fixes, in order: avoid sharing (confine to a thread or make it immutable), `ConcurrentHashMap` with atomic methods, or an explicit lock when several operations must be atomic together. `Collections.synchronizedMap` is a last resort: iteration still needs manual locking.

#### R27. The application has a race condition causing duplicate payments. How do you identify and solve it? {#application-has-race-condition-causing}
**Answer:** Identify: reproduce with a concurrent test, look for check-then-act (`if (!paid) pay()`), compare logs and DB rows by payment/idempotency key. Solve at the data layer, not with a JVM lock (breaks with several instances): a **unique constraint** on the idempotency key, an idempotency-key header, `SELECT … FOR UPDATE` or optimistic `@Version`, and a state machine (`PENDING → PAID`) updated with a conditional `UPDATE … WHERE status='PENDING'`.

#### R28. Multiple threads update the same record. How do you ensure consistency? {#multiple-threads-update-same-record}
**Answer:** In memory: `AtomicXxx`/`LongAdder`, `synchronized`/`ReentrantLock`, or `ConcurrentHashMap.compute`. In the database: **optimistic locking** (`@Version`, retry on conflict) when conflicts are rare, **pessimistic locking** (`FOR UPDATE`) when they are frequent or retries are costly, or an atomic `UPDATE … SET x = x + 1`. Across instances only the database (or a distributed lock) is authoritative.

#### R29. In a `HashMap`, what happens if two different keys have the same hash, if the same key is inserted twice, and when the table resizes? {#hashmap-same-key-resize-load-factor}
**Answer:** **Same `hashCode`, not equal**: both are stored, in the same bucket (collision chain; a tree if the chain gets long), and found through `equals()`. **Same key twice**: `put` finds the existing entry via `equals()` and *replaces the value*, returning the old one: no second entry. **Resize**: when `size > capacity × loadFactor` (0.75 by default), the table doubles and entries are redistributed; because capacity is a power of two, each entry either stays at its index or moves to `index + oldCapacity`. Resizing is O(n) and (in a shared map) a concurrency hazard, so presize with `new HashMap<>(expected / 0.75 + 1)` when you know the size.

#### R30. How does `ArrayList` grow, and why is access O(1) but insertion in the middle O(n)? {#arraylist-growth-complexity}
**Answer:** `ArrayList` wraps an `Object[]`. Default capacity is 10 (lazily allocated); when full it allocates a new array about **1.5× larger** (`old + old >> 1`) and copies the elements with `Arrays.copyOf`, so `add` at the end is **amortised O(1)**. `get(i)` is a direct array index: O(1). Inserting or removing in the middle shifts every following element with `System.arraycopy`: O(n). Presize with `new ArrayList<>(n)` or `ensureCapacity` to avoid repeated copies when the size is known.

#### R31. What are fail-fast and fail-safe iterators? Which thread-safe collections exist? {#fail-fast-vs-fail-safe-iterators}
**Answer:** **Fail-fast** (`ArrayList`, `HashMap`, `HashSet`): the iterator checks a `modCount` and throws `ConcurrentModificationException` if the collection is structurally modified during iteration by anything but the iterator itself; best-effort, not a thread-safety guarantee. **Fail-safe / weakly consistent** (`CopyOnWriteArrayList`, `ConcurrentHashMap`, `ConcurrentSkipListMap`): iterate over a snapshot or a live structure without throwing, but may not reflect concurrent changes. Thread-safe options: `ConcurrentHashMap`, `CopyOnWriteArrayList` (read-heavy), `ConcurrentLinkedQueue`, `BlockingQueue`s, `Collections.synchronizedX` (still needs manual locking while iterating), and legacy `Vector`/`Hashtable`.

### Threads & async

#### R32. Your application creates thousands of threads and CPU usage spikes. What do you do? {#application-creates-thousands-threads-cpu}
**Answer:** Take a thread dump (`jcmd <pid> Thread.print`) and a profile to see whether threads are runnable, blocked or waiting. Cause is usually unbounded `new Thread`/`newCachedThreadPool` and context switching. Fix: bounded `ThreadPoolExecutor` with a bounded queue and a rejection policy, size by workload (CPU: ≈ cores; I/O: higher), and on Java 21 use **virtual threads** for blocking I/O. Add pool metrics and alerts.

#### R33. Difference between `ExecutorService` and `CompletableFuture`. {#executorservice-completablefuture}
**Answer:** `ExecutorService` is a pool that runs tasks and returns a plain `Future` (blocking `get()`, no composition). `CompletableFuture` is a result container with a non-blocking composition API (`thenApply`, `thenCompose`, `allOf`, `exceptionally`). They combine: `supplyAsync(task, executor)`.

#### R34. Does `CompletableFuture` create its own thread pool? Which pool does it use by default? {#completablefuture-create-own-thread-pool}
**Answer:** No pool of its own. `*Async` methods without an executor use `ForkJoinPool.commonPool()` (or one thread per task if the common pool has parallelism 1). It is shared with parallel streams and sized for CPU work, so blocking I/O there starves everything: always pass a dedicated executor for blocking calls.

#### R35. A REST API takes 30 seconds because it calls three downstream services. How do you optimize it? {#rest-api-takes-30-seconds}
**Answer:** Measure first (tracing: which call dominates?). If the calls are independent, run them **in parallel** (`CompletableFuture.allOf` with a dedicated executor, or structured concurrency/virtual threads) so latency becomes the *max*, not the *sum*. Then: timeouts on each call, caching of stable data, bulk endpoints instead of N calls, circuit breaker with fallback, or move to async (202 + polling/webhook) if the work is inherently slow.

#### R36. Process vs thread, `start()` vs `run()`, and what happens in the JVM when a thread is created? {#process-vs-thread-start-vs-run}
**Answer:** A **process** has its own address space; **threads** share the process heap and have their own stack and program counter, so they're cheaper but need synchronisation. `thread.start()` asks the JVM to create an OS (platform) thread and call `run()` on it; calling `run()` directly just executes the method in the **current** thread, with no concurrency. Creating a platform thread reserves a stack (≈ 512 KB–1 MB) and a native thread, which is why thousands of them are costly (virtual threads fix this). A thread can be started once; a second `start()` throws `IllegalThreadStateException`.

#### R37. Callable vs Runnable, and Future vs CompletableFuture? {#callable-vs-runnable-future-vs-completablefuture}
**Answer:** `Runnable.run()` returns nothing and can't throw checked exceptions; `Callable<V>.call()` returns a value and may throw. Submitting a `Callable` to an `ExecutorService` gives a **`Future<V>`**, whose only way to get the result is the blocking `get()` (plus `cancel`/`isDone`): no composition, no callbacks. **`CompletableFuture`** is a `Future` that you can also complete manually and **chain** non-blockingly (`thenApply`, `thenCompose`, `thenCombine`, `allOf`, `exceptionally`), run on a chosen executor, and combine with others.

#### R38. `wait()` vs `sleep()`, and why must `wait()`/`notify()` be called inside a synchronized block? {#wait-vs-sleep-notify-synchronized}
**Answer:** `sleep(ms)` pauses the current thread but **keeps any monitors it holds**; it's a `Thread` static method. `wait()` is an `Object` method that **releases the monitor** and parks the thread until `notify()`/`notifyAll()` (or a timeout), then it must re-acquire the lock. `wait`/`notify` must be called while holding that object's monitor because the *condition check and the wait must be atomic*; otherwise a notification could be lost between the check and the wait (lost wake-up). Always call `wait()` in a `while (!condition)` loop (spurious wake-ups). Deadlock risk: `sleep` while holding a lock starves others; `wait` on the wrong monitor or without a notifier hangs forever. Prefer `BlockingQueue`, `Condition` or `CompletableFuture`.

#### R39. Deadlock vs livelock vs starvation: what is the difference? {#livelock-vs-deadlock-starvation}
**Answer:** **Deadlock**: threads block forever, each holding a lock the other needs (cycle). **Livelock**: threads are *not* blocked but keep reacting to each other and make no progress (two people stepping aside in a corridor; transactions endlessly retrying and aborting each other); CPU is busy, work isn't done. **Starvation**: a thread never gets the resource because others (higher priority, unfair locks) always win. Fixes: consistent lock ordering or `tryLock` with timeout for deadlock; randomised backoff for livelock; fair locks, bounded queues and no priority games for starvation.

#### R40. What is false sharing? {#false-sharing}
**Answer:** CPUs move memory in **cache lines** (typically 64 bytes). If two threads write to *different* variables that sit on the same cache line, each write invalidates the other core's copy, so the line ping-pongs between cores and performance collapses even though there is no logical sharing. Typical case: per-thread counters in adjacent array slots. Mitigations: pad or align hot fields so each owner gets its own line (`@Contended`, with `-XX:-RestrictContended`, as used in `LongAdder`/`Striped64`), use `LongAdder` instead of one shared `AtomicLong`, or keep per-thread state thread-local. Diagnose with a profiler showing high cache-miss counts on seemingly independent counters.

#### R41. `CountDownLatch` vs `CyclicBarrier`, `Semaphore` and `Phaser`: when do you use each? {#synchronizers-latch-barrier-semaphore-phaser}
**Answer:** **`CountDownLatch(n)`**: one-shot; threads `await()` until `n` `countDown()`s happened (start-up gate, wait for N workers); can't be reset. **`CyclicBarrier(n)`**: n threads wait for *each other* at a point, then all proceed; **reusable** across rounds, with an optional barrier action (parallel phases of a simulation). **`Semaphore(permits)`**: limits concurrent access to a resource (10 simultaneous API calls; a connection-like pool); `acquire`/`release`, can be fair. **`Phaser`**: a flexible, reusable barrier with a **dynamic number of parties** and multiple phases (register/deregister on the fly). Most code only needs the first three, and `CompletableFuture.allOf` or structured concurrency often replaces a latch today.

#### R42. How would you make a class thread-safe? {#make-class-thread-safe}
**Answer:** In order of preference: (1) **make it immutable** (final fields, no setters, defensive copies): nothing to synchronise; (2) **don't share state** (stateless, confine to a thread/`ThreadLocal`, pass messages); (3) use **thread-safe building blocks** (`ConcurrentHashMap`, `AtomicLong`/`LongAdder`, `BlockingQueue`); (4) **guard mutable state with one lock** consistently (`synchronized` or `ReentrantLock`), covering *every* access including reads and compound actions (check-then-act), with a small critical section; (5) `volatile` only for a single independent flag. Document the thread-safety policy, and make `enum` singletons for shared instances.

#### R43. `ExecutorService` vs `ForkJoinPool`: what is the Fork/Join framework and when do you use it? {#forkjoin-pool-vs-executorservice}
**Answer:** A normal `ThreadPoolExecutor` uses one shared queue; **`ForkJoinPool`** gives each worker its own deque and **work-stealing**: idle workers steal tasks from busy ones. It's designed for **divide-and-conquer, CPU-bound** work: a `RecursiveTask` `fork()`s subtasks until below a threshold, `join()`s the results (parallel sum over an array, parallel sort). It powers parallel streams (`commonPool`) and default `CompletableFuture`. Don't use it for blocking I/O (workers get stuck; use a dedicated pool or virtual threads), and pick a sensible split threshold.

#### R44. How does `ThreadPoolExecutor` work, and what happens when the queue is full? {#threadpoolexecutor-queue-full-sizing}
**Answer:** Submission order: if fewer than `corePoolSize` threads run, start a new one; otherwise **enqueue** the task; only if the queue is *full* does it start threads up to `maximumPoolSize`; if both are full, the **`RejectedExecutionHandler`** fires (`AbortPolicy` throws, `CallerRunsPolicy` runs the task in the caller as back-pressure, `DiscardPolicy`/`DiscardOldestPolicy` drop). Consequence: with an *unbounded* queue the pool never grows past core and memory grows without limit; so use a **bounded** queue and an explicit rejection policy. Sizing: CPU-bound ≈ cores (+1); I/O-bound ≈ cores × (1 + wait/compute), then validate by measurement.

#### R45. `CompletableFuture` vs parallel streams: which is better? {#completablefuture-vs-parallel-streams}
**Answer:** Different tools. A **parallel stream** parallelises *data-parallel, CPU-bound* work over a collection using the shared common pool, with no control over the executor, poor for blocking calls and for tasks of uneven cost. **`CompletableFuture`** composes *asynchronous tasks* (often I/O: several service calls), on an executor you choose, with error handling, timeouts and combination (`allOf`, `thenCombine`). Use parallel streams for large in-memory computation; `CompletableFuture` (with a dedicated pool, or virtual threads) for orchestrating I/O. Never block inside the common pool.

#### R46. What happens if a `thenApply()` stage throws, and how do you recover without breaking the chain? {#completablefuture-exception-recover}
**Answer:** The exception completes that stage **exceptionally**, every dependent stage is skipped and also completes exceptionally (wrapped in `CompletionException`), and `join()` rethrows it. Recover with: `exceptionally(ex -> fallback)` (only on error, returns a value), `handle((value, ex) -> …)` (always called, handles both), or `whenComplete` (observe without changing the result, for logging). Put the recovery where it makes sense: right after the risky stage to keep the rest of the chain running with a fallback, or at the end for a single error path. Add `orTimeout`/`completeOnTimeout` for slow stages, and unwrap `CompletionException` to read the real cause.

#### R47. You have 200 threads but only 10 database connections. What problems occur? {#200-threads-10-db-connections}
**Answer:** 190 threads block waiting for a connection (Hikari `getConnection` times out after `connectionTimeout`, 30 s by default), so request latency and thread count balloon, threads hold their other resources while waiting, and a slow query can cascade into a full outage (thread pool exhausted → upstream timeouts → retries → more load). It also hides the real limit: the DB can only run a handful of queries efficiently, and *more* connections often make it slower. Fix: size the pool to what the DB can take (small, e.g. cores × 2 + spindles), match the thread pool to it or use a bulkhead/semaphore, set short timeouts, shorten transactions (don't hold a connection during remote calls), add caching/batching, and watch pool metrics (active, pending, timeouts).

### Memory & strings

#### R48. Explain Java memory management and the different JVM memory areas. {#java-memory-management-different-jvm}
**Answer:** **Heap** (young: eden + survivors; old; garbage collected), **Metaspace** (class metadata, native memory), **thread stacks** (frames, locals), **PC register** (per-thread), **native method stack**, plus direct buffers and code cache outside the heap. Objects live on the heap; references and primitives in frames; GC reclaims unreachable objects.

#### R49. What is the PC register? {#pc-register}
**Answer:** A small per-thread area holding the address of the JVM instruction currently being executed (undefined while running a native method). It is how a thread resumes after a context switch.

#### R50. Explain String Pool vs Heap memory. {#string-pool-heap-memory}
**Answer:** The string pool (interned strings) is part of the heap since Java 7. Literals and `intern()`ed strings are shared there; `new String(...)` creates a separate object on the heap, outside the pool unless interned.

#### R51. What happens when we use `new String("hello")` if "hello" already exists in the String Pool? {#happens-new-string-hello-hello}
**Answer:** The literal `"hello"` stays in the pool, and `new` still allocates a **second, distinct** object on the heap with the same characters. So `"hello" == new String("hello")` is `false`, and two objects exist. `.intern()` returns the pooled one.

#### R52. Difference between `==` and `.equals()` for `String`. {#equals-string}
**Answer:** `==` compares references (same object?), `.equals()` compares content. Literals can be `==` because they are pooled, which is why the bug hides in tests. Always use `.equals()` (or `Objects.equals` for null-safety).

#### R53. What are stop-the-world pauses, why do they happen, and how do you reduce them? {#stop-the-world-pauses-reduce}
**Answer:** A stop-the-world (STW) pause is when the JVM stops **all application threads** at a safepoint so the collector (or another operation: class redefinition, biased-lock revocation, heap dump) can run safely. Young collections are short; Full GC or phases like G1's remark/evacuation can be long. Reduce them by: picking a low-pause collector (G1 with a pause goal `-XX:MaxGCPauseMillis`, ZGC or Shenandoah for sub-millisecond pauses), producing less garbage (fewer allocations, reuse buffers), sizing the heap correctly (too small → frequent GC, too big with Parallel GC → long pauses), avoiding humongous allocations in G1, and checking GC logs (`-Xlog:gc*`) before tuning.

#### R54. The GC runs every 30 seconds and pauses the application for 2 seconds. How do you fix it? {#gc-every-30s-pause-2s-fix}
**Answer:** First **read the GC log** (`-Xlog:gc*`) to know *which* GC, why it triggers (allocation failure, promotion failure, Metaspace, explicit `System.gc()`), and the heap before/after. If it's a Full GC: the old generation is filling up, either a **leak** (heap after GC keeps rising → heap dump) or an undersized heap. If it's a long young pause: too many survivors/promotions, or an oversized young generation. Options: reduce allocation rate and object lifetime (caches, big collections, per-request objects), right-size the heap/generations, switch from Parallel to **G1** (or ZGC/Shenandoah for strict latency), set a pause goal, and remove explicit `System.gc()` calls (`-XX:+DisableExplicitGC`). Verify with before/after metrics.

## 🎤 Oral quiz

Ten questions picked across the topics. Answer each **aloud in 2–3 minutes** without looking, structuring it as context → options → decision → trade-offs. Then open the linked question and score yourself.

1. [Q66. What are a race condition, a deadlock and thread starvation, and how do you recognise and prevent each?](#race-condition-deadlock-thread-starvation)
2. [Q53. How does pattern matching for `switch` combine with sealed types, and why does that matter for exhaustiveness?](#pattern-matching-switch-combine-sealed)
3. [Q27. What is the `equals`/`hashCode` contract, and what breaks if you override only one?](#equals-hashcode-contract-breaks-override)
4. [Q47. What causes `ConcurrentModificationException`, and what's the correct fix?](#causes-concurrentmodificationexception-correct-fix)
5. [Q70. What is "safe publication" in the Java Memory Model, and why can another thread see a half-constructed object?](#safe-publication-java-memory-model)
6. [Q90. How do you profile a slow or CPU-hungry Java service in production?](#profile-slow-cpu-hungry-java)
7. [Q81. When would you choose virtual threads over a reactive stack (WebFlux) for a high-concurrency I/O-bound service, and vice versa?](#virtual-threads-reactive-stack-webflux)
8. [Q87. What's the difference between `StackOverflowError` and `OutOfMemoryError`, and where does each actually come from?](#stackoverflowerror-outofmemoryerror-each-come)
9. [S1. Production service throws `OutOfMemoryError: Java heap space` after a traffic spike](#production-service-throws-outofmemoryerror-java)
10. [S22. The service hangs on startup roughly one deploy in twenty, with no error and no CPU usage](#service-hangs-startup-roughly-one)

## 📌 Cheat-sheet

### Language basics, strings and I/O

*Start here:* (1) Java is always pass-by-value (objects: the reference is copied); (2) `StringBuilder` in loops, `String.join` for lists; (3) always name the charset and the `Locale`; (4) store `Instant`/UTC, convert to a zone only to display.

- **Overflow** — `int` arithmetic wraps silently (`MAX_VALUE + 1` is negative). *Use `long` for ids and totals, `Math.addExact` where it must fail loudly.*
- **Integer division** — `7 / 2` is `3`. *Cast one operand to `double` or use `BigDecimal` when the fraction matters.*
- **Arrays** — fixed size, `==`/`equals` compare identity. *Use `Arrays.equals`/`Arrays.toString`; prefer `List` in application code.*
- **`List.of` vs `unmodifiableList`** — `of`/`copyOf` are immutable snapshots; `unmodifiableList` is a read-only *view* of a list that can still change.
- **`java.time`** — `LocalDate`/`LocalDateTime` have no zone; `Instant` is a real moment; `ZonedDateTime` applies DST. *Inject a `Clock` to test time.*
- **Files** — `Files.readString` for small files, `Files.lines` in try-with-resources for big ones. *Unclosed streams leak file descriptors.*
- **Serialization** — `Serializable` is fragile and a security risk with untrusted data. *Prefer JSON/Protobuf with an explicit schema.*
- **Annotations** — metadata that does nothing alone; a compiler, processor or framework (via reflection, `RUNTIME` retention) acts on it.


### Collections and equality

*Start here:* (1) override `equals()` and `hashCode()` together; (2) never use `==` to compare objects; (3) never remove from a list while looping over it; (4) use immutable keys in maps.

- **`HashMap` bucket** — a slot holding the entries whose keys share a hash. When a bucket has more than 8 entries and the table has at least 64 buckets, Java turns the chain into a tree; it goes back to a list below 6 entries. *A bad `hashCode()` degrades O(1) toward O(log n).*
- **`equals()`/`hashCode()` contract** — equal objects must return the same hash. *If you break it, the map silently stores duplicate keys, which is worse than being slow.*
- **Mutable hash keys** — if a field used in `hashCode()` changes after insertion, the entry ends up in the wrong bucket. *`contains`/`remove` can no longer find it and it leaks; key on immutable ids or records.*
- **`ConcurrentModificationException`** — thrown by *fail-fast* iterators (they check a change counter, `modCount`, on every step) when the collection changes mid-loop. *Fix: `Iterator.remove()` or `removeIf`, not a manual remove during iteration or an index-based workaround.*

  ```java
  list.removeIf(x -> x.isExpired());   // safe
  ```

- **`Integer` cache** — Java reuses `Integer` objects for -128..127 (this is *specified*, not luck). *`==` "works" by contract in that range and breaks (also by contract) outside it; always use `.equals()` or unbox.*
- **`Optional`** — a container for "maybe no value". *Use it only as a return type, not for fields or parameters.*
- **`Optional.orElse` vs `orElseGet`** — `orElse(x)` always evaluates `x` (eager); `orElseGet(() -> x)` only when empty (lazy). *`get()` just moves the exception: prefer `orElseThrow`, `map` or `flatMap`.*
- **Streams** — a pipeline that is lazy (nothing runs until a *terminal* operation like `collect`) and single-use. *Never mutate shared state from `parallel().forEach`.*
- **`Stream.toList()` vs `Collectors.toMap`** — `toList()` returns an unmodifiable list. *`toMap` throws on duplicate keys unless you give a merge function.*

### Design patterns and language features

*Start here:* (1) prefer an `enum` for a singleton; (2) catch specific exceptions, never an empty `catch (Exception e) {}`; (3) use try-with-resources for anything closeable.

- **Singleton, ranked best to worst** — `enum` (also blocks reflection/deserialization attacks) ≈ Bill Pugh static holder (a private static inner class that holds the instance; best when it can't be an enum) > double-checked locking with `volatile` > `synchronized` accessor > eager `static final`.
- **try-with-resources** — closes resources automatically, in reverse order of opening. *If both the try block and `close()` throw, the try exception wins and the `close()` one is attached as "suppressed"; a hand-written `finally` often silently loses one of the two.*
- **Checked vs unchecked exceptions** — checked = recoverable conditions the compiler forces you to handle; unchecked = programming errors. *`catch (Exception e) {}` is the anti-pattern both designs try to prevent.*
- **Type erasure** — generics are removed at compile time, so the JVM no longer sees `List<String>`. *It breaks overloading by generic parameter, generic array creation and `instanceof ParameterizedType`; the compiler patches polymorphism with synthetic bridge methods.* *(advanced)*
- **Sealed types + `switch` pattern matching** — the compiler checks that you covered every case (exhaustiveness). *Adding a defensive `default` branch throws that guarantee away.*
- **Money** — never use `double`. Build `BigDecimal` from a `String` or `valueOf`. *Compare with `compareTo`, not `equals` (which also compares scale: `2.0` vs `2.00`).*
- **`BigDecimal.divide` and rounding** — `divide` needs a scale or `MathContext`. *The rounding mode (`HALF_EVEN` vs `HALF_UP`) and the rounding point are business rules, not technical details.*
- **Shared `SimpleDateFormat`/`DecimalFormat`** — they are not thread-safe. *Under load, output gets corrupted; use the immutable `java.time` formatters.*
- **DST (daylight saving time)** — `LocalDateTime` has no time zone, so clock gaps and overlaps break wall-clock schedules. *Store `Instant`, compute local schedules with `ZonedDateTime`, inject a `Clock` in tests.*

### Concurrency

*Start here:* (1) `volatile` = visibility, not atomicity; (2) `synchronized` = lock + visibility; (3) don't block the common pool; (4) bound your thread-pool queues.

- **`synchronized`** — mutual exclusion (one thread at a time) plus a *happens-before* edge: everything written before the lock is released is visible to the next thread that takes it.
- **`volatile`** — guarantees other threads see the latest value, nothing more. *No atomicity for compound operations like `i++` (read-modify-write).*
- **Safe publication** — handing an object to another thread correctly. *Without a happens-before edge, the other thread may see the reference but default field values (`0`/`null`). Use `volatile`, `final`, static init or locks, and never leak `this` from a constructor.*
- **Common pool trap** — `parallelStream()` and default-async `CompletableFuture` share one JVM-wide pool, `ForkJoinPool.commonPool()`. *A blocking call in either can starve unrelated code elsewhere in the process.*
- **`thenCompose` vs `thenApply`** — `thenApply` transforms a value; `thenCompose` chains a step that itself returns a `CompletableFuture`. *Using `thenApply` there gives a nested future by mistake.*
- **Unbounded executor queue** (`newFixedThreadPool`) — the queue grows without limit, so there is no back-pressure (no signal to slow callers down). *Latency grows for minutes, then OOM (`OutOfMemoryError`); use a bounded `ThreadPoolExecutor` + rejection policy + timeouts.*
- **Virtual threads** — cheap threads managed by the JVM, unmounted from their carrier (OS) thread while blocked on I/O. *Traps: `synchronized` around I/O pins the carrier thread; a `ThreadLocal` habit that was harmless with platform threads is not at virtual-thread scale.*
- **`ThreadLocal` vs `ScopedValue`** — `ThreadLocal` is mutable and unscoped (leaks on pooled threads, heavy with virtual threads). *`ScopedValue` (final in JDK 25) is immutable, bounded and auto-cleaned.*
- **`ReentrantLock`/`StampedLock`** — pick them for `tryLock` timeouts, interruptibility, several `Condition`s, or optimistic reads. *Always `unlock()` in `finally`; `StampedLock` is not reentrant. `synchronized` pinning of virtual threads was largely removed in JDK 24.* *(advanced)*
- **Class-init deadlock** — cyclic `static` initializers across threads hang inside `<clinit>` (the class-initializer method), often invisible to the deadlock detector. *A failed initializer poisons the class (`NoClassDefFoundError` afterwards): read the *first* error.* *(advanced)*

### Memory, GC and the JVM

*Start here:* (1) GC frees what is *unreachable*, not what is unused; (2) `StackOverflowError` = too-deep recursion, `OutOfMemoryError` = out of memory in a region; (3) a container can be OOMKilled even if the heap is fine.

- **GC roots** — the starting points the GC follows to find live objects: stack locals, static fields, JNI (native code) references. *It uses reachability, not reference counting, so cycles are not leaks.*
- **Leak despite GC** — unintended reachability. *Typical causes: static collections, listeners never removed, a `ThreadLocal` not cleared on pooled threads (worse at virtual-thread scale).*
- **`StackOverflowError`** — the stack region is full, usually from unbounded recursion.
- **`OutOfMemoryError`** — heap, metaspace or native-thread region exhausted: read the message after the colon. *Raising `-Xmx`/`-Xss` (max heap / thread stack size) delays, but does not fix, a genuinely unbounded algorithm.*
- **Collectors** — G1 = safe default with a tunable pause goal. ZGC/Shenandoah = concurrent, sub-millisecond pauses flat across heap size, at some CPU/throughput cost. *Pick by the service's real latency SLO (target), not by reputation.*
- **OOMKilled with a healthy heap** — the culprit is native memory (direct buffers, Metaspace, thread stacks). *Budget heap + non-heap inside the container limit and inspect with NMT (Native Memory Tracking): `jcmd VM.native_memory`.*
- **Native image vs JVM** — Native Image compiles ahead of time under a closed-world assumption: dead code is dropped, classes are initialized at build time, no JIT/interpreter/Metaspace at runtime. *Wins: ~tens-of-ms startup, several times less RSS. Costs: lower peak throughput (use PGO), long builds, reflection/proxies need hints, weaker tooling. Pick it for serverless/CLI/scale-to-zero; keep the JVM (plus AppCDS/CRaC) for long-running throughput services.*
- **Race, deadlock, starvation** — race = outcome depends on timing (unsynchronised read-modify-write); deadlock = threads wait on each other's locks in a cycle; starvation = a thread never gets its turn. *Prevent: immutability, one global lock order, `tryLock` with timeout, fair queues; diagnose deadlocks with `jstack`/`jcmd Thread.print`.*
