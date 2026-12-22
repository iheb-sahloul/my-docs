# Design Patterns

Read it top to bottom: each group builds on the one before. 🟢 learn first · 🟡 senior trap or nuance · 🔴 open design
discussion. You do not need to memorise every pattern: know the **problem** each one solves.

## 1. Basics

The ideas every pattern is built on. Read all of them before the patterns, starting with coupling and cohesion.

### Q1. 🟢 What is a design pattern, and what are the three GoF families? {#what-is-design-pattern}

**In one sentence:** a design pattern is a named, reusable way to solve a problem that keeps coming back in code.

**Everyday analogy:** a cooking technique. "Braise it" is not a full recipe, but every cook knows what you mean.

**The problem:** without shared names, you explain the same design from scratch in every discussion, and each developer
reinvents it with its own bugs.

**The three families** come from the 1994 book by the "Gang of Four" (**GoF**, its four authors), which lists 23 patterns:

| Family | Question it answers | Examples |
|---|---|---|
| **Creational** | How do I **create** objects? | Singleton, Factory, Builder |
| **Structural** | How do I **assemble** objects? | Adapter, Decorator, Facade |
| **Behavioral** | How do objects **talk and share work**? | Strategy, Observer, State |

**Example:** you already use three of them in plain Java:

```java
var sb = new StringBuilder().append("a").append("b");       // close to Builder
var in = new BufferedInputStream(new FileInputStream(f));   // Decorator
names.sort(Comparator.reverseOrder());                      // Strategy
```

**Trap:** a pattern is a tool, not a goal. Start with the simplest code, and use a pattern when you actually feel the
problem it solves.

### Q2. 🟢 What are coupling and cohesion? {#coupling-cohesion}

**In one sentence:** **coupling** is how much one class depends on another; **cohesion** is how well the things inside
one class belong together. Aim for **low coupling, high cohesion**.

**Everyday analogy:** a lamp with a plug (low coupling: swap it in seconds) versus a lamp wired into the wall. A toolbox
holding only electrician tools has high cohesion; a junk drawer has low cohesion.

**The problem:** with high coupling, one change breaks distant code. With low cohesion, a class changes for unrelated
reasons and nobody knows where logic lives.

**Example:**

```java
// Bad: tightly coupled to MySQL and SMTP, and doing unrelated jobs
class OrderManager {
    MySqlDatabase db = new MySqlDatabase();
    void save(Order o) { db.insert(o); }
    void sendEmail(Order o) { /* SMTP code */ }
    String toPdf(Order o) { /* PDF code */ return ""; }
}

// Better: one job per class, depending on an interface
class OrderService {
    private final OrderRepository repo;           // interface: MySQL, Postgres, in-memory
    OrderService(OrderRepository repo) { this.repo = repo; }
    void place(Order o) { repo.save(o); }
}
```

**Trap:** zero coupling is impossible. Depending on `String` or `List` is fine; depend loosely on what is **likely to
change** (database, external API, business rules).

### Q3. 🟢 What do DRY, KISS and YAGNI mean? {#dry-kiss-yagni}

| Rule | Plain meaning | Everyday analogy |
|---|---|---|
| **DRY**: Don't Repeat Yourself | each business rule is written in **one** place | one master calendar, not three that disagree |
| **KISS**: Keep It Simple | pick the simplest design that works | a door handle, not a motorised door |
| **YAGNI**: You Aren't Gonna Need It | do not build for a need you only imagine | do not buy a bus because you might have six children |

**Example:**

```java
// DRY: the VAT rule lives once
static final BigDecimal VAT = new BigDecimal("0.20");
BigDecimal withVat(BigDecimal net) { return net.add(net.multiply(VAT)); }

// KISS: no VatStrategyFactory for a single fixed rate
// YAGNI: no "currency plugin system" while the shop only sells in euros
```

**Trap:** DRY is about **knowledge**, not identical-looking lines. Two rules that happen to have the same code today
(VAT on goods, a commission of 20%) will change separately: merging them couples them.

### Q4. 🟢 What does "program to an interface, not an implementation" mean? {#program-to-interface}

**In one sentence:** declare variables and parameters with the **most general type that does the job**, so the concrete
class can change without touching the caller.

**Everyday analogy:** a wall socket. Your laptop only cares about the socket's shape, not which power station is behind it.

**The problem:** code that names a concrete class everywhere must be edited everywhere when that class is replaced.

**Example:**

```java
interface MessageSender { void send(String to, String text); }
class SmsSender implements MessageSender { public void send(String to, String text) { /* ... */ } }
class EmailSender implements MessageSender { public void send(String to, String text) { /* ... */ } }

class Alerts {
    private final MessageSender sender;                       // not "EmailSender"
    Alerts(MessageSender sender) { this.sender = sender; }
    void warn(String user) { sender.send(user, "Low balance"); }
}
```

**You already use it:** `List<String> names = new ArrayList<>();` — the rest of the code only knows `List`.

```mermaid
classDiagram
  class MessageSender {
    <<interface>>
    send(to, text)
  }
  Alerts --> MessageSender
  MessageSender <|.. SmsSender
  MessageSender <|.. EmailSender
```

