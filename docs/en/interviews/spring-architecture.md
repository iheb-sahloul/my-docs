# Spring & Architecture

A learning path for Spring and Spring Boot, from "what is a bean?" to production architecture. Read the parts in order: each one builds on the previous. Every question has a plain-words answer, a small real example (orders, payments, bank accounts) and, when relevant, the trap interviewers look for. 🟢 = basics, 🟡 = senior trap, 🔴 = expert / open design.

**Learning path**

1. **Part 1. Spring & Spring Boot basics**: container, beans, DI, Boot, auto-configuration, configuration
2. **Part 2. Web: Spring MVC & REST**: MVC, validation, errors, CORS, REST clients, OpenAPI, WebSocket
3. **Part 3. Data: JDBC, JPA, MyBatis, transactions, caching**: JDBC, Spring Data JPA, MyBatis, AOP and `@Transactional`, caching
4. **Part 4. Security**: Spring Security
5. **Part 5. Testing Spring applications**: test pyramid, Mockito, test slices, MockMvc, Testcontainers, contract tests
6. **Part 6. Async, scheduling & Spring Batch**: `@Async`, `@Scheduled`, Spring Batch
7. **Part 7. Microservices: resilience, Spring Cloud, messaging, AI**: Resilience4j, Spring Cloud, RabbitMQ, Kafka, Spring AI
8. **Part 8. Architecture & design**: hexagonal, patterns, events, Modulith, multi-tenancy
9. **Part 9. Operating Spring Boot in production**: Actuator, Micrometer, tracing, Docker, native image, virtual threads

## Part 1. Spring & Spring Boot basics

Start here: how the container creates your objects, how Boot configures an application, and where settings come from.

### The container, beans and dependency injection

#### Q1. 🟢 What is Dependency Injection in Spring, and what are its advantages? {#dependency-injection-spring-advantages}
DI means a class declares what it needs (via constructor, setter, or field) and the Spring
container supplies (injects) that dependency instead of the class creating it itself.
Advantages: loose coupling between classes, much easier unit testing (you can inject mocks
without touching production wiring), more flexible configuration (swap an implementation
without touching the consumer), and container-managed object lifecycles instead of hand-rolled
`new` calls scattered through the codebase.

**Example:**

```java
// Without DI: the class builds (and is welded to) its collaborator.
class InvoiceService {
    private final Mailer mailer = new SmtpMailer("smtp.corp");
}

// With DI: the container supplies it; a test passes a fake.
@Service
class InvoiceService {
    private final Mailer mailer;
    InvoiceService(Mailer mailer) { this.mailer = mailer; }
}
new InvoiceService(msg -> {});   // unit test: no container, no SMTP
```

#### Q2. 🟢 What are IoC and DI, why use them, and how does Spring perform DI using reflection? {#ioc-di-why-reflection}
**Answer:** **Inversion of Control**: the framework, not your code, creates objects and wires their dependencies. **Dependency Injection** is the technique: a class declares what it needs (constructor parameters) and the container supplies it. Benefits: loose coupling, easy testing (pass a mock), configuration in one place, lifecycle and cross-cutting features (proxies, scopes). Mechanically, at startup Spring scans classes, builds **bean definitions**, then for each bean uses **reflection** to pick the constructor (resolving parameter types against other beans), instantiate it, and set `@Autowired` fields/setters (`Field.set`, `Constructor.newInstance`). Many frameworks later wrap the bean in a CGLIB/JDK proxy for AOP. That reflection-based wiring happens once at startup, so it costs little at runtime (and is what Spring AOT replaces for native images).

#### Q3. 🟡 Why is constructor injection generally preferred over field injection? {#constructor-injection-generally-preferred-field}
**Answer:** Constructor injection makes dependencies explicit and immutable (`final` fields),
makes it impossible to construct the bean in an invalid, partially-wired state, and —
critically for testing — lets you instantiate the class directly with mocks in a plain unit
test, with no Spring container involved at all. Field injection (`@Autowired` on a field)
requires reflection to set, can't be `final`, hides the dependency list (you have to read the
whole class instead of the constructor signature to know what it needs), and forces tests to
either boot a Spring context or use reflection-based mocking frameworks just to substitute a
dependency.

**Example:**

```java
// Field injection — needs Spring (or reflection) to substitute a mock in a test.
@Service
class ReportService {
    @Autowired private ReportRepository repository;
}

// Constructor injection — a plain unit test, no container at all.
@Service
class ReportService {
    private final ReportRepository repository;
    ReportService(ReportRepository repository) { this.repository = repository; }
}
new ReportService(mockRepository); // just works, no Spring involved
```

**Why it's a trap:** field injection looks simpler and is what most IDEs auto-generate, but
it's the version that lets a bean end up half-wired and forces every future test of that class
to carry Spring-container weight it never needed to.

#### Q4. 🟢 `ApplicationContext` vs `BeanFactory`: what is the difference? {#applicationcontext-vs-beanfactory}
**Answer:** `BeanFactory` is the basic container: it creates and wires beans, **lazily** by default. `ApplicationContext` extends it and adds what applications actually need: **eager singleton instantiation** at startup (misconfiguration fails fast), event publishing (`ApplicationEvent`), internationalisation (`MessageSource`), resource loading, environment/profile support and automatic registration of `BeanPostProcessor`s (which is what makes `@Transactional`, `@Async` and AOP work). You almost never use `BeanFactory` directly; Spring Boot builds an `ApplicationContext`.

#### Q5. 🟢 `@Autowired` vs `@Inject`, and how does Spring decide between two beans of the same type (`@Primary`, `@Qualifier`)? {#autowired-vs-inject-two-beans-same-type}
**Answer:** `@Autowired` is Spring's annotation (has `required`, can be placed on constructors, fields, setters); `@Inject` is the standard JSR-330 equivalent (`jakarta.inject`, no `required`, use `Optional`/`@Nullable`): functionally the same in Spring, `@Inject` just keeps code container-neutral. With two candidates of the same type, injection resolves as: (1) a bean marked **`@Primary`** wins; (2) otherwise a **`@Qualifier("name")`** on the injection point picks by name/qualifier; (3) otherwise the parameter/field **name** is matched against bean names; (4) otherwise `NoUniqueBeanDefinitionException`. You can also inject `List<Type>`/`Map<String, Type>` to get all of them (strategy pattern).

#### Q6. 🟢 What's the difference between `@Component`, `@Service`, and `@Repository`? {#component-service-repository}
All three register a class as a Spring-managed bean via component scanning. `@Component` is
the generic form; `@Service` and `@Repository` are semantic specializations — `@Service` marks
a service-layer bean (mostly documentation/intent), and `@Repository` additionally enables
Spring's exception translation for the data-access layer, converting driver-specific exceptions
into Spring's unchecked `DataAccessException` hierarchy so callers don't need to catch
vendor-specific SQL exceptions.

**Example:**

```java
@Repository   // registers PersistenceExceptionTranslationPostProcessor's proxy around this bean
class UserDao {
    @PersistenceContext EntityManager em;

    void insert(User u) {
        em.persist(u);
        em.flush();
        // duplicate key: Hibernate's PersistenceException/ConstraintViolationException reaches the
        // caller as Spring's DataIntegrityViolationException (a DataAccessException) -- no vendor code to catch.
    }
}
```

With `@Component` instead, the class is still a bean but the translation proxy is not applied, so raw
JPA/Hibernate exceptions leak out. (`JdbcTemplate` and Spring Data repositories translate on their own.)

#### Q7. 🟡 What are Spring bean scopes, and what's the thread-safety implication of getting one wrong? {#spring-bean-scopes-thread-safety}
**Answer:** `singleton` (default) creates one shared instance for the whole application context;
`prototype` creates a new instance on every injection point/request; `request` and `session`
scope to the web request/HTTP session. The trap: a `singleton`-scoped bean is shared across
every concurrent request handled by the application, so any mutable instance field on it is
shared mutable state across threads — a common real bug is adding an instance field to a
`@Service` for "just passing a value between two methods" and getting cross-request data
corruption under load, because that field is one shared field, not one per request.

**Example:**

```java
@Service
public class ReportService { // singleton by default — one instance for the whole app
    private String currentUser; // shared mutable field, NOT one per request

    public Report generate(String user) {
        currentUser = user;              // request thread A sets it
        return buildReport(currentUser); // request thread B may have already
                                          // overwritten currentUser by the time this runs
    }
}
```

**Why it's a trap:** it passes every manual test and every low-traffic staging check (one
request at a time never races with itself) and only breaks once two requests actually overlap
in production — which also makes it maddening to reproduce after the fact.

#### Q8. 🟡 Walk through the Spring bean lifecycle, and how does Spring resolve circular dependencies? {#spring-bean-lifecycle-spring-resolve}
**Answer:** Roughly: bean definitions are read, instances are instantiated (constructor
called), properties are injected (setter/field injection happens here — *after* construction),
`BeanPostProcessor`s run (before/after initialization, including `@PostConstruct`), then the
bean is ready for use; on shutdown, `@PreDestroy` and `DisposableBean.destroy()` run. Spring
resolves *setter/field* circular dependencies (A needs B, B needs A) using a three-tier cache of
early bean references, exposing a not-yet-fully-initialized bean reference to break the cycle —
but this trick only works for singleton beans created via setter/field injection, not
constructor injection: two beans depending on each other purely through their constructors is
an unresolvable circular dependency, and Spring fails fast at startup with a clear error rather
than trying to guess.

**Example:**

```java
@Service class A { A(B b) {} }   // constructor injection
@Service class B { B(A a) {} }   // constructor injection
// Startup fails immediately: BeanCurrentlyInCreationException — genuinely unresolvable.

@Service class A2 { @Autowired B2 b; }  // setter/field injection
@Service class B2 { @Autowired A2 a; }  // setter/field injection
// Starts fine — Spring hands B2 an early, not-yet-fully-initialized reference to A2
// to break the cycle, then finishes wiring both once construction completes.
```

**Why it's a trap:** "just switch to field injection to fix the circular dependency" trades a
loud, fail-fast startup error for a bean that's usable before it's fully wired — it silences the
symptom instead of fixing the actual design smell (two services that need each other), and
resurfaces later as a subtler bug if either bean does real work during construction.

#### Q9. 🟢 What's the difference between a `@Configuration` class and a `@Component` class that declares `@Bean` methods? {#configuration-class-component-class-declares}
Both can hold `@Bean` methods and both are picked up by component scanning, but they behave
differently when one `@Bean` method calls another. A `@Configuration` class runs in **full
mode**: Spring subclasses it with CGLIB, and that subclass intercepts every `@Bean` method call so
that `jdbcTemplate(dataSource())` returns the *same singleton* `DataSource` bean the container
already created instead of executing the method body again. A plain `@Component` (or a
`@Configuration(proxyBeanMethods = false)`) runs in **lite mode**: no subclass, so an
inter-`@Bean` call is an ordinary Java method call and silently builds a *second, unmanaged*
instance — two connection pools, two caches, two "singletons" — with no error. Rule of thumb:
use `@Configuration` when `@Bean` methods call each other; use `proxyBeanMethods = false` (Spring
Boot's own auto-configurations do) when they don't, since it skips the CGLIB subclass and
speeds startup; or sidestep the whole question by taking the dependency as a method parameter
(`JdbcTemplate jdbcTemplate(DataSource ds)`), which works in both modes.

**Example:**

```java
@Configuration            // full mode: CGLIB intercepts dataSource()
class FullCfg {
    @Bean DataSource dataSource() { return new HikariDataSource(); }
    @Bean JdbcTemplate jdbc()     { return new JdbcTemplate(dataSource()); } // same singleton
}

@Component                // lite mode: plain Java call -> a SECOND HikariDataSource, unmanaged
class LiteCfg {
    @Bean DataSource dataSource() { return new HikariDataSource(); }
    @Bean JdbcTemplate jdbc()     { return new JdbcTemplate(dataSource()); }
}

@Bean JdbcTemplate jdbc(DataSource ds) { return new JdbcTemplate(ds); }  // safe in both modes
```

#### Q10. 🟢 Which Spring annotations must you know, and what does each one do? {#spring-annotations-must-know-cheat-list}
**Answer:** **Beans**: `@Component` (generic), `@Service`/`@Repository`/`@Controller` (same registration, plus meaning; `@Repository` also translates persistence exceptions), `@Configuration` + `@Bean` (explicit factory methods, proxied so `@Bean` calls return singletons). **Injection**: `@Autowired` (optional on a single constructor), `@Qualifier` (pick by name), `@Primary` (default candidate), `@Value`/`@ConfigurationProperties` (config). **Lifecycle and scope**: `@Scope`, `@Lazy`, `@PostConstruct`/`@PreDestroy`. **Conditions**: `@Profile`, `@Conditional*` (`OnProperty`, `OnClass`, `OnMissingBean`) behind auto-configuration. **Boot**: `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`. **Web**: `@RestController`, `@RequestMapping`/`@GetMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody`, `@Valid`, `@ControllerAdvice` + `@ExceptionHandler`. **Data/tx**: `@Transactional`, `@Entity`, `@Query`, `@EntityGraph`. **Cross-cutting**: `@Async`, `@Scheduled`, `@Cacheable`, `@EventListener`, `@PreAuthorize`. Explain the *why* for two or three (for example proxies behind `@Transactional`), not just the list.

**Example:**

```java
@Configuration
class PaymentConfig {
    @Bean @Primary PaymentGateway stripe() { return new StripeGateway(); }
    @Bean @ConditionalOnProperty("payment.sandbox") PaymentGateway sandbox() { return new FakeGateway(); }
}

@Service
class CheckoutService {
    private final PaymentGateway gateway;
    CheckoutService(@Qualifier("stripe") PaymentGateway gateway) { this.gateway = gateway; }   // no @Autowired needed

    @Transactional @PreAuthorize("hasRole('CUSTOMER')")
    public Receipt pay(Order order) { return gateway.charge(order); }
}
```

#### Q11. 🟡 What design patterns show up naturally in how Spring itself works? {#design-patterns-show-up-naturally}
**Answer:**

- **DI / IoC**: constructor, setter, and field injection all directly implement this pattern.
- **Singleton**: the default bean scope — `@Service` effectively applies Singleton, one shared
  instance the container injects everywhere it's needed.
- **Factory**: `ApplicationContext` and `FactoryBean` implementations act as factories that
  create and manage beans, rather than callers instantiating objects with `new`.
- **Strategy**: injecting different implementations of the same interface depending on context
  (e.g. multiple `PaymentProcessor` implementations selected at runtime).
- **Proxy**: a placeholder object controlling access to the real bean — exactly the mechanism
  behind `@Transactional`, method-level security, and AOP in general.
- **Template**: abstractions like `JdbcTemplate` handle the boilerplate of a repetitive
  operation (open connection, run query, handle exceptions, close connection) while letting you
  plug in just the part that varies.

**Example:**

```java
// Proxy: @Transactional wraps the bean so start/commit/rollback happens around your code.
@Transactional
public void placeOrder(Order order) { repository.save(order); }

// Template: JdbcTemplate hides connection/exception/close boilerplate — you supply
// only the SQL and the row-mapping function, the parts that actually vary.
List<Order> pending = jdbcTemplate.query(
    "select * from orders where status = ?",
    (rs, rowNum) -> new Order(rs.getString("id"), rs.getString("status")),
    "PENDING");
```

**Why it's a trap:** naming the patterns is the easy half; the follow-up an interviewer actually
cares about is spotting where the abstraction leaks — e.g. assuming a `@Service` singleton is
safe for mutable instance state (Q7), or that a CGLIB proxy behaves identically to the real
object it wraps (Q54). Reciting "Spring uses Singleton, Factory, Proxy..." without being able to
name a concrete failure mode for at least one of them is a shallow answer.

### Spring Boot: starters, auto-configuration, startup

#### Q12. 🟢 What is Spring Boot, and how does it differ from plain Spring? {#spring-boot-differ-plain-spring}
Spring Boot is an opinionated layer on top of the Spring Framework that removes most manual
setup. Where plain Spring needs extensive XML or Java configuration and a separately
provisioned server, Spring Boot auto-configures beans based on the dependencies on the
classpath, ships an embedded server (Tomcat, Jetty, or Undertow) so the app runs as a
standalone jar, and bundles production-ready features (metrics, health checks, externalized
configuration) out of the box — which is also why it's the default choice for microservices.

**Example:**

```xml
<!-- pom.xml: one starter replaces a dozen version-matched dependencies -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) { SpringApplication.run(App.class, args); }
}
// ./mvnw package && java -jar target/app.jar  -> embedded Tomcat on :8080, no WAR, no external server
```

#### Q13. 🟢 What does `@SpringBootApplication` actually do? {#springbootapplication}
It's a convenience annotation bundling three others on the main class: `@Configuration` (marks
the class as a source of bean definitions), `@EnableAutoConfiguration` (turns on
classpath-based auto-configuration), and `@ComponentScan` (scans the current package and
sub-packages for components). Understanding it as three separate annotations matters the
moment you need to customize just one of them — e.g. excluding a specific auto-configuration
class without giving up component scanning.

**Example:**

```java
// @SpringBootApplication is shorthand for these three:
@Configuration
@EnableAutoConfiguration
@ComponentScan                       // scans com.acme.shop and below -- put the class at the root package
class App {}

// Customize only one part, e.g. drop an auto-configuration but keep the rest:
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
class App {}
// Debug what was applied: java -jar app.jar --debug   (prints the conditions evaluation report)
```

What Spring Boot does, simplified (close to `DataSourceAutoConfiguration`): an auto-configuration is a conditional `@AutoConfiguration` class, declared in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Adding `spring-boot-starter-data-jpa` is enough to get Hibernate, a HikariCP pool and a configured `DataSource`; you take back control by declaring your own bean (`@ConditionalOnMissingBean`). Full report: `--debug` or `GET /actuator/conditions`.

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)              // only if a JDBC class is on the classpath
class MyDataSourceAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean                       // only if the application has not declared its own
    DataSource dataSource(DataSourceProperties props) {
        return props.initializeDataSourceBuilder().build();   // url, user, password read from application.yml
    }
}
```

#### Q14. 🟢 What does a typical Spring Boot project look like, and what is a "starter"? {#spring-boot-project-structure-starters}
A Boot project is a normal Maven/Gradle project with **one `main` class** annotated `@SpringBootApplication`, your code in sub-packages of that class, and settings in `src/main/resources/application.yml`. A **starter** is just a dependency that pulls a coherent set of libraries so you don't pick versions yourself: `spring-boot-starter-web` = Spring MVC + Jackson + embedded Tomcat, `-data-jpa` = Hibernate + Spring Data + HikariCP, `-security`, `-test`, `-actuator`, `-validation`. The Boot parent/BOM fixes compatible versions of everything.

**Example:**

```
orders-service/
├─ pom.xml                      # parent spring-boot-starter-parent + starters
└─ src/main/java/com/shop/orders/
│   ├─ OrdersApplication.java   # @SpringBootApplication + main()
│   ├─ web/OrderController.java
│   ├─ service/OrderService.java
│   └─ repository/OrderRepository.java
└─ src/main/resources/
    ├─ application.yml
    └─ db/migration/V1__create_orders.sql
```

```xml
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
<!-- no <version>: the Boot BOM chooses it -->
```

**Why it's a trap:** the main class must sit in the **root package**: component scanning only looks at its package and below, so a `@Service` in a sibling package is silently never created ("No qualifying bean").

#### Q15. 🟡 What is a Spring Boot starter and how do you build a custom one? {#custom-spring-boot-starter}
**Answer:** A **starter** is a dependency descriptor that pulls a coherent set of libraries (`spring-boot-starter-web` = Spring MVC + Jackson + Tomcat) so you don't manage versions. A **custom starter** is usually two modules: (1) `my-lib-spring-boot-autoconfigure` with the logic: a `@ConfigurationProperties(prefix = "my.lib")` class, an `@AutoConfiguration` class creating the beans with `@ConditionalOnMissingBean`/`@ConditionalOnProperty`, and the `.imports` file registering it; (2) `my-lib-spring-boot-starter`, an empty POM depending on the autoconfigure module and the library. Naming: `acme-spring-boot-starter` (the `spring-boot-starter-*` prefix is reserved for Spring). Custom annotations: create a meta-annotation (`@Target/@Retention`, composed from `@Component`, `@Transactional`...) or an annotation consumed by an aspect or `ImportSelector`.

#### Q16. 🟡 How does Spring Boot auto-configuration work internally, and how do you customise it? {#autoconfiguration-internals-conditional}
**Answer:** `@SpringBootApplication` includes `@EnableAutoConfiguration`, which imports the auto-configuration classes listed in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (inside each starter). Each is a normal `@Configuration` guarded by **conditions**: `@ConditionalOnClass` (library on the classpath), `@ConditionalOnMissingBean` (back off if you defined your own), `@ConditionalOnProperty(name = "x", havingValue = "true")`, `@ConditionalOnWebApplication`... That's how it decides what to create: a `DataSource` is built only if a driver is present and no `DataSource` bean exists, from `spring.datasource.*`. Customise by: defining your own bean (auto-config backs off), properties, `exclude` on `@SpringBootApplication`, ordering with `@AutoConfigureBefore/After`. Debug with `--debug` or the `/actuator/conditions` endpoint, which show matched and unmatched conditions.

#### Q17. 🟡 What happens, step by step, when a Spring Boot application starts? {#happens-step-step-spring-boot}
**Answer:** `SpringApplication.run()` does roughly this: (1) picks the application type (servlet, reactive, none) from the
classpath and loads the `ApplicationContextInitializer`s and `ApplicationListener`s declared in
`META-INF/spring.factories`; (2) prepares the `Environment`: reads `application.yml`, profiles, environment variables and
command-line arguments in precedence order (see [Spring Q21](spring-architecture.md#precedence-order-across-different-ways)); (3) prints the banner and creates
the `ApplicationContext`; (4) **loads bean definitions**: `@ComponentScan` finds `@Component`/`@Service`/`@Repository`
classes, `@Configuration` classes are parsed, and auto-configuration classes listed in
`META-INF/spring/...AutoConfiguration.imports` are evaluated against `@Conditional...` rules (a `DataSource` bean appears
only if a driver is on the classpath and you did not define your own); (5) `BeanFactoryPostProcessor`s run, then beans are
instantiated, injected and post-processed (`BeanPostProcessor`s create the `@Transactional`/`@Async` proxies, see
[Spring Q8](spring-architecture.md#spring-bean-lifecycle-spring-resolve)); (6) for a web app the embedded Tomcat is created and started; (7) `SmartLifecycle`
beans start, `ContextRefreshedEvent` fires, then `CommandLineRunner`/`ApplicationRunner` beans execute and
`ApplicationReadyEvent` is published; only then is the readiness probe `UP`. Shutdown mirrors it: stop accepting traffic,
drain in-flight requests (`server.shutdown=graceful`), destroy beans in reverse dependency order.
A slow startup is almost always step 4 or 5: classpath scanning, eager heavy beans (connection pools, cache warm-up) or a
`@PostConstruct` that calls a remote service.

**Example:**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);          // steps 1-7
    }
    @Bean ApplicationRunner warmUp(SlotCache cache) {    // step 7: after the context is ready
        return args -> cache.preload();
    }
}
// See what auto-config decided:  java -jar app.jar --debug     (conditions evaluation report)
// Measure startup:               --spring.main.lazy-initialization=true  vs  Actuator /startup endpoint
```

**Why it's a trap:** putting remote calls in `@PostConstruct` makes the app fail to start (or never become ready) when a
dependency is down, and a Kubernetes liveness probe that starts before step 7 completes will kill the pod in a loop
(see [Full Stack Q40](fullstack-devops-k8s.md#kubernetes-liveness-readiness-startup-probes)). Use readiness for "ready to receive traffic", not liveness.

#### Q18. 🟢 `CommandLineRunner` vs `ApplicationRunner`, and how do you schedule work in Spring Boot? {#commandlinerunner-vs-applicationrunner}
**Answer:** Both run code once **after the context is ready** and before the app is considered started; they differ only in arguments: `CommandLineRunner.run(String... args)` gets raw strings, `ApplicationRunner.run(ApplicationArguments args)` gets parsed options (`--name=x`, `getOptionValues`). Use `@Order` for several. They're for warm-ups or one-off init; keep them fast, since a failure aborts startup. Scheduling: enable `@EnableScheduling` and annotate methods with `@Scheduled(fixedRate | fixedDelay | cron)`. Pitfalls: a single-thread scheduler by default (long jobs delay others), one run **per instance** (use ShedLock or a Quartz cluster in multi-replica deployments), and no retry or persistence of missed runs.

#### Q19. 🟡 What changed between Spring 5, 6 and 7 and Spring Boot 2, 3 and 4, and what breaks when you migrate? {#spring-boot-versions-2-3-4-migration}
**Answer:** **Spring 5 / Boot 2**: Java 8+, WebFlux, functional endpoints, `javax.*`. **Spring 6 / Boot 3** (late 2022): Java 17 minimum, **`javax.*` becomes `jakarta.*`** (the main source of migration breakage: entities, validation, servlet imports and third-party libraries), Spring Security 6 (lambda DSL, `SecurityFilterChain` beans, `authorizeHttpRequests`), `ProblemDetail` (RFC 7807) errors, declarative HTTP interfaces, AOT and GraalVM native support, Micrometer Observation. Later 3.x added virtual threads (`spring.threads.virtual.enabled=true`), `RestClient` and `JdbcClient`. **Spring 7 / Boot 4** (late 2025): Jakarta EE 11 baseline, null-safety with JSpecify, first-class API versioning, modularised auto-configuration and Jackson 3. Migration approach: go one major at a time (2.7 → 3.x → 4.x), use `spring-boot-properties-migrator`, OpenRewrite recipes and the official migration guides, fix deprecations before the jump, and watch the support dates (open-source support for a Boot line is limited, so check the current policy). Mention a concrete win (startup time, virtual threads) to show you migrate for a reason.

**Example:**

```xml
<!-- Boot 2 -> 3: a mechanical but wide change; OpenRewrite does most of it -->
<plugin>
  <groupId>org.openrewrite.maven</groupId><artifactId>rewrite-maven-plugin</artifactId>
  <configuration><activeRecipes><recipe>org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_3</recipe></activeRecipes></configuration>
</plugin>
<!-- before / after -->
import javax.persistence.Entity;   ->   import jakarta.persistence.Entity;
http.authorizeRequests().antMatchers("/api/**").hasRole("USER")   ->   http.authorizeHttpRequests(a -> a.requestMatchers("/api/**").hasRole("USER"))
```

### Configuration, profiles and logging

#### Q20. 🟢 `@Value` vs `@ConfigurationProperties` — when do you use which? {#value-configurationproperties}
`@Value("${app.timeout}")` injects one property into one field and is fine for a single
isolated value or for a SpEL expression. Once you have a *group* of related settings,
`@ConfigurationProperties(prefix = "app.payment")` bound onto a class (or, better, an immutable
`record`) is the better tool: the whole group is bound to one typed object, **relaxed binding**
maps `app.payment.max-retries`, `APP_PAYMENT_MAXRETRIES` and `maxRetries` to the same field,
values are converted to real types (`Duration`, `DataSize`, enums, lists, nested objects),
`@Validated` plus Bean Validation annotations makes the application **fail at startup** on a
missing or invalid setting instead of at first use, and Spring Boot generates IDE metadata for
autocompletion. The trade-offs of `@Value`: strings scattered across the codebase with no
single place to see what an application accepts, no fail-fast validation, and stricter matching
of property names. Practical point: a typo'd or missing `@ConfigurationProperties` value is
caught at boot, while a typo'd `@Value` default can quietly ship a wrong value to production.

**Example:**

```java
@ConfigurationProperties(prefix = "app.payment")
@Validated
record PaymentProps(@NotBlank String url,
                    @DefaultValue("3") @Min(1) int maxRetries,
                    @DefaultValue("2s") Duration timeout) {}
// @EnableConfigurationProperties(PaymentProps.class) or @ConfigurationPropertiesScan on the app class
```

```yaml
app.payment:
  url: https://pay.example.com
  max-retries: 5        # APP_PAYMENT_MAXRETRIES=5 works too; omit url -> startup fails, not first call
```

#### Q21. 🟡 What's the precedence order across the different ways to configure a Spring Boot application? {#precedence-order-across-different-ways}
**Answer:** From highest to lowest priority (roughly): command-line arguments,
`SPRING_APPLICATION_JSON` environment property, JNDI attributes, Java system properties, OS
environment variables, profile-specific `application-{profile}.properties/yml`, the base
`application.properties/yml`, then `@PropertySource` annotations and defaults set in code. The
practical implication: an environment variable set on a container will override whatever is
baked into the jar's `application.yml`, which is exactly the mechanism used to inject
environment-specific secrets and config without rebuilding the artifact per environment.

**Example:**

```bash
$ SPRING_APPLICATION_JSON='{"app.timeout":"5000"}' \
  java -jar app.jar --app.timeout=9000
# --app.timeout=9000 (a command-line argument) wins over SPRING_APPLICATION_JSON,
# which in turn wins over whatever application.yml bakes into the jar.
```

**Why it's a trap:** "I changed the value in `application.yml` and it's still using the old
one" is one of the most common config-debugging complaints, and the actual cause is almost
always a higher-priority source silently overriding the file someone edited — the fix is
knowing the order well enough to check the right layer first instead of guessing.

#### Q22. 🟡 How should you use Spring profiles, and what are the common misuses? {#spring-profiles-common-misuses}
**Answer:** Profiles switch **configuration** per environment or capability: `application-{profile}.yml` files,
`spring.config.activate.on-profile` documents, and `@Profile` on beans for genuinely different implementations
(for example a fake payment gateway in `local`). Activate them with `SPRING_PROFILES_ACTIVE`, and use **profile groups**
(`spring.profiles.group.prod=postgres,kafka,json-logs`) to compose capabilities. Misuses: `if (profile == "prod")` in
business code; dozens of profiles combined in subtle ways; **environment-specific values baked into the image** (URLs,
credentials) instead of injected through environment variables or a config server; and different bean graphs in test
and prod so the tested wiring isn't the deployed one. Good rule: profiles describe *capabilities*, environment
variables carry *values*, and the same artifact runs everywhere.

**Example:**

```yaml
spring:
  profiles:
    group:
      prod: [postgres, kafka, json-logs]
---
spring.config.activate.on-profile: json-logs
logging.structured.format.console: ecs
```

**Why it's a trap:** a `@Profile("!prod")` bean that disables security or seeds data is one wrong environment variable
away from production.

#### Q23. 🟡 How do you manage dev/staging/prod configuration, and what does Spring Cloud Config Server add? {#externalised-config-profiles-config-server}
**Answer:** Keep one artifact and externalise everything that changes: `application.yml` for defaults, `application-{profile}.yml` activated with `SPRING_PROFILES_ACTIVE`, and **environment variables/secrets** (injected by Kubernetes ConfigMaps/Secrets) for per-environment values, following the precedence order (env vars override files). Never branch behaviour on profile names in code beyond wiring. **Spring Cloud Config Server** centralises config in a Git (or Vault) repository served over HTTP: clients load it at startup (`spring.config.import=configserver:`), you get versioning, audit and per-app/profile files, and can refresh at runtime (`/actuator/refresh` or Spring Cloud Bus). Trade-offs: another service to run and secure, and startup depends on it; on Kubernetes many teams prefer ConfigMaps + Secrets + GitOps instead.

#### Q24. 🟢 How do you configure logging in Spring Boot? {#spring-logging-configuration}
Boot logs through **SLF4J + Logback** with no setup. You write `private static final Logger log = LoggerFactory.getLogger(X.class)` (or Lombok `@Slf4j`), and you set **levels per package** in `application.yml`. Levels from noisy to quiet: `TRACE < DEBUG < INFO < WARN < ERROR`. Use placeholders `{}` instead of string concatenation, and log exceptions as the **last argument** so the stack trace is kept. In containers write to **stdout** (the platform collects it); for a log platform use JSON (Boot 3.4+: `logging.structured.format.console=ecs`).

**Example:**

```yaml
logging:
  level:
    root: INFO
    com.shop.orders: DEBUG          # our code
    org.hibernate.SQL: DEBUG        # show SQL
    org.springframework.security: WARN
```

```java
log.info("Order {} paid by customer {}", order.id(), order.customerId());
log.error("Payment failed for order {}", order.id(), ex);   // ex last => stack trace printed
```

**Why it's a trap:** `log.debug("Order " + order)` builds the string even when DEBUG is off; and logging a password, token or full card number is a security incident. Change levels live with `POST /actuator/loggers/{name}` (see [S12](#during-incident-expected-log-output)).

## Part 2. Web: Spring MVC & REST

How an HTTP request becomes a method call and a JSON response, and how errors, validation, CORS and outgoing calls are handled.

### Spring MVC: from request to response

#### Q25. 🟢 Explain the flow of Spring MVC from request to response. {#flow-spring-mvc-request-response}
**Answer:** Servlet container → filters (security, CORS) → `DispatcherServlet` → `HandlerMapping` finds the controller method → `HandlerAdapter` binds arguments (`HttpMessageConverter`, validation, `@PathVariable`) and applies interceptors → controller/service runs → return value written by a converter (JSON) or resolved to a view → exceptions go through `@ControllerAdvice`/`HandlerExceptionResolver` → response back through filters.

#### Q26. 🟢 `@Controller` vs `@RestController`, and are `@Component`/`@Service`/`@Repository`/`@Controller` only semantic? {#controller-vs-restcontroller}
**Answer:** `@RestController` = `@Controller` + `@ResponseBody`: return values are serialised (JSON) into the response body instead of being treated as view names. `@Controller` is for server-rendered views (Thymeleaf). As for the stereotypes: all are `@Component` specialisations picked up by scanning, mostly **semantic** (they document the layer and enable AOP pointcuts), but two add behaviour: **`@Repository`** adds persistence-exception translation (vendor exceptions → `DataAccessException`), and **`@Controller`** is detected by Spring MVC's handler mapping. `@Service` is purely a label.

#### Q27. 🟢 How do you map a request to a controller method: `@RequestMapping`, path variables, query params, body, and `ResponseEntity`? {#request-mapping-params-responseentity}
`@GetMapping("/orders/{id}")` (shortcut of `@RequestMapping(method = GET)`) maps URL + HTTP verb to a method. Spring converts request data into arguments: `@PathVariable` (the `{id}` part), `@RequestParam` (`?status=PAID`), `@RequestBody` (JSON body → object via Jackson), `@RequestHeader`. The return value becomes the response body; use **`ResponseEntity`** when you also control the **status code and headers** (201 + `Location`, 404, 204).

**Example:**

```java
@RestController
@RequestMapping("/api/orders")
class OrderController {
    private final OrderService service;
    OrderController(OrderService service) { this.service = service; }

    @GetMapping("/{id}")
    ResponseEntity<OrderDto> get(@PathVariable long id) {
        return service.find(id).map(ResponseEntity::ok)
                      .orElse(ResponseEntity.notFound().build());          // 404
    }

    @GetMapping                                                              // GET /api/orders?status=PAID&page=0
    List<OrderDto> list(@RequestParam(defaultValue = "PAID") String status) { return service.byStatus(status); }

    @PostMapping
    ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrder body) {
        OrderDto created = service.create(body);
        return ResponseEntity.created(URI.create("/api/orders/" + created.id())).body(created);  // 201 + Location
    }
}
```

**Why it's a trap:** POST returning `200` instead of `201`, "not found" returned as `200` with `null`, or errors encoded in the body of a `200`. HTTP codes are the contract: 2xx success, 4xx client mistake, 5xx server fault.

#### Q28. 🟢 Why return DTOs instead of JPA entities from a controller? {#dto-vs-entity-mapping}
A **DTO** (data transfer object, usually a Java `record`) is the shape of your **API contract**; an **entity** is the shape of your **tables**. Returning entities couples the public API to the schema (renaming a column breaks clients), can **leak fields** (password hash, internal flags), triggers **lazy loading during serialization** (N+1, `LazyInitializationException`, infinite recursion on bidirectional relations) and makes mass-assignment attacks possible on input. Map at the boundary: by hand for small cases, **MapStruct** (compile-time, no reflection) for many.

**Example:**

```java
record OrderDto(long id, String status, BigDecimal total) {}              // what the client sees
record CreateOrder(@NotNull Long customerId, @NotEmpty List<@Valid Line> lines) {}   // what the client may send

@Mapper(componentModel = "spring")
interface OrderMapper { OrderDto toDto(Order entity); }                  // MapStruct generates the code
```

**Why it's a trap:** "it's faster to return the entity" until the day `Customer.passwordHash` appears in a JSON response, or a serialization call fires 300 queries (see [Q47](#open-view-osiv-default-many)).

#### Q29. 🟡 Filter vs interceptor vs `@ControllerAdvice`: what is the difference and when do you use each? {#filter-vs-interceptor-vs-advice}
They run at different layers. A **servlet `Filter`** runs *before* Spring MVC, on the raw request (security, CORS, request logging, compression); it knows nothing about controllers. A **`HandlerInterceptor`** runs *inside* Spring MVC around a controller call (`preHandle`, `postHandle`, `afterCompletion`) and knows **which handler** will run (auth per annotation, timing, locale). **`@ControllerAdvice`** isn't in the chain: it centralizes `@ExceptionHandler`, `@InitBinder` and `@ModelAttribute` for controllers. Order: Filter → `DispatcherServlet` → Interceptor → Controller.

**Example:**

```java
@Component
class RequestIdFilter extends OncePerRequestFilter {        // raw HTTP level: correlation id in logs
    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        MDC.put("requestId", UUID.randomUUID().toString());
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
}

@Component
class AuditInterceptor implements HandlerInterceptor {      // MVC level: knows the handler method
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) { /* ... */ return true; }
}
// register with WebMvcConfigurer.addInterceptors(...)
```

**Why it's a trap:** putting the auth check in an interceptor "because it's easier" leaves the paths it does not map (static files, actuator, error pages) open. Security belongs in the Spring Security **filter** chain.

### Validation, error handling and CORS

#### Q30. 🟡 Why doesn't `@Valid` automatically validate nested objects, and what's the fix? {#doesn-valid-automatically-validate-nested}
**Answer:** `@Valid` on a controller parameter validates that object's own fields, but
validation does **not** automatically cascade into a nested object field — a nested field also
needs its own `@Valid` annotation, or Bean Validation silently skips validating it entirely,
letting an invalid nested object straight through with no error and no warning.

**Example:**

```java
class OrderRequest {
    @NotNull String customerId;
    AddressRequest shippingAddress; // missing @Valid — this nested object is never validated
}
class AddressRequest {
    @NotBlank String street;
    @NotBlank String zipCode;
}

@PostMapping("/orders")
ResponseEntity<Order> create(@Valid @RequestBody OrderRequest request) {
    // request.shippingAddress.street == "" passes validation silently —
    // @NotBlank on AddressRequest's own fields never even runs.
}

// Fix: cascade explicitly.
class OrderRequest {
    @NotNull String customerId;
    @Valid AddressRequest shippingAddress; // now nested constraints are checked too
}
```

**Why it's a trap:** the top-level DTO looks fully annotated, compiles cleanly, and passes every
test that only exercises top-level fields — the gap only surfaces once bad nested data reaches
the database or a downstream system, past a validation layer everyone assumed had already
caught it.

#### Q31. 🟡 How do you handle exceptions globally in a Spring Boot REST API? {#handle-exceptions-globally-spring-boot}
**Answer:** With `@ControllerAdvice` (or `@RestControllerAdvice`) plus `@ExceptionHandler`,
centralizing error handling instead of scattering try/catch blocks across controllers.

**Example:**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
  @ExceptionHandler(EntityNotFoundException.class)
  public ResponseEntity<ErrorBody> handleNotFound(EntityNotFoundException ex) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(new ErrorBody(ex.getMessage()));
  }

  @ExceptionHandler(Exception.class)
  public ResponseEntity<ErrorBody> handleUnexpected(Exception ex) {
    log.error("unhandled exception", ex);           // full detail server-side
    return ResponseEntity.internalServerError()
        .body(new ErrorBody("Something went wrong")); // generic, safe message to the caller
  }
}
```

**Why it's a trap:** the senior-level point isn't knowing `@ExceptionHandler` exists, it's
mapping each exception type to the *correct* HTTP status and a consistent error body shape, and
never letting an unhandled generic `Exception` leak a stack trace or internal detail (a SQL
fragment, an internal class name) back to the client — a catch-all handler that returns
`ex.getMessage()` directly to the caller is a common information-disclosure bug hiding behind
what looks like "proper" centralized error handling.

#### Q32. 🟡 What is `ProblemDetail` (RFC 9457) and how do you return consistent error bodies? {#problem-detail-rfc-9457}
Spring 6 / Boot 3 has built-in support for the standard **"problem details"** format (`application/problem+json`): `type`, `title`, `status`, `detail`, `instance` plus your own properties. Enable `spring.mvc.problemdetails.enabled=true` for framework errors, and return `ProblemDetail` from your `@RestControllerAdvice` for business errors. Clients get **one error shape** across all endpoints.

**Example:**

```java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(OrderNotFound.class)
    ProblemDetail notFound(OrderNotFound ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        p.setTitle("Order not found");
        p.setProperty("orderId", ex.orderId());           // custom field
        return p;
    }
}
// HTTP/1.1 404  {"type":"about:blank","title":"Order not found","status":404,"detail":"No order 42","orderId":42}
```

**Why it's a trap:** inventing a different JSON error per team, or returning `e.getMessage()` of a `SQLException` (table names, SQL) to the client. Return a stable code and a safe message; log the details server-side, with the trace id.

#### Q33. 🟡 How do you configure CORS correctly, and what's the trap with combining a wildcard origin and credentials? {#configure-cors-correctly-trap-combining}
**Answer:** Configure it globally via a `WebMvcConfigurer`, or per-controller with
`@CrossOrigin`. Browsers reject (and Spring itself rejects at config time) the combination of
`allowedOrigins("*")` with `allowCredentials(true)` — a wildcard origin plus cookies/credentials
would let any site make authenticated requests on a user's behalf, which is exactly what CORS
exists to prevent. If credentials are needed, origins must be an explicit allow-list, never a
wildcard.

**Example:**

```java
@Override
public void addCorsMappings(CorsRegistry registry) {
  registry.addMapping("/**")
    .allowedOrigins("https://app.example.com") // explicit allow-list, not "*"
    .allowedMethods("GET", "POST", "PUT", "DELETE")
    .allowCredentials(true);
}
// registry.addMapping("/**").allowedOrigins("*").allowCredentials(true);
// throws IllegalArgumentException at startup — Spring refuses this combination outright.
```

**Why it's a trap:** a developer under deadline pressure who hits a CORS error in the browser
console reaches for `allowedOrigins("*")` as the fastest fix — which is exactly the one
combination that either fails outright (with credentials) or silently opens the API to any
origin (without credentials, but with sensitive data returned regardless).

*See also:* [REST API Q23](rest-api.md#cors-csrf-basics) for the browser side: preflights, `SameSite` cookies, and why curl never sees CORS.

### Calling other services and real-time

#### Q34. 🟢 `RestTemplate` vs `WebClient`: how do they work and which do you prefer? {#resttemplate-vs-webclient}
**Answer:** `RestTemplate` is the classic **blocking** client: one thread is held per in-flight call; it is in maintenance mode. `WebClient` (Spring WebFlux) is **non-blocking** on Reactor Netty: calls return `Mono`/`Flux`, a few event-loop threads handle many concurrent calls, and it supports streaming, backpressure and fluent timeouts/retries; it can also be used synchronously with `.block()`. Newer option: **`RestClient`** (Spring 6.1), a fluent *blocking* client with the `WebClient` style, and `@HttpExchange` declarative interfaces. Preference: `RestClient` in a regular MVC app (simple, with virtual threads it scales), `WebClient` in a reactive pipeline or when you need streaming/many parallel calls. Always set connect/read timeouts, a connection pool and metrics, whichever you use.

#### Q35. 🟡 How do you call another HTTP service: `RestClient` and declarative HTTP interfaces? {#restclient-http-interface}
Since Spring 6.1 / Boot 3.2, **`RestClient`** is the modern **blocking, fluent** client (what `RestTemplate` should have been) and **`@HttpExchange` interfaces** generate the implementation from an interface, like Feign but built in. Always configure **connect and read timeouts**, and map HTTP errors to your own exceptions. Use `WebClient` only when you are really reactive (see [Q34](#resttemplate-vs-webclient)).

**Example:**

```java
@Bean
RestClient pricing(RestClient.Builder b) {
    var factory = new JdkClientHttpRequestFactory(HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build());
    factory.setReadTimeout(Duration.ofSeconds(2));
    return b.baseUrl("https://pricing.internal").requestFactory(factory).build();
}

BigDecimal price = pricing.get().uri("/prices/{sku}", sku)
        .retrieve()
        .onStatus(HttpStatusCode::is5xxServerError, (rq, rs) -> { throw new PricingUnavailable(); })
        .body(BigDecimal.class);