**Trap:** an interface with a single implementation, "just in case", is noise. See [Q50](#design-pattern-engineering-right-call).

### Q5. 🟢 What does "favor composition over inheritance" mean? {#composition-over-inheritance}

**In one sentence:** **composition** ("has a") means a class holds another object and uses it; **inheritance** ("is a")
means it extends a class. Prefer "has a".

**Everyday analogy:** a car **has** an engine. You can change the engine without building a new species of car.

**The problem:** a subclass is glued to its parent: a change in the parent can break it, and combining features needs one
subclass per combination.

**Example:**

```java
// Inheritance: a Stack IS an ArrayList, so anyone can insert in the middle and break it
class BadStack<T> extends ArrayList<T> { void push(T t) { add(t); } }

// Composition: a Stack HAS a list, and exposes only what a stack does
class GoodStack<T> {
    private final Deque<T> items = new ArrayDeque<>();
    void push(T t) { items.push(t); }
    T pop() { return items.pop(); }
}
```

**You already use it:** `java.util.Stack extends Vector` is the JDK's own example of this mistake.

**Trap:** inheritance is still right for a true "is a" where the child keeps every promise of the parent (see L in
[Q6](#solid-principles)). Many patterns (Strategy, Decorator, State) are composition applied to a specific problem.

### Q6. 🟢 What are the SOLID principles, with a code example for each? {#solid-principles}

**In one sentence:** five rules that make code easier to change without breaking what already works.

| Letter | Principle | In plain words |
|---|---|---|
| **S** | Single Responsibility | a class has **one reason to change** |
| **O** | Open/Closed | add behavior by adding code, not by editing working code |
| **L** | Liskov Substitution | a subclass can stand in for its parent without surprises |
| **I** | Interface Segregation | several small interfaces rather than one big one |
| **D** | Dependency Inversion | business code depends on **interfaces**, not on technical details |

**Everyday analogy:** S: a chef cooks, a cashier takes money. O: add an app to your phone without opening the phone.
L: any AA battery works in the remote. I: a TV remote without the washing-machine buttons. D: the lamp depends on the
socket, not on the power station.

**Example:**

```java
// S: one reason to change
// Bad: OrderService computes the price, saves to the database AND sends the e-mail
class OrderService {
    void place(Order o) { price(o); repo.save(o); mailer.send(o); }   // three reasons to change
}
// Better: PricingService, OrderRepository, NotificationService; OrderService only coordinates

// O: add behavior without touching existing code
interface DiscountPolicy { BigDecimal apply(BigDecimal amount); }
class VipDiscount implements DiscountPolicy { public BigDecimal apply(BigDecimal a) { return a.multiply(new BigDecimal("0.90")); } }
class BlackFridayDiscount implements DiscountPolicy { /* a new class, nothing else to edit */ }
// Bad: if (type.equals("VIP")) ... else if ... edited for every new discount

// L: the parent's promise must stay true
class Rectangle { void setWidth(int w) { this.w = w; } void setHeight(int h) { this.h = h; } int area() { return w * h; } }
class Square extends Rectangle {
    @Override void setWidth(int w) { this.w = w; this.h = w; }   // surprise: changing width changes height
}
// setWidth(5); setHeight(4); you expect area() == 20, a Square gives 16
// Fix: Square does not extend Rectangle; both implement a Shape interface with area()

// I: do not force a class to implement what it does not use
interface Worker { void work(); void eat(); }   // a Robot has no use for eat()
interface Workable { void work(); }
interface Feedable { void eat(); }              // Human implements both, Robot only Workable

// D: depend on the interface, receive the implementation from outside
class PaymentService {
    private final PaymentGateway gateway;                              // interface
    PaymentService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

**Trap:**

- Applying **O** everywhere creates useless hierarchies: add the abstraction at the second variant, not the first (see S4).
- **L** is most often broken by a subclass that throws `UnsupportedOperationException`
  (`Collections.unmodifiableList(...).add(...)` is the JDK example).
- **D** is not "inject with Spring". What matters is that the business code **owns** the interface; injection is only how
  the implementation arrives.

### Q7. 🟢 What is Dependency Injection, and why does it matter? {#dependency-injection}

**In one sentence:** a class does not create the objects it needs; someone hands them to it, usually through the
constructor.

**Everyday analogy:** a surgeon does not go and buy a scalpel mid-operation; it is handed to them.

**The problem:** `new StripeClient()` inside a service means you cannot replace it, and a test would call the real Stripe.

**Example:**

```java
// Bad: the dependency is hidden and fixed
class Checkout {
    private final StripeClient stripe = new StripeClient();
}

// Good: injected
class Checkout {
    private final PaymentGateway gateway;
    Checkout(PaymentGateway gateway) { this.gateway = gateway; }
}

new Checkout(new StripeGateway());   // production
new Checkout(new FakeGateway());     // test, no network
```

**You already use it:** Spring creates your beans and passes them to constructors. The framework doing this is called an
**IoC container** (Inversion of Control: it controls creation instead of your code).

```mermaid
flowchart LR
  Container[Spring container] -->|creates| G[StripeGateway]
  Container -->|passes it to| C[Checkout]
```

**Trap:** field injection (`@Autowired` on a field) hides dependencies and blocks `final`. Use the constructor; ten
constructor parameters is a sign the class does too much.

## 2. Creational patterns

They control **how objects get created**, so callers do not depend on construction details. Learn factories and Builder
first: you will meet them every day.

### Q8. 🟢 What problem does Singleton solve, and how do you implement it thread-safely in Java? {#problem-singleton-solve-implement-thread}

**In one sentence:** a class that has exactly **one instance**, reachable from everywhere.

**Everyday analogy:** a country has one central bank; you do not open a new one each time you need it.

**The problem:** some things are unique in a program (a configuration registry, a connection pool). Two copies would
disagree or waste resources.

**Example:** the naive `if (instance == null) instance = new Foo();` is **not** thread-safe: two threads can both see
`null` and create two objects. Use one of these:

```java
// 1. Enum: the shortest correct form; also safe against reflection and serialization
public enum ConfigRegistry {
    INSTANCE;
    public String get(String key) { /* ... */ return null; }
}

// 2. Holder class: created only on first use, no locking
public class ConnectionSettings {
    private ConnectionSettings() {}
    private static class Holder { static final ConnectionSettings INSTANCE = new ConnectionSettings(); }
    public static ConnectionSettings getInstance() { return Holder.INSTANCE; }
}

// 3. Eager: simplest, always created
public class Clock { public static final Clock INSTANCE = new Clock(); private Clock() {} }
```

**You already use it:** `Runtime.getRuntime()`. A Spring bean is "one instance **per container**", without the global
access.

**Trap:** double-checked locking without `volatile` looks right and is wrong: another thread can see a half-built object.
If you use it, the field must be `private static volatile Foo instance;`. See
[Java Q74](java-core-jvm.md#name-thread-safe-singleton-implementation) for the JVM mechanics, and read
[Q9](#many-senior-engineers-treat-singleton) before using a Singleton at all.

### Q9. 🟡 Why do many senior engineers treat Singleton as an anti-pattern? {#many-senior-engineers-treat-singleton}

**In one sentence:** it is a **global variable** with a nicer name. (An **anti-pattern** is a common solution that
usually causes more problems than it solves.)

**Everyday analogy:** a shared office whiteboard: anyone can change it, and you never know who did.

**The problem:** the dependency is **invisible** in the constructor, you **cannot replace** it in a test, and its state
**leaks between tests** running in the same JVM, so tests fail randomly (see S1).

**Example:**

```java
// Hidden dependency
class ReportGenerator {
    void generate() { String key = ConfigRegistry.INSTANCE.get("api.key"); }
}

// Same "one instance", but visible and replaceable
class ReportGenerator {
    private final Config config;
    ReportGenerator(Config config) { this.config = config; }
}
```

In Spring, a normal bean already gives you one instance, injected: see [Q7](#dependency-injection).

**Trap:** answering "it is fine, mine is thread-safe" misses the point. The objection is testability and hidden coupling,
not thread safety. A stateless or read-only singleton is much less harmful than a mutable one.

### Q10. 🟢 What are a simple factory and a static factory method? {#simple-static-factory}

**In one sentence:** a method whose job is to **build and return** an object, so callers do not write `new` with the
details.

**Everyday analogy:** you order "a cappuccino" at the counter; you do not assemble it yourself.

**The problem:** constructors all have the class name, so they cannot explain themselves, and the choice of concrete
class gets copied across the code.

**Example:**

```java
// Static factory method: a named constructor
class Money {
    private final long cents;
    private Money(long cents) { this.cents = cents; }
    static Money ofEuros(long euros) { return new Money(euros * 100); }
    static Money ofCents(long cents) { return new Money(cents); }
}

// Simple factory: one place that picks the class
class NotificationFactory {
    static Notification create(String channel) {
        return switch (channel) {
            case "sms"   -> new SmsNotification();
            case "email" -> new EmailNotification();
            default      -> throw new IllegalArgumentException(channel);
        };
    }
}
```

**You already use it:** `List.of()`, `Optional.of()`, `LocalDate.now()`, `Integer.valueOf()` (which may return a cached
object, something a constructor cannot do).

**Trap:** neither is one of the 23 GoF patterns. Do not call them "Factory Method" in an interview: that is the next
question.

### Q11. 🟢 What is the difference between Factory Method and Abstract Factory? {#factory-method-abstract-factory}

**In one sentence:** **Factory Method** lets a subclass decide **one** product to create; **Abstract Factory** creates a
**family** of products that must match.

**Everyday analogy:** Factory Method: each pizzeria branch decides how to make "its pizza". Abstract Factory: a
furniture collection, where the chair, table and sofa are all from the same style.

**The problem:** without Abstract Factory you can end up with a dark button next to a light checkbox.

**Example:**

```java
// Factory Method: one product, chosen by the subclass
abstract class DocumentExporter {
    abstract Exporter createExporter();
    void export(Document d) { createExporter().write(d); }
}
class PdfDocumentExporter extends DocumentExporter {
    Exporter createExporter() { return new PdfExporter(); }
}

// Abstract Factory: a whole matching family
interface UiFactory {
    Button createButton();
    Checkbox createCheckbox();
}
class DarkThemeFactory implements UiFactory {
    public Button createButton() { return new DarkButton(); }
    public Checkbox createCheckbox() { return new DarkCheckbox(); }
}
```

```mermaid
classDiagram
  class UiFactory {
    <<interface>>
    createButton()
    createCheckbox()
  }
  UiFactory <|.. DarkThemeFactory
  UiFactory <|.. LightThemeFactory
```

**You already use it:** `Collection.iterator()` is a Factory Method. JDBC's `Connection` creating matching `Statement`
objects works like an Abstract Factory.

**Trap:** reciting both definitions without the word "family" sounds memorised. And adding a **new product** to an
Abstract Factory forces every factory to change.

### Q12. 🟢 When does a Builder beat long constructors or setters? {#builder-beat-telescoping-constructor-plain}

**In one sentence:** you set the parts **by name, one at a time**, then call `build()` to get the finished object.

**Everyday analogy:** ordering a sandwich: bread, then filling, then sauce, then "that's it".

**The problem:** `new Pizza(12, true, false, true)` — which `boolean` is which? This pile of constructors is called
**telescoping**. Setters read well but leave a half-filled, changeable object.

**Example:**

```java
Pizza pizza = new Pizza.Builder().size(Size.LARGE).cheese(true).build();

class Pizza {
    private final Size size;
    private final boolean cheese;
    private Pizza(Builder b) { this.size = b.size; this.cheese = b.cheese; }

    static class Builder {
        private Size size; private boolean cheese;
        Builder size(Size s)    { this.size = s; return this; }
        Builder cheese(boolean c) { this.cheese = c; return this; }
        Pizza build() {
            if (size == null) throw new IllegalStateException("size is required");  // checks across fields go here
            return new Pizza(this);
        }
    }
}
```

**You already use it:** `HttpRequest.newBuilder()`, `Stream.builder()`, Lombok's `@Builder`.

**Trap:** on a class with two fields it is pure boilerplate; a `record` is enough. Builder pays off with many optional
values, rules across fields, and an object that must not change.

### Q13. 🟡 What is the concurrency trap with a shared Builder? {#concurrency-trap-shared-mutable-builder}

**In one sentence:** the object you build can be immutable, but the **builder is not**: sharing it between threads mixes
their values.

**Everyday analogy:** two waiters writing two orders on the same notepad page.

**The problem:** someone keeps one builder in a field "to save memory". Concurrent calls overwrite each other, with no
exception.

**Example:**

```java
class Client {
    private final RequestBuilder builder = new RequestBuilder();   // shared: wrong

    Request forTenant(String tenant) {
        builder.header("X-Tenant", tenant);      // thread B can overwrite this...
        return builder.build();                  // ...so thread A sends B's tenant
    }
}
// Fix: create a new builder inside the method
Request forTenant(String tenant) { return new RequestBuilder().header("X-Tenant", tenant).build(); }
```

**Trap:** a builder is **single-use and single-threaded**. Reusing it to avoid a tiny allocation can leak one customer's
data to another.

### Q14. 🟢 When does Prototype (cloning) beat calling `new`? {#prototype-pattern-cloning-beat-calling}

**In one sentence:** create a new object by **copying** an existing, configured one.

**Everyday analogy:** photocopying a filled-in form and changing only the name.

**The problem:** building the object is expensive (database reads, heavy computation), or you only have an instance and
do not know its exact class.

**Example:**

```java
class Report {
    private final String title;
    private final List<String> sections;
    Report(String title, List<String> sections) { this.title = title; this.sections = sections; }

    Report copy() { return new Report(title, new ArrayList<>(sections)); }   // copy the list too
}

Report template = loadMonthlyTemplate();   // slow, done once
Report january = template.copy();          // fast
```

**You already use it:** `new ArrayList<>(other)` is a copy constructor. Spring's `prototype` scope only shares the name:
it creates a new bean each time, it does not copy one.

**Trap:** a **shallow copy** copies the references, so original and copy share the same list, and changing one changes the
other. `Object.clone()` is shallow and awkward: prefer an explicit copy method or constructor.

## 3. Structural patterns

They control **how objects are assembled**. Learn Adapter and Facade first; Decorator and Proxy look alike, so read them
together.

### Q15. 🟢 How does Adapter connect two incompatible interfaces? {#adapter-reconcile-two-incompatible-interfaces}

**In one sentence:** a small class that **translates** the interface you have into the interface you need.

**Everyday analogy:** a travel plug adapter.

**The problem:** a third-party library has other method names and types than your code expects, and you cannot change it.

**Example:**

```java
interface PaymentGateway { void pay(BigDecimal euros); }           // what our code expects

class LegacyBankSdk { void makeTransfer(long cents) { /* ... */ } } // what we got

class BankAdapter implements PaymentGateway {
    private final LegacyBankSdk sdk = new LegacyBankSdk();
    public void pay(BigDecimal euros) { sdk.makeTransfer(euros.movePointRight(2).longValueExact()); }
}
```

```mermaid
classDiagram
  class PaymentGateway {
    <<interface>>
    pay(euros)
  }
  PaymentGateway <|.. BankAdapter
  BankAdapter --> LegacyBankSdk : translates to
```

An **object adapter** (above) holds the adapted object. A **class adapter** inherits from it, which needs multiple class
inheritance, so in Java you almost always write the object form.

**You already use it:** `Arrays.asList(array)`, `new InputStreamReader(inputStream)` (bytes to characters).

**Trap:** adapting your **own** code to hide a badly designed interface only adds a layer. Fix the interface instead.

### Q16. 🟢 What problem does Facade solve? {#specific-problem-facade-solve-complex}

**In one sentence:** one **simple method** in front of a complicated set of classes.

**Everyday analogy:** a car's start button: it drives fuel, ignition and starter motor for you.

**The problem:** every caller must learn the subsystem and call its parts in the right order.

**Example:**

```java
class CheckoutFacade {
    private final Inventory inventory;
    private final Payments payments;
    private final Shipping shipping;
    // constructor omitted

    void checkout(Order order) {          // callers only need this
        inventory.reserve(order);
        payments.charge(order);
        shipping.schedule(order);
    }
}
```

```mermaid
flowchart LR
  Client --> F[CheckoutFacade]
  F --> Inventory
  F --> Payments
  F --> Shipping
```

**You already use it:** SLF4J is a facade over logging libraries; `JdbcTemplate` hides JDBC's steps.

**Trap:** a facade that grows a parameter for every option becomes the whole subsystem again. Let advanced callers use the
subsystem directly; a facade simplifies, it is not a security barrier.

### Q17. 🟢 How does Decorator differ from subclassing? {#decorator-differ-just-subclassing-add}

**In one sentence:** **wrap** an object in another one with the same interface to add behavior.

**Everyday analogy:** layers of clothing: add a jumper, add a raincoat; you are still the same person underneath.

**The problem:** with subclasses you need `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`... one class per
combination.

**Example:**

```java
interface Coffee { double cost(); }
class SimpleCoffee implements Coffee { public double cost() { return 2.0; } }

abstract class CoffeeDecorator implements Coffee {
    protected final Coffee wrapped;
    CoffeeDecorator(Coffee c) { this.wrapped = c; }
}
class Milk extends CoffeeDecorator {
    Milk(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 0.5; }
}
class Sugar extends CoffeeDecorator {
    Sugar(Coffee c) { super(c); }
    public double cost() { return wrapped.cost() + 0.2; }
}

Coffee order = new Sugar(new Milk(new SimpleCoffee()));   // 2.7, any mix, no new class
```

```mermaid
flowchart LR
  Call["cost()"] --> Sugar --> Milk --> SimpleCoffee
```

**You already use it:** `new BufferedInputStream(new FileInputStream(f))`, `Collections.synchronizedList(list)`.

**Trap:** every layer keeps the **same** interface. If the new behavior needs new methods, Decorator is the wrong tool.

### Q18. 🟡 When does stacking Decorators become worse than subclassing? {#stacking-decorators-become-worse-inheritance}

**In one sentence:** when the **order** of the wrappers matters and nothing tells you what it is.

**Everyday analogy:** socks then shoes works; shoes then socks does not, and nobody wrote that down.

**The problem:** five nested wrappers, built in different places, are hard to read and to debug.

**Example:**

```java
Service a = new Caching(new Authorizing(real));   // bug: a cached answer skips the permission check
Service b = new Authorizing(new Caching(real));   // correct: check first, then use the cache
// same classes, both compile
```

**Trap:** past three or four layers with ordering rules, build the chain in **one** method with a comment saying why, or
use an explicit ordered list (see S3).

### Q19. 🟢 What is a Proxy, its variants, and how does it differ from Decorator? {#proxy-variants-differ-decorator}

**In one sentence:** a stand-in with the same interface that **controls access** to the real object.

**Everyday analogy:** a receptionist: you talk to them, and they decide when and whether you reach the manager.

**The problem:** you want lazy loading, permission checks, caching or transactions without putting that code in the class.

| Variant | What it does |
|---|---|
| **Virtual** | creates the expensive object only when first used |
| **Protection** | checks permissions before delegating |
| **Remote** | stands for an object on another machine |
| **Logging / caching** | records calls, or answers without calling |

**Example:**

```java
interface Image { void display(); }
class RealImage implements Image {
    RealImage(String path) { /* slow: reads the file */ }
    public void display() { }
}
class LazyImage implements Image {
    private final String path;
    private RealImage real;
    LazyImage(String path) { this.path = path; }
    public void display() {
        if (real == null) real = new RealImage(path);   // loaded only if actually shown (not thread-safe)
        real.display();
    }
}
```

**Proxy vs Decorator:** the code looks the same, the **intent** differs. A Decorator adds behavior you chose to stack; a
Proxy controls access, often without the caller knowing.

**You already use it:** Spring's `@Transactional`, `@Cacheable`, `@Async` and security annotations.

```mermaid
flowchart LR
  Caller --> P["Proxy (JDK or CGLIB)"] --> I["Interceptor: transaction, cache, security"] --> B[Real bean]
```

```java
// A JDK dynamic proxy that times every call
PaymentService proxy = (PaymentService) Proxy.newProxyInstance(
        PaymentService.class.getClassLoader(),
        new Class<?>[] { PaymentService.class },
        (p, method, args) -> {
            long t0 = System.nanoTime();
            try { return method.invoke(real, args); }
            finally { System.out.println(method.getName() + ": " + (System.nanoTime() - t0) + " ns"); }
        });
```

- **JDK proxy:** needs an interface and generates a class implementing it. **CGLIB:** generates a **subclass** of the
  target; Spring Boot's default.

**Trap:**

- **Self-invocation:** `this.other()` inside a bean **bypasses** the proxy, so `@Transactional`, `@Cacheable` and `@Async`
  do not apply. Move the method to another bean.
- CGLIB cannot intercept `final` or `private` methods, and the class must not be `final`.
- `@Configuration` classes are proxied too: that is why calling a `@Bean` method returns the same instance.
- A Hibernate `LAZY` association is a proxy, so `getClass()` can surprise you: use `Hibernate.unproxy`.

See [Spring Q54, JDK and CGLIB proxies](spring-architecture.md#practical-jdk-dynamic-proxies-cglib) and
[Spring Q55, `@Transactional` and the proxy](spring-architecture.md#since-transactional-relies-proxy-pattern).

### Q20. 🟢 What is Composite? {#composite-pattern}

**In one sentence:** treat **one item** and a **group of items** the same way.

**Everyday analogy:** a box can contain objects and other boxes; "how heavy is it?" works for both.

**The problem:** code full of `if (it is a folder) loop... else ...` for every operation on a tree.

**Example:**

```java
interface Node { long size(); }

record FileNode(long bytes) implements Node {
    public long size() { return bytes; }
}
record Folder(List<Node> children) implements Node {
    public long size() { return children.stream().mapToLong(Node::size).sum(); }   // recursion does the work
}

Node root = new Folder(List.of(new FileNode(10), new Folder(List.of(new FileNode(5)))));
root.size();   // 15
```

```mermaid
classDiagram
  class Node {
    <<interface>>
    size()
  }
  Node <|.. FileNode
  Node <|.. Folder
  Folder o-- Node : children
```

**You already use it:** the HTML DOM, React component trees, `java.awt.Container`.

**Trap:** do not put `add()` and `remove()` on the common interface: a file would have to throw, breaking L of SOLID.

### Q21. 🟡 What is Bridge? {#bridge-pattern}

**In one sentence:** when a thing varies in **two independent ways**, split it into two hierarchies linked by
composition.

**Everyday analogy:** remote controls and TVs: any remote model works with any TV brand, and each evolves alone.

**The problem:** message type (alert, reminder) × channel (SMS, email) gives `SmsAlert`, `EmailAlert`, `SmsReminder`,
`EmailReminder`... The count is multiplied.

**Example:**

```java
interface Channel { void deliver(String text); }                    // way 1: how to send
class Sms implements Channel { public void deliver(String t) { } }
class Email implements Channel { public void deliver(String t) { } }

abstract class Message {                                            // way 2: what to send
    protected final Channel channel;                                // the "bridge"
    Message(Channel channel) { this.channel = channel; }
    abstract void send(String text);
}
class Alert extends Message {
    Alert(Channel c) { super(c); }
    void send(String text) { channel.deliver("URGENT: " + text); }
}

new Alert(new Sms()).send("Disk full");
```

```mermaid
classDiagram
  Message o-- Channel : bridge
  Message <|-- Alert
  Message <|-- Reminder
  Channel <|.. Sms
  Channel <|.. Email
```

**You already use it:** JDBC: your code uses the JDBC API, the driver for each database is the other side. SLF4J and its
logging backends.

**Trap:** versus Adapter: Bridge is **designed up front** so two sides can grow; Adapter **repairs** a mismatch
afterwards. With only one varying side, you want Strategy.

### Q22. 🟡 What is Flyweight? {#flyweight-pattern}

**In one sentence:** **share** identical immutable objects instead of creating thousands of copies.

**Everyday analogy:** a library: a hundred readers share a few copies of one book instead of each printing it.

**The problem:** a document with a million characters does not need a million font objects.

**Example:**

```java
record CharStyle(String font, int size) { }                  // shared, immutable

class Styles {
    private static final Map<CharStyle, CharStyle> CACHE = new ConcurrentHashMap<>();
    static CharStyle of(String font, int size) {
        return CACHE.computeIfAbsent(new CharStyle(font, size), k -> k);
    }
}

record Glyph(char c, int x, int y, CharStyle style) { }      // own position, shared style
```

The shared part (font, size) is called **intrinsic** state; what differs per use (position) is **extrinsic** state.

**You already use it:** `Integer.valueOf` caches -128 to 127, which is why `==` on `Integer` works for 127 and fails for
128. The String pool is the same idea.

**Trap:** it is a memory optimisation: measure first. Shared objects must be immutable, and an unbounded cache is itself a
memory leak.

## 4. Behavioral patterns

They control **how objects share work and talk to each other**. Learn Strategy, Template Method and Observer first; they
are everywhere.

### Q23. 🟢 What does Strategy give you over a large `if`/`switch`? {#strategy-buy-large-switch-behavior}

**In one sentence:** put each variant of an algorithm in its own class, and **plug in** the one you want.

**Everyday analogy:** going to the airport: bus, taxi or bike. Same goal, interchangeable ways.

**The problem:** every new variant means editing a growing `if`/`else`, and risking the branches that already work.

**Example:**

```java
interface DiscountStrategy { BigDecimal apply(BigDecimal price); }
class NoDiscount implements DiscountStrategy { public BigDecimal apply(BigDecimal p) { return p; } }
class VipDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal p) { return p.multiply(new BigDecimal("0.90")); }
}

class Checkout {
    private final DiscountStrategy discount;                 // no if/switch here
    Checkout(DiscountStrategy discount) { this.discount = discount; }
    BigDecimal total(BigDecimal price) { return discount.apply(price); }
}
```

```mermaid
classDiagram
  class DiscountStrategy {
    <<interface>>
    apply(price)
  }
  Checkout --> DiscountStrategy
  DiscountStrategy <|.. NoDiscount
  DiscountStrategy <|.. VipDiscount
```

When a variant is one line, a lambda is enough:

```java
Map<String, UnaryOperator<BigDecimal>> discounts = Map.of(
        "VIP",   a -> a.multiply(new BigDecimal("0.90")),
        "STAFF", a -> a.multiply(new BigDecimal("0.80")));
BigDecimal price = discounts.getOrDefault(type, UnaryOperator.identity()).apply(amount);
```

**You already use it:** `Comparator` (sorting), `RejectedExecutionHandler` (thread pool), Spring beans injected as
`Map<String, Strategy>` ([Spring Q110](spring-architecture.md#strategy-pattern-spring-beans-simple)).

**Trap:** say the **payoff** (add a variant without editing, test each alone), not only the name. And see the next
question.

### Q24. 🟡 When is Strategy more complex than a plain `if`/`switch`? {#introducing-strategy-add-more-complexity}

**In one sentence:** when there are two or three stable, tiny variants.

**Everyday analogy:** hiring three specialists to flip three light switches.

**The problem:** the logic is spread across files, and the reader must jump around to learn what each option does.

**Example:**

```java
double shipping(String method) {          // perfectly fine as it is
    return switch (method) {
        case "STANDARD"  -> 5.0;
        case "EXPRESS"   -> 15.0;
        case "OVERNIGHT" -> 30.0;
        default -> throw new IllegalArgumentException(method);
    };
}
```

Use Strategy when variants **keep arriving** (plugins, per-customer rules) or each has real logic and tests of its own.
For a closed set of types, a `sealed` interface with an exhaustive `switch` makes the compiler warn you about missing
cases.

**Trap:** "no conditionals" is not a goal.

### Q25. 🟢 What does Template Method fix? {#template-method-fix-differ-just}

**In one sentence:** the parent class fixes the **order of the steps**; subclasses fill in some steps.

**Everyday analogy:** a tea or coffee recipe: boil water, add *something*, pour. Only the middle changes.

**The problem:** several classes copy the same sequence, and someone eventually forgets the validation step.

**Example:**

```java
abstract class DataImporter {
    final void run(File f) {              // the fixed skeleton: final, so nobody reorders it
        Data raw = read(f);
        Data valid = validate(raw);
        persist(valid);
    }
    abstract Data read(File f);           // must be provided
    Data validate(Data d) { return d; }   // "hook": may be overridden
    abstract void persist(Data d);
}
class CsvImporter extends DataImporter {
    Data read(File f) { /* parse CSV */ return null; }
    void persist(Data d) { }
}
```

```mermaid
flowchart LR
  R["run()"] --> A["read (subclass)"] --> B["validate (hook)"] --> C["persist (subclass)"]
```

**You already use it:** `AbstractList`, `HttpServlet.service()` calling your `doGet`/`doPost`. `JdbcTemplate` has the same
idea, with a lambda instead of a subclass.

**Trap:** forgetting `final` lets a subclass replace the whole sequence. It relies on inheritance, so if steps vary
independently, pass Strategies instead.

### Q26. 🟢 How does Observer decouple publishers from subscribers? {#observer-decouple-publishers-subscribers-classic}

**In one sentence:** an object keeps a **list of listeners** and notifies all of them when something happens.

**Everyday analogy:** a newsletter: you subscribe, you receive each issue, you can unsubscribe.

**The problem:** `OrderService` should not need to know about e-mail, analytics and stock, and be edited for each new one.

**Example:**

```java
interface OrderListener { void onOrderPlaced(Order o); }

class OrderService {
    private final List<OrderListener> listeners = new CopyOnWriteArrayList<>();
    void subscribe(OrderListener l)   { listeners.add(l); }
    void unsubscribe(OrderListener l) { listeners.remove(l); }   // easy to forget
    void place(Order o)               { listeners.forEach(l -> l.onOrderPlaced(o)); }
}

orders.subscribe(o -> emailService.confirm(o));
```

```mermaid
sequenceDiagram
  OrderService->>EmailListener: onOrderPlaced
  OrderService->>StockListener: onOrderPlaced
```

**You already use it:** UI event listeners, Spring's `@EventListener`.

**Trap:** by default the calls are **synchronous**: a slow or failing listener slows or breaks `place`. And forgetting to
unsubscribe leaks memory (next question).

### Q27. 🟡 What happens when Observer subscribers are never unregistered? {#happens-observer-subscribers-never-unregistered}

**In one sentence:** the publisher keeps a reference to them, so the garbage collector **cannot free them**.

**Everyday analogy:** newspapers piling up for a tenant who moved out without cancelling.

**The problem:** memory grows slowly until an `OutOfMemoryError`, days later, with no error before it.

**Example:**

```java
class ScreenController implements OrderListener {
    private final OrderService orders;
    ScreenController(OrderService orders) { this.orders = orders; orders.subscribe(this); }
    public void onOrderPlaced(Order o) { }
    void close() { orders.unsubscribe(this); }   // without this, every closed screen stays in memory
}
```

**Trap:** no stack trace points at the cause: you need a **heap dump** (a snapshot of memory) to see the listener list
holding thousands of objects (see S2).

### Q28. 🟢 What is Iterator? {#iterator-pattern}

**In one sentence:** go through a collection **one element at a time** without knowing how it is stored.

**Everyday analogy:** the "next" button on a TV remote: you do not care how channels are stored.

**The problem:** callers would have to know whether it is an array, a tree or paginated API results.

**Example:**

```java
class PagedOrders implements Iterable<Order> {          // hides the pagination
    private final OrderApi api;
    PagedOrders(OrderApi api) { this.api = api; }

    public Iterator<Order> iterator() {
        return new Iterator<>() {
            private int page = 0;
            private Iterator<Order> current = api.page(0).iterator();
            public boolean hasNext() {
                if (!current.hasNext()) current = api.page(++page).iterator();
                return current.hasNext();
            }
            public Order next() {
                if (!hasNext()) throw new NoSuchElementException();
                return current.next();
            }
        };
    }
}
for (Order o : new PagedOrders(api)) { /* ... */ }
```

**You already use it:** every `for (x : list)` loop.

**Trap:** removing from an `ArrayList` inside a for-each throws `ConcurrentModificationException`; use
`list.removeIf(...)`.

### Q29. 🟢 What does Command give you beyond calling the method directly? {#command-buy-beyond-just-call}

**In one sentence:** turn an action into an **object**, so you can keep it, queue it, log it or undo it.

**Everyday analogy:** a restaurant order slip: the waiter writes it, the cook executes it later.

**The problem:** a method call happens now and is gone; you cannot replay or reverse it.

**Example:**

```java
interface Command { void execute(); void undo(); }

class AddText implements Command {
    private final StringBuilder doc; private final String text;
    AddText(StringBuilder doc, String text) { this.doc = doc; this.text = text; }
    public void execute() { doc.append(text); }
    public void undo()    { doc.setLength(doc.length() - text.length()); }
}

class History {
    private final Deque<Command> done = new ArrayDeque<>();
    void run(Command c) { c.execute(); done.push(c); }
    void undoLast()     { if (!done.isEmpty()) done.pop().undo(); }
}
```

```mermaid
flowchart LR
  Button --> Command["Command object"] --> Receiver[Document]
  Command --> History
```

**You already use it:** `Runnable` and `Callable` submitted to an executor.

**Trap:** for a one-off action that is never queued, logged or undone, it is ceremony.

### Q30. 🟢 How does State differ from Strategy? {#state-differ-strategy-given-class}

**In one sentence:** with State, an object **changes its behavior as its situation changes**.

**Everyday analogy:** a vending machine: the same button does different things before and after you insert money.

**The problem:** `switch (status)` repeated in every method, and an illegal move (ship before paying) slips through.

**Example:**

```java
interface OrderState {
    default OrderState pay(Order o)  { throw new IllegalStateException("cannot pay now"); }
    default OrderState ship(Order o) { throw new IllegalStateException("cannot ship now"); }
}
class New implements OrderState {
    @Override public OrderState pay(Order o) { o.charge(); return new Paid(); }
}
class Paid implements OrderState {
    @Override public OrderState ship(Order o) { o.dispatch(); return new Shipped(); }
}
class Shipped implements OrderState { }
// in Order:  void pay() { state = state.pay(this); }
```

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Paid : pay
  Paid --> Shipped : ship
```

**State vs Strategy:** same shape. **Strategy** is chosen from **outside** and usually stays. **State** changes **by
itself**, and each state knows what comes next.

**Trap:** for two or three simple states, an `enum` with a `switch` is clearer. A state object holding data for one order
must not be shared.

### Q31. 🟢 What is Chain of Responsibility, and where do you already use it? {#chain-responsibility-right-fit-already}

**In one sentence:** pass a request along a **line of handlers**; each one handles it, or passes it on.

**Everyday analogy:** customer support: first line, then second line, then the specialist.

**The problem:** one giant method doing authentication, rate limiting and logging, impossible to reorder or reuse.

**Example:**

```java
interface Handler { void handle(Request r, Runnable next); }

Handler auth  = (r, next) -> { if (!r.hasToken()) throw new UnauthorizedException(); next.run(); };
Handler rate  = (r, next) -> { if (limiter.tooMany(r.ip())) throw new TooManyRequests(); next.run(); };
Handler audit = (r, next) -> { log.info("{}", r.path()); next.run(); };
```

```mermaid
flowchart LR
  Request --> auth --> rate --> audit --> Controller
```

**You already use it:** servlet filters, the Spring Security filter chain, Express middleware.

**Trap:** order matters and nothing checks it; forgetting `next.run()` silently swallows the request. Unlike a Decorator,
a handler **may stop** the chain.

### Q32. 🟡 What is Mediator? {#mediator-pattern}

**In one sentence:** objects talk to **one coordinator** instead of to each other.

**Everyday analogy:** air traffic control: planes do not negotiate among themselves.

**The problem:** if every component knows every other, 10 components can mean 45 links.

**Example:**

```java
class ChatRoom {                                  // the mediator
    private final List<User> users = new ArrayList<>();
    void join(User u) { users.add(u); }
    void send(User from, String msg) {
        users.stream().filter(u -> u != from).forEach(u -> u.receive(msg));
    }
}
class User {
    private final ChatRoom room;
    User(ChatRoom room) { this.room = room; room.join(this); }
    void say(String msg) { room.send(this, msg); }   // knows only the room
    void receive(String msg) { }
}
```

```mermaid
flowchart TD
  A[User A] <--> R[ChatRoom]
  B[User B] <--> R
  C[User C] <--> R
```

**You already use it:** Spring's `DispatcherServlet` coordinating controllers and views; a form component coordinating
its fields.

**Trap:** the mediator can turn into a "god class" that knows everything. Versus Observer: Observer just broadcasts; a
Mediator contains the **coordination rules**.

### Q33. 🟡 What is Memento? {#memento-pattern}

**In one sentence:** save a **snapshot** of an object's state so you can restore it, without exposing its insides.

**Everyday analogy:** a video game save point.

**The problem:** undo needs the old state, but making every field public breaks encapsulation.

**Example:**

```java
class Editor {
    private String text = "";
    private int cursor = 0;

    record Snapshot(String text, int cursor) { }          // the memento, immutable

    void type(String s) { text += s; cursor = text.length(); }
    Snapshot save()            { return new Snapshot(text, cursor); }
    void restore(Snapshot s)   { text = s.text(); cursor = s.cursor(); }
}

var history = new ArrayDeque<Editor.Snapshot>();
history.push(editor.save());
editor.type("oops");
editor.restore(history.pop());
```

**You already use it:** database savepoints are the same idea.

**Trap:** many large snapshots eat memory: cap the history. Versus Command undo: Command **reverses the action**, Memento
**restores the state** (simpler when an action is hard to reverse).

### Q34. 🔴 What is Visitor, and when is it better than methods on the tree nodes? {#composite-plus-visitor-tree-shaped}

**In one sentence:** keep an **operation** outside the classes it works on, so you can add operations without editing
them.

**Everyday analogy:** a tax inspector visits each shop; the shops do not learn tax law.

**The problem:** a tree built with [Q20](#composite-pattern) needs tax, printing, export... and each one adds a method to
every node class.

**Example:**

```java
interface Node { void accept(Visitor v); }
interface Visitor { void visit(LineItem i); void visit(Group g); }

record LineItem(double price) implements Node { public void accept(Visitor v) { v.visit(this); } }
record Group(List<Node> children) implements Node { public void accept(Visitor v) { v.visit(this); } }

class TaxVisitor implements Visitor {                   // a new operation; nodes untouched
    double total;
    public void visit(LineItem i) { total += i.price() * 0.2; }
    public void visit(Group g)    { g.children().forEach(n -> n.accept(this)); }
}
```

```mermaid
classDiagram
  class Node {
    <<interface>>
    accept(Visitor)
  }
  class Visitor {
    <<interface>>
    visit(LineItem)
    visit(Group)
  }
  Node <|.. LineItem
  Node <|.. Group
  Group o-- Node
  Visitor <|.. TaxVisitor
  Visitor <|.. PrintVisitor
```

**The trade-off:**

| Changes often | Better choice |
|---|---|
| new **operations**, node types stable | Visitor |
| new **node types**, operations stable | methods on the nodes (every visitor would need editing) |

**You already use it:** `Files.walkFileTree` with a `FileVisitor`. In Java 21, a `sealed` interface with a pattern-matching
`switch` often replaces Visitor with less code.

**Trap:** the `accept` / `visit` round trip is hard to read; do not use it for one operation.

### Q35. 🔴 What is Interpreter? {#interpreter-pattern}

**In one sentence:** represent the rules of a **tiny language** as objects that can evaluate themselves.

**Everyday analogy:** reading sheet music: each symbol has a meaning, combined into a tune.

**The problem:** business users want to combine rules like "VIP and amount over 100" without new code each time.

**Example:**

```java
interface Expr { boolean eval(Order o); }

record IsVip() implements Expr            { public boolean eval(Order o) { return o.isVip(); } }
record Over(double min) implements Expr   { public boolean eval(Order o) { return o.total() > min; } }
record And(Expr a, Expr b) implements Expr { public boolean eval(Order o) { return a.eval(o) && b.eval(o); } }

Expr freeShipping = new And(new IsVip(), new Over(100));
freeShipping.eval(order);
```

```mermaid
flowchart TD
  And --> IsVip
  And --> Over["Over 100"]
```

**You already use it:** `java.util.regex.Pattern`, Spring Expression Language.

**Trap:** rarely the right answer: for a real grammar use a parser library or an existing expression language. Never
evaluate untrusted input with a powerful one.

## 5. Application patterns

Not GoF, but you meet them in every business application. Learn MVC, DTO and Repository first.

### Q36. 🟢 What is MVC? {#mvc-pattern}

**In one sentence:** split a user-facing feature into **Model** (data and rules), **View** (what is shown) and
**Controller** (receives input and coordinates).

**Everyday analogy:** a restaurant: the waiter (Controller) takes the order, the kitchen (Model) cooks, the plate (View)
is what you see.

**The problem:** SQL, business rules and HTML in one file: any change risks everything.

**Example:**

```java
@Controller
class OrderController {                                   // Controller
    private final OrderService orders;
    OrderController(OrderService orders) { this.orders = orders; }

    @GetMapping("/orders/{id}")
    String show(@PathVariable long id, Model model) {
        model.addAttribute("order", orders.find(id));     // Model data
        return "order";                                   // View: the order.html template
    }
}
```

```mermaid
flowchart LR
  User --> Controller --> Model
  Controller --> View --> User
```

**You already use it:** Spring MVC. In a REST API the "view" is the JSON.

**Trap:** **fat controllers**. A controller translates HTTP; business rules belong in the model or service layer.

### Q37. 🟢 What is a DTO? {#dto-pattern}

**In one sentence:** a **Data Transfer Object** is a plain object that carries exactly the data crossing a boundary, for
example your API's JSON.

**Everyday analogy:** a business card: it shares what others need, not your whole personal file.

**The problem:** returning the database entity exposes `passwordHash`, and renaming a column breaks every client.

**Example:**

```java
@Entity class User { Long id; String email; String passwordHash; }   // database shape

record UserDto(Long id, String email) {                             // API shape
    static UserDto from(User u) { return new UserDto(u.id, u.email); }
}

@GetMapping("/users/{id}")
UserDto get(@PathVariable Long id) { return UserDto.from(service.find(id)); }
```

**You already use it:** request and response records in any REST controller.

**Trap:** DTOs for calls inside the same layer are busywork. For input, a DTO also stops a client from setting fields
like `isAdmin` (**mass assignment**).

### Q38. 🟢 What is the difference between DAO and Repository? {#dao-repository-pattern}

**In one sentence:** both hide the database; a **DAO** (Data Access Object) speaks in **tables and queries**, a
**Repository** speaks like a **collection of business objects**.

**Everyday analogy:** DAO: the shelf codes of a warehouse. Repository: asking a librarian for "the books on my account".

**The problem:** SQL spread through business code cannot be tested or changed easily.

**Example:**

```java
class OrderDao {                                        // close to the database
    void insertOrderRow(OrderRow row) { /* SQL */ }
    void insertLineRow(LineRow row)   { /* SQL */ }
}

interface OrderRepository {                             // close to the business
    Optional<Order> findById(OrderId id);
    void save(Order order);                             // saves the order and its lines together
}
```

```mermaid
flowchart LR
  Service --> Repository --> ORM["DAO / JPA / SQL"] --> DB[(Database)]
```

**You already use it:** Spring Data's `JpaRepository`.

**Trap:** a generic repository exposing every query method leaks the database back into the business code. A Repository
over an ORM that adds nothing can be skipped or kept minimal.

### Q39. 🟢 What is the Null Object pattern? {#null-object-pattern}

**In one sentence:** instead of `null`, pass an object that **safely does nothing**.

**Everyday analogy:** a "do not disturb" answering machine instead of no phone at all.

**The problem:** `if (notifier != null)` everywhere, and one forgotten check gives a `NullPointerException`.

**Example:**

```java
interface Notifier { void send(String msg); }
class EmailNotifier implements Notifier { public void send(String m) { /* ... */ } }
class NoNotifier implements Notifier    { public void send(String m) { /* nothing */ } }

class Checkout {
    private final Notifier notifier;                  // never null
    Checkout(Notifier notifier) { this.notifier = notifier; }
    void done() { notifier.send("Thanks"); }          // no check needed
}
```

**You already use it:** `Collections.emptyList()`, a no-op logger.

**Trap:** it can **hide errors**. If a missing object is a bug, fail loudly. For "maybe no result", return `Optional`.

### Q40. 🟡 What is the Specification pattern? {#specification-pattern}

**In one sentence:** each business rule is an object answering **yes or no**, and rules can be combined with and, or, not.

**Everyday analogy:** search filters in an online shop that you tick and combine.

**The problem:** `findActiveVipWithBigOrders`, `findActiveVip`, `findVipWithBigOrders`... one method per combination.

**Example:**

```java
record Customer(boolean active, boolean vip, int orders) { }

Predicate<Customer> active = Customer::active;
Predicate<Customer> vip    = Customer::vip;
Predicate<Customer> loyal  = c -> c.orders() > 10;

Predicate<Customer> eligible = active.and(vip.or(loyal));
customers.stream().filter(eligible).toList();
```

```mermaid
flowchart TD
  AND --> active
  AND --> OR
  OR --> vip
  OR --> loyal
```

**You already use it:** `Predicate`, and Spring Data's `Specification<T>` to build database queries the same way.

**Trap:** an in-memory `Predicate` loads all rows before filtering; for large data use a specification that becomes SQL.

### Q41. 🟡 What is Object Pool? {#object-pool-pattern}

**In one sentence:** keep a set of expensive objects ready, **borrow** one, then **give it back**.

**Everyday analogy:** rental bikes at a station.

**The problem:** opening a database connection takes network round trips; doing it for every request is slow and can
exhaust the database.

**Example:**

```java
class Pool<T> {
    private final BlockingQueue<T> free;
    Pool(Collection<T> items) { free = new ArrayBlockingQueue<>(items.size(), false, items); }
    T borrow() throws InterruptedException { return free.take(); }   // waits if none is free
    void giveBack(T item) { free.add(item); }
}

T c = pool.borrow();
try { use(c); }
finally { pool.giveBack(c); }          // always
```

```mermaid
flowchart LR
  Request -->|borrow| Pool -->|give back| Pool
```

**You already use it:** HikariCP (JDBC connections), thread pools.

**Trap:** not returning an object (a **leak**) empties the pool and everything waits. Use `try`/`finally`, set a timeout,
and reset state before reuse. Do not pool cheap objects: the JVM allocates them faster.

## 6. Concurrency patterns

Ways to do several things at once safely. Learn Thread Pool first: the other two build on it.

### Q42. 🟢 What is a Thread Pool? {#thread-pool-pattern}

**In one sentence:** a fixed team of threads that takes tasks from a queue, instead of creating a thread per task.

**Everyday analogy:** three supermarket checkouts and one line of customers.

**The problem:** platform threads are expensive; 10,000 requests creating 10,000 threads can crash the service.

**Example:**

```java
ExecutorService pool = new ThreadPoolExecutor(
        4, 4, 0, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),                        // bounded queue
        new ThreadPoolExecutor.CallerRunsPolicy());           // when full, the caller does the work

pool.submit(() -> sendInvoice(order));
pool.shutdown();
```

```mermaid
flowchart LR
  Tasks --> Q[(Queue)] --> T1[Thread 1]
  Q --> T2[Thread 2]
  Q --> T3[Thread 3]
```

**You already use it:** Tomcat request threads, `@Async`, `ForkJoinPool.commonPool()`.

**Trap:** `Executors.newFixedThreadPool` has an **unbounded** queue: under load, memory grows until it dies. Java 21
**virtual threads** are cheap and should not be pooled.

### Q43. 🟡 What is Producer-Consumer? {#producer-consumer-pattern}

**In one sentence:** some parts **produce** work, others **consume** it, with a queue between them.

**Everyday analogy:** a kitchen's order rail: waiters hang tickets, cooks take them at their own pace.

**The problem:** a fast producer overwhelms a slow consumer, or both are blocked waiting for each other.

**Example:**

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

Runnable producer = () -> {
    try { queue.put(nextOrder()); }          // waits when full: this is "backpressure"
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
Runnable consumer = () -> {
    try { while (true) process(queue.take()); }   // waits when empty
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
```

```mermaid
flowchart LR
  Producer -->|put| Q[(Bounded queue)] -->|take| Consumer
```

**You already use it:** inside every thread pool; across services with Kafka or RabbitMQ.

**Trap:** an in-memory queue is lost on restart. If messages must survive, use a broker.

### Q44. 🟡 What are Future and Promise? {#future-promise-pattern}

**In one sentence:** an object standing for a result that **is not ready yet**.

**Everyday analogy:** the buzzer a food stall hands you: you wait elsewhere, and it rings when the meal is ready.

**The problem:** calling two slow services one after the other adds their durations.

**Example:**

```java
var price = CompletableFuture.supplyAsync(() -> priceService.get(id), pool);
var stock = CompletableFuture.supplyAsync(() -> stockService.get(id), pool);

var page = price.thenCombine(stock, ProductPage::new)    // both run at the same time
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(e -> ProductPage.unavailable())
        .join();
```

```mermaid
flowchart LR
  Start --> price --> Combine
  Start --> stock --> Combine --> ProductPage
```

A **Future** is the read side ("give me the result"); a **Promise** is the write side that completes it. Java's
`CompletableFuture` is both.

**You already use it:** JavaScript `Promise` and `async`/`await`.

**Trap:** calling `get()`/`join()` immediately makes it sequential again. Without an executor, `supplyAsync` uses the
shared common pool, which blocking calls can starve.

## 7. Distributed patterns

For systems made of several services, where the network fails. Short versions here, with links to the full treatment.
Learn Circuit Breaker first.

### Q45. 🟡 What is a Circuit Breaker? {#circuit-breaker}

**In one sentence:** after too many failures, **stop calling** the broken service for a while and fail fast.

**Everyday analogy:** an electrical fuse box: it cuts the current before the house burns.

**The problem:** every request waits for the timeout of a dead service, threads pile up, and your service dies too.

**Example:**

```java
@CircuitBreaker(name = "payments", fallbackMethod = "later")      // Resilience4j
PaymentResult charge(Payment p) { return paymentClient.charge(p); }

PaymentResult later(Payment p, Throwable cause) { return PaymentResult.pending(); }
```

```mermaid
stateDiagram-v2
  Closed --> Open : too many failures
  Open --> HalfOpen : after a pause
  HalfOpen --> Closed : test calls succeed
  HalfOpen --> Open : test calls fail
```

**Closed** = calls pass; **Open** = calls rejected immediately; **HalfOpen** = a few test calls.

**Trap:** it does not replace timeouts, and the fallback must be honest (never report a payment as done). Full treatment:
[Spring Q98](spring-architecture.md#circuit-breaker-pattern-service-need).

### Q46. 🔴 What is a Saga? {#saga-pattern}

**In one sentence:** a transaction across several services done as **steps**, each with an **undo step**.

**Everyday analogy:** booking a trip: if the hotel fails, you cancel the flight you already booked.

**The problem:** each service has its own database, so there is no single `ROLLBACK`.

**Example:**

```java
void placeOrder(Order o) {
    payments.charge(o);
    try {
        inventory.reserve(o);
    } catch (OutOfStockException e) {
        payments.refund(o);              // compensating action
        orders.cancel(o);
    }
}
```

This shows the idea; a real saga stores its progress so it can resume after a crash.

```mermaid
flowchart LR
  Charge --> Reserve --> Ship
  Reserve -. failure .-> Refund
```

**Orchestration:** one coordinator calls the steps. **Choreography:** each service reacts to the previous one's event.

**Trap:** others can see the intermediate state, and steps may run twice, so make them **idempotent** (running twice has
the same effect as once). Full treatment: [System Design Q67](system-design.md#two-phase-commit-sagas-keep).

### Q47. 🔴 What is the Transactional Outbox? {#transactional-outbox}

**In one sentence:** write the message into a **table in the same transaction** as your data, and send it afterwards.

**Everyday analogy:** putting a letter in your out-tray while filing the contract; the courier collects it later.

**The problem:** saving to the database and publishing to Kafka are two systems: a crash in between loses one of them.

**Example:**

```java
@Transactional
void place(Order o) {
    orderRepository.save(o);
    outboxRepository.save(new OutboxMessage("order-placed", toJson(o)));   // same commit
}
// a separate relay reads the outbox table and publishes to Kafka
```

```mermaid
flowchart LR
  Service -->|one transaction| DB[(orders + outbox)]
  DB --> Relay --> Kafka
```

**Trap:** the relay can send a message twice, so consumers must be idempotent. Full treatment:
[Spring Q104](spring-architecture.md#kafkalistener-spring-kafka-outbox).

### Q48. 🔴 What is CQRS? {#cqrs-pattern}

**In one sentence:** **Command Query Responsibility Segregation**: one model to **write**, another to **read**.

**Everyday analogy:** a shop's accounting books versus its window display: organised for different uses.

**The problem:** one model tuned for safe writes is slow and awkward for complex screens.

**Example:**

```java
class OrderCommands {                                   // writes: rules and consistency
    void place(PlaceOrder cmd) { /* validate, save, publish event */ }
}
class OrderQueries {                                    // reads: ready-made view, no rules
    List<OrderSummary> forCustomer(String id) { return summaryTable.findByCustomer(id); }
}
```

```mermaid
flowchart LR
  Command --> W[(Write DB)] -->|events| R[(Read DB)] --> Query
```

**Trap:** separate databases mean the read side is **slightly late** (eventual consistency). Do not use it for simple
CRUD. See [System Design P6](system-design.md#topic-architecture).

## 8. Design judgment

Knowing when **not** to use a pattern is what interviewers test in senior candidates. Read these after the patterns.

### Q49. 🟡 What is the "anemic domain model" trap? {#anemic-domain-model-trap-uncritical}

**In one sentence:** business objects that only hold data, while all the rules live elsewhere. (**Domain model** = the
classes representing your business; **anemic** = lifeless.)

**Everyday analogy:** a safe with no lock, relying on everyone to follow the rules.

**The problem:** any code can put the object into an impossible state.

**Example:**

```java
// Anemic: nothing stops a wrong state
class Order { List<Item> items; String status; }
class OrderService { void markShipped(Order o) { o.status = "SHIPPED"; } }   // even with no items

// Rich: the object protects itself
class Order {
    private final List<Item> items = new ArrayList<>();
    private Status status = Status.NEW;
    void markShipped() {
        if (items.isEmpty()) throw new IllegalStateException("cannot ship an empty order");
        status = Status.SHIPPED;
    }
}
```

**Trap:** moving logic into Strategy or service classes can be good decoupling, or can empty the object. Ask: "**who can
put this object into an invalid state?**"

### Q50. 🔴 When is a pattern over-engineering, and how do you decide in a code review? {#design-pattern-engineering-right-call}

**In one sentence:** when it prepares for a change that nobody can show is coming.

**Everyday analogy:** building a six-lane highway to a house with one car.

**The problem:** every reader must understand the extra layer, then discover it does nothing.

**Example:**

```java
// Over-engineered
interface PaymentProvider { Receipt charge(Money m); }   // one implementation
class PaymentProviderFactory { }                         // creating that one implementation

// Right-sized: a plain class until a second case is real
class StripeClient { Receipt charge(Money m) { return null; } }
```

**In review, ask:** what is the second real case? Is it planned or imagined? The opposite mistake also exists: three
near-identical `if` branches that already repeat deserve the refactor now.

**Trap:** "it is more flexible" is not an argument without a named need (see S4). An interface at a real boundary (an
external API you fake in tests) is justified with one implementation.

### Q51. 🔴 How do GoF patterns relate to DDD's Repository, Factory and Aggregate? {#gof-creational-structural-patterns-relate}

**In one sentence:** **DDD** (Domain-Driven Design: modelling code around the business) reuses these ideas for specific
jobs.

| DDD term | Plain meaning | Closest GoF idea |
|---|---|---|
| **Aggregate** | a group of objects changed together through one "root", which enforces the rules | none: it is a consistency boundary |
| **Factory** | builds an Aggregate that is valid from the start | Factory / Builder |
| **Repository** | loads and saves whole Aggregates, like a collection | a Facade over persistence |

**Example:**

```java
class Order {                                   // Aggregate root: the only way to change its lines
    private final List<OrderLine> lines = new ArrayList<>();
    void addLine(Product p, int qty) {
        if (qty <= 0) throw new IllegalArgumentException("qty");
        lines.add(new OrderLine(p, qty));
    }
}
class OrderFactory { Order fromCart(Customer c, Cart cart) { return new Order(); } }
interface OrderRepository { Optional<Order> findById(OrderId id); void save(Order o); }
```

```mermaid
flowchart LR
  Factory -->|creates| A["Order (root) + OrderLines"]
  Repository -->|loads and saves| A
```

**Trap:** one repository per **Aggregate**, not per table: a separate `OrderLineRepository` lets code bypass the rules.

### Q52. 🔴 Design a plugin architecture with Strategy, Factory and a registry. {#design-plugin-architecture-using-strategy}

**In one sentence:** a common contract, a lookup table of implementations, and one place that picks the right one.

**Everyday analogy:** a power drill: one socket shape, many bits, pick the one you need.

Three pieces:

1. **Contract** (Strategy): the interface every plugin implements.
2. **Registry:** where plugins are listed by key, without editing the host code (Spring `Map<String, Plugin>`, Java
   `ServiceLoader`).
3. **Lookup** (Factory): returns the plugin for a key.

**Example:**

```java
interface PaymentPlugin { PaymentResult process(Payment p); }

@Component("card")   class CardPlugin implements PaymentPlugin { /* ... */ }
@Component("paypal") class PaypalPlugin implements PaymentPlugin { /* ... */ }

@Component
class PaymentPluginRegistry {
    private final Map<String, PaymentPlugin> plugins;                 // Spring fills it: bean name -> bean
    PaymentPluginRegistry(Map<String, PaymentPlugin> plugins) { this.plugins = plugins; }

    PaymentPlugin get(String key) {
        PaymentPlugin p = plugins.get(key);
        if (p == null) throw new IllegalArgumentException("no plugin for " + key);   // fail fast
        return p;
    }
}
```

```mermaid
flowchart LR
  Request -->|key| Registry
  Registry --> CardPlugin
  Registry --> PaypalPlugin
```

**Raise these yourself:** what happens for an unknown key (fail fast or default)? Do plugins depend on each other or on
order? A flat registry cannot express that.

## 🎯 Real-world scenarios

### S1. Integration tests pass in isolation but fail intermittently when the full suite runs {#integration-tests-pass-isolation-but}

- **Symptoms:** A test fails only when run with other tests, and only sometimes; alone it always passes.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Look for a hand-rolled Singleton ([Q8](#problem-singleton-solve-implement-thread),
  [Q9](#many-senior-engineers-treat-singleton)) used by several tests: a static field (cache, counter, "current tenant") set
  by one test and still there for the next one in the same JVM.
- **Example:**

  ```java
  public enum TenantContext { INSTANCE; private String tenantId; /* set by test A, read by test B */ }
  ```

- **See also:** [Spring S27](spring-architecture.md#test-passes-alone-but-fails), the general method for order-dependent tests (random order, bisection).
- **Resolution:** Reset the state between tests, or better, replace the Singleton with an injected instance so each test
  gets a fresh one.
- **Prevention:** Flag any Singleton holding **mutable** state in code review.

</details>

### S2. Heap usage climbs steadily over days of uptime with no obvious spike {#heap-usage-climbs-steadily-days}

- **Symptoms:** Memory grows with uptime (not with traffic) and ends in an `OutOfMemoryError`; the logs show nothing.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The heap dump shows one listener list ([Q27](#happens-observer-subscribers-never-unregistered)) holding
  thousands of objects that should be gone: nobody called `unsubscribe()`.
- **Example:**

  ```text
  Dominator tree: OrderService.listeners -> List<OrderListener> (48,203 entries, 1.2 GB retained)
  ```

- **See also:** [Java Core S5](java-core-jvm.md#heap-usage-climbs-steadily-never), same symptom with a different cause (an unbounded `static` map).
- **Resolution:** Call `unsubscribe()` when the subscriber's life ends, or use weak references when that moment cannot be
  known.
- **Prevention:** Review `subscribe`/`unsubscribe` as a pair, and monitor the listener count.

</details>

### S3. A one-line behavior change requires touching a five-layer decorator chain, and nobody is confident about the order {#one-line-behavior-change-requires}

- **Symptoms:** "Log this before caching, not after" becomes a change nobody wants to review.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The chain ([Q18](#stacking-decorators-become-worse-inheritance)) is assembled in several places; the order is
  a convention nobody wrote down.
- **Example:**

  ```java
  return new AuthDecorator(new RetryDecorator(new CachingDecorator(new LoggingDecorator(
      new MetricsDecorator(realService)))));
  // which of these must run first, and why? not documented anywhere
  ```

- **Resolution:** Build the chain in one factory method with a comment giving the order and why, or use an explicit ordered
  list.
- **Prevention:** Limit depth by convention and compose in one place only.

</details>

### S4. A "flexible" plugin abstraction has exactly one implementation a year after it shipped {#flexible-plugin-abstraction-has-exactly}

- **Symptoms:** An interface, a Factory and a Strategy were built for "future payment providers"; a year later there is
  still one.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The abstraction ([Q52](#design-plugin-architecture-using-strategy)) served an imagined case; every reader
  since has paid for the extra layer.
- **Resolution:** Collapse it back into the concrete class. Re-introduce it when a second real case exists and you know
  what it needs.
- **Example:**

  ```diff
  - interface PaymentProvider { Receipt charge(Money m); }
  - class PaymentProviderFactory { static PaymentProvider forName(String n) { return new StripeProvider(); } }
  + class StripeProvider { Receipt charge(Money m) { ... } }
  - PaymentProvider p = PaymentProviderFactory.forName("stripe");
  + StripeProvider p = new StripeProvider();
  ```

- **Prevention:** Require a named second use case before approving a single-implementation interface
  ([Q50](#design-pattern-engineering-right-call)).

</details>

### S5. A new payment method requires editing a 300-line `switch` in five places {#new-payment-method-requires-editing}

- **Symptoms:** Each release adds a payment type and breaks an unrelated one.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Behavior that varies by type is scattered across `switch`/`if` chains: an Open/Closed violation. Count
  the switches on the same type.
- **Resolution:** One `PaymentMethod` class per type ([Q23](#strategy-buy-large-switch-behavior)), selected by a map or Spring
  bean lookup; write tests of the current behavior first, then move each branch. With sealed types, keep `switch` only
  where it is exhaustive.
- **Prevention:** A second `switch` on the same type is the signal to extract a strategy.

</details>

## 🗣️ Commonly asked questions

Questions that come up often in interviews on this topic (a typical set, not tied to one specific interview). Each has a
short model answer: expand it with the sections above and say it aloud.

### R1. Strategy vs State: what is the difference? {#strategy-state}

**Answer:** Both swap behavior behind an interface. Strategy is chosen by the client and the algorithms are independent
(sort order, pricing); State changes by itself as the object moves through its lifecycle, and states know the transitions
(order: NEW → PAID → SHIPPED).

### R2. Factory Method vs Abstract Factory. {#factory-method-abstract-factory-2}

**Answer:** Factory Method is one creation method that a subclass decides (one product). Abstract Factory creates a family
of related products that must go together (widgets of one theme). Add neither until you have two real variants.

### R3. Observer vs publish/subscribe. {#observer-publish-subscribe}

**Answer:** Observer: the subject holds direct references to its observers and calls them in-process, synchronously.
Pub/sub: a broker or event bus sits in between, so publishers and subscribers do not know each other (Kafka, Spring
application events). Observer is simpler; pub/sub with a persistent broker scales and survives restarts.

## 🎤 Oral quiz

Ten questions across the groups. Answer each **aloud in 2–3 minutes** without looking, as context → options → decision →
trade-offs. Then open the linked question and score yourself: **0** blank · **1** definition only · **2** plus an example
· **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. [Q5](#composition-over-inheritance) — Why favor composition over inheritance?
2. [Q8](#problem-singleton-solve-implement-thread) — How do you write a thread-safe Singleton?
3. [Q11](#factory-method-abstract-factory) — Factory Method or Abstract Factory?
4. [Q19](#proxy-variants-differ-decorator) — Proxy or Decorator, and why does self-invocation skip `@Transactional`?
5. [Q24](#introducing-strategy-add-more-complexity) — When is a plain `switch` better than Strategy?
6. [Q30](#state-differ-strategy-given-class) — Model an order's lifecycle.
7. [Q47](#transactional-outbox) — How do you save data and publish an event reliably?
8. [Q52](#design-plugin-architecture-using-strategy) — Design a plugin architecture.
9. S1. Integration tests pass in isolation but fail in the full suite.
10. S4. A "flexible" abstraction has one implementation a year later.

## 📌 Cheat-sheet

### Basics

- **Coupling / cohesion:** depend loosely on others; keep related things together.
- **DRY / KISS / YAGNI:** one place per rule; simplest design; no imagined needs.
- **Interface, composition, injection:** depend on interfaces, prefer "has a", receive dependencies from outside.
- **SOLID:** one reason to change · extend without editing · subclasses keep promises · small interfaces · depend on
  abstractions.

### Creational (how objects get created)

- **Singleton:** one instance; `enum` or holder class. *Often an anti-pattern: inject a bean instead.*
- **Static / simple factory:** a named method that returns an object.
- **Factory Method:** one product, chosen by a subclass. **Abstract Factory:** a matching family.
- **Builder:** named steps then `build()`. *Never share a builder between threads.*
- **Prototype:** copy a configured object. *Beware shallow copies.*

### Structural (how objects are assembled)

- **Adapter:** translate an interface. **Facade:** simplify a subsystem.
- **Decorator:** add behavior by wrapping; order matters. **Proxy:** same shape, controls access.
- **Composite:** one item and a group look the same. **Bridge:** two dimensions that vary separately.
- **Flyweight:** share identical immutable objects.

### Behavioral (how objects collaborate)

- **Strategy:** swap an algorithm. **State:** behavior follows the lifecycle. **Template Method:** fixed step order.
- **Observer:** notify subscribers; unsubscribe. **Mediator:** one coordinator.
- **Command:** action as an object (queue, log, undo). **Memento:** snapshot to restore.
- **Chain of Responsibility:** handlers in line, may stop. **Iterator:** next element.
- **Visitor:** add operations without editing nodes. **Interpreter:** tiny rule language.

### Application, concurrency, distributed

- **MVC:** model, view, controller. **DTO:** data crossing a boundary. **DAO / Repository:** tables vs business objects.
- **Null Object:** do-nothing instead of `null`. **Specification:** combinable rules. **Object Pool:** borrow, give back.
- **Thread Pool:** bounded threads and queue. **Producer-Consumer:** queue between speeds. **Future:** result later.
- **Circuit Breaker:** fail fast. **Saga:** steps with undo. **Outbox:** message in the same commit. **CQRS:** separate
  read and write models.

### Judgment

- Ask for a **concrete second use case** before adding an abstraction.
- **Anemic model:** ask who can put the object into an invalid state.