// Declarative version: write the interface, Spring writes the client
interface PricingApi { @GetExchange("/prices/{sku}") BigDecimal price(@PathVariable String sku); }
PricingApi api = HttpServiceProxyFactory.builderFor(RestClientAdapter.create(pricingClient)).build().createClient(PricingApi.class);
```

**Why it's a trap:** a default client has **no timeout**: one slow dependency blocks every request thread (see [S20](#threads-pile-up-service-stops)).

#### Q36. 🟢 How do you document a REST API with OpenAPI / Swagger in Spring Boot? {#openapi-springdoc}
Add **`springdoc-openapi-starter-webmvc-ui`**: it scans your controllers at runtime and serves the **OpenAPI 3 JSON** at `/v3/api-docs` and an interactive **Swagger UI** at `/swagger-ui.html`. Enrich with `@Operation`, `@ApiResponse`, `@Schema`. Two flows: **code-first** (the above; docs follow the code) or **contract-first** (write the YAML, generate interfaces/DTOs with `openapi-generator`; better when several teams agree on the API before coding). Publish the JSON to clients to generate SDKs, and check for breaking changes in CI.

**Example:**

```java
@Operation(summary = "Find an order", responses = {
    @ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", description = "Unknown id")})
@GetMapping("/{id}") OrderDto get(@PathVariable long id) { ... }
```

```yaml
springdoc.swagger-ui.enabled: false      # prod profile: keep the JSON if needed, hide the UI
```

**Why it's a trap:** Swagger UI left public in production advertises every endpoint, including internal ones; and a code-first spec that nobody diffs lets a renamed field break mobile clients unnoticed.

#### Q37. 🟡 WebSocket vs Server-Sent Events: how do you push data from Spring to the browser? {#websocket-sse-spring}
HTTP request/response can't push. **SSE** (Server-Sent Events) is a long-lived HTTP response the server writes to: **one-way** server → browser, text, auto-reconnect, works through proxies; in MVC return an **`SseEmitter`**. **WebSocket** is a **two-way** persistent channel (chat, games, collaborative editing); Spring offers raw `WebSocketHandler` or **STOMP** (pub/sub messages with `@MessageMapping`, `SimpMessagingTemplate`). Rule: notifications, progress bars, live dashboards → **SSE**; real two-way low-latency → **WebSocket**.

**Example:**

```java
@GetMapping(value = "/orders/{id}/progress", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
SseEmitter progress(@PathVariable long id) {
    SseEmitter emitter = new SseEmitter(60_000L);
    progressService.subscribe(id, status -> {
        try { emitter.send(status); } catch (IOException e) { emitter.completeWithError(e); }
    });
    return emitter;
}
```

**Why it's a trap:** each open connection holds a thread (MVC) or memory; with several instances behind a load balancer, an event produced on instance A doesn't reach a client connected to B unless you add a broker (Redis pub/sub, RabbitMQ STOMP relay). Also set idle timeouts and handle reconnects.

#### Q38. 🟡 What is WebFlux's execution model, and what happens if you call blocking code inside it? {#webflux-execution-model-happens-call}
**Answer:** WebFlux runs on a small number of **event-loop threads** (Netty, about one per CPU core). A request is a
pipeline of `Mono`/`Flux` operators; nothing runs until something subscribes, and while waiting for I/O no thread is
held. That lets a few threads serve many concurrent connections, with **backpressure** so a slow consumer can limit a
fast producer. The rule that follows: **never block an event-loop thread**. A JDBC call, `RestTemplate`,
`Thread.sleep` or `.block()` on a Netty thread stalls every request sharing that loop. Use reactive drivers (R2DBC,
`WebClient`, reactive Mongo/Redis), or isolate unavoidable blocking calls with `subscribeOn(Schedulers.boundedElastic())`.
**BlockHound** detects blocking calls in tests. With virtual threads, many teams now keep Spring MVC instead; see
[Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux) for that trade-off.

**Example:**

```java
// ⛔ blocks the event loop
return Mono.just(jdbcTemplate.queryForObject(SQL, Long.class, id));
// ✅ isolate the blocking call
return Mono.fromCallable(() -> jdbcTemplate.queryForObject(SQL, Long.class, id))
           .subscribeOn(Schedulers.boundedElastic());
```

**Why it's a trap:** it works perfectly in a low-load test; under real traffic, latency jumps for every endpoint at
once because four event-loop threads are stuck in JDBC.

## Part 3. Data: JDBC, JPA, MyBatis, transactions, caching

Three ways to talk to a database, how to choose, and how transactions and caches wrap them.

### Plain JDBC and schema migrations

#### Q39. 🟢 How do you connect a database in Spring Boot, how are tables created (Hibernate DDL auto), and how does it work in the cloud? {#spring-boot-database-connection-ddl-auto}
**Answer:** Add the JDBC driver and set `spring.datasource.url`, `username`, `password` (and `spring.jpa.*`); Boot auto-configures a **HikariCP** `DataSource`, an `EntityManagerFactory` and transaction manager. `spring.jpa.hibernate.ddl-auto` controls schema generation: `none` (default for real DBs), `validate` (check entities match), `update`, `create`, `create-drop`. Use `update/create` only for local/H2 tests; in production use **Flyway or Liquibase** migrations with `validate` or `none`, because `update` can't drop, rename or migrate data safely. In the cloud: never hard-code credentials; inject URL/credentials from environment variables or a secrets manager (AWS Secrets Manager, Kubernetes Secrets, Vault), use a managed DB (RDS) in a private subnet with TLS, IAM database authentication where available, and size the Hikari pool to the DB limit across all replicas.

#### Q40. 🟢 How do you use `JdbcTemplate` and `JdbcClient` for plain SQL? {#jdbctemplate-jdbcclient}
Plain JDBC means opening a connection, preparing a statement, looping on a `ResultSet`, closing everything, and translating `SQLException`. **`JdbcTemplate`** does all that boilerplate (the Template pattern): you give **SQL + parameters + a `RowMapper`**, it handles connection, statement, cleanup and converts errors into Spring's unchecked `DataAccessException`. **`NamedParameterJdbcTemplate`** uses `:name` parameters, and **`JdbcClient`** (Spring 6.1) is the newer fluent API over both. Always use **bound parameters** (`?` / `:name`), never string concatenation. Transactions still come from `@Transactional`.

**Example:**

```java
@Repository
class JdbcOrderRepository {
    private final JdbcClient jdbc;
    JdbcOrderRepository(JdbcClient jdbc) { this.jdbc = jdbc; }

    Optional<Order> findById(long id) {
        return jdbc.sql("SELECT id, status, total FROM orders WHERE id = :id")
                   .param("id", id)
                   .query((rs, n) -> new Order(rs.getLong("id"), rs.getString("status"), rs.getBigDecimal("total")))
                   .optional();
    }

    int markPaid(long id) {
        return jdbc.sql("UPDATE orders SET status = 'PAID' WHERE id = :id AND status = 'NEW'").param("id", id).update();
    }
}
// Bulk insert: new JdbcTemplate(ds).batchUpdate("INSERT INTO ...", list, 500, (ps, o) -> { ps.setLong(1, o.id()); ... });
```

**Why it's a trap:** `"... WHERE name = '" + name + "'"` is SQL injection (see [Security Q5](security.md#sql-injection-escaping-input-wrong)); and a `query()` that returns millions of rows loads them all in memory: stream, or page by keyset.

#### Q41. 🟢 How do you version the database schema with Flyway or Liquibase? {#flyway-liquibase-migrations}
Never let Hibernate create the production schema (`ddl-auto=update`). Use a **migration tool**: the schema is a list of **versioned scripts** applied in order at startup and recorded in a history table, so every environment (laptop, CI, prod) reaches the same state. **Flyway** = plain SQL files `V1__create_orders.sql` in `db/migration` (simple, the most common). **Liquibase** = XML/YAML/SQL changelogs with rollback metadata and `contexts`. Boot runs them automatically when the starter is on the classpath; then set `ddl-auto=validate` so Hibernate only **checks** mapping vs schema.

**Example:**

```sql
-- src/main/resources/db/migration/V2__add_order_currency.sql   (never edit an applied file!)
ALTER TABLE orders ADD COLUMN currency CHAR(3) NOT NULL DEFAULT 'EUR';
```

```yaml
spring.jpa.hibernate.ddl-auto: validate
spring.flyway.baseline-on-migrate: true   # adopt an existing database
```

**Why it's a trap:** editing an already-applied migration fails the checksum on the next start; and "expand/contract" matters during rolling deploys: add the column first (old code ignores it), deploy, then drop the old one in a later release (see [Persistence S5](persistence-sql-postgres.md#schema-migration-locks-production-table)).

### Spring Data JPA

#### Q42. 🟢 How do you map entities with Spring Data JPA, and what is the entity lifecycle / persistence context? {#jpa-entity-mapping-lifecycle}
**JPA** maps classes to tables (`@Entity`, `@Id`, `@Column`) and relations (`@ManyToOne`, `@OneToMany(mappedBy=...)`); **Hibernate** implements it; **Spring Data JPA** generates repositories from an interface (`JpaRepository<Order, Long>`). Inside a transaction the **persistence context** (first-level cache) tracks every entity you loaded: its states are **transient** (new), **managed** (tracked), **detached** (transaction over) and **removed**. On commit Hibernate does **dirty checking**: it compares managed entities to their snapshot and issues the `UPDATE` itself, so you don't call `save()` for an entity you just loaded. Relations are **LAZY** by default for collections (keep `@ManyToOne(fetch = LAZY)` too), loaded on first access.

**Example:**

```java
@Entity @Table(name = "orders")
class Order {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    @ManyToOne(fetch = FetchType.LAZY) Customer customer;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true) List<OrderLine> lines = new ArrayList<>();
    @Enumerated(EnumType.STRING) Status status;       // STRING, never ORDINAL
}
interface OrderRepository extends JpaRepository<Order, Long> { List<Order> findByStatus(Status s); }

@Transactional
void pay(long id) {
    Order o = repo.findById(id).orElseThrow();   // managed
    o.setStatus(Status.PAID);                     // no save(): flushed at commit
}
```

**Why it's a trap:** `@Enumerated(ORDINAL)` breaks when someone reorders the enum; `@Data`/`equals` on entities with bidirectional relations loops forever; `EAGER` "to avoid LazyInitializationException" causes N+1 everywhere (see [Q46](#causes-n-1-query-problem)).

#### Q43. 🟡 Spring Data derived queries, `@Query` and projections — when do you use each? {#spring-data-derived-queries-query}
**Answer:** **Derived queries** (`findByStatusAndCreatedAtAfter`) are fine for one or two simple conditions; past
that the method name becomes unreadable, so switch to **`@Query`** (JPQL or native) or **Specifications/Querydsl** for
dynamic filters. **Projections** return only the columns you need instead of full entities: an **interface
projection** (getters matching properties), a **DTO/record projection** (`select new com.acme.OrderSummary(o.id,
o.total) ...` or a record type as the return type), or a **dynamic projection** (`<T> List<T> findByStatus(Status s,
Class<T> type)`). Use projections for read-only lists and APIs: they avoid loading associations, skip dirty
checking, and keep entities out of the web layer. Use entities when you are going to modify and save them.

**Example:**

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByCustomerIdAndStatus(long customerId, Status status);          // derived

    record OrderSummary(Long id, BigDecimal total, Instant createdAt) {}
    @Query("select new com.acme.order.OrderRepository$OrderSummary(o.id, o.total, o.createdAt) "
         + "from Order o where o.customerId = :customerId order by o.createdAt desc")
    Page<OrderSummary> summaries(long customerId, Pageable page);                    // DTO projection
}
```

**Why it's a trap:** an **open interface projection** using SpEL (`@Value("#{target.firstName + ' ' + target.lastName}")`)
loads the full entity anyway, so you lose the benefit while thinking you have it.

#### Q44. 🟡 How do you build dynamic queries with Spring Data JPA Specifications, and when do you choose them over JPQL or derived queries? {#spring-data-jpa-specification-dynamic-queries}
**Answer:** A `Specification<T>` is a reusable predicate built with the Criteria API. The repository extends `JpaSpecificationExecutor<T>` and you call `findAll(spec, pageable)`. Small specs (`hasStatus`, `createdAfter`, `nameContains`) are combined with `and`/`or`/`not`, and a `null` filter simply contributes no predicate, which makes optional search forms clean. Choose **derived queries** for 1-2 fixed criteria (`findByStatusAndCustomerId`), **JPQL `@Query`** for fixed, readable queries with joins or projections, **Specifications** (or QueryDSL) when the **set of filters is dynamic**. Traps: a join in a spec combined with pagination duplicates rows (use `distinct` or a subquery), `fetch` joins break the count query of `Page`, and the Criteria API is verbose: keep each spec tiny and tested. Specifications can also be combined with `@EntityGraph` on the repository method to avoid N+1.

**Example:**

```java
interface OrderRepository extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> {}

final class OrderSpecs {
    static Specification<Order> status(OrderStatus s)   { return (r, q, cb) -> s == null ? null : cb.equal(r.get("status"), s); }
    static Specification<Order> createdAfter(Instant t) { return (r, q, cb) -> t == null ? null : cb.greaterThan(r.get("createdAt"), t); }
    static Specification<Order> customerName(String n)  { return (r, q, cb) -> n == null ? null
            : cb.like(cb.lower(r.join("customer").get("name")), "%" + n.toLowerCase() + "%"); }
}

Page<Order> page = orders.findAll(
    Specification.where(status(filter.status())).and(createdAfter(filter.from())).and(customerName(filter.name())),
    PageRequest.of(0, 20, Sort.by("createdAt").descending().and(Sort.by("id"))));
```

#### Q45. 🟡 How does pagination work in Spring Data, and how do `Page`, `Slice` and keyset (scroll) differ? {#spring-data-pagination-page-slice-keyset}
**Answer:** `Pageable` (page number, size, sort) is passed to a repository method. **`Page<T>`** returns the content plus the **total count**, which costs an extra `SELECT COUNT(*)` (slow on big tables). **`Slice<T>`** only knows whether a next slice exists (it fetches `size + 1` rows), with no count: ideal for "load more" and infinite scroll. Both use `OFFSET`, which gets slower and can skip or repeat rows when data changes during paging (see [Persistence Q21](persistence-sql-postgres.md#offset-pagination-get-slower-less)). **Keyset / scroll** (`ScrollPosition`, `Window<T>`, Spring Data 3.1+) remembers the last seen key and queries `WHERE (created_at, id) < (?, ?)`: constant cost, stable under writes, no jumping to page N. Rules: always add a **unique tie-breaker** to the sort (`id`), cap the page size on the server (`spring.data.web.pageable.max-page-size`), and never `fetch join` a collection with paging (Hibernate paginates in memory: `HHH000104`): fetch ids first, or use `@BatchSize`/an `@EntityGraph` on a to-one association only. Expose a stable API shape (a DTO page, not the framework's `Page` JSON).

**Example:**

```java
Page<Order>   page  = repo.findByStatus(OPEN, PageRequest.of(2, 20, Sort.by("id")));          // COUNT query
Slice<Order>  slice = repo.findByStatus(OPEN, PageRequest.of(2, 20, Sort.by("id")));          // no COUNT
Window<Order> win   = repo.findFirst20ByStatusOrderByIdAsc(OPEN, ScrollPosition.keyset());     // keyset
Window<Order> next  = repo.findFirst20ByStatusOrderByIdAsc(OPEN, win.positionAt(win.size() - 1));
```

#### Q46. 🟡 What causes the N+1 query problem in JPA, and how do you detect and fix it? {#causes-n-1-query-problem}
**Answer:** Covered in [Persistence Q68](persistence-sql-postgres.md#n-1-query-problem-name) (causes and fixes) and [Persistence S2](persistence-sql-postgres.md#apm-tool-flags-dozens-near) (spotting it in production).
Spring angle: detect it in tests with `spring.jpa.show-sql=true` plus Hibernate statistics, and assert the query count. Fix it with a query-specific `JOIN FETCH` or `@EntityGraph`, never with a blanket `FetchType.EAGER` on the mapping.

#### Q47. 🟡 What is Open-in-View (OSIV), why is it on by default, and why do many teams turn it off? {#open-view-osiv-default-many}
**Answer:** With `spring.jpa.open-in-view=true` (the Spring Boot default — it logs a startup
warning about it), an `OpenEntityManagerInViewInterceptor` binds a JPA `EntityManager` to the
request thread for the *whole HTTP request*, from the controller through JSON serialization. The
benefit is convenience: lazy associations can still be loaded after the `@Transactional` service
method returned, so a controller or a Jackson serializer walking `order.getLines()` doesn't
throw `LazyInitializationException`. The costs are real. The persistence context — and,
once the first query runs, typically a **pooled database connection** — stays open until the
response is written, so a controller that does a slow HTTP call, or a client with a slow
connection, holds a connection it isn't using and drains the pool under load (S7). It also
hides N+1 queries (Q46): the lazy loads that fire during serialization happen outside any
service method and are easy to overlook in review, so 1 + N statements go out with no
transaction boundary around them. Turning it off (`spring.jpa.open-in-view=false`) forces the
right design: services fetch exactly what the response needs (`JOIN FETCH`, `@EntityGraph`, or DTO
projections) inside the transaction, and controllers return DTOs, never entities. The migration
cost is a wave of `LazyInitializationException`s that each point at a missing fetch — which is
the point.

**Example:**

```java
// OSIV on: compiles, works, and hides a slow, connection-holding N+1 during serialization.
@GetMapping("/orders/{id}")
Order get(@PathVariable long id) {
    return orders.findById(id).orElseThrow();   // returns an entity; lines load lazily while
}                                               // Jackson serializes it — outside any tx

// OSIV off: the service loads what the view needs, in one query, inside the transaction.
@Transactional(readOnly = true)
public OrderView get(long id) {
    return orders.findViewById(id);             // @Query("select new ...OrderView(...) ...")
}
// application.yml:  spring.jpa.open-in-view: false
```

**Why it's a trap:** "OSIV is on by default, so it must be fine" — the default exists for
convenience and demo-friendliness. Interviewers use it to check whether you understand that a
lazy-loading exception is a *design signal*, not an annoyance to be silenced by keeping the
session open longer.

#### Q48. 🟡 How do you prevent lost updates (`@Version`), run bulk updates (`@Modifying`) and fill audit columns? {#jpa-optimistic-locking-modifying-auditing}
**Optimistic locking**: add `@Version` to an entity; Hibernate adds `WHERE version = ?` to every update and throws **`OptimisticLockingFailureException`** if someone else changed the row since you read it: the user retries instead of silently overwriting. **Bulk updates**: a `@Modifying @Query("update ...")` runs one SQL statement (fast) but **bypasses the persistence context**, so already-loaded entities are stale: add `clearAutomatically = true`. **Auditing**: `@EnableJpaAuditing` + `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy` fill the columns automatically.

**Example:**

```java
@Entity @EntityListeners(AuditingEntityListener.class)
class Account {
    @Id Long id;
    @Version long version;                       // 0, 1, 2... incremented at each update
    @CreatedDate Instant createdAt;
    @LastModifiedDate Instant updatedAt;
    BigDecimal balance;
}
@Modifying(clearAutomatically = true)
@Query("update Order o set o.status = 'EXPIRED' where o.status = 'NEW' and o.createdAt < :limit")
int expireOld(@Param("limit") Instant limit);     // 1 statement instead of loading 50,000 entities
```

**Why it's a trap:** two users edit the same account: without `@Version` the last write wins and money disappears; and a `@Modifying` query run outside `@Transactional` fails with "TransactionRequiredException". Catch the optimistic failure at the edge and return `409 Conflict`.

#### Q49. 🟡 How do you process 100,000 (or millions of) records without loading everything into memory? {#process-100k-records-without-loading-memory}
**Answer:** Process in **chunks**, never `findAll()`. Options: **pagination/keyset** (`Pageable` or `WHERE id > :last ORDER BY id LIMIT n`) in a loop; **streaming** (`Stream<Entity>` in a `@Transactional(readOnly = true)` method, JDBC `fetchSize` / a server-side cursor, closing the stream); **Spring Batch** (chunk-oriented read-process-write with restart and skip); **bulk SQL** (`INSERT … SELECT`, `UPDATE … WHERE`) when no Java logic is needed. For writes, batch inserts/updates (`hibernate.jdbc.batch_size`), and `flush()` + `clear()` the persistence context per chunk to stop the first-level cache growing. For files, read line by line (`BufferedReader.lines`, `Files.lines`), not `readAllLines`. Bound memory by chunk size, make chunks idempotent, and commit per chunk.

### MyBatis and choosing a tool

#### Q50. 🟢 What is MyBatis and how do you write a mapper with it? {#mybatis-mapper-basics}
**MyBatis** is a **SQL mapper**: you write the SQL, it binds parameters and maps rows to objects. There is no entity tracking, no lazy loading by magic, no generated SQL: what you write is what runs, which makes it popular for **complex, legacy or hand-tuned SQL** (banks, reports). With `mybatis-spring-boot-starter` you declare a **mapper interface**; each method is bound to a SQL statement (annotations for short queries, XML for long ones). Spring injects the mapper like any bean, and MyBatis joins the current Spring transaction.

**Example:**

```java
@Mapper
public interface OrderMapper {
    @Select("SELECT id, status, total FROM orders WHERE id = #{id}")
    Optional<Order> findById(long id);

    @Insert("INSERT INTO orders(customer_id, status, total) VALUES (#{customerId}, #{status}, #{total})")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    int insert(Order order);
}
```

```yaml
mybatis.configuration.map-underscore-to-camel-case: true   # customer_id -> customerId
mybatis.mapper-locations: classpath:mappers/*.xml
```

**Why it's a trap:** `#{x}` is a bound **parameter** (safe); `${x}` is **text concatenation** (SQL injection), only acceptable for a whitelisted column name or table name. Mapping `snake_case` columns without the camel-case setting gives silent `null` fields.

#### Q51. 🟡 How do MyBatis dynamic SQL, result mappings and transactions work? {#mybatis-dynamic-sql-result-mapping}
For long SQL, use an **XML mapper** next to the interface. **Dynamic SQL** (`<if>`, `<where>`, `<foreach>`, `<set>`) builds the statement from the parameters: optional filters without string concatenation. **`<resultMap>`** maps joins to nested objects (`<association>` = one, `<collection>` = many). **Transactions** are Spring's: `@Transactional` on your service is enough, all mapper calls in the method share one connection. Batch writes use `SqlSessionTemplate`/`ExecutorType.BATCH` or a `<foreach>` multi-row insert.

**Example:**

```xml
<mapper namespace="com.shop.OrderMapper">
  <select id="search" resultMap="orderWithLines">
    SELECT o.id, o.status, l.id AS line_id, l.sku
    FROM orders o LEFT JOIN order_lines l ON l.order_id = o.id
    <where>
      <if test="status != null">o.status = #{status}</if>
      <if test="ids != null and !ids.isEmpty()">
        AND o.id IN <foreach item="i" collection="ids" open="(" separator="," close=")">#{i}</foreach>
      </if>
    </where>
  </select>
  <resultMap id="orderWithLines" type="Order">
    <id property="id" column="id"/><result property="status" column="status"/>
    <collection property="lines" ofType="OrderLine"><id property="id" column="line_id"/><result property="sku" column="sku"/></collection>
  </resultMap>
</mapper>
```

**Why it's a trap:** MyBatis has no caching of entities by default, so repeated reads hit the DB; a `<foreach>` with 50,000 ids exceeds the driver's parameter limit (Oracle: 1,000 in an `IN`), so chunk the list. The N+1 problem exists here too if you use nested `select=` mappings instead of a join.

#### Q52. 🟢 JDBC, JPA or MyBatis: how do you choose? {#jdbc-vs-jpa-vs-mybatis-choose}
It depends on how much SQL control you need and how object-shaped your data is. Often **a mix**: JPA for writes of aggregates, SQL (JdbcClient/MyBatis) for reports, in the same transaction manager.

| | Spring `JdbcTemplate`/`JdbcClient` | Spring Data JPA (Hibernate) | MyBatis |
|---|---|---|---|
| You write | SQL + row mapping | entities, sometimes JPQL | SQL (XML/annotations), mapping config |
| Sweet spot | simple queries, batch, reports | CRUD on object graphs, fast development | complex/legacy SQL, DBA-owned queries |
| Magic | none | dirty checking, lazy loading, cache | little |
| Main risk | boilerplate mapping | N+1, lazy exceptions, surprising SQL | verbose, manual relations |
| Schema coupling | explicit | mapping annotations | explicit |

**Example:** an order-management app: `OrderRepository extends JpaRepository` for create/update, a `JdbcClient` query for the monthly sales report joining six tables, and `@Transactional` on the service covering both because they share one `DataSource`.

**Why it's a trap:** answering "JPA is always better" or "ORMs are evil". Say what you optimise for (speed of development vs control of SQL), the team's SQL skills, and the existing schema.

### AOP, proxies and transactions

#### Q53. 🟡 What is AOP, what is it used for in real life, and why does Spring use proxies? {#aop-what-is-it-around-proxies}
**Answer:** **Aspect-Oriented Programming** separates cross-cutting concerns (logging, transactions, security, caching, metrics, retries) from business code. Vocabulary: **aspect** (the module), **advice** (the code: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, **`@Around`**), **pointcut** (which methods), **join point** (a method execution in Spring). `@Around` is the most powerful: it wraps the call, receives a `ProceedingJoinPoint`, and decides whether/when to call `proceed()`, can alter arguments and result, measure time, or catch exceptions. Spring implements AOP at runtime with **proxies** (JDK interface proxy or CGLIB subclass) around the bean, so callers go through the proxy; that's simple and needs no bytecode weaving at build time, but it only intercepts calls coming **from outside** the bean (self-invocation and `private`/`final` methods are not advised).

#### Q54. 🟡 What's the practical difference between JDK dynamic proxies and CGLIB proxies in Spring AOP, and why does it matter? {#practical-jdk-dynamic-proxies-cglib}
**Answer:** Spring uses JDK dynamic proxies (interface-based) when the target bean implements at
least one interface, and CGLIB (subclass-based bytecode generation) when it doesn't, or when
explicitly configured to always use CGLIB. The practical trap: a JDK dynamic proxy can only
intercept calls made *through the interface type* — if you inject the concrete class and call a
method not on the interface, or self-invoke (Q56), it's bypassed. CGLIB subclasses the target
class, so `final` classes or `final` methods can't be proxied by CGLIB at all — silently
skipping the intended AOP advice (transactions, security, caching) rather than erroring, which
is why `final` on a Spring-managed class or its methods is a real footgun, not just a style
preference.

**Example:**

```java
@Service
public final class PricingService { // final class — CGLIB cannot subclass this
    @Transactional
    public void applyDiscount(Order order) {
        order.applyDiscount();
        repository.save(order);
    }
}
// PricingService implements no interface, so Spring needs CGLIB — but CGLIB can't
// subclass a final class, so the proxy is never created and @Transactional silently
// never runs. No startup error; the annotation is simply inert.
```

**Why it's a trap:** the failure mode is identical to Q56/Q55 (silent no-op, no error anywhere),
but the root cause here is a class modifier that has nothing to do with the transaction code
itself — a `final` added for unrelated "good practice" reasons quietly disables AOP.

#### Q55. 🟡 Since `@Transactional` relies on the Proxy pattern, what does that tell you about calling it on a private method? {#since-transactional-relies-proxy-pattern}
**Answer:** A private method can't be proxied the way a public method can — the dynamic proxy
overrides/wraps the method from *outside* the class, and a private method isn't visible outside
the class to override in the first place. So `@Transactional` on a private method has the same
practical failure mode as self-invocation (Q56): it's silently ignored, no transaction ever
starts, and nothing tells you at compile time or even at startup.

**Example:**

```java
@Service
public class OrderService {
    @Transactional
    private void archive(Order order) { // a proxy can never override a private method
        repository.markArchived(order); // this annotation has zero effect
    }

    public void run(Order order) {
        archive(order); // same silent no-op as self-invocation — no error anywhere
    }
}
```

**Why it's a trap:** it's easy to assume "the annotation is on the method, so it must apply" —
Spring never validates this at startup, so a `@Transactional private` method is a landmine that
looks completely correct in code review.

#### Q56. 🟡 Can you call a `@Transactional` method from another method in the same class? {#call-transactional-method-another-method}
**Answer:** No — or rather, it silently doesn't work as expected. Spring implements
`@Transactional` via a proxy wrapped around the bean; a call from *outside* the class goes
through that proxy and the transaction logic runs, but a call from *within* the same class
(self-invocation) bypasses the proxy entirely, calling the real method directly, so no
transaction actually starts — with no error to tell you. Fixes: move the method to another
bean, inject the `ApplicationContext`-managed proxy of the same bean into itself
(self-injection), or fall back to AspectJ compile-time/load-time weaving, which doesn't rely on
runtime proxying and so isn't subject to this limitation.

**Example:**

```java
@Service
public class OrderService {
    public void placeOrder(Order order) {
        save(order); // self-invocation — this is a plain `this.save(...)` call,
                      // it never goes through the transactional proxy
    }

    @Transactional
    public void save(Order order) {
        repository.save(order); // no transaction is actually started here
    }
}
```

**Why it's a trap:** the code compiles, runs, and "looks" transactional — nothing throws. The
bug only surfaces the day something inside `save` fails partway through and a partial write
isn't rolled back, in production, under conditions a happy-path manual test never exercised.

#### Q57. 🟡 How do `@Transactional` propagation and rollback rules interact, and what does `readOnly = true` really do? {#transactional-propagation-rollback-rules-interact}
**Answer:** The default propagation, `REQUIRED`, means "join the caller's transaction if one
exists, otherwise start one" — so the outer and inner methods share **one** physical transaction
and one commit/rollback decision. That has a sharp consequence: when the inner `@Transactional`
method (called through a proxy, so not a self-invocation, Q56) throws a runtime exception, the
proxy marks the shared transaction **rollback-only** *before* the exception even reaches the
caller. If the outer method catches that exception and carries on, nothing is undone right
away — but at commit time the transaction manager sees the rollback-only flag and throws
`UnexpectedRollbackException: Transaction silently rolled back because it has been marked as
rollback-only`, and *all* the outer work is lost. `REQUIRES_NEW` suspends the outer transaction
and starts an independent one (a second connection from the pool), so the inner work commits or
rolls back on its own — the right tool for audit/outbox-style records that must survive an outer
failure, at the cost of holding two connections at once (a pool-exhaustion risk, see S7).
`NESTED` uses savepoints and only works with JDBC transaction managers, not with JPA in
general. Rollback rules are a separate axis: only unchecked exceptions and `Error` trigger
rollback by default (see the cheat-sheet), so add `rollbackFor` for checked ones. Finally,
`readOnly = true` is a **hint**, not a guard: Spring/Hibernate use it to skip dirty checking
(flush mode `MANUAL`), some drivers set the connection read-only, and routing data sources can
send it to a replica — but whether a stray `UPDATE` is actually rejected depends on the driver
and database, so never rely on it as a security boundary.

**Example:**

```java
@Service
class OrderService {
    private final OrderRepository orders;
    private final AuditService audit;              // a different bean -> goes through the proxy

    @Transactional
    public void place(Order o) {
        orders.save(o);
        try {
            audit.record(o);                        // throws -> tx is marked rollback-only NOW
        } catch (RuntimeException e) {
            log.warn("audit failed, continuing", e); // swallowed...
        }
    }                                                // ...commit -> UnexpectedRollbackException,
}                                                    // the order is rolled back too

@Service
class AuditService {
    @Transactional                                   // REQUIRED: joins the caller's transaction
    public void record(Order o) { /* throws IllegalStateException */ }

    // Fix if the audit must be independent of the caller's outcome:
    // @Transactional(propagation = Propagation.REQUIRES_NEW)
}
```

**Why it's a trap:** "I caught the exception, so the transaction is fine" is the intuitive —
and wrong — belief. The failure also appears *far* from the cause (at the outer method's
closing brace), and `REQUIRES_NEW` looks like a free fix while quietly doubling connection use.

#### Q58. 🟡 "My `@Transactional` doesn't work" — what are the usual causes, in the order you check them? {#transactional-doesn-usual-causes-order}
**Answer:** Spring implements `@Transactional` with a proxy around the bean, so nearly every failure is "the call never went
through the proxy" or "the proxy did not do what you assumed". Checklist: (1) **Self-invocation**: `this.save()` from another
method of the same class bypasses the proxy, so no transaction starts (see [Spring Q56](spring-architecture.md#call-transactional-method-another-method)); move the
method to another bean, or inject the bean into itself/use `TransactionTemplate`. (2) **Visibility and `final`**: with CGLIB
the method must be `public` (or at least not `private`; private is silently ignored, see
[Spring Q55](spring-architecture.md#since-transactional-relies-proxy-pattern)) and not `final`/`static`. (3) **Not a Spring bean**: `new OrderService()` has no proxy;
the class needs to be component-scanned and injected. (4) **Rollback rules**: by default only unchecked exceptions
(`RuntimeException`, `Error`) roll back; a checked exception commits, so use `rollbackFor = Exception.class`; and if you
catch the exception inside the method, the proxy never sees it and commits (see [Spring Q57](spring-architecture.md#transactional-propagation-rollback-rules-interact)).
(5) **Propagation**: `REQUIRED` joins the caller's transaction, so an inner failure marks the *whole* transaction
rollback-only (`UnexpectedRollbackException` at commit), while `REQUIRES_NEW` suspends it and commits independently, with
its own connection. (6) **Wrong `@Transactional`**: the `jakarta.transaction` one has different defaults, and the right
annotation must be on the *implementation* or a CGLIB-proxied class, not only on an interface method with a JDK proxy.
(7) **Threads and async**: the transaction is bound to the current thread (`ThreadLocal`), so work in `@Async`, a
`CompletableFuture` or a parallel stream runs outside it. (8) **Multiple transaction managers / no manager** on the
datasource used, and `readOnly = true` writes that are silently ignored by some drivers. Debug quickly with
`logging.level.org.springframework.transaction.interceptor=TRACE` or `TransactionSynchronizationManager.isActualTransactionActive()`.

**Example:**

```java
@Service
class BookingService {
    @Transactional
    public void bookAndNotify(Booking b) {
        save(b);              // self-invocation: save()'s own @Transactional is ignored, but we are already in one
        notify(b);            // if notify() throws a checked IOException -> COMMITS (default rule)
    }
    @Transactional(rollbackFor = Exception.class)   // fix: checked exceptions roll back too
    public void bookSafely(Booking b) throws IOException { save(b); notify(b); }
}
// Cheap self-invocation fix:
@Service class Audit { @Transactional(propagation = REQUIRES_NEW) public void log(Event e) { ... } }
// BookingService injects Audit and calls audit.log(e): goes through the proxy, new transaction.
```

**Why it's a trap:** the code compiles, the tests with an in-memory happy path pass, and the failure (half-saved data, no
rollback) only shows up on an error path in production. Write a test that forces an exception and asserts nothing was
persisted (see [Spring Q85](spring-architecture.md#test-transaction-rolls-back) for how).

### Caching

#### Q59. 🟢 How does Spring's cache abstraction work, and how do you plug in Redis? {#spring-cache-abstraction-redis}
Add `@EnableCaching`, then annotate methods: **`@Cacheable`** (return the cached value if present, else run the method and store the result), **`@CachePut`** (always run and update), **`@CacheEvict`** (remove). The cache key comes from the arguments (or a SpEL `key`). It's a **proxy** (self-invocation doesn't work, like `@Transactional`). The default store is an in-JVM `ConcurrentHashMap` (no expiry!); for several instances use **Redis** (`spring-boot-starter-data-redis` + `spring.cache.type=redis`) with a **TTL**.

**Example:**

```java
@Service
class ProductService {
    @Cacheable(cacheNames = "products", key = "#sku", unless = "#result == null")
    Product find(String sku) { return repo.findBySku(sku).orElse(null); }   // runs only on a miss

    @CacheEvict(cacheNames = "products", key = "#p.sku")
    void update(Product p) { repo.save(p); }
}
```

```yaml
spring.cache.type: redis
spring.cache.redis.time-to-live: 10m
```

**Why it's a trap:** no TTL = stale data forever; caching per-user data under a shared key leaks it across users; and the cache stampede when a hot key expires. See [Q60](#trap-cacheable-returning-mutable-object) and [Caching & Redis](caching-redis.md).

#### Q60. 🟡 What's the trap with `@Cacheable` returning a mutable object? {#trap-cacheable-returning-mutable-object}
**Answer:** `@Cacheable` stores whatever reference the method returns; if that's a mutable
object (a `List`, a mutable entity/DTO) and a caller mutates it, every subsequent cache hit
hands out that same corrupted object — the cache doesn't clone on read, so "reading from the
cache" and "getting your own private copy" are not the same thing unless the cached type is
immutable or the cache provider is configured to serialize/deserialize on access.

**Example:**

```java
@Cacheable("productLists")
public List<Product> findByCategory(String category) {
    return new ArrayList<>(repository.findByCategory(category));
}

List<Product> products = productService.findByCategory("books");
products.add(new Product("injected")); // mutates the cached list in place!

// Every later call to findByCategory("books") now returns the polluted list —
// including the injected product — even though nothing was ever persisted.
```

**Why it's a trap:** it doesn't fail where the mutation happens — it fails somewhere else
entirely, on a later, unrelated call that just happened to read the same cache key, which makes
it look like a data-corruption bug in a completely different code path rather than a caching
contract violation at the source.

## Part 4. Security

Spring Security step by step: filter chain, users, JWT, method security, CSRF and CORS, testing.

### Spring Security step by step

#### Q61. 🟢 How do you set up Spring Security for the first time: what does `SecurityFilterChain` do? {#security-filter-chain-basics}
Adding `spring-boot-starter-security` **locks everything** (HTTP Basic/form login, a random password in the log). Spring Security is a **chain of servlet filters** in front of your controllers: each request goes through them (CSRF, authentication, authorization...) and is rejected with `401` (who are you?) or `403` (not allowed) *before* any controller runs. You configure it by declaring a **`SecurityFilterChain` bean**: which URLs are public, which need a role, how users authenticate (session, JWT), CSRF, CORS. Rules are evaluated **in order, first match wins**; finish with `anyRequest().authenticated()` (deny by default).

**Example:**

```java
@Configuration
@EnableWebSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                              // stateless API, no cookie session (see CSRF Q)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health", "/api/public/**").permitAll()
                .requestMatchers(HttpMethod.DELETE, "/api/orders/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .build();
    }
}
```

**Why it's a trap:** `WebSecurityConfigurerAdapter` and `antMatchers` are **removed** (Spring Security 6): old tutorials won't compile. And a broad `permitAll()` placed before a specific rule shadows it (first match wins).

#### Q62. 🟢 How do users and passwords work in Spring Security (`UserDetailsService`, `PasswordEncoder`)? {#user-details-password-encoder}
**Authentication** = proving identity. Spring Security's `AuthenticationManager` delegates to providers; the common one loads a user through a **`UserDetailsService`** (username → `UserDetails` with hashed password and authorities) and checks the submitted password with a **`PasswordEncoder`**. Store only **adaptive hashes** (`BCryptPasswordEncoder`, or `DelegatingPasswordEncoder` / Argon2 which prefix the algorithm so you can migrate), never plain text, never plain SHA. Authorities: `ROLE_ADMIN` prefix is added by `hasRole("ADMIN")`.

**Example:**

```java
@Bean PasswordEncoder passwordEncoder() { return PasswordEncoderFactories.createDelegatingPasswordEncoder(); }

@Service
class DbUserDetailsService implements UserDetailsService {
    private final UserRepository users;
    DbUserDetailsService(UserRepository users) { this.users = users; }

    public UserDetails loadUserByUsername(String email) {
        AppUser u = users.findByEmail(email).orElseThrow(() -> new UsernameNotFoundException(email));
        return User.withUsername(u.getEmail()).password(u.getPasswordHash())      // "{bcrypt}$2a$10$..."
                   .roles(u.getRoles().toArray(String[]::new)).build();
    }
}
// registration: user.setPasswordHash(passwordEncoder.encode(rawPassword));
```

**Why it's a trap:** returning a different message for "unknown user" vs "wrong password" enables user enumeration; and the hash must be computed on registration with the **same** encoder bean. Details in [Security Q2](security.md#passwords-stored).

#### Q63. 🟡 How do you protect an API with JWT in Spring Boot (resource server) and how is the token issued? {#jwt-resource-server-spring}
A **JWT** is a signed token (`header.payload.signature`) that carries the user id and roles; the API checks the **signature and claims** on every request and does **no session lookup**, which suits stateless services. With `spring-boot-starter-oauth2-resource-server` you only point to the issuer: Spring downloads the public keys (JWKS) and validates signature, `exp`, `iss` for you. The token is **issued by an authorization server** (Keycloak, Auth0, Entra ID, or Spring Authorization Server), not by every API. Map the token's claims to Spring authorities with a converter.

**Example:**

```yaml
spring.security.oauth2.resourceserver.jwt.issuer-uri: https://sso.example.com/realms/shop   # keys discovered from here
```

```java
@Bean
JwtAuthenticationConverter jwtAuthConverter() {
    var gr = new JwtGrantedAuthoritiesConverter();
    gr.setAuthoritiesClaimName("roles");  gr.setAuthorityPrefix("ROLE_");
    var c = new JwtAuthenticationConverter(); c.setJwtGrantedAuthoritiesConverter(gr); return c;
}
// in a controller: @GetMapping("/me") String me(@AuthenticationPrincipal Jwt jwt) { return jwt.getSubject(); }
```

Client sends `Authorization: Bearer <token>`. Expired/invalid → `401`; valid but missing role → `403`.

**Why it's a trap:** hand-rolling "decode the token and trust the payload" without checking signature, `exp`, `iss` and `aud`; putting secrets in the payload (it is only base64); and long-lived tokens that cannot be revoked. See [Security Q10 and Q11](security.md#exactly-validate-jwt-before-trusting).

#### Q64. 🟡 How does method security (`@PreAuthorize`) work, and how is it different from URL rules? {#method-security-preauthorize}
URL rules protect **paths**; method security protects **business operations**, wherever they are called from (controller, scheduler, message listener). Enable with `@EnableMethodSecurity`, then annotate service methods: `@PreAuthorize("hasRole('ADMIN')")`, or with **SpEL** on arguments and the principal to enforce **ownership** (a user may read only their own orders). It's AOP, so all proxy limits apply (self-invocation, `private`, `final`). Decision between URL and method level: [Q66](#authorization-live-url-rules-method).

**Example:**

```java
@Configuration @EnableMethodSecurity class MethodSecurityConfig {}

@Service
class OrderService {
    @PreAuthorize("hasRole('ADMIN') or #customerId == authentication.name")
    List<Order> ordersOf(String customerId) { ... }

    @PostAuthorize("returnObject.ownerId == authentication.name or hasRole('ADMIN')")   // check after loading
    Order find(long id) { ... }
}
```

**Why it's a trap:** checking the role but not the **owner** gives IDOR: user A reads `/orders/42` that belongs to B just by changing the id ([Security Q12](security.md#idor-broken-object-level-authorization)).

#### Q65. 🟡 How do CSRF and CORS work with Spring Security, and when do you disable CSRF? {#csrf-cors-spring-security}
**CSRF**: a malicious site makes the victim's browser send a request to your site **with the browser's cookies**. It matters only when authentication is a **cookie/session**. Spring Security enables CSRF protection by default (token that must be sent in a header/form on `POST/PUT/DELETE`). For a **stateless API with `Authorization: Bearer` header** (not auto-sent by browsers) you can disable it. **CORS** is a browser rule about *which origins may read your responses*; with Spring Security the CORS configuration must be applied **in the security chain** (`http.cors(...)`), otherwise the preflight `OPTIONS` is rejected with 401 before MVC sees it.

**Example:**

```java
http.cors(c -> c.configurationSource(req -> {
        var cfg = new CorsConfiguration();
        cfg.setAllowedOrigins(List.of("https://app.shop.com"));     // explicit list, no "*" with credentials
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        cfg.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        return cfg; }))
    .csrf(csrf -> csrf.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()));   // SPA + session cookie case
```

**Why it's a trap:** disabling CSRF on an app that uses **session cookies** is a vulnerability; "CORS error" is not a server crash, it's the browser hiding a response. See [Q33](#configure-cors-correctly-trap-combining) and [Security Q7](security.md#csrf-need-csrf-protection).

#### Q66. 🔴 Should authorization live in URL rules, in method security, or both? {#authorization-live-url-rules-method}
Both, because they defend against different mistakes. URL rules in the
`SecurityFilterChain` (`authorizeHttpRequests`) are coarse, centralized and evaluated *before*
any controller runs: "everything under `/admin/**` needs `ROLE_ADMIN`", "`/actuator/**` is
internal only". Their weakness is that they are keyed on paths, so a new endpoint under an
unexpected path, a path-normalization quirk (trailing slash, encoded characters), or the same
service reached through a different entry point (a message listener, a scheduled job, another
controller) is unprotected. Rules are evaluated **in order, first match wins**, so a broad
`permitAll()` above a specific rule silently wins — and `anyRequest().authenticated()` (or
`denyAll()`) must be last, making "deny by default" the baseline. Method security
(`@EnableMethodSecurity`, `@PreAuthorize`) puts the rule next to the code it protects and can
express **business-level** decisions that URLs can't: "only the owner of the order, or a
support agent, may read it" (`@PreAuthorize("@orderAccess.canRead(#id, authentication)")`,
`@PostAuthorize` on the returned object). That last category — **object-level authorization** —
is the OWASP #1 issue (broken access control / IDOR), and it *cannot* be done with URL rules:
`GET /orders/123` and `GET /orders/124` are the same path. Method security is implemented with
AOP proxies, so the limitations from Q56/Q55/Q54 apply: a `@PreAuthorize` on a method called from
within the same class, or on a `private` method, is silently not enforced — the classic reason a
security test passes in isolation and the hole exists in production. My default: URL rules for
coarse, deny-by-default perimeter rules; `@PreAuthorize` on the *service* layer (where every
entry point converges) for role and ownership checks; and a test per protected use case that
proves the negative case (a wrong user gets a 403/404).

**Example:**

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/**").denyAll()               // specific rules first
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())                           // deny-by-default LAST
        .build();
}

@Service
class OrderService {
    @PreAuthorize("hasRole('SUPPORT') or @orderAccess.isOwner(#id, authentication)")
    Order read(long id) { return orders.findById(id).orElseThrow(); }  // GET /orders/123 vs /124: same URL
}
// @EnableMethodSecurity on a @Configuration class turns this on.
```

#### Q67. 🟡 How do you test secured endpoints (`@WithMockUser`, JWT post-processor)? {#testing-spring-security}
In a `@WebMvcTest`, the security filter chain is active, so a request without credentials gets `401`. Use **spring-security-test**: `@WithMockUser(roles = "ADMIN")` injects a fake authenticated user; `jwt()` post-processor simulates a JWT resource-server principal; `csrf()` adds a valid CSRF token for form/session apps. Test three cases for each endpoint: **anonymous (401)**, **authenticated without the right role (403)**, **allowed (200)**, plus the **ownership** case.

**Example:**

```java
@WebMvcTest(OrderController.class) @Import(SecurityConfig.class)
class OrderControllerSecurityTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test void anonymous_is_401() throws Exception { mvc.perform(get("/api/orders/1")).andExpect(status().isUnauthorized()); }

    @Test @WithMockUser(roles = "USER")
    void user_cannot_delete() throws Exception { mvc.perform(delete("/api/orders/1")).andExpect(status().isForbidden()); }

    @Test void jwt_with_scope() throws Exception {
        mvc.perform(get("/api/orders/1").with(jwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN"))))
           .andExpect(status().isOk());
    }
}
```

**Why it's a trap:** importing your real `SecurityConfig` matters: without it the slice test uses the default config and passes for the wrong reason; and a suite with only happy-path tests never notices a rule that became `permitAll`.

## Part 5. Testing Spring applications

Which test annotation to pick so tests stay fast and meaningful.

### Strategy and unit testing

#### Q68. 🟢 What is the test pyramid, and is it still the right shape? {#test-pyramid-right-shape}
**Answer:** The pyramid says: many fast, isolated unit tests at the base, fewer integration tests in the middle,
and a handful of slow end-to-end tests at the top. The reasoning is cost and feedback speed: a unit test runs in
milliseconds and points at one class, while an end-to-end test takes seconds to minutes, needs a full environment,
and when it fails it tells you "something is broken somewhere". The shape is a guideline, not a law. For a typical
CRUD-heavy Spring service, most bugs live in the SQL, the mapping and the wiring, not in the business logic, so a
"testing trophy" with a thicker integration layer (real database through Testcontainers, real HTTP through MockMvc)
often catches more for the same effort. The constant across both shapes: keep end-to-end tests few and focused on
critical user journeys.

**Example:**

```text
            /\        E2E: login → checkout → payment (5–20 tests, minutes)
           /  \
          /----\      Integration: repository + real Postgres, controller + MockMvc (hundreds, seconds)
         /      \
        /--------\    Unit: pricing rules, validators, mappers (thousands, milliseconds)
```

#### Q69. 🟢 Unit, integration, end-to-end — where do you draw the boundaries? {#unit-integration-end-end-draw}
**Answer:** Draw them by what is real and what is replaced, not by the tool. A **unit test** exercises one unit of
behaviour (often one class, sometimes a small cluster) with every I/O dependency replaced: no network, no database,
no file system, no clock. An **integration test** puts at least one real external piece in the loop: a real
database, a real broker, the real Spring context, or real HTTP serialization. An **end-to-end test** drives the
deployed system the way a user or client would, through its public interface, with everything real. The useful
question for each test: "if this fails, how many places could the bug be?" The answer should grow as you go up.

#### Q70. 🟢 Mock, stub, fake, spy — what is the difference, and when do you use each? {#mock-stub-fake-spy-each}
**Answer:** A **stub** returns canned answers so the code under test can run (`when(repo.findById(1)).thenReturn(...)`);
you don't assert on it. A **mock** is set up with expectations and you **verify interactions** with it
(`verify(mailer).send(...)`); use it when the interaction *is* the behaviour, such as "an email is sent". A **fake** is
a working lightweight implementation (an in-memory repository, a fake clock); it gives realistic behaviour without
infrastructure. A **spy** wraps a real object and records calls, letting you override some methods. Rule of thumb:
prefer real objects, then fakes, then stubs; use mocks only for outgoing commands whose side effect you must check.

**Example:**

```java
// Stub: provides data
when(rates.rateFor("EUR")).thenReturn(new BigDecimal("1.08"));
// Mock: verifies an outgoing command
verify(notifier).orderConfirmed(orderId);
// Fake: a working in-memory implementation
class InMemoryOrderRepository implements OrderRepository {
    private final Map<OrderId, Order> store = new HashMap<>();
    public void save(Order o) { store.put(o.id(), o); }
    public Optional<Order> findById(OrderId id) { return Optional.ofNullable(store.get(id)); }
}
```

#### Q71. 🟢 What makes a unit test good? {#unit-test-good}
**Answer:** It tests **one behaviour**, through the public API, and its name says which (`rejectsOrderWhenStockIsEmpty`,
not `testProcess2`). It follows **Arrange–Act–Assert** with a visible separation. It is **F.I.R.S.T.**: fast,
independent (no order dependency, no shared mutable state), repeatable (no clock, randomness or network), self-validating
(asserts, no reading logs), and timely (written with the code). And it fails for one reason: when it goes red, the
name plus the assertion message tell you what broke without opening a debugger.

**Example:**

```java
@Test
void appliesTenPercentDiscountAboveThreshold() {
    var order = anOrder().withTotal("120.00").build();      // Arrange

    var price = pricing.finalPrice(order);                   // Act

    assertThat(price).isEqualByComparingTo("108.00");        // Assert
}
```

#### Q72. 🟢 Which JUnit 5 features do you rely on beyond `@Test`? {#junit-5-features-rely-beyond}
**Answer:** `@ParameterizedTest` with `@CsvSource`/`@MethodSource` to cover a table of cases without copy-pasted tests;
`@Nested` classes to group cases by context ("when the cart is empty"); `@DisplayName` for readable reports;
`assertThrows`/`assertAll` for exceptions and grouped assertions; extensions (`@ExtendWith`) for Mockito, Spring
and Testcontainers; and `@Tag` to split fast and slow suites in the build. Most teams pair JUnit with **AssertJ** for
fluent, well-reported assertions (`assertThat(list).extracting(Order::status).containsOnly(PAID)`).

**Example:**

```java
@ParameterizedTest
@CsvSource({ "99.99, 0", "100.00, 10", "500.00, 50" })
void discountByTotal(BigDecimal total, BigDecimal expectedDiscount) {
    assertThat(pricing.discount(total)).isEqualByComparingTo(expectedDiscount);
}
```

#### Q73. 🟢 How do you use Mockito well, and what should you never mock? {#mockito-well-never-mock}
**Answer:** Use `@ExtendWith(MockitoExtension.class)` with `@Mock`/`@InjectMocks`, stub only what the test needs
(strict stubs flag unused stubbing), and use `ArgumentCaptor` when you must inspect what was passed. Don't mock:
**value objects and DTOs** (just build them), **the class under test**, **types you don't own** (mocking
`RestTemplate` or `JdbcTemplate` encodes your assumptions about a library; wrap it behind your own port and mock
that, or test the adapter against the real thing), and **everything by default**. A test where the setup is twenty
`when(...)` lines and the assertion is `verify(...)` is usually testing the implementation, not the behaviour.

**Example:**

```java
@Test
void publishesEventWithOrderTotal() {
    service.confirm(orderId);

    var captor = ArgumentCaptor.forClass(OrderConfirmed.class);
    verify(events).publish(captor.capture());
    assertThat(captor.getValue().total()).isEqualByComparingTo("108.00");
}
```

### Test slices and integration tests

#### Q74. 🟢 `@SpringBootTest` or a test slice: which do you choose? {#springboottest-vs-test-slices}
**`@SpringBootTest`** starts the **whole** application context (slow: seconds), the right tool for an end-to-end check with real wiring. **Slices** start only one layer with a minimal config: **`@WebMvcTest`** (controllers, JSON, validation, security), **`@DataJpaTest`** (entities and repositories on a real/embedded DB, rolled back after each test), **`@JsonTest`**, **`@RestClientTest`**. Pyramid: mostly **plain unit tests** (no Spring, constructor injection makes it trivial), a few **slices**, a handful of **`@SpringBootTest`** per critical flow. Spring caches contexts between tests with the same configuration, so avoid `@MockitoBean`/`@DirtiesContext` variations that force a new context each time.

**Example:**

```java
class PriceCalculatorTest {                                   // no Spring: milliseconds
    @Test void applies_vat() { assertEquals(new BigDecimal("120.00"), new PriceCalculator(new BigDecimal("0.20")).gross(new BigDecimal("100"))); }
}
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)  // full app, real HTTP
class CheckoutFlowIT { @Autowired TestRestTemplate rest; /* POST /orders -> GET /orders/{id} */ }
```

**Why it's a trap:** annotating every test `@SpringBootTest` gives a 25-minute suite nobody runs (see [Spring S23](spring-architecture.md#backend-test-suite-takes-25)).

#### Q75. 🟢 How do you test a controller with `@WebMvcTest`, `MockMvc` and `@MockitoBean`? {#webmvctest-mockmvc-mockitobean}
`@WebMvcTest(OrderController.class)` loads only MVC components (controller, advice, filters, Jackson), **not** services or repositories. You provide fake collaborators with **`@MockitoBean`** (Spring Framework 6.2 / Boot 3.4+; it replaces `@MockBean`) and call the endpoint with **`MockMvc`** without starting a server. You check status, headers, JSON (`jsonPath`), validation errors and the exception mapping from your `@ControllerAdvice`.

**Example:**

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test void returns_404_when_unknown() throws Exception {
        when(service.find(42)).thenReturn(Optional.empty());
        mvc.perform(get("/api/orders/42")).andExpect(status().isNotFound());
    }

    @Test void rejects_empty_order() throws Exception {
        mvc.perform(post("/api/orders").contentType(APPLICATION_JSON).content("{\"customerId\":1,\"lines\":[]}"))
           .andExpect(status().isBadRequest())
           .andExpect(jsonPath("$.title").value("Validation failed"));
    }
}
```

**Why it's a trap:** a mock returning `null` by default hides a missing stub (NullPointerException in the controller, not in the test); and `MockMvc` doesn't run the real servlet container: Tomcat-specific behaviour (max upload size, real filters ordering) needs `@SpringBootTest(RANDOM_PORT)`.

#### Q76. 🟡 How do you test repositories with `@DataJpaTest` and Testcontainers (`@ServiceConnection`)? {#datajpatest-testcontainers-serviceconnection}
`@DataJpaTest` loads only JPA (entities, repositories, Flyway), wraps each test in a **transaction rolled back** at the end. By default it replaces your DB with H2, which is a trap: H2 isn't PostgreSQL (different SQL, types, locking), so "green" tests can hide production failures. Instead run the **real database in Docker** with **Testcontainers** and, since Boot 3.1, **`@ServiceConnection`** wires the datasource automatically (no `@DynamicPropertySource`). Tell the slice not to swap the DB: `@AutoConfigureTestDatabase(replace = NONE)`.

**Example:**

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class OrderRepositoryTest {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired OrderRepository repo;

    @Test void finds_by_status() {
        repo.save(new Order(Status.NEW));
        assertThat(repo.findByStatus(Status.NEW)).hasSize(1);
    }
}
```

**Why it's a trap:** H2 passes on `LIMIT`/JSON/`ON CONFLICT` queries that fail on PostgreSQL (see [Spring S25](spring-architecture.md#all-tests-green-but-query)); and a rolled-back test never exercises the real **commit** (constraints deferred to commit, `@TransactionalEventListener`), so add a few tests without the wrapping transaction.

### Testing traps

#### Q77. 🟡 Why not use H2 for repository tests? {#h2-repository-tests}
**Answer:** Because H2 is a different database. Its SQL dialect, type system, locking and constraint behaviour differ
from PostgreSQL's, even in "PostgreSQL mode". Queries using `jsonb`, `ON CONFLICT`, window functions, partial indexes,
`citext` or specific date arithmetic either fail on H2 or, worse, pass on H2 and fail in production. Flyway migrations
written for Postgres often don't run on H2 at all, so teams end up maintaining a second schema. Use
**Testcontainers** to run the real engine and version in a container; with a reused container and Spring's context
cache, the cost is a few seconds per suite.

**Example:**

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class OrderRepositoryTest {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16-alpine");
    // ...
}
```

**Why it's a trap:** H2 makes the suite green and fast, which looks like success. The bugs it hides are exactly the
database-specific ones that integration tests exist to catch.

#### Q78. 🟡 Why is a Spring test suite slow, and how do you make it fast again? {#spring-test-suite-slow-make}
**Answer:** The usual cause is **context churn**. Spring caches application contexts between test classes, keyed by
their configuration. Every distinct combination of `@MockitoBean` (formerly `@MockBean`), `@TestPropertySource`,
active profiles or `@DirtiesContext` creates a new context, and each one can take several seconds to start. Fixes:
use **slices** (`@WebMvcTest`, `@DataJpaTest`, `@JsonTest`) instead of `@SpringBootTest` everywhere; move the common
mocked beans into a shared base class or test configuration so classes share one cache key; remove
`@DirtiesContext` unless a test really corrupts the context; and run the plain unit tests outside Spring entirely.

**Example:**

```text
Spring test log:  "Storing ApplicationContext ... in cache"  x 37
37 contexts × ~6 s startup ≈ 4 minutes spent only booting Spring
After consolidating mocks into one base class: 4 contexts
```

**Why it's a trap:** each `@MockitoBean` looks harmless locally. The cost only shows when you count distinct contexts
across the whole suite.

#### Q79. 🟡 How do you test a Spring service that calls an external HTTP API? {#test-spring-service-calls-external}
**Answer:** Test at three levels, and never call the real third party from an automated test. (1) **Unit test with a mock of
the client interface**: the service depends on a small port (`PatientDirectory.find(id)`), so Mockito returns canned
results and failures; this covers your branching logic fast. (2) **Component test of the HTTP adapter** against a fake HTTP
server: **WireMock** (or MockWebServer, or `MockRestServiceServer` for `RestTemplate`/`RestClient`) lets you stub real
responses and assert on the *request* you sent (path, headers, auth, body) and on the behaviour for 404, 500, slow
responses, malformed JSON, and connection resets, which is where timeouts, retries and the circuit breaker are actually
verified. (3) **Contract test** (Spring Cloud Contract / Pact) so the stub cannot silently drift from the provider's real
API (see [Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)); optionally a few smoke tests against the provider's sandbox in a separate non-blocking
pipeline. Test what matters for resilience: the timeout actually fires, a retry happens only for idempotent calls and
stops after N attempts, the fallback returns the degraded response, and the error is mapped to your own exception rather
than leaking the vendor's.

**Example:**

```java
@SpringBootTest
@WireMockTest(httpPort = 8089)                       // starts WireMock for the test
class PatientDirectoryClientTest {
    @Autowired PatientDirectoryClient client;

    @Test void returnsPatient() {
        stubFor(get("/patients/42").willReturn(okJson("{\"id\":42,\"name\":\"Ada\"}")));
        assertThat(client.find(42).name()).isEqualTo("Ada");
        verify(getRequestedFor(urlEqualTo("/patients/42")).withHeader("Authorization", matching("Bearer .+")));
    }

    @Test void timesOutInsteadOfHanging() {
        stubFor(get("/patients/42").willReturn(ok().withFixedDelay(5_000)));   // slower than our 1 s timeout
        assertThrows(DirectoryUnavailableException.class, () -> client.find(42));
    }

    @Test void retriesTwiceOn503ThenFails() {
        stubFor(get("/patients/42").willReturn(serviceUnavailable()));
        assertThrows(DirectoryUnavailableException.class, () -> client.find(42));
        verify(3, getRequestedFor(urlEqualTo("/patients/42")));               // 1 call + 2 retries
    }
}
```

**Why it's a trap:** a Mockito mock of `RestTemplate` proves nothing about URLs, serialisation or timeouts: it tests that
you called a method you configured yourself. And stubs only returning `200` leave every failure path untested, which is
exactly where the external dependency hurts you (see also [Spring Q98](spring-architecture.md#circuit-breaker-pattern-service-need) on circuit breakers).

#### Q80. 🟡 What is over-mocking, and how do you recognise it? {#mocking-recognise}
**Answer:** Over-mocking is replacing so many collaborators that the test only checks "method A calls method B with
these arguments", which is a restatement of the implementation. Symptoms: refactoring without changing behaviour
breaks many tests; tests pass while the feature is broken because the mocks returned what the author assumed;
setup is longer than the test. Fix by testing at a slightly larger unit (a service plus its real domain objects, with
only I/O replaced), using fakes for repositories, and asserting on outcomes (returned value, saved state, published
event) rather than on call sequences.

**Why it's a trap:** high coverage and many green tests suggest safety, yet the suite can't catch an integration
mistake and actively resists refactoring, the opposite of what tests are for.

#### Q81. 🟡 How do you test code that depends on the current time? {#test-code-depends-current-time}
**Answer:** Never call `LocalDateTime.now()` or `Instant.now()` directly in business code. Inject a
`java.time.Clock` (a Spring bean in production, `Clock.fixed(...)` or a mutable test clock in tests) and call
`LocalDate.now(clock)`. The same applies to randomness (inject a `Supplier<UUID>` or `RandomGenerator`) and to
time zones (pass a `ZoneId` explicitly). For asynchronous waits, use Awaitility with a timeout instead of
`Thread.sleep`.

**Example:**

```java
class SubscriptionService {
    private final Clock clock;
    boolean isExpired(Subscription s) { return s.endsAt().isBefore(Instant.now(clock)); }
}

var clock = Clock.fixed(Instant.parse("2026-01-31T23:59:59Z"), ZoneOffset.UTC);
assertThat(new SubscriptionService(clock).isExpired(sub)).isFalse();
```

**Why it's a trap:** tests that use the real clock pass for months, then fail on 29 February, at midnight UTC, or
on the CI runner in another time zone.

#### Q82. 🟡 Is 80% code coverage a good target? {#80-code-coverage-good-target}
**Answer:** Coverage is a useful **floor signal** and a poor **target**. Line coverage only proves code was
executed, not that its result was checked: a test with no assertion still covers every line. Once coverage becomes
a goal, people write tests that execute code without verifying it (Goodhart's law). Use it to find untested
areas, especially in critical modules. To measure test *quality*, use **mutation testing** (PIT for Java,
Stryker for JS/TS): it changes the code (flips a `>` to `>=`, removes a call) and checks whether a test fails. A
surviving mutant is a behaviour no test checks.

**Example:**

```text
PIT report, PricingService:
  line coverage 96%   mutation score 61%
  SURVIVED: changed conditional boundary  total > 100  →  total >= 100
  => no test checks an order of exactly 100.00
```

**Why it's a trap:** a team proudly at 90% can still ship an off-by-one at a pricing boundary, because nothing
asserted on the boundary value.

#### Q83. 🟡 What makes tests flaky, and how do you deal with flaky tests as a team? {#tests-flaky-deal-flaky-tests}
**Answer:** Common causes: **time** (real clock, time zones, `Thread.sleep` for async work); **order dependency**
(shared static state, a database not cleaned between tests, test A creating data test B relies on); **concurrency**
(asserting before an async consumer has run); **external dependencies** (real network, third-party sandboxes);
and **resource limits** on CI (ports, slow containers, timeouts tuned on a fast laptop). Team process matters as much
as fixes: detect flakiness (rerun failures and track tests that pass on retry), **quarantine** a flaky test into a
non-blocking job with an owner and a deadline, fix the root cause, and never let "just rerun the build" become
normal.

**Example:**

```java
// ⛔ sleeps and hopes
Thread.sleep(2000);
assertThat(repo.findById(id)).isPresent();

// ✅ waits for the condition, fails with a clear timeout
await().atMost(Duration.ofSeconds(10))
       .untilAsserted(() -> assertThat(repo.findById(id)).isPresent());
```

**Why it's a trap:** automatic retries make the pipeline green but teach the team to ignore red, and real
intermittent production bugs (races) hide among the "known flaky" tests.

#### Q84. 🟡 What is the risk of putting `@Transactional` on integration tests? {#risk-putting-transactional-integration-tests}
**Answer:** Spring rolls back a `@Transactional` test at the end, which is convenient for cleanup but changes
behaviour. The test, the service and the repository share **one transaction**, so: lazy loading works in the test
even though it throws `LazyInitializationException` in production; constraints and triggers checked at commit
(deferred constraints) never fire; `@TransactionalEventListener(AFTER_COMMIT)` handlers never run; and a bug where the
service forgot `@Transactional` is masked because the test supplied one. For tests that exercise transaction
boundaries, don't annotate the test; clean up explicitly (truncate tables, or a fresh container schema per class).

**Why it's a trap:** the test passes precisely because it wraps the code in a transaction production doesn't have.

#### Q85. 🟡 How do you test that a transaction really rolls back? {#test-transaction-rolls-back}
**Answer:** You must assert on the *committed* state of the database after a failure, so the test must **not** run inside the
usual rollback-after-test transaction (see [Spring Q84](spring-architecture.md#risk-putting-transactional-integration-tests)): that wrapper makes everything look rolled back and also
hides the bug where nothing was transactional. Recipe: (1) call the service method with input that forces a failure
*after* a first write (a stubbed collaborator throws, or a constraint is violated); (2) assert the expected exception;
(3) then query through a **fresh transaction/connection** (repository call outside the service, or `JdbcTemplate`) and
assert the first write is **absent**. Run it against a real PostgreSQL via Testcontainers, as H2 differs on locking and DDL
(see [Spring Q77](spring-architecture.md#h2-repository-tests)). Use `@Transactional(propagation = NOT_SUPPORTED)` or no `@Transactional` on the test, and
clean data in `@AfterEach`. Cover the rules from [Spring Q57](spring-architecture.md#transactional-propagation-rollback-rules-interact): a checked exception does not roll back
unless `rollbackFor` is set, `REQUIRES_NEW` work commits even if the outer transaction rolls back, and a swallowed exception
commits. For `@TransactionalEventListener(AFTER_COMMIT)` side effects, assert they are *not* triggered after a rollback.

**Example:**

```java
@SpringBootTest
@Testcontainers
class BookingRollbackTest {
    @Autowired BookingService service;
    @Autowired AppointmentRepository appointments;
    @Autowired AuditRepository audits;
    @MockitoBean NotificationClient notifications;          // MockBean on Spring Boot < 3.4

    @Test
    void bookingIsRolledBackWhenNotificationFails() {       // no @Transactional on the test
        doThrow(new IllegalStateException("smtp down")).when(notifications).confirm(any());

        assertThrows(IllegalStateException.class, () -> service.bookAndNotify(command()));

        assertThat(appointments.count()).isZero();           // first write was undone
        assertThat(audits.count()).isEqualTo(1);             // REQUIRES_NEW audit row survives, by design
    }
}
```

**Why it's a trap:** with `@Transactional` on the test the assertion passes even when the service has no transaction at all
(the test's own transaction rolls everything back and the persistence context returns unflushed entities). A rollback test
that cannot fail is worthless: temporarily remove `@Transactional` from the service and check the test goes red.

#### Q86. 🟡 How do you load-test a REST API with Gatling, and how do you read the results? {#load-test-rest-api-gatling}
**Answer:** A load test answers "how does latency and error rate behave as concurrent load rises, and where does it break?",
so it needs a **realistic scenario, realistic data and an explicit goal**. Gatling (a code-first tool: Scala/Java/Kotlin DSL,
HTML reports) models a user journey (log in, search slots, book, cancel) with feeders for test data (unique patients, tokens),
checks on each response (status, JSON field, response time) and an **injection profile** that sets the load shape. Prefer an
**open model** (`constantUsersPerSec`, `rampUsersPerSec`: new users arrive at a fixed rate regardless of how slow the system
is, as in real life) over a **closed model** (`atOnceUsers`, `constantConcurrentUsers`: a fixed number of users wait for each
response), because the closed model slows its own arrivals when the server slows down and hides the tail (*coordinated
omission*, see [Observability Q4](observability.md#p50-p95-p99-latency-average)). Typical test types: **smoke** (1 user, validate the script),
**load** (expected peak, steady), **stress** (ramp past the limit to find the breaking point and how it fails), **soak**
(hours at moderate load to reveal leaks and pool exhaustion), **spike** (sudden 10x). Define **assertions** as pass/fail
criteria (`p95 < 300 ms`, `failed < 1%`) so the build can fail automatically. Read the report by looking at: response-time
percentiles over time (not the mean), requests/s vs active users, the error breakdown, and then **correlate with server-side
metrics** (CPU, GC, connection pool, DB) to find the saturated resource. Run it against a production-like environment, never
the laptop that also hosts the app, and warm up the JVM first.

**Example:**

```java
public class BookingSimulation extends Simulation {
    HttpProtocolBuilder http = http.baseUrl("https://staging.api.example.com").acceptHeader("application/json");
    FeederBuilder<String> patients = csv("patients.csv").circular();

    ScenarioBuilder book = scenario("search and book")
        .feed(patients)
        .exec(http("search slots").get("/slots?doctor=#{doctorId}&day=2026-11-02")
            .check(status().is(200), jsonPath("$[0].id").saveAs("slotId")))
        .pause(1, 3)                                          // think time
        .exec(http("book").post("/appointments")
            .header("Idempotency-Key", "#{randomUuid()}")
            .body(StringBody("{\"slotId\":\"#{slotId}\",\"patientId\":\"#{patientId}\"}")).asJson()
            .check(status().in(201, 409)));                   // 409 = lost the race, an expected outcome

    { setUp(book.injectOpen(
            rampUsersPerSec(5).to(50).during(120),            // ramp
            constantUsersPerSec(50).during(600)))             // steady peak
        .protocols(http)
        .assertions(global().responseTime().percentile(95).lt(300),
                    global().failedRequests().percent().lt(1.0)); }
}
```

**Why it's a trap:** a green test against an empty database, with one hot cached record and a closed model, proves nothing
about production. Test data volume, cache state, and think times change the answer as much as the code does, and the
numbers from a shared CI runner are only good for *relative* comparison between builds. See
[Full Stack Q61](fullstack-devops-k8s.md#reducing-endpoint-p95-latency-9) for how to use the results to fix a bottleneck.

### Strategy at scale, contracts, TDD and messaging

#### Q87. 🔴 What is consumer-driven contract testing, and when is it worth it? {#consumer-driven-contract-testing-worth}
**Answer:** Each **consumer** writes tests that record what it actually needs from a provider's API (request, and the
fields of the response it reads). That produces a **contract** (Pact file) published to a broker. The **provider**
verifies every consumer's contract in its own pipeline against the real implementation. If the provider removes a
field a consumer reads, the provider's build fails before deployment. It replaces most cross-service end-to-end
tests for API compatibility. Worth it with several teams owning services that call each other over HTTP or
messaging and deploying independently. Not worth it for a single team deploying everything together, or for a public
API with unknown consumers (use OpenAPI schema diffing and versioning instead). Spring Cloud Contract is the
provider-driven alternative in the Spring ecosystem.

**Example:**

```text
order-ui (consumer)    -> pact: GET /orders/42 returns { id, status, total }
order-service (provider) CI: verify pact against real controller -> ✅
Developer removes `total` from the response -> provider CI fails: "order-ui expects total"
can-i-deploy order-service --to prod -> ❌ blocked
```

#### Q88. 🔴 Design the testing strategy for a system of ten microservices. What runs where? {#design-testing-strategy-system-ten}
**Answer:** Per service, on every commit: unit tests and integration tests against real dependencies in containers
(database, broker), plus **contract tests** for each API it provides or consumes. That gives fast, owner-local
feedback and catches most bugs. On merge to main, deploy to a shared environment and run a **small smoke suite**
(health, one critical path per service). Keep a **thin end-to-end suite** (10–20 journeys: sign-up, checkout,
refund) running on the integrated environment, owned by the teams, not a separate QA silo. In production, use
**synthetic monitoring** on the same critical journeys, plus canary releases with automatic rollback on SLO
breach. What to avoid: a huge shared end-to-end suite that gates every deploy, takes an hour, and fails for reasons
nobody owns; it recreates the coupling microservices were meant to remove.

#### Q89. 🔴 When does TDD help, and when do you not use it? {#tdd-help}
**Answer:** TDD (red → green → refactor) helps most where behaviour is well defined and logic-heavy: pricing,
validation, parsing, state machines, bug fixes (write the failing test that reproduces the bug first). It drives a
testable design with small units and explicit dependencies, and it gives a regression net for free. It helps less
during exploratory spikes, when you don't yet know what to build (spike, throw away, then test-drive the real
version), and for thin glue code where an integration test is the meaningful check. **Outside-in** TDD starts from an
acceptance test and mocks downward (London school); **inside-out** starts from the domain and builds up (Chicago
school). A senior answer is pragmatic: the goal is fast, trustworthy feedback, and TDD is one way to get it.

#### Q90. 🔴 How do you test asynchronous messaging (Kafka/RabbitMQ consumers and producers)? {#test-asynchronous-messaging-kafka-rabbitmq}
**Answer:** Split it in layers. **Unit-test the handler** as a plain method: given this message, it produces this
state change or this outgoing event, with no broker. **Integration-test the wiring** with a real broker in
Testcontainers: publish a message and assert the effect with Awaitility, which checks serialization, topic
names, consumer group config and error handling. Test the **failure paths** explicitly: a poison message lands in the
DLQ after the configured retries; a **duplicate delivery** of the same message leaves state unchanged (idempotency,
see [Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system)); a crash after processing but before commit replays the message
safely. For schemas, add a compatibility check (Schema Registry) in CI.

**Example:**

```java
kafkaTemplate.send("orders", orderId, payload);
kafkaTemplate.send("orders", orderId, payload);           // duplicate delivery

await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
    assertThat(paymentRepo.countByOrderId(orderId)).isEqualTo(1));
```

## Part 6. Async, scheduling & Spring Batch

Work that runs outside the request thread, and bulk processing.

### Async and scheduling

#### Q91. 🟢 How do you run work in the background with `@Async` and `@Scheduled`? {#async-scheduled-basics}
**`@Async`** (with `@EnableAsync`) runs a method on another thread and returns immediately (`void` or `CompletableFuture`): sending an email without making the user wait. **`@Scheduled`** (with `@EnableScheduling`) runs a method on a timer: `fixedRate` (every N ms from start), `fixedDelay` (N ms after the previous run ended), or `cron` (`"0 0 2 * * *"` = 02:00 every day; add `zone`). Both are **proxy-based** (a self-call doesn't go async), and a scheduled method takes **no arguments** and returns nothing. For anything that must survive restarts, be retried or run on one node only, use a queue or Spring Batch / a Kubernetes `CronJob`.

**Example:**

```java
@Configuration @EnableAsync @EnableScheduling class AsyncConfig {}

@Service
class NotificationService {
    @Async("mailExecutor")                       // named, bounded pool (see the defaults trap below)
    CompletableFuture<Void> sendWelcome(String email) { mailer.send(email); return CompletableFuture.completedFuture(null); }
}
@Component
class Jobs {
    @Scheduled(cron = "0 0 2 * * *", zone = "Europe/Paris")
    void purgeExpiredCarts() { carts.deleteOlderThan(Duration.ofDays(30)); }
}
```

**Why it's a trap:** defaults are unsafe for production (single scheduler thread, unbounded queue) and a job on 3 replicas runs 3 times: [Q92](#default-thread-pool-behaviours-async), [S18](#every-scheduled-job-runs-once).

#### Q92. 🟡 What are the default thread-pool behaviours of `@Async` and `@Scheduled`, and what do they get wrong for production? {#default-thread-pool-behaviours-async}
**Answer:** Both annotations look like "just run this elsewhere" but come with sharp defaults.
`@Scheduled` methods run on a scheduler with a **single thread** by default
(`spring.task.scheduling.pool.size=1`): one slow job — or a `fixedRate` job that takes longer
than its rate — delays *every other* scheduled job in the application, so the nightly
report can start an hour late because a five-second job was running back to back. `@Async` needs
`@EnableAsync` (without it, the annotation is silently ignored and the method just runs
synchronously), and which executor it uses depends on your setup: Spring Boot auto-configures a
`ThreadPoolTaskExecutor` (core size 8 and an **effectively unbounded queue**, so a slow
consumer builds an unbounded backlog — the same failure as an unbounded `ExecutorService`, module
1 S17), whereas plain Spring without an executor bean falls back to `SimpleAsyncTaskExecutor`,
which starts a **new thread per task** with no cap. Failure handling is the third gap: an
exception thrown from a `void @Async` method never reaches the caller (it is only logged by the
default `AsyncUncaughtExceptionHandler`), and the caller's `SecurityContext` and transaction do
not propagate (Q93). Production setup: declare a named, **bounded** executor
(core/max/queue/`CallerRunsPolicy`) for `@Async`, size the scheduler pool to the number of
concurrent jobs, return a `CompletableFuture` when the caller needs to observe failure, and
register an `AsyncConfigurer` exception handler that raises an alert.

**Example:**

```java
@Scheduled(fixedRate = 1_000)
void slowJob() throws InterruptedException { Thread.sleep(5_000); }   // occupies the only thread

@Scheduled(cron = "0 0 2 * * *")
void nightlyReport() { /* starts late, or is skipped-then-bunched, while slowJob() runs */ }

// Fix: bounded executor for @Async, larger scheduler pool.
@Configuration @EnableAsync
class AsyncConfig {
    @Bean("mailExecutor")
    ThreadPoolTaskExecutor mailExecutor() {
        var ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(4); ex.setMaxPoolSize(8); ex.setQueueCapacity(200);
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.setThreadNamePrefix("mail-");
        return ex;
    }
}

@Async("mailExecutor")
public CompletableFuture<Void> sendWelcome(User u) { /* failure is observable by the caller */ }
// application.yml:  spring.task.scheduling.pool.size: 4
```

**Why it's a trap:** it all *works* in a demo — jobs fire, mails are sent. The defaults only
hurt with a slow job, a burst of work or a failure, i.e. in production, and the symptoms
(late jobs, growing memory, vanishing exceptions) point away from the annotations that
caused them.

#### Q93. 🟡 Why do `@Async` methods lose the Spring Security context? {#async-methods-lose-spring-security}
**Answer:** `@Async` executes the method on a different thread from a task executor's pool, and
by default Spring Security's context is held in a `ThreadLocal` scoped to the *original* request
thread — so the new async thread simply doesn't have it, and any security check inside the
async method silently sees an unauthenticated context. Fix: configure
`SecurityContextHolder.setStrategyName(MODE_INHERITABLETHREADLOCAL)`, or more robustly, wrap the
task executor with `DelegatingSecurityContextAsyncTaskExecutor`, which explicitly propagates the
calling thread's security context into the async thread.

**Example:**

```java
@Async
public void auditAccess(User user) {
    // Runs on a task-executor thread, not the request thread that authenticated —
    // this is null, even though the calling request was fully authenticated.
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    log.info("accessed by {}", auth); // logs "accessed by null"
}

// Fix: propagate the security context into the async executor explicitly.
@Bean
public TaskExecutor taskExecutor() {
    return new DelegatingSecurityContextAsyncTaskExecutor(new ThreadPoolTaskExecutor());
}
```

**Why it's a trap:** the failure is silent, not an exception — code that reads the security
context for an authorization check can end up denying (or, worse, defaulting to allowing)
access based on an empty context, and the bug only shows up in the async path, never in a
synchronous test of the same logic.

### Spring Batch

#### Q94. 🟡 How does Spring Batch work? {#spring-batch-how-it-works}
**Answer:** Spring Batch is a **batch processing** framework: read a large volume of data, transform it, write it, in a **transactional, restartable and traceable** way. A **`Job`** is a sequence of **`Step`**s. The most common step is **chunk-oriented**: an `ItemReader` reads items one by one, an `ItemProcessor` transforms or filters them (`null` = filtered), and an `ItemWriter` writes them **in batches of N** (the *chunk*), with **one commit per chunk**. After each commit, progress is recorded in the **`JobRepository`** (`BATCH_*` tables): that is what lets a crashed job **resume** where it stopped. The alternative step is the **tasklet** (a single action: move a file, purge a table, call a stored procedure; one transaction per call, all-or-nothing restart).

| Concept | Role |
|---|---|
| `Job` | the whole processing (e.g. "import today's trades"), made of steps |
| `Step` | an independent stage: **chunk** or **tasklet** |
| `JobParameters` | the run parameters (file, business date) |
| `JobInstance` | a **logical** job = job name + identifying parameters ("the 11/03 import") |
| `JobExecution` | one **attempt** at running an instance (1st try FAILED, 2nd try COMPLETED) |
| `StepExecution` | one attempt at a step, with its counters: `readCount`, `writeCount`, `filterCount`, `skipCount`, `commitCount` |
| `ExecutionContext` | a key/value map persisted at each commit (e.g. reader position), reread on restart |
| `JobRepository` | stores everything in the database: `BATCH_JOB_INSTANCE`, `BATCH_JOB_EXECUTION`, `BATCH_JOB_EXECUTION_PARAMS`, `BATCH_STEP_EXECUTION`, `BATCH_*_EXECUTION_CONTEXT` |
| `JobLauncher` / `JobOperator` | launches (and stops, restarts) a job with its parameters |

**Example:** the loop of a chunk step (size 500), then a complete job (Spring Batch 5 / Spring Boot 3): a trades CSV → validation and rounding → database insert, then file archiving.

```text
while read() does not return null:
  ┌──────────────── one transaction ────────────────┐
  │ read()    x500  → TradeLine, TradeLine, ...     │  item by item
  │ process() x500  → Trade, or null (= filtered)   │  item by item
  │ write(Chunk<Trade>)  once                       │  INSERT as a JDBC batch
  │ JobRepository: counters + ExecutionContext      │
  └─────────────────── commit ──────────────────────┘
unhandled exception → rollback of the current chunk, step FAILED,
chunks already committed stay in the database
```

```text
id,desk,currency,notional
T1,RATES,EUR,1000000.004
T2,FX,USD,-50
T3,FX,USD,250000
```

```java
record TradeLine(String id, String desk, String currency, BigDecimal notional) {}
record Trade(String id, String desk, String currency, BigDecimal notional) {}

@Configuration
class TradeImportJobConfig {

    @Bean
    Job tradeImportJob(JobRepository repo, Step importStep, Step archiveStep) {
        return new JobBuilder("tradeImportJob", repo)
                .start(importStep)                      // step 1: chunk
                .next(archiveStep)                      // step 2: tasklet, only if step 1 is COMPLETED
                .build();
    }

    @Bean
    Step importStep(JobRepository repo, PlatformTransactionManager tx,
                    FlatFileItemReader<TradeLine> reader, JdbcBatchItemWriter<Trade> writer) {
        return new StepBuilder("importStep", repo)
                .<TradeLine, Trade>chunk(500, tx)       // one commit every 500 items
                .reader(reader)
                .processor(this::toTrade)
                .writer(writer)
                .build();
    }

    // Processor: transforms, or returns null to filter (counted in filterCount, never written)
    Trade toTrade(TradeLine l) {
        if (l.notional().signum() <= 0) return null;
        return new Trade(l.id(), l.desk(), l.currency(), l.notional().setScale(2, RoundingMode.HALF_EVEN));
    }

    @Bean
    @StepScope                                          // bean created when the step starts: jobParameters available
    FlatFileItemReader<TradeLine> reader(@Value("#{jobParameters['file']}") String file) {
        return new FlatFileItemReaderBuilder<TradeLine>()
                .name("tradeReader")                    // prefix of the keys saved for restart
                .resource(new FileSystemResource(file))
                .linesToSkip(1)                         // header
                .delimited().names("id", "desk", "currency", "notional")
                .targetType(TradeLine.class)            // mapping to the record
                .build();
    }

    @Bean
    JdbcBatchItemWriter<Trade> writer(DataSource ds) {
        return new JdbcBatchItemWriterBuilder<Trade>()
                .dataSource(ds)
                .sql("""
                     INSERT INTO trade (id, desk, currency, notional) VALUES (?, ?, ?, ?)
                     ON CONFLICT (id) DO UPDATE SET notional = EXCLUDED.notional""")   // idempotent (see restart)
                .itemPreparedStatementSetter((t, ps) -> {
                    ps.setString(1, t.id());
                    ps.setString(2, t.desk());
                    ps.setString(3, t.currency());
                    ps.setBigDecimal(4, t.notional());
                })
                .build();                               // the 500 INSERTs go out as a single JDBC batch
    }

    @Bean
    Step archiveStep(JobRepository repo, PlatformTransactionManager tx) {
        return new StepBuilder("archiveStep", repo)
                .tasklet((contribution, chunkContext) -> {
                    String file = (String) chunkContext.getStepContext().getJobParameters().get("file");
                    Files.move(Path.of(file), Path.of(file + ".done"));
                    return RepeatStatus.FINISHED;       // CONTINUABLE = call the tasklet again
                }, tx)
                .build();
    }
}
```

```java
// Programmatic launch (or by Spring Boot at startup, see the performance question)
JobParameters params = new JobParametersBuilder()
        .addString("file", "/data/in/trades-2026-11-03.csv")
        .addLocalDate("businessDate", LocalDate.of(2026, 11, 3))
        .toJobParameters();
JobExecution exec = jobLauncher.run(tradeImportJob, params);
exec.getStatus();                     // COMPLETED; T2 filtered: readCount=3, filterCount=1, writeCount=2
```

**Why it's a trap:** Spring Batch is **not a scheduler**: triggering comes from cron, Control-M, Autosys, a `@Scheduled` method or a Kubernetes CronJob. Without **`@StepScope`**, `#{jobParameters[...]}` is not resolved (the bean is created at startup, before any job). With Spring Boot 3, `@EnableBatchProcessing` **disables** Batch auto-configuration (launch at startup, schema creation): don't add it by reflex. The `JobRepository` needs a database for the `BATCH_*` tables: `spring.batch.jdbc.initialize-schema=always` in dev, versioned scripts (Flyway, Liquibase) in prod. Spring Batch 6 (Spring Boot 4) deprecates `JobLauncher` in favor of `JobOperator` and makes the transaction manager optional in `chunk(...)` (check against your version). Real-world use (bank): end-of-day trade and position import, nightly P&L or risk computation, regulatory reporting, purge and archiving, always with an execution report (`StepExecution` counters) and an exit code read by the scheduler.

#### Q95. 🟡 How does Spring Batch handle errors and restart (restart, skip, retry)? {#spring-batch-restart-skip-retry}
**Answer:** Three mechanisms. **Restart**: relaunching a FAILED job with the **same parameters** creates a new `JobExecution` of the **same `JobInstance`**, which skips steps already COMPLETED and resumes from the **last committed chunk** thanks to the `ExecutionContext`. **Skip**: ignore a faulty item (malformed line) up to a limit, instead of failing the whole job. **Retry**: retry an item on a transient error (deadlock, network timeout).

| Mechanism | When | Effect |
|---|---|---|
| Restart | failure mid-job (database, network, JVM killed) | resume at the last commit, without reprocessing what is done |
| Skip | invalid, **non-transient** data | item set aside and logged, the job continues |
| Retry | **transient** error | same item retried N times |
| Conditional flow | reacting to a status | alert, compensation or cleanup step |

**Example:**

```text
Run 1  (file=trades-03-11.csv)  JobInstance #42, JobExecution #100
  chunk 1 (lines 1-500)    commit   → ExecutionContext: tradeReader.read.count = 500
  chunk 2 (lines 501-1000) commit   → tradeReader.read.count = 1000
  chunk 3 → database unavailable    → chunk 3 rolled back, step FAILED, job FAILED

Run 2  (same parameters)        JobInstance #42, JobExecution #101
  the reader rereads read.count = 1000 and resumes at line 1001
  ... COMPLETED

Run 3  (same parameters)        → JobInstanceAlreadyCompleteException: the 11/03 import is already done
```

```java
// A fresh "clean" run on each launch (job without business parameter, e.g. a purge):
new JobBuilder("purgeJob", repo).incrementer(new RunIdIncrementer()).start(purgeStep).build();

// Fine-grained controls + skip and retry
new StepBuilder("importStep", repo)
        .<TradeLine, Trade>chunk(500, tx)
        .reader(reader).processor(this::toTrade).writer(writer)
        .startLimit(3)                      // beyond 3 attempts, the step refuses to restart
        .allowStartIfComplete(false)        // default: a COMPLETED step is not rerun
        .faultTolerant()
        .skip(FlatFileParseException.class)            // unreadable line
        .skip(ValidationException.class)               // business rule violated
        .skipLimit(100)                                // on the 101st skip, the step fails
        .retry(TransientDataAccessException.class)     // deadlock, timeout...
        .retryLimit(3)
        .listener(new SkipListener<TradeLine, Trade>() {
            @Override public void onSkipInRead(Throwable t)                 { log.warn("Unreadable line", t); }
            @Override public void onSkipInProcess(TradeLine l, Throwable t) { rejects.save(l.id(), t.getMessage()); }
            @Override public void onSkipInWrite(Trade tr, Throwable t)      { rejects.save(tr.id(), t.getMessage()); }
        })
        .build();

// Conditional flow and job listener
new JobBuilder("tradeImportJob", repo)
        .start(importStep)
            .on("FAILED").to(alertStep)             // on failure: alert (mail, ticket)
        .from(importStep)
            .on("*").to(archiveStep)                // otherwise: archive
        .end()
        .listener(new JobExecutionListener() {
            @Override public void afterJob(JobExecution e) {
                log.info("{}: {} in {}", e.getJobInstance().getJobName(), e.getStatus(),
                         Duration.between(e.getStartTime(), e.getEndTime()));
            }
        })
        .build();
```

**Why it's a trap:** (1) **Idempotence**: on restart, a half-processed chunk is replayed; a writer doing `INSERT` without a key or sending a message creates **duplicates**. Write as an *upsert* (`MERGE`, `ON CONFLICT`) or deduplicate on the consumer side. (2) **Error in the writer**: Spring Batch doesn't know which item of the chunk is faulty, so it rolls back then **replays the chunk item by item** (one commit per item) to isolate the culprit; the processor is therefore called again and must be side-effect free. (3) **Non-restartable reader**: without a `name`, with `saveState(false)`, or on a source that changes between runs (table without a stable `ORDER BY`), the restart resumes at the wrong place. (4) Never *skip* a technical error (database down): you would "succeed" with an empty job. Skip is for data, retry is for transient outages. Real-world use: a file of 2 million trades with 30 corrupted lines sets them aside in a rejects table; if the database goes down at 80%, operations relaunch the same job and it resumes at 80%.

#### Q96. 🟡 For large volumes, how do you make a Spring Batch job fast and parallelize it? {#spring-batch-performance-partitioning}
**Answer:** First **tune the single thread**: chunk size, paged or cursor reading, JDBC batch writes, no per-item query in the processor. Then four levels of parallelism: **multi-threaded step** (several chunks in parallel), **parallel steps** (`split`), **partitioning** (data split into ranges processed by copies of the step, locally or across JVMs; the most used option), and **remote chunking** (the manager reads, workers process and write through a message queue).

| Lever | Rule |
|---|---|
| Chunk size | 100 to 1,000 usually: too small = too many commits; too large = long transactions, costly rollbacks, memory |
| Reading | `JdbcPagingItemReader` (one query per page, thread-safe, restartable) or `JdbcCursorItemReader` (open cursor, very fast, single-threaded) with `fetchSize` |
| Writing | `JdbcBatchItemWriter`; with JPA, `hibernate.jdbc.batch_size` otherwise each `INSERT` goes alone |
| Processor | never a query per item (N+1): enrich in the reader SQL or load reference data into a cache before the step |
| `pageSize` / `fetchSize` | aligned with the chunk size |

| Option | Principle | Restart | Pitfall |
|---|---|---|---|
| Multi-threaded step | `.taskExecutor(...)` on a chunk step | lost (order no longer guaranteed) | non-thread-safe reader (`FlatFileItemReader`): `SynchronizedItemStreamReader`, `saveState(false)` |
| Parallel steps | `split(taskExecutor).add(flowA, flowB)` | per step | only for steps with no dependency on each other |
| Partitioning | `Partitioner` + `gridSize`, one worker per range (desk, id range, file) | per partition | unbalanced partitions: the job lasts as long as the biggest one |
| Remote chunking | the manager reads, sends via JMS/Kafka/RabbitMQ, workers process and write | handled by the manager | the network becomes the bottleneck; useful if processing costs far more than reading |

**Example:** partitioning by id range.

```java
@Bean
Step positionManagerStep(JobRepository repo, Step positionWorkerStep, Partitioner byIdRange) {
    return new StepBuilder("positionManagerStep", repo)
            .partitioner("positionWorkerStep", byIdRange)
            .step(positionWorkerStep)
            .gridSize(8)                                   // 8 partitions
            .taskExecutor(new VirtualThreadTaskExecutor("batch-"))   // or a bounded ThreadPoolTaskExecutor
            .build();
}

@Bean
Partitioner byIdRange(JdbcTemplate jdbc) {
    return gridSize -> {
        long min = jdbc.queryForObject("SELECT MIN(id) FROM position", Long.class);
        long max = jdbc.queryForObject("SELECT MAX(id) FROM position", Long.class);
        long size = (max - min) / gridSize + 1;
        Map<String, ExecutionContext> partitions = new HashMap<>();
        for (int i = 0; i < gridSize; i++) {
            ExecutionContext ctx = new ExecutionContext();
            ctx.putLong("minId", min + i * size);
            ctx.putLong("maxId", min + (i + 1) * size - 1);
            partitions.put("partition" + i, ctx);
        }
        return partitions;
    };
}

@Bean
@StepScope                                                 // one reader instance per partition
JdbcPagingItemReader<Position> positionReader(DataSource ds,
        @Value("#{stepExecutionContext['minId']}") Long minId,
        @Value("#{stepExecutionContext['maxId']}") Long maxId) {
    return new JdbcPagingItemReaderBuilder<Position>()
            .name("positionReader")
            .dataSource(ds)
            .selectClause("SELECT id, account, isin, quantity")
            .fromClause("FROM position")
            .whereClause("WHERE id BETWEEN :minId AND :maxId")
            .parameterValues(Map.of("minId", minId, "maxId", maxId))
            .sortKeys(Map.of("id", Order.ASCENDING))       // stable sort required to paginate
            .pageSize(1000)
            .rowMapper(new DataClassRowMapper<>(Position.class))
            .build();
}
```

Launch and operations: Spring Boot launches the job at startup, then the application exits.

```properties
spring.batch.job.name=tradeImportJob
```

```bash
# Launched by the scheduler; parameters as arguments, exit code != 0 if the job fails
java -jar trade-batch.jar file=/data/in/trades-2026-11-03.csv businessDate=2026-11-03,java.time.LocalDate
```

```java
public static void main(String[] args) {
    // propagates the job status as the process exit code, read by Control-M / Autosys
    System.exit(SpringApplication.exit(SpringApplication.run(TradeBatchApplication.class, args)));
}
```

**Why it's a trap:** the connection pool must keep up (8 partitions = at least 8 connections, plus the `JobRepository`'s). Parallelizing a database-bound batch is pointless: measure first (read, processing and write times via `StepExecution`s or Micrometer). Order to follow: a well-tuned single thread, then local partitioning, and only then distributed. Real-world use: nightly valuation of millions of positions, partitioning by desk or id range over 8 to 16 threads, a rejects table, and an exit code that blocks the scheduler's next chain on failure.

#### Q97. 🟡 Batch "with or without a framework": when is Spring Batch worth it? {#spring-batch-vs-plain-code}
**Answer:** Spring Batch brings: **restart** after failure (state in the database), execution history, declarative skip/retry, partitioning, job parameters and protection against double execution. It costs: a metadata schema, a model to learn, verbosity. Answer with criteria (restart, volume, duration, audit), not preference.

| Situation | Choice |
|---|---|
| Daily import of 50 million rows, must resume where it stopped, audited | Spring Batch |
| Short idempotent processing (e.g. full reindex of 200,000 documents in 3 minutes) | Plain code: on failure, rerun everything |
| Continuous stream of changes | Neither: a message consumer (Kafka) |
| Data transformations between many systems, non-Java team | ETL (Talend) or Logstash |

**What a performant "framework-less" batch needs:** streaming reads, fixed-size batches, bounded queue, idempotence, a progress log (last processed ID) to resume, metrics (throughput, errors), a non-zero exit code on failure for the scheduler.

**Why it's a trap:** answering "always Spring Batch" or "never a framework": this is a critical-thinking question, the right answer weighs restart, volume, duration and audit against the cost of the metadata schema and the learning curve.

## Part 7. Microservices: resilience, Spring Cloud, messaging, AI

Keeping a service alive when its neighbours are not, and which Spring Cloud pieces are still worth it on Kubernetes.

### Resilience

#### Q98. 🟡 What's the circuit breaker pattern, and when does a service actually need one? {#circuit-breaker-pattern-service-need}
**Answer:** A circuit breaker wraps calls to a potentially-failing dependency and tracks their
failure rate; once failures exceed a threshold, it "opens" and fails fast (without even
attempting the call) for a cooldown period, then allows a limited number of trial calls
("half-open") to test recovery before fully closing again. It matters specifically when a slow
or failing downstream dependency would otherwise cause callers to pile up waiting on it
(exhausting their own thread pools, per S7/S8) and cascade the failure upstream — a service
calling one flaky downstream among several should fail fast on that one and keep serving
everything else, rather than let threads queue up waiting on a dependency that isn't coming back
soon. Resilience4j is the common Spring Boot integration (replacing the now-EOL Netflix
Hystrix).

**Example:**

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
public Stock checkStock(String sku) {
    return inventoryClient.getStock(sku); // fails fast once the breaker is open,
                                           // instead of blocking on a downstream that's down
}

private Stock fallback(String sku, Throwable t) {
    return Stock.unknown(sku); // degrade gracefully rather than propagate the failure
}
```

**Why it's a trap:** candidates often describe the pattern correctly but can't say *when* it's
warranted — adding a circuit breaker around every single downstream call regardless of blast
radius is cargo-culting resilience, while skipping it on the one call that genuinely can cascade
(a shared thread pool, per S8) leaves the actual risk unaddressed.

*See also:* [System Design Q59](system-design.md#backpressure-load-shedding-keep-overloaded) (backpressure, load shedding) and [System Design S14](system-design.md#slow-dependency-triggers-full-system) (retry storm after a slow dependency).

#### Q99. 🟡 What do Resilience4j's Retry, TimeLimiter, Bulkhead and RateLimiter each protect against? {#resilience4j-retry-timelimiter-bulkhead-ratelimiter}
**Resilience4j** is a library of small decorators for calls to unreliable dependencies (it replaced Netflix Hystrix); `resilience4j-spring-boot3` exposes them as annotations. Each answers a different failure:
- **Retry**: *transient* failure (network blip, 503). Retry a few times with **exponential backoff + jitter**, only on **idempotent** calls.
- **TimeLimiter**: *slow* dependency. Give up after N seconds (needs `CompletableFuture`; for blocking calls prefer a client timeout).
- **Circuit breaker**: *persistently failing* dependency. Stop calling it for a while ([Q98](#circuit-breaker-pattern-service-need)).
- **Bulkhead**: *one dependency eating all threads*. Limit concurrent calls to it so the others stay healthy.
- **RateLimiter**: *protect a quota* (call at most 50/s to a partner API) or throttle a client.

**Example:**

```java
@Service
class PricingClient {
    @Retry(name = "pricing")
    @Bulkhead(name = "pricing")
    @CircuitBreaker(name = "pricing", fallbackMethod = "cachedPrice")
    BigDecimal price(String sku) { return http.get(sku); }

    BigDecimal cachedPrice(String sku, Throwable t) { return priceCache.lastKnown(sku); }   // degraded answer
}
```

**Why it's a trap:** retrying a **non-idempotent** `POST /payments` charges twice; and retries without a circuit breaker multiply the load on a dependency that's already down (retry storm).

#### Q100. 🟡 How do you configure Resilience4j in Spring Boot, in which order do the annotations apply, and how do you watch them? {#resilience4j-config-fallback-order}
Configure instances in `application.yml`, referenced by `name`. Aspect order (outermost → innermost) by default: **Retry( CircuitBreaker( RateLimiter( TimeLimiter( Bulkhead( method ) ) ) ) )**: so a retry re-enters the breaker, and the breaker counts each attempt. A **fallback** method has the same signature + a `Throwable` (or specific exception) parameter and must be cheap and safe: a cached value, a default, a clear "unavailable" error. Metrics are exported via Micrometer (`resilience4j.circuitbreaker.state`, calls, failure rate) and `/actuator/circuitbreakers`: alert when a breaker is `OPEN`.

**Example:**

```yaml
resilience4j:
  circuitbreaker.instances.pricing:
    slidingWindowSize: 20
    failureRateThreshold: 50          # open at 50% failures over the window
    waitDurationInOpenState: 30s
    permittedNumberOfCallsInHalfOpenState: 3
  retry.instances.pricing:
    maxAttempts: 3
    waitDuration: 200ms
    enableExponentialBackoff: true
    retryExceptions: [java.io.IOException, java.util.concurrent.TimeoutException]
    ignoreExceptions: [com.shop.BusinessRuleViolation]   # 4xx / business errors are never retried
  bulkhead.instances.pricing.maxConcurrentCalls: 10
```

**Why it's a trap:** retrying **business exceptions** (validation, 404) is pointless load; a fallback that itself calls another remote service just moves the failure; and a bulkhead sized bigger than the HTTP pool protects nothing.

### Spring Cloud

#### Q101. 🟡 Which Spring Cloud components do you still need on Kubernetes: Config Server, Eureka, load balancer, tracing? {#spring-cloud-what-still-needed-on-kubernetes}
Spring Cloud grew up before Kubernetes; many pieces now **duplicate the platform**. Rule: use the platform's feature first.

| Need | Classic Spring Cloud | On Kubernetes |
|---|---|---|
| Central config | **Config Server** (Git-backed) | **ConfigMap/Secret** (+ Vault); keep Config Server only for non-K8s or Git-audited config with live refresh |
| Service discovery | **Eureka** | **Service DNS** (`http://orders`), no Eureka needed |
| Client load balancing | Spring Cloud LoadBalancer | K8s Service (kube-proxy) is L4 balancing; keep client-side LB for gRPC / sticky / discovery-based setups |
| Edge routing / auth | **Spring Cloud Gateway** | Ingress + gateway (still valid when you need Java filters, per-route logic) |
| Resilience | Resilience4j | still needed (the mesh can do retries/timeouts too, pick one layer) |
| Tracing | Micrometer Tracing | still needed (propagation + spans) |

**Example:** on K8s a service calls `http://payments:8080/pay`: DNS resolves the Service, which balances over ready pods. In `application.yml`, `spring.config.import: "optional:configtree:/etc/config/"` reads mounted ConfigMap files, no server at all.

**Why it's a trap:** copying a 2018 "microservices with Eureka + Config Server + Zuul" tutorial onto Kubernetes adds three components that the platform already provides. Know what each solves, then say which you'd drop.

#### Q102. 🟡 What do Spring Cloud Gateway and OpenFeign do, and what replaces Feign today? {#spring-cloud-gateway-openfeign-load-balancing}
**Spring Cloud Gateway** is an **API gateway** (reactive, Netty): one entry point that **routes** `/api/orders/**` to the orders service and applies cross-cutting **filters** (JWT check, rate limit, header rewrite, retry, CORS). It must itself be stateless and highly available. **OpenFeign** lets you declare a REST client as an interface (`@FeignClient`), with load balancing and Resilience4j integration through Spring Cloud. It is in maintenance; for new code prefer Spring's **HTTP interface** with `RestClient` ([Q35](#restclient-http-interface)), same idea built into Spring.

**Example:**

```yaml
spring.cloud.gateway.routes:
  - id: orders
    uri: http://orders:8080            # or lb://orders with discovery
    predicates: [ Path=/api/orders/** ]
    filters:
      - StripPrefix=0
      - name: RequestRateLimiter
        args: { redis-rate-limiter.replenishRate: 20, redis-rate-limiter.burstCapacity: 40 }
```

```java
@FeignClient(name = "payments", url = "http://payments:8080")
interface PaymentsClient { @PostMapping("/pay") Receipt pay(@RequestBody PayRequest r); }
```

**Why it's a trap:** putting business logic in the gateway turns it into a distributed monolith's bottleneck; and Feign's default has **no timeout** unless `feign.client.config.default.connectTimeout/readTimeout` are set.

### Messaging

#### Q103. 🟡 How do you consume messages with Spring AMQP (`@RabbitListener`) without losing or duplicating work? {#rabbitlistener-spring-amqp}
`spring-boot-starter-amqp` gives `RabbitTemplate` (publish) and `@RabbitListener` (consume). Declare queue, exchange and binding as beans so the app creates them. Reliability setup: **durable** queue + **persistent** messages, **manual or container-managed ack** (a message is acked only after the method returns; an exception → retry/requeue), a bounded **retry with backoff**, and a **dead-letter queue** for poison messages. Delivery is **at-least-once**, so the handler must be **idempotent**. Concepts: [Messaging module](messaging-rabbitmq-kafka.md).

**Example:**

```java
@Bean Queue paymentsQueue() {
    return QueueBuilder.durable("payments").deadLetterExchange("").deadLetterRoutingKey("payments.dlq").build();
}

@Component
class PaymentListener {
    @RabbitListener(queues = "payments", concurrency = "3-8")
    void onPayment(PaymentRequested msg) {
        if (processed.exists(msg.id())) return;            // idempotency: duplicates are normal
        payments.capture(msg);
    }
}
```

```yaml
spring.rabbitmq.listener.simple:
  prefetch: 20
  retry: { enabled: true, max-attempts: 4, initial-interval: 1s, multiplier: 2 }
  default-requeue-rejected: false          # after retries: dead-letter instead of an infinite redelivery loop
```

**Why it's a trap:** `requeue=true` on a poison message loops forever and floods the logs; and publishing inside a DB transaction without an outbox can send a message for a transaction that later rolls back.

#### Q104. 🟡 How do you use `@KafkaListener`, and what is the transactional outbox? {#kafkalistener-spring-kafka-outbox}
`spring-kafka` provides `KafkaTemplate` and **`@KafkaListener`**. A topic is split in **partitions**; consumers sharing a `groupId` share the partitions (max parallelism = number of partitions) and keep order **per partition** (use the business key, e.g. orderId, as the message key). The consumer **commits offsets**; with the default at-least-once you must be idempotent, and failures go through a `DefaultErrorHandler` (backoff) then a **dead-letter topic**. **Transactional outbox**: to publish an event *and* write to the DB atomically, write the event to an `outbox` **table in the same DB transaction**, and a separate relay (poller or CDC like Debezium) publishes it to Kafka. See [Messaging Q27](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve).

**Example:**

```java
@KafkaListener(topics = "orders.created", groupId = "billing", concurrency = "3")
void onOrder(ConsumerRecord<String, OrderCreated> rec) { billing.invoice(rec.value()); }

@Transactional
void placeOrder(Order o) {
    orders.save(o);
    outbox.save(new OutboxEvent("orders.created", o.id().toString(), json(o)));   // same commit as the order
}
```

**Why it's a trap:** `kafkaTemplate.send()` after `save()` can fail between the two (order saved, event lost); and a consumer that processes slower than `max.poll.interval.ms` is kicked out of the group and triggers rebalances.

### Spring AI

#### Q105. 🟡 What is Spring AI and how do you call an LLM and use RAG from Spring Boot? {#spring-ai-chatclient-rag}
**Spring AI** is Spring's portable abstraction for AI providers (Anthropic, OpenAI, Ollama, ...). **`ChatClient`** is the fluent API (like `RestClient`) for prompts, with structured output mapped to a Java record, **tool calling** (the model may call your `@Tool` methods) and chat memory. **RAG** (Retrieval-Augmented Generation): embed your documents, store the vectors in a **`VectorStore`** (pgvector, Redis...), at question time retrieve the closest chunks and add them to the prompt, so the model answers from **your** data. Treat the model as an external, slow, non-deterministic dependency: timeout, retry, circuit breaker, cost limits.

**Example:**

```java
record Summary(String title, List<String> risks) {}

@Service
class ContractAssistant {
    private final ChatClient chat;
    ContractAssistant(ChatClient.Builder b, VectorStore store) {
        this.chat = b.defaultAdvisors(QuestionAnswerAdvisor.builder(store).build()).build();   // RAG: injects relevant chunks
    }
    Summary summarize(String question) {
        return chat.prompt().user(question).call().entity(Summary.class);   // JSON -> record
    }
}
```

**Why it's a trap:** sending personal or confidential data to a third-party model without a data policy; trusting the output blindly (validate the structured result, treat model output as untrusted input, beware **prompt injection** from retrieved documents); and no per-user rate or token budget.

## Part 8. Architecture & design

Structuring a codebase so business rules survive framework and infrastructure changes.

### Architecture and design

#### Q106. 🟢 What is hexagonal (ports & adapters) architecture, and what problem does it solve? {#hexagonal-ports-adapters-architecture-problem}
Hexagonal architecture puts the domain/business logic at the center, exposing **ports**
(interfaces) that describe what the domain needs or offers, with **adapters** implementing
those ports for specific technologies — a REST controller and a message listener might both be
inbound adapters calling the same use case; a JPA repository and an in-memory fake might both
be outbound adapters implementing the same persistence port. The problem it solves: without
this boundary, business logic tends to accumulate framework and infrastructure dependencies
(JPA annotations on domain entities, `HttpServletRequest` leaking into business rules), which
makes the core logic harder to test in isolation and harder to change infrastructure without
touching business rules.

**Example:**

```java
// domain/application: no Spring, no JPA
public interface OrderRepository { Optional<Order> byId(OrderId id); void save(Order o); }  // outbound port
public class PlaceOrder {                                                                  // use case (inbound port)
    private final OrderRepository orders;
    public PlaceOrder(OrderRepository orders) { this.orders = orders; }
    public void handle(Cart cart) { orders.save(Order.from(cart)); }
}

// infrastructure: adapters
@Repository class JpaOrderRepository implements OrderRepository { /* Spring Data / EntityManager */ }
class InMemoryOrderRepository implements OrderRepository { /* HashMap, used in unit tests */ }
@RestController class OrderController { /* inbound adapter: HTTP -> PlaceOrder.handle(...) */ }
```

#### Q107. 🟡 Why use hexagonal architecture, and what are its advantages? {#why-hexagonal-architecture-advantages}
**Answer:** Hexagonal (ports & adapters, [Q106](#hexagonal-ports-adapters-architecture-problem)) puts the business logic at the center and makes every technical detail (HTTP, database, Kafka, external APIs) a pluggable **adapter** behind a **port** (interface) owned by the domain. Dependencies point **inward**: infrastructure depends on the domain, never the reverse. You use it so the business rules, the part that actually carries value and changes for business reasons, are isolated from the parts that change for technical reasons.

**Advantages:**

- **Testability**: use cases are unit-tested with plain Java and in-memory fakes, no Spring context, no database, no Testcontainers; tests run in milliseconds.
- **Swappable infrastructure**: change Postgres → MongoDB, REST → Kafka, or one payment provider → another by writing a new adapter; the domain doesn't change.
- **Framework independence**: a Spring Boot 2 → 3 upgrade (`javax` → `jakarta`) or a JPA change touches adapters only, not business rules.
- **Several entry points, one use case**: REST controller, Kafka listener, batch job and CLI all call the same `PlaceOrder` use case, so no duplicated logic.
- **Explicit dependencies and boundaries**: ports document exactly what the domain needs from the outside world; easy to enforce with ArchUnit.
- **Defer technical decisions**: start with an in-memory adapter, pick the real database later.
- **Maintainability**: business code reads like the business (no annotations, no `HttpServletRequest`), so onboarding and refactoring are easier.

**What you pay:** more interfaces, packages and mapping (domain ↔ JPA entity ↔ DTO), more boilerplate; it's overkill for a simple CRUD service with almost no business rules.

**Example:**

```java
// Unit test of the use case: no Spring, no DB, runs in milliseconds.
class PlaceOrderTest {
    @Test void savesOrder() {
        var orders = new InMemoryOrderRepository();      // outbound adapter for tests
        new PlaceOrder(orders).handle(cartWithOneItem());
        assertThat(orders.all()).hasSize(1);
    }
}
// In production the same PlaceOrder gets JpaOrderRepository injected by Spring.
```

**Why it's a trap:** reciting "ports and adapters" isn't enough. Name the concrete benefits (fast tests, swapping an adapter, painless framework upgrades), the cost (mapping, more classes), and when you would **not** use it (thin CRUD). It combines well with microservices: each service can be hexagonal inside. See [Q108](#structure-hexagonal-spring-boot-application) for the package layout and [Q111](#migrate-existing-monolith-hexagonal-architecture) for an incremental migration.

#### Q108. 🟡 How do you actually structure a hexagonal Spring Boot application in packages? {#structure-hexagonal-spring-boot-application}
**Answer:** A common layout: a `domain` package with plain Java (no Spring, no JPA annotations)
holding entities and business rules; an `application` package with use-case/service classes and
the **port** interfaces they depend on (`OrderRepository`, `PaymentGateway`); and an
`infrastructure`/`adapter` package with the concrete implementations — a `@RestController`
adapting HTTP to a use case call, a `@Repository`-annotated JPA implementation of
`OrderRepository`, a message listener adapting a queue message to a use case call. The
enforcement mechanism that actually keeps this honest over time (not just at day one) is an
architecture test.

**Example:**

```text
com.example.orders
├── domain          # plain Java: Order, OrderStatus, business rules — no Spring, no JPA
├── application     # OrderService (use case) + ports: OrderRepository, PaymentGateway
└── infrastructure
    ├── web         # OrderController — inbound adapter, translates HTTP to a use-case call
    ├── persistence # JpaOrderRepository implements OrderRepository — outbound adapter
    └── messaging   # OrderCreatedListener — inbound adapter, translates a queue message
```

**Why it's a trap:** the layout alone doesn't enforce anything — nothing stops a developer under
deadline pressure from importing `jakarta.persistence.Entity` directly into `domain.Order`
"just this once," and without an ArchUnit rule catching it in CI, that one exception quietly
becomes the new normal within a few sprints.

#### Q109. 🟡 Design the payment-type selection for a system supporting Credit Card, PayPal, and Bitcoin, without the client code knowing which concrete class to instantiate. {#design-payment-type-selection-system}
**Answer:** Use the Factory pattern: a `PaymentFactory` with a method like
`createPayment(String type)` that internally decides which concrete `Payment` subclass to
instantiate and return. The client just asks the factory for "the payment implementation it
needs" and stays decoupled from the concrete implementations — adding a fourth payment type
later means adding a new `Payment` subclass and one branch in the factory, not touching every
call site that creates a payment. In a Spring context, this is often implemented more
idiomatically by injecting a `Map<String, Payment>` (or `List<Payment>` filtered by a
discriminator method) and letting Spring's component scanning populate it from every
`@Component`-annotated `Payment` implementation, avoiding the factory's own `switch`/`if` chain
entirely.

**Example:**

```java
public interface Payment { void process(BigDecimal amount); }

@Component("CREDIT_CARD") class CreditCardPayment implements Payment { /* ... */ }
@Component("PAYPAL")      class PayPalPayment implements Payment { /* ... */ }
@Component("BITCOIN")     class BitcoinPayment implements Payment { /* ... */ }

@Service
class PaymentDispatcher {
    private final Map<String, Payment> payments; // Spring wires this by bean name automatically
    PaymentDispatcher(Map<String, Payment> payments) { this.payments = payments; }

    void pay(String type, BigDecimal amount) {
        payments.get(type).process(amount); // no factory class, no switch/if chain at all
    }
}
```

**Why it's a trap:** candidates who reach straight for a hand-written `PaymentFactory` with a
`switch` statement aren't wrong, but they're missing that Spring's own container already *is* a
registry of named/typed beans — the idiomatic Spring answer replaces a class you'd have to
maintain with a `Map` the container populates for free, and an interviewer asking "how would you
do this in Spring specifically" is checking for that recognition.

#### Q110. 🟡 When do you reach for the Strategy pattern with Spring beans versus a simple `if`/`switch`? {#strategy-pattern-spring-beans-simple}
**Answer:** The pattern-level criterion (does the set of branches grow, and is each branch substantial?) is covered in [Design Patterns Q24](design-patterns.md#introducing-strategy-add-more-complexity).
Spring angle: inject `List<Strategy>` and pick one with a `supports()` predicate, or inject `Map<String, Strategy>` keyed by bean name (Q109). A new behaviour is then a new `@Component`, and the dispatcher never changes.

#### Q111. 🔴 How would you migrate an existing monolith to hexagonal architecture incrementally, without a big-bang rewrite? {#migrate-existing-monolith-hexagonal-architecture}
Start at the seams that already exist naturally — pick one bounded, well-understood module
(often the one changing most often, since that's where the payoff compounds fastest) and define
its ports first: what does this module need from the outside world, and what does it offer? Move
its business logic behind those interfaces without changing behavior, backfill adapter
implementations for what's already there (the existing JPA repository becomes the first
implementation of a new port interface), and add a characterization test suite first if one
doesn't exist, so the refactor has a safety net. Repeat module by module; the mistake to avoid is
attempting to define the "final" domain model for the whole system up front — that's exactly the
kind of big design-up-front effort that stalls halfway through a migration and never ships. Use
an ArchUnit rule from day one on the *converted* modules to prevent regression, even while
unconverted modules still violate it.

**Example:**

```java
// Step 1: characterization test pins current behaviour before touching anything.
@Test void invoiceTotalsUnchanged() { assertEquals(new BigDecimal("118.00"), billing.total(sampleCart())); }

// Step 2: extract a port; the existing JPA code becomes its first adapter.
interface InvoiceStore { Invoice load(long id); }                 // new port in billing.application
@Repository class JpaInvoiceStore implements InvoiceStore { /* old repository code, moved */ }

// Step 3: lock the converted module with ArchUnit; unconverted modules are not checked yet.
@ArchTest static final ArchRule billingIsClean = noClasses().that().resideInAPackage("..billing.domain..")
    .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..");
```

#### Q112. 🔴 Design a plugin-style extension system in Spring so new behavior can be added without modifying existing code. {#design-plugin-style-extension-system}
Define an interface (a port) representing the extension point — e.g. `NotificationChannel` with
`send(Notification)` and `supports(ChannelType)`. Let Spring's component scanning collect every
implementation automatically via `List<NotificationChannel>` injected into a dispatcher bean,
and have the dispatcher select the right one(s) by calling `supports()` rather than hard-coding a
type check. Adding email, SMS, and push notification support is then a matter of adding three
new `@Component`-annotated classes — the dispatcher code doesn't change, satisfying the
open/closed principle. If plugins need to be truly external (loaded from separate jars at
runtime, not compiled into the main artifact), Spring's own class scanning won't reach across
classloader boundaries cleanly — that's the point where `ServiceLoader` or an explicit plugin
framework (with its own classloader-per-plugin strategy) becomes necessary instead.

**Example:**

```java
interface NotificationChannel {
    boolean supports(ChannelType type);
    void send(Notification n);
}
@Component class EmailChannel implements NotificationChannel { /* supports(EMAIL) ... */ }
@Component class SmsChannel   implements NotificationChannel { /* supports(SMS)   ... */ }

@Service
class Notifier {
    private final List<NotificationChannel> channels;          // Spring injects every implementation
    Notifier(List<NotificationChannel> channels) { this.channels = channels; }

    void notify(Notification n) {
        channels.stream().filter(c -> c.supports(n.type())).forEach(c -> c.send(n));
    }
}
// Adding PushChannel = one new @Component; Notifier is untouched.
```

*See also:* [Design Patterns Q52](design-patterns.md#design-plugin-architecture-using-strategy) for the framework-agnostic Strategy + Factory + registry design.

#### Q113. 🔴 How do you decide between an AOP-based cross-cutting concern (like `@Transactional`, `@Cacheable`, or a custom annotation) and writing it explicitly in the method body? {#decide-aop-based-cross-cutting}
AOP earns its cost when the concern is genuinely orthogonal to business logic and applies
uniformly across many methods with the same rule — transactions, caching, and audit logging are
the textbook cases because the "how" is identical everywhere it's used and the annotation makes
the intent visible at the call site. The cost is real, though: AOP introduces the proxy
limitations from Q56/Q55/Q54 (self-invocation, private methods, `final` classes), makes the actual
execution flow less obvious from reading the method body alone, and can surprise a maintainer
who doesn't know the annotation triggers a whole aspect. Prefer explicit code when the concern
varies meaningfully case-by-case, when debuggability during an incident matters more than
DRY-ness, or when the team has already been burned by an AOP proxy gotcha in this exact codebase
— explicit code that says exactly what it does is sometimes the more senior choice, not the
less sophisticated one.

**Example:**

```java
// Good AOP fit: identical rule everywhere, intent visible at the call site.
@Cacheable("rates") BigDecimal rate(String ccy) { return client.fetch(ccy); }

// Better explicit: the rule varies per case and must be debuggable during an incident.
BigDecimal price(Order o) {
    var cached = cache.get(o.id());
    if (cached != null && !o.isVip()) return cached;      // VIP orders always recomputed
    var p = pricing.compute(o);
    if (!o.isVip()) cache.put(o.id(), p);
    return p;
}
// Annotation form would hide the VIP exception in a SpEL `condition = "!#o.vip"` that few will find.
```

#### Q114. 🔴 How do you use application events inside a Spring monolith, and what's the catch with `@TransactionalEventListener`? {#application-events-inside-spring-monolith}
`ApplicationEventPublisher` lets a service announce "OrderPlaced" without knowing who cares
(email, inventory, analytics), which decouples modules inside a monolith and is the natural
stepping-stone toward hexagonal ports (Q106, Q108) and, later, messaging. A plain `@EventListener`
runs *synchronously, on the publisher's thread, inside its transaction* — so a listener
failure rolls back the order, and a slow listener slows the request. That is rarely what you
want for side effects. `@TransactionalEventListener` (default phase `AFTER_COMMIT`) fixes the
first half: the listener runs only if the transaction actually committed, so no confirmation
email goes out for an order that rolled back. Its catch is the mirror image: by
`AFTER_COMMIT` the original transaction is over, so a listener that writes to the database is
**not** covered by any transaction — `@Transactional` on it is ignored unless it is
`REQUIRES_NEW` — and if the listener fails, or the JVM dies between commit and dispatch, the
event is **lost**, because it lived only in memory. If the side effect must not be lost (billing,
an integration event to another service), persist the intent in the same transaction and deliver
it separately: the **outbox pattern** ([Messaging Q27](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve)) — or, in a modular monolith, Spring
Modulith's event publication registry, which stores events until their listeners complete. My
guideline: `@EventListener` for in-transaction, must-succeed-together reactions; 
`@TransactionalEventListener(AFTER_COMMIT)` for best-effort side effects (cache eviction,
notifications); an outbox for anything with a durability requirement. Add `@Async` (with a
bounded executor, Q92) if the listener is slow, accepting that ordering and the security context
are no longer guaranteed.

**Example:**

```java
record OrderPlaced(long orderId) {}

@Service
class OrderService {
    private final ApplicationEventPublisher events;
    @Transactional
    void place(Order o) { orders.save(o); events.publishEvent(new OrderPlaced(o.getId())); }
}

@Component
class Mailer {
    @TransactionalEventListener            // phase = AFTER_COMMIT by default
    void on(OrderPlaced e) { /* runs only if the order committed; lost if the JVM dies right now */ }

    @TransactionalEventListener
    @Transactional(propagation = Propagation.REQUIRES_NEW)   // needed to write to the DB from here
    void audit(OrderPlaced e) { auditRepo.save(new AuditRow(e.orderId())); }
}
```

#### Q115. 🟡 What is Spring Modulith and when would you pick it over microservices? {#spring-modulith}
**Spring Modulith** helps build a **modular monolith**: one deployable split into **modules** (top-level packages, e.g. `orders`, `billing`, `inventory`), each exposing a small API and hiding its internals. It **verifies** the structure in a test (no cycles, no access to another module's internal package), generates **documentation diagrams**, supports **module-level integration tests**, and provides **event publication registry**: events published with `ApplicationEventPublisher` are persisted and **retried until the listener succeeds** (an in-process outbox). You get clear boundaries and a path to extract a module into a service later, without the network, deployment and consistency cost of microservices from day one.

**Example:**

```java
class ModularityTests {
    @Test void verifyModules() { ApplicationModules.of(ShopApplication.class).verify(); }   // fails on illegal dependency
}

// orders publishes, billing reacts: no direct dependency from orders to billing
@Service class OrderService { void place(Order o) { orders.save(o); events.publishEvent(new OrderPlaced(o.id())); } }
@Component class BillingListener { @ApplicationModuleListener void on(OrderPlaced e) { invoices.create(e.orderId()); } }
```

**Why it's a trap:** "modular monolith" without the verification test decays into a big ball of mud in months; and choosing microservices for a 6-person team with one database creates distributed problems without the independent-scaling benefit. See also [Q111](#migrate-existing-monolith-hexagonal-architecture).

#### Q116. 🔴 How would you design multi-tenancy in a Spring Boot / JPA application, and what are the traps? {#design-multi-tenancy-spring-boot}
There are three isolation models, and the choice is a business decision before it is a technical
one. **Database-per-tenant** gives the strongest isolation, per-tenant backup/restore and
noisy-neighbour control, but costs one connection pool per tenant and an operational burden that
grows linearly (hundreds of tenants = hundreds of pools and migrations to run). **Schema-per-tenant**
(PostgreSQL schemas) shares the server but still isolates data and lets you `SET search_path`
per connection; it is a good middle ground until the number of tenants reaches the thousands
and schema migrations become the bottleneck. **Shared schema with a `tenant_id` discriminator**
is the cheapest and scales to many small tenants, but isolation is only as strong as every
query's `WHERE tenant_id = ?` — one forgotten filter is a cross-tenant data leak — so back it
with database-level protection: PostgreSQL **row-level security** with the tenant set per
transaction, and Hibernate's `@TenantId` (6.x) or a filter so application code cannot forget it.
In Spring the plumbing is the same for the first two: resolve the tenant early (a servlet filter
reading a JWT claim or subdomain), store it in a request-scoped holder, and use an
`AbstractRoutingDataSource` or Hibernate's `CurrentTenantIdentifierResolver` +
`MultiTenantConnectionProvider` to pick the connection. The traps: (1) **context propagation** —
the tenant lives in a `ThreadLocal`, so `@Async`, scheduled jobs and message consumers lose it
just like the `SecurityContext` (Q93); a background job must set the tenant explicitly and clear
it in `finally`. (2) **Caches** — `@Cacheable` keys must include the tenant id or tenant A reads
tenant B's cached value (see Q60 for the related cached-object pitfall). (3) **Pool sizing** with
per-tenant pools. (4) **Migrations** must be run across all schemas/databases and be re-runnable
(Flyway per tenant, [Persistence Q63](persistence-sql-postgres.md#safe-process-schema-migration-production)). (5) **Tests**: an automated test that requests the same
resource as two tenants and asserts isolation is the only reliable regression net. I would start
with the shared-schema + RLS design unless a customer contract demands physical isolation, and
keep the tenant resolver behind one interface so a large customer can later be moved to its own
database without touching business code.

**Example:**

```java
// Shared schema + Hibernate 6 discriminator: tenant_id is added to every query/insert automatically.
@Entity class Invoice {
    @Id Long id;
    @TenantId String tenantId;
}
@Component class TenantResolver implements CurrentTenantIdentifierResolver<String> {
    public String resolveCurrentTenantIdentifier() { return TenantContext.get(); }   // ThreadLocal holder
    public boolean validateExistingCurrentSessions() { return true; }
}
// Background job: set and ALWAYS clear the tenant.
TenantContext.set(tenantId);
try { job.run(); } finally { TenantContext.clear(); }
```

```sql
-- Defence in depth (PostgreSQL row-level security), tenant set per transaction:
ALTER TABLE invoice ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoice USING (tenant_id = current_setting('app.tenant'));
-- per transaction: SELECT set_config('app.tenant', 'acme', true);
```

## Part 9. Operating Spring Boot in production

Observing, packaging and running the service.

### Observability, packaging and runtime

#### Q117. 🟡 Which Actuator endpoints matter in production, and what should you be careful about exposing? {#actuator-endpoints-matter-production-careful}
**Answer:** `/actuator/health` (liveness/readiness for orchestrators), `/actuator/metrics`
(feeds Prometheus/monitoring), `/actuator/info` (build/version metadata), `/actuator/loggers`
(change log levels live without a redeploy — invaluable mid-incident), `/actuator/prometheus` if
the metrics registry is configured for it. The trap: several endpoints (`/actuator/env`,
`/actuator/beans`, `/actuator/heapdump`, `/actuator/mappings`) expose internal configuration,
environment variables (potentially including secrets), and application structure — these should
never be exposed unauthenticated on a public network, and most teams restrict Actuator to an
internal-only port or gate it behind Spring Security entirely.

**Example:**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, loggers
        # deliberately NOT included: env, beans, heapdump, mappings, shutdown
  endpoint:
    health:
      show-details: when-authorized
```

**Why it's a trap:** the default Spring Boot Actuator starter historically exposed only
`health` and `info` over HTTP, which lulls teams into thinking "the defaults are safe" — but the
moment someone adds `include: "*"` for convenience during debugging (and forgets to revert it),
`/actuator/env` can leak database passwords and API keys straight to the internet.

#### Q118. 🟡 How do you instrument a Spring Boot service with Micrometer, and what's the cardinality trap? {#instrument-spring-boot-service-micrometer}
**Answer:** Spring Boot Actuator auto-configures **Micrometer**: HTTP server and client timings, JVM, pool, cache and
Kafka metrics, exported to Prometheus, Datadog or OTLP. Add business metrics with `Counter`, `Timer` and
`DistributionSummary` (or `@Timed`/`@Counted`), and use the **Observation API** (`@Observed`, `ObservationRegistry`) to
produce a metric **and** a trace span from one instrumentation point; Micrometer Tracing propagates trace ids into
logs. Every distinct **tag combination is a separate time series**, so tags must have bounded values: status, method,
URI *template*, tenant tier. Never use user ids, order ids, raw URLs or exception messages as tags. Use histograms or
SLO buckets for latency percentiles that can be aggregated across instances.

**Example:**

```java
Counter.builder("orders.created")
       .tag("channel", order.channel().name())        // ✅ few values
       // .tag("customerId", id)                      // ⛔ one series per customer
       .register(registry).increment();

Timer.builder("payment.authorize").publishPercentileHistogram().register(registry)
     .record(() -> gateway.authorize(request));
```

**Why it's a trap:** a single high-cardinality tag can create millions of series, crash the metrics backend or
multiply its bill, and it usually shows up weeks after the deploy as traffic grows.

#### Q119. 🟡 How do you trace a request across several services with Micrometer Tracing? {#micrometer-tracing-distributed}
A **trace** is one user request; it is made of **spans** (one per service call or DB query) that share a **trace id**. **Micrometer Tracing** (replacing Spring Cloud Sleuth in Boot 3) creates spans automatically for HTTP server/client, messaging and JDBC, **propagates the trace id** in headers (W3C `traceparent`) and exports to **OpenTelemetry** / Zipkin / Tempo. The trace id also goes into the log MDC, so you can search the logs of every service for one request. Setup: `micrometer-tracing-bridge-otel` + an OTLP exporter, `management.tracing.sampling.probability` (1.0 in dev, 0.05–0.1 in prod).

**Example:**

```yaml
management:
  tracing.sampling.probability: 0.1
  otlp.tracing.endpoint: http://otel-collector:4318/v1/traces
logging.pattern.correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

```java
// Use the RestClient.Builder / WebClient.Builder BEAN so the trace header is added automatically:
@Bean RestClient restClient(RestClient.Builder builder) { return builder.build(); }   // not RestClient.create()
```

**Why it's a trap:** `new RestTemplate()` or `RestClient.create()` bypasses the instrumented builder, so the trace stops at that hop; and 100% sampling in production costs money and CPU. See [S15](#bug-spans-multiple-microservices-unclear) and [Observability](observability.md).

#### Q120. 🟡 How do you package a Spring Boot app in a Docker image and shut it down gracefully? {#docker-image-buildpacks-graceful-shutdown}
Three options: (1) **Cloud Native Buildpacks**: `./mvnw spring-boot:build-image` builds an optimised, layered, non-root image with no Dockerfile. (2) A **Dockerfile** with a layered jar (`java -Djarmode=tools extract --layers`) so dependencies sit in a cached layer and only your classes change per build. (3) **Jib** (no Docker daemon). Runtime: use a JRE base image, run as **non-root**, size the heap from the container limit (`-XX:MaxRAMPercentage=75`), and enable **graceful shutdown** so a rolling deploy doesn't drop in-flight requests.

**Example:**

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/extracted/dependencies/ ./
COPY target/extracted/application/ ./
USER 10001
ENTRYPOINT ["java","-XX:MaxRAMPercentage=75","-jar","app.jar"]
```

```yaml
server.shutdown: graceful
spring.lifecycle.timeout-per-shutdown-phase: 25s     # < terminationGracePeriodSeconds (30s on K8s)
management.endpoint.health.probes.enabled: true      # /actuator/health/liveness and /readiness
```

**Why it's a trap:** the JVM sizing its heap from the **host** memory gets OOM-killed by the container limit; and a missing `preStop` sleep/readiness handling still sends traffic to a pod that is stopping ([S16](#deployment-causes-burst-failed-requests)).

#### Q121. 🟡 What does GraalVM native image bring to Spring Boot, and what does it cost? {#graalvm-native-image-spring}
Spring Boot 3 can compile the app **ahead of time** into a native executable (`./mvnw -Pnative native:compile` or buildpacks with `BP_NATIVE_IMAGE=true`). Gains: **start in tens of milliseconds**, **low memory**: good for serverless, scale-to-zero and small pods. Costs: **long build** (minutes, lots of RAM), a **closed-world** model (reflection, proxies, resources must be known at build time; Spring's AOT engine generates the hints, libraries without hints break), no dynamic class loading, lower **peak throughput** than a warmed-up JIT, harder debugging. Alternatives with less pain: **CDS/AppCDS** and **Project CRaC** for faster JVM start, **lazy initialization**, trimming dependencies.

**Example:**

```java
@RegisterReflectionForBinding(LegacyDto.class)   // tell the AOT compiler about reflection it can't see
@SpringBootApplication class App {}
```

**Why it's a trap:** choosing native "because faster" for a long-running steady-state service where the JIT gives better throughput; and discovering at runtime (not build time) that a reflection-heavy library fails, so run the test suite **against the native binary** in CI. Related: [S13](#application-startup-time-has-crept).

#### Q122. 🟡 What changes with virtual threads (`spring.threads.virtual.enabled`) in Spring Boot? {#virtual-threads-spring-boot}
Java 21 **virtual threads** are cheap threads managed by the JVM: a blocked virtual thread (waiting on JDBC, HTTP) frees its carrier OS thread. In Boot 3.2+, `spring.threads.virtual.enabled=true` makes Tomcat, `@Async`, `@Scheduled` and others use them: you keep the **simple blocking MVC code** and still handle thousands of concurrent requests, which removes most of the reason to go reactive. Remaining limits: the **database pool** (a 10-connection Hikari pool still allows only 10 concurrent queries), downstream capacity, **pinning** (a blocking call inside `synchronized` pins the carrier on Java 21: use `ReentrantLock`; fixed for most cases in Java 24), and `ThreadLocal`-heavy code. Details: [Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux).

**Example:**

```yaml
spring.threads.virtual.enabled: true     # one line: Tomcat uses a virtual thread per request
spring.datasource.hikari.maximum-pool-size: 30   # now THIS is the real concurrency limit
```

**Why it's a trap:** "virtual threads make everything faster": they improve **concurrency of waiting**, not CPU-bound work; unbounded concurrency can now overwhelm the database or a partner API, so keep **bulkheads / rate limits** in front of scarce resources.

## 🎯 Real-world scenarios

### S1. A service works perfectly in local development but fails immediately after deployment {#service-perfectly-local-development-but}
- **Symptoms:** All local and CI tests pass; the same jar fails to start, or starts but errors on
  first request, once deployed to a real environment.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Compare configuration first, not code — check active profile
  (`spring.profiles.active`), environment variables, and whichever `application-{profile}.yml`
  is actually being loaded in that environment (Q21's precedence order). Check for
  environment-specific resources assumed to exist (a database, a secrets file, a network path)
  that simply aren't reachable from the deployed environment the way they are from a developer's
  machine.
- **Example:**

  ```yaml
  # application.yml, checked into the repo — a "dev" profile pointing at an in-memory DB.
  spring:
    profiles:
      active: dev
  ---
  spring:
    config:
      activate:
        on-profile: dev
    datasource:
      url: jdbc:h2:mem:testdb   # fine for local dev, and silently still active if
                                 # SPRING_PROFILES_ACTIVE=prod is never set on deploy
  ```

- **Resolution:** Once the actual missing/different config or unreachable dependency is
  identified, fix the specific gap — usually a missing environment variable, an unresolved
  connection string, or a firewall/network policy blocking a call that worked locally.
- **Prevention:** Keep environments as close to identical as practical (same containerized
  runtime locally and in production via Docker, see [Full Stack & DevOps](fullstack-devops-k8s.md)), and fail fast and loudly at
  startup (a health check or `@PostConstruct` sanity check) rather than on first user-facing
  request.

</details>

### S2. A REST API is slow, but only in production — the same endpoint is fast locally and in staging {#rest-api-slow-but-only}
- **Symptoms:** p99 latency in production is far worse than staging for an endpoint whose logic
  hasn't changed, and it's not consistently slow — it varies.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Production has data volume and concurrency staging doesn't — check whether the
  slow path involves a database query whose execution plan degrades with real data size (missing
  index that didn't matter on a small staging dataset), or whether it's contention (Q7, [Java S16](java-core-jvm.md#throughput-flattens-under-high-concurrency)) only reproducible under production's actual concurrent load.
  Distributed tracing (S15) or an APM tool's flame graph will usually localize the slow span
  directly.
- **Example:**

  ```sql
  -- Fast in staging (10k rows) — a full scan there is invisible at that size.
  select * from orders where customer_id = ?;

  -- Same query in production (50M rows): explain confirms a sequential scan,
  -- because customer_id was never indexed.
  -- Seq Scan on orders (cost=0.00..812345.00 rows=1 width=128)

  create index idx_orders_customer_id on orders(customer_id); -- the actual fix
  ```

- **Resolution:** Add the missing index, fix the N+1 query (Q46), or address the specific
  contention point once identified from the trace — resist the urge to guess and optimize
  something the trace didn't actually implicate.
- **Prevention:** Load-test with production-scale data volume before shipping a new query path,
  and keep distributed tracing enabled by default in production so this diagnosis takes minutes,
  not a multi-day investigation.

</details>

### S3. Changes to `application.properties` don't seem to take effect after a config update {#changes-application-properties-don-seem}
- **Symptoms:** A configuration value was changed and redeployed, but the running application
  still behaves according to the old value.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check the precedence order (Q21) — a higher-priority source (an environment
  variable set on the container, a command-line argument baked into the startup script) may be
  overriding the file that was edited. Also check whether the *wrong profile* is active, so the
  edited file isn't even the one being loaded, or whether the deployment actually shipped the new
  config (a stale container image, a config baked in at build time rather than mounted at
  runtime).
- **Example:**

  ```bash
  # application.properties was edited and redeployed:
  # app.timeout=9000

  # ...but the container's own environment still sets the old value, which wins:
  $ env | grep APP_TIMEOUT
  APP_TIMEOUT=3000   # an OS env var beats the properties file every time (Q21)
  ```

- **Resolution:** Once the actual active source is identified, edit that one — or, if the design
  goal is "config should always come from this one file," remove the higher-priority override
  causing the conflict.
- **Prevention:** Log the active profile and a summary of key config values at startup, and
  standardize on one clear source of truth per environment (e.g. "container env vars always win,
  and that's the only place secrets/env-specific values are set") so this ambiguity doesn't
  recur.

</details>

### S4. A Spring Boot service crashes or becomes unresponsive under heavy traffic {#spring-boot-service-crashes-becomes}
- **Symptoms:** The service handles normal load fine but crashes, restarts, or stops responding
  entirely once traffic crosses some threshold.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Distinguish resource exhaustion (heap — [Java S1](java-core-jvm.md#production-service-throws-outofmemoryerror-java); thread pool —   [Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread), S7 below; connection pool — S7 below) from an actual bug that only triggers
  under concurrency (a race condition, Q7's singleton mutable-state trap). Metrics and a thread
  dump taken *during* the incident (not after restart, which loses the evidence) distinguish
  these quickly.
- **Example:**

  ```text
  "http-nio-8080-exec-142" #142 waiting for monitor entry
     java.lang.Thread.State: BLOCKED (on object monitor)
     at com.example.ReportService.generate(ReportService.java:22)
     - waiting to lock <0x000000076ab62208> (a com.example.ReportService)
  # 140+ request threads BLOCKED on the same singleton's monitor — Q7's mutable-field
  # trap turning into a full request-handling stall under real concurrency.
  ```

- **Resolution:** Depends entirely on which resource is exhausted — scale the relevant pool/
  heap/instance count, or fix the concurrency bug if that's what a thread dump actually shows.
- **Prevention:** Load-test to find the actual breaking point before production traffic finds it,
  and put circuit breakers (Q98) and rate limiting in front of the service so a traffic spike
  degrades gracefully instead of crashing outright.

</details>

### S5. The application context fails to start with a "no unique bean" or bean conflict error {#application-context-fails-start-unique}
- **Symptoms:** Startup fails with `NoUniqueBeanDefinitionException` or similar, usually right
  after adding a second implementation of an interface that used to have exactly one.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Spring can't decide which bean to inject when more than one candidate matches
  an injection point's type with no further qualification — this is a design signal, not just a
  wiring bug, since it means the code was written assuming there'd only ever be one
  implementation.
- **Example:**

  ```text
  Parameter 0 of constructor in com.example.OrderController required a single bean,
  but 2 were found:
      - creditCardPayment
      - payPalPayment
  ```

  ```java
  // Fix: be explicit about intent instead of leaving it ambiguous.
  @Primary
  @Component class CreditCardPayment implements Payment { }

  // or, if the consumer genuinely wants all of them (Q110's Strategy pattern):
  OrderController(List<Payment> payments) { ... }
  ```

- **Resolution:** If genuinely one should be the default, mark it `@Primary`. If the consumer
  needs a *specific* one, use `@Qualifier("beanName")`. If the consumer actually wants *all* of
  them, change the injection point from the interface type to `List<Interface>` instead of
  fighting the ambiguity.
- **Prevention:** When adding a second implementation of an existing interface, immediately
  check every injection point of that interface and decide deliberately (primary, qualified, or
  collected as a list) rather than letting the compiler/container error force a rushed fix.

</details>

### S6. An API endpoint intermittently returns `401 Unauthorized` for requests that should be authenticated {#api-endpoint-intermittently-returns-401}
- **Symptoms:** The same client, same credentials, sometimes gets a successful response and
  sometimes gets `401`, with no obvious pattern from the client side.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Common causes in a Spring Security context: token expiry racing with request
  timing (a token that expires mid-session, especially short-lived JWTs without proper refresh
  handling); the security context not propagating across an async boundary (Q93's `@Async`
  scenario, if the endpoint does async work before the security check); or a load-balanced
  deployment where session-based auth isn't actually shared/sticky across instances, so a request
  landing on a different instance than the one that authenticated it appears unauthenticated.
- **Example:**

  ```java
  @Async
  public void enforceAndAudit(String userId) {
      // SecurityContextHolder is empty on this thread (Q93) — an authorization check
      // placed here fails unpredictably, only on requests that happen to hit this path.
      if (SecurityContextHolder.getContext().getAuthentication() == null) {
          throw new AccessDeniedException("no security context on async thread");
      }
  }
  ```

- **Resolution:** Fix token refresh logic and expiry buffers for the first cause; apply
  `DelegatingSecurityContextAsyncTaskExecutor` for the second; move to stateless
  (JWT-based, not session-based) authentication or shared session storage for the third.
- **Prevention:** Prefer stateless authentication for horizontally-scaled services specifically
  to avoid the sticky-session class of bug, and add explicit tests for auth behavior across
  async code paths.

</details>

### S7. Requests start failing with database connection pool exhaustion errors under moderate load {#requests-start-failing-database-connection}
- **Symptoms:** Errors like "connection is not available, request timed out" from the connection
  pool (HikariCP by default), correlating with periods of higher-than-usual request volume that
  aren't extreme.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check for connections being held longer than necessary — a common cause is a
  `@Transactional` method doing slow non-database work (an external API call) *inside* the
  transaction boundary, holding a connection the whole time it's waiting on something unrelated.
  Also check the pool size itself against actual concurrent demand, and check for leaked
  connections (a manually-managed `Connection` not closed in a `finally`/try-with-resources on
  an exception path).
- **Example:**

  ```java
  @Transactional
  public void placeOrder(Order order) {
      repository.save(order);          // DB connection acquired for the transaction
      shippingClient.notify(order);    // slow external HTTP call — the connection stays
                                        // checked out for its entire duration, for no reason
  }

  // Fix: move the external call outside the transactional boundary.
  public void placeOrder(Order order) {
      saveOrder(order);                // short transaction — connection released quickly
      shippingClient.notify(order);    // no DB connection held while waiting on the network
  }
  @Transactional
  void saveOrder(Order order) { repository.save(order); }
  ```

- **Resolution:** Move non-database work outside the transaction boundary so connections are held
  only as long as actually needed, fix any connection leak, and size the pool deliberately (not
  just to the largest number that "feels safe") against measured concurrent demand.
- **Prevention:** Keep `@Transactional` methods focused purely on database work, and monitor
  connection pool active/idle/pending metrics so exhaustion is visible as a trend before it
  becomes an outage.

*See also:* [Persistence Q75](persistence-sql-postgres.md#size-hikaricp-connection-pool-common) (pool sizing) and [Persistence S4](persistence-sql-postgres.md#requests-fail-database-own-too) (the database's own connection limit).

</details>

### S8. Calls to a downstream microservice occasionally fail, and those failures cascade into unrelated parts of the system going down too {#calls-downstream-microservice-occasionally-fail}
- **Symptoms:** One downstream dependency becomes slow or flaky, and shortly after, seemingly
  unrelated features in the calling service start failing or timing out too.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is the classic cascading-failure pattern — callers block waiting on the
  slow dependency, exhausting a shared thread pool ([Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread)) that other, healthy request
  paths also depend on, so one dependency's slowness takes down capacity for everything.
- **Example:**

  ```java
  // No timeout configured at all — a hung downstream can block this thread forever.
  public Inventory checkInventory(String sku) {
      return restTemplate.getForObject("/inventory/" + sku, Inventory.class);
  }

  // Fix: an explicit timeout plus a circuit breaker (Q98), so one flaky dependency
  // fails fast instead of exhausting the shared request-handling thread pool.
  RestTemplate client = restTemplateBuilder
      .setConnectTimeout(Duration.ofSeconds(2))
      .setReadTimeout(Duration.ofSeconds(2))
      .build();
  ```

- **Resolution:** Add a circuit breaker (Q98) around the specific call so failures there fail
  fast instead of piling up threads, add a sensible timeout (never call a downstream service with
  no timeout at all), add retry with backoff for transient failures specifically (not for every
  failure indiscriminately — retrying a genuinely down service just adds more load to it), and
  isolate the thread pool used for that call from the pool serving unrelated requests (bulkhead
  pattern) so its exhaustion can't starve everything else.
- **Prevention:** Treat "what happens when this downstream call is slow or down" as a required
  design question for every new external call, not an afterthought once it causes an incident.

</details>

### S9. Users report seeing old/stale behavior for a while after a new version is deployed {#users-report-seeing-old-stale}
- **Symptoms:** A bug fix or feature change is deployed, but some users report the old behavior
  persisting for minutes to hours afterward.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check for a rolling deployment where old and new instances briefly serve traffic
  simultaneously (expected, temporary, and usually fine) versus a genuine caching layer (CDN,
  HTTP cache headers, an application-level cache like `@Cacheable`) still serving pre-deploy
  responses well past when the rollout finished.
- **Example:**

  ```java
  @Cacheable("pricingRules")
  public PricingRule getRule(String sku) { return repository.findRule(sku); }
  // A fix to the pricing logic was deployed, but this cache has no TTL and nothing
  // evicts it on deploy — it keeps serving the pre-fix PricingRule for hours.

  // Fix: evict explicitly whenever the underlying rule changes.
  @CacheEvict(value = "pricingRules", allEntries = true)
  public void onPricingRulesChanged() { }
  ```

- **Resolution:** For rolling-deploy overlap, this is often expected and self-resolves — confirm
  the rollout actually completed. For a caching issue, either invalidate the relevant cache keys
  on deploy, shorten the TTL for data that changes with releases, or add a cache-busting
  mechanism (versioned URLs/ETags) tied to the deployed version.
- **Prevention:** Document expected propagation time for each caching layer in the stack so "is
  this actually a bug" has a fast answer, and prefer short TTLs plus explicit invalidation over
  long TTLs for anything that changes with deployments.

</details>

### S10. A secrets scanner (or a security review) flags database credentials committed in `application.properties` {#secrets-scanner-security-review-flags}
- **Symptoms:** Database passwords, API keys, or other secrets are found in plaintext in a
  properties/YAML file checked into version control.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is a straightforward but urgent finding — anyone with repository access
  (including, for a public repo, the entire internet, plus anyone who ever cloned it, since git
  history retains deleted content) has the credential.
- **Example:**

  ```properties
  # application.properties — committed to the repo, visible in every clone and every
  # past commit even after it's later "removed" from the latest revision.
  spring.datasource.password=Sup3rSecret!
  ```

  ```bash
  # Rotate immediately, then move it out of version control entirely.
  export SPRING_DATASOURCE_PASSWORD=$(vault kv get -field=password secret/db)
  ```

- **Resolution:** Rotate the exposed credential immediately — removing it from the current file
  is not sufficient, since it remains in git history. Move secrets to environment variables
  injected at deploy time, or a dedicated secrets manager (Vault, AWS Secrets Manager, or the
  orchestrator's native secrets mechanism), referenced from configuration rather than embedded in
  it. Scrub git history if the exposure is severe enough to warrant it (coordinate this
  carefully — rewriting history affects every clone).
- **Prevention:** Add a pre-commit or CI secrets scanner so this can't merge in the first place,
  and treat "secrets never live in version control, full stop" as a non-negotiable rule enforced
  by tooling, not just code review discipline.

</details>

### S11. A `@Transactional` method fails partway through — what actually happens to the changes already made? {#transactional-method-fails-partway-happens}
- **Symptoms:** A multi-step operation inside a transaction (update A, then update B, then B
  fails) — the question is what state the database ends up in.
- **Diagnosis/explanation:** By default, Spring rolls back the *entire* transaction on an
  unchecked exception (any `RuntimeException`) — none of the changes persist, including the
  earlier successful update to A, because the whole block is atomic. Critically, Spring does
  **not** roll back by default on a *checked* exception — that requires explicitly configuring
  `@Transactional(rollbackFor = Exception.class)` or the specific checked type, which is a common
  and dangerous gotcha: a team assumes any exception rolls back the transaction, then a checked
  exception path silently commits a half-completed operation.
- **Example:**

  ```java
  @Transactional
  public void transfer(Account from, Account to, BigDecimal amount)
          throws InsufficientFundsException {
      from.debit(amount);
      to.credit(amount);
      if (from.getBalance().signum() < 0) {
          throw new InsufficientFundsException(); // a CHECKED exception
          // By default this does NOT roll back — the debit above silently commits,
          // leaving `from` overdrawn with no corresponding record of why.
      }
  }

  // Fix: be explicit about which exceptions must trigger a rollback.
  @Transactional(rollbackFor = InsufficientFundsException.class)
  public void transfer(...) throws InsufficientFundsException { /* ... */ }
  ```

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Resolution:** Audit every `@Transactional` boundary that can throw a checked exception and
  confirm rollback behavior matches intent explicitly, rather than relying on the unchecked-only
  default.
- **Prevention:** Default new transactional methods to `rollbackFor = Exception.class` unless
  there's a specific, documented reason a checked exception should still commit — the
  unchecked-only default is a footgun best overridden deliberately every time.

</details>

### S12. During an incident, expected log output is missing or incomplete in production {#during-incident-expected-log-output}
- **Symptoms:** A team investigating an incident finds that the specific log lines they need
  (or any logs at all, for a window of time) simply aren't present in the log aggregation system.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check the configured log level in that environment first — a common cause is
  production running at `WARN` or `ERROR` while the missing diagnostic detail was logged at
  `DEBUG`/`INFO` and never emitted. Also check for log shipping failures (the app logged locally
  fine, but the shipper/agent forwarding logs to the aggregator was itself down or backed up) and
  for asynchronous logging appenders that can drop or delay messages under load.
- **Example:**

  ```yaml
  # production logging config — the detail the incident needs was never emitted at all.
  logging:
    level:
      root: WARN
  ```

  ```bash
  # Bump the relevant logger live, without a redeploy, to capture the next occurrence:
  curl -X POST localhost:8080/actuator/loggers/com.example.orders \
    -H 'Content-Type: application/json' -d '{"configuredLevel": "DEBUG"}'
  ```

- **Resolution:** Use `/actuator/loggers` (Q117) to bump the relevant logger to `DEBUG` live,
  without a redeploy, to capture detail on the *next* occurrence if this one is already missed;
  fix the log-shipping pipeline if that's the actual gap.
- **Prevention:** Default to `INFO` in production (not `WARN`) for anything that could matter
  during an incident, and monitor the log pipeline itself (shipping lag, drop rate) as its own
  health metric — "logs exist locally but never arrived" is otherwise invisible until you need
  them.

</details>

### S13. Application startup time has crept up significantly, slowing down deployments and autoscaling {#application-startup-time-has-crept}
- **Symptoms:** A service that used to start in a few seconds now takes 30+ seconds, which
  matters directly for rolling deployments and for autoscaling responsiveness under a traffic
  spike.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Spring Boot exposes a startup report (`spring.application.admin.enabled` /
  the auto-configuration report, or just timestamped startup logs) showing which
  auto-configuration classes and beans took the longest to initialize — usually the actual
  culprit is component scanning across an unnecessarily broad package, an eager (non-lazy) bean
  doing slow I/O at startup (warming a cache, pinging every downstream dependency), or simply
  accumulated dependencies that pulled in auto-configuration nobody uses.
- **Example:**

  ```text
  2026-09-16T10:00:01  Initializing ExecutorService 'applicationTaskExecutor'
  2026-09-16T10:00:14  Warming cache: PricingCacheWarmer  (+13.2s)   <-- the culprit
  2026-09-16T10:00:15  Tomcat started on port 8080
  ```

  ```java
  // Fix: don't block startup on a slow, non-essential warm-up.
  @EventListener(ApplicationReadyEvent.class)
  void warmCacheAfterStartup() { pricingCache.warm(); } // runs after the app is already serving
  ```

- **Resolution:** Narrow `@ComponentScan` base packages if scanning too broadly, defer genuinely
  slow initialization (move a cache warm-up to run after startup completes, not blocking it), and
  exclude unused auto-configuration classes explicitly.
- **Prevention:** Track startup time as a metric over time in CI, the same way you'd track build
  time or bundle size, so a regression is caught at the PR that introduced it rather than
  discovered months later as "it's always been kind of slow now."

</details>

### S14. A long-running background job occasionally gets killed mid-execution during a deployment {#long-running-background-job-occasionally}
- **Symptoms:** A batch job or async task that takes minutes sometimes ends up in a
  half-completed state, correlating with deployment times.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** This is a graceful-shutdown gap — the deploying orchestrator sends a termination
  signal to the old instance, and if the application doesn't wait for in-flight work to finish
  (or reject new work and drain first), a job mid-execution is simply killed along with the
  process.
- **Example:**

  ```java
  @Scheduled(fixedDelay = 60000)
  void runNightlyExport() { exportService.exportAll(); } // no checkpointing, no drain —
                                                            // a SIGTERM mid-run just kills it
  ```

  ```yaml
  server:
    shutdown: graceful
  spring:
    lifecycle:
      timeout-per-shutdown-phase: 60s
  ```

- **Resolution:** Enable graceful shutdown (`server.shutdown=graceful` in recent Spring Boot,
  with an appropriate `spring.lifecycle.timeout-per-shutdown-phase`), and for genuinely
  long-running jobs specifically, move them out of the request-handling process entirely into a
  dedicated job runner/queue consumer that can be drained independently, with checkpointing so a
  forced kill resumes rather than restarts from zero.
- **Prevention:** Treat "what happens to in-flight work during a deploy" as a required design
  question for anything long-running, the same way S8 treats downstream-call failure as a
  required question for anything calling out.

</details>

### S15. A bug spans multiple microservices, and it's unclear which service in the chain is actually responsible {#bug-spans-multiple-microservices-unclear}
- **Symptoms:** A user-facing error or latency issue clearly happens somewhere in a multi-service
  request chain, but each individual service's own logs look unremarkable in isolation.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Without a shared trace ID propagated across every hop, each service's logs are
  isolated islands with no way to correlate "this specific user request" across all of them —
  the diagnosis *is* the gap: distributed tracing isn't in place, or the trace context isn't
  being propagated across one specific hop (often a message queue boundary, where trace headers
  don't automatically carry over the way HTTP headers do with the right instrumentation).
- **Example:**

  ```text
  service-a: traceId=abc123 spanId=001  -- HTTP call to service-b, headers propagated
  service-b: (no trace context)         -- consumed from a Kafka message instead,
                                            headers were never carried over into the payload
  # service-b's own logs look "clean" in isolation — the actual slow/broken hop is
  # invisible without a trace ID connecting the two services' logs together.
  ```

  ```java
  // Fix: propagate trace context through message metadata too, not just HTTP headers.
  record OrderEvent(String orderId, String traceId, String spanId) { }
  ```

- **Resolution:** Instrument the chain with a tracing standard (OpenTelemetry, propagating trace/
  span IDs through HTTP headers and, deliberately, through message metadata for async hops),
  ship traces to a backend (Jaeger, Zipkin, or a vendor APM), and use the resulting trace to
  pinpoint which specific hop introduced the latency or error.
- **Prevention:** Make distributed tracing part of the baseline for every new service from day
  one, not something retrofitted after the first cross-service incident that couldn't be
  diagnosed — retrofitting it consistently across every hop, including async ones, is far more
  work than building it in from the start.

</details>

### S16. A deployment causes a burst of failed requests for the few seconds around the old instance stopping {#deployment-causes-burst-failed-requests}
- **Symptoms:** Error rate spikes briefly, specifically during each rolling deployment, for
  requests that happened to be in flight when an old instance was terminated.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The orchestrator is likely sending `SIGTERM` and then a hard kill shortly after,
  with the application not given (or not using) time to stop accepting new connections, finish
  in-flight requests, and deregister from the load balancer *before* the process actually exits.
- **Example:**

  ```yaml
  server:
    shutdown: graceful
  # Kubernetes: give the app time to deregister from the service mesh/load balancer
  # BEFORE the SIGTERM that actually stops it is even sent.
  lifecycle:
    preStop:
      exec:
        command: ["sh", "-c", "sleep 5"]
  ```

- **Resolution:** Enable Spring Boot's graceful shutdown so in-flight requests are allowed to
  complete before the JVM exits, ensure the load balancer/service mesh deregisters the instance
  *before* traffic is cut (not simultaneously), and give the orchestrator's termination grace
  period enough margin for both steps to actually finish (a `preStop` hook adding a short delay
  before `SIGTERM` is a common Kubernetes-specific fix — see [Full Stack & DevOps S5](fullstack-devops-k8s.md#deployment-causes-burst-errors-specifically)).
- **Prevention:** Treat zero-downtime deployment as a tested property, not an assumption — a
  simple load test that keeps sending traffic through a deployment and asserts zero failed
  requests catches a graceful-shutdown regression immediately, rather than it being discovered as
  a recurring blip nobody investigated.

</details>

### S17. `LazyInitializationException` appears in production right after a "harmless" cleanup {#lazyinitializationexception-appears-production-right-after}
- **Symptoms:** After a release that set `spring.jpa.open-in-view=false` (to fix a pool-exhaustion
  warning, Q47), several endpoints start returning `500` with
  `org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role
  Order.lines: could not initialize proxy - no Session`. Tests that call the service directly
  all pass.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The message is precise: something touched a lazy association after the session
  was closed. Read the stack trace bottom-up: the access happens in the controller layer or in Jackson's
  `BeanSerializer` — code that ran only because OSIV used to keep the session open for the whole
  request. Unit tests of the service pass because they never serialize the result. List every
  entity that leaves a service method and every lazy collection it exposes; each one is either a
  missing fetch or a design leak.
- **Example:**

  ```java
  @Transactional(readOnly = true)
  public Order find(long id) { return orders.findById(id).orElseThrow(); } // lines = lazy proxy

  @GetMapping("/orders/{id}")
  Order get(@PathVariable long id) {
      return service.find(id);        // Jackson walks order.getLines() -> no Session -> boom
  }
  ```

- **Resolution:** Do **not** re-enable OSIV or switch the association to `EAGER` (that just
  hardcodes an N+1, Q46). Load what the response needs *inside* the service, and return a DTO:

  ```java
  @Query("select new com.acme.OrderView(o.id, o.status, l.sku, l.qty) " +
         "from Order o join o.lines l where o.id = :id")
  List<OrderRow> findRows(long id);          // or @EntityGraph(attributePaths = "lines")
  ```

  Verify with a controller-level test (`@WebMvcTest`/`MockMvc` or `@SpringBootTest`) that asserts
  the JSON body and counts SQL statements (Hibernate statistics or a datasource-proxy) — the
  count should be constant, not proportional to `lines`.

- **Prevention:** Never return entities from controllers; add an integration test per endpoint
  (serialization included); keep OSIV off from the start of a project — retrofitting is far more
  painful than beginning without it.

</details>

### S18. Every scheduled job runs once per replica, so customers get duplicate emails and double charges {#every-scheduled-job-runs-once}
- **Symptoms:** After scaling from 1 to 3 pods, the nightly "send invoices" job emails each
  customer three times; a monthly billing job charges some accounts twice. Logs show the same
  job starting at the same second on every pod.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `@Scheduled` is *local to a JVM*: each instance has its own scheduler and knows
  nothing about the others, so N replicas means N executions. Confirm by grepping logs for the
  job's start line across pods with identical timestamps. It went unnoticed before because there
  was exactly one instance (or because the job was accidentally idempotent).
- **Example:**

  ```java
  @Scheduled(cron = "0 0 2 * * *")
  void sendInvoices() { invoiceService.sendAllPending(); }   // runs on EVERY pod at 02:00
  ```

- **Resolution:** Make exactly one instance win each run. Options, in order of preference: a
  Kubernetes `CronJob` (the platform guarantees one run; the job is a separate process), a
  distributed lock with **ShedLock** (a row in an existing table or Redis key acquired per run),
  or a PostgreSQL advisory lock. With ShedLock:

  ```java
  @Scheduled(cron = "0 0 2 * * *")
  @SchedulerLock(name = "sendInvoices", lockAtMostFor = "30m", lockAtLeastFor = "1m")
  void sendInvoices() { invoiceService.sendAllPending(); }
  ```

  `lockAtMostFor` protects against a crashed holder keeping the lock forever;
  `lockAtLeastFor` stops a fast job being re-run by a replica whose clock is a bit behind.
  Also make the job itself **idempotent** (mark each invoice `SENT` in the same transaction, or
  use a unique key) since a lock timeout or a pod restart can still cause a rare double run
  ([Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system)). Verify by running three replicas locally and asserting one execution per
  trigger.

- **Prevention:** Treat "how many instances run this?" as a required question for every
  `@Scheduled` method in code review; keep a scheduled-job inventory with lock name, max
  duration and idempotency notes.

</details>

### S19. Orders vanish although the code "handled" the exception and returned success {#orders-vanish-although-code-handled}
- **Symptoms:** Support reports customers who got a confirmation page but have no order. Logs
  show `WARN audit failed, continuing` followed a few milliseconds later by
  `UnexpectedRollbackException: Transaction silently rolled back because it has been marked as
  rollback-only`. Sometimes the user sees a `500` and sometimes a success — depending on whether
  something upstream swallowed the exception too.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Find the outer `@Transactional` method and look for a `try/catch` around a call
  into *another* `@Transactional` bean. The inner method threw, its proxy marked the shared
  (`REQUIRED`) transaction rollback-only, the outer method caught the exception and returned
  normally, and the commit refused to proceed (Q57). Turn on
  `logging.level.org.springframework.transaction=DEBUG` (or `TRACE`) to see "Participating in
  existing transaction" followed by "Setting JPA transaction on EntityManager rollback-only".
- **Example:**

  ```java
  @Transactional
  public void place(Order o) {
      orders.save(o);
      try { notifier.publish(o); }               // notifier.publish is @Transactional (REQUIRED)
      catch (RuntimeException e) { log.warn("audit failed, continuing", e); }
  }   // commit -> UnexpectedRollbackException, order gone
  ```

- **Resolution:** Decide what the *business* wants. If the side effect must not affect the
  order, run it independently: `@Transactional(propagation = REQUIRES_NEW)` on the inner method,
  or better move it *after* commit with a `@TransactionalEventListener` (Q114) — an outbox if it
  must not be lost. If it *is* part of the order, don't catch the exception. Add a test that
  makes the collaborator throw and asserts the order's final state matches the intended
  semantics.
- **Prevention:** Team rule: never catch a runtime exception thrown from a call that crosses a
  transactional bean boundary without knowing whether the transaction is now rollback-only;
  prefer explicit propagation attributes on side-effect services over relying on the default.

</details>

### S20. Threads pile up and the service stops answering because one dependency stopped answering {#threads-pile-up-service-stops}
- **Symptoms:** A downstream inventory API starts hanging (accepting connections but never
  responding). Within a minute all Tomcat threads (200 by default) are busy, `/actuator/health`
  times out, the pod is restarted by the liveness probe, and the new pod dies the same way.
  CPU is idle; the dependency dashboard shows no errors — only *no responses*.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** A thread dump (`jcmd <pid> Thread.print`) shows the request threads all parked
  in `SocketInputStream.socketRead0` / `SocketOrChannelRead` under `RestTemplate.exchange` or
  `WebClient` blocking calls. Check the client configuration: a `RestTemplate` built with
  `new RestTemplate()` uses `SimpleClientHttpRequestFactory` with **no** connect or read timeout,
  and Reactor Netty's `WebClient` has no default response timeout, so a hung peer holds the thread
  as long as it likes. One unbounded dependency has consumed the whole servlet thread pool,
  which is why unrelated endpoints failed too.
- **Example:**

  ```java
  RestTemplate rt = new RestTemplate();                 // no timeouts at all
  Stock s = rt.getForObject("http://inventory/stock/{sku}", Stock.class, sku); // may block forever
  ```

- **Resolution:** Set explicit timeouts on every outbound client, sized from the dependency's
  latency SLO, and wrap the call in a circuit breaker with a bulkhead so one dependency can't
  take all threads (Q98, S8):

  ```java
  var f = new SimpleClientHttpRequestFactory();
  f.setConnectTimeout(2_000);   // ms
  f.setReadTimeout(3_000);
  RestTemplate rt = new RestTemplate(f);

  // WebClient: HttpClient.create().responseTimeout(Duration.ofSeconds(3)) + .timeout(...) on the Mono
  ```

  Verify with a fault-injection test (a stub that sleeps 30 s): the caller must fail in ~3 s,
  the breaker must open, and unrelated endpoints must stay healthy. Also separate liveness from
  readiness so a slow dependency doesn't get the pod killed.

- **Prevention:** Central `RestTemplate`/`WebClient` builder beans with mandatory timeouts (ban
  `new RestTemplate()` via ArchUnit), a per-dependency bulkhead, and a dashboard of in-flight
  outbound calls and their p99.

</details>

### S21. A WebFlux service performs worse than the old MVC one, and latency spikes for everyone at once {#webflux-service-performs-worse-old}
- **Symptoms:** After migrating a service to Spring WebFlux "for scalability", throughput is
  lower than before; under moderate load *all* requests stall together for hundreds of milliseconds.
  Only a handful of threads exist, and they are all busy.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** WebFlux runs on a tiny fixed set of event-loop threads (about one per CPU
  core). A single blocking call — JDBC, a blocking HTTP client, `Thread.sleep`, `.block()`,
  heavy CPU work — stops that event loop from serving *every* other connection assigned to it. A
  thread dump shows the `reactor-http-nio-*` threads inside JDBC or socket-read code. Use
  BlockHound in a test or staging (`BlockHound.install()`), which throws at the exact blocking
  call.
- **Example:**

  ```java
  @GetMapping("/users/{id}")
  Mono<User> get(@PathVariable long id) {
      return Mono.just(jdbcTemplate.queryForObject(SQL, mapper, id)); // blocks the event loop
  }
  ```

- **Resolution:** Either go fully reactive (R2DBC, `WebClient`) or explicitly move the
  unavoidable blocking work off the event loop:

  ```java
  return Mono.fromCallable(() -> jdbcTemplate.queryForObject(SQL, mapper, id))
             .subscribeOn(Schedulers.boundedElastic());
  ```

  Then ask whether WebFlux was the right choice at all: with a blocking JDBC stack, Spring MVC
  on virtual threads gives you the concurrency without the reactive programming model ([Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux)). Verify with a load test comparing p99 before/after and BlockHound green in CI.

- **Prevention:** Only choose reactive when the *whole* path (driver included) is non-blocking;
  run BlockHound in the integration-test suite; document which thread each layer runs on.

</details>

### S22. "Welcome" emails silently stop being sent, and memory creeps up, while the API returns success {#welcome-emails-silently-stop-being}
- **Symptoms:** The signup endpoint returns `201` as always, but a growing share of new users
  never receive the welcome email; nothing shows in dashboards or on-call. Heap usage on the pods
  climbs steadily over several days.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Sending is a `void @Async` method, so its outcome is invisible to the caller.
  Searching the logs for `Unexpected exception occurred invoking async method` finds thousands of
  `MailSendException`s — the mail provider had been rejecting requests for days, and the
  default `AsyncUncaughtExceptionHandler` only logs. The heap growth is the executor's
  effectively unbounded queue filling with retry-less tasks (Q92); a heap histogram shows
  `ThreadPoolExecutor$Worker` queues full of `Runnable`s referencing `User` objects.
- **Example:**

  ```java
  @Async
  public void sendWelcome(User user) { mailClient.send(user.email(), template); } // failure -> log line
  ```

- **Resolution:** Make failure visible and bounded. Use a named, bounded executor with a
  rejection policy; return `CompletableFuture<Void>` and attach `exceptionally` handlers, or (for
  a "must send" email) don't send inline at all — write a row to an outbox table in the signup
  transaction and let a worker deliver with retry/backoff and a dead-letter state ([Messaging Q23](messaging-rabbitmq-kafka.md#dead-letter-queue-production-system), [Messaging Q25](messaging-rabbitmq-kafka.md#design-retries-backoff-kafka-rabbitmq)). Register an `AsyncConfigurer#getAsyncUncaughtExceptionHandler` that increments a
  metric and pages. Verify by pointing the mail client at a stub that fails: the failure counter
  must alert, the queue must stay bounded, and no signup request should be affected.
- **Prevention:** Metrics for every asynchronous boundary (queued, running, failed, rejected);
  an alert on the failure rate; an explicit choice, per side effect, between "best effort" and
  "must not lose".

</details>

### S23. The backend test suite takes 25 minutes, and developers have stopped running it locally {#backend-test-suite-takes-25}
- **Symptoms:** CI is the only place tests run; PRs wait half an hour for feedback; people push "fix test" commits in
  a loop.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Measure before guessing. Get per-class timings from the build report and count Spring context starts
  in the logs. The usual findings: dozens of distinct contexts caused by varying `@MockitoBean` sets and
  `@DirtiesContext`; `@SpringBootTest` used for logic that needs no Spring; a fresh database container per class;
  and tests running sequentially.
- **Example:**

  ```text
  grep -c "Started .* in" build/test-output.log   -> 41 context starts
  top 10 slowest classes: all @SpringBootTest, all with different @MockitoBean sets
  ```

- **Resolution:** Convert pure logic tests to plain JUnit; use slices for web and persistence; consolidate mocks into
  shared test configuration; reuse one Testcontainers instance per JVM (static container or `@ServiceConnection` in a
  shared config); enable parallel test execution in Gradle/Maven forks.
- **Prevention:** Track suite duration as a metric with a budget (for example 5 minutes for the PR gate), and review
  new `@SpringBootTest` and `@DirtiesContext` usages in code review.

</details>

### S24. A test passes locally and on rerun, but fails on CI about once in ten runs {#test-passes-locally-rerun-but}
- **Symptoms:** The failure is always the same assertion, never reproducible on a laptop, and "rerun" fixes it.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Look for what differs on CI: **test order** (run the class alone vs with the full suite; JUnit's random
  `MethodOrderer` exposes order coupling), **time zone and locale** of the runner, **speed** (slower CPU makes async
  assertions race), and **shared state** (static caches, a database not cleaned, a fixed port).
- **Example:**

  ```text
  CI runner TZ=UTC, laptop TZ=Europe/Paris
  test builds LocalDate.now() at 23:30 UTC -> date differs from the expected "today" in Paris
  ```

- **Resolution:** Fix the root cause: inject a fixed `Clock` and `ZoneId`, replace sleeps with Awaitility, isolate data
  per test (unique ids, truncation between tests), use random ports.
- **Prevention:** Run CI with a non-default time zone and random test order on purpose, quarantine new flaky tests
  with an owner, and report the pass-on-retry rate.

</details>

### S25. All tests are green, but a query fails in production with a syntax error {#all-tests-green-but-query}
- **Symptoms:** A new search endpoint returns 500 in production with a PostgreSQL error; the repository test for it
  passes.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Check which database the tests use. The repository tests run on H2 in compatibility mode, which
  accepted a function or syntax that PostgreSQL rejects (or the reverse behaviour for case sensitivity, `ILIKE`,
  `jsonb` operators, or date functions).
- **Example:**

  ```text
  test profile: spring.datasource.url=jdbc:h2:mem:test;MODE=PostgreSQL
  prod error:   ERROR: function datediff(unknown, timestamp) does not exist
  ```

- **Resolution:** Fix the query, then switch repository tests to PostgreSQL in Testcontainers with the same major
  version as production, running the real Flyway migrations.
- **Prevention:** Ban the in-memory database for persistence tests (an ArchUnit rule or a dependency check that
  fails the build if H2 is on the test classpath).

</details>

### S26. A pure refactoring breaks 200 tests while the application still works {#pure-refactoring-breaks-200-tests}
- **Symptoms:** A developer extracts a class and renames two methods; behaviour is unchanged (manual and end-to-end
  checks pass), but hundreds of unit tests fail and the PR stalls.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The tests are coupled to the implementation: they mock every collaborator, verify internal call
  sequences, and test private helpers made package-visible "for testing".
- **Example:**

  ```java
  verify(validator).validate(order);
  verify(mapper).toEntity(order);
  verify(repo).save(any());
  verifyNoMoreInteractions(validator, mapper, repo);
  // asserts *how* it works, not *what* it does
  ```

- **Resolution:** Rewrite the worst offenders at a larger unit: real domain objects and mappers, a fake repository,
  and assertions on the returned value and saved state. Delete tests that only restate the implementation.
- **Prevention:** Agree on a team rule in code review: mock only I/O boundaries and outgoing side effects; test
  through public APIs; `verifyNoMoreInteractions` needs a justification.

</details>

### S27. A test passes alone but fails when the whole suite runs, in a different order each time {#test-passes-alone-but-fails}
- **Symptoms:** Failures change from run to run and disappear when you re-run the one test.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Almost always shared state between tests: a static field or singleton, a database not cleaned, a shared clock or file, or tests that depend on execution order. Run with a fixed random order and bisect.
- **See also:** [Design Patterns S1](design-patterns.md#integration-tests-pass-isolation-but), the hand-rolled Singleton version of this bug.
- **Resolution:** Make each test own its data (create in setup, roll back or truncate after), reset static state, inject a `Clock`, remove ordering dependencies. Quarantine, do not delete, the test while fixing.
- **Prevention:** Run the suite in random order in CI; fail the build on tests that touch shared global state.

</details>

### S28. Every test is green, but the integration with the billing service breaks in production after their deploy {#mocks-green-provider-changed}
- **Symptoms:** `400 Bad Request: field 'currency' is required` from the billing service; our unit tests mock the client and still pass.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Our mocks encode our assumption of the provider's API, not the real one. The provider added a required field (or renamed one) and nothing on their side knew we depended on its absence.
- **Resolution:** Hotfix by sending the field; then add consumer-driven contract tests (Pact or Spring Cloud Contract): our tests generate the contract, the provider's pipeline verifies it before deploying, and `can-i-deploy` blocks incompatible releases.
- **Prevention:** Contract tests for every synchronous cross-team dependency, mocks generated from the provider's published OpenAPI rather than hand-written, and a smoke test in staging against the real service.

</details>

## 🗣️ Reported troubleshooting questions

Questions reported from real interviews. Each has a short model answer: expand it with the questions and scenarios above, and say the answer aloud.

#### R1. Startup time increased from 15 seconds to 2 minutes. How do you investigate? {#startup-time-increased-15-seconds}
**Answer:** Find the cause before tuning: enable `--debug`/`ApplicationStartup` (Actuator `/startup` with `BufferingApplicationStartup`) to see time per bean; check slow `@PostConstruct`, eager DB/HTTP calls, Flyway migrations, large component scans, new auto-configurations, DNS or network timeouts. Compare with the previous build via `git bisect`. Fixes: lazy init, narrower scans, move work after startup, CDS/AOT/native if startup matters.

#### R2. A circular dependency error appears after deployment. How do you resolve it? {#circular-dependency-error-appears-after}
**Answer:** Boot 2.6+ forbids circular references by default. The real fix is **design**: extract the shared logic into a third bean, invert the dependency with an event or interface, or move the call out of the constructor. `@Lazy` on one injection point is a pragmatic patch, and `spring.main.allow-circular-references=true` hides the smell.

#### R3. One API works locally but fails in production with `LazyInitializationException`. What could be the reason? {#one-api-locally-but-fails}
**Answer:** A lazy association is touched after the Hibernate session closed. Locally `open-in-view` or a different data set/profile masks it; in production the session/transaction boundary is different (`spring.jpa.open-in-view=false`, DTO mapping in a controller, async thread, serialization outside `@Transactional`). Fix: fetch what the use case needs in the transaction (`JOIN FETCH`, `@EntityGraph`) or map to a DTO inside the service.

#### R4. A transaction partially updates data although you expected a rollback. Why might this happen? {#transaction-partially-updates-data-although}
**Answer:** Classic causes: a checked exception (rollback only on `RuntimeException`/`Error` by default); self-invocation or a `private`/`final` method so the proxy is bypassed; the exception is caught and swallowed; `REQUIRES_NEW`/another propagation commits independently; non-transactional resources (HTTP call, message sent); `@Transactional` from the wrong package (`javax` vs Spring) or on a non-Spring-managed bean.

#### R5. The application suddenly throws `OutOfMemoryError`. How do you debug it? {#application-suddenly-throws-outofmemoryerror-debug}
**Answer:** Read the message (heap space, Metaspace, direct memory, unable to create native thread).

Capture a heap dump (`-XX:+HeapDumpOnOutOfMemoryError`) and analyse it in Eclipse MAT/VisualVM: dominator tree, leak suspects (unbounded cache, `ThreadLocal`, static collections, big result sets). Correlate with GC logs and a recent deploy/traffic change.

Fix the leak or bound the structure; raising `-Xmx` only delays it. In containers check the cgroup limit vs `-Xmx`.

#### R6. How do you debug 401, 404 and 500 errors in a Spring Boot app, and where do you find the actual error? {#debug-401-404-500-where-find-error}
**Answer:** **401**: the request wasn't authenticated: check the `Authorization` header is sent, the token is valid/not expired (signature, `iss`, `aud`, clock skew), and the security filter chain order; raise `org.springframework.security` to `DEBUG` to see which filter rejected it. **404**: the route doesn't exist: check the URL/method/context path, the controller is scanned (package under `@SpringBootApplication`), path variable patterns, a missing `@RestController`, or a proxy/gateway rewriting the path; `/actuator/mappings` lists all registered routes. **500**: an unhandled exception: read the **stack trace in the application log** (look for the first `Caused by:`), use the trace/correlation ID from the response to find the log line, and check the `@ControllerAdvice` isn't swallowing the cause. Reproduce with the exact request (curl), then add a test.

#### R7. Unit vs integration vs end-to-end tests. {#unit-integration-end-end-tests}
**Answer:** Unit: one class in isolation, fast, no I/O. Integration: several real components together (repository + real database via Testcontainers, a Spring slice). End-to-end: the whole system through its public entry point, slowest and most brittle. Keep many unit tests, fewer integration tests, very few E2E (the test pyramid).

#### R8. `@Mock` vs `@MockBean` (`@MockitoBean`). {#mock-mockbean-mockitobean}
**Answer:** `@Mock` is plain Mockito: a mock for a unit test with no Spring context. `@MockBean` replaces a bean in the Spring context (deprecated in Spring Boot 3.4 in favour of `@MockitoBean`), which dirties the context cache and slows the suite. Prefer constructor injection with `@Mock`, and mock beans only in slice tests.

#### R9. How do you test a private method? {#test-private-method}
**Answer:** Do not test it directly: test it through the public behaviour that uses it. If the private logic is complex enough to need its own tests, it is probably a separate class with its own public API: extract it. Reflection to call private methods couples tests to the implementation.

#### R10. What is the difference between `@Mock` and `@InjectMocks`, and how do you write a unit test for a service that calls another service? {#mock-vs-injectmocks-unit-test-service-call}
**Answer:** `@Mock` creates a Mockito **mock** of a collaborator (a fake you stub and verify). `@InjectMocks` creates the **real object under test** and injects the mocks into its constructor/fields/setters. Use `@ExtendWith(MockitoExtension.class)` for plain unit tests (no Spring context, fast):

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
  @Mock PaymentClient payments;
  @InjectMocks OrderService service;

  @Test void placesOrderWhenPaymentSucceeds() {
    when(payments.charge(any())).thenReturn(Receipt.ok());
    Order o = service.place(new OrderRequest("A", 10));
    assertEquals(Status.PAID, o.status());
    verify(payments).charge(any());
  }
}
```

Arrange (stub), act, assert on **behaviour/outcome**, verify only meaningful interactions, and also test the failure path (payment throws → order rejected). Prefer constructor injection so tests don't need `@InjectMocks` at all. Under Spring, `@MockitoBean` (formerly `@MockBean`) replaces a bean in the context; that is a different, slower tool.

#### R11. How do you test a custom Actuator endpoint and its security configuration? {#test-custom-actuator-endpoint-security}
**Answer:** Expose the endpoint with `@Endpoint(id = "springversion")` and a `@ReadOperation` returning `SpringVersion.getVersion()`; include it (`management.endpoints.web.exposure.include=springversion`). Secure it with a `SecurityFilterChain`: `EndpointRequest.to("springversion")` → `authenticated()`, everything else denied, CSRF disabled for the API. Test with a **slice + MockMvc**:

```java
@SpringBootTest @AutoConfigureMockMvc
class SpringVersionEndpointTest {
  @Autowired MockMvc mvc;

  @Test void anonymousIsRejected() throws Exception {
    mvc.perform(get("/actuator/springversion")).andExpect(status().isUnauthorized());
  }
  @Test @WithMockUser void authenticatedGetsVersion() throws Exception {
    mvc.perform(get("/actuator/springversion"))
       .andExpect(status().isOk())
       .andExpect(jsonPath("$.version").exists());
  }
  @Test @WithMockUser void otherEndpointsAreDenied() throws Exception {
    mvc.perform(get("/actuator/env")).andExpect(status().isNotFound());
  }
}
```

Assert both sides of the rule: allowed when authenticated, rejected when anonymous, and unexposed endpoints unreachable; for a POST also check CSRF behaviour matches the config.

## 🎤 Oral quiz

Ten questions picked across the levels. Answer each **aloud in 2–3 minutes** without looking, structuring it as context → options → decision → trade-offs. Then open the linked question and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks. Questions and scenarios are in the sections above.

1. Q1. What is Dependency Injection in Spring, and what are its advantages?
2. Q58. "My `@Transactional` doesn't work" — what are the usual causes, in the order you check them?
3. Q106. What is hexagonal (ports & adapters) architecture, and what problem does it solve?
4. Q3. Why is constructor injection generally preferred over field injection?
5. Q63. How do you protect an API with JWT in Spring Boot (resource server) and how is the token issued?
6. Q98. What's the circuit breaker pattern, and when does a service actually need one?
7. Q111. How would you migrate an existing monolith to hexagonal architecture incrementally, without a big-bang rewrite?
8. Q66. Should authorization live in URL rules, in method security, or both?
9. S1. A service works perfectly in local development but fails immediately after deployment
10. S22. "Welcome" emails silently stop being sent, and memory creeps up, while the API returns success

## 📌 Cheat-sheet

### Core Spring concepts

> **Start here:** (1) DI = the container gives your class what it needs; (2) prefer constructor injection; (3) beans are singletons by default, so keep them stateless; (4) many Spring features are proxies; (5) config precedence: CLI > env > profile file > base file.

- **DI** (dependency injection) — the class declares what it needs and the container supplies it. *Gives loose coupling, testability, and no hand-rolled `new`.*
- **Constructor injection > field injection** — immutable, explicit, testable without a container. *Example: `public OrderService(PaymentPort p) { this.p = p; }`.*
- **Bean scopes** — `singleton` (default) = one shared instance; `prototype`/`request`/`session` have narrower lifetimes. *Mutable instance fields in a singleton = cross-request shared-state bug.*
- **Circular deps** *(advanced)* — A needs B and B needs A. Resolvable with setter/field injection (via an early-reference cache), *not* with pure constructor injection, which fails fast at startup instead.
- **Design patterns inside Spring** — DI/IoC (injection), Singleton (default scope), Factory (`ApplicationContext`), Strategy (injecting multiple implementations), Proxy (`@Transactional`, security, AOP), Template (`JdbcTemplate`).
- **JDK proxy vs CGLIB** — a proxy is a wrapper Spring puts around your bean to add behavior. JDK proxy needs an interface; CGLIB subclasses the class but can't proxy `final` classes/methods. *AOP is silently skipped either way if violated.*
- **Config precedence** (high → low) — CLI args → env vars → profile-specific file → base file → code defaults. *Example: `SERVER_PORT=9000` beats `server.port` in `application.yml`.*
- **`@ConfigurationProperties` over `@Value`** — for grouped settings: typed, relaxed binding (`my-prop`/`myProp`/`MY_PROP` all match), `@Validated` fail-fast at startup, IDE metadata.
- **`@Configuration` vs `@Component` with `@Bean`** *(advanced)* — full mode (CGLIB) makes calls between `@Bean` methods return the singleton; lite mode / `proxyBeanMethods = false` creates a fresh instance on each call. *Take dependencies as method parameters.*

### Transactions and persistence

> **Start here:** (1) `@Transactional` is a proxy, so self-calls and `private` methods are ignored; (2) it rolls back on unchecked exceptions only; (3) beware N+1 queries; (4) turn Open-in-View off; (5) `flush` is not `commit`.

- **`@Transactional` self-invocation and private methods** — silently a no-op, because it is proxy-based (a call from inside the same class bypasses the proxy). *Fix via self-injection, another bean, or AspectJ weaving.*
- **Rollback rules** — `@Transactional` rolls back on unchecked exceptions by default, NOT on checked ones. *Set `rollbackFor` explicitly, e.g. `@Transactional(rollbackFor = Exception.class)`.*
- **`flush()` ≠ `commit()`** — flush sends pending changes to the DB early; it doesn't end the transaction.
- **Propagation: `REQUIRED`** — shares one transaction. *An inner runtime exception marks it rollback-only even if the caller catches it (`UnexpectedRollbackException`).*
- **Propagation: `REQUIRES_NEW`** — an independent transaction. *Costs a second pooled connection.*
- **`readOnly = true`** — a hint, not a write guard.
- **N+1 queries** — lazy associations fetched in a loop give 1 + N queries. *Fix with a query-specific `JOIN FETCH`/entity graph, not a blanket `EAGER` fetch type.*
- **Open-in-View** — a convenience that holds a persistence context (and often a connection) for the whole request and hides N+1. *Turn it off: fetch in the service, return DTOs.*
- **`@TransactionalEventListener(AFTER_COMMIT)`** — runs only on commit, but outside the transaction and not durable. *Use an outbox (event row saved in the same transaction) for events that must not be lost.*
- **`@Cacheable` + mutable return value** — the cache stores the reference, not a copy. *A caller mutating a cached `List`/DTO corrupts every future cache hit.*
- **Multi-tenancy** *(advanced)* — DB-per-tenant (isolation) → schema-per-tenant → `tenant_id` + row-level security (density). *Propagate the tenant like the `SecurityContext`, include it in cache keys, migrate every tenant.*

### Web, security and validation

> **Start here:** (1) use `@ControllerAdvice` for errors and never leak stack traces; (2) `@Valid` needs repeating on nested objects; (3) CORS needs an explicit allow-list with credentials; (4) authorize at the URL and the method level; (5) never expose `env`/`beans`/`heapdump`.

- **`@ControllerAdvice`** — centralizes exception → HTTP-status mapping. *Never leak stack traces to clients.*
- **`@Valid` doesn't cascade** — a nested object field needs its own `@Valid`. *Otherwise its constraints are silently never checked.*
- **CORS** — wildcard origin + `allowCredentials(true)` is rejected. *It must be an explicit allow-list.*
- **Authorization (URL level)** — URL rules for the perimeter: first match wins, deny-by-default goes last.
- **Authorization (method level)** — `@PreAuthorize` on services for role/ownership checks (IDOR = accessing someone else's object by changing an ID). *Proxy limits apply (self-invocation, `private`).*
- **Actuator** — expose `health`/`info`/`metrics`/`loggers` externally if needed. *Never expose `env`/`beans`/`heapdump` publicly.*
- **Graceful shutdown** — `server.shutdown=graceful` + the orchestrator's grace period. *In-flight requests finish and the LB deregisters before the process exits.*

### Async, scheduling and resilience

> **Start here:** (1) always set timeouts on outbound calls; (2) use a circuit breaker for flaky dependencies; (3) `@Async` and `@Scheduled` have surprising defaults; (4) `@Scheduled` on N replicas runs N times; (5) never block in WebFlux.

- **Outbound timeouts** — `new RestTemplate()` / a default `WebClient` can block forever and drain the servlet thread pool. *Set connect/read timeouts, add a breaker + bulkhead.*
- **Circuit breaker** (Resilience4j) — fail fast on a flaky dependency instead of piling up threads waiting on it. *Prevents cascading failure.*
- **`@Async` drops the security context** by default. *Use `DelegatingSecurityContextAsyncTaskExecutor`.*
- **`@Scheduled`/`@Async` defaults** — one scheduler thread; Boot's `@Async` executor has an unbounded queue (plain Spring: a new thread per task).
- **`void @Async` failures** never reach the caller. *Use a named, bounded executor + a failure handler.*
- **`@Scheduled` on N replicas = N runs** — use a K8s `CronJob`, ShedLock or an advisory lock, and make the job idempotent.
- **WebFlux + blocking call** — stalls the event loop. *Use BlockHound (detects blocking calls), `boundedElastic`, or stay on MVC + virtual threads.*

### Architecture

> **Start here:** (1) keep `domain` free of framework code; (2) dependencies point inward; (3) enforce the rules with a test.

- **Hexagonal layout** — `domain` (no framework deps) → `application` (use cases + ports) → `infrastructure` (adapters). *Enforce with ArchUnit (tests that fail when a layer rule is broken).*
- **`@Transactional` does nothing** — check in order: self-invocation (bypasses the proxy), non-public/`final` method, bean not Spring-managed, exception swallowed or checked (no rollback by default; add `rollbackFor`), wrong propagation, async thread. *Debug with `logging.level.org.springframework.transaction=TRACE`.*

### Data access: JDBC, JPA, MyBatis

- **Pick the tool** — `JdbcClient` for simple SQL and reports, Spring Data JPA for CRUD on object graphs, MyBatis for complex hand-written SQL; mixing them in one transaction is fine. *Never concatenate SQL: `#{}`/`:name`/`?` bind, `${}` injects.*
- **JPA lifecycle** — inside a transaction, managed entities are dirty-checked and flushed at commit (no `save()` needed). *Collections are lazy; `EAGER` is the wrong fix for `LazyInitializationException`.*
- **`@Version`** — optimistic locking against lost updates. *Return `409` on `OptimisticLockingFailureException`.*
- **Flyway / Liquibase** — versioned migrations, `ddl-auto=validate` in production. *Never edit an applied migration; expand then contract.*
- **`@Cacheable`** — proxy-based, needs a TTL and a per-user-safe key. *Redis for several instances.*

### Security

> **Start here:** (1) one `SecurityFilterChain`, deny by default; (2) hash passwords with a delegating encoder; (3) stateless API = JWT resource server; (4) check ownership, not only roles.

- **Filter chain** — requests are checked before controllers: `401` = unauthenticated, `403` = forbidden. *First matching rule wins; `anyRequest().authenticated()` last.*
- **JWT** — validate signature, `exp`, `iss`, `aud`; Spring does it with `issuer-uri`. *The payload is not encrypted.*
- **`@PreAuthorize`** — method-level role and ownership rules (SpEL). *Proxy limits apply; role-only checks leave IDOR open.*
- **CSRF vs CORS** — CSRF matters with cookie sessions; CORS is the browser reading rule and must be in the security chain. *Never `*` with credentials.*
- **Test it** — `@WithMockUser`, `jwt()`: 401 / 403 / 200 / not-your-object, with the real `SecurityConfig` imported.

### Testing

- **Pyramid** — plain unit tests first, slices (`@WebMvcTest`, `@DataJpaTest`) next, a few `@SpringBootTest`. *`@MockitoBean` replaces `@MockBean` (Boot 3.4+).*
- **Real database** — Testcontainers + `@ServiceConnection` instead of H2. *H2 hides PostgreSQL-only failures.*
- **Pyramid vs trophy** — pyramid = mostly unit; trophy = thicker integration layer. *For CRUD-heavy services, integration tests on a real database catch more.*
- **Boundaries** — unit = all I/O replaced; integration = at least one real external piece; E2E = everything real. *Ask "where could the bug be if this fails?".*
- **Test doubles** — stub supplies data, mock verifies an outgoing command, fake is a working light implementation, spy wraps a real object. *Prefer real > fake > stub > mock.*
- **Good unit test** — one behaviour, AAA, descriptive name, F.I.R.S.T. *Fails for one reason.*
- **TDD** — great for logic and bug fixes, weak for spikes and glue. *Outside-in (London) vs inside-out (Chicago).*
- **Testcontainers over H2** — same engine and version as production, real migrations. *`@ServiceConnection` wires it in Spring Boot 3.1+.*
- **Context cache** — every distinct `@MockitoBean`/property/profile set boots a new context. *Consolidate; avoid `@DirtiesContext`.*
- **Slices** — `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`. *`@SpringBootTest` for a few end-to-end wiring tests only.*
- **`@Transactional` tests** — rollback is handy but hides lazy loading, commit-time constraints and after-commit events.
- **Time** — inject `Clock`; Awaitility instead of `Thread.sleep`.
- **Mockito** — don't mock value objects, the class under test, or types you don't own.
- **Coverage** — a floor, not a goal. *Executed ≠ asserted.*
- **Mutation testing** — PIT (Java), Stryker (JS/TS). *Surviving mutant = unchecked behaviour.*
- **Flaky tests** — time, order, async, shared data, external services. *Quarantine with owner and deadline; track pass-on-retry.*
- **Contract tests (Pact)** — consumer records needs, provider verifies in CI, `can-i-deploy` gates release. *Replaces most cross-service E2E.*
- **Load tests** — open model (arrival rate), realistic data volume and think time, steady-state window, assert on p95/p99 not the average. *409/429 can be expected outcomes; CI numbers are for relative comparison only.*
- **Messaging tests** — handler as plain unit; wiring with a containerised broker; test duplicates, DLQ and replay.

### Cloud, messaging and operations

- **Resilience4j** — Retry (transient, idempotent only), TimeLimiter, Circuit breaker, Bulkhead, RateLimiter. *Order: Retry wraps CircuitBreaker; never retry business errors.*
- **Spring Cloud on Kubernetes** — ConfigMaps replace Config Server, Service DNS replaces Eureka; Gateway, Resilience4j and tracing remain useful.
- **Messaging** — `@RabbitListener`/`@KafkaListener` are at-least-once: idempotent handler, DLQ, outbox for DB + event atomicity.
- **Tracing** — use the injected `RestClient.Builder`, not `new`, so the trace id propagates. *Sample in production.*
- **Container** — buildpacks or layered jar, `MaxRAMPercentage`, graceful shutdown shorter than the pod grace period.
- **Virtual threads** — `spring.threads.virtual.enabled=true`: simple blocking code scales again; the connection pool is now your limit.
