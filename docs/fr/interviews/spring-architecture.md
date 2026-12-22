# Spring & Architecture

Un parcours d'apprentissage Spring et Spring Boot, de « qu'est-ce qu'un bean ? » à l'architecture de production. Lisez les parties dans l'ordre : chacune s'appuie sur la précédente. Chaque question a une réponse en mots simples, un petit exemple réaliste (commandes, paiements, comptes bancaires) et, si pertinent, le piège que les recruteurs cherchent. 🟢 = bases, 🟡 = piège senior, 🔴 = expert / conception ouverte.

**Parcours**

1. **Partie 1. Bases de Spring et Spring Boot**: conteneur, beans, DI, Boot, auto-configuration, configuration
2. **Partie 2. Web : Spring MVC et REST**: MVC, validation, erreurs, CORS, clients REST, OpenAPI, WebSocket
3. **Partie 3. Données : JDBC, JPA, MyBatis, transactions, cache**: JDBC, Spring Data JPA, MyBatis, AOP et `@Transactional`, cache
4. **Partie 4. Sécurité**: Spring Security
5. **Partie 5. Tester une application Spring**: pyramide des tests, Mockito, slices de test, MockMvc, Testcontainers, tests de contrat
6. **Partie 6. Asynchrone, planification et Spring Batch**: `@Async`, `@Scheduled`, Spring Batch
7. **Partie 7. Microservices : résilience, Spring Cloud, messagerie, IA**: Resilience4j, Spring Cloud, RabbitMQ, Kafka, Spring AI
8. **Partie 8. Architecture et conception**: hexagonale, patterns, événements, Modulith, multi-tenant
9. **Partie 9. Exploiter Spring Boot en production**: Actuator, Micrometer, tracing, Docker, image native, threads virtuels

## Partie 1. Bases de Spring et Spring Boot

Point de départ : comment le conteneur crée vos objets, comment Boot configure l'application, d'où viennent les paramètres.

### Le conteneur, les beans et l'injection de dépendances

#### Q1. 🟢 Qu'est-ce que l'injection de dépendances (Dependency Injection) dans Spring, et quels sont ses avantages ? {#dependency-injection-spring-advantages}
La DI signifie qu'une classe déclare ce dont elle a besoin (via le constructeur, un setter ou un champ) et que le
conteneur Spring fournit (injecte) cette dépendance au lieu que la classe la crée elle-même.
Avantages : couplage faible entre les classes, tests unitaires bien plus simples (on peut injecter des mocks
sans toucher au câblage de production), configuration plus flexible (on change d'implémentation
sans toucher au consommateur), et cycles de vie des objets gérés par le conteneur au lieu d'appels
`new` faits à la main et éparpillés dans tout le code.

**Exemple :**

```java
// Sans DI : la classe construit (et est soudée à) son collaborateur.
class InvoiceService {
    private final Mailer mailer = new SmtpMailer("smtp.corp");
}

// Avec DI : le conteneur le fournit ; un test passe un faux.
@Service
class InvoiceService {
    private final Mailer mailer;
    InvoiceService(Mailer mailer) { this.mailer = mailer; }
}
new InvoiceService(msg -> {});   // test unitaire : ni conteneur, ni SMTP
```

#### Q2. 🟢 Que sont l'IoC et la DI, pourquoi les utiliser, et comment Spring réalise-t-il la DI par réflexion ? {#ioc-di-why-reflection}
**Réponse :** **Inversion de contrôle** : c'est le framework, pas votre code, qui crée les objets et câble leurs dépendances. **Injection de dépendances** : la technique : une classe déclare ce dont elle a besoin (paramètres de constructeur) et le conteneur le fournit. Avantages : faible couplage, tests faciles (passer un mock), configuration centralisée, cycle de vie et fonctions transverses (proxies, scopes). Concrètement, au démarrage Spring scanne les classes, construit des **définitions de beans**, puis pour chaque bean utilise la **réflexion** pour choisir le constructeur (en résolvant les types des paramètres sur les autres beans), l'instancier et renseigner les champs/setters `@Autowired` (`Field.set`, `Constructor.newInstance`). Le bean est ensuite souvent enveloppé dans un proxy CGLIB/JDK pour l'AOP. Ce câblage par réflexion se fait une fois au démarrage, donc coûte peu à l'exécution (et c'est ce que Spring AOT remplace pour les images natives).

#### Q3. 🟡 Pourquoi l'injection par constructeur est-elle généralement préférée à l'injection par champ ? {#constructor-injection-generally-preferred-field}
**Réponse :** L'injection par constructeur rend les dépendances explicites et immuables (champs `final`),
rend impossible la construction du bean dans un état invalide, partiellement câblé, et —
point crucial pour les tests — permet d'instancier directement la classe avec des mocks dans un simple test
unitaire, sans aucun conteneur Spring. L'injection par champ (`@Autowired` sur un champ)
nécessite de la réflexion pour positionner la valeur, ne peut pas être `final`, masque la liste des dépendances (il faut lire
toute la classe plutôt que la signature du constructeur pour savoir ce dont elle a besoin), et oblige les tests à
soit démarrer un contexte Spring, soit utiliser des frameworks de mocking basés sur la réflexion juste pour substituer une
dépendance.

**Exemple :**

```java
// Injection par champ — nécessite Spring (ou la réflexion) pour substituer un mock dans un test.
@Service
class ReportService {
    @Autowired private ReportRepository repository;
}

// Injection par constructeur — un simple test unitaire, aucun conteneur.
@Service
class ReportService {
    private final ReportRepository repository;
    ReportService(ReportRepository repository) { this.repository = repository; }
}
new ReportService(mockRepository); // ça marche tout seul, sans Spring
```

**Pourquoi c'est un piège :** l'injection par champ paraît plus simple et c'est ce que la plupart des IDE génèrent automatiquement, mais
c'est la version qui permet à un bean de se retrouver à moitié câblé et qui force chaque futur test de cette classe
à traîner le poids du conteneur Spring dont il n'avait jamais besoin.

#### Q4. 🟢 `ApplicationContext` vs `BeanFactory` : quelle différence ? {#applicationcontext-vs-beanfactory}
**Réponse :** `BeanFactory` est le conteneur de base : il crée et câble les beans, **paresseusement** par défaut. `ApplicationContext` l'étend et ajoute ce dont les applications ont réellement besoin : **instanciation anticipée des singletons** au démarrage (une mauvaise configuration échoue tôt), publication d'événements (`ApplicationEvent`), internationalisation (`MessageSource`), chargement de ressources, support de l'environnement/profils et enregistrement automatique des `BeanPostProcessor` (ce qui fait fonctionner `@Transactional`, `@Async` et l'AOP). On n'utilise presque jamais `BeanFactory` directement ; Spring Boot construit un `ApplicationContext`.

#### Q5. 🟢 `@Autowired` vs `@Inject`, et comment Spring choisit-il entre deux beans du même type (`@Primary`, `@Qualifier`) ? {#autowired-vs-inject-two-beans-same-type}
**Réponse :** `@Autowired` est l'annotation de Spring (avec `required`, posable sur constructeur, champ, setter) ; `@Inject` est l'équivalent standard JSR-330 (`jakarta.inject`, sans `required`, utiliser `Optional`/`@Nullable`) : identiques fonctionnellement dans Spring, `@Inject` garde simplement le code indépendant du conteneur. Avec deux candidats du même type, la résolution est : (1) le bean marqué **`@Primary`** gagne ; (2) sinon un **`@Qualifier("nom")`** sur le point d'injection choisit par nom/qualifier ; (3) sinon le **nom** du paramètre/champ est comparé aux noms de beans ; (4) sinon `NoUniqueBeanDefinitionException`. On peut aussi injecter `List<Type>`/`Map<String, Type>` pour les obtenir tous (pattern Strategy).

#### Q6. 🟢 Quelle est la différence entre `@Component`, `@Service` et `@Repository` ? {#component-service-repository}
Les trois enregistrent une classe comme bean géré par Spring via le component scanning. `@Component` est
la forme générique ; `@Service` et `@Repository` sont des spécialisations sémantiques — `@Service` marque
un bean de la couche service (surtout de la documentation/de l'intention), et `@Repository` active en plus
la traduction d'exceptions de Spring pour la couche d'accès aux données, en convertissant les exceptions propres au driver
en la hiérarchie unchecked `DataAccessException` de Spring, afin que les appelants n'aient pas à intercepter
des exceptions SQL spécifiques au fournisseur.

**Exemple :**

```java
@Repository   // le post-processor de traduction d'exceptions entoure ce bean d'un proxy
class UserDao {
    @PersistenceContext EntityManager em;

    void insert(User u) {
        em.persist(u);
        em.flush();
        // clé dupliquée : la PersistenceException/ConstraintViolationException d'Hibernate arrive à
        // l'appelant sous la forme de DataIntegrityViolationException (une DataAccessException) -- aucun code vendeur à attraper.
    }
}
```

Avec `@Component` à la place, la classe reste un bean mais le proxy de traduction n'est pas appliqué : les
exceptions JPA/Hibernate brutes remontent. (`JdbcTemplate` et les repositories Spring Data traduisent d'eux-mêmes.)

#### Q7. 🟡 Que sont les scopes de beans Spring, et quelle est l'implication en matière de thread-safety si on se trompe ? {#spring-bean-scopes-thread-safety}
**Réponse :** `singleton` (par défaut) crée une instance partagée pour tout l'application context ;
`prototype` crée une nouvelle instance à chaque point d'injection/requête ; `request` et `session`
sont liés à la requête web/session HTTP. Le piège : un bean de scope `singleton` est partagé entre
toutes les requêtes concurrentes traitées par l'application, donc tout champ d'instance mutable est
un état mutable partagé entre threads — un vrai bug fréquent consiste à ajouter un champ d'instance à un
`@Service` pour « juste passer une valeur entre deux méthodes » et à obtenir une corruption de données entre requêtes
sous charge, parce que ce champ est un seul champ partagé, pas un par requête.

**Exemple :**

```java
@Service
public class ReportService { // singleton par défaut — une seule instance pour toute l'app
    private String currentUser; // champ mutable partagé, PAS un par requête

    public Report generate(String user) {
        currentUser = user;              // le thread de requête A le positionne
        return buildReport(currentUser); // le thread de requête B peut déjà avoir
                                          // écrasé currentUser au moment où ceci s'exécute
    }
}
```

**Pourquoi c'est un piège :** il passe tous les tests manuels et toutes les vérifications de staging à faible trafic (une
seule requête à la fois n'entre jamais en concurrence avec elle-même) et ne casse que lorsque deux requêtes se chevauchent réellement
en production — ce qui le rend aussi exaspérant à reproduire après coup.

#### Q8. 🟡 Décrivez le cycle de vie d'un bean Spring, et comment Spring résout-il les dépendances circulaires ? {#spring-bean-lifecycle-spring-resolve}
**Réponse :** En gros : les définitions de beans sont lues, les instances sont créées (constructeur
appelé), les propriétés sont injectées (l'injection par setter/champ a lieu ici — *après* la construction),
les `BeanPostProcessor`s s'exécutent (avant/après l'initialisation, y compris `@PostConstruct`), puis le
bean est prêt à l'emploi ; à l'arrêt, `@PreDestroy` et `DisposableBean.destroy()` s'exécutent. Spring
résout les dépendances circulaires par *setter/champ* (A a besoin de B, B a besoin de A) grâce à un cache à trois niveaux de
références anticipées de beans, en exposant une référence à un bean pas encore totalement initialisé pour briser le cycle —
mais cette astuce ne fonctionne que pour les beans singleton créés via injection par setter/champ, pas par
injection par constructeur : deux beans dépendant l'un de l'autre uniquement via leurs constructeurs forment
une dépendance circulaire irrésoluble, et Spring échoue immédiatement au démarrage avec une erreur claire plutôt que
d'essayer de deviner.

**Exemple :**

```java
@Service class A { A(B b) {} }   // injection par constructeur
@Service class B { B(A a) {} }   // injection par constructeur
// Le démarrage échoue immédiatement : BeanCurrentlyInCreationException — réellement irrésoluble.

@Service class A2 { @Autowired B2 b; }  // injection par setter/champ
@Service class B2 { @Autowired A2 a; }  // injection par setter/champ
// Démarre normalement — Spring donne à B2 une référence anticipée, pas encore totalement initialisée, à A2
// pour briser le cycle, puis termine le câblage des deux une fois la construction achevée.
```

**Pourquoi c'est un piège :** « il suffit de passer à l'injection par champ pour corriger la dépendance circulaire » échange une
erreur de démarrage bruyante et fail-fast contre un bean utilisable avant d'être entièrement câblé — cela fait taire le
symptôme au lieu de corriger le vrai défaut de conception (deux services qui ont besoin l'un de l'autre), et
refait surface plus tard sous forme de bug plus subtil si l'un des beans fait un vrai travail pendant sa construction.

#### Q9. 🟢 Quelle est la différence entre une classe `@Configuration` et une classe `@Component` qui déclare des méthodes `@Bean` ? {#configuration-class-component-class-declares}
Les deux peuvent contenir des méthodes `@Bean` et les deux sont détectées par le component scanning, mais elles se comportent
différemment quand une méthode `@Bean` en appelle une autre. Une classe `@Configuration` s'exécute en **full
mode** : Spring la sous-classe avec CGLIB, et cette sous-classe intercepte chaque appel de méthode `@Bean` de sorte que
`jdbcTemplate(dataSource())` retourne le *même singleton* `DataSource` que le conteneur a déjà
créé au lieu d'exécuter à nouveau le corps de la méthode. Un simple `@Component` (ou un
`@Configuration(proxyBeanMethods = false)`) s'exécute en **lite mode** : pas de sous-classe, donc un
appel inter-`@Bean` est un appel de méthode Java ordinaire et construit silencieusement une *seconde instance non gérée* —
deux pools de connexions, deux caches, deux « singletons » — sans aucune erreur. Règle pratique :
utiliser `@Configuration` quand des méthodes `@Bean` s'appellent entre elles ; utiliser `proxyBeanMethods = false` (les
auto-configurations de Spring Boot le font) quand ce n'est pas le cas, puisque cela évite la sous-classe CGLIB et
accélère le démarrage ; ou contourner toute la question en prenant la dépendance en paramètre de méthode
(`JdbcTemplate jdbcTemplate(DataSource ds)`), ce qui fonctionne dans les deux modes.

**Exemple :**

```java
@Configuration            // mode full : CGLIB intercepte dataSource()
class FullCfg {
    @Bean DataSource dataSource() { return new HikariDataSource(); }
    @Bean JdbcTemplate jdbc()     { return new JdbcTemplate(dataSource()); } // même singleton
}

@Component                // mode lite : appel Java ordinaire -> un SECOND HikariDataSource, non géré
class LiteCfg {
    @Bean DataSource dataSource() { return new HikariDataSource(); }
    @Bean JdbcTemplate jdbc()     { return new JdbcTemplate(dataSource()); }
}

@Bean JdbcTemplate jdbc(DataSource ds) { return new JdbcTemplate(ds); }  // sûr dans les deux modes
```

#### Q10. 🟢 Quelles annotations Spring faut-il connaître, et que fait chacune ? {#spring-annotations-must-know-cheat-list}
**Réponse :** **Beans** : `@Component` (générique), `@Service`/`@Repository`/`@Controller` (même enregistrement, plus de sens ; `@Repository` traduit aussi les exceptions de persistance), `@Configuration` + `@Bean` (méthodes de fabrique explicites, proxifiées pour que les appels à `@Bean` renvoient des singletons). **Injection** : `@Autowired` (facultatif sur un constructeur unique), `@Qualifier` (choisir par nom), `@Primary` (candidat par défaut), `@Value`/`@ConfigurationProperties` (configuration). **Cycle de vie et portée** : `@Scope`, `@Lazy`, `@PostConstruct`/`@PreDestroy`. **Conditions** : `@Profile`, `@Conditional*` (`OnProperty`, `OnClass`, `OnMissingBean`) derrière l'auto-configuration. **Boot** : `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`. **Web** : `@RestController`, `@RequestMapping`/`@GetMapping`, `@PathVariable`, `@RequestParam`, `@RequestBody`, `@Valid`, `@ControllerAdvice` + `@ExceptionHandler`. **Données/tx** : `@Transactional`, `@Entity`, `@Query`, `@EntityGraph`. **Transverse** : `@Async`, `@Scheduled`, `@Cacheable`, `@EventListener`, `@PreAuthorize`. Expliquez le *pourquoi* de deux ou trois (par exemple les proxies derrière `@Transactional`), pas seulement la liste.

**Exemple :**

```java
@Configuration
class PaymentConfig {
    @Bean @Primary PaymentGateway stripe() { return new StripeGateway(); }
    @Bean @ConditionalOnProperty("payment.sandbox") PaymentGateway sandbox() { return new FakeGateway(); }
}

@Service
class CheckoutService {
    private final PaymentGateway gateway;
    CheckoutService(@Qualifier("stripe") PaymentGateway gateway) { this.gateway = gateway; }   // @Autowired inutile

    @Transactional @PreAuthorize("hasRole('CUSTOMER')")
    public Receipt pay(Order order) { return gateway.charge(order); }
}
```

#### Q11. 🟡 Quels design patterns apparaissent naturellement dans le fonctionnement de Spring lui-même ? {#design-patterns-show-up-naturally}
**Réponse :**

- **DI / IoC** : l'injection par constructeur, setter et champ implémentent directement ce pattern.
- **Singleton** : le scope de bean par défaut — `@Service` applique effectivement Singleton, une seule
  instance partagée que le conteneur injecte partout où elle est nécessaire.
- **Factory** : `ApplicationContext` et les implémentations de `FactoryBean` agissent comme des factories qui
  créent et gèrent les beans, au lieu que les appelants instancient des objets avec `new`.
- **Strategy** : injection de différentes implémentations d'une même interface selon le contexte
  (par ex. plusieurs implémentations de `PaymentProcessor` sélectionnées à l'exécution).
- **Proxy** : un objet substitut qui contrôle l'accès au vrai bean — exactement le mécanisme
  derrière `@Transactional`, la sécurité au niveau des méthodes, et l'AOP en général.
- **Template** : des abstractions comme `JdbcTemplate` prennent en charge le code répétitif d'une
  opération (ouvrir la connexion, exécuter la requête, gérer les exceptions, fermer la connexion) tout en vous laissant
  brancher uniquement la partie qui varie.

**Exemple :**

```java
// Proxy : @Transactional enveloppe le bean pour que start/commit/rollback se fassent autour de votre code.
@Transactional
public void placeOrder(Order order) { repository.save(order); }

// Template : JdbcTemplate masque le code répétitif connexion/exception/fermeture — vous fournissez
// uniquement le SQL et la fonction de mapping des lignes, les parties qui varient réellement.
List<Order> pending = jdbcTemplate.query(
    "select * from orders where status = ?",
    (rs, rowNum) -> new Order(rs.getString("id"), rs.getString("status")),
    "PENDING");
```

**Pourquoi c'est un piège :** nommer les patterns est la moitié facile ; la question de suivi qui intéresse vraiment un
recruteur est de repérer où l'abstraction fuit — par ex. supposer qu'un singleton `@Service` est
sûr pour un état d'instance mutable (Q7), ou qu'un proxy CGLIB se comporte à l'identique de l'objet réel
qu'il enveloppe (Q54). Réciter « Spring utilise Singleton, Factory, Proxy... » sans être capable de
nommer un mode de défaillance concret pour au moins l'un d'eux est une réponse superficielle.

### Spring Boot : starters, auto-configuration, démarrage

#### Q12. 🟢 Qu'est-ce que Spring Boot, et en quoi diffère-t-il de Spring « classique » ? {#spring-boot-differ-plain-spring}
Spring Boot est une couche opinionated par-dessus le Spring Framework qui supprime la plupart de la configuration
manuelle. Là où Spring classique demande beaucoup de configuration XML ou Java et un serveur provisionné
séparément, Spring Boot auto-configure les beans en fonction des dépendances présentes dans le
classpath, embarque un serveur (Tomcat, Jetty ou Undertow) pour que l'application tourne comme un jar
autonome, et intègre des fonctionnalités prêtes pour la production (métriques, health checks, configuration
externalisée) d'office — ce qui explique aussi pourquoi c'est le choix par défaut pour les microservices.

**Exemple :**

```xml
<!-- pom.xml : un starter remplace une douzaine de dépendances alignées en version -->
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
// ./mvnw package && java -jar target/app.jar  -> Tomcat embarqué sur :8080, pas de WAR, pas de serveur externe
```

#### Q13. 🟢 Que fait réellement `@SpringBootApplication` ? {#springbootapplication}
C'est une annotation de commodité qui regroupe trois autres annotations sur la classe principale : `@Configuration` (marque
la classe comme source de définitions de beans), `@EnableAutoConfiguration` (active l'auto-configuration
basée sur le classpath), et `@ComponentScan` (scanne le package courant et ses
sous-packages à la recherche de composants). La comprendre comme trois annotations distinctes compte dès
qu'il faut personnaliser une seule d'entre elles — par ex. exclure une classe d'auto-configuration précise
sans renoncer au component scanning.

**Exemple :**

```java
// @SpringBootApplication est un raccourci pour ces trois-là :
@Configuration
@EnableAutoConfiguration
@ComponentScan                       // scanne com.acme.shop et en dessous -- placez la classe dans le package racine
class App {}

// Ne personnaliser qu'une partie, ex. retirer une auto-configuration en gardant le reste :
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
class App {}
// Voir ce qui a été appliqué : java -jar app.jar --debug   (affiche le rapport d'évaluation des conditions)
```

Ce que fait Spring Boot, en simplifié (proche de `DataSourceAutoConfiguration`) : une auto-configuration est une classe `@AutoConfiguration` à conditions, déclarée dans `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Ajouter `spring-boot-starter-data-jpa` suffit à avoir Hibernate, un pool HikariCP et une `DataSource` configurés ; on reprend la main en déclarant son propre bean (`@ConditionalOnMissingBean`). Rapport complet : `--debug` ou `GET /actuator/conditions`.

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)              // seulement si une classe JDBC est sur le classpath
class MyDataSourceAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean                       // seulement si l'application n'a pas déclaré le sien
    DataSource dataSource(DataSourceProperties props) {
        return props.initializeDataSourceBuilder().build();   // url, user, password lus dans application.yml
    }
}
```

#### Q14. 🟢 À quoi ressemble un projet Spring Boot typique, et qu'est-ce qu'un « starter » ? {#spring-boot-project-structure-starters}
Un projet Boot est un projet Maven/Gradle classique avec **une classe `main`** annotée `@SpringBootApplication`, votre code dans les sous-packages de cette classe, et la configuration dans `src/main/resources/application.yml`. Un **starter** est simplement une dépendance qui apporte un ensemble cohérent de bibliothèques, sans que vous choisissiez les versions : `spring-boot-starter-web` = Spring MVC + Jackson + Tomcat embarqué, `-data-jpa` = Hibernate + Spring Data + HikariCP, `-security`, `-test`, `-actuator`, `-validation`. Le parent/BOM de Boot fixe des versions compatibles pour tout.

**Exemple :**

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
<!-- pas de <version> : le BOM de Boot la choisit -->
```

**Pourquoi c'est un piège :** la classe main doit être dans le **package racine** : le scan de composants ne regarde que son package et en dessous, donc un `@Service` dans un package voisin n'est jamais créé, sans erreur claire (« No qualifying bean »).

#### Q15. 🟡 Qu'est-ce qu'un starter Spring Boot et comment en construire un ? {#custom-spring-boot-starter}
**Réponse :** Un **starter** est un descripteur de dépendances qui apporte un ensemble cohérent de bibliothèques (`spring-boot-starter-web` = Spring MVC + Jackson + Tomcat) pour ne pas gérer les versions. Un **starter personnalisé** comprend en général deux modules : (1) `my-lib-spring-boot-autoconfigure` avec la logique : une classe `@ConfigurationProperties(prefix = "my.lib")`, une classe `@AutoConfiguration` créant les beans avec `@ConditionalOnMissingBean`/`@ConditionalOnProperty`, et le fichier `.imports` qui l'enregistre ; (2) `my-lib-spring-boot-starter`, un POM vide dépendant du module autoconfigure et de la bibliothèque. Nommage : `acme-spring-boot-starter` (le préfixe `spring-boot-starter-*` est réservé à Spring). Annotations personnalisées : une méta-annotation (`@Target/@Retention`, composée de `@Component`, `@Transactional`...) ou une annotation consommée par un aspect ou un `ImportSelector`.

#### Q16. 🟡 Comment fonctionne l'auto-configuration de Spring Boot en interne, et comment la personnaliser ? {#autoconfiguration-internals-conditional}
**Réponse :** `@SpringBootApplication` inclut `@EnableAutoConfiguration`, qui importe les classes d'auto-configuration listées dans `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (dans chaque starter). Chacune est une `@Configuration` normale protégée par des **conditions** : `@ConditionalOnClass` (bibliothèque présente dans le classpath), `@ConditionalOnMissingBean` (s'efface si vous définissez le vôtre), `@ConditionalOnProperty(name = "x", havingValue = "true")`, `@ConditionalOnWebApplication`... C'est ainsi qu'il décide quoi créer : une `DataSource` n'est construite que si un driver est présent et qu'aucun bean `DataSource` n'existe, depuis `spring.datasource.*`. Personnalisation : définir son propre bean (l'auto-config s'efface), les propriétés, `exclude` sur `@SpringBootApplication`, l'ordre avec `@AutoConfigureBefore/After`. Déboguer avec `--debug` ou l'endpoint `/actuator/conditions`, qui montrent les conditions satisfaites ou non.

#### Q17. 🟡 Que se passe-t-il, étape par étape, au démarrage d'une application Spring Boot ? {#happens-step-step-spring-boot}
**Réponse :** `SpringApplication.run()` fait en gros ceci : (1) déduit le type d'application (servlet, réactive, aucune) à
partir du classpath et charge les `ApplicationContextInitializer` et `ApplicationListener` déclarés dans
`META-INF/spring.factories` ; (2) prépare l'`Environment` : lit `application.yml`, les profils, les variables
d'environnement et les arguments de ligne de commande selon leur ordre de priorité (voir
[Spring Q21](spring-architecture.md#precedence-order-across-different-ways)) ; (3) affiche la bannière et crée l'`ApplicationContext` ; (4) **charge les
définitions de beans** : `@ComponentScan` trouve les classes `@Component`/`@Service`/`@Repository`, les classes
`@Configuration` sont analysées, et les classes d'auto-configuration listées dans
`META-INF/spring/...AutoConfiguration.imports` sont évaluées selon des règles `@Conditional...` (un bean `DataSource`
n'apparaît que si un driver est présent et que vous n'en avez pas défini un vous-même) ; (5) les
`BeanFactoryPostProcessor` s'exécutent, puis les beans sont instanciés, injectés et post-traités (les `BeanPostProcessor`
créent les proxies `@Transactional`/`@Async`, voir [Spring Q8](spring-architecture.md#spring-bean-lifecycle-spring-resolve)) ; (6) pour une application web,
le Tomcat embarqué est créé et démarré ; (7) les beans `SmartLifecycle` démarrent, `ContextRefreshedEvent` est émis, puis
les beans `CommandLineRunner`/`ApplicationRunner` s'exécutent et `ApplicationReadyEvent` est publié ; seulement alors la
sonde de readiness passe à `UP`. L'arrêt est symétrique : cesser d'accepter du trafic, vider les requêtes en cours
(`server.shutdown=graceful`), détruire les beans dans l'ordre inverse des dépendances. Un démarrage lent vient presque
toujours de l'étape 4 ou 5 : scan du classpath, beans lourds créés immédiatement (pools de connexions, préchauffage de
cache) ou un `@PostConstruct` qui appelle un service distant.

**Exemple :**

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);          // étapes 1 à 7
    }
    @Bean ApplicationRunner warmUp(SlotCache cache) {    // étape 7 : après que le contexte est prêt
        return args -> cache.preload();
    }
}
// Voir ce que l'auto-config a décidé :  java -jar app.jar --debug     (rapport d'évaluation des conditions)
// Mesurer le démarrage :                --spring.main.lazy-initialization=true  vs  endpoint Actuator /startup
```

**Pourquoi c'est un piège :** mettre des appels distants dans un `@PostConstruct` empêche l'application de démarrer (ou
de devenir prête) quand une dépendance est en panne, et une sonde liveness Kubernetes qui démarre avant la fin de l'étape 7
tue le pod en boucle (voir [Full Stack Q40](fullstack-devops-k8s.md#kubernetes-liveness-readiness-startup-probes)). Utilisez readiness pour « prêt à recevoir du
trafic », pas liveness.

#### Q18. 🟢 `CommandLineRunner` vs `ApplicationRunner`, et comment planifier des tâches dans Spring Boot ? {#commandlinerunner-vs-applicationrunner}
**Réponse :** Les deux exécutent du code une fois **le contexte prêt** et avant que l'application soit considérée démarrée ; ils ne diffèrent que par les arguments : `CommandLineRunner.run(String... args)` reçoit des chaînes brutes, `ApplicationRunner.run(ApplicationArguments args)` reçoit des options analysées (`--name=x`, `getOptionValues`). `@Order` pour en enchaîner plusieurs. Ils servent aux préchauffages ou initialisations ponctuelles ; à garder rapides, car un échec interrompt le démarrage. Planification : `@EnableScheduling` et `@Scheduled(fixedRate | fixedDelay | cron)` sur les méthodes. Pièges : un seul thread par défaut (un job long retarde les autres), une exécution **par instance** (ShedLock ou cluster Quartz en multi-réplicas), et ni retry ni persistance des exécutions manquées.

#### Q19. 🟡 Qu'est-ce qui a changé entre Spring 5, 6 et 7 et Spring Boot 2, 3 et 4, et qu'est-ce qui casse à la migration ? {#spring-boot-versions-2-3-4-migration}
**Réponse :** **Spring 5 / Boot 2** : Java 8+, WebFlux, endpoints fonctionnels, `javax.*`. **Spring 6 / Boot 3** (fin 2022) : Java 17 minimum, **`javax.*` devient `jakarta.*`** (première source de casse à la migration : entités, validation, imports servlet et bibliothèques tierces), Spring Security 6 (DSL lambda, beans `SecurityFilterChain`, `authorizeHttpRequests`), erreurs `ProblemDetail` (RFC 7807), interfaces HTTP déclaratives, support AOT et GraalVM native, Micrometer Observation. Les 3.x suivantes ajoutent les threads virtuels (`spring.threads.virtual.enabled=true`), `RestClient` et `JdbcClient`. **Spring 7 / Boot 4** (fin 2025) : base Jakarta EE 11, null-safety avec JSpecify, versionnement d'API natif, auto-configuration modularisée et Jackson 3. Méthode de migration : une version majeure à la fois (2.7 → 3.x → 4.x), `spring-boot-properties-migrator`, recettes OpenRewrite et guides officiels de migration, corriger les dépréciations avant le saut, et surveiller les dates de support (le support open source d'une ligne Boot est limité : vérifier la politique actuelle). Citez un gain concret (temps de démarrage, threads virtuels) pour montrer que vous migrez pour une raison.

**Exemple :**

```xml
<!-- Boot 2 -> 3 : changement mécanique mais large ; OpenRewrite en fait l'essentiel -->
<plugin>
  <groupId>org.openrewrite.maven</groupId><artifactId>rewrite-maven-plugin</artifactId>
  <configuration><activeRecipes><recipe>org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_3</recipe></activeRecipes></configuration>
</plugin>
<!-- avant / après -->
import javax.persistence.Entity;   ->   import jakarta.persistence.Entity;
http.authorizeRequests().antMatchers("/api/**").hasRole("USER")   ->   http.authorizeHttpRequests(a -> a.requestMatchers("/api/**").hasRole("USER"))
```

### Configuration, profils et logs

#### Q20. 🟢 `@Value` vs `@ConfigurationProperties` — quand utiliser lequel ? {#value-configurationproperties}
`@Value("${app.timeout}")` injecte une propriété dans un champ et convient pour une valeur unique
isolée ou pour une expression SpEL. Dès qu'on a un *groupe* de paramètres liés,
`@ConfigurationProperties(prefix = "app.payment")` lié à une classe (ou, mieux, à un `record`
immuable) est le meilleur outil : tout le groupe est lié à un seul objet typé, le **relaxed binding**
fait correspondre `app.payment.max-retries`, `APP_PAYMENT_MAXRETRIES` et `maxRetries` au même champ,
les valeurs sont converties en vrais types (`Duration`, `DataSize`, enums, listes, objets imbriqués),
`@Validated` associé aux annotations Bean Validation fait **échouer l'application au démarrage** sur un
paramètre manquant ou invalide plutôt qu'à la première utilisation, et Spring Boot génère des métadonnées pour l'IDE afin de
l'autocomplétion. Les compromis de `@Value` : des chaînes éparpillées dans le code sans
endroit unique pour voir ce qu'une application accepte, pas de validation fail-fast, et une correspondance plus stricte
des noms de propriétés. Point pratique : une valeur `@ConfigurationProperties` mal orthographiée ou manquante est
détectée au boot, alors qu'une valeur par défaut `@Value` mal orthographiée peut silencieusement livrer une mauvaise valeur en production.

**Exemple :**

```java
@ConfigurationProperties(prefix = "app.payment")
@Validated
record PaymentProps(@NotBlank String url,
                    @DefaultValue("3") @Min(1) int maxRetries,
                    @DefaultValue("2s") Duration timeout) {}
// @EnableConfigurationProperties(PaymentProps.class) ou @ConfigurationPropertiesScan sur la classe applicative
```

```yaml
app.payment:
  url: https://pay.example.com
  max-retries: 5        # APP_PAYMENT_MAXRETRIES=5 fonctionne aussi ; sans url -> échec au démarrage, pas au premier appel
```

#### Q21. 🟡 Quel est l'ordre de précédence entre les différentes façons de configurer une application Spring Boot ? {#precedence-order-across-different-ways}
**Réponse :** De la priorité la plus haute à la plus basse (en gros) : arguments de ligne de commande,
propriété d'environnement `SPRING_APPLICATION_JSON`, attributs JNDI, propriétés système Java, variables
d'environnement de l'OS, `application-{profile}.properties/yml` spécifiques au profil, le
`application.properties/yml` de base, puis les annotations `@PropertySource` et les valeurs par défaut définies dans le code. L'
implication pratique : une variable d'environnement définie sur un conteneur écrasera tout ce qui est
figé dans le `application.yml` du jar, ce qui est exactement le mécanisme utilisé pour injecter des
secrets et de la config propres à un environnement sans reconstruire l'artefact pour chaque environnement.

**Exemple :**

```bash
$ SPRING_APPLICATION_JSON='{"app.timeout":"5000"}' \
  java -jar app.jar --app.timeout=9000
# --app.timeout=9000 (un argument de ligne de commande) l'emporte sur SPRING_APPLICATION_JSON,
# qui l'emporte à son tour sur ce que application.yml fige dans le jar.
```

**Pourquoi c'est un piège :** « j'ai changé la valeur dans `application.yml` et il utilise toujours l'ancienne »
est l'une des plaintes de debug de configuration les plus courantes, et la vraie cause est presque
toujours une source de priorité supérieure qui écrase silencieusement le fichier que quelqu'un a édité — la solution est
de connaître assez bien l'ordre pour vérifier d'abord la bonne couche au lieu de deviner.

#### Q22. 🟡 Comment utiliser les profils Spring, et quels sont les mauvais usages courants ? {#spring-profiles-common-misuses}
**Réponse :** Les profils changent la **configuration** par environnement ou par capacité : fichiers
`application-{profile}.yml`, documents `spring.config.activate.on-profile`, et `@Profile` sur des beans pour des
implémentations réellement différentes (par exemple une fausse passerelle de paiement en `local`). Activez-les avec
`SPRING_PROFILES_ACTIVE`, et utilisez les **groupes de profils** (`spring.profiles.group.prod=postgres,kafka,json-logs`)
pour composer des capacités. Mauvais usages : `if (profile == "prod")` dans le code métier ; des dizaines de profils
combinés de façon subtile ; des **valeurs propres à un environnement figées dans l'image** (URLs, identifiants) au lieu
d'être injectées par variables d'environnement ou un serveur de configuration ; et des graphes de beans différents en
test et en prod, si bien que le câblage testé n'est pas celui déployé. Bonne règle : les profils décrivent des
*capacités*, les variables d'environnement portent des *valeurs*, et le même artefact tourne partout.

**Exemple :**

```yaml
spring:
  profiles:
    group:
      prod: [postgres, kafka, json-logs]
---
spring.config.activate.on-profile: json-logs
logging.structured.format.console: ecs
```

**Pourquoi c'est un piège :** un bean `@Profile("!prod")` qui désactive la sécurité ou injecte des données de test est
à une variable d'environnement erronée de la production.

#### Q23. 🟡 Comment gérez-vous la configuration dev/staging/prod, et qu'apporte Spring Cloud Config Server ? {#externalised-config-profiles-config-server}
**Réponse :** Garder un seul artefact et externaliser tout ce qui change : `application.yml` pour les valeurs par défaut, `application-{profil}.yml` activé via `SPRING_PROFILES_ACTIVE`, et **variables d'environnement/secrets** (injectés par les ConfigMaps/Secrets Kubernetes) pour les valeurs par environnement, en suivant l'ordre de priorité (les variables d'environnement l'emportent sur les fichiers). Ne jamais brancher de comportement sur le nom du profil dans le code, hors câblage. **Spring Cloud Config Server** centralise la configuration dans un dépôt Git (ou Vault) servi en HTTP : les clients la chargent au démarrage (`spring.config.import=configserver:`), avec versionnement, audit et fichiers par application/profil, et rafraîchissement à chaud (`/actuator/refresh` ou Spring Cloud Bus). Contreparties : un service de plus à exploiter et sécuriser, et un démarrage qui en dépend ; sur Kubernetes, beaucoup préfèrent ConfigMaps + Secrets + GitOps.

#### Q24. 🟢 Comment configure-t-on les logs dans Spring Boot ? {#spring-logging-configuration}
Boot logue via **SLF4J + Logback** sans configuration. On écrit `private static final Logger log = LoggerFactory.getLogger(X.class)` (ou `@Slf4j` de Lombok) et on règle les **niveaux par package** dans `application.yml`. Niveaux, du plus bavard au plus calme : `TRACE < DEBUG < INFO < WARN < ERROR`. Utilisez les placeholders `{}` plutôt que la concaténation, et passez l'exception en **dernier argument** pour garder la stack trace. En conteneur, écrivez sur **stdout** (la plateforme collecte) ; pour une plateforme de logs, utilisez du JSON (Boot 3.4+ : `logging.structured.format.console=ecs`).

**Exemple :**

```yaml
logging:
  level:
    root: INFO
    com.shop.orders: DEBUG          # notre code
    org.hibernate.SQL: DEBUG        # afficher le SQL
    org.springframework.security: WARN
```

```java
log.info("Commande {} payée par le client {}", order.id(), order.customerId());
log.error("Paiement échoué pour la commande {}", order.id(), ex);   // ex en dernier => stack trace
```

**Pourquoi c'est un piège :** `log.debug("Commande " + order)` construit la chaîne même si DEBUG est désactivé ; logguer un mot de passe, un token ou un numéro de carte complet est un incident de sécurité. On change les niveaux à chaud avec `POST /actuator/loggers/{name}` (voir [S12](#during-incident-expected-log-output)).

## Partie 2. Web : Spring MVC et REST

Comment une requête HTTP devient un appel de méthode puis une réponse JSON, et comment gérer erreurs, validation, CORS et appels sortants.

### Spring MVC : de la requête à la réponse

#### Q25. 🟢 Expliquez le flux de Spring MVC de la requête à la réponse. {#flow-spring-mvc-request-response}
**Réponse :** Conteneur de servlets → filtres (sécurité, CORS) → `DispatcherServlet` → `HandlerMapping` trouve la méthode du contrôleur → `HandlerAdapter` lie les arguments (`HttpMessageConverter`, validation, `@PathVariable`) et applique les intercepteurs → contrôleur/service → valeur de retour écrite par un converter (JSON) ou résolue en vue → les exceptions passent par `@ControllerAdvice`/`HandlerExceptionResolver` → réponse renvoyée via les filtres.

#### Q26. 🟢 `@Controller` vs `@RestController`, et `@Component`/`@Service`/`@Repository`/`@Controller` sont-ils seulement sémantiques ? {#controller-vs-restcontroller}
**Réponse :** `@RestController` = `@Controller` + `@ResponseBody` : les valeurs retournées sont sérialisées (JSON) dans le corps de la réponse au lieu d'être interprétées comme des noms de vues. `@Controller` sert aux vues rendues côté serveur (Thymeleaf). Quant aux stéréotypes : ce sont tous des spécialisations de `@Component` détectées par scan, surtout **sémantiques** (ils documentent la couche et facilitent les pointcuts AOP), mais deux ajoutent un comportement : **`@Repository`** ajoute la traduction des exceptions de persistance (exceptions du fournisseur → `DataAccessException`), et **`@Controller`** est détecté par le handler mapping de Spring MVC. `@Service` n'est qu'une étiquette.

#### Q27. 🟢 Comment mappe-t-on une requête à une méthode de contrôleur : `@RequestMapping`, variables de chemin, paramètres, corps et `ResponseEntity` ? {#request-mapping-params-responseentity}
`@GetMapping("/orders/{id}")` (raccourci de `@RequestMapping(method = GET)`) associe URL + verbe HTTP à une méthode. Spring convertit les données de la requête en arguments : `@PathVariable` (le `{id}`), `@RequestParam` (`?status=PAID`), `@RequestBody` (corps JSON → objet via Jackson), `@RequestHeader`. La valeur de retour devient le corps de la réponse ; utilisez **`ResponseEntity`** quand vous maîtrisez aussi le **code de statut et les en-têtes** (201 + `Location`, 404, 204).

**Exemple :**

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

    @GetMapping                                                              // GET /api/orders?status=PAID
    List<OrderDto> list(@RequestParam(defaultValue = "PAID") String status) { return service.byStatus(status); }

    @PostMapping
    ResponseEntity<OrderDto> create(@Valid @RequestBody CreateOrder body) {
        OrderDto created = service.create(body);
        return ResponseEntity.created(URI.create("/api/orders/" + created.id())).body(created);  // 201 + Location
    }
}
```

**Pourquoi c'est un piège :** un POST qui renvoie `200` au lieu de `201`, un « introuvable » renvoyé en `200` avec `null`, ou une erreur dans le corps d'un `200`. Les codes HTTP sont le contrat : 2xx succès, 4xx erreur du client, 5xx faute du serveur.

#### Q28. 🟢 Pourquoi renvoyer des DTO plutôt que des entités JPA depuis un contrôleur ? {#dto-vs-entity-mapping}
Un **DTO** (data transfer object, souvent un `record` Java) est la forme de votre **contrat d'API** ; une **entité** est la forme de vos **tables**. Renvoyer des entités couple l'API publique au schéma (renommer une colonne casse les clients), peut **fuiter des champs** (hash du mot de passe, drapeaux internes), déclenche du **chargement paresseux pendant la sérialisation** (N+1, `LazyInitializationException`, récursion infinie sur les relations bidirectionnelles) et ouvre la porte au mass-assignment en entrée. Mappez à la frontière : à la main pour peu de cas, **MapStruct** (à la compilation, sans réflexion) pour beaucoup.

**Exemple :**

```java
record OrderDto(long id, String status, BigDecimal total) {}              // ce que voit le client
record CreateOrder(@NotNull Long customerId, @NotEmpty List<@Valid Line> lines) {}   // ce qu'il peut envoyer

@Mapper(componentModel = "spring")
interface OrderMapper { OrderDto toDto(Order entity); }                  // MapStruct génère le code
```

**Pourquoi c'est un piège :** « c'est plus rapide de renvoyer l'entité », jusqu'au jour où `Customer.passwordHash` apparaît dans une réponse JSON, ou qu'une sérialisation déclenche 300 requêtes (voir [Q47](#open-view-osiv-default-many)).

#### Q29. 🟡 Filter, interceptor et `@ControllerAdvice` : quelle différence, et quand utiliser chacun ? {#filter-vs-interceptor-vs-advice}
Ils interviennent à des niveaux différents. Un **`Filter` servlet** s'exécute *avant* Spring MVC, sur la requête brute (sécurité, CORS, logs de requête, compression) ; il ne connaît pas les contrôleurs. Un **`HandlerInterceptor`** s'exécute *dans* Spring MVC autour de l'appel du contrôleur (`preHandle`, `postHandle`, `afterCompletion`) et sait **quel handler** va tourner (auth par annotation, chronométrage, locale). **`@ControllerAdvice`** n'est pas dans la chaîne : il centralise `@ExceptionHandler`, `@InitBinder` et `@ModelAttribute`. Ordre : Filter → `DispatcherServlet` → Interceptor → Contrôleur.

**Exemple :**

```java
@Component
class RequestIdFilter extends OncePerRequestFilter {        // niveau HTTP brut : id de corrélation dans les logs
    @Override protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        MDC.put("requestId", UUID.randomUUID().toString());
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
}

@Component
class AuditInterceptor implements HandlerInterceptor {      // niveau MVC : connaît la méthode du handler
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) { /* ... */ return true; }
}
// enregistrement via WebMvcConfigurer.addInterceptors(...)
```

**Pourquoi c'est un piège :** mettre le contrôle d'authentification dans un interceptor « parce que c'est plus simple » laisse ouverts les chemins qu'il ne couvre pas (fichiers statiques, actuator, pages d'erreur). La sécurité appartient à la chaîne de **filtres** Spring Security.

### Validation, gestion des erreurs et CORS

#### Q30. 🟡 Pourquoi `@Valid` ne valide-t-il pas automatiquement les objets imbriqués, et quelle est la correction ? {#doesn-valid-automatically-validate-nested}
**Réponse :** `@Valid` sur un paramètre de contrôleur valide les champs propres de cet objet, mais la
validation ne se propage **pas** automatiquement dans un champ objet imbriqué — un champ imbriqué a aussi
besoin de sa propre annotation `@Valid`, sinon Bean Validation ignore silencieusement sa validation, en
laissant passer un objet imbriqué invalide sans erreur ni avertissement.

**Exemple :**

```java
class OrderRequest {
    @NotNull String customerId;
    AddressRequest shippingAddress; // @Valid manquant — cet objet imbriqué n'est jamais validé
}
class AddressRequest {
    @NotBlank String street;
    @NotBlank String zipCode;
}

@PostMapping("/orders")
ResponseEntity<Order> create(@Valid @RequestBody OrderRequest request) {
    // request.shippingAddress.street == "" passe la validation silencieusement —
    // @NotBlank sur les champs propres de AddressRequest ne s'exécute même jamais.
}

// Correction : propager explicitement.
class OrderRequest {
    @NotNull String customerId;
    @Valid AddressRequest shippingAddress; // maintenant les contraintes imbriquées sont vérifiées aussi
}
```

**Pourquoi c'est un piège :** le DTO de premier niveau paraît entièrement annoté, compile proprement et passe tous les
tests qui n'exercent que les champs de premier niveau — la faille n'apparaît que lorsque de mauvaises données imbriquées atteignent
la base ou un système en aval, en passant une couche de validation dont tout le monde supposait qu'elle avait déjà
tout intercepté.

#### Q31. 🟡 Comment gérer les exceptions globalement dans une API REST Spring Boot ? {#handle-exceptions-globally-spring-boot}
**Réponse :** Avec `@ControllerAdvice` (ou `@RestControllerAdvice`) plus `@ExceptionHandler`,
en centralisant la gestion des erreurs au lieu de disperser des blocs try/catch dans les contrôleurs.

**Exemple :**

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
  @ExceptionHandler(EntityNotFoundException.class)
  public ResponseEntity<ErrorBody> handleNotFound(EntityNotFoundException ex) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND).body(new ErrorBody(ex.getMessage()));
  }

  @ExceptionHandler(Exception.class)
  public ResponseEntity<ErrorBody> handleUnexpected(Exception ex) {
    log.error("unhandled exception", ex);           // détail complet côté serveur
    return ResponseEntity.internalServerError()
        .body(new ErrorBody("Something went wrong")); // message générique et sûr pour l'appelant
  }
}
```

**Pourquoi c'est un piège :** le point de niveau senior n'est pas de savoir que `@ExceptionHandler` existe, c'est de
faire correspondre chaque type d'exception au *bon* statut HTTP et à une forme de corps d'erreur cohérente, et de
ne jamais laisser une `Exception` générique non gérée divulguer une stack trace ou un détail interne (un fragment SQL,
un nom de classe interne) au client — un handler fourre-tout qui retourne
`ex.getMessage()` directement à l'appelant est un bug courant de divulgation d'information caché derrière
ce qui ressemble à une gestion d'erreurs centralisée « propre ».

#### Q32. 🟡 Qu'est-ce que `ProblemDetail` (RFC 9457) et comment renvoyer des erreurs cohérentes ? {#problem-detail-rfc-9457}
Spring 6 / Boot 3 gère nativement le format standard **« problem details »** (`application/problem+json`) : `type`, `title`, `status`, `detail`, `instance` plus vos propriétés. Activez `spring.mvc.problemdetails.enabled=true` pour les erreurs du framework, et renvoyez un `ProblemDetail` depuis votre `@RestControllerAdvice` pour les erreurs métier. Les clients reçoivent **une seule forme d'erreur** pour tous les endpoints.

**Exemple :**

```java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(OrderNotFound.class)
    ProblemDetail notFound(OrderNotFound ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        p.setTitle("Commande introuvable");
        p.setProperty("orderId", ex.orderId());           // champ personnalisé
        return p;
    }
}
// HTTP/1.1 404  {"type":"about:blank","title":"Commande introuvable","status":404,"detail":"No order 42","orderId":42}
```

**Pourquoi c'est un piège :** inventer un JSON d'erreur différent par équipe, ou renvoyer le `getMessage()` d'une `SQLException` (noms de tables, SQL) au client. Renvoyez un code stable et un message sûr ; loguez le détail côté serveur, avec l'id de trace.

#### Q33. 🟡 Comment configurer CORS correctement, et quel est le piège de la combinaison d'une origine wildcard et des credentials ? {#configure-cors-correctly-trap-combining}
**Réponse :** Le configurer globalement via un `WebMvcConfigurer`, ou par contrôleur avec
`@CrossOrigin`. Les navigateurs rejettent (et Spring lui-même rejette à la configuration) la combinaison de
`allowedOrigins("*")` avec `allowCredentials(true)` — une origine wildcard plus cookies/credentials
permettrait à n'importe quel site d'émettre des requêtes authentifiées au nom d'un utilisateur, ce qui est exactement ce que CORS
existe pour empêcher. Si des credentials sont nécessaires, les origines doivent être une allow-list explicite, jamais un
wildcard.

**Exemple :**

```java
@Override
public void addCorsMappings(CorsRegistry registry) {
  registry.addMapping("/**")
    .allowedOrigins("https://app.example.com") // allow-list explicite, pas "*"
    .allowedMethods("GET", "POST", "PUT", "DELETE")
    .allowCredentials(true);
}
// registry.addMapping("/**").allowedOrigins("*").allowCredentials(true);
// lève IllegalArgumentException au démarrage — Spring refuse catégoriquement cette combinaison.
```

**Pourquoi c'est un piège :** un développeur sous pression de deadline qui rencontre une erreur CORS dans la console du navigateur
se rabat sur `allowedOrigins("*")` comme correction la plus rapide — ce qui est exactement la seule
combinaison qui soit échoue net (avec credentials) soit ouvre silencieusement l'API à n'importe quelle
origine (sans credentials, mais avec des données sensibles retournées quand même).

*Voir aussi :* [API REST Q23](rest-api.md#cors-csrf-basics) pour le côté navigateur : preflights, cookies `SameSite`, et pourquoi curl ne voit jamais CORS.

### Appeler d'autres services et temps réel

#### Q34. 🟢 `RestTemplate` vs `WebClient` : comment fonctionnent-ils et lequel préférez-vous ? {#resttemplate-vs-webclient}
**Réponse :** `RestTemplate` est le client classique **bloquant** : un thread est retenu par appel en cours ; il est en mode maintenance. `WebClient` (Spring WebFlux) est **non bloquant** sur Reactor Netty : les appels retournent `Mono`/`Flux`, quelques threads d'event loop gèrent de nombreux appels concurrents, avec streaming, contre-pression et timeouts/retries fluides ; il peut aussi s'utiliser en synchrone avec `.block()`. Option plus récente : **`RestClient`** (Spring 6.1), un client fluide *bloquant* au style de `WebClient`, et les interfaces déclaratives `@HttpExchange`. Préférence : `RestClient` dans une appli MVC classique (simple, et avec les threads virtuels ça passe à l'échelle), `WebClient` dans un pipeline réactif ou pour du streaming/beaucoup d'appels parallèles. Toujours définir des timeouts de connexion/lecture, un pool de connexions et des métriques.

#### Q35. 🟡 Comment appeler un autre service HTTP : `RestClient` et interfaces HTTP déclaratives ? {#restclient-http-interface}
Depuis Spring 6.1 / Boot 3.2, **`RestClient`** est le client moderne **bloquant et fluide** (ce que `RestTemplate` aurait dû être) et les **interfaces `@HttpExchange`** génèrent l'implémentation à partir d'une interface, comme Feign mais intégré. Configurez toujours des **timeouts de connexion et de lecture**, et traduisez les erreurs HTTP en vos propres exceptions. Réservez `WebClient` au cas vraiment réactif (voir [Q34](#resttemplate-vs-webclient)).

**Exemple :**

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

// Version déclarative : on écrit l'interface, Spring écrit le client
interface PricingApi { @GetExchange("/prices/{sku}") BigDecimal price(@PathVariable String sku); }
PricingApi api = HttpServiceProxyFactory.builderFor(RestClientAdapter.create(pricingClient)).build().createClient(PricingApi.class);
```

**Pourquoi c'est un piège :** un client par défaut n'a **aucun timeout** : une dépendance lente bloque tous les threads de requête (voir [S20](#threads-pile-up-service-stops)).

#### Q36. 🟢 Comment documente-t-on une API REST avec OpenAPI / Swagger dans Spring Boot ? {#openapi-springdoc}
Ajoutez **`springdoc-openapi-starter-webmvc-ui`** : il analyse vos contrôleurs à l'exécution et sert le **JSON OpenAPI 3** sur `/v3/api-docs` et une **Swagger UI** interactive sur `/swagger-ui.html`. Enrichissez avec `@Operation`, `@ApiResponse`, `@Schema`. Deux approches : **code-first** (ci-dessus ; la doc suit le code) ou **contract-first** (on écrit le YAML, on génère interfaces/DTO avec `openapi-generator` ; mieux quand plusieurs équipes s'accordent sur l'API avant de coder). Publiez le JSON pour générer des SDK, et détectez les ruptures de compatibilité en CI.

**Exemple :**

```java
@Operation(summary = "Trouver une commande", responses = {
    @ApiResponse(responseCode = "200"), @ApiResponse(responseCode = "404", description = "Id inconnu")})
@GetMapping("/{id}") OrderDto get(@PathVariable long id) { ... }
```

```yaml
springdoc.swagger-ui.enabled: false      # profil prod : garder le JSON si besoin, masquer l'UI
```

**Pourquoi c'est un piège :** une Swagger UI publique en production annonce tous les endpoints, y compris internes ; et une spec code-first que personne ne compare laisse un champ renommé casser les clients mobiles sans bruit.

#### Q37. 🟡 WebSocket ou Server-Sent Events : comment pousser des données de Spring vers le navigateur ? {#websocket-sse-spring}
HTTP requête/réponse ne peut pas pousser. **SSE** (Server-Sent Events) est une réponse HTTP longue durée dans laquelle le serveur écrit : **à sens unique** serveur → navigateur, texte, reconnexion automatique, passe les proxys ; en MVC on renvoie un **`SseEmitter`**. **WebSocket** est un canal persistant **bidirectionnel** (chat, jeux, édition collaborative) ; Spring offre un `WebSocketHandler` brut ou **STOMP** (messages pub/sub avec `@MessageMapping`, `SimpMessagingTemplate`). Règle : notifications, barres de progression, tableaux de bord live → **SSE** ; vrai bidirectionnel faible latence → **WebSocket**.

**Exemple :**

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

**Pourquoi c'est un piège :** chaque connexion ouverte occupe un thread (MVC) ou de la mémoire ; avec plusieurs instances derrière un load balancer, un événement produit sur l'instance A n'atteint pas un client connecté à B sans broker (pub/sub Redis, relais STOMP RabbitMQ). Prévoyez aussi des timeouts d'inactivité et la reconnexion.

#### Q38. 🟡 Quel est le modèle d'exécution de WebFlux, et que se passe-t-il si on y appelle du code bloquant ? {#webflux-execution-model-happens-call}
**Réponse :** WebFlux tourne sur un petit nombre de **threads d'event loop** (Netty, environ un par cœur CPU). Une
requête est un pipeline d'opérateurs `Mono`/`Flux` ; rien ne s'exécute tant que personne ne souscrit, et pendant
l'attente d'I/O aucun thread n'est occupé. Quelques threads servent ainsi de nombreuses connexions simultanées, avec de
la **backpressure** pour qu'un consommateur lent freine un producteur rapide. La règle qui en découle : **ne jamais
bloquer un thread d'event loop**. Un appel JDBC, `RestTemplate`, `Thread.sleep` ou `.block()` sur un thread Netty
bloque toutes les requêtes partageant cette boucle. Utilisez des drivers réactifs (R2DBC, `WebClient`, Mongo/Redis
réactifs), ou isolez les appels bloquants inévitables avec `subscribeOn(Schedulers.boundedElastic())`. **BlockHound**
détecte les appels bloquants en test. Avec les virtual threads, beaucoup d'équipes restent désormais sur Spring MVC ;
voir [Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux) pour ce compromis.

**Exemple :**

```java
// ⛔ bloque l'event loop
return Mono.just(jdbcTemplate.queryForObject(SQL, Long.class, id));
// ✅ isoler l'appel bloquant
return Mono.fromCallable(() -> jdbcTemplate.queryForObject(SQL, Long.class, id))
           .subscribeOn(Schedulers.boundedElastic());
```

**Pourquoi c'est un piège :** tout fonctionne parfaitement en test à faible charge ; sous un vrai trafic, la latence
explose sur tous les endpoints à la fois parce que quatre threads d'event loop sont coincés dans JDBC.

## Partie 3. Données : JDBC, JPA, MyBatis, transactions, cache

Trois façons de parler à une base, comment choisir, et comment transactions et caches s'y ajoutent.

### JDBC pur et migrations de schéma

#### Q39. 🟢 Comment connecte-t-on une base dans Spring Boot, comment les tables sont-elles créées (Hibernate DDL auto), et comment ça marche dans le cloud ? {#spring-boot-database-connection-ddl-auto}
**Réponse :** Ajouter le driver JDBC et définir `spring.datasource.url`, `username`, `password` (et `spring.jpa.*`) ; Boot auto-configure une `DataSource` **HikariCP**, une `EntityManagerFactory` et un gestionnaire de transactions. `spring.jpa.hibernate.ddl-auto` contrôle la génération du schéma : `none` (défaut pour les vraies bases), `validate` (vérifie la cohérence des entités), `update`, `create`, `create-drop`. `update/create` seulement en local/H2 pour les tests ; en production, des migrations **Flyway ou Liquibase** avec `validate` ou `none`, car `update` ne sait ni supprimer, ni renommer, ni migrer des données sûrement. Dans le cloud : jamais d'identifiants en dur ; injecter URL/identifiants par variables d'environnement ou un gestionnaire de secrets (AWS Secrets Manager, Secrets Kubernetes, Vault), une base managée (RDS) en sous-réseau privé avec TLS, l'authentification IAM de la base si disponible, et un pool Hikari dimensionné selon la limite de la base sur l'ensemble des réplicas.

#### Q40. 🟢 Comment utiliser `JdbcTemplate` et `JdbcClient` pour du SQL pur ? {#jdbctemplate-jdbcclient}
Le JDBC brut, c'est ouvrir une connexion, préparer un statement, boucler sur un `ResultSet`, tout fermer et traduire `SQLException`. **`JdbcTemplate`** fait tout ce code répétitif (pattern Template) : vous fournissez **SQL + paramètres + un `RowMapper`**, il gère connexion, statement, nettoyage et convertit les erreurs en `DataAccessException` non vérifiée. **`NamedParameterJdbcTemplate`** utilise des paramètres `:nom`, et **`JdbcClient`** (Spring 6.1) est l'API fluide plus récente au-dessus des deux. Utilisez toujours des **paramètres liés** (`?` / `:nom`), jamais de concaténation. Les transactions viennent toujours de `@Transactional`.

**Exemple :**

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
// Insertion en masse : new JdbcTemplate(ds).batchUpdate("INSERT INTO ...", list, 500, (ps, o) -> { ps.setLong(1, o.id()); ... });
```

**Pourquoi c'est un piège :** `"... WHERE name = '" + name + "'"` est une injection SQL (voir [Sécurité Q5](security.md#sql-injection-escaping-input-wrong)) ; et un `query()` qui renvoie des millions de lignes les charge toutes en mémoire : streamez, ou paginez par keyset.

#### Q41. 🟢 Comment versionner le schéma de base avec Flyway ou Liquibase ? {#flyway-liquibase-migrations}
Ne laissez jamais Hibernate créer le schéma de production (`ddl-auto=update`). Utilisez un **outil de migration** : le schéma est une liste de **scripts versionnés** appliqués dans l'ordre au démarrage et consignés dans une table d'historique, si bien que chaque environnement (poste, CI, prod) atteint le même état. **Flyway** = fichiers SQL `V1__create_orders.sql` dans `db/migration` (simple, le plus courant). **Liquibase** = changelogs XML/YAML/SQL avec métadonnées de rollback et `contexts`. Boot les exécute automatiquement si le starter est présent ; réglez ensuite `ddl-auto=validate` pour qu'Hibernate ne fasse que **vérifier** mapping vs schéma.

**Exemple :**

```sql
-- src/main/resources/db/migration/V2__add_order_currency.sql   (ne jamais modifier un fichier déjà appliqué !)
ALTER TABLE orders ADD COLUMN currency CHAR(3) NOT NULL DEFAULT 'EUR';
```

```yaml
spring.jpa.hibernate.ddl-auto: validate
spring.flyway.baseline-on-migrate: true   # adopter une base existante
```

**Pourquoi c'est un piège :** modifier une migration déjà appliquée fait échouer le checksum au démarrage suivant ; et « expand/contract » compte pendant les déploiements progressifs : ajoutez d'abord la colonne (l'ancien code l'ignore), déployez, puis supprimez l'ancienne dans une version ultérieure (voir [Persistance S5](persistence-sql-postgres.md#schema-migration-locks-production-table)).

### Spring Data JPA

#### Q42. 🟢 Comment mappe-t-on des entités avec Spring Data JPA, et qu'est-ce que le cycle de vie d'une entité / le contexte de persistance ? {#jpa-entity-mapping-lifecycle}
**JPA** mappe des classes sur des tables (`@Entity`, `@Id`, `@Column`) et des relations (`@ManyToOne`, `@OneToMany(mappedBy=...)`) ; **Hibernate** l'implémente ; **Spring Data JPA** génère les repositories à partir d'une interface (`JpaRepository<Order, Long>`). Dans une transaction, le **contexte de persistance** (cache de premier niveau) suit chaque entité chargée : états **transient** (nouvelle), **managed** (suivie), **detached** (transaction finie) et **removed**. Au commit, Hibernate fait le **dirty checking** : il compare les entités suivies à leur instantané et émet lui-même l'`UPDATE`, donc on n'appelle pas `save()` pour une entité qu'on vient de charger. Les relations sont **LAZY** par défaut pour les collections (gardez aussi `@ManyToOne(fetch = LAZY)`), chargées au premier accès.

**Exemple :**

```java
@Entity @Table(name = "orders")
class Order {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    @ManyToOne(fetch = FetchType.LAZY) Customer customer;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true) List<OrderLine> lines = new ArrayList<>();
    @Enumerated(EnumType.STRING) Status status;       // STRING, jamais ORDINAL
}
interface OrderRepository extends JpaRepository<Order, Long> { List<Order> findByStatus(Status s); }

@Transactional
void pay(long id) {
    Order o = repo.findById(id).orElseThrow();   // managed
    o.setStatus(Status.PAID);                     // pas de save() : flush au commit
}
```

**Pourquoi c'est un piège :** `@Enumerated(ORDINAL)` casse dès qu'on réordonne l'enum ; `@Data`/`equals` sur des entités à relations bidirectionnelles boucle à l'infini ; `EAGER` « pour éviter `LazyInitializationException` » crée du N+1 partout (voir [Q46](#causes-n-1-query-problem)).

#### Q43. 🟡 Requêtes dérivées Spring Data, `@Query` et projections — quand utiliser chacune ? {#spring-data-derived-queries-query}
**Réponse :** Les **requêtes dérivées** (`findByStatusAndCreatedAtAfter`) conviennent pour une ou deux conditions
simples ; au-delà, le nom de méthode devient illisible, passez alors à **`@Query`** (JPQL ou natif) ou aux
**Specifications/Querydsl** pour les filtres dynamiques. Les **projections** ne renvoient que les colonnes utiles au
lieu d'entités complètes : **projection par interface** (getters correspondant aux propriétés), **projection DTO/record**
(`select new com.acme.OrderSummary(o.id, o.total) ...` ou un type record en retour), ou **projection dynamique**
(`<T> List<T> findByStatus(Status s, Class<T> type)`). Utilisez les projections pour les listes et API en lecture
seule : elles évitent de charger les associations, sautent le dirty checking et gardent les entités hors de la couche
web. Utilisez des entités quand vous allez les modifier et les sauvegarder.

**Exemple :**

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    List<Order> findByCustomerIdAndStatus(long customerId, Status status);          // dérivée

    record OrderSummary(Long id, BigDecimal total, Instant createdAt) {}
    @Query("select new com.acme.order.OrderRepository$OrderSummary(o.id, o.total, o.createdAt) "
         + "from Order o where o.customerId = :customerId order by o.createdAt desc")
    Page<OrderSummary> summaries(long customerId, Pageable page);                    // projection DTO
}
```

**Pourquoi c'est un piège :** une **projection par interface ouverte** utilisant SpEL
(`@Value("#{target.firstName + ' ' + target.lastName}")`) charge quand même l'entité complète : on perd le bénéfice en
croyant l'avoir.

#### Q44. 🟡 Comment construire des requêtes dynamiques avec les Specifications Spring Data JPA, et quand les préférer à JPQL ou aux requêtes dérivées ? {#spring-data-jpa-specification-dynamic-queries}
**Réponse :** Une `Specification<T>` est un prédicat réutilisable construit avec l'API Criteria. Le repository étend `JpaSpecificationExecutor<T>` et on appelle `findAll(spec, pageable)`. De petites specs (`hasStatus`, `createdAfter`, `nameContains`) se combinent avec `and`/`or`/`not`, et un filtre `null` n'ajoute simplement aucun prédicat, ce qui rend propres les formulaires de recherche facultatifs. Choisir les **requêtes dérivées** pour 1 à 2 critères fixes (`findByStatusAndCustomerId`), **JPQL `@Query`** pour des requêtes fixes et lisibles avec jointures ou projections, les **Specifications** (ou QueryDSL) quand **l'ensemble des filtres est dynamique**. Pièges : une jointure dans une spec combinée à la pagination duplique des lignes (utiliser `distinct` ou une sous-requête), les `fetch` joins cassent la requête de comptage de `Page`, et l'API Criteria est verbeuse : garder chaque spec minuscule et testée. On peut aussi combiner les Specifications avec `@EntityGraph` sur la méthode du repository pour éviter le N+1.

**Exemple :**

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

#### Q45. 🟡 Comment fonctionne la pagination dans Spring Data, et en quoi `Page`, `Slice` et keyset (scroll) diffèrent-ils ? {#spring-data-pagination-page-slice-keyset}
**Réponse :** Un `Pageable` (numéro de page, taille, tri) est passé à une méthode du repository. **`Page<T>`** renvoie le contenu plus le **nombre total**, ce qui coûte un `SELECT COUNT(*)` supplémentaire (lent sur de grosses tables). **`Slice<T>`** sait seulement s'il existe une tranche suivante (il lit `size + 1` lignes), sans comptage : idéal pour « charger plus » et le scroll infini. Les deux utilisent `OFFSET`, qui ralentit et peut sauter ou répéter des lignes si les données changent pendant la pagination (voir [Persistence Q21](persistence-sql-postgres.md#offset-pagination-get-slower-less)). **Keyset / scroll** (`ScrollPosition`, `Window<T>`, Spring Data 3.1+) retient la dernière clé vue et interroge `WHERE (created_at, id) < (?, ?)` : coût constant, stable face aux écritures, mais pas de saut à la page N. Règles : toujours ajouter un **critère de départage unique** au tri (`id`), plafonner la taille de page côté serveur (`spring.data.web.pageable.max-page-size`), et ne jamais `fetch join` une collection avec pagination (Hibernate pagine en mémoire : `HHH000104`) : lire d'abord les ids, ou utiliser `@BatchSize`/un `@EntityGraph` sur une association to-one seulement. Exposer une forme d'API stable (un DTO de page, pas le JSON de `Page` du framework).

**Exemple :**

```java
Page<Order>   page  = repo.findByStatus(OPEN, PageRequest.of(2, 20, Sort.by("id")));          // requête COUNT
Slice<Order>  slice = repo.findByStatus(OPEN, PageRequest.of(2, 20, Sort.by("id")));          // pas de COUNT
Window<Order> win   = repo.findFirst20ByStatusOrderByIdAsc(OPEN, ScrollPosition.keyset());     // keyset
Window<Order> next  = repo.findFirst20ByStatusOrderByIdAsc(OPEN, win.positionAt(win.size() - 1));
```

#### Q46. 🟡 Qu'est-ce qui cause le problème des requêtes N+1 en JPA, et comment le détecter et le corriger ? {#causes-n-1-query-problem}
**Réponse :** Traité dans [Persistence Q68](persistence-sql-postgres.md#n-1-query-problem-name) (causes et correctifs) et [Persistence S2](persistence-sql-postgres.md#apm-tool-flags-dozens-near) (le repérer en production).
Angle Spring : le détecter en test avec `spring.jpa.show-sql=true` et les statistiques Hibernate, puis vérifier le nombre de requêtes. Le corriger avec un `JOIN FETCH` ou un `@EntityGraph` propre à la requête, jamais avec un `FetchType.EAGER` global sur le mapping.

#### Q47. 🟡 Qu'est-ce que l'Open-in-View (OSIV), pourquoi est-il activé par défaut, et pourquoi beaucoup d'équipes le désactivent-elles ? {#open-view-osiv-default-many}
**Réponse :** Avec `spring.jpa.open-in-view=true` (le défaut de Spring Boot — il journalise un
avertissement au démarrage à ce sujet), un `OpenEntityManagerInViewInterceptor` lie un `EntityManager` JPA au
thread de la requête pour *toute la requête HTTP*, du contrôleur jusqu'à la sérialisation JSON. Le
bénéfice est la commodité : les associations lazy peuvent encore être chargées après le retour de la méthode
de service `@Transactional`, donc un contrôleur ou un sérialiseur Jackson parcourant `order.getLines()` ne
lève pas de `LazyInitializationException`. Les coûts sont réels. Le persistence context — et,
dès que la première requête s'exécute, typiquement une **connexion de base de données du pool** — reste ouvert jusqu'à ce que la
réponse soit écrite, donc un contrôleur qui fait un appel HTTP lent, ou un client avec une connexion lente,
retient une connexion qu'il n'utilise pas et vide le pool sous charge (S7). Il masque aussi les requêtes N+1
(Q46) : les chargements lazy qui se déclenchent pendant la sérialisation ont lieu en dehors de toute méthode
de service et sont faciles à manquer en review, donc 1 + N requêtes partent sans
frontière transactionnelle autour d'elles. Le désactiver (`spring.jpa.open-in-view=false`) impose la
bonne conception : les services récupèrent exactement ce dont la réponse a besoin (`JOIN FETCH`, `@EntityGraph`, ou projections
DTO) dans la transaction, et les contrôleurs retournent des DTOs, jamais des entités. Le coût de
migration est une vague de `LazyInitializationException`s qui pointent chacune un fetch manquant — ce qui est
justement le but.

**Exemple :**

```java
// OSIV activé : compile, fonctionne, et masque un N+1 lent qui retient une connexion pendant la sérialisation.
@GetMapping("/orders/{id}")
Order get(@PathVariable long id) {
    return orders.findById(id).orElseThrow();   // retourne une entité ; les lignes se chargent en lazy pendant que
}                                               // Jackson la sérialise — hors de toute tx

// OSIV désactivé : le service charge ce dont la vue a besoin, en une requête, dans la transaction.
@Transactional(readOnly = true)
public OrderView get(long id) {
    return orders.findViewById(id);             // @Query("select new ...OrderView(...) ...")
}
// application.yml:  spring.jpa.open-in-view: false
```

**Pourquoi c'est un piège :** « OSIV est activé par défaut, donc ça doit aller » — le défaut existe par
commodité et pour les démos. Les recruteurs s'en servent pour vérifier que vous comprenez qu'une
exception de lazy-loading est un *signal de conception*, pas une nuisance à faire taire en gardant la
session ouverte plus longtemps.

#### Q48. 🟡 Comment éviter les mises à jour perdues (`@Version`), faire des mises à jour en masse (`@Modifying`) et remplir les colonnes d'audit ? {#jpa-optimistic-locking-modifying-auditing}
**Verrouillage optimiste** : ajoutez `@Version` à une entité ; Hibernate ajoute `WHERE version = ?` à chaque update et lève **`OptimisticLockingFailureException`** si quelqu'un d'autre a modifié la ligne depuis votre lecture : l'utilisateur réessaie au lieu d'écraser en silence. **Mises à jour en masse** : un `@Modifying @Query("update ...")` exécute un seul ordre SQL (rapide) mais **contourne le contexte de persistance**, donc les entités déjà chargées sont périmées : ajoutez `clearAutomatically = true`. **Audit** : `@EnableJpaAuditing` + `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy` remplissent les colonnes automatiquement.

**Exemple :**

```java
@Entity @EntityListeners(AuditingEntityListener.class)
class Account {
    @Id Long id;
    @Version long version;                       // 0, 1, 2... incrémenté à chaque update
    @CreatedDate Instant createdAt;
    @LastModifiedDate Instant updatedAt;
    BigDecimal balance;
}
@Modifying(clearAutomatically = true)
@Query("update Order o set o.status = 'EXPIRED' where o.status = 'NEW' and o.createdAt < :limit")
int expireOld(@Param("limit") Instant limit);     // 1 ordre SQL au lieu de charger 50 000 entités
```

**Pourquoi c'est un piège :** deux utilisateurs modifient le même compte : sans `@Version`, la dernière écriture gagne et de l'argent disparaît ; et une requête `@Modifying` hors `@Transactional` échoue avec « TransactionRequiredException ». Attrapez l'échec optimiste à la frontière et renvoyez `409 Conflict`.

#### Q49. 🟡 Comment traiter 100 000 (ou des millions de) enregistrements sans tout charger en mémoire ? {#process-100k-records-without-loading-memory}
**Réponse :** Traiter par **lots**, jamais de `findAll()`. Options : **pagination/keyset** (`Pageable` ou `WHERE id > :dernier ORDER BY id LIMIT n`) dans une boucle ; **streaming** (`Stream<Entity>` dans une méthode `@Transactional(readOnly = true)`, `fetchSize` JDBC / curseur côté serveur, en fermant le stream) ; **Spring Batch** (lecture-traitement-écriture par chunks avec reprise et skip) ; **SQL en masse** (`INSERT … SELECT`, `UPDATE … WHERE`) quand aucune logique Java n'est nécessaire. En écriture : inserts/updates en batch (`hibernate.jdbc.batch_size`), et `flush()` + `clear()` du contexte de persistance à chaque lot pour que le cache de premier niveau ne grossisse pas. Pour les fichiers, lire ligne à ligne (`BufferedReader.lines`, `Files.lines`), pas `readAllLines`. Borner la mémoire par la taille du lot, rendre les lots idempotents et valider par lot.

### MyBatis et choix de l'outil

#### Q50. 🟢 Qu'est-ce que MyBatis et comment écrit-on un mapper ? {#mybatis-mapper-basics}
**MyBatis** est un **mappeur SQL** : vous écrivez le SQL, il lie les paramètres et mappe les lignes en objets. Pas de suivi d'entités, pas de chargement paresseux magique, pas de SQL généré : ce que vous écrivez est ce qui s'exécute, d'où sa popularité pour du **SQL complexe, hérité ou optimisé à la main** (banques, rapports). Avec `mybatis-spring-boot-starter`, on déclare une **interface mapper** ; chaque méthode est liée à un ordre SQL (annotations pour les requêtes courtes, XML pour les longues). Spring injecte le mapper comme n'importe quel bean et MyBatis rejoint la transaction Spring courante.

**Exemple :**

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

**Pourquoi c'est un piège :** `#{x}` est un **paramètre** lié (sûr) ; `${x}` est une **concaténation de texte** (injection SQL), acceptable seulement pour un nom de colonne ou de table en liste blanche. Mapper des colonnes `snake_case` sans le réglage camel-case donne des champs `null` sans erreur.

#### Q51. 🟡 Comment fonctionnent le SQL dynamique, les result maps et les transactions de MyBatis ? {#mybatis-dynamic-sql-result-mapping}
Pour du SQL long, utilisez un **mapper XML** à côté de l'interface. Le **SQL dynamique** (`<if>`, `<where>`, `<foreach>`, `<set>`) construit l'ordre à partir des paramètres : filtres optionnels sans concaténation de chaînes. **`<resultMap>`** mappe des jointures en objets imbriqués (`<association>` = un, `<collection>` = plusieurs). Les **transactions** sont celles de Spring : `@Transactional` sur le service suffit, tous les appels de mapper de la méthode partagent une connexion. Les écritures en lot utilisent `SqlSessionTemplate`/`ExecutorType.BATCH` ou un insert multi-lignes avec `<foreach>`.

**Exemple :**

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

**Pourquoi c'est un piège :** MyBatis ne met pas les entités en cache par défaut, donc des lectures répétées frappent la base ; un `<foreach>` de 50 000 ids dépasse la limite de paramètres du driver (Oracle : 1 000 dans un `IN`), découpez la liste. Le N+1 existe aussi ici si on utilise des mappings imbriqués `select=` au lieu d'une jointure.

#### Q52. 🟢 JDBC, JPA ou MyBatis : comment choisir ? {#jdbc-vs-jpa-vs-mybatis-choose}
Cela dépend du contrôle SQL voulu et de la forme « objet » des données. Souvent **un mélange** : JPA pour écrire des agrégats, SQL (JdbcClient/MyBatis) pour les rapports, dans le même gestionnaire de transactions.

| | Spring `JdbcTemplate`/`JdbcClient` | Spring Data JPA (Hibernate) | MyBatis |
|---|---|---|---|
| Vous écrivez | SQL + mapping des lignes | entités, parfois JPQL | SQL (XML/annotations), config de mapping |
| Point fort | requêtes simples, batch, rapports | CRUD sur graphes d'objets, développement rapide | SQL complexe/hérité, requêtes tenues par les DBA |
| Magie | aucune | dirty checking, lazy loading, cache | peu |
| Risque principal | mapping répétitif | N+1, exceptions lazy, SQL surprenant | verbeux, relations manuelles |
| Couplage au schéma | explicite | annotations de mapping | explicite |

**Exemple :** une application de gestion de commandes : `OrderRepository extends JpaRepository` pour créer/modifier, une requête `JdbcClient` pour le rapport mensuel qui joint six tables, et `@Transactional` sur le service couvrant les deux car ils partagent la même `DataSource`.

**Pourquoi c'est un piège :** répondre « JPA est toujours mieux » ou « les ORM sont mauvais ». Dites ce que vous optimisez (vitesse de développement vs contrôle du SQL), les compétences SQL de l'équipe et le schéma existant.

### AOP, proxies et transactions

#### Q53. 🟡 Qu'est-ce que l'AOP, à quoi sert-elle concrètement, et pourquoi Spring utilise-t-il des proxies ? {#aop-what-is-it-around-proxies}
**Réponse :** La **programmation orientée aspect** sépare les préoccupations transverses (logs, transactions, sécurité, cache, métriques, retries) du code métier. Vocabulaire : **aspect** (le module), **advice** (le code : `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, **`@Around`**), **pointcut** (quelles méthodes), **join point** (une exécution de méthode dans Spring). `@Around` est le plus puissant : il enveloppe l'appel, reçoit un `ProceedingJoinPoint` et décide si/quand appeler `proceed()`, peut modifier arguments et résultat, mesurer le temps ou attraper les exceptions. Spring implémente l'AOP à l'exécution avec des **proxies** (proxy d'interface JDK ou sous-classe CGLIB) autour du bean : les appelants passent par le proxy ; c'est simple et sans tissage de bytecode à la compilation, mais seuls les appels venant de **l'extérieur** du bean sont interceptés (auto-invocation et méthodes `private`/`final` ne sont pas conseillées).

#### Q54. 🟡 Quelle est la différence pratique entre les proxies dynamiques JDK et les proxies CGLIB dans Spring AOP, et pourquoi est-ce important ? {#practical-jdk-dynamic-proxies-cglib}
**Réponse :** Spring utilise des proxies dynamiques JDK (basés sur les interfaces) quand le bean cible implémente au
moins une interface, et CGLIB (génération de bytecode par sous-classe) quand ce n'est pas le cas, ou quand
il est explicitement configuré pour toujours utiliser CGLIB. Le piège pratique : un proxy dynamique JDK ne peut
intercepter que les appels faits *via le type interface* — si vous injectez la classe concrète et appelez une
méthode qui n'est pas dans l'interface, ou faites de l'auto-invocation (Q56), il est contourné. CGLIB sous-classe la classe
cible, donc les classes `final` ou les méthodes `final` ne peuvent pas du tout être proxifiées par CGLIB — l'advice AOP
prévu (transactions, sécurité, cache) est alors silencieusement ignoré au lieu de lever une erreur, ce
qui explique pourquoi `final` sur une classe gérée par Spring ou ses méthodes est un vrai piège, pas seulement une
préférence de style.

**Exemple :**

```java
@Service
public final class PricingService { // classe final — CGLIB ne peut pas la sous-classer
    @Transactional
    public void applyDiscount(Order order) {
        order.applyDiscount();
        repository.save(order);
    }
}
// PricingService n'implémente aucune interface, donc Spring a besoin de CGLIB — mais CGLIB ne peut pas
// sous-classer une classe final, donc le proxy n'est jamais créé et @Transactional ne
// s'exécute jamais, silencieusement. Aucune erreur au démarrage ; l'annotation est simplement inerte.
```

**Pourquoi c'est un piège :** le mode de défaillance est identique à Q56/Q55 (no-op silencieux, aucune erreur nulle part),
mais la cause racine ici est un modificateur de classe qui n'a rien à voir avec le code transactionnel
lui-même — un `final` ajouté pour des raisons de « bonnes pratiques » sans rapport désactive silencieusement l'AOP.

#### Q55. 🟡 Puisque `@Transactional` repose sur le pattern Proxy, que cela vous dit-il sur son utilisation sur une méthode private ? {#since-transactional-relies-proxy-pattern}
**Réponse :** Une méthode private ne peut pas être proxifiée comme une méthode public — le proxy dynamique
surcharge/enveloppe la méthode depuis l'*extérieur* de la classe, et une méthode private n'est pas visible en dehors de
la classe pour être surchargée. Donc `@Transactional` sur une méthode private a le même mode de défaillance
pratique que l'auto-invocation (Q56) : elle est silencieusement ignorée, aucune transaction ne démarre jamais,
et rien ne vous le dit ni à la compilation ni même au démarrage.

**Exemple :**

```java
@Service
public class OrderService {
    @Transactional
    private void archive(Order order) { // un proxy ne peut jamais surcharger une méthode private
        repository.markArchived(order); // cette annotation n'a aucun effet
    }

    public void run(Order order) {
        archive(order); // même no-op silencieux que l'auto-invocation — aucune erreur nulle part
    }
}
```

**Pourquoi c'est un piège :** il est facile de supposer que « l'annotation est sur la méthode, donc elle s'applique » —
Spring ne valide jamais cela au démarrage, donc une méthode `@Transactional private` est une mine qui
paraît parfaitement correcte en code review.

#### Q56. 🟡 Peut-on appeler une méthode `@Transactional` depuis une autre méthode de la même classe ? {#call-transactional-method-another-method}
**Réponse :** Non — ou plutôt, cela ne fonctionne silencieusement pas comme attendu. Spring implémente
`@Transactional` via un proxy enveloppant le bean ; un appel depuis l'*extérieur* de la classe passe
par ce proxy et la logique transactionnelle s'exécute, mais un appel depuis l'*intérieur* de la même classe
(auto-invocation) contourne totalement le proxy, en appelant directement la vraie méthode, donc aucune
transaction ne démarre réellement — sans aucune erreur pour vous le dire. Corrections : déplacer la méthode dans un autre
bean, injecter dans lui-même le proxy géré par l'`ApplicationContext` du même bean
(self-injection), ou se rabattre sur le weaving AspectJ à la compilation/au chargement, qui ne s'appuie pas sur le
proxying à l'exécution et n'est donc pas soumis à cette limitation.

**Exemple :**

```java
@Service
public class OrderService {
    public void placeOrder(Order order) {
        save(order); // auto-invocation — c'est un simple appel `this.save(...)`,
                      // il ne passe jamais par le proxy transactionnel
    }

    @Transactional
    public void save(Order order) {
        repository.save(order); // aucune transaction n'est réellement démarrée ici
    }
}
```

**Pourquoi c'est un piège :** le code compile, s'exécute et « a l'air » transactionnel — rien ne lève d'exception. Le
bug n'apparaît que le jour où quelque chose échoue en cours de route dans `save` et où une écriture partielle
n'est pas annulée, en production, dans des conditions qu'un test manuel du cas nominal n'a jamais exercées.

#### Q57. 🟡 Comment la propagation de `@Transactional` et les règles de rollback interagissent-elles, et que fait réellement `readOnly = true` ? {#transactional-propagation-rollback-rules-interact}
**Réponse :** La propagation par défaut, `REQUIRED`, signifie « rejoindre la transaction de l'appelant s'il y en a une,
sinon en démarrer une » — donc les méthodes externe et interne partagent **une** transaction physique
et une seule décision de commit/rollback. Cela a une conséquence brutale : quand la méthode `@Transactional`
interne (appelée via un proxy, donc pas une auto-invocation, Q56) lève une exception runtime, le
proxy marque la transaction partagée **rollback-only** *avant même* que l'exception n'atteigne
l'appelant. Si la méthode externe intercepte cette exception et continue, rien n'est annulé
immédiatement — mais au moment du commit le transaction manager voit le flag rollback-only et lève
`UnexpectedRollbackException: Transaction silently rolled back because it has been marked as
rollback-only`, et *tout* le travail de la méthode externe est perdu. `REQUIRES_NEW` suspend la transaction externe
et en démarre une indépendante (une seconde connexion du pool), de sorte que le travail interne est commité ou
annulé indépendamment — le bon outil pour les enregistrements de type audit/outbox qui doivent survivre à un échec
externe, au prix de deux connexions tenues simultanément (risque d'épuisement du pool, voir S7).
`NESTED` utilise des savepoints et ne fonctionne qu'avec les transaction managers JDBC, pas avec JPA en
général. Les règles de rollback forment un axe distinct : seules les exceptions unchecked et `Error` déclenchent
un rollback par défaut (voir la cheat-sheet), donc ajoutez `rollbackFor` pour les checked. Enfin,
`readOnly = true` est un **indice**, pas un garde-fou : Spring/Hibernate l'utilisent pour sauter le dirty checking
(flush mode `MANUAL`), certains drivers passent la connexion en lecture seule, et les data sources de routage peuvent
l'envoyer vers un replica — mais savoir si un `UPDATE` égaré est réellement rejeté dépend du driver
et de la base de données, donc ne vous y fiez jamais comme frontière de sécurité.

**Exemple :**

```java
@Service
class OrderService {
    private final OrderRepository orders;
    private final AuditService audit;              // un autre bean -> passe par le proxy

    @Transactional
    public void place(Order o) {
        orders.save(o);
        try {
            audit.record(o);                        // lève une exception -> la tx est marquée rollback-only MAINTENANT
        } catch (RuntimeException e) {
            log.warn("audit failed, continuing", e); // avalée...
        }
    }                                                // ...commit -> UnexpectedRollbackException,
}                                                    // la commande est annulée aussi

@Service
class AuditService {
    @Transactional                                   // REQUIRED : rejoint la transaction de l'appelant
    public void record(Order o) { /* lève IllegalStateException */ }

    // Correction si l'audit doit être indépendant du résultat de l'appelant :
    // @Transactional(propagation = Propagation.REQUIRES_NEW)
}
```

**Pourquoi c'est un piège :** « j'ai intercepté l'exception, donc la transaction est saine » est la croyance intuitive —
et fausse. L'échec apparaît aussi *loin* de la cause (à l'accolade fermante de la méthode externe),
et `REQUIRES_NEW` ressemble à un correctif gratuit alors qu'il double discrètement l'usage des connexions.

#### Q58. 🟡 « Mon `@Transactional` ne fonctionne pas » — quelles sont les causes habituelles, dans l'ordre où vous les vérifiez ? {#transactional-doesn-usual-causes-order}
**Réponse :** Spring implémente `@Transactional` avec un proxy autour du bean, donc presque toute panne est « l'appel n'est
jamais passé par le proxy » ou « le proxy n'a pas fait ce que vous supposiez ». Liste de contrôle : (1)
**Auto-invocation** : `this.save()` depuis une autre méthode de la même classe contourne le proxy, donc aucune transaction
ne démarre (voir [Spring Q56](spring-architecture.md#call-transactional-method-another-method)) ; déplacez la méthode dans un autre bean, ou utilisez
`TransactionTemplate`. (2) **Visibilité et `final`** : avec CGLIB la méthode doit être `public` (une méthode `private` est
ignorée silencieusement, voir [Spring Q55](spring-architecture.md#since-transactional-relies-proxy-pattern)) et non `final`/`static`. (3) **Pas un bean Spring** :
`new OrderService()` n'a pas de proxy ; la classe doit être scannée et injectée. (4) **Règles de rollback** : par défaut
seules les exceptions non vérifiées (`RuntimeException`, `Error`) annulent ; une exception vérifiée valide la transaction,
d'où `rollbackFor = Exception.class` ; et si vous interceptez l'exception dans la méthode, le proxy ne la voit jamais et
valide (voir [Spring Q57](spring-architecture.md#transactional-propagation-rollback-rules-interact)). (5) **Propagation** : `REQUIRED` rejoint la transaction de l'appelant,
donc un échec interne marque *toute* la transaction rollback-only (`UnexpectedRollbackException` au commit), alors que
`REQUIRES_NEW` la suspend et valide indépendamment, avec sa propre connexion. (6) **Mauvaise annotation** : celle de
`jakarta.transaction` a d'autres valeurs par défaut, et l'annotation doit se trouver sur l'*implémentation* ou une classe
proxifiée par CGLIB, pas seulement sur une méthode d'interface avec un proxy JDK. (7) **Threads et asynchrone** : la
transaction est liée au thread courant (`ThreadLocal`), donc le travail en `@Async`, dans un `CompletableFuture` ou un
stream parallèle s'exécute hors de celle-ci. (8) **Plusieurs gestionnaires de transactions / aucun** pour la datasource
utilisée. Déboguez vite avec `logging.level.org.springframework.transaction.interceptor=TRACE` ou
`TransactionSynchronizationManager.isActualTransactionActive()`.

**Exemple :**

```java
@Service
class BookingService {
    @Transactional
    public void bookAndNotify(Booking b) {
        save(b);              // auto-invocation : le @Transactional propre à save() est ignoré, mais on est déjà dans une transaction
        notify(b);            // si notify() lève une IOException vérifiée -> VALIDE (règle par défaut)
    }
    @Transactional(rollbackFor = Exception.class)   // correctif : les exceptions vérifiées annulent aussi
    public void bookSafely(Booking b) throws IOException { save(b); notify(b); }
}
// Correctif simple de l'auto-invocation :
@Service class Audit { @Transactional(propagation = REQUIRES_NEW) public void log(Event e) { ... } }
// BookingService injecte Audit et appelle audit.log(e) : passe par le proxy, nouvelle transaction.
```

**Pourquoi c'est un piège :** le code compile, les tests sur chemin nominal avec base en mémoire passent, et la panne
(données à moitié enregistrées, pas de rollback) n'apparaît que sur un chemin d'erreur en production. Écrivez un test qui
force une exception et vérifie que rien n'a été persisté (voir [Spring Q85](spring-architecture.md#test-transaction-rolls-back)).

### Cache

#### Q59. 🟢 Comment fonctionne l'abstraction de cache de Spring, et comment brancher Redis ? {#spring-cache-abstraction-redis}
Ajoutez `@EnableCaching`, puis annotez les méthodes : **`@Cacheable`** (renvoie la valeur en cache si présente, sinon exécute la méthode et stocke le résultat), **`@CachePut`** (exécute toujours et met à jour), **`@CacheEvict`** (supprime). La clé vient des arguments (ou d'une `key` SpEL). C'est un **proxy** (l'auto-invocation ne marche pas, comme `@Transactional`). Le stockage par défaut est une `ConcurrentHashMap` en mémoire (sans expiration !) ; pour plusieurs instances, utilisez **Redis** (`spring-boot-starter-data-redis` + `spring.cache.type=redis`) avec un **TTL**.

**Exemple :**

```java
@Service
class ProductService {
    @Cacheable(cacheNames = "products", key = "#sku", unless = "#result == null")
    Product find(String sku) { return repo.findBySku(sku).orElse(null); }   // exécutée seulement en cas de miss

    @CacheEvict(cacheNames = "products", key = "#p.sku")
    void update(Product p) { repo.save(p); }
}
```

```yaml
spring.cache.type: redis
spring.cache.redis.time-to-live: 10m
```

**Pourquoi c'est un piège :** pas de TTL = données périmées pour toujours ; cacher des données par utilisateur sous une clé partagée les fuite d'un utilisateur à l'autre ; et la ruée (cache stampede) quand une clé chaude expire. Voir [Q60](#trap-cacheable-returning-mutable-object) et [Cache & Redis](caching-redis.md).

#### Q60. 🟡 Quel est le piège de `@Cacheable` qui retourne un objet mutable ? {#trap-cacheable-returning-mutable-object}
**Réponse :** `@Cacheable` stocke la référence que la méthode retourne ; si c'est un objet
mutable (une `List`, une entité/DTO mutable) et qu'un appelant le modifie, chaque cache hit suivant
distribue ce même objet corrompu — le cache ne clone pas à la lecture, donc « lire depuis le
cache » et « obtenir sa propre copie privée » ne sont pas la même chose sauf si le type mis en cache est
immuable ou si le fournisseur de cache est configuré pour sérialiser/désérialiser à l'accès.

**Exemple :**

```java
@Cacheable("productLists")
public List<Product> findByCategory(String category) {
    return new ArrayList<>(repository.findByCategory(category));
}

List<Product> products = productService.findByCategory("books");
products.add(new Product("injected")); // modifie la liste en cache sur place !

// Tout appel ultérieur à findByCategory("books") retourne désormais la liste polluée —
// y compris le produit injecté — alors que rien n'a jamais été persisté.
```

**Pourquoi c'est un piège :** il n'échoue pas là où la mutation a lieu — il échoue complètement ailleurs,
sur un appel ultérieur sans rapport qui se trouve lire la même clé de cache, ce qui donne l'impression
d'un bug de corruption de données dans un chemin de code totalement différent plutôt que d'une violation du contrat de cache à la source.

## Partie 4. Sécurité

Spring Security pas à pas : chaîne de filtres, utilisateurs, JWT, sécurité de méthode, CSRF et CORS, tests.

### Spring Security pas à pas

#### Q61. 🟢 Comment mettre en place Spring Security pour la première fois : à quoi sert `SecurityFilterChain` ? {#security-filter-chain-basics}
Ajouter `spring-boot-starter-security` **verrouille tout** (HTTP Basic/formulaire, mot de passe aléatoire dans les logs). Spring Security est une **chaîne de filtres servlet** devant vos contrôleurs : chaque requête les traverse (CSRF, authentification, autorisation...) et est rejetée par `401` (qui êtes-vous ?) ou `403` (interdit) *avant* tout contrôleur. On la configure en déclarant un **bean `SecurityFilterChain`** : quelles URL sont publiques, lesquelles exigent un rôle, comment on s'authentifie (session, JWT), CSRF, CORS. Les règles sont évaluées **dans l'ordre, la première qui correspond gagne** ; terminez par `anyRequest().authenticated()` (refus par défaut).

**Exemple :**

```java
@Configuration
@EnableWebSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())                              // API stateless, pas de session par cookie (voir Q CSRF)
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

**Pourquoi c'est un piège :** `WebSecurityConfigurerAdapter` et `antMatchers` sont **supprimés** (Spring Security 6) : les vieux tutoriels ne compilent pas. Et un `permitAll()` large placé avant une règle précise la masque (la première gagne).

#### Q62. 🟢 Comment fonctionnent utilisateurs et mots de passe dans Spring Security (`UserDetailsService`, `PasswordEncoder`) ? {#user-details-password-encoder}
**Authentification** = prouver son identité. L'`AuthenticationManager` de Spring Security délègue à des providers ; le plus courant charge un utilisateur via un **`UserDetailsService`** (nom → `UserDetails` avec mot de passe haché et autorités) et vérifie le mot de passe soumis avec un **`PasswordEncoder`**. Ne stockez que des **hachages adaptatifs** (`BCryptPasswordEncoder`, ou `DelegatingPasswordEncoder` / Argon2 qui préfixent l'algorithme pour pouvoir migrer), jamais en clair, jamais du simple SHA. Autorités : le préfixe `ROLE_` est ajouté par `hasRole("ADMIN")`.

**Exemple :**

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
// inscription : user.setPasswordHash(passwordEncoder.encode(rawPassword));
```

**Pourquoi c'est un piège :** un message différent pour « utilisateur inconnu » et « mauvais mot de passe » permet d'énumérer les comptes ; et le hash doit être calculé à l'inscription avec le **même** bean encoder. Détails dans [Sécurité Q2](security.md#passwords-stored).

#### Q63. 🟡 Comment protéger une API avec JWT dans Spring Boot (resource server) et comment le token est-il émis ? {#jwt-resource-server-spring}
Un **JWT** est un token signé (`header.payload.signature`) qui porte l'id utilisateur et ses rôles ; l'API vérifie la **signature et les claims** à chaque requête et ne fait **aucune recherche de session**, ce qui convient aux services stateless. Avec `spring-boot-starter-oauth2-resource-server`, il suffit d'indiquer l'émetteur : Spring télécharge les clés publiques (JWKS) et valide signature, `exp`, `iss` pour vous. Le token est **émis par un serveur d'autorisation** (Keycloak, Auth0, Entra ID, ou Spring Authorization Server), pas par chaque API. Convertissez les claims du token en autorités Spring avec un converter.

**Exemple :**

```yaml
spring.security.oauth2.resourceserver.jwt.issuer-uri: https://sso.example.com/realms/shop   # les clés sont découvertes ici
```

```java
@Bean
JwtAuthenticationConverter jwtAuthConverter() {
    var gr = new JwtGrantedAuthoritiesConverter();
    gr.setAuthoritiesClaimName("roles");  gr.setAuthorityPrefix("ROLE_");
    var c = new JwtAuthenticationConverter(); c.setJwtGrantedAuthoritiesConverter(gr); return c;
}
// dans un contrôleur : @GetMapping("/me") String me(@AuthenticationPrincipal Jwt jwt) { return jwt.getSubject(); }
```

Le client envoie `Authorization: Bearer <token>`. Expiré/invalide → `401` ; valide mais rôle manquant → `403`.

**Pourquoi c'est un piège :** « décoder le token et faire confiance au payload » sans vérifier signature, `exp`, `iss` et `aud` ; mettre des secrets dans le payload (il n'est qu'en base64) ; et des tokens longue durée impossibles à révoquer. Voir [Sécurité Q10 et Q11](security.md#exactly-validate-jwt-before-trusting).

#### Q64. 🟡 Comment fonctionne la sécurité de méthode (`@PreAuthorize`), et en quoi diffère-t-elle des règles d'URL ? {#method-security-preauthorize}
Les règles d'URL protègent des **chemins** ; la sécurité de méthode protège des **opérations métier**, d'où qu'elles soient appelées (contrôleur, tâche planifiée, listener de messages). Activez avec `@EnableMethodSecurity`, puis annotez les méthodes de service : `@PreAuthorize("hasRole('ADMIN')")`, ou avec du **SpEL** sur les arguments et le principal pour imposer la **propriété** (un utilisateur ne lit que ses commandes). C'est de l'AOP, donc toutes les limites des proxies s'appliquent (auto-invocation, `private`, `final`). Choix URL ou méthode : [Q66](#authorization-live-url-rules-method).

**Exemple :**

```java
@Configuration @EnableMethodSecurity class MethodSecurityConfig {}

@Service
class OrderService {
    @PreAuthorize("hasRole('ADMIN') or #customerId == authentication.name")
    List<Order> ordersOf(String customerId) { ... }

    @PostAuthorize("returnObject.ownerId == authentication.name or hasRole('ADMIN')")   // contrôle après chargement
    Order find(long id) { ... }
}
```

**Pourquoi c'est un piège :** vérifier le rôle mais pas le **propriétaire** donne une IDOR : l'utilisateur A lit `/orders/42` de B en changeant l'id ([Sécurité Q12](security.md#idor-broken-object-level-authorization)).

#### Q65. 🟡 Comment CSRF et CORS fonctionnent avec Spring Security, et quand désactive-t-on CSRF ? {#csrf-cors-spring-security}
**CSRF** : un site malveillant fait envoyer par le navigateur de la victime une requête à votre site **avec les cookies du navigateur**. Cela ne compte que si l'authentification repose sur un **cookie/session**. Spring Security active la protection CSRF par défaut (un token à envoyer en en-tête/formulaire sur `POST/PUT/DELETE`). Pour une **API stateless avec en-tête `Authorization: Bearer`** (non envoyé automatiquement par les navigateurs) on peut la désactiver. **CORS** est une règle du navigateur sur *quelles origines peuvent lire vos réponses* ; avec Spring Security, la configuration CORS doit être appliquée **dans la chaîne de sécurité** (`http.cors(...)`), sinon le preflight `OPTIONS` est rejeté en 401 avant que MVC ne le voie.

**Exemple :**

```java
http.cors(c -> c.configurationSource(req -> {
        var cfg = new CorsConfiguration();
        cfg.setAllowedOrigins(List.of("https://app.shop.com"));     // liste explicite, pas de "*" avec credentials
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
        cfg.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        return cfg; }))
    .csrf(csrf -> csrf.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()));   // cas SPA + cookie de session
```

**Pourquoi c'est un piège :** désactiver CSRF sur une appli à **cookies de session** est une faille ; une « erreur CORS » n'est pas un plantage du serveur, c'est le navigateur qui masque une réponse. Voir [Q33](#configure-cors-correctly-trap-combining) et [Sécurité Q7](security.md#csrf-need-csrf-protection).

#### Q66. 🔴 L'autorisation doit-elle vivre dans des règles d'URL, dans la method security, ou les deux ? {#authorization-live-url-rules-method}
Les deux, car elles protègent contre des erreurs différentes. Les règles d'URL dans la
`SecurityFilterChain` (`authorizeHttpRequests`) sont grossières, centralisées et évaluées *avant*
l'exécution de tout contrôleur : « tout ce qui est sous `/admin/**` requiert `ROLE_ADMIN` », « `/actuator/**` est
interne uniquement ». Leur faiblesse est qu'elles sont indexées sur des chemins, donc un nouvel endpoint sous un chemin
inattendu, une particularité de normalisation de chemin (slash final, caractères encodés), ou le même
service atteint par un autre point d'entrée (un listener de messages, un job planifié, un autre
contrôleur) n'est pas protégé. Les règles sont évaluées **dans l'ordre, la première qui correspond gagne**, donc un
`permitAll()` large placé au-dessus d'une règle spécifique l'emporte silencieusement — et `anyRequest().authenticated()` (ou
`denyAll()`) doit venir en dernier, faisant du « deny by default » la base. La method security
(`@EnableMethodSecurity`, `@PreAuthorize`) place la règle à côté du code qu'elle protège et peut
exprimer des décisions **de niveau métier** que les URL ne peuvent pas : « seul le propriétaire de la commande, ou un
agent du support, peut la lire » (`@PreAuthorize("@orderAccess.canRead(#id, authentication)")`,
`@PostAuthorize` sur l'objet retourné). Cette dernière catégorie — **l'autorisation au niveau objet** —
est le problème n°1 de l'OWASP (broken access control / IDOR), et elle *ne peut pas* se faire avec des règles d'URL :
`GET /orders/123` et `GET /orders/124` ont le même chemin. La method security est implémentée avec
des proxies AOP, donc les limitations de Q56/Q55/Q54 s'appliquent : un `@PreAuthorize` sur une méthode appelée depuis
la même classe, ou sur une méthode `private`, n'est silencieusement pas appliqué — la raison classique pour laquelle un
test de sécurité passe en isolation alors que la faille existe en production. Mon défaut : des règles d'URL pour
les règles de périmètre grossières en deny-by-default ; `@PreAuthorize` sur la couche *service* (là où tous les
points d'entrée convergent) pour les contrôles de rôle et de propriété ; et un test par use case protégé qui
prouve le cas négatif (un mauvais utilisateur reçoit un 403/404).

**Exemple :**

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/**").denyAll()               // règles spécifiques d'abord
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())                           // refus par défaut EN DERNIER
        .build();
}

@Service
class OrderService {
    @PreAuthorize("hasRole('SUPPORT') or @orderAccess.isOwner(#id, authentication)")
    Order read(long id) { return orders.findById(id).orElseThrow(); }  // GET /orders/123 vs /124 : même URL
}
// @EnableMethodSecurity sur une classe @Configuration l'active.
```

#### Q67. 🟡 Comment teste-t-on des endpoints sécurisés (`@WithMockUser`, post-processor JWT) ? {#testing-spring-security}
Dans un `@WebMvcTest`, la chaîne de filtres de sécurité est active : une requête sans identifiants reçoit `401`. Utilisez **spring-security-test** : `@WithMockUser(roles = "ADMIN")` injecte un faux utilisateur authentifié ; le post-processor `jwt()` simule un principal de resource server JWT ; `csrf()` ajoute un token CSRF valide pour les applis formulaire/session. Testez trois cas par endpoint : **anonyme (401)**, **authentifié sans le bon rôle (403)**, **autorisé (200)**, plus le cas de **propriété**.

**Exemple :**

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

**Pourquoi c'est un piège :** importer votre vrai `SecurityConfig` est essentiel : sans lui, le test de slice utilise la config par défaut et passe pour la mauvaise raison ; et une suite avec uniquement des cas nominaux ne remarque jamais une règle devenue `permitAll`.

## Partie 5. Tester une application Spring

Quelle annotation de test choisir pour des tests rapides et utiles.

### Stratégie et tests unitaires

#### Q68. 🟢 Qu'est-ce que la pyramide des tests, et est-ce toujours la bonne forme ? {#test-pyramid-right-shape}
**Réponse :** La pyramide dit : beaucoup de tests unitaires rapides et isolés à la base, moins de tests d'intégration
au milieu, et une poignée de tests end-to-end lents au sommet. La raison est le coût et la vitesse du feedback : un
test unitaire s'exécute en millisecondes et pointe une classe, alors qu'un test end-to-end prend des secondes ou des
minutes, exige un environnement complet, et quand il échoue il dit « quelque chose est cassé quelque part ». La forme
est un repère, pas une loi. Pour un service Spring typique très orienté CRUD, la plupart des bugs se trouvent dans le
SQL, le mapping et le câblage, pas dans la logique métier : un « trophée de tests » avec une couche d'intégration plus
épaisse (vraie base via Testcontainers, vrai HTTP via MockMvc) attrape souvent davantage pour le même effort. La
constante des deux formes : garder peu de tests end-to-end, centrés sur les parcours utilisateur critiques.

**Exemple :**

```text
            /\        E2E : login → checkout → paiement (5–20 tests, minutes)
           /  \
          /----\      Intégration : repository + vrai Postgres, controller + MockMvc (centaines, secondes)
         /      \
        /--------\    Unitaires : règles de prix, validateurs, mappers (milliers, millisecondes)
```

#### Q69. 🟢 Unitaire, intégration, end-to-end — où placer les frontières ? {#unit-integration-end-end-draw}
**Réponse :** Placez-les selon ce qui est réel et ce qui est remplacé, pas selon l'outil. Un **test unitaire** exerce
une unité de comportement (souvent une classe, parfois un petit groupe) avec toutes les dépendances d'I/O remplacées :
pas de réseau, pas de base, pas de système de fichiers, pas d'horloge. Un **test d'intégration** met au moins une vraie
pièce externe dans la boucle : une vraie base, un vrai broker, le vrai contexte Spring, ou la vraie sérialisation HTTP.
Un **test end-to-end** pilote le système déployé comme le ferait un utilisateur ou un client, via son interface
publique, avec tout de réel. La question utile pour chaque test : « s'il échoue, à combien d'endroits le bug peut-il
se trouver ? » La réponse doit grandir à mesure qu'on monte.

#### Q70. 🟢 Mock, stub, fake, spy — quelle différence, et quand utiliser chacun ? {#mock-stub-fake-spy-each}
**Réponse :** Un **stub** renvoie des réponses préparées pour que le code testé puisse s'exécuter
(`when(repo.findById(1)).thenReturn(...)`) ; on n'assert pas dessus. Un **mock** est configuré avec des attentes et on
**vérifie les interactions** (`verify(mailer).send(...)`) ; à utiliser quand l'interaction *est* le comportement, par
exemple « un email est envoyé ». Un **fake** est une implémentation légère qui fonctionne (repository en mémoire,
horloge factice) ; il donne un comportement réaliste sans infrastructure. Un **spy** enveloppe un vrai objet et
enregistre les appels, en permettant de surcharger certaines méthodes. Règle pratique : préférer les vrais objets,
puis les fakes, puis les stubs ; n'utiliser des mocks que pour les commandes sortantes dont il faut vérifier l'effet.

**Exemple :**

```java
// Stub : fournit des données
when(rates.rateFor("EUR")).thenReturn(new BigDecimal("1.08"));
// Mock : vérifie une commande sortante
verify(notifier).orderConfirmed(orderId);
// Fake : une implémentation en mémoire qui fonctionne
class InMemoryOrderRepository implements OrderRepository {
    private final Map<OrderId, Order> store = new HashMap<>();
    public void save(Order o) { store.put(o.id(), o); }
    public Optional<Order> findById(OrderId id) { return Optional.ofNullable(store.get(id)); }
}
```

#### Q71. 🟢 Qu'est-ce qui fait un bon test unitaire ? {#unit-test-good}
**Réponse :** Il teste **un comportement**, via l'API publique, et son nom dit lequel (`rejectsOrderWhenStockIsEmpty`,
pas `testProcess2`). Il suit **Arrange–Act–Assert** avec une séparation visible. Il est **F.I.R.S.T.** : rapide,
indépendant (pas de dépendance d'ordre, pas d'état mutable partagé), répétable (pas d'horloge, d'aléatoire ni de
réseau), auto-validant (des assertions, pas de lecture de logs) et écrit au bon moment (avec le code). Et il échoue
pour une seule raison : quand il passe au rouge, le nom et le message d'assertion disent ce qui a cassé sans ouvrir
de debugger.

**Exemple :**

```java
@Test
void appliesTenPercentDiscountAboveThreshold() {
    var order = anOrder().withTotal("120.00").build();      // Arrange

    var price = pricing.finalPrice(order);                   // Act

    assertThat(price).isEqualByComparingTo("108.00");        // Assert
}
```

#### Q72. 🟢 Sur quelles fonctionnalités de JUnit 5 vous appuyez-vous au-delà de `@Test` ? {#junit-5-features-rely-beyond}
**Réponse :** `@ParameterizedTest` avec `@CsvSource`/`@MethodSource` pour couvrir un tableau de cas sans tests
copiés-collés ; des classes `@Nested` pour regrouper les cas par contexte (« quand le panier est vide ») ;
`@DisplayName` pour des rapports lisibles ; `assertThrows`/`assertAll` pour les exceptions et les assertions groupées ;
les extensions (`@ExtendWith`) pour Mockito, Spring et Testcontainers ; et `@Tag` pour séparer suites rapides et
lentes dans le build. La plupart des équipes associent JUnit à **AssertJ** pour des assertions fluides et bien
rapportées (`assertThat(list).extracting(Order::status).containsOnly(PAID)`).

**Exemple :**

```java
@ParameterizedTest
@CsvSource({ "99.99, 0", "100.00, 10", "500.00, 50" })
void discountByTotal(BigDecimal total, BigDecimal expectedDiscount) {
    assertThat(pricing.discount(total)).isEqualByComparingTo(expectedDiscount);
}
```

#### Q73. 🟢 Comment bien utiliser Mockito, et que ne faut-il jamais mocker ? {#mockito-well-never-mock}
**Réponse :** Utilisez `@ExtendWith(MockitoExtension.class)` avec `@Mock`/`@InjectMocks`, ne stubbez que ce dont le
test a besoin (les strict stubs signalent les stubs inutilisés), et utilisez `ArgumentCaptor` quand il faut inspecter
ce qui a été passé. Ne mockez pas : **les value objects et DTO** (construisez-les), **la classe testée**, **les types
qui ne vous appartiennent pas** (mocker `RestTemplate` ou `JdbcTemplate` encode vos suppositions sur une bibliothèque ;
enveloppez-la derrière votre propre port et mockez celui-ci, ou testez l'adaptateur contre la vraie chose), et **tout
par défaut**. Un test dont la préparation fait vingt lignes de `when(...)` et dont l'assertion est un `verify(...)`
teste généralement l'implémentation, pas le comportement.

**Exemple :**

```java
@Test
void publishesEventWithOrderTotal() {
    service.confirm(orderId);

    var captor = ArgumentCaptor.forClass(OrderConfirmed.class);
    verify(events).publish(captor.capture());
    assertThat(captor.getValue().total()).isEqualByComparingTo("108.00");
}
```

### Slices de test et tests d'intégration

#### Q74. 🟢 `@SpringBootTest` ou un slice de test : lequel choisir ? {#springboottest-vs-test-slices}
**`@SpringBootTest`** démarre **tout** le contexte applicatif (lent : des secondes), l'outil pour un test de bout en bout avec le vrai câblage. Les **slices** ne démarrent qu'une couche avec une config minimale : **`@WebMvcTest`** (contrôleurs, JSON, validation, sécurité), **`@DataJpaTest`** (entités et repositories sur une base réelle/embarquée, annulée après chaque test), **`@JsonTest`**, **`@RestClientTest`**. Pyramide : surtout des **tests unitaires purs** (sans Spring, l'injection par constructeur le rend trivial), quelques **slices**, une poignée de **`@SpringBootTest`** par parcours critique. Spring met les contextes en cache entre tests de même configuration ; évitez donc les variantes de `@MockitoBean`/`@DirtiesContext` qui forcent un nouveau contexte à chaque fois.

**Exemple :**

```java
class PriceCalculatorTest {                                   // sans Spring : millisecondes
    @Test void applies_vat() { assertEquals(new BigDecimal("120.00"), new PriceCalculator(new BigDecimal("0.20")).gross(new BigDecimal("100"))); }
}
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)  // appli complète, vrai HTTP
class CheckoutFlowIT { @Autowired TestRestTemplate rest; /* POST /orders -> GET /orders/{id} */ }
```

**Pourquoi c'est un piège :** annoter chaque test `@SpringBootTest` donne une suite de 25 minutes que personne ne lance (voir [Spring S23](spring-architecture.md#backend-test-suite-takes-25)).

#### Q75. 🟢 Comment teste-t-on un contrôleur avec `@WebMvcTest`, `MockMvc` et `@MockitoBean` ? {#webmvctest-mockmvc-mockitobean}
`@WebMvcTest(OrderController.class)` ne charge que les composants MVC (contrôleur, advice, filtres, Jackson), **pas** les services ni les repositories. Vous fournissez de faux collaborateurs avec **`@MockitoBean`** (Spring Framework 6.2 / Boot 3.4+ ; remplace `@MockBean`) et appelez l'endpoint avec **`MockMvc`** sans démarrer de serveur. Vous vérifiez statut, en-têtes, JSON (`jsonPath`), erreurs de validation et le mapping d'exceptions de votre `@ControllerAdvice`.

**Exemple :**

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

**Pourquoi c'est un piège :** un mock qui renvoie `null` par défaut cache un stub manquant (NullPointerException dans le contrôleur, pas dans le test) ; et `MockMvc` n'exécute pas le vrai conteneur servlet : le comportement propre à Tomcat (taille max d'upload, ordre réel des filtres) demande `@SpringBootTest(RANDOM_PORT)`.

#### Q76. 🟡 Comment teste-t-on des repositories avec `@DataJpaTest` et Testcontainers (`@ServiceConnection`) ? {#datajpatest-testcontainers-serviceconnection}
`@DataJpaTest` ne charge que JPA (entités, repositories, Flyway) et enveloppe chaque test dans une **transaction annulée** à la fin. Par défaut il remplace votre base par H2, ce qui est un piège : H2 n'est pas PostgreSQL (SQL, types, verrouillage différents), donc des tests « verts » peuvent cacher des échecs en production. Lancez plutôt la **vraie base dans Docker** avec **Testcontainers** et, depuis Boot 3.1, **`@ServiceConnection`** câble la datasource automatiquement (plus de `@DynamicPropertySource`). Dites au slice de ne pas remplacer la base : `@AutoConfigureTestDatabase(replace = NONE)`.

**Exemple :**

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

**Pourquoi c'est un piège :** H2 laisse passer des requêtes `LIMIT`/JSON/`ON CONFLICT` qui échouent sur PostgreSQL (voir [Spring S25](spring-architecture.md#all-tests-green-but-query)) ; et un test annulé n'exerce jamais le vrai **commit** (contraintes différées au commit, `@TransactionalEventListener`), donc ajoutez quelques tests sans transaction englobante.

### Pièges des tests

#### Q77. 🟡 Pourquoi ne pas utiliser H2 pour les tests de repository ? {#h2-repository-tests}
**Réponse :** Parce que H2 est une autre base de données. Son dialecte SQL, son système de types, son verrouillage et
le comportement de ses contraintes diffèrent de PostgreSQL, même en « mode PostgreSQL ». Les requêtes utilisant `jsonb`,
`ON CONFLICT`, les fonctions de fenêtrage, les index partiels, `citext` ou une arithmétique de dates spécifique échouent
sur H2 ou, pire, passent sur H2 et échouent en production. Les migrations Flyway écrites pour Postgres ne tournent
souvent pas du tout sur H2, et les équipes finissent par maintenir un second schéma. Utilisez **Testcontainers** pour
lancer le vrai moteur et la vraie version dans un conteneur ; avec un conteneur réutilisé et le cache de contexte de
Spring, le coût est de quelques secondes par suite.

**Exemple :**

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

**Pourquoi c'est un piège :** H2 rend la suite verte et rapide, ce qui ressemble à un succès. Les bugs qu'il cache sont
justement ceux spécifiques à la base, que les tests d'intégration existent pour attraper.

#### Q78. 🟡 Pourquoi une suite de tests Spring est-elle lente, et comment la rendre rapide ? {#spring-test-suite-slow-make}
**Réponse :** La cause habituelle est le **renouvellement des contextes**. Spring met en cache les contextes
d'application entre classes de test, avec leur configuration pour clé. Chaque combinaison distincte de `@MockitoBean`
(anciennement `@MockBean`), `@TestPropertySource`, profils actifs ou `@DirtiesContext` crée un nouveau contexte, et
chacun peut mettre plusieurs secondes à démarrer. Correctifs : utiliser des **slices** (`@WebMvcTest`, `@DataJpaTest`,
`@JsonTest`) au lieu de `@SpringBootTest` partout ; regrouper les beans mockés communs dans une classe de base ou une
configuration de test partagée pour que les classes partagent une même clé de cache ; supprimer `@DirtiesContext` sauf
si un test corrompt vraiment le contexte ; et exécuter les tests unitaires purs complètement hors de Spring.

**Exemple :**

```text
Log de test Spring :  "Storing ApplicationContext ... in cache"  x 37
37 contextes × ~6 s de démarrage ≈ 4 minutes passées à démarrer Spring
Après regroupement des mocks dans une classe de base : 4 contextes
```

**Pourquoi c'est un piège :** chaque `@MockitoBean` semble anodin localement. Le coût n'apparaît que lorsqu'on compte
les contextes distincts sur toute la suite.

#### Q79. 🟡 Comment testez-vous un service Spring qui appelle une API HTTP externe ? {#test-spring-service-calls-external}
**Réponse :** Testez à trois niveaux, et n'appelez jamais le vrai tiers depuis un test automatisé. (1) **Test unitaire avec un
mock de l'interface du client** : le service dépend d'un petit port (`PatientDirectory.find(id)`), donc Mockito renvoie des
résultats et des échecs prédéfinis ; cela couvre rapidement votre logique de branchement. (2) **Test de composant de
l'adaptateur HTTP** contre un faux serveur HTTP : **WireMock** (ou MockWebServer, ou `MockRestServiceServer` pour
`RestTemplate`/`RestClient`) permet de simuler de vraies réponses et de vérifier la *requête* envoyée (chemin, en-têtes,
authentification, corps) ainsi que le comportement sur 404, 500, réponses lentes, JSON mal formé et coupures de connexion, ce
qui est exactement là où timeouts, retries et circuit breaker sont réellement vérifiés. (3) **Test de contrat** (Spring Cloud
Contract / Pact) pour que le stub ne s'écarte pas silencieusement de l'API réelle du fournisseur (voir
[Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)) ; éventuellement quelques tests de fumée contre le bac à sable du fournisseur dans un pipeline
séparé non bloquant. Testez ce qui compte pour la résilience : le timeout se déclenche vraiment, un retry n'a lieu que pour
les appels idempotents et s'arrête après N tentatives, le fallback renvoie la réponse dégradée, et l'erreur est convertie en
votre propre exception plutôt que de laisser fuiter celle du fournisseur.

**Exemple :**

```java
@SpringBootTest
@WireMockTest(httpPort = 8089)                       // démarre WireMock pour le test
class PatientDirectoryClientTest {
    @Autowired PatientDirectoryClient client;

    @Test void returnsPatient() {
        stubFor(get("/patients/42").willReturn(okJson("{\"id\":42,\"name\":\"Ada\"}")));
        assertThat(client.find(42).name()).isEqualTo("Ada");
        verify(getRequestedFor(urlEqualTo("/patients/42")).withHeader("Authorization", matching("Bearer .+")));
    }

    @Test void timesOutInsteadOfHanging() {
        stubFor(get("/patients/42").willReturn(ok().withFixedDelay(5_000)));   // plus lent que notre timeout de 1 s
        assertThrows(DirectoryUnavailableException.class, () -> client.find(42));
    }

    @Test void retriesTwiceOn503ThenFails() {
        stubFor(get("/patients/42").willReturn(serviceUnavailable()));
        assertThrows(DirectoryUnavailableException.class, () -> client.find(42));
        verify(3, getRequestedFor(urlEqualTo("/patients/42")));               // 1 appel + 2 retries
    }
}
```

**Pourquoi c'est un piège :** un mock Mockito de `RestTemplate` ne prouve rien sur les URL, la sérialisation ou les timeouts :
il teste que vous avez appelé une méthode que vous avez vous-même configurée. Et des stubs qui ne renvoient que `200` laissent
tous les chemins d'échec non testés, alors que c'est précisément là que la dépendance externe vous fait mal (voir aussi
[Spring Q98](spring-architecture.md#circuit-breaker-pattern-service-need) sur les circuit breakers).

#### Q80. 🟡 Qu'est-ce que le sur-mocking, et comment le reconnaître ? {#mocking-recognise}
**Réponse :** Le sur-mocking consiste à remplacer tant de collaborateurs que le test ne vérifie plus que « la méthode A
appelle la méthode B avec ces arguments », ce qui reformule l'implémentation. Symptômes : un refactoring sans changement
de comportement casse beaucoup de tests ; les tests passent alors que la fonctionnalité est cassée parce que les mocks
renvoient ce que l'auteur supposait ; la préparation est plus longue que le test. Corrigez en testant une unité un peu
plus grande (un service avec ses vrais objets du domaine, seule l'I/O étant remplacée), en utilisant des fakes pour les
repositories, et en vérifiant des résultats (valeur renvoyée, état sauvegardé, événement publié) plutôt que des
séquences d'appels.

**Pourquoi c'est un piège :** une forte couverture et beaucoup de tests verts donnent une impression de sécurité, alors
que la suite ne peut pas attraper une erreur d'intégration et résiste activement au refactoring, l'inverse de ce à quoi
servent les tests.

#### Q81. 🟡 Comment tester du code qui dépend de l'heure courante ? {#test-code-depends-current-time}
**Réponse :** N'appelez jamais `LocalDateTime.now()` ou `Instant.now()` directement dans le code métier. Injectez une
`java.time.Clock` (un bean Spring en production, `Clock.fixed(...)` ou une horloge de test mutable en test) et appelez
`LocalDate.now(clock)`. Il en va de même pour l'aléatoire (injecter un `Supplier<UUID>` ou un `RandomGenerator`) et
les fuseaux horaires (passer un `ZoneId` explicitement). Pour les attentes asynchrones, utilisez Awaitility avec un
timeout plutôt que `Thread.sleep`.

**Exemple :**

```java
class SubscriptionService {
    private final Clock clock;
    boolean isExpired(Subscription s) { return s.endsAt().isBefore(Instant.now(clock)); }
}

var clock = Clock.fixed(Instant.parse("2026-01-31T23:59:59Z"), ZoneOffset.UTC);
assertThat(new SubscriptionService(clock).isExpired(sub)).isFalse();
```

**Pourquoi c'est un piège :** les tests qui utilisent la vraie horloge passent pendant des mois, puis échouent un
29 février, à minuit UTC, ou sur le runner de CI situé dans un autre fuseau.

#### Q82. 🟡 80 % de couverture de code, est-ce un bon objectif ? {#80-code-coverage-good-target}
**Réponse :** La couverture est un bon **signal plancher** et un mauvais **objectif**. La couverture de lignes prouve
seulement que le code a été exécuté, pas que son résultat a été vérifié : un test sans assertion couvre quand même
chaque ligne. Dès que la couverture devient un but, on écrit des tests qui exécutent du code sans le vérifier (loi de
Goodhart). Utilisez-la pour trouver les zones non testées, surtout dans les modules critiques. Pour mesurer la
*qualité* des tests, utilisez le **mutation testing** (PIT pour Java, Stryker pour JS/TS) : il modifie le code
(transforme un `>` en `>=`, supprime un appel) et vérifie qu'un test échoue. Un mutant survivant est un comportement
qu'aucun test ne vérifie.

**Exemple :**

```text
Rapport PIT, PricingService :
  couverture de lignes 96 %   score de mutation 61 %
  SURVIVED: changed conditional boundary  total > 100  →  total >= 100
  => aucun test ne vérifie une commande d'exactement 100.00
```

**Pourquoi c'est un piège :** une équipe fière de ses 90 % peut quand même livrer une erreur de borne sur un seuil de
prix, parce que rien ne vérifiait la valeur limite.

#### Q83. 🟡 Qu'est-ce qui rend les tests instables (flaky), et comment les gérer en équipe ? {#tests-flaky-deal-flaky-tests}
**Réponse :** Causes courantes : **le temps** (vraie horloge, fuseaux, `Thread.sleep` pour de l'asynchrone) ; **la
dépendance à l'ordre** (état statique partagé, base non nettoyée entre les tests, test A créant des données dont
dépend le test B) ; **la concurrence** (assertion avant qu'un consommateur asynchrone ait tourné) ; **les dépendances
externes** (vrai réseau, sandbox tierces) ; et **les limites de ressources** en CI (ports, conteneurs lents, timeouts
réglés sur un portable rapide). Le processus d'équipe compte autant que les correctifs : détecter l'instabilité
(relancer les échecs et suivre les tests qui passent au retry), **mettre en quarantaine** un test instable dans un job
non bloquant avec un responsable et une échéance, corriger la cause racine, et ne jamais laisser « relance juste le
build » devenir la norme.

**Exemple :**

```java
// ⛔ attend et espère
Thread.sleep(2000);
assertThat(repo.findById(id)).isPresent();

// ✅ attend la condition, échoue avec un timeout clair
await().atMost(Duration.ofSeconds(10))
       .untilAsserted(() -> assertThat(repo.findById(id)).isPresent());
```

**Pourquoi c'est un piège :** les retries automatiques rendent le pipeline vert mais apprennent à l'équipe à ignorer le
rouge, et de vrais bugs intermittents de production (races) se cachent parmi les tests « connus pour être instables ».

#### Q84. 🟡 Quel est le risque de mettre `@Transactional` sur les tests d'intégration ? {#risk-putting-transactional-integration-tests}
**Réponse :** Spring annule (rollback) un test `@Transactional` à la fin, ce qui est pratique pour le nettoyage mais
change le comportement. Le test, le service et le repository partagent **une seule transaction**, donc : le lazy
loading fonctionne dans le test alors qu'il lève `LazyInitializationException` en production ; les contraintes et
triggers vérifiés au commit (contraintes différées) ne se déclenchent jamais ; les handlers
`@TransactionalEventListener(AFTER_COMMIT)` ne s'exécutent jamais ; et un bug où le service a oublié `@Transactional`
est masqué parce que le test en fournissait une. Pour les tests qui exercent les frontières de transaction, n'annotez
pas le test ; nettoyez explicitement (truncate des tables, ou un schéma de conteneur neuf par classe).

**Pourquoi c'est un piège :** le test passe précisément parce qu'il enveloppe le code dans une transaction que la
production n'a pas.

#### Q85. 🟡 Comment testez-vous qu'une transaction est réellement annulée ? {#test-transaction-rolls-back}
**Réponse :** Il faut vérifier l'état *validé* de la base après un échec ; le test ne doit donc **pas** s'exécuter dans la
transaction habituelle annulée à la fin du test (voir [Spring Q84](spring-architecture.md#risk-putting-transactional-integration-tests)) : cette enveloppe donne l'impression que tout
est annulé et masque aussi le bug où rien n'était transactionnel. Recette : (1) appelez la méthode du service avec une entrée
qui force un échec *après* une première écriture (un collaborateur simulé lève une exception, ou une contrainte est violée) ;
(2) vérifiez l'exception attendue ; (3) interrogez ensuite via une **nouvelle transaction/connexion** (appel de dépôt hors
du service, ou `JdbcTemplate`) et vérifiez que la première écriture est **absente**. Exécutez-le contre un vrai PostgreSQL via
Testcontainers, car H2 diffère sur le verrouillage et le DDL (voir [Spring Q77](spring-architecture.md#h2-repository-tests)). Utilisez
`@Transactional(propagation = NOT_SUPPORTED)` ou aucun `@Transactional` sur le test, et nettoyez les données dans
`@AfterEach`. Couvrez les règles de [Spring Q57](spring-architecture.md#transactional-propagation-rollback-rules-interact) : une exception vérifiée n'annule pas sans
`rollbackFor`, le travail en `REQUIRES_NEW` est validé même si la transaction externe est annulée, et une exception avalée
valide. Pour les effets de bord d'un `@TransactionalEventListener(AFTER_COMMIT)`, vérifiez qu'ils ne sont *pas* déclenchés
après un rollback.

**Exemple :**

```java
@SpringBootTest
@Testcontainers
class BookingRollbackTest {
    @Autowired BookingService service;
    @Autowired AppointmentRepository appointments;
    @Autowired AuditRepository audits;
    @MockitoBean NotificationClient notifications;          // MockBean avant Spring Boot 3.4

    @Test
    void bookingIsRolledBackWhenNotificationFails() {       // pas de @Transactional sur le test
        doThrow(new IllegalStateException("smtp down")).when(notifications).confirm(any());

        assertThrows(IllegalStateException.class, () -> service.bookAndNotify(command()));

        assertThat(appointments.count()).isZero();           // la première écriture est annulée
        assertThat(audits.count()).isEqualTo(1);             // la ligne d'audit REQUIRES_NEW survit, voulu
    }
}
```

**Pourquoi c'est un piège :** avec `@Transactional` sur le test, l'assertion passe même si le service n'a aucune transaction
(la transaction du test annule tout et le contexte de persistance renvoie des entités non flushées). Un test de rollback qui
ne peut pas échouer ne vaut rien : retirez temporairement `@Transactional` du service et vérifiez que le test passe au rouge.

#### Q86. 🟡 Comment faites-vous un test de charge d'une API REST avec Gatling, et comment lisez-vous les résultats ? {#load-test-rest-api-gatling}
**Réponse :** Un test de charge répond à « comment la latence et le taux d'erreur évoluent-ils quand la charge concurrente
monte, et où cela casse-t-il ? » ; il lui faut donc un **scénario réaliste, des données réalistes et un objectif explicite**.
Gatling (outil « code d'abord » : DSL Scala/Java/Kotlin, rapports HTML) modélise un parcours utilisateur (connexion,
recherche de créneaux, réservation, annulation) avec des feeders pour les données de test (patients uniques, jetons), des
vérifications sur chaque réponse (statut, champ JSON, temps de réponse) et un **profil d'injection** qui définit la forme de
la charge. Préférez un **modèle ouvert** (`constantUsersPerSec`, `rampUsersPerSec` : de nouveaux utilisateurs arrivent à
cadence fixe quelle que soit la lenteur du système, comme dans la vraie vie) à un **modèle fermé** (`atOnceUsers`,
`constantConcurrentUsers` : un nombre fixe d'utilisateurs attend chaque réponse), car le modèle fermé ralentit ses propres
arrivées quand le serveur ralentit et masque la queue (*omission coordonnée*, voir
[Observabilité Q4](observability.md#p50-p95-p99-latency-average)). Types de tests courants : **smoke** (1 utilisateur, valider le script),
**charge** (pic attendu, stable), **stress** (monter au-delà de la limite pour trouver le point de rupture et la façon
d'échouer), **endurance/soak** (des heures à charge modérée pour révéler fuites et épuisement de pools), **pic/spike**
(brusque x10). Définissez des **assertions** comme critères de réussite (`p95 < 300 ms`, `échecs < 1 %`) pour que le build
puisse échouer automatiquement. Lisez le rapport en regardant les percentiles de temps de réponse dans le temps (pas la
moyenne), les requêtes/s vs utilisateurs actifs, la répartition des erreurs, puis **corrélez avec les métriques côté serveur**
(CPU, GC, pool de connexions, BD) pour trouver la ressource saturée. Exécutez-le sur un environnement proche de la
production, jamais sur le portable qui héberge aussi l'application, et échauffez la JVM d'abord.

**Exemple :**

```java
public class BookingSimulation extends Simulation {
    HttpProtocolBuilder http = http.baseUrl("https://staging.api.example.com").acceptHeader("application/json");
    FeederBuilder<String> patients = csv("patients.csv").circular();

    ScenarioBuilder book = scenario("search and book")
        .feed(patients)
        .exec(http("search slots").get("/slots?doctor=#{doctorId}&day=2026-11-02")
            .check(status().is(200), jsonPath("$[0].id").saveAs("slotId")))
        .pause(1, 3)                                          // temps de réflexion
        .exec(http("book").post("/appointments")
            .header("Idempotency-Key", "#{randomUuid()}")
            .body(StringBody("{\"slotId\":\"#{slotId}\",\"patientId\":\"#{patientId}\"}")).asJson()
            .check(status().in(201, 409)));                   // 409 = course perdue, issue attendue

    { setUp(book.injectOpen(
            rampUsersPerSec(5).to(50).during(120),            // montée en charge
            constantUsersPerSec(50).during(600)))             // pic stable
        .protocols(http)
        .assertions(global().responseTime().percentile(95).lt(300),
                    global().failedRequests().percent().lt(1.0)); }
}
```

**Pourquoi c'est un piège :** un test vert sur une base vide, avec un seul enregistrement chaud en cache et un modèle fermé,
ne prouve rien sur la production. Le volume de données de test, l'état du cache et les temps de réflexion changent autant la
réponse que le code, et les chiffres d'un runner CI partagé ne valent que pour une comparaison *relative* entre builds. Voir
[Full Stack Q61](fullstack-devops-k8s.md#reducing-endpoint-p95-latency-9) pour exploiter les résultats afin de corriger un goulot.

### Stratégie à grande échelle, contrats, TDD et messagerie

#### Q87. 🔴 Qu'est-ce que le contract testing piloté par le consommateur, et quand en vaut-il la peine ? {#consumer-driven-contract-testing-worth}
**Réponse :** Chaque **consommateur** écrit des tests qui enregistrent ce dont il a réellement besoin de l'API d'un
fournisseur (la requête, et les champs de la réponse qu'il lit). Cela produit un **contrat** (fichier Pact) publié
dans un broker. Le **fournisseur** vérifie le contrat de chaque consommateur dans son propre pipeline, contre la vraie
implémentation. Si le fournisseur supprime un champ lu par un consommateur, son build échoue avant le déploiement. Cela
remplace la plupart des tests end-to-end inter-services pour la compatibilité d'API. Rentable quand plusieurs équipes
possèdent des services qui s'appellent en HTTP ou par messages et déploient indépendamment. Pas rentable pour une seule
équipe qui déploie tout ensemble, ni pour une API publique aux consommateurs inconnus (utiliser plutôt le diff de schéma
OpenAPI et le versioning). Spring Cloud Contract est l'alternative pilotée par le fournisseur dans l'écosystème Spring.

**Exemple :**

```text
order-ui (consommateur)    -> pact : GET /orders/42 renvoie { id, status, total }
order-service (fournisseur) CI : vérifie le pact contre le vrai controller -> ✅
Un développeur retire `total` de la réponse -> la CI du fournisseur échoue : "order-ui expects total"
can-i-deploy order-service --to prod -> ❌ bloqué
```

#### Q88. 🔴 Concevez la stratégie de test d'un système de dix microservices. Qu'est-ce qui tourne où ? {#design-testing-strategy-system-ten}
**Réponse :** Par service, à chaque commit : tests unitaires et tests d'intégration contre de vraies dépendances en
conteneurs (base, broker), plus des **tests de contrat** pour chaque API fournie ou consommée. Cela donne un feedback
rapide, local au propriétaire, et attrape la plupart des bugs. Au merge sur main, déployer dans un environnement partagé
et lancer une **petite suite de smoke tests** (santé, un chemin critique par service). Garder une **suite end-to-end
mince** (10–20 parcours : inscription, checkout, remboursement) sur l'environnement intégré, possédée par les équipes,
pas par un silo QA séparé. En production, utiliser du **monitoring synthétique** sur les mêmes parcours critiques, plus
des releases canary avec rollback automatique en cas de violation de SLO. À éviter : une énorme suite end-to-end
partagée qui bloque chaque déploiement, dure une heure et échoue pour des raisons que personne ne possède ; elle recrée
le couplage que les microservices devaient supprimer.

#### Q89. 🔴 Quand le TDD aide-t-il, et quand ne l'utilisez-vous pas ? {#tdd-help}
**Réponse :** Le TDD (rouge → vert → refactor) aide surtout là où le comportement est bien défini et riche en logique :
prix, validation, parsing, machines à états, corrections de bugs (écrire d'abord le test qui reproduit le bug). Il
pousse vers un design testable, avec de petites unités et des dépendances explicites, et fournit gratuitement un filet
de non-régression. Il aide moins pendant les spikes exploratoires, quand on ne sait pas encore quoi construire (spike,
jeter, puis développer la vraie version en TDD), et pour le code de colle fin où un test d'intégration est la
vérification qui a du sens. Le TDD **outside-in** part d'un test d'acceptation et mocke vers le bas (école de Londres) ;
le TDD **inside-out** part du domaine et remonte (école de Chicago). Une réponse senior est pragmatique : le but est un
feedback rapide et fiable, et le TDD est un moyen parmi d'autres de l'obtenir.

#### Q90. 🔴 Comment tester du messaging asynchrone (consommateurs et producteurs Kafka/RabbitMQ) ? {#test-asynchronous-messaging-kafka-rabbitmq}
**Réponse :** Découpez en couches. **Testez le handler en unitaire** comme une simple méthode : pour ce message, il
produit ce changement d'état ou cet événement sortant, sans broker. **Testez le câblage en intégration** avec un vrai
broker via Testcontainers : publier un message et vérifier l'effet avec Awaitility, ce qui contrôle la sérialisation,
les noms de topics, la configuration du consumer group et la gestion d'erreurs. Testez explicitement **les chemins
d'échec** : un message empoisonné arrive dans la DLQ après les retries configurés ; une **double livraison** du même
message laisse l'état inchangé (idempotence, voir [Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system)) ; un crash après
traitement mais avant commit rejoue le message sans dégât. Pour les schémas, ajoutez un contrôle de compatibilité
(Schema Registry) en CI.

**Exemple :**

```java
kafkaTemplate.send("orders", orderId, payload);
kafkaTemplate.send("orders", orderId, payload);           // double livraison

await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
    assertThat(paymentRepo.countByOrderId(orderId)).isEqualTo(1));
```

## Partie 6. Asynchrone, planification et Spring Batch

Le travail hors du thread de requête, et le traitement en masse.

### Asynchrone et planification

#### Q91. 🟢 Comment exécuter du travail en arrière-plan avec `@Async` et `@Scheduled` ? {#async-scheduled-basics}
**`@Async`** (avec `@EnableAsync`) exécute une méthode sur un autre thread et rend la main immédiatement (`void` ou `CompletableFuture`) : envoyer un email sans faire attendre l'utilisateur. **`@Scheduled`** (avec `@EnableScheduling`) exécute une méthode sur un minuteur : `fixedRate` (toutes les N ms depuis le début), `fixedDelay` (N ms après la fin de l'exécution précédente), ou `cron` (`"0 0 2 * * *"` = 02:00 chaque jour ; ajoutez `zone`). Les deux sont **à base de proxy** (un auto-appel ne devient pas asynchrone), et une méthode planifiée ne prend **aucun argument** et ne renvoie rien. Pour ce qui doit survivre aux redémarrages, être rejoué ou ne tourner que sur un nœud, utilisez une file ou Spring Batch / un `CronJob` Kubernetes.

**Exemple :**

```java
@Configuration @EnableAsync @EnableScheduling class AsyncConfig {}

@Service
class NotificationService {
    @Async("mailExecutor")                       // pool nommé et borné (voir le piège des défauts ci-dessous)
    CompletableFuture<Void> sendWelcome(String email) { mailer.send(email); return CompletableFuture.completedFuture(null); }
}
@Component
class Jobs {
    @Scheduled(cron = "0 0 2 * * *", zone = "Europe/Paris")
    void purgeExpiredCarts() { carts.deleteOlderThan(Duration.ofDays(30)); }
}
```

**Pourquoi c'est un piège :** les défauts sont dangereux en production (un seul thread de planification, file non bornée) et un job sur 3 replicas tourne 3 fois : [Q92](#default-thread-pool-behaviours-async), [S18](#every-scheduled-job-runs-once).

#### Q92. 🟡 Quels sont les comportements par défaut des pools de threads de `@Async` et `@Scheduled`, et en quoi sont-ils inadaptés à la production ? {#default-thread-pool-behaviours-async}
**Réponse :** Les deux annotations ressemblent à « exécute ça ailleurs » mais viennent avec des défauts dangereux.
Les méthodes `@Scheduled` s'exécutent sur un scheduler avec un **seul thread** par défaut
(`spring.task.scheduling.pool.size=1`) : un job lent — ou un job `fixedRate` qui prend plus de temps
que sa cadence — retarde *tous les autres* jobs planifiés de l'application, si bien que le rapport
nocturne peut démarrer avec une heure de retard parce qu'un job de cinq secondes s'enchaînait en boucle. `@Async` nécessite
`@EnableAsync` (sans lui, l'annotation est silencieusement ignorée et la méthode s'exécute simplement
de façon synchrone), et l'executor utilisé dépend de votre configuration : Spring Boot auto-configure un
`ThreadPoolTaskExecutor` (taille de base 8 et une **file effectivement non bornée**, donc un consommateur
lent construit un backlog non borné — le même échec qu'un `ExecutorService` non borné, module
1 S17), alors que Spring classique sans bean executor se rabat sur `SimpleAsyncTaskExecutor`,
qui démarre un **nouveau thread par tâche** sans aucune limite. La gestion des erreurs est la troisième lacune : une
exception levée depuis une méthode `void @Async` n'atteint jamais l'appelant (elle est seulement journalisée par
l'`AsyncUncaughtExceptionHandler` par défaut), et le `SecurityContext` et la transaction de l'appelant ne
se propagent pas (Q93). Configuration de production : déclarer un executor nommé et **borné**
(core/max/queue/`CallerRunsPolicy`) pour `@Async`, dimensionner le pool du scheduler selon le nombre de jobs
concurrents, retourner un `CompletableFuture` quand l'appelant doit observer l'échec, et
enregistrer un handler d'exceptions `AsyncConfigurer` qui déclenche une alerte.

**Exemple :**

```java
@Scheduled(fixedRate = 1_000)
void slowJob() throws InterruptedException { Thread.sleep(5_000); }   // occupe l'unique thread

@Scheduled(cron = "0 0 2 * * *")
void nightlyReport() { /* démarre en retard, ou est sauté puis regroupé, pendant que slowJob() tourne */ }

// Correction : executor borné pour @Async, pool de scheduler plus grand.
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
public CompletableFuture<Void> sendWelcome(User u) { /* l'échec est observable par l'appelant */ }
// application.yml:  spring.task.scheduling.pool.size: 4
```

**Pourquoi c'est un piège :** tout *fonctionne* dans une démo — les jobs se déclenchent, les mails partent. Les défauts ne
font mal qu'avec un job lent, un pic de travail ou une panne, c'est-à-dire en production, et les symptômes
(jobs en retard, mémoire qui grossit, exceptions qui disparaissent) éloignent des annotations qui
les ont causés.

#### Q93. 🟡 Pourquoi les méthodes `@Async` perdent-elles le contexte Spring Security ? {#async-methods-lose-spring-security}
**Réponse :** `@Async` exécute la méthode sur un thread différent issu du pool d'un task executor, et
par défaut le contexte de Spring Security est conservé dans un `ThreadLocal` lié au thread de la requête *d'origine*
— donc le nouveau thread async ne l'a tout simplement pas, et tout contrôle de sécurité dans la
méthode async voit silencieusement un contexte non authentifié. Correction : configurer
`SecurityContextHolder.setStrategyName(MODE_INHERITABLETHREADLOCAL)`, ou, de façon plus robuste, envelopper le
task executor avec `DelegatingSecurityContextAsyncTaskExecutor`, qui propage explicitement le contexte de sécurité du
thread appelant dans le thread async.

**Exemple :**

```java
@Async
public void auditAccess(User user) {
    // S'exécute sur un thread du task-executor, pas sur le thread de requête qui s'est authentifié —
    // ceci vaut null, même si la requête appelante était entièrement authentifiée.
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    log.info("accessed by {}", auth); // journalise "accessed by null"
}

// Correction : propager explicitement le contexte de sécurité dans l'executor async.
@Bean
public TaskExecutor taskExecutor() {
    return new DelegatingSecurityContextAsyncTaskExecutor(new ThreadPoolTaskExecutor());
}
```

**Pourquoi c'est un piège :** l'échec est silencieux, ce n'est pas une exception — un code qui lit le contexte de
sécurité pour un contrôle d'autorisation peut finir par refuser (ou, pire, autoriser par défaut)
l'accès sur la base d'un contexte vide, et le bug n'apparaît que dans le chemin async, jamais dans un
test synchrone de la même logique.

### Spring Batch

#### Q94. 🟡 Comment fonctionne Spring Batch ? {#spring-batch-how-it-works}
**Réponse :** Spring Batch est un framework de **traitements par lots** : lire un gros volume de données, le transformer, l'écrire, de façon **transactionnelle, reprenable et traçable**. Un **`Job`** est une suite de **`Step`**. Le step le plus courant est orienté **chunk** : un `ItemReader` lit les éléments un par un, un `ItemProcessor` les transforme ou les filtre (`null` = filtré), et un `ItemWriter` les écrit **par paquets de N** (le *chunk*), avec **un commit par chunk**. Après chaque commit, l'état d'avancement est enregistré dans le **`JobRepository`** (tables `BATCH_*`) : c'est ce qui permet de **reprendre** un job planté là où il s'était arrêté. Le step alternatif est la **tasklet** (une action unique : déplacer un fichier, purger une table, appeler une procédure stockée ; une transaction par appel, reprise tout ou rien).

| Concept | Rôle |
|---|---|
| `Job` | le traitement complet (ex. « import des trades du jour »), composé de steps |
| `Step` | une étape indépendante : **chunk** ou **tasklet** |
| `JobParameters` | les paramètres d'exécution (fichier, date de valeur) |
| `JobInstance` | un job **logique** = nom du job + paramètres identifiants (« l'import du 03/11 ») |
| `JobExecution` | une **tentative** d'exécution d'une instance (1er essai FAILED, 2e essai COMPLETED) |
| `StepExecution` | une tentative d'un step, avec ses compteurs : `readCount`, `writeCount`, `filterCount`, `skipCount`, `commitCount` |
| `ExecutionContext` | une map clé/valeur persistée à chaque commit (ex. position du reader), relue au redémarrage |
| `JobRepository` | stocke tout en base : `BATCH_JOB_INSTANCE`, `BATCH_JOB_EXECUTION`, `BATCH_JOB_EXECUTION_PARAMS`, `BATCH_STEP_EXECUTION`, `BATCH_*_EXECUTION_CONTEXT` |
| `JobLauncher` / `JobOperator` | lance (et arrête, redémarre) un job avec ses paramètres |

**Exemple :** la boucle d'un step chunk (taille 500), puis un job complet (Spring Batch 5 / Spring Boot 3) : un CSV de trades → validation et arrondi → insertion en base, puis archivage du fichier.

```text
tant que read() ne renvoie pas null :
  ┌──────────────── une transaction ────────────────┐
  │ read()    x500  → TradeLine, TradeLine, ...     │  élément par élément
  │ process() x500  → Trade, ou null (= filtré)     │  élément par élément
  │ write(Chunk<Trade>)  une seule fois             │  INSERT en batch JDBC
  │ JobRepository : compteurs + ExecutionContext    │
  └─────────────────── commit ──────────────────────┘
exception non gérée → rollback du chunk courant, step FAILED,
les chunks déjà commités restent en base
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
                .start(importStep)                      // step 1 : chunk
                .next(archiveStep)                      // step 2 : tasklet, seulement si le 1 est COMPLETED
                .build();
    }

    @Bean
    Step importStep(JobRepository repo, PlatformTransactionManager tx,
                    FlatFileItemReader<TradeLine> reader, JdbcBatchItemWriter<Trade> writer) {
        return new StepBuilder("importStep", repo)
                .<TradeLine, Trade>chunk(500, tx)       // un commit tous les 500 éléments
                .reader(reader)
                .processor(this::toTrade)
                .writer(writer)
                .build();
    }

    // Processor : transforme, ou renvoie null pour filtrer (compté dans filterCount, jamais écrit)
    Trade toTrade(TradeLine l) {
        if (l.notional().signum() <= 0) return null;
        return new Trade(l.id(), l.desk(), l.currency(), l.notional().setScale(2, RoundingMode.HALF_EVEN));
    }

    @Bean
    @StepScope                                          // bean créé au démarrage du step : jobParameters disponibles
    FlatFileItemReader<TradeLine> reader(@Value("#{jobParameters['file']}") String file) {
        return new FlatFileItemReaderBuilder<TradeLine>()
                .name("tradeReader")                    // préfixe des clés sauvegardées pour la reprise
                .resource(new FileSystemResource(file))
                .linesToSkip(1)                         // en-tête
                .delimited().names("id", "desk", "currency", "notional")
                .targetType(TradeLine.class)            // mapping vers le record
                .build();
    }

    @Bean
    JdbcBatchItemWriter<Trade> writer(DataSource ds) {
        return new JdbcBatchItemWriterBuilder<Trade>()
                .dataSource(ds)
                .sql("""
                     INSERT INTO trade (id, desk, currency, notional) VALUES (?, ?, ?, ?)
                     ON CONFLICT (id) DO UPDATE SET notional = EXCLUDED.notional""")   // idempotent (voir reprise)
                .itemPreparedStatementSetter((t, ps) -> {
                    ps.setString(1, t.id());
                    ps.setString(2, t.desk());
                    ps.setString(3, t.currency());
                    ps.setBigDecimal(4, t.notional());
                })
                .build();                               // les 500 INSERT partent en un seul batch JDBC
    }

    @Bean
    Step archiveStep(JobRepository repo, PlatformTransactionManager tx) {
        return new StepBuilder("archiveStep", repo)
                .tasklet((contribution, chunkContext) -> {
                    String file = (String) chunkContext.getStepContext().getJobParameters().get("file");
                    Files.move(Path.of(file), Path.of(file + ".done"));
                    return RepeatStatus.FINISHED;       // CONTINUABLE = rappeler la tasklet
                }, tx)
                .build();
    }
}
```

```java
// Lancement programmatique (ou par Spring Boot au démarrage, voir la question sur la performance)
JobParameters params = new JobParametersBuilder()
        .addString("file", "/data/in/trades-2026-11-03.csv")
        .addLocalDate("businessDate", LocalDate.of(2026, 11, 3))
        .toJobParameters();
JobExecution exec = jobLauncher.run(tradeImportJob, params);
exec.getStatus();                     // COMPLETED ; T2 filtré : readCount=3, filterCount=1, writeCount=2
```

**Pourquoi c'est un piège :** Spring Batch **n'est pas un ordonnanceur** : le déclenchement vient de cron, Control-M, Autosys, un `@Scheduled` ou un CronJob Kubernetes. Sans **`@StepScope`**, `#{jobParameters[...]}` n'est pas résolu (le bean est créé au démarrage, avant tout job). Avec Spring Boot 3, `@EnableBatchProcessing` **désactive** l'auto-configuration de Batch (lancement au démarrage, création du schéma) : ne pas le mettre par réflexe. Le `JobRepository` exige une base pour les tables `BATCH_*` : `spring.batch.jdbc.initialize-schema=always` en dev, scripts versionnés (Flyway, Liquibase) en prod. Spring Batch 6 (Spring Boot 4) déprécie `JobLauncher` au profit de `JobOperator` et rend le transaction manager optionnel dans `chunk(...)` (à vérifier selon la version). Usage réel (banque) : import des trades et positions en fin de journée, calcul de P&L ou de risque la nuit, reportings réglementaires, purge et archivage, toujours avec un rapport d'exécution (compteurs du `StepExecution`) et un code retour lu par l'ordonnanceur.

#### Q95. 🟡 Comment Spring Batch gère-t-il les erreurs et la reprise (restart, skip, retry) ? {#spring-batch-restart-skip-retry}
**Réponse :** Trois mécanismes. **La reprise (*restart*)** : relancer un job FAILED avec les **mêmes paramètres** crée une nouvelle `JobExecution` de la **même `JobInstance`**, qui saute les steps déjà COMPLETED et repart du **dernier chunk commité** grâce à l'`ExecutionContext`. **Le skip** : ignorer un élément en erreur (ligne mal formée) jusqu'à une limite, au lieu de faire échouer tout le job. **Le retry** : réessayer un élément sur une erreur transitoire (deadlock, timeout réseau).

| Mécanisme | Quand | Effet |
|---|---|---|
| Restart | panne en cours de job (base, réseau, JVM tuée) | reprise au dernier commit, sans retraiter ce qui est fait |
| Skip | donnée invalide, **non transitoire** | élément écarté et tracé, le job continue |
| Retry | erreur **transitoire** | même élément réessayé N fois |
| Flow conditionnel | réaction à un statut | step d'alerte, de compensation ou de nettoyage |

**Exemple :**

```text
Run 1  (file=trades-03-11.csv)  JobInstance #42, JobExecution #100
  chunk 1 (lignes 1-500)    commit   → ExecutionContext : tradeReader.read.count = 500
  chunk 2 (lignes 501-1000) commit   → tradeReader.read.count = 1000
  chunk 3 → base indisponible        → rollback du chunk 3, step FAILED, job FAILED

Run 2  (mêmes paramètres)       JobInstance #42, JobExecution #101
  le reader relit read.count = 1000 et reprend à la ligne 1001
  ... COMPLETED

Run 3  (mêmes paramètres)       → JobInstanceAlreadyCompleteException : l'import du 03/11 est déjà fait
```

```java
// Un nouveau run "propre" à chaque lancement (job sans paramètre métier, ex. une purge) :
new JobBuilder("purgeJob", repo).incrementer(new RunIdIncrementer()).start(purgeStep).build();

// Contrôles fins + skip et retry
new StepBuilder("importStep", repo)
        .<TradeLine, Trade>chunk(500, tx)
        .reader(reader).processor(this::toTrade).writer(writer)
        .startLimit(3)                      // au-delà de 3 tentatives, le step refuse de redémarrer
        .allowStartIfComplete(false)        // défaut : un step COMPLETED n'est pas rejoué
        .faultTolerant()
        .skip(FlatFileParseException.class)            // ligne illisible
        .skip(ValidationException.class)               // règle métier non respectée
        .skipLimit(100)                                // au 101e skip, le step échoue
        .retry(TransientDataAccessException.class)     // deadlock, timeout...
        .retryLimit(3)
        .listener(new SkipListener<TradeLine, Trade>() {
            @Override public void onSkipInRead(Throwable t)                 { log.warn("Ligne illisible", t); }
            @Override public void onSkipInProcess(TradeLine l, Throwable t) { rejects.save(l.id(), t.getMessage()); }
            @Override public void onSkipInWrite(Trade tr, Throwable t)      { rejects.save(tr.id(), t.getMessage()); }
        })
        .build();

// Enchaînement conditionnel et listener de job
new JobBuilder("tradeImportJob", repo)
        .start(importStep)
            .on("FAILED").to(alertStep)             // en cas d'échec : alerte (mail, ticket)
        .from(importStep)
            .on("*").to(archiveStep)                // sinon : archivage
        .end()
        .listener(new JobExecutionListener() {
            @Override public void afterJob(JobExecution e) {
                log.info("{} : {} en {}", e.getJobInstance().getJobName(), e.getStatus(),
                         Duration.between(e.getStartTime(), e.getEndTime()));
            }
        })
        .build();
```

**Pourquoi c'est un piège :** (1) **Idempotence** : au restart, un chunk à moitié traité est rejoué ; un writer qui fait `INSERT` sans clé ou envoie un message crée des **doublons**. Écrire en *upsert* (`MERGE`, `ON CONFLICT`) ou dédoublonner côté consommateur. (2) **Erreur dans le writer** : Spring Batch ne sait pas quel élément du chunk est fautif, il fait un rollback puis **rejoue le chunk élément par élément** (un commit par élément) pour isoler le coupable ; le processor est donc rappelé et doit être sans effet de bord. (3) **Reader non reprenable** : sans `name`, avec `saveState(false)`, ou sur une source qui change entre deux runs (table sans `ORDER BY` stable), la reprise se fait au mauvais endroit. (4) Ne pas mettre en *skip* une erreur technique (base tombée) : on « réussirait » un job vide. Le skip est pour les données, le retry pour les pannes passagères. Usage réel : un fichier de 2 millions de trades avec 30 lignes corrompues les écarte dans une table de rejets ; si la base tombe à 80 %, la production relance le même job et il reprend à 80 %.

#### Q96. 🟡 Gros volumes : comment rendre un batch Spring Batch performant et le paralléliser ? {#spring-batch-performance-partitioning}
**Réponse :** D'abord **régler le mono-thread** : taille de chunk, lecture paginée ou par curseur, écriture en batch JDBC, pas de requête par élément dans le processor. Ensuite, quatre niveaux de parallélisme : **step multi-threadé** (plusieurs chunks en parallèle), **steps parallèles** (`split`), **partitionnement** (données découpées en plages traitées par des copies du step, en local ou sur plusieurs JVM, l'option la plus utilisée), et **remote chunking** (le manager lit, des workers traitent et écrivent via une file de messages).

| Levier | Règle |
|---|---|
| Taille du chunk | 100 à 1 000 en général : trop petit = trop de commits ; trop grand = transactions longues, rollbacks coûteux, mémoire |
| Lecture | `JdbcPagingItemReader` (une requête par page, thread-safe, reprenable) ou `JdbcCursorItemReader` (curseur ouvert, très rapide, mono-thread) avec `fetchSize` |
| Écriture | `JdbcBatchItemWriter` ; avec JPA, `hibernate.jdbc.batch_size` sinon chaque `INSERT` part seul |
| Processor | jamais une requête par élément (N+1) : enrichir dans le SQL du reader ou charger les référentiels en cache avant le step |
| `pageSize` / `fetchSize` | alignés sur la taille du chunk |

| Option | Principe | Reprise | Piège |
|---|---|---|---|
| Step multi-threadé | `.taskExecutor(...)` sur un step chunk | perdue (ordre non garanti) | reader non thread-safe (`FlatFileItemReader`) : `SynchronizedItemStreamReader`, `saveState(false)` |
| Steps parallèles | `split(taskExecutor).add(flowA, flowB)` | par step | seulement des steps sans dépendance entre eux |
| Partitionnement | `Partitioner` + `gridSize`, un worker par plage (desk, plage d'id, fichier) | par partition | partitions déséquilibrées : le job dure autant que la plus grosse |
| Remote chunking | le manager lit, envoie par JMS/Kafka/RabbitMQ, les workers traitent et écrivent | gérée par le manager | le réseau devient le goulot ; utile si le traitement coûte bien plus que la lecture |

**Exemple :** partitionnement par plage d'id.

```java
@Bean
Step positionManagerStep(JobRepository repo, Step positionWorkerStep, Partitioner byIdRange) {
    return new StepBuilder("positionManagerStep", repo)
            .partitioner("positionWorkerStep", byIdRange)
            .step(positionWorkerStep)
            .gridSize(8)                                   // 8 partitions
            .taskExecutor(new VirtualThreadTaskExecutor("batch-"))   // ou un ThreadPoolTaskExecutor borné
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
@StepScope                                                 // une instance de reader par partition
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
            .sortKeys(Map.of("id", Order.ASCENDING))       // tri stable obligatoire pour paginer
            .pageSize(1000)
            .rowMapper(new DataClassRowMapper<>(Position.class))
            .build();
}
```

Lancement et exploitation : Spring Boot lance le job au démarrage puis l'application s'arrête.

```properties
spring.batch.job.name=tradeImportJob
```

```bash
# Lancé par l'ordonnanceur ; paramètres en arguments, code retour ≠ 0 si le job échoue
java -jar trade-batch.jar file=/data/in/trades-2026-11-03.csv businessDate=2026-11-03,java.time.LocalDate
```

```java
public static void main(String[] args) {
    // propage le statut du job en code retour du processus, lu par Control-M / Autosys
    System.exit(SpringApplication.exit(SpringApplication.run(TradeBatchApplication.class, args)));
}
```

**Pourquoi c'est un piège :** le pool de connexions doit suivre (8 partitions = au moins 8 connexions, plus celles du `JobRepository`). Paralléliser un batch limité par la base ne sert à rien : mesurer d'abord (temps de lecture, de traitement, d'écriture via les `StepExecution` ou Micrometer). Ordre à suivre : mono-thread bien réglé, puis partitionnement local, et seulement ensuite le distribué. Usage réel : valorisation nocturne de millions de positions, partitionnement par desk ou plage d'id sur 8 à 16 threads, table de rejets, et code retour qui bloque la chaîne suivante de l'ordonnanceur en cas d'échec.

#### Q97. 🟡 Batch « avec ou sans framework » : quand Spring Batch vaut-il le coup ? {#spring-batch-vs-plain-code}
**Réponse :** Spring Batch apporte : **reprise** après échec (état en base), historique des exécutions, skip/retry déclaratifs, partitionnement, paramètres de job et protection contre une double exécution. Il coûte : un schéma de métadonnées, un modèle à apprendre, de la verbosité. Répondre par les critères (reprise, volume, durée, audit), pas par préférence.

| Situation | Choix |
|---|---|
| Import quotidien de 50 millions de lignes, doit reprendre là où il s'est arrêté, audité | Spring Batch |
| Traitement idempotent et court (ex. réindexation complète de 200 000 documents en 3 minutes) | Code simple : en cas d'échec, on relance tout |
| Flux continu de modifications | Ni l'un ni l'autre : consommateur de messages (Kafka) |
| Transformations de données entre de nombreux systèmes, équipe non Java | ETL (Talend) ou Logstash |

**Ce que doit avoir un batch « sans framework » performant :** lecture en streaming, lots de taille fixe, file bornée, idempotence, journal de progression (dernier ID traité) pour reprendre, métriques (débit, erreurs), code retour non nul en cas d'échec pour l'ordonnanceur.

**Pourquoi c'est un piège :** répondre « toujours Spring Batch » ou « jamais de framework » : c'est une question d'esprit critique, la bonne réponse pèse reprise, volume, durée et audit contre le coût du schéma de métadonnées et de l'apprentissage.

## Partie 7. Microservices : résilience, Spring Cloud, messagerie, IA

Garder un service en vie quand ses voisins ne le sont pas, et quelles briques Spring Cloud valent encore le coup sur Kubernetes.

### Résilience

#### Q98. 🟡 Qu'est-ce que le pattern circuit breaker, et quand un service en a-t-il réellement besoin ? {#circuit-breaker-pattern-service-need}
**Réponse :** Un circuit breaker enveloppe les appels vers une dépendance susceptible d'échouer et suit leur
taux d'échec ; dès que les échecs dépassent un seuil, il « s'ouvre » et échoue rapidement (sans même
tenter l'appel) pendant une période de refroidissement, puis autorise un nombre limité d'appels d'essai
(« half-open ») pour tester la récupération avant de se refermer complètement. Il compte spécifiquement quand une dépendance aval lente
ou défaillante ferait sinon s'empiler les appelants en attente sur elle
(épuisant leurs propres pools de threads, cf. S7/S8) et propager la panne en amont — un service
appelant un aval instable parmi plusieurs doit échouer rapidement sur celui-là et continuer à servir
tout le reste, plutôt que de laisser des threads faire la queue en attendant une dépendance qui ne reviendra pas
de sitôt. Resilience4j est l'intégration courante avec Spring Boot (remplaçant Netflix
Hystrix, désormais EOL).

**Exemple :**

```java
@CircuitBreaker(name = "inventoryService", fallbackMethod = "fallback")
public Stock checkStock(String sku) {
    return inventoryClient.getStock(sku); // échoue rapidement dès que le breaker est ouvert,
                                           // au lieu de bloquer sur un aval en panne
}

private Stock fallback(String sku, Throwable t) {
    return Stock.unknown(sku); // dégrader proprement plutôt que propager l'échec
}
```

**Pourquoi c'est un piège :** les candidats décrivent souvent le pattern correctement mais ne savent pas dire *quand* il est
justifié — ajouter un circuit breaker autour de chaque appel aval sans considération du rayon
d'impact relève du cargo-culting de la résilience, tandis que l'omettre sur l'unique appel qui peut réellement se propager
en cascade (un pool de threads partagé, cf. S8) laisse le vrai risque sans réponse.

*Voir aussi :* [System Design Q59](system-design.md#backpressure-load-shedding-keep-overloaded) (backpressure, délestage) et [System Design S14](system-design.md#slow-dependency-triggers-full-system) (tempête de retries après une dépendance lente).

#### Q99. 🟡 Contre quoi protègent respectivement Retry, TimeLimiter, Bulkhead et RateLimiter de Resilience4j ? {#resilience4j-retry-timelimiter-bulkhead-ratelimiter}
**Resilience4j** est une bibliothèque de petits décorateurs pour les appels à des dépendances peu fiables (elle a remplacé Netflix Hystrix) ; `resilience4j-spring-boot3` les expose en annotations. Chacun répond à une panne différente :
- **Retry** : panne *transitoire* (coupure réseau, 503). Réessayer quelques fois avec **backoff exponentiel + jitter**, uniquement pour des appels **idempotents**.
- **TimeLimiter** : dépendance *lente*. Abandonner après N secondes (demande `CompletableFuture` ; pour les appels bloquants, préférez un timeout du client).
- **Circuit breaker** : dépendance en échec *persistant*. Cesser de l'appeler un moment ([Q98](#circuit-breaker-pattern-service-need)).
- **Bulkhead** : *une dépendance qui mange tous les threads*. Limiter les appels concurrents pour que les autres restent sains.
- **RateLimiter** : *protéger un quota* (au plus 50 appels/s vers l'API d'un partenaire) ou brider un client.

**Exemple :**

```java
@Service
class PricingClient {
    @Retry(name = "pricing")
    @Bulkhead(name = "pricing")
    @CircuitBreaker(name = "pricing", fallbackMethod = "cachedPrice")
    BigDecimal price(String sku) { return http.get(sku); }

    BigDecimal cachedPrice(String sku, Throwable t) { return priceCache.lastKnown(sku); }   // réponse dégradée
}
```

**Pourquoi c'est un piège :** réessayer un `POST /payments` **non idempotent** débite deux fois ; et des retries sans circuit breaker multiplient la charge sur une dépendance déjà en panne (retry storm).

#### Q100. 🟡 Comment configurer Resilience4j dans Spring Boot, dans quel ordre s'appliquent les annotations, et comment les surveiller ? {#resilience4j-config-fallback-order}
On configure les instances dans `application.yml`, référencées par `name`. Ordre des aspects (de l'extérieur vers l'intérieur) par défaut : **Retry( CircuitBreaker( RateLimiter( TimeLimiter( Bulkhead( méthode ) ) ) ) )** : un retry ré-entre donc dans le breaker, et le breaker compte chaque tentative. Une méthode de **fallback** a la même signature + un paramètre `Throwable` (ou une exception précise) et doit être peu coûteuse et sûre : une valeur en cache, une valeur par défaut, une erreur « indisponible » claire. Les métriques sont exportées via Micrometer (`resilience4j.circuitbreaker.state`, appels, taux d'échec) et `/actuator/circuitbreakers` : alertez quand un breaker est `OPEN`.

**Exemple :**

```yaml
resilience4j:
  circuitbreaker.instances.pricing:
    slidingWindowSize: 20
    failureRateThreshold: 50          # ouvre à 50 % d'échecs sur la fenêtre
    waitDurationInOpenState: 30s
    permittedNumberOfCallsInHalfOpenState: 3
  retry.instances.pricing:
    maxAttempts: 3
    waitDuration: 200ms
    enableExponentialBackoff: true
    retryExceptions: [java.io.IOException, java.util.concurrent.TimeoutException]
    ignoreExceptions: [com.shop.BusinessRuleViolation]   # les 4xx / erreurs métier ne sont jamais rejoués
  bulkhead.instances.pricing.maxConcurrentCalls: 10
```

**Pourquoi c'est un piège :** réessayer des **exceptions métier** (validation, 404) est une charge inutile ; un fallback qui appelle lui-même un autre service distant ne fait que déplacer la panne ; et un bulkhead plus grand que le pool HTTP ne protège de rien.

### Spring Cloud

#### Q101. 🟡 Quels composants Spring Cloud faut-il encore sur Kubernetes : Config Server, Eureka, load balancer, tracing ? {#spring-cloud-what-still-needed-on-kubernetes}
Spring Cloud est né avant Kubernetes ; beaucoup de briques **font doublon avec la plateforme**. Règle : utilisez d'abord la fonctionnalité de la plateforme.

| Besoin | Spring Cloud classique | Sur Kubernetes |
|---|---|---|
| Config centralisée | **Config Server** (adossé à Git) | **ConfigMap/Secret** (+ Vault) ; gardez Config Server seulement hors K8s ou pour une config auditée dans Git avec refresh à chaud |
| Découverte de services | **Eureka** | **DNS des Services** (`http://orders`), pas d'Eureka |
| Load balancing côté client | Spring Cloud LoadBalancer | Le Service K8s (kube-proxy) fait du L4 ; gardez le LB client pour gRPC / sticky / découverte |
| Routage d'entrée / auth | **Spring Cloud Gateway** | Ingress + gateway (reste valable si vous voulez des filtres Java, de la logique par route) |
| Résilience | Resilience4j | toujours utile (le mesh sait aussi faire retries/timeouts : choisissez une couche) |
| Tracing | Micrometer Tracing | toujours utile (propagation + spans) |

**Exemple :** sur K8s un service appelle `http://payments:8080/pay` : le DNS résout le Service, qui répartit sur les pods prêts. Dans `application.yml`, `spring.config.import: "optional:configtree:/etc/config/"` lit les fichiers ConfigMap montés, sans serveur.

**Pourquoi c'est un piège :** recopier un tutoriel « microservices avec Eureka + Config Server + Zuul » de 2018 sur Kubernetes ajoute trois composants que la plateforme fournit déjà. Sachez ce que chacun résout, puis dites lesquels vous retireriez.

#### Q102. 🟡 À quoi servent Spring Cloud Gateway et OpenFeign, et qu'est-ce qui remplace Feign aujourd'hui ? {#spring-cloud-gateway-openfeign-load-balancing}
**Spring Cloud Gateway** est une **API gateway** (réactive, Netty) : un point d'entrée unique qui **route** `/api/orders/**` vers le service des commandes et applique des **filtres** transverses (contrôle JWT, rate limit, réécriture d'en-têtes, retry, CORS). Elle doit elle-même être stateless et hautement disponible. **OpenFeign** permet de déclarer un client REST comme une interface (`@FeignClient`), avec load balancing et intégration Resilience4j via Spring Cloud. Il est en maintenance ; pour du nouveau code préférez l'**interface HTTP** de Spring avec `RestClient` ([Q35](#restclient-http-interface)), même idée intégrée à Spring.

**Exemple :**

```yaml
spring.cloud.gateway.routes:
  - id: orders
    uri: http://orders:8080            # ou lb://orders avec découverte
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

**Pourquoi c'est un piège :** mettre de la logique métier dans la gateway en fait le goulot d'étranglement d'un monolithe distribué ; et Feign n'a **aucun timeout** par défaut tant que `feign.client.config.default.connectTimeout/readTimeout` ne sont pas définis.

### Messagerie

#### Q103. 🟡 Comment consommer des messages avec Spring AMQP (`@RabbitListener`) sans perdre ni dupliquer de travail ? {#rabbitlistener-spring-amqp}
`spring-boot-starter-amqp` fournit `RabbitTemplate` (publier) et `@RabbitListener` (consommer). Déclarez file, exchange et binding en beans pour que l'appli les crée. Réglages de fiabilité : file **durable** + messages **persistants**, **acquittement manuel ou géré par le conteneur** (un message n'est acquitté qu'au retour de la méthode ; une exception → retry/requeue), **retry borné avec backoff**, et une **dead-letter queue** pour les messages empoisonnés. La livraison est **at-least-once**, donc le handler doit être **idempotent**. Concepts : [module Messagerie](messaging-rabbitmq-kafka.md).

**Exemple :**

```java
@Bean Queue paymentsQueue() {
    return QueueBuilder.durable("payments").deadLetterExchange("").deadLetterRoutingKey("payments.dlq").build();
}

@Component
class PaymentListener {
    @RabbitListener(queues = "payments", concurrency = "3-8")
    void onPayment(PaymentRequested msg) {
        if (processed.exists(msg.id())) return;            // idempotence : les doublons sont normaux
        payments.capture(msg);
    }
}
```

```yaml
spring.rabbitmq.listener.simple:
  prefetch: 20
  retry: { enabled: true, max-attempts: 4, initial-interval: 1s, multiplier: 2 }
  default-requeue-rejected: false          # après les retries : dead-letter au lieu d'une redistribution infinie
```

**Pourquoi c'est un piège :** `requeue=true` sur un message empoisonné boucle indéfiniment et inonde les logs ; et publier dans une transaction BD sans outbox peut envoyer un message pour une transaction qui sera ensuite annulée.

#### Q104. 🟡 Comment utiliser `@KafkaListener`, et qu'est-ce que l'outbox transactionnel ? {#kafkalistener-spring-kafka-outbox}
`spring-kafka` fournit `KafkaTemplate` et **`@KafkaListener`**. Un topic est découpé en **partitions** ; les consommateurs d'un même `groupId` se partagent les partitions (parallélisme max = nombre de partitions) et l'ordre est garanti **par partition** (utilisez la clé métier, par ex. orderId, comme clé de message). Le consommateur **valide ses offsets** ; avec l'at-least-once par défaut il faut être idempotent, et les échecs passent par un `DefaultErrorHandler` (backoff) puis un **dead-letter topic**. **Outbox transactionnel** : pour publier un événement *et* écrire en base de façon atomique, écrivez l'événement dans une **table `outbox` dans la même transaction BD**, et un relais séparé (poller ou CDC comme Debezium) le publie dans Kafka. Voir [Messagerie Q27](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve).

**Exemple :**

```java
@KafkaListener(topics = "orders.created", groupId = "billing", concurrency = "3")
void onOrder(ConsumerRecord<String, OrderCreated> rec) { billing.invoice(rec.value()); }

@Transactional
void placeOrder(Order o) {
    orders.save(o);
    outbox.save(new OutboxEvent("orders.created", o.id().toString(), json(o)));   // même commit que la commande
}
```

**Pourquoi c'est un piège :** `kafkaTemplate.send()` après `save()` peut échouer entre les deux (commande enregistrée, événement perdu) ; et un consommateur plus lent que `max.poll.interval.ms` est éjecté du groupe et provoque des rééquilibrages.

### Spring AI

#### Q105. 🟡 Qu'est-ce que Spring AI, et comment appeler un LLM et faire du RAG depuis Spring Boot ? {#spring-ai-chatclient-rag}
**Spring AI** est l'abstraction portable de Spring pour les fournisseurs d'IA (Anthropic, OpenAI, Ollama, ...). **`ChatClient`** est l'API fluide (comme `RestClient`) pour les prompts, avec sortie structurée mappée sur un record Java, **appel d'outils** (le modèle peut appeler vos méthodes `@Tool`) et mémoire de conversation. **RAG** (Retrieval-Augmented Generation) : on calcule les embeddings de vos documents, on stocke les vecteurs dans un **`VectorStore`** (pgvector, Redis...), à la question on récupère les extraits les plus proches et on les ajoute au prompt, pour que le modèle réponde à partir de **vos** données. Traitez le modèle comme une dépendance externe, lente et non déterministe : timeout, retry, circuit breaker, plafonds de coût.

**Exemple :**

```java
record Summary(String title, List<String> risks) {}

@Service
class ContractAssistant {
    private final ChatClient chat;
    ContractAssistant(ChatClient.Builder b, VectorStore store) {
        this.chat = b.defaultAdvisors(QuestionAnswerAdvisor.builder(store).build()).build();   // RAG : injecte les extraits pertinents
    }
    Summary summarize(String question) {
        return chat.prompt().user(question).call().entity(Summary.class);   // JSON -> record
    }
}
```

**Pourquoi c'est un piège :** envoyer des données personnelles ou confidentielles à un modèle tiers sans politique de données ; faire confiance aveuglément à la sortie (validez le résultat structuré, traitez la sortie du modèle comme une entrée non fiable, méfiez-vous de la **prompt injection** venant des documents récupérés) ; et aucun budget de requêtes ou de tokens par utilisateur.

## Partie 8. Architecture et conception

Structurer le code pour que les règles métier survivent aux changements de framework et d'infrastructure.

### Architecture et conception

#### Q106. 🟢 Qu'est-ce que l'architecture hexagonale (ports & adapters), et quel problème résout-elle ? {#hexagonal-ports-adapters-architecture-problem}
L'architecture hexagonale place la logique métier/domaine au centre, en exposant des **ports**
(interfaces) qui décrivent ce dont le domaine a besoin ou ce qu'il offre, avec des **adapters** qui implémentent
ces ports pour des technologies précises — un contrôleur REST et un listener de messages peuvent tous deux être
des adapters entrants appelant le même use case ; un repository JPA et un fake en mémoire peuvent tous deux
être des adapters sortants implémentant le même port de persistance. Le problème résolu : sans
cette frontière, la logique métier a tendance à accumuler des dépendances au framework et à l'infrastructure
(annotations JPA sur les entités du domaine, `HttpServletRequest` qui fuit dans les règles métier), ce
qui rend la logique centrale plus difficile à tester en isolation et l'infrastructure plus difficile à changer sans
toucher aux règles métier.

**Exemple :**

```java
// domain/application : ni Spring, ni JPA
public interface OrderRepository { Optional<Order> byId(OrderId id); void save(Order o); }  // port sortant
public class PlaceOrder {                                                                  // cas d'usage (port entrant)
    private final OrderRepository orders;
    public PlaceOrder(OrderRepository orders) { this.orders = orders; }
    public void handle(Cart cart) { orders.save(Order.from(cart)); }
}

// infrastructure : adaptateurs
@Repository class JpaOrderRepository implements OrderRepository { /* Spring Data / EntityManager */ }
class InMemoryOrderRepository implements OrderRepository { /* HashMap, utilisé dans les tests unitaires */ }
@RestController class OrderController { /* adaptateur entrant : HTTP -> PlaceOrder.handle(...) */ }
```

#### Q107. 🟡 Pourquoi utiliser l'architecture hexagonale, et quels sont ses avantages ? {#why-hexagonal-architecture-advantages}
**Réponse :** L'architecture hexagonale (ports & adapters, [Q106](#hexagonal-ports-adapters-architecture-problem)) place la logique métier au centre et fait de chaque détail technique (HTTP, base de données, Kafka, API externes) un **adapter** interchangeable derrière un **port** (interface) qui appartient au domaine. Les dépendances pointent **vers l'intérieur** : l'infrastructure dépend du domaine, jamais l'inverse. On l'utilise pour isoler les règles métier, la partie qui porte la valeur et qui change pour des raisons métier, des parties qui changent pour des raisons techniques.

**Avantages :**

- **Testabilité** : les use cases sont testés unitairement en Java pur avec des fakes en mémoire, sans contexte Spring, sans base, sans Testcontainers ; les tests tournent en millisecondes.
- **Infrastructure interchangeable** : passer de Postgres à MongoDB, de REST à Kafka, ou d'un fournisseur de paiement à un autre en écrivant un nouvel adapter ; le domaine ne change pas.
- **Indépendance vis-à-vis du framework** : une montée Spring Boot 2 → 3 (`javax` → `jakarta`) ou un changement JPA ne touche que les adapters, pas les règles métier.
- **Plusieurs points d'entrée, un seul use case** : contrôleur REST, listener Kafka, job batch et CLI appellent tous le même use case `PlaceOrder`, donc pas de logique dupliquée.
- **Dépendances et frontières explicites** : les ports documentent exactement ce dont le domaine a besoin du monde extérieur ; facile à faire respecter avec ArchUnit.
- **Décisions techniques différées** : commencer avec un adapter en mémoire, choisir la vraie base plus tard.
- **Maintenabilité** : le code métier se lit comme le métier (pas d'annotations, pas de `HttpServletRequest`), donc onboarding et refactoring plus simples.

**Ce qu'on paie :** plus d'interfaces, de packages et de mapping (domaine ↔ entité JPA ↔ DTO), plus de boilerplate ; c'est excessif pour un simple service CRUD presque sans règles métier.

**Exemple :**

```java
// Test unitaire du use case : pas de Spring, pas de base, quelques millisecondes.
class PlaceOrderTest {
    @Test void savesOrder() {
        var orders = new InMemoryOrderRepository();      // adapter sortant pour les tests
        new PlaceOrder(orders).handle(cartWithOneItem());
        assertThat(orders.all()).hasSize(1);
    }
}
// En production, Spring injecte JpaOrderRepository dans le même PlaceOrder.
```

**Pourquoi c'est un piège :** réciter « ports et adapters » ne suffit pas. Citez les bénéfices concrets (tests rapides, changement d'adapter, montées de framework sans douleur), le coût (mapping, plus de classes), et quand vous ne l'utiliseriez **pas** (CRUD fin). Elle se combine bien avec les microservices : chaque service peut être hexagonal à l'intérieur. Voir [Q108](#structure-hexagonal-spring-boot-application) pour l'organisation des packages et [Q111](#migrate-existing-monolith-hexagonal-architecture) pour une migration incrémentale.

#### Q108. 🟡 Comment structurer concrètement une application Spring Boot hexagonale en packages ? {#structure-hexagonal-spring-boot-application}
**Réponse :** Une organisation courante : un package `domain` en Java pur (pas de Spring, pas d'annotations JPA)
contenant les entités et les règles métier ; un package `application` avec les classes de use case/service et
les interfaces de **ports** dont elles dépendent (`OrderRepository`, `PaymentGateway`) ; et un
package `infrastructure`/`adapter` avec les implémentations concrètes — un `@RestController`
adaptant HTTP vers un appel de use case, une implémentation JPA de `OrderRepository` annotée `@Repository`,
un listener de messages adaptant un message de queue vers un appel de use case. Le
mécanisme d'application qui garde réellement cela honnête dans le temps (pas seulement au premier jour) est un
test d'architecture.

**Exemple :**

```text
com.example.orders
├── domain          # Java pur : Order, OrderStatus, règles métier — pas de Spring, pas de JPA
├── application     # OrderService (use case) + ports : OrderRepository, PaymentGateway
└── infrastructure
    ├── web         # OrderController — adapter entrant, traduit HTTP en appel de use case
    ├── persistence # JpaOrderRepository implements OrderRepository — adapter sortant
    └── messaging   # OrderCreatedListener — adapter entrant, traduit un message de queue
```

**Pourquoi c'est un piège :** l'organisation seule n'impose rien — rien n'empêche un développeur sous
pression de deadline d'importer `jakarta.persistence.Entity` directement dans `domain.Order`
« juste cette fois », et sans une règle ArchUnit qui l'attrape en CI, cette exception unique
devient discrètement la nouvelle norme en quelques sprints.

#### Q109. 🟡 Concevez la sélection du type de paiement pour un système supportant Carte de crédit, PayPal et Bitcoin, sans que le code client sache quelle classe concrète instancier. {#design-payment-type-selection-system}
**Réponse :** Utiliser le pattern Factory : une `PaymentFactory` avec une méthode comme
`createPayment(String type)` qui décide en interne quelle sous-classe concrète de `Payment`
instancier et retourner. Le client demande simplement à la factory « l'implémentation de paiement dont il
a besoin » et reste découplé des implémentations concrètes — ajouter un quatrième type de paiement
plus tard revient à ajouter une nouvelle sous-classe de `Payment` et une branche dans la factory, sans toucher à chaque
site d'appel qui crée un paiement. Dans un contexte Spring, on l'implémente souvent de façon plus
idiomatique en injectant une `Map<String, Payment>` (ou une `List<Payment>` filtrée par une
méthode discriminante) et en laissant le component scanning de Spring la remplir à partir de chaque
implémentation de `Payment` annotée `@Component`, ce qui évite entièrement la chaîne `switch`/`if` de la factory.

**Exemple :**

```java
public interface Payment { void process(BigDecimal amount); }

@Component("CREDIT_CARD") class CreditCardPayment implements Payment { /* ... */ }
@Component("PAYPAL")      class PayPalPayment implements Payment { /* ... */ }
@Component("BITCOIN")     class BitcoinPayment implements Payment { /* ... */ }

@Service
class PaymentDispatcher {
    private final Map<String, Payment> payments; // Spring le câble automatiquement par nom de bean
    PaymentDispatcher(Map<String, Payment> payments) { this.payments = payments; }

    void pay(String type, BigDecimal amount) {
        payments.get(type).process(amount); // pas de classe factory, aucune chaîne switch/if
    }
}
```

**Pourquoi c'est un piège :** les candidats qui se jettent directement sur une `PaymentFactory` écrite à la main avec une
instruction `switch` n'ont pas tort, mais ils oublient que le conteneur Spring lui-même *est déjà* un
registre de beans nommés/typés — la réponse idiomatique Spring remplace une classe qu'il faudrait
maintenir par une `Map` que le conteneur remplit gratuitement, et un recruteur qui demande « comment feriez-vous
cela spécifiquement dans Spring » vérifie cette reconnaissance.

#### Q110. 🟡 Quand recourir au pattern Strategy avec des beans Spring plutôt qu'à un simple `if`/`switch` ? {#strategy-pattern-spring-beans-simple}
**Réponse :** Le critère au niveau du pattern (l'ensemble des branches grandit-il, et chaque branche est-elle substantielle ?) est traité dans [Design Patterns Q24](design-patterns.md#introducing-strategy-add-more-complexity).
Angle Spring : injecter `List<Strategy>` et en choisir une via un prédicat `supports()`, ou injecter `Map<String, Strategy>` indexée par nom de bean (Q109). Un nouveau comportement devient alors un nouveau `@Component`, et le dispatcher ne change jamais.

#### Q111. 🔴 Comment migreriez-vous un monolithe existant vers une architecture hexagonale de façon incrémentale, sans réécriture big-bang ? {#migrate-existing-monolith-hexagonal-architecture}
Commencer par les coutures qui existent déjà naturellement — choisir un module borné et bien compris
(souvent celui qui change le plus souvent, puisque c'est là que le bénéfice se cumule le plus vite) et définir
ses ports en premier : de quoi ce module a-t-il besoin du monde extérieur, et qu'offre-t-il ? Déplacer
sa logique métier derrière ces interfaces sans changer le comportement, compléter les implémentations
d'adapters pour ce qui existe déjà (le repository JPA existant devient la première
implémentation d'une nouvelle interface de port), et ajouter d'abord une suite de tests de caractérisation si elle
n'existe pas, afin que le refactoring ait un filet de sécurité. Répéter module par module ; l'erreur à éviter est de
tenter de définir le modèle de domaine « final » de tout le système dès le départ — c'est exactement le
genre d'effort de design up-front massif qui cale en plein milieu d'une migration et ne livre jamais. Utiliser
une règle ArchUnit dès le premier jour sur les modules *convertis* pour empêcher la régression, même si des
modules non convertis la violent encore.

**Exemple :**

```java
// Étape 1 : un test de caractérisation fige le comportement actuel avant de toucher à quoi que ce soit.
@Test void invoiceTotalsUnchanged() { assertEquals(new BigDecimal("118.00"), billing.total(sampleCart())); }

// Étape 2 : extraire un port ; le code JPA existant devient son premier adaptateur.
interface InvoiceStore { Invoice load(long id); }                 // nouveau port dans billing.application
@Repository class JpaInvoiceStore implements InvoiceStore { /* ancien code du repository, déplacé */ }

// Étape 3 : verrouiller le module converti avec ArchUnit ; les modules non convertis ne sont pas encore vérifiés.
@ArchTest static final ArchRule billingIsClean = noClasses().that().resideInAPackage("..billing.domain..")
    .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..");
```

#### Q112. 🔴 Concevez un système d'extension de type plugin dans Spring afin qu'un nouveau comportement puisse être ajouté sans modifier le code existant. {#design-plugin-style-extension-system}
Définir une interface (un port) représentant le point d'extension — par ex. `NotificationChannel` avec
`send(Notification)` et `supports(ChannelType)`. Laisser le component scanning de Spring collecter chaque
implémentation automatiquement via `List<NotificationChannel>` injectée dans un bean dispatcher,
et faire en sorte que le dispatcher sélectionne la ou les bonnes en appelant `supports()` plutôt que de coder en dur une
vérification de type. Ajouter le support de l'email, du SMS et des notifications push revient alors à ajouter trois
nouvelles classes annotées `@Component` — le code du dispatcher ne change pas, ce qui satisfait le
principe ouvert/fermé. Si les plugins doivent être réellement externes (chargés depuis des jars séparés à
l'exécution, non compilés dans l'artefact principal), le class scanning de Spring ne traversera pas proprement les
frontières de classloader — c'est le point où `ServiceLoader` ou un framework de plugins explicite
(avec sa propre stratégie de classloader par plugin) devient nécessaire à la place.

**Exemple :**

```java
interface NotificationChannel {
    boolean supports(ChannelType type);
    void send(Notification n);
}
@Component class EmailChannel implements NotificationChannel { /* supports(EMAIL) ... */ }
@Component class SmsChannel   implements NotificationChannel { /* supports(SMS)   ... */ }

@Service
class Notifier {
    private final List<NotificationChannel> channels;          // Spring injecte chaque implémentation
    Notifier(List<NotificationChannel> channels) { this.channels = channels; }

    void notify(Notification n) {
        channels.stream().filter(c -> c.supports(n.type())).forEach(c -> c.send(n));
    }
}
// Ajouter PushChannel = un nouveau @Component ; Notifier reste inchangé.
```

*Voir aussi :* [Design Patterns Q52](design-patterns.md#design-plugin-architecture-using-strategy) pour la conception Strategy + Factory + registre, indépendante du framework.

#### Q113. 🔴 Comment décidez-vous entre une préoccupation transverse basée sur l'AOP (comme `@Transactional`, `@Cacheable` ou une annotation personnalisée) et son écriture explicite dans le corps de la méthode ? {#decide-aop-based-cross-cutting}
L'AOP mérite son coût quand la préoccupation est réellement orthogonale à la logique métier et s'applique
uniformément à de nombreuses méthodes avec la même règle — transactions, cache et journalisation d'audit sont
les cas d'école car le « comment » est identique partout où ils sont utilisés et l'annotation rend
l'intention visible au site d'appel. Le coût est pourtant réel : l'AOP introduit les limitations de proxy
de Q56/Q55/Q54 (auto-invocation, méthodes private, classes `final`), rend le flux d'exécution réel
moins évident à la seule lecture du corps de la méthode, et peut surprendre un mainteneur
qui ne sait pas que l'annotation déclenche tout un aspect. Préférer le code explicite quand la préoccupation
varie sensiblement d'un cas à l'autre, quand la debuggabilité pendant un incident compte plus que
le DRY, ou quand l'équipe s'est déjà brûlée sur un piège de proxy AOP dans ce code même
— un code explicite qui dit exactement ce qu'il fait est parfois le choix le plus senior, pas le
moins sophistiqué.

**Exemple :**

```java
// Bon cas pour l'AOP : même règle partout, intention visible à l'appel.
@Cacheable("rates") BigDecimal rate(String ccy) { return client.fetch(ccy); }

// Mieux en explicite : la règle varie selon le cas et doit rester débogable en incident.
BigDecimal price(Order o) {
    var cached = cache.get(o.id());
    if (cached != null && !o.isVip()) return cached;      // les commandes VIP sont toujours recalculées
    var p = pricing.compute(o);
    if (!o.isVip()) cache.put(o.id(), p);
    return p;
}
// La forme annotée cacherait l'exception VIP dans un SpEL `condition = "!#o.vip"` que peu de gens trouveront.
```

#### Q114. 🔴 Comment utiliser les événements applicatifs dans un monolithe Spring, et quel est le piège de `@TransactionalEventListener` ? {#application-events-inside-spring-monolith}
`ApplicationEventPublisher` permet à un service d'annoncer « OrderPlaced » sans savoir qui s'y intéresse
(email, inventaire, analytics), ce qui découple les modules dans un monolithe et constitue le
tremplin naturel vers les ports hexagonaux (Q106, Q108) et, plus tard, le messaging. Un simple `@EventListener`
s'exécute *de façon synchrone, sur le thread de l'émetteur, dans sa transaction* — donc l'échec d'un
listener annule la commande, et un listener lent ralentit la requête. C'est rarement ce que l'on
veut pour des effets de bord. `@TransactionalEventListener` (phase par défaut `AFTER_COMMIT`) corrige la
première moitié : le listener ne s'exécute que si la transaction a réellement été commitée, donc aucun email de
confirmation ne part pour une commande annulée. Son piège est l'image miroir : à
`AFTER_COMMIT` la transaction d'origine est terminée, donc un listener qui écrit en base de données n'est
**pas** couvert par une transaction — `@Transactional` dessus est ignoré sauf s'il est
`REQUIRES_NEW` — et si le listener échoue, ou si la JVM meurt entre le commit et la distribution,
l'événement est **perdu**, car il ne vivait qu'en mémoire. Si l'effet de bord ne doit pas être perdu (facturation,
événement d'intégration vers un autre service), persister l'intention dans la même transaction et la livrer
séparément : le **pattern outbox** ([Messaging Q27](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve)) — ou, dans un monolithe modulaire, le registre de
publication d'événements de Spring Modulith, qui stocke les événements jusqu'à ce que leurs listeners aient terminé. Ma
règle : `@EventListener` pour les réactions dans la transaction qui doivent réussir ensemble ; 
`@TransactionalEventListener(AFTER_COMMIT)` pour les effets de bord best-effort (éviction de cache,
notifications) ; un outbox pour tout ce qui a une exigence de durabilité. Ajouter `@Async` (avec un
executor borné, Q92) si le listener est lent, en acceptant que l'ordre et le contexte de sécurité
ne soient plus garantis.

**Exemple :**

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
    @TransactionalEventListener            // phase = AFTER_COMMIT par défaut
    void on(OrderPlaced e) { /* ne s'exécute que si la commande a été validée ; perdu si la JVM meurt maintenant */ }

    @TransactionalEventListener
    @Transactional(propagation = Propagation.REQUIRES_NEW)   // nécessaire pour écrire en base depuis ici
    void audit(OrderPlaced e) { auditRepo.save(new AuditRow(e.orderId())); }
}
```

#### Q115. 🟡 Qu'est-ce que Spring Modulith, et quand le préférer aux microservices ? {#spring-modulith}
**Spring Modulith** aide à construire un **monolithe modulaire** : un seul déployable découpé en **modules** (packages de premier niveau, par ex. `orders`, `billing`, `inventory`), chacun exposant une petite API et cachant ses internes. Il **vérifie** la structure dans un test (pas de cycles, pas d'accès au package interne d'un autre module), génère des **diagrammes de documentation**, permet des **tests d'intégration par module** et offre un **registre de publication d'événements** : les événements publiés avec `ApplicationEventPublisher` sont persistés et **rejoués jusqu'à ce que le listener réussisse** (un outbox en processus). Vous obtenez des frontières claires et une voie pour extraire un module en service plus tard, sans le coût réseau, déploiement et cohérence des microservices dès le premier jour.

**Exemple :**

```java
class ModularityTests {
    @Test void verifyModules() { ApplicationModules.of(ShopApplication.class).verify(); }   // échoue sur une dépendance illégale
}

// orders publie, billing réagit : aucune dépendance directe de orders vers billing
@Service class OrderService { void place(Order o) { orders.save(o); events.publishEvent(new OrderPlaced(o.id())); } }
@Component class BillingListener { @ApplicationModuleListener void on(OrderPlaced e) { invoices.create(e.orderId()); } }
```

**Pourquoi c'est un piège :** un « monolithe modulaire » sans test de vérification se dégrade en pelote en quelques mois ; et choisir des microservices pour une équipe de 6 avec une seule base crée des problèmes distribués sans le bénéfice de scaling indépendant. Voir aussi [Q111](#migrate-existing-monolith-hexagonal-architecture).

#### Q116. 🔴 Comment concevriez-vous la multi-tenancy dans une application Spring Boot / JPA, et quels sont les pièges ? {#design-multi-tenancy-spring-boot}
Il existe trois modèles d'isolation, et le choix est une décision métier avant d'être technique.
**Database-per-tenant** offre l'isolation la plus forte, la sauvegarde/restauration par tenant et le
contrôle des voisins bruyants, mais coûte un pool de connexions par tenant et une charge opérationnelle qui
croît linéairement (des centaines de tenants = des centaines de pools et de migrations à exécuter). **Schema-per-tenant**
(schémas PostgreSQL) partage le serveur mais isole quand même les données et permet un `SET search_path`
par connexion ; c'est un bon compromis jusqu'à ce que le nombre de tenants atteigne les milliers
et que les migrations de schémas deviennent le goulot d'étranglement. **Schéma partagé avec un discriminant `tenant_id`**
est le moins cher et passe à l'échelle pour de nombreux petits tenants, mais l'isolation n'est aussi forte que le
`WHERE tenant_id = ?` de chaque requête — un filtre oublié est une fuite de données inter-tenants — donc l'appuyer
sur une protection au niveau de la base : la **row-level security** de PostgreSQL avec le tenant positionné par
transaction, et le `@TenantId` d'Hibernate (6.x) ou un filtre pour que le code applicatif ne puisse pas l'oublier.
Dans Spring la plomberie est la même pour les deux premiers : résoudre le tenant tôt (un filtre servlet
lisant un claim JWT ou un sous-domaine), le stocker dans un holder à portée requête, et utiliser un
`AbstractRoutingDataSource` ou le `CurrentTenantIdentifierResolver` + le
`MultiTenantConnectionProvider` d'Hibernate pour choisir la connexion. Les pièges : (1) **la propagation du contexte** —
le tenant vit dans un `ThreadLocal`, donc `@Async`, les jobs planifiés et les consommateurs de messages le perdent
exactement comme le `SecurityContext` (Q93) ; un job en arrière-plan doit positionner le tenant explicitement et le nettoyer
dans un `finally`. (2) **Les caches** — les clés `@Cacheable` doivent inclure l'id du tenant sinon le tenant A lit
la valeur en cache du tenant B (voir Q60 pour le piège apparenté de l'objet en cache). (3) **Le dimensionnement des pools** avec
des pools par tenant. (4) **Les migrations** doivent être exécutées sur tous les schémas/bases et être rejouables
(Flyway par tenant, [Persistence Q63](persistence-sql-postgres.md#safe-process-schema-migration-production)). (5) **Les tests** : un test automatisé qui demande la même
ressource en tant que deux tenants et vérifie l'isolation est le seul filet de régression fiable. Je commencerais
par le design schéma partagé + RLS sauf si un contrat client exige une isolation physique, et
je garderais le résolveur de tenant derrière une seule interface afin qu'un gros client puisse plus tard être déplacé vers sa propre
base sans toucher au code métier.

**Exemple :**

```java
// Schéma partagé + discriminant Hibernate 6 : tenant_id est ajouté automatiquement à chaque requête/insert.
@Entity class Invoice {
    @Id Long id;
    @TenantId String tenantId;
}
@Component class TenantResolver implements CurrentTenantIdentifierResolver<String> {
    public String resolveCurrentTenantIdentifier() { return TenantContext.get(); }   // holder ThreadLocal
    public boolean validateExistingCurrentSessions() { return true; }
}
// Job en arrière-plan : positionner et TOUJOURS nettoyer le tenant.
TenantContext.set(tenantId);
try { job.run(); } finally { TenantContext.clear(); }
```

```sql
-- Défense en profondeur (row-level security PostgreSQL), tenant positionné par transaction :
ALTER TABLE invoice ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoice USING (tenant_id = current_setting('app.tenant'));
-- par transaction : SELECT set_config('app.tenant', 'acme', true);
```

## Partie 9. Exploiter Spring Boot en production

Observer, packager et faire tourner le service.

### Observabilité, packaging et exécution

#### Q117. 🟡 Quels endpoints Actuator comptent en production, et lesquels faut-il faire attention à exposer ? {#actuator-endpoints-matter-production-careful}
**Réponse :** `/actuator/health` (liveness/readiness pour les orchestrateurs), `/actuator/metrics`
(alimente Prometheus/le monitoring), `/actuator/info` (métadonnées de build/version), `/actuator/loggers`
(change les niveaux de log à chaud sans redéploiement — précieux en plein incident), `/actuator/prometheus` si
le registre de métriques est configuré pour cela. Le piège : plusieurs endpoints (`/actuator/env`,
`/actuator/beans`, `/actuator/heapdump`, `/actuator/mappings`) exposent la configuration interne,
les variables d'environnement (pouvant inclure des secrets) et la structure de l'application — ils ne devraient
jamais être exposés sans authentification sur un réseau public, et la plupart des équipes restreignent Actuator à un
port réservé à l'interne ou le placent entièrement derrière Spring Security.

**Exemple :**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, loggers
        # volontairement NON inclus : env, beans, heapdump, mappings, shutdown
  endpoint:
    health:
      show-details: when-authorized
```

**Pourquoi c'est un piège :** le starter Actuator par défaut de Spring Boot n'exposait historiquement que
`health` et `info` en HTTP, ce qui pousse les équipes à croire que « les défauts sont sûrs » — mais dès
que quelqu'un ajoute `include: "*"` par commodité pendant le debug (et oublie de le retirer),
`/actuator/env` peut divulguer des mots de passe de base de données et des clés d'API directement sur Internet.

#### Q118. 🟡 Comment instrumenter un service Spring Boot avec Micrometer, et quel est le piège de la cardinalité ? {#instrument-spring-boot-service-micrometer}
**Réponse :** Spring Boot Actuator auto-configure **Micrometer** : temps des serveurs et clients HTTP, métriques JVM,
pools, caches et Kafka, exportées vers Prometheus, Datadog ou OTLP. Ajoutez des métriques métier avec `Counter`,
`Timer` et `DistributionSummary` (ou `@Timed`/`@Counted`), et utilisez l'**Observation API** (`@Observed`,
`ObservationRegistry`) pour produire une métrique **et** un span de trace depuis un seul point d'instrumentation ;
Micrometer Tracing propage les trace ids dans les logs. Chaque **combinaison distincte de tags est une série
temporelle à part**, donc les tags doivent avoir des valeurs bornées : statut, méthode, *template* d'URI, niveau de
tenant. N'utilisez jamais d'identifiants utilisateur ou de commande, d'URLs brutes ou de messages d'exception comme
tags. Utilisez des histogrammes ou des buckets SLO pour des percentiles de latence agrégeables entre instances.

**Exemple :**

```java
Counter.builder("orders.created")
       .tag("channel", order.channel().name())        // ✅ peu de valeurs
       // .tag("customerId", id)                      // ⛔ une série par client
       .register(registry).increment();

Timer.builder("payment.authorize").publishPercentileHistogram().register(registry)
     .record(() -> gateway.authorize(request));
```

**Pourquoi c'est un piège :** un seul tag à forte cardinalité peut créer des millions de séries, faire tomber le backend
de métriques ou multiplier sa facture, et cela apparaît généralement des semaines après le déploiement, quand le trafic
grandit.

#### Q119. 🟡 Comment tracer une requête à travers plusieurs services avec Micrometer Tracing ? {#micrometer-tracing-distributed}
Une **trace** est une requête utilisateur ; elle est composée de **spans** (un par appel de service ou requête BD) qui partagent un **trace id**. **Micrometer Tracing** (qui remplace Spring Cloud Sleuth dans Boot 3) crée automatiquement des spans pour HTTP serveur/client, messagerie et JDBC, **propage le trace id** dans les en-têtes (W3C `traceparent`) et exporte vers **OpenTelemetry** / Zipkin / Tempo. Le trace id va aussi dans le MDC des logs, ce qui permet de chercher dans les logs de tous les services pour une requête. Mise en place : `micrometer-tracing-bridge-otel` + un exporteur OTLP, `management.tracing.sampling.probability` (1.0 en dev, 0.05–0.1 en prod).

**Exemple :**

```yaml
management:
  tracing.sampling.probability: 0.1
  otlp.tracing.endpoint: http://otel-collector:4318/v1/traces
logging.pattern.correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

```java
// Utilisez le BEAN RestClient.Builder / WebClient.Builder pour que l'en-tête de trace soit ajouté automatiquement :
@Bean RestClient restClient(RestClient.Builder builder) { return builder.build(); }   // pas RestClient.create()
```

**Pourquoi c'est un piège :** `new RestTemplate()` ou `RestClient.create()` contourne le builder instrumenté, donc la trace s'arrête à ce saut ; et un échantillonnage à 100 % en production coûte cher en argent et en CPU. Voir [S15](#bug-spans-multiple-microservices-unclear) et [Observabilité](observability.md).

#### Q120. 🟡 Comment packager une appli Spring Boot dans une image Docker et l'arrêter proprement ? {#docker-image-buildpacks-graceful-shutdown}
Trois options : (1) **Cloud Native Buildpacks** : `./mvnw spring-boot:build-image` construit une image optimisée, en couches, non-root, sans Dockerfile. (2) Un **Dockerfile** avec un jar en couches (`java -Djarmode=tools extract --layers`) pour que les dépendances restent dans une couche en cache et que seules vos classes changent à chaque build. (3) **Jib** (sans démon Docker). À l'exécution : image de base JRE, utilisateur **non-root**, taille du heap déduite de la limite du conteneur (`-XX:MaxRAMPercentage=75`), et **arrêt gracieux** activé pour qu'un déploiement progressif ne coupe pas les requêtes en cours.

**Exemple :**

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
spring.lifecycle.timeout-per-shutdown-phase: 25s     # < terminationGracePeriodSeconds (30s sur K8s)
management.endpoint.health.probes.enabled: true      # /actuator/health/liveness et /readiness
```

**Pourquoi c'est un piège :** une JVM qui dimensionne son heap sur la mémoire de l'**hôte** est tuée par OOM à la limite du conteneur ; et l'absence de `preStop`/gestion de readiness envoie encore du trafic à un pod en cours d'arrêt ([S16](#deployment-causes-burst-failed-requests)).

#### Q121. 🟡 Qu'apporte GraalVM native image à Spring Boot, et à quel prix ? {#graalvm-native-image-spring}
Spring Boot 3 peut compiler l'appli **en avance de phase** en exécutable natif (`./mvnw -Pnative native:compile` ou buildpacks avec `BP_NATIVE_IMAGE=true`). Gains : **démarrage en dizaines de millisecondes**, **faible mémoire** : adapté au serverless, au scale-to-zero et aux petits pods. Coûts : **build long** (minutes, beaucoup de RAM), un modèle **monde clos** (réflexion, proxies, ressources connus à la compilation ; le moteur AOT de Spring génère les hints, les bibliothèques sans hints cassent), pas de chargement dynamique de classes, un **débit de pointe** inférieur à un JIT chauffé, un débogage plus dur. Alternatives moins douloureuses : **CDS/AppCDS** et **Project CRaC** pour un démarrage JVM plus rapide, **initialisation paresseuse**, réduction des dépendances.

**Exemple :**

```java
@RegisterReflectionForBinding(LegacyDto.class)   // informer le compilateur AOT d'une réflexion qu'il ne voit pas
@SpringBootApplication class App {}
```

**Pourquoi c'est un piège :** choisir le natif « parce que c'est plus rapide » pour un service longue durée en régime établi où le JIT donne un meilleur débit ; et découvrir à l'exécution (pas à la compilation) qu'une bibliothèque lourde en réflexion échoue : lancez la suite de tests **contre le binaire natif** en CI. Lié : [S13](#application-startup-time-has-crept).

#### Q122. 🟡 Qu'est-ce qui change avec les threads virtuels (`spring.threads.virtual.enabled`) dans Spring Boot ? {#virtual-threads-spring-boot}
Les **threads virtuels** de Java 21 sont des threads légers gérés par la JVM : un thread virtuel bloqué (attente JDBC, HTTP) libère son thread OS porteur. Dans Boot 3.2+, `spring.threads.virtual.enabled=true` fait utiliser Tomcat, `@Async`, `@Scheduled` et d'autres avec eux : vous gardez le **code MVC bloquant simple** et gérez quand même des milliers de requêtes concurrentes, ce qui retire l'essentiel de la raison d'aller vers le réactif. Limites restantes : le **pool de base de données** (un pool Hikari de 10 connexions n'autorise que 10 requêtes concurrentes), la capacité des services aval, le **pinning** (un appel bloquant dans un `synchronized` épingle le porteur en Java 21 : utilisez `ReentrantLock` ; corrigé dans la plupart des cas en Java 24), et le code très dépendant de `ThreadLocal`. Détails : [Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux).

**Exemple :**

```yaml
spring.threads.virtual.enabled: true     # une ligne : Tomcat utilise un thread virtuel par requête
spring.datasource.hikari.maximum-pool-size: 30   # c'est désormais CETTE limite qui plafonne la concurrence réelle
```

**Pourquoi c'est un piège :** « les threads virtuels rendent tout plus rapide » : ils améliorent la **concurrence de l'attente**, pas le travail CPU ; une concurrence non bornée peut maintenant submerger la base ou l'API d'un partenaire, gardez donc des **bulkheads / rate limits** devant les ressources rares.

## 🎯 Scénarios réels

### S1. Un service fonctionne parfaitement en développement local mais échoue immédiatement après le déploiement {#service-perfectly-local-development-but}
- **Symptômes :** Tous les tests locaux et de CI passent ; le même jar échoue au démarrage, ou démarre mais plante à la
  première requête, une fois déployé dans un vrai environnement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Comparer d'abord la configuration, pas le code — vérifier le profil actif
  (`spring.profiles.active`), les variables d'environnement, et quel `application-{profile}.yml`
  est réellement chargé dans cet environnement (l'ordre de précédence de Q21). Vérifier les
  ressources spécifiques à l'environnement supposées exister (une base de données, un fichier de secrets, un chemin réseau)
  et qui ne sont tout simplement pas accessibles depuis l'environnement déployé comme elles le sont depuis la machine
  d'un développeur.
- **Exemple :**

  ```yaml
  # application.yml, versionné dans le repo — un profil "dev" pointant vers une BD en mémoire.
  spring:
    profiles:
      active: dev
  ---
  spring:
    config:
      activate:
        on-profile: dev
    datasource:
      url: jdbc:h2:mem:testdb   # correct pour le dev local, et silencieusement toujours actif si
                                 # SPRING_PROFILES_ACTIVE=prod n'est jamais positionné au déploiement
  ```

- **Résolution :** Une fois la config réellement manquante/différente ou la dépendance inaccessible
  identifiée, corriger le manque précis — généralement une variable d'environnement manquante, une
  chaîne de connexion non résolue, ou une politique de firewall/réseau bloquant un appel qui fonctionnait en local.
- **Prévention :** Garder les environnements aussi proches de l'identique que possible (même runtime
  conteneurisé en local et en production via Docker, cf. [Full Stack & DevOps](fullstack-devops-k8s.md)), et échouer vite et bruyamment au
  démarrage (un health check ou un contrôle de cohérence `@PostConstruct`) plutôt qu'à la première requête
  côté utilisateur.

</details>

### S2. Une API REST est lente, mais seulement en production — le même endpoint est rapide en local et en staging {#rest-api-slow-but-only}
- **Symptômes :** La latence p99 en production est bien pire qu'en staging pour un endpoint dont la logique
  n'a pas changé, et elle n'est pas constamment lente — elle varie.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** La production a un volume de données et une concurrence que le staging n'a pas — vérifier si le
  chemin lent implique une requête de base de données dont le plan d'exécution se dégrade avec la taille réelle des données (index
  manquant qui n'importait pas sur un petit jeu de données de staging), ou s'il s'agit de contention (Q7, [Java S16](java-core-jvm.md#throughput-flattens-under-high-concurrency)) reproductible uniquement sous la charge concurrente réelle de la production.
  Le tracing distribué (S15) ou le flame graph d'un outil APM localisera généralement directement
  le span lent.
- **Exemple :**

  ```sql
  -- Rapide en staging (10k lignes) — un full scan y est invisible à cette taille.
  select * from orders where customer_id = ?;

  -- Même requête en production (50M lignes) : explain confirme un sequential scan,
  -- car customer_id n'a jamais été indexé.
  -- Seq Scan on orders (cost=0.00..812345.00 rows=1 width=128)

  create index idx_orders_customer_id on orders(customer_id); -- la vraie correction
  ```

- **Résolution :** Ajouter l'index manquant, corriger la requête N+1 (Q46), ou traiter le point de
  contention précis une fois identifié depuis la trace — résister à l'envie de deviner et d'optimiser
  quelque chose que la trace n'a pas réellement incriminé.
- **Prévention :** Faire des tests de charge avec un volume de données à l'échelle de la production avant de livrer un nouveau chemin de requête,
  et garder le tracing distribué activé par défaut en production pour que ce diagnostic prenne des minutes,
  pas une enquête de plusieurs jours.

</details>

### S3. Les changements dans `application.properties` ne semblent pas pris en compte après une mise à jour de config {#changes-application-properties-don-seem}
- **Symptômes :** Une valeur de configuration a été changée et redéployée, mais l'application en cours d'exécution
  se comporte toujours selon l'ancienne valeur.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier l'ordre de précédence (Q21) — une source de priorité supérieure (une variable d'environnement
  définie sur le conteneur, un argument de ligne de commande figé dans le script de démarrage) peut
  écraser le fichier qui a été édité. Vérifier aussi si le *mauvais profil* est actif, de sorte que le
  fichier édité n'est même pas celui qui est chargé, ou si le déploiement a réellement livré la nouvelle
  config (une image de conteneur périmée, une config figée au build plutôt que montée à
  l'exécution).
- **Exemple :**

  ```bash
  # application.properties a été édité et redéployé :
  # app.timeout=9000

  # ...mais l'environnement propre du conteneur définit toujours l'ancienne valeur, qui l'emporte :
  $ env | grep APP_TIMEOUT
  APP_TIMEOUT=3000   # une variable d'env de l'OS bat toujours le fichier properties (Q21)
  ```

- **Résolution :** Une fois la source réellement active identifiée, éditer celle-là — ou, si l'objectif
  de conception est « la config doit toujours venir de ce seul fichier », supprimer la surcharge de priorité supérieure
  à l'origine du conflit.
- **Prévention :** Journaliser le profil actif et un résumé des valeurs de config clés au démarrage, et
  standardiser sur une seule source de vérité claire par environnement (par ex. « les variables d'env du conteneur gagnent toujours,
  et c'est le seul endroit où les secrets/valeurs propres à l'environnement sont définis ») pour que cette ambiguïté ne
  se reproduise pas.

</details>

### S4. Un service Spring Boot plante ou ne répond plus sous forte charge {#spring-boot-service-crashes-becomes}
- **Symptômes :** Le service gère bien la charge normale mais plante, redémarre ou cesse totalement de répondre
  dès que le trafic franchit un certain seuil.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Distinguer l'épuisement de ressources (heap — [Java S1](java-core-jvm.md#production-service-throws-outofmemoryerror-java) ; pool de threads —   [Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread), S7 ci-dessous ; pool de connexions — S7 ci-dessous) d'un vrai bug qui ne se déclenche
  que sous concurrence (une race condition, le piège de l'état mutable du singleton de Q7). Les métriques et un
  thread dump pris *pendant* l'incident (pas après le redémarrage, qui fait perdre les preuves) permettent de distinguer
  cela rapidement.
- **Exemple :**

  ```text
  "http-nio-8080-exec-142" #142 waiting for monitor entry
     java.lang.Thread.State: BLOCKED (on object monitor)
     at com.example.ReportService.generate(ReportService.java:22)
     - waiting to lock <0x000000076ab62208> (a com.example.ReportService)
  # 140+ threads de requête BLOCKED sur le monitor du même singleton — le piège du champ mutable de Q7
  # qui se transforme en blocage complet du traitement des requêtes sous une vraie concurrence.
  ```

- **Résolution :** Dépend entièrement de la ressource épuisée — augmenter le pool/
  heap/nombre d'instances concerné, ou corriger le bug de concurrence si c'est ce que montre réellement un thread dump.
- **Prévention :** Faire des tests de charge pour trouver le vrai point de rupture avant que le trafic de production ne le trouve,
  et placer des circuit breakers (Q98) et du rate limiting devant le service pour qu'un pic de trafic
  se dégrade proprement au lieu de planter net.

</details>

### S5. L'application context échoue au démarrage avec une erreur « no unique bean » ou de conflit de beans {#application-context-fails-start-unique}
- **Symptômes :** Le démarrage échoue avec `NoUniqueBeanDefinitionException` ou similaire, généralement juste
  après l'ajout d'une seconde implémentation d'une interface qui n'en avait qu'une seule auparavant.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Spring ne peut pas décider quel bean injecter quand plus d'un candidat correspond
  au type d'un point d'injection sans qualification supplémentaire — c'est un signal de conception, pas seulement un
  bug de câblage, puisque cela signifie que le code a été écrit en supposant qu'il n'y aurait jamais qu'une
  seule implémentation.
- **Exemple :**

  ```text
  Parameter 0 of constructor in com.example.OrderController required a single bean,
  but 2 were found:
      - creditCardPayment
      - payPalPayment
  ```

  ```java
  // Correction : être explicite sur l'intention plutôt que de laisser l'ambiguïté.
  @Primary
  @Component class CreditCardPayment implements Payment { }

  // ou, si le consommateur veut réellement toutes les implémentations (le pattern Strategy de Q110) :
  OrderController(List<Payment> payments) { ... }
  ```

- **Résolution :** Si l'une doit réellement être la valeur par défaut, la marquer `@Primary`. Si le consommateur
  a besoin d'une *précise*, utiliser `@Qualifier("beanName")`. Si le consommateur veut en fait *toutes*
  les implémentations, changer le point d'injection du type interface vers `List<Interface>` au lieu de
  lutter contre l'ambiguïté.
- **Prévention :** Quand on ajoute une seconde implémentation d'une interface existante, vérifier immédiatement
  chaque point d'injection de cette interface et décider délibérément (primary, qualifié, ou
  collecté en liste) plutôt que de laisser l'erreur du compilateur/conteneur imposer une correction précipitée.

</details>

### S6. Un endpoint d'API renvoie par intermittence `401 Unauthorized` pour des requêtes qui devraient être authentifiées {#api-endpoint-intermittently-returns-401}
- **Symptômes :** Le même client, avec les mêmes credentials, obtient parfois une réponse réussie et
  parfois un `401`, sans schéma évident du côté client.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Causes courantes dans un contexte Spring Security : l'expiration du token en course avec le
  timing de la requête (un token qui expire en cours de session, surtout des JWT à courte durée de vie sans gestion correcte du
  refresh) ; le contexte de sécurité qui ne se propage pas à travers une frontière async (le scénario `@Async`
  de Q93, si l'endpoint fait du travail async avant le contrôle de sécurité) ; ou un
  déploiement avec load balancer où l'authentification par session n'est en fait pas partagée/sticky entre les instances, si bien qu'une requête
  atterrissant sur une autre instance que celle qui l'a authentifiée apparaît comme non authentifiée.
- **Exemple :**

  ```java
  @Async
  public void enforceAndAudit(String userId) {
      // SecurityContextHolder est vide sur ce thread (Q93) — un contrôle d'autorisation
      // placé ici échoue de façon imprévisible, uniquement sur les requêtes qui passent par ce chemin.
      if (SecurityContextHolder.getContext().getAuthentication() == null) {
          throw new AccessDeniedException("no security context on async thread");
      }
  }
  ```

- **Résolution :** Corriger la logique de refresh du token et les marges d'expiration pour la première cause ; appliquer
  `DelegatingSecurityContextAsyncTaskExecutor` pour la deuxième ; passer à une authentification stateless
  (basée sur JWT, pas sur session) ou à un stockage de session partagé pour la troisième.
- **Prévention :** Privilégier l'authentification stateless pour les services mis à l'échelle horizontalement, précisément
  pour éviter la classe de bugs liés aux sticky sessions, et ajouter des tests explicites du comportement d'authentification à travers
  les chemins de code async.

</details>

### S7. Les requêtes commencent à échouer avec des erreurs d'épuisement du pool de connexions à la base de données sous charge modérée {#requests-start-failing-database-connection}
- **Symptômes :** Des erreurs comme « connection is not available, request timed out » venant du pool de
  connexions (HikariCP par défaut), corrélées à des périodes de volume de requêtes supérieur à la normale mais
  pas extrême.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier si des connexions sont retenues plus longtemps que nécessaire — une cause courante est une
  méthode `@Transactional` qui fait un travail lent non lié à la base (un appel d'API externe) *à l'intérieur* de la
  frontière transactionnelle, retenant une connexion pendant toute son attente sur quelque chose sans rapport.
  Vérifier aussi la taille du pool par rapport à la demande concurrente réelle, et chercher des connexions
  fuitées (une `Connection` gérée manuellement non fermée dans un `finally`/try-with-resources sur
  un chemin d'exception).
- **Exemple :**

  ```java
  @Transactional
  public void placeOrder(Order order) {
      repository.save(order);          // connexion BD acquise pour la transaction
      shippingClient.notify(order);    // appel HTTP externe lent — la connexion reste
                                        // réservée pendant toute sa durée, sans raison
  }

  // Correction : déplacer l'appel externe hors de la frontière transactionnelle.
  public void placeOrder(Order order) {
      saveOrder(order);                // transaction courte — connexion libérée rapidement
      shippingClient.notify(order);    // aucune connexion BD retenue pendant l'attente réseau
  }
  @Transactional
  void saveOrder(Order order) { repository.save(order); }
  ```

- **Résolution :** Déplacer le travail non lié à la base hors de la frontière transactionnelle pour que les connexions ne soient retenues
  que le temps réellement nécessaire, corriger toute fuite de connexion, et dimensionner le pool délibérément (pas
  simplement au plus grand nombre qui « semble sûr ») par rapport à la demande concurrente mesurée.
- **Prévention :** Garder les méthodes `@Transactional` centrées uniquement sur le travail de base de données, et surveiller
  les métriques active/idle/pending du pool de connexions pour que l'épuisement soit visible comme une tendance avant qu'il
  ne devienne une panne.

*Voir aussi :* [Persistence Q75](persistence-sql-postgres.md#size-hikaricp-connection-pool-common) (dimensionnement du pool) et [Persistence S4](persistence-sql-postgres.md#requests-fail-database-own-too) (la limite de connexions de la base elle-même).

</details>

### S8. Les appels vers un microservice aval échouent occasionnellement, et ces échecs se propagent en cascade jusqu'à faire tomber des parties sans rapport du système {#calls-downstream-microservice-occasionally-fail}
- **Symptômes :** Une dépendance aval devient lente ou instable, et peu après, des fonctionnalités en apparence
  sans rapport dans le service appelant commencent aussi à échouer ou à expirer.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est le schéma classique de défaillance en cascade — les appelants se bloquent en attendant la
  dépendance lente, épuisant un pool de threads partagé ([Java Q76](java-core-jvm.md#using-executorservice-creating-raw-thread)) dont dépendent aussi d'autres chemins de requête
  sains, si bien que la lenteur d'une dépendance fait tomber la capacité de tout le reste.
- **Exemple :**

  ```java
  // Aucun timeout configuré du tout — un aval bloqué peut bloquer ce thread indéfiniment.
  public Inventory checkInventory(String sku) {
      return restTemplate.getForObject("/inventory/" + sku, Inventory.class);
  }

  // Correction : un timeout explicite plus un circuit breaker (Q98), pour qu'une dépendance instable
  // échoue vite au lieu d'épuiser le pool de threads partagé de traitement des requêtes.
  RestTemplate client = restTemplateBuilder
      .setConnectTimeout(Duration.ofSeconds(2))
      .setReadTimeout(Duration.ofSeconds(2))
      .build();
  ```

- **Résolution :** Ajouter un circuit breaker (Q98) autour de l'appel précis pour que les échecs y soient
  rapides au lieu d'empiler des threads, ajouter un timeout raisonnable (ne jamais appeler un service aval sans
  aucun timeout), ajouter un retry avec backoff spécifiquement pour les échecs transitoires (pas pour chaque
  échec sans discernement — réessayer un service réellement en panne ne fait qu'ajouter de la charge), et
  isoler le pool de threads utilisé pour cet appel du pool servant les requêtes sans rapport (pattern
  bulkhead) pour que son épuisement ne puisse pas affamer tout le reste.
- **Prévention :** Traiter « que se passe-t-il quand cet appel aval est lent ou en panne » comme une question de
  conception obligatoire pour chaque nouvel appel externe, pas comme une réflexion après coup une fois qu'il cause un incident.

</details>

### S9. Des utilisateurs signalent un comportement ancien/périmé pendant un certain temps après le déploiement d'une nouvelle version {#users-report-seeing-old-stale}
- **Symptômes :** Un correctif de bug ou un changement de fonctionnalité est déployé, mais certains utilisateurs signalent que l'ancien comportement
  persiste pendant des minutes à des heures ensuite.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Distinguer un déploiement progressif (rolling) où anciennes et nouvelles instances servent brièvement le trafic
  simultanément (attendu, temporaire et généralement sans conséquence) d'une véritable couche de cache (CDN,
  en-têtes de cache HTTP, un cache applicatif comme `@Cacheable`) qui sert encore des réponses d'avant le déploiement
  bien après la fin du rollout.
- **Exemple :**

  ```java
  @Cacheable("pricingRules")
  public PricingRule getRule(String sku) { return repository.findRule(sku); }
  // Un correctif de la logique de tarification a été déployé, mais ce cache n'a pas de TTL et rien
  // ne l'évince au déploiement — il continue de servir l'ancien PricingRule pendant des heures.

  // Correction : évincer explicitement chaque fois que la règle sous-jacente change.
  @CacheEvict(value = "pricingRules", allEntries = true)
  public void onPricingRulesChanged() { }
  ```

- **Résolution :** Pour le chevauchement d'un rolling deploy, c'est souvent attendu et cela se résout tout seul — confirmer
  que le rollout est réellement terminé. Pour un problème de cache, soit invalider les clés de cache concernées
  au déploiement, raccourcir le TTL des données qui changent avec les releases, soit ajouter un mécanisme de
  cache-busting (URL versionnées/ETags) lié à la version déployée.
- **Prévention :** Documenter le temps de propagation attendu de chaque couche de cache de la stack pour que « est-ce
  vraiment un bug » ait une réponse rapide, et préférer des TTL courts plus une invalidation explicite à de
  longs TTL pour tout ce qui change avec les déploiements.

</details>

### S10. Un scanner de secrets (ou une revue de sécurité) signale des credentials de base de données commités dans `application.properties` {#secrets-scanner-security-review-flags}
- **Symptômes :** Des mots de passe de base de données, des clés d'API ou d'autres secrets sont trouvés en clair dans un
  fichier properties/YAML versionné.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est un constat simple mais urgent — quiconque a accès au dépôt
  (y compris, pour un dépôt public, tout Internet, plus toute personne l'ayant jamais cloné, puisque l'historique
  git conserve le contenu supprimé) possède le credential.
- **Exemple :**

  ```properties
  # application.properties — commité dans le repo, visible dans chaque clone et chaque
  # commit passé même après avoir été « retiré » de la dernière révision.
  spring.datasource.password=Sup3rSecret!
  ```

  ```bash
  # Faire une rotation immédiatement, puis le sortir entièrement du contrôle de version.
  export SPRING_DATASOURCE_PASSWORD=$(vault kv get -field=password secret/db)
  ```

- **Résolution :** Faire tourner (rotation) immédiatement le credential exposé — le retirer du fichier actuel
  ne suffit pas, puisqu'il reste dans l'historique git. Déplacer les secrets vers des variables d'environnement
  injectées au déploiement, ou vers un gestionnaire de secrets dédié (Vault, AWS Secrets Manager, ou le
  mécanisme de secrets natif de l'orchestrateur), référencés depuis la configuration plutôt qu'embarqués dans
  celle-ci. Nettoyer l'historique git si l'exposition est assez grave pour le justifier (le coordonner
  soigneusement — réécrire l'historique affecte chaque clone).
- **Prévention :** Ajouter un scanner de secrets en pre-commit ou en CI pour que cela ne puisse pas être mergé,
  et traiter « les secrets ne vivent jamais dans le contrôle de version, point final » comme une règle non négociable appliquée
  par des outils, pas seulement par la discipline de la code review.

</details>

### S11. Une méthode `@Transactional` échoue en cours de route — que deviennent réellement les changements déjà effectués ? {#transactional-method-fails-partway-happens}
- **Symptômes :** Une opération en plusieurs étapes dans une transaction (mise à jour de A, puis mise à jour de B, puis B
  échoue) — la question est dans quel état la base de données se retrouve.
- **Diagnostic/explication :** Par défaut, Spring annule *toute* la transaction sur une
  exception unchecked (toute `RuntimeException`) — aucun des changements ne persiste, y compris la
  mise à jour de A réussie plus tôt, car tout le bloc est atomique. Point crucial, Spring n'annule
  **pas** par défaut sur une exception *checked* — cela demande de configurer explicitement
  `@Transactional(rollbackFor = Exception.class)` ou le type checked précis, ce qui est un piège courant
  et dangereux : une équipe suppose que toute exception annule la transaction, puis un chemin d'exception checked
  commite silencieusement une opération à moitié terminée.
- **Exemple :**

  ```java
  @Transactional
  public void transfer(Account from, Account to, BigDecimal amount)
          throws InsufficientFundsException {
      from.debit(amount);
      to.credit(amount);
      if (from.getBalance().signum() < 0) {
          throw new InsufficientFundsException(); // une exception CHECKED
          // Par défaut ceci N'annule PAS — le débit ci-dessus est commité silencieusement,
          // laissant `from` à découvert sans aucune trace correspondante du pourquoi.
      }
  }

  // Correction : être explicite sur les exceptions qui doivent déclencher un rollback.
  @Transactional(rollbackFor = InsufficientFundsException.class)
  public void transfer(...) throws InsufficientFundsException { /* ... */ }
  ```

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Résolution :** Auditer chaque frontière `@Transactional` pouvant lever une exception checked et
  confirmer explicitement que le comportement de rollback correspond à l'intention, plutôt que de s'appuyer sur le défaut
  réservé aux exceptions unchecked.
- **Prévention :** Mettre par défaut `rollbackFor = Exception.class` sur les nouvelles méthodes transactionnelles sauf
  s'il existe une raison précise et documentée pour qu'une exception checked commite quand même — le
  défaut réservé aux unchecked est un piège qu'il vaut mieux surcharger délibérément à chaque fois.

</details>

### S12. Pendant un incident, la sortie de logs attendue est absente ou incomplète en production {#during-incident-expected-log-output}
- **Symptômes :** Une équipe qui enquête sur un incident constate que les lignes de log précises dont elle a besoin
  (ou même aucun log, sur une fenêtre de temps) ne sont tout simplement pas présentes dans le système d'agrégation de logs.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier d'abord le niveau de log configuré dans cet environnement — une cause courante est
  une production tournant en `WARN` ou `ERROR` alors que le détail de diagnostic manquant était journalisé en
  `DEBUG`/`INFO` et n'a jamais été émis. Vérifier aussi les échecs d'acheminement des logs (l'application journalisait bien
  en local, mais le shipper/agent qui transmet les logs à l'agrégateur était lui-même en panne ou saturé) et
  les appenders de logging asynchrones qui peuvent perdre ou retarder des messages sous charge.
- **Exemple :**

  ```yaml
  # config de logging de production — le détail dont l'incident a besoin n'a jamais été émis du tout.
  logging:
    level:
      root: WARN
  ```

  ```bash
  # Monter le logger concerné à chaud, sans redéploiement, pour capturer la prochaine occurrence :
  curl -X POST localhost:8080/actuator/loggers/com.example.orders \
    -H 'Content-Type: application/json' -d '{"configuredLevel": "DEBUG"}'
  ```

- **Résolution :** Utiliser `/actuator/loggers` (Q117) pour passer le logger concerné en `DEBUG` à chaud,
  sans redéploiement, afin de capturer le détail de l'occurrence *suivante* si celle-ci est déjà manquée ;
  corriger le pipeline d'acheminement des logs si c'est là le vrai manque.
- **Prévention :** Mettre `INFO` par défaut en production (pas `WARN`) pour tout ce qui pourrait compter
  pendant un incident, et surveiller le pipeline de logs lui-même (retard d'acheminement, taux de perte) comme sa propre
  métrique de santé — « les logs existent en local mais ne sont jamais arrivés » est sinon invisible jusqu'à ce qu'on en ait
  besoin.

</details>

### S13. Le temps de démarrage de l'application a considérablement augmenté, ralentissant les déploiements et l'autoscaling {#application-startup-time-has-crept}
- **Symptômes :** Un service qui démarrait en quelques secondes prend maintenant 30+ secondes, ce qui
  compte directement pour les déploiements progressifs et pour la réactivité de l'autoscaling lors d'un pic
  de trafic.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Spring Boot expose un rapport de démarrage (`spring.application.admin.enabled` /
  le rapport d'auto-configuration, ou simplement les logs de démarrage horodatés) montrant quelles
  classes d'auto-configuration et quels beans ont mis le plus de temps à s'initialiser — généralement le vrai
  coupable est un component scanning sur un package inutilement large, un bean eager (non lazy)
  faisant de l'I/O lente au démarrage (préchauffer un cache, pinger chaque dépendance aval), ou simplement des
  dépendances accumulées qui ont entraîné une auto-configuration que personne n'utilise.
- **Exemple :**

  ```text
  2026-09-16T10:00:01  Initializing ExecutorService 'applicationTaskExecutor'
  2026-09-16T10:00:14  Warming cache: PricingCacheWarmer  (+13.2s)   <-- the culprit
  2026-09-16T10:00:15  Tomcat started on port 8080
  ```

  ```java
  // Correction : ne pas bloquer le démarrage sur un préchauffage lent et non essentiel.
  @EventListener(ApplicationReadyEvent.class)
  void warmCacheAfterStartup() { pricingCache.warm(); } // s'exécute après que l'app sert déjà
  ```

- **Résolution :** Réduire les packages de base de `@ComponentScan` si le scanning est trop large, différer les
  initialisations réellement lentes (déplacer un préchauffage de cache pour qu'il s'exécute après la fin du démarrage, sans le bloquer), et
  exclure explicitement les classes d'auto-configuration inutilisées.
- **Prévention :** Suivre le temps de démarrage comme une métrique dans le temps en CI, comme on suivrait le temps de build
  ou la taille du bundle, afin qu'une régression soit attrapée dans la PR qui l'a introduite plutôt que
  découverte des mois plus tard sous la forme « c'est devenu un peu lent depuis toujours ».

</details>

### S14. Un job de fond de longue durée est parfois tué en pleine exécution pendant un déploiement {#long-running-background-job-occasionally}
- **Symptômes :** Un job batch ou une tâche async qui dure des minutes se retrouve parfois dans un
  état à moitié terminé, en corrélation avec les heures de déploiement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est une lacune de graceful shutdown — l'orchestrateur qui déploie envoie un signal de terminaison
  à l'ancienne instance, et si l'application n'attend pas que le travail en cours se termine
  (ou ne rejette pas le nouveau travail et ne draine pas d'abord), un job en cours d'exécution est simplement tué avec le
  processus.
- **Exemple :**

  ```java
  @Scheduled(fixedDelay = 60000)
  void runNightlyExport() { exportService.exportAll(); } // pas de checkpointing, pas de drain —
                                                            // un SIGTERM en cours d'exécution le tue simplement
  ```

  ```yaml
  server:
    shutdown: graceful
  spring:
    lifecycle:
      timeout-per-shutdown-phase: 60s
  ```

- **Résolution :** Activer le graceful shutdown (`server.shutdown=graceful` dans Spring Boot récent,
  avec un `spring.lifecycle.timeout-per-shutdown-phase` approprié), et pour les jobs réellement
  de longue durée en particulier, les sortir entièrement du processus de traitement des requêtes vers un
  job runner/consommateur de queue dédié qui peut être drainé indépendamment, avec du checkpointing pour qu'un
  kill forcé reprenne au lieu de repartir de zéro.
- **Prévention :** Traiter « que devient le travail en cours pendant un déploiement » comme une question de conception
  obligatoire pour tout ce qui est de longue durée, de la même façon que S8 traite l'échec d'appel aval comme une
  question obligatoire pour tout ce qui appelle à l'extérieur.

</details>

### S15. Un bug traverse plusieurs microservices, et on ne sait pas quel service de la chaîne est réellement responsable {#bug-spans-multiple-microservices-unclear}
- **Symptômes :** Une erreur ou un problème de latence visible par l'utilisateur se produit clairement quelque part dans une chaîne de
  requêtes multi-services, mais les logs propres de chaque service paraissent anodins pris isolément.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Sans trace ID partagé propagé à chaque saut, les logs de chaque service sont des
  îlots isolés sans moyen de corréler « cette requête utilisateur précise » entre tous —
  le diagnostic *est* la lacune : le tracing distribué n'est pas en place, ou le contexte de trace n'est pas
  propagé à travers un saut précis (souvent une frontière de message queue, où les en-têtes de trace
  ne se propagent pas automatiquement comme le font les en-têtes HTTP avec la bonne instrumentation).
- **Exemple :**

  ```text
  service-a: traceId=abc123 spanId=001  -- HTTP call to service-b, headers propagated
  service-b: (no trace context)         -- consumed from a Kafka message instead,
                                            headers were never carried over into the payload
  # les logs propres de service-b paraissent « propres » isolément — le saut réellement lent/cassé est
  # invisible sans un trace ID reliant entre eux les logs des deux services.
  ```

  ```java
  // Correction : propager le contexte de trace aussi via les métadonnées de message, pas seulement les en-têtes HTTP.
  record OrderEvent(String orderId, String traceId, String spanId) { }
  ```

- **Résolution :** Instrumenter la chaîne avec un standard de tracing (OpenTelemetry, propageant les IDs de trace/
  span via les en-têtes HTTP et, délibérément, via les métadonnées de message pour les sauts async),
  envoyer les traces vers un backend (Jaeger, Zipkin, ou un APM éditeur), et utiliser la trace obtenue pour
  identifier précisément quel saut a introduit la latence ou l'erreur.
- **Prévention :** Faire du tracing distribué une partie de la base de chaque nouveau service dès le premier
  jour, pas quelque chose de rajouté après le premier incident inter-services impossible à
  diagnostiquer — le rajouter de façon cohérente à chaque saut, y compris les sauts async, demande bien plus de
  travail que de le construire dès le départ.

</details>

### S16. Un déploiement provoque une rafale de requêtes en échec pendant les quelques secondes autour de l'arrêt de l'ancienne instance {#deployment-causes-burst-failed-requests}
- **Symptômes :** Le taux d'erreurs monte brièvement, spécifiquement pendant chaque déploiement progressif, pour
  les requêtes qui étaient en cours quand une ancienne instance a été terminée.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** L'orchestrateur envoie probablement `SIGTERM` puis un kill brutal peu après,
  sans que l'application n'ait le temps (ou n'utilise le temps) d'arrêter d'accepter de nouvelles connexions, de terminer
  les requêtes en cours et de se désenregistrer du load balancer *avant* que le processus ne se termine réellement.
- **Exemple :**

  ```yaml
  server:
    shutdown: graceful
  # Kubernetes : laisser à l'app le temps de se désenregistrer du service mesh/load balancer
  # AVANT que le SIGTERM qui l'arrête réellement ne soit même envoyé.
  lifecycle:
    preStop:
      exec:
        command: ["sh", "-c", "sleep 5"]
  ```

- **Résolution :** Activer le graceful shutdown de Spring Boot pour que les requêtes en cours puissent
  se terminer avant la sortie de la JVM, s'assurer que le load balancer/service mesh désenregistre l'instance
  *avant* que le trafic ne soit coupé (pas simultanément), et donner à la période de grâce de terminaison de l'orchestrateur
  assez de marge pour que les deux étapes se terminent réellement (un hook `preStop` ajoutant un court délai
  avant `SIGTERM` est un correctif courant spécifique à Kubernetes — voir [Full Stack & DevOps S5](fullstack-devops-k8s.md#deployment-causes-burst-errors-specifically)).
- **Prévention :** Traiter le déploiement sans interruption comme une propriété testée, pas une hypothèse — un
  simple test de charge qui continue d'envoyer du trafic pendant un déploiement et vérifie zéro requête échouée
  attrape immédiatement une régression de graceful shutdown, plutôt qu'elle ne soit découverte comme
  un incident récurrent que personne n'a investigué.

</details>

### S17. `LazyInitializationException` apparaît en production juste après un nettoyage « anodin » {#lazyinitializationexception-appears-production-right-after}
- **Symptômes :** Après une release qui a positionné `spring.jpa.open-in-view=false` (pour corriger un avertissement d'épuisement
  du pool, Q47), plusieurs endpoints se mettent à retourner `500` avec
  `org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role
  Order.lines: could not initialize proxy - no Session`. Les tests qui appellent directement le service
  passent tous.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le message est précis : quelque chose a touché une association lazy après la fermeture de la session.
  Lire la stack trace de bas en haut : l'accès a lieu dans la couche contrôleur ou dans le
  `BeanSerializer` de Jackson — du code qui ne s'exécutait que parce qu'OSIV gardait la session ouverte pour toute la
  requête. Les tests unitaires du service passent car ils ne sérialisent jamais le résultat. Lister chaque
  entité qui sort d'une méthode de service et chaque collection lazy qu'elle expose ; chacune est soit un
  fetch manquant, soit une fuite de conception.
- **Exemple :**

  ```java
  @Transactional(readOnly = true)
  public Order find(long id) { return orders.findById(id).orElseThrow(); } // lines = proxy lazy

  @GetMapping("/orders/{id}")
  Order get(@PathVariable long id) {
      return service.find(id);        // Jackson parcourt order.getLines() -> pas de Session -> boom
  }
  ```

- **Résolution :** Ne **pas** réactiver OSIV ni passer l'association en `EAGER` (cela ne fait que
  figer un N+1, Q46). Charger ce dont la réponse a besoin *dans* le service, et retourner un DTO :

  ```java
  @Query("select new com.acme.OrderView(o.id, o.status, l.sku, l.qty) " +
         "from Order o join o.lines l where o.id = :id")
  List<OrderRow> findRows(long id);          // ou @EntityGraph(attributePaths = "lines")
  ```

  Vérifier avec un test au niveau contrôleur (`@WebMvcTest`/`MockMvc` ou `@SpringBootTest`) qui vérifie
  le corps JSON et compte les requêtes SQL (statistics Hibernate ou un datasource-proxy) — le
  nombre doit être constant, pas proportionnel à `lines`.

- **Prévention :** Ne jamais retourner d'entités depuis les contrôleurs ; ajouter un test d'intégration par endpoint
  (sérialisation incluse) ; garder OSIV désactivé dès le début d'un projet — le rajouter après coup est bien plus
  pénible que de commencer sans.

</details>

### S18. Chaque job planifié s'exécute une fois par replica, donc les clients reçoivent des emails en double et sont débités deux fois {#every-scheduled-job-runs-once}
- **Symptômes :** Après le passage de 1 à 3 pods, le job nocturne « send invoices » envoie chaque
  client trois fois par email ; un job de facturation mensuelle débite certains comptes deux fois. Les logs montrent le même
  job démarrant à la même seconde sur chaque pod.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `@Scheduled` est *local à une JVM* : chaque instance a son propre scheduler et ne sait
  rien des autres, donc N replicas signifie N exécutions. Le confirmer en grepant les logs pour la
  ligne de démarrage du job sur les pods avec des timestamps identiques. Cela est passé inaperçu auparavant parce qu'il y
  avait exactement une instance (ou parce que le job était accidentellement idempotent).
- **Exemple :**

  ```java
  @Scheduled(cron = "0 0 2 * * *")
  void sendInvoices() { invoiceService.sendAllPending(); }   // s'exécute sur CHAQUE pod à 02:00
  ```

- **Résolution :** Faire en sorte qu'exactement une instance gagne à chaque exécution. Options, par ordre de préférence : un
  `CronJob` Kubernetes (la plateforme garantit une exécution ; le job est un processus séparé), un
  verrou distribué avec **ShedLock** (une ligne dans une table existante ou une clé Redis acquise à chaque exécution),
  ou un advisory lock PostgreSQL. Avec ShedLock :

  ```java
  @Scheduled(cron = "0 0 2 * * *")
  @SchedulerLock(name = "sendInvoices", lockAtMostFor = "30m", lockAtLeastFor = "1m")
  void sendInvoices() { invoiceService.sendAllPending(); }
  ```

  `lockAtMostFor` protège contre un détenteur planté qui garderait le verrou indéfiniment ;
  `lockAtLeastFor` empêche un job rapide d'être relancé par un replica dont l'horloge est un peu en retard.
  Rendre aussi le job lui-même **idempotent** (marquer chaque facture `SENT` dans la même transaction, ou
  utiliser une clé unique) puisqu'un timeout de verrou ou un redémarrage de pod peut encore provoquer une double exécution rare
  ([Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system)). Vérifier en lançant trois replicas en local et en vérifiant une exécution par
  déclenchement.

- **Prévention :** Traiter « combien d'instances exécutent ceci ? » comme une question obligatoire pour chaque
  méthode `@Scheduled` en code review ; tenir un inventaire des jobs planifiés avec nom du verrou, durée
  max et notes d'idempotence.

</details>

### S19. Des commandes disparaissent alors que le code a « géré » l'exception et retourné un succès {#orders-vanish-although-code-handled}
- **Symptômes :** Le support signale des clients qui ont obtenu une page de confirmation mais n'ont aucune commande. Les logs
  montrent `WARN audit failed, continuing` suivi quelques millisecondes plus tard par
  `UnexpectedRollbackException: Transaction silently rolled back because it has been marked as
  rollback-only`. Parfois l'utilisateur voit un `500` et parfois un succès — selon que
  quelque chose en amont a aussi avalé l'exception.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Trouver la méthode `@Transactional` externe et chercher un `try/catch` autour d'un appel
  vers *un autre* bean `@Transactional`. La méthode interne a levé une exception, son proxy a marqué la transaction
  partagée (`REQUIRED`) rollback-only, la méthode externe a intercepté l'exception et est retournée
  normalement, et le commit a refusé de se poursuivre (Q57). Activer
  `logging.level.org.springframework.transaction=DEBUG` (ou `TRACE`) pour voir « Participating in
  existing transaction » suivi de « Setting JPA transaction on EntityManager rollback-only ».
- **Exemple :**

  ```java
  @Transactional
  public void place(Order o) {
      orders.save(o);
      try { notifier.publish(o); }               // notifier.publish est @Transactional (REQUIRED)
      catch (RuntimeException e) { log.warn("audit failed, continuing", e); }
  }   // commit -> UnexpectedRollbackException, commande disparue
  ```

- **Résolution :** Décider ce que veut le *métier*. Si l'effet de bord ne doit pas affecter la
  commande, l'exécuter indépendamment : `@Transactional(propagation = REQUIRES_NEW)` sur la méthode interne,
  ou mieux le déplacer *après* le commit avec un `@TransactionalEventListener` (Q114) — un outbox s'il
  ne doit pas être perdu. S'il fait *partie* de la commande, ne pas intercepter l'exception. Ajouter un test qui
  fait lever une exception au collaborateur et vérifie que l'état final de la commande correspond à la
  sémantique voulue.
- **Prévention :** Règle d'équipe : ne jamais intercepter une exception runtime levée par un appel qui franchit une
  frontière de bean transactionnel sans savoir si la transaction est maintenant rollback-only ;
  préférer des attributs de propagation explicites sur les services d'effets de bord plutôt que de s'en remettre au défaut.

</details>

### S20. Les threads s'accumulent et le service cesse de répondre parce qu'une dépendance a cessé de répondre {#threads-pile-up-service-stops}
- **Symptômes :** Une API d'inventaire aval se met à se bloquer (elle accepte les connexions mais ne
  répond jamais). En une minute tous les threads Tomcat (200 par défaut) sont occupés, `/actuator/health`
  expire, le pod est redémarré par la liveness probe, et le nouveau pod meurt de la même façon.
  Le CPU est au repos ; le dashboard de la dépendance ne montre aucune erreur — seulement *aucune réponse*.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Un thread dump (`jcmd <pid> Thread.print`) montre les threads de requête tous parqués
  dans `SocketInputStream.socketRead0` / `SocketOrChannelRead` sous des appels bloquants `RestTemplate.exchange` ou
  `WebClient`. Vérifier la configuration du client : un `RestTemplate` construit avec
  `new RestTemplate()` utilise `SimpleClientHttpRequestFactory` **sans** timeout de connexion ni de lecture,
  et le `WebClient` de Reactor Netty n'a pas de timeout de réponse par défaut, donc un pair bloqué retient le thread
  aussi longtemps qu'il le veut. Une seule dépendance non bornée a consommé tout le pool de threads servlet,
  ce qui explique pourquoi des endpoints sans rapport ont aussi échoué.
- **Exemple :**

  ```java
  RestTemplate rt = new RestTemplate();                 // aucun timeout du tout
  Stock s = rt.getForObject("http://inventory/stock/{sku}", Stock.class, sku); // peut bloquer indéfiniment
  ```

- **Résolution :** Définir des timeouts explicites sur chaque client sortant, dimensionnés d'après le SLO de latence
  de la dépendance, et envelopper l'appel dans un circuit breaker avec un bulkhead pour qu'une dépendance ne puisse pas
  prendre tous les threads (Q98, S8) :

  ```java
  var f = new SimpleClientHttpRequestFactory();
  f.setConnectTimeout(2_000);   // ms
  f.setReadTimeout(3_000);
  RestTemplate rt = new RestTemplate(f);

  // WebClient: HttpClient.create().responseTimeout(Duration.ofSeconds(3)) + .timeout(...) on the Mono
  ```

  Vérifier avec un test d'injection de panne (un stub qui dort 30 s) : l'appelant doit échouer en ~3 s,
  le breaker doit s'ouvrir, et les endpoints sans rapport doivent rester sains. Séparer aussi liveness de
  readiness pour qu'une dépendance lente ne fasse pas tuer le pod.

- **Prévention :** Des beans builder `RestTemplate`/`WebClient` centraux avec timeouts obligatoires (interdire
  `new RestTemplate()` via ArchUnit), un bulkhead par dépendance, et un dashboard des appels
  sortants en cours et de leur p99.

</details>

### S21. Un service WebFlux est moins performant que l'ancien service MVC, et la latence explose pour tout le monde en même temps {#webflux-service-performs-worse-old}
- **Symptômes :** Après la migration d'un service vers Spring WebFlux « pour la scalabilité », le débit est
  plus bas qu'avant ; sous charge modérée, *toutes* les requêtes se bloquent ensemble pendant des centaines de millisecondes.
  Il n'existe que quelques threads, et ils sont tous occupés.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** WebFlux tourne sur un minuscule ensemble fixe de threads d'event loop (environ un par cœur de
  CPU). Un seul appel bloquant — JDBC, un client HTTP bloquant, `Thread.sleep`, `.block()`,
  un calcul CPU lourd — empêche cet event loop de servir *toutes* les autres connexions qui lui sont assignées. Un
  thread dump montre les threads `reactor-http-nio-*` dans du code JDBC ou de lecture de socket. Utiliser
  BlockHound en test ou en staging (`BlockHound.install()`), qui lève une exception à l'appel bloquant
  exact.
- **Exemple :**

  ```java
  @GetMapping("/users/{id}")
  Mono<User> get(@PathVariable long id) {
      return Mono.just(jdbcTemplate.queryForObject(SQL, mapper, id)); // bloque l'event loop
  }
  ```

- **Résolution :** Soit passer entièrement en réactif (R2DBC, `WebClient`), soit déplacer explicitement le
  travail bloquant inévitable hors de l'event loop :

  ```java
  return Mono.fromCallable(() -> jdbcTemplate.queryForObject(SQL, mapper, id))
             .subscribeOn(Schedulers.boundedElastic());
  ```

  Puis se demander si WebFlux était le bon choix : avec une stack JDBC bloquante, Spring MVC
  sur virtual threads offre la concurrence sans le modèle de programmation réactive ([Java Q81](java-core-jvm.md#virtual-threads-reactive-stack-webflux)). Vérifier avec un test de charge comparant le p99 avant/après et BlockHound au vert en CI.

- **Prévention :** Ne choisir le réactif que lorsque *tout* le chemin (driver inclus) est non bloquant ;
  exécuter BlockHound dans la suite de tests d'intégration ; documenter sur quel thread s'exécute chaque couche.

</details>

### S22. Les emails « Welcome » cessent silencieusement d'être envoyés, et la mémoire grimpe, alors que l'API retourne un succès {#welcome-emails-silently-stop-being}
- **Symptômes :** L'endpoint d'inscription retourne `201` comme toujours, mais une part croissante des nouveaux utilisateurs
  ne reçoit jamais l'email de bienvenue ; rien n'apparaît dans les dashboards ni à l'astreinte. L'usage du heap sur les pods
  grimpe régulièrement sur plusieurs jours.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** L'envoi est une méthode `void @Async`, donc son résultat est invisible pour l'appelant.
  Chercher dans les logs `Unexpected exception occurred invoking async method` trouve des milliers de
  `MailSendException` — le fournisseur de mail rejetait les requêtes depuis des jours, et l'
  `AsyncUncaughtExceptionHandler` par défaut ne fait que journaliser. La croissance du heap est la file
  effectivement non bornée de l'executor qui se remplit de tâches sans retry (Q92) ; un histogramme du heap montre
  des files de `ThreadPoolExecutor$Worker` pleines de `Runnable`s référençant des objets `User`.
- **Exemple :**

  ```java
  @Async
  public void sendWelcome(User user) { mailClient.send(user.email(), template); } // échec -> ligne de log
  ```

- **Résolution :** Rendre l'échec visible et borné. Utiliser un executor nommé et borné avec une
  politique de rejet ; retourner `CompletableFuture<Void>` et attacher des handlers `exceptionally`, ou (pour
  un email « à envoyer absolument ») ne pas l'envoyer en ligne du tout — écrire une ligne dans une table outbox dans la transaction
  d'inscription et laisser un worker la livrer avec retry/backoff et un état dead-letter ([Messaging Q23](messaging-rabbitmq-kafka.md#dead-letter-queue-production-system), [Messaging Q25](messaging-rabbitmq-kafka.md#design-retries-backoff-kafka-rabbitmq)). Enregistrer un `AsyncConfigurer#getAsyncUncaughtExceptionHandler` qui incrémente une
  métrique et déclenche une alerte. Vérifier en pointant le client mail vers un stub qui échoue : le compteur d'échecs
  doit alerter, la file doit rester bornée, et aucune requête d'inscription ne doit être affectée.
- **Prévention :** Des métriques pour chaque frontière asynchrone (en file, en cours, échoué, rejeté) ;
  une alerte sur le taux d'échec ; un choix explicite, pour chaque effet de bord, entre « best effort » et
  « ne doit pas être perdu ».

</details>

### S23. La suite de tests backend prend 25 minutes, et les développeurs ne la lancent plus en local {#backend-test-suite-takes-25}
- **Symptômes :** Les tests ne tournent plus qu'en CI ; les PR attendent une demi-heure de feedback ; on enchaîne les
  commits « fix test ».

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Mesurer avant de deviner. Récupérer les durées par classe dans le rapport de build et compter les
  démarrages de contexte Spring dans les logs. Constats habituels : des dizaines de contextes distincts dus à des jeux
  de `@MockitoBean` différents et à `@DirtiesContext` ; `@SpringBootTest` utilisé pour de la logique qui n'a pas besoin
  de Spring ; un conteneur de base neuf par classe ; et des tests exécutés séquentiellement.
- **Exemple :**

  ```text
  grep -c "Started .* in" build/test-output.log   -> 41 démarrages de contexte
  10 classes les plus lentes : toutes @SpringBootTest, toutes avec des jeux de @MockitoBean différents
  ```

- **Résolution :** Convertir les tests de logique pure en JUnit simple ; utiliser des slices pour le web et la
  persistance ; regrouper les mocks dans une configuration de test partagée ; réutiliser une seule instance
  Testcontainers par JVM (conteneur statique ou `@ServiceConnection` dans une configuration partagée) ; activer
  l'exécution parallèle des tests via les forks Gradle/Maven.
- **Prévention :** Suivre la durée de la suite comme une métrique avec un budget (par exemple 5 minutes pour la porte
  de PR), et examiner en revue de code les nouveaux usages de `@SpringBootTest` et `@DirtiesContext`.

</details>

### S24. Un test passe en local et au retry, mais échoue en CI environ une fois sur dix {#test-passes-locally-rerun-but}
- **Symptômes :** L'échec porte toujours sur la même assertion, n'est jamais reproductible sur un portable, et
  « relancer » le corrige.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Chercher ce qui diffère en CI : **l'ordre des tests** (lancer la classe seule vs avec toute la
  suite ; le `MethodOrderer` aléatoire de JUnit révèle le couplage d'ordre), **le fuseau et la locale** du runner,
  **la vitesse** (un CPU plus lent fait « courir » les assertions asynchrones) et **l'état partagé** (caches statiques,
  base non nettoyée, port fixe).
- **Exemple :**

  ```text
  Runner CI TZ=UTC, portable TZ=Europe/Paris
  le test construit LocalDate.now() à 23:30 UTC -> la date diffère du « aujourd'hui » attendu à Paris
  ```

- **Résolution :** Corriger la cause racine : injecter une `Clock` et un `ZoneId` fixes, remplacer les sleeps par
  Awaitility, isoler les données par test (identifiants uniques, truncate entre les tests), utiliser des ports
  aléatoires.
- **Prévention :** Lancer volontairement la CI avec un fuseau non standard et un ordre de tests aléatoire, mettre en
  quarantaine les nouveaux tests instables avec un responsable, et publier le taux de succès au retry.

</details>

### S25. Tous les tests sont verts, mais une requête échoue en production avec une erreur de syntaxe {#all-tests-green-but-query}
- **Symptômes :** Un nouvel endpoint de recherche renvoie 500 en production avec une erreur PostgreSQL ; son test de
  repository passe.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier quelle base utilisent les tests. Les tests de repository tournent sur H2 en mode de
  compatibilité, qui a accepté une fonction ou une syntaxe que PostgreSQL rejette (ou se comporte autrement sur la
  casse, `ILIKE`, les opérateurs `jsonb` ou les fonctions de date).
- **Exemple :**

  ```text
  profil de test : spring.datasource.url=jdbc:h2:mem:test;MODE=PostgreSQL
  erreur en prod : ERROR: function datediff(unknown, timestamp) does not exist
  ```

- **Résolution :** Corriger la requête, puis passer les tests de repository sur PostgreSQL via Testcontainers, avec la
  même version majeure qu'en production et les vraies migrations Flyway.
- **Prévention :** Interdire la base en mémoire pour les tests de persistance (une règle ArchUnit ou un contrôle de
  dépendances qui fait échouer le build si H2 est sur le classpath de test).

</details>

### S26. Un pur refactoring casse 200 tests alors que l'application fonctionne toujours {#pure-refactoring-breaks-200-tests}
- **Symptômes :** Un développeur extrait une classe et renomme deux méthodes ; le comportement est inchangé (les
  vérifications manuelles et end-to-end passent), mais des centaines de tests unitaires échouent et la PR est bloquée.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Les tests sont couplés à l'implémentation : ils mockent chaque collaborateur, vérifient des
  séquences d'appels internes, et testent des helpers privés rendus visibles au package « pour les tests ».
- **Exemple :**

  ```java
  verify(validator).validate(order);
  verify(mapper).toEntity(order);
  verify(repo).save(any());
  verifyNoMoreInteractions(validator, mapper, repo);
  // vérifie *comment* ça marche, pas *ce que* ça fait
  ```

- **Résolution :** Réécrire les pires cas sur une unité plus grande : vrais objets du domaine et mappers, repository
  factice, et assertions sur la valeur renvoyée et l'état sauvegardé. Supprimer les tests qui ne font que reformuler
  l'implémentation.
- **Prévention :** S'accorder sur une règle d'équipe en revue de code : ne mocker que les frontières d'I/O et les
  effets de bord sortants ; tester via les API publiques ; `verifyNoMoreInteractions` doit être justifié.

</details>

### S27. Un test passe seul mais échoue quand toute la suite tourne, dans un ordre différent à chaque fois {#test-passes-alone-but-fails}
- **Symptômes :** Les échecs changent d'un run à l'autre et disparaissent quand on relance le test seul.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Presque toujours un état partagé entre tests : champ statique ou singleton, base non nettoyée, horloge ou fichier partagé, ou tests dépendant de l'ordre d'exécution. Lancez avec un ordre aléatoire fixé et faites une bissection.
- **Voir aussi :** [Design Patterns S1](design-patterns.md#integration-tests-pass-isolation-but), la version Singleton fait main de ce bug.
- **Résolution :** Chaque test possède ses données (création au setup, rollback ou truncate après), réinitialisez l'état statique, injectez une `Clock`, supprimez les dépendances d'ordre. Mettez le test en quarantaine, ne le supprimez pas, le temps de corriger.
- **Prévention :** Lancez la suite en ordre aléatoire en CI ; faites échouer le build sur les tests qui touchent un état global partagé.

</details>

### S28. Tous les tests sont verts, mais l'intégration avec le service de facturation casse en prod après leur déploiement {#mocks-green-provider-changed}
- **Symptômes :** `400 Bad Request: field 'currency' is required` renvoyé par la facturation ; nos tests unitaires mockent le client et passent toujours.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Nos mocks encodent notre hypothèse sur l'API du fournisseur, pas la réalité. Le fournisseur a ajouté un champ requis (ou renommé un champ) et rien de son côté ne savait que nous en dépendions.
- **Résolution :** Corrigez en envoyant le champ ; puis ajoutez des tests de contrat pilotés par le consommateur (Pact ou Spring Cloud Contract) : nos tests génèrent le contrat, la pipeline du fournisseur le vérifie avant de déployer, et `can-i-deploy` bloque les releases incompatibles.
- **Prévention :** Tests de contrat pour chaque dépendance synchrone inter-équipes, mocks générés depuis l'OpenAPI publiée du fournisseur plutôt qu'écrits à la main, et un smoke test en staging contre le vrai service.

</details>

## 🗣️ Questions de dépannage posées en entretien

Questions rapportées d'entretiens réels. Chacune a une réponse modèle courte : développez-la avec les questions et scénarios ci-dessus, et dites la réponse à voix haute.

#### R1. Le temps de démarrage est passé de 15 secondes à 2 minutes. Comment enquêtez-vous ? {#startup-time-increased-15-seconds}
**Réponse :** Trouver la cause avant d'optimiser : activer `--debug`/`ApplicationStartup` (Actuator `/startup` avec `BufferingApplicationStartup`) pour voir le temps par bean ; chercher `@PostConstruct` lents, appels BD/HTTP eager, migrations Flyway, gros component scans, nouvelles auto-configurations, timeouts DNS/réseau.

Comparer avec le build précédent via `git bisect`. Corrections : init paresseuse, scans plus ciblés, travail déplacé après le démarrage, CDS/AOT/natif si le démarrage compte.

#### R2. Une erreur de dépendance circulaire apparaît après déploiement. Comment la résoudre ? {#circular-dependency-error-appears-after}
**Réponse :** Boot 2.6+ interdit les références circulaires par défaut. La vraie solution est de **conception** : extraire la logique commune dans un troisième bean, inverser la dépendance avec un événement ou une interface, ou sortir l'appel du constructeur. `@Lazy` sur un point d'injection est un correctif pragmatique, et `spring.main.allow-circular-references=true` masque le problème.

#### R3. Une API fonctionne en local mais échoue en production avec `LazyInitializationException`. Quelle peut être la raison ? {#one-api-locally-but-fails}
**Réponse :** Une association lazy est lue après la fermeture de la session Hibernate.

En local, `open-in-view` ou un autre jeu de données/profil masque le problème ; en production la frontière session/transaction diffère (`spring.jpa.open-in-view=false`, mapping DTO dans un contrôleur, thread asynchrone, sérialisation hors `@Transactional`).

Correction : charger ce qu'il faut dans la transaction (`JOIN FETCH`, `@EntityGraph`) ou mapper vers un DTO dans le service.

#### R4. Une transaction met à jour partiellement les données alors qu'un rollback était attendu. Pourquoi ? {#transaction-partially-updates-data-although}
**Réponse :** Causes classiques : exception vérifiée (rollback seulement sur `RuntimeException`/`Error` par défaut) ; auto-invocation ou méthode `private`/`final` qui contourne le proxy ; exception capturée et avalée ; `REQUIRES_NEW`/autre propagation qui commit indépendamment ; ressources non transactionnelles (appel HTTP, message envoyé) ; mauvaise annotation (`javax` au lieu de Spring) ou bean non géré par Spring.

#### R5. L'application lève soudainement `OutOfMemoryError`. Comment déboguer ? {#application-suddenly-throws-outofmemoryerror-debug}
**Réponse :** Lire le message (heap space, Metaspace, mémoire directe, unable to create native thread).

Capturer un heap dump (`-XX:+HeapDumpOnOutOfMemoryError`) et l'analyser avec Eclipse MAT/VisualVM : dominator tree, suspects de fuite (cache non borné, `ThreadLocal`, collections statiques, gros result sets).

Corréler avec les logs GC et un déploiement/pic de trafic récent. Corriger la fuite ou borner la structure ; augmenter `-Xmx` ne fait que retarder. En conteneur, comparer la limite cgroup à `-Xmx`.

#### R6. Comment déboguer des erreurs 401, 404 et 500 dans une application Spring Boot, et où trouver l'erreur réelle ? {#debug-401-404-500-where-find-error}
**Réponse :** **401** : la requête n'est pas authentifiée : vérifier que l'en-tête `Authorization` est envoyé, que le token est valide/non expiré (signature, `iss`, `aud`, décalage d'horloge) et l'ordre de la chaîne de filtres de sécurité ; passer `org.springframework.security` en `DEBUG` pour voir quel filtre a rejeté. **404** : la route n'existe pas : vérifier URL/méthode/context path, que le contrôleur est scanné (package sous `@SpringBootApplication`), les patterns de path variables, un `@RestController` manquant, ou un proxy/gateway qui réécrit le chemin ; `/actuator/mappings` liste toutes les routes. **500** : une exception non gérée : lire la **stack trace dans les logs applicatifs** (chercher le premier `Caused by:`), utiliser l'ID de trace/corrélation de la réponse pour retrouver la ligne de log, et vérifier que le `@ControllerAdvice` n'avale pas la cause. Reproduire avec la requête exacte (curl), puis ajouter un test.

#### R7. Tests unitaires vs d'intégration vs de bout en bout. {#unit-integration-end-end-tests}
**Réponse :** Unitaire : une classe isolée, rapide, sans I/O. Intégration : plusieurs composants réels ensemble (repository + vraie base via Testcontainers, un slice Spring). Bout en bout : tout le système par son point d'entrée public, le plus lent et le plus fragile. Beaucoup d'unitaires, moins d'intégration, très peu d'E2E (pyramide des tests).

#### R8. `@Mock` vs `@MockBean` (`@MockitoBean`). {#mock-mockbean-mockitobean}
**Réponse :** `@Mock` est du Mockito pur : un mock pour un test unitaire sans contexte Spring. `@MockBean` remplace un bean dans le contexte Spring (déprécié en Spring Boot 3.4 au profit de `@MockitoBean`), ce qui invalide le cache de contexte et ralentit la suite. Préférez l'injection par constructeur avec `@Mock`, et ne mockez des beans que dans les tests slice.

#### R9. Comment tester une méthode privée ? {#test-private-method}
**Réponse :** Ne la testez pas directement : testez-la via le comportement public qui l'utilise. Si la logique privée est assez complexe pour exiger ses propres tests, c'est probablement une classe à part avec son API publique : extrayez-la. La réflexion pour appeler du privé couple les tests à l'implémentation.

#### R10. Quelle différence entre `@Mock` et `@InjectMocks`, et comment écrire un test unitaire d'un service qui appelle un autre service ? {#mock-vs-injectmocks-unit-test-service-call}
**Réponse :** `@Mock` crée un **mock** Mockito d'un collaborateur (un faux que l'on programme et vérifie). `@InjectMocks` crée **l'objet réel testé** et y injecte les mocks via constructeur/champs/setters. Utiliser `@ExtendWith(MockitoExtension.class)` pour les tests unitaires purs (pas de contexte Spring, rapides) :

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

Préparer (stub), agir, vérifier le **comportement/résultat**, ne vérifier que les interactions significatives, et tester aussi le chemin d'échec (le paiement lève une exception → commande rejetée). Préférer l'injection par constructeur pour ne plus avoir besoin de `@InjectMocks`. Sous Spring, `@MockitoBean` (ex-`@MockBean`) remplace un bean du contexte : outil différent et plus lent.

#### R11. Comment tester un endpoint Actuator personnalisé et sa configuration de sécurité ? {#test-custom-actuator-endpoint-security}
**Réponse :** Exposer l'endpoint avec `@Endpoint(id = "springversion")` et une `@ReadOperation` renvoyant `SpringVersion.getVersion()` ; l'inclure (`management.endpoints.web.exposure.include=springversion`). Le sécuriser avec une `SecurityFilterChain` : `EndpointRequest.to("springversion")` → `authenticated()`, tout le reste refusé, CSRF désactivé pour l'API. Tester avec **MockMvc** :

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

Vérifier les deux côtés de la règle : autorisé si authentifié, rejeté si anonyme, endpoints non exposés inaccessibles ; pour un POST, vérifier aussi que le comportement CSRF correspond à la config.

## 🎤 Quiz oral

Dix questions réparties sur les niveaux. Répondez à chacune **à voix haute en 2–3 minutes**, sans regarder, en structurant : contexte → options → décision → compromis. Ouvrez ensuite la question et notez-vous : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège. Sous 24/30, refaites les points faibles après deux semaines. Les questions et scénarios sont dans les sections ci-dessus.

1. Q1. Qu'est-ce que l'injection de dépendances (Dependency Injection) dans Spring, et quels sont ses avantages ?
2. Q58. « Mon `@Transactional` ne fonctionne pas » — quelles sont les causes habituelles, dans l'ordre où vous les vérifiez ?
3. Q106. Qu'est-ce que l'architecture hexagonale (ports & adapters), et quel problème résout-elle ?
4. Q3. Pourquoi l'injection par constructeur est-elle généralement préférée à l'injection par champ ?
5. Q63. Comment protéger une API avec JWT dans Spring Boot (resource server) et comment le token est-il émis ?
6. Q98. Qu'est-ce que le pattern circuit breaker, et quand un service en a-t-il réellement besoin ?
7. Q111. Comment migreriez-vous un monolithe existant vers une architecture hexagonale de façon incrémentale, sans réécriture big-bang ?
8. Q66. L'autorisation doit-elle vivre dans des règles d'URL, dans la method security, ou les deux ?
9. S1. Un service fonctionne parfaitement en développement local mais échoue immédiatement après le déploiement
10. S22. Les emails « Welcome » cessent silencieusement d'être envoyés, et la mémoire grimpe, alors que l'API retourne un succès

## 📌 Cheat-sheet

### Concepts Spring essentiels

> **À retenir d'abord :** (1) DI = le conteneur donne à ta classe ce dont elle a besoin ; (2) préférer l'injection par constructeur ; (3) les beans sont des singletons par défaut, donc les garder sans état ; (4) beaucoup de fonctionnalités Spring sont des proxies ; (5) précédence de la config : CLI > env > fichier de profil > fichier de base.

- **DI** (injection de dépendances) — la classe déclare ce dont elle a besoin et le conteneur le fournit. *Donne couplage faible, testabilité, et pas de `new` fait main.*
- **Injection par constructeur > injection par champ** — immuable, explicite, testable sans conteneur. *Exemple : `public OrderService(PaymentPort p) { this.p = p; }`.*
- **Scopes de beans** — `singleton` (défaut) = une instance partagée ; `prototype`/`request`/`session` ont des durées de vie plus étroites. *Champs d'instance mutables dans un singleton = bug d'état partagé entre requêtes.*
- **Dépendances circulaires** *(avancé)* — A a besoin de B et B de A. Résolubles avec l'injection par setter/champ (via un cache de références anticipées), *pas* avec l'injection purement par constructeur, qui échoue immédiatement au démarrage à la place.
- **Design patterns dans Spring** — DI/IoC (injection), Singleton (scope par défaut), Factory (`ApplicationContext`), Strategy (injection multi-implémentations), Proxy (`@Transactional`, sécurité, AOP), Template (`JdbcTemplate`).
- **Proxy JDK vs CGLIB** — un proxy est une enveloppe que Spring place autour de ton bean pour ajouter un comportement. Le proxy JDK nécessite une interface ; CGLIB sous-classe mais ne peut pas proxifier les classes/méthodes `final`. *L'AOP est silencieusement ignoré dans les deux cas si violé.*
- **Précédence de la config** (haut → bas) — arguments CLI → variables d'env → fichier spécifique au profil → fichier de base → valeurs par défaut du code. *Exemple : `SERVER_PORT=9000` l'emporte sur `server.port` dans `application.yml`.*
- **`@ConfigurationProperties` plutôt que `@Value`** — pour les paramètres groupés : typé, relaxed binding (`my-prop`/`myProp`/`MY_PROP` correspondent tous), `@Validated` fail-fast au démarrage, métadonnées IDE.
- **`@Configuration` vs `@Component` avec `@Bean`** *(avancé)* — le full mode (CGLIB) fait retourner le singleton aux appels entre méthodes `@Bean` ; le lite mode / `proxyBeanMethods = false` crée une nouvelle instance à chaque appel. *Prendre les dépendances en paramètres de méthode.*

### Transactions et persistance

> **À retenir d'abord :** (1) `@Transactional` est un proxy, donc auto-appels et méthodes `private` sont ignorés ; (2) il n'annule que sur les exceptions unchecked ; (3) se méfier des requêtes N+1 ; (4) désactiver Open-in-View ; (5) `flush` n'est pas `commit`.

- **`@Transactional` en auto-invocation et sur méthodes private** — no-op silencieux, car basé sur les proxies (un appel depuis la même classe contourne le proxy). *Corriger via self-injection, un autre bean, ou le weaving AspectJ.*
- **Règles de rollback** — `@Transactional` annule sur les exceptions unchecked par défaut, PAS sur les checked. *Définir `rollbackFor` explicitement, ex. `@Transactional(rollbackFor = Exception.class)`.*
- **`flush()` ≠ `commit()`** — flush envoie les changements en attente à la BD plus tôt ; il ne termine pas la transaction.
- **Propagation : `REQUIRED`** — partage une transaction. *Une exception runtime interne la marque rollback-only même si l'appelant l'intercepte (`UnexpectedRollbackException`).*
- **Propagation : `REQUIRES_NEW`** — transaction indépendante. *Coûte une seconde connexion du pool.*
- **`readOnly = true`** — un indice, pas un garde-fou d'écriture.
- **Requêtes N+1** — des associations lazy récupérées dans une boucle donnent 1 + N requêtes. *Corriger avec un `JOIN FETCH`/entity graph spécifique à la requête, pas un fetch type `EAGER` global.*
- **Open-in-View** — commodité qui retient un persistence context (et souvent une connexion) pour toute la requête et masque les N+1. *Le désactiver : récupérer dans le service, retourner des DTOs.*
- **`@TransactionalEventListener(AFTER_COMMIT)`** — ne s'exécute qu'au commit, mais hors de la transaction et non durable. *Utiliser un outbox (ligne d'événement sauvée dans la même transaction) pour les événements qui ne doivent pas être perdus.*
- **`@Cacheable` + valeur de retour mutable** — le cache stocke la référence, pas une copie. *Un appelant qui modifie une `List`/DTO en cache corrompt tous les futurs cache hits.*
- **Multi-tenancy** *(avancé)* — DB-per-tenant (isolation) → schema-per-tenant → `tenant_id` + row-level security (densité). *Propager le tenant comme le `SecurityContext`, l'inclure dans les clés de cache, migrer chaque tenant.*

### Web, sécurité et validation

> **À retenir d'abord :** (1) `@ControllerAdvice` pour les erreurs, sans jamais divulguer de stack traces ; (2) `@Valid` doit être répété sur les objets imbriqués ; (3) CORS avec credentials exige une allow-list explicite ; (4) autoriser au niveau URL et au niveau méthode ; (5) ne jamais exposer `env`/`beans`/`heapdump`.

- **`@ControllerAdvice`** — centralise le mapping exception → statut HTTP. *Ne jamais divulguer de stack traces aux clients.*
- **`@Valid` ne se propage pas** — un champ objet imbriqué a besoin de sa propre annotation `@Valid`. *Sinon ses contraintes ne sont silencieusement jamais vérifiées.*
- **CORS** — origine wildcard + `allowCredentials(true)` est rejeté. *Il faut une allow-list explicite.*
- **Autorisation (niveau URL)** — règles d'URL pour le périmètre : la première qui correspond gagne, deny by default en dernier.
- **Autorisation (niveau méthode)** — `@PreAuthorize` sur les services pour rôle/propriété (IDOR = accéder à l'objet d'un autre en changeant un ID). *Les limites des proxies s'appliquent (auto-invocation, `private`).*
- **Actuator** — exposer `health`/`info`/`metrics`/`loggers` à l'extérieur si besoin. *Ne jamais exposer `env`/`beans`/`heapdump` publiquement.*
- **Graceful shutdown** — `server.shutdown=graceful` + période de grâce de l'orchestrateur. *Les requêtes en cours se terminent et le LB désenregistre avant la sortie du processus.*

### Asynchrone, planification et résilience

> **À retenir d'abord :** (1) toujours mettre des timeouts sur les appels sortants ; (2) circuit breaker pour les dépendances instables ; (3) `@Async` et `@Scheduled` ont des défauts surprenants ; (4) `@Scheduled` sur N replicas s'exécute N fois ; (5) ne jamais bloquer dans WebFlux.

- **Timeouts sortants** — `new RestTemplate()` / `WebClient` par défaut peut bloquer indéfiniment et vider le pool de threads servlet. *Définir des timeouts de connexion/lecture, ajouter un breaker + bulkhead.*
- **Circuit breaker** (Resilience4j) — échouer vite sur une dépendance instable au lieu d'empiler des threads en attente. *Empêche la défaillance en cascade.*
- **`@Async` perd le contexte de sécurité** par défaut. *Utiliser `DelegatingSecurityContextAsyncTaskExecutor`.*
- **Défauts de `@Scheduled`/`@Async`** — un seul thread de scheduler ; l'executor `@Async` de Boot a une file non bornée (Spring classique : un nouveau thread par tâche).
- **Échecs de `void @Async`** — n'atteignent jamais l'appelant. *Utiliser un executor nommé et borné + un handler d'échec.*
- **`@Scheduled` sur N replicas = N exécutions** — utiliser un `CronJob` K8s, ShedLock ou un advisory lock, et rendre le job idempotent.
- **WebFlux + appel bloquant** — bloque l'event loop. *Utiliser BlockHound (détecte les appels bloquants), `boundedElastic`, ou rester sur MVC + virtual threads.*

### Architecture

> **À retenir d'abord :** (1) garder `domain` sans code framework ; (2) les dépendances pointent vers l'intérieur ; (3) imposer les règles par un test.

- **Organisation hexagonale** — `domain` (aucune dépendance framework) → `application` (use cases + ports) → `infrastructure` (adapters). *Imposer avec ArchUnit (tests qui échouent quand une règle de couche est violée).*
- **`@Transactional` sans effet** — vérifiez dans l'ordre : auto-invocation (contourne le proxy), méthode non publique/`final`, bean non géré par Spring, exception avalée ou vérifiée (pas de rollback par défaut ; ajoutez `rollbackFor`), propagation inadaptée, thread asynchrone. *Débogage : `logging.level.org.springframework.transaction=TRACE`.*

### Accès aux données : JDBC, JPA, MyBatis

- **Choisir l'outil** — `JdbcClient` pour le SQL simple et les rapports, Spring Data JPA pour le CRUD sur graphes d'objets, MyBatis pour le SQL complexe écrit à la main ; les mélanger dans une transaction est possible. *Ne jamais concaténer du SQL : `#{}`/`:nom`/`?` lient, `${}` injecte.*
- **Cycle de vie JPA** — dans une transaction, les entités managées sont dirty-checkées et flushées au commit (pas de `save()`). *Les collections sont lazy ; `EAGER` est la mauvaise réponse à `LazyInitializationException`.*
- **`@Version`** — verrouillage optimiste contre les mises à jour perdues. *Renvoyer `409` sur `OptimisticLockingFailureException`.*
- **Flyway / Liquibase** — migrations versionnées, `ddl-auto=validate` en production. *Ne jamais modifier une migration appliquée ; expand puis contract.*
- **`@Cacheable`** — à base de proxy, il faut un TTL et une clé sûre par utilisateur. *Redis pour plusieurs instances.*

### Sécurité

> **Pour commencer :** (1) une `SecurityFilterChain`, refus par défaut ; (2) hacher les mots de passe avec un encoder délégant ; (3) API stateless = resource server JWT ; (4) vérifier la propriété, pas seulement les rôles.

- **Chaîne de filtres** — les requêtes sont contrôlées avant les contrôleurs : `401` = non authentifié, `403` = interdit. *La première règle qui correspond gagne ; `anyRequest().authenticated()` en dernier.*
- **JWT** — valider signature, `exp`, `iss`, `aud` ; Spring le fait avec `issuer-uri`. *Le payload n'est pas chiffré.*
- **`@PreAuthorize`** — règles de rôle et de propriété au niveau méthode (SpEL). *Limites des proxies ; un contrôle de rôle seul laisse l'IDOR ouverte.*
- **CSRF vs CORS** — CSRF compte avec les sessions par cookie ; CORS est la règle de lecture du navigateur et doit être dans la chaîne de sécurité. *Jamais `*` avec credentials.*
- **Tester** — `@WithMockUser`, `jwt()` : 401 / 403 / 200 / objet d'autrui, avec le vrai `SecurityConfig` importé.

### Tests

- **Pyramide** — tests unitaires purs d'abord, slices (`@WebMvcTest`, `@DataJpaTest`) ensuite, quelques `@SpringBootTest`. *`@MockitoBean` remplace `@MockBean` (Boot 3.4+).*
- **Vraie base** — Testcontainers + `@ServiceConnection` plutôt que H2. *H2 masque les échecs propres à PostgreSQL.*
- **Pyramide vs trophée** — pyramide = surtout de l'unitaire ; trophée = couche d'intégration plus épaisse. *Pour des services très CRUD, les tests d'intégration sur une vraie base attrapent davantage.*
- **Frontières** — unitaire = toute l'I/O remplacée ; intégration = au moins une vraie pièce externe ; E2E = tout réel. *Se demander « où peut être le bug si ça échoue ? ».*
- **Doublures de test** — le stub fournit des données, le mock vérifie une commande sortante, le fake est une implémentation légère qui fonctionne, le spy enveloppe un vrai objet. *Préférer réel > fake > stub > mock.*
- **Bon test unitaire** — un comportement, AAA, nom descriptif, F.I.R.S.T. *Échoue pour une seule raison.*
- **TDD** — excellent pour la logique et les corrections de bugs, faible pour les spikes et le code de colle. *Outside-in (Londres) vs inside-out (Chicago).*
- **Testcontainers plutôt que H2** — même moteur et même version qu'en production, vraies migrations. *`@ServiceConnection` le branche dans Spring Boot 3.1+.*
- **Cache de contexte** — chaque jeu distinct de `@MockitoBean`/propriétés/profils démarre un nouveau contexte. *Regrouper ; éviter `@DirtiesContext`.*
- **Slices** — `@WebMvcTest`, `@DataJpaTest`, `@JsonTest`. *`@SpringBootTest` seulement pour quelques tests de câblage de bout en bout.*
- **Tests `@Transactional`** — le rollback est pratique mais cache le lazy loading, les contraintes vérifiées au commit et les événements after-commit.
- **Temps** — injecter `Clock` ; Awaitility au lieu de `Thread.sleep`.
- **Mockito** — ne pas mocker les value objects, la classe testée, ni les types qui ne vous appartiennent pas.
- **Couverture** — un plancher, pas un but. *Exécuté ≠ vérifié.*
- **Mutation testing** — PIT (Java), Stryker (JS/TS). *Mutant survivant = comportement non vérifié.*
- **Tests instables** — temps, ordre, asynchrone, données partagées, services externes. *Quarantaine avec responsable et échéance ; suivre le taux de succès au retry.*
- **Tests de contrat (Pact)** — le consommateur enregistre ses besoins, le fournisseur vérifie en CI, `can-i-deploy` bloque la release. *Remplace la plupart des E2E inter-services.*
- **Tests de charge** — modèle ouvert (taux d'arrivée), volume de données et temps de réflexion réalistes, phase stable, assertions sur p95/p99 et non la moyenne. *409/429 peuvent être des résultats attendus ; les chiffres de CI ne servent qu'en relatif.*
- **Tests de messaging** — handler en unitaire ; câblage avec un broker conteneurisé ; tester doublons, DLQ et rejeu.

### Cloud, messagerie et exploitation

- **Resilience4j** — Retry (transitoire, idempotent seulement), TimeLimiter, Circuit breaker, Bulkhead, RateLimiter. *Ordre : Retry enveloppe CircuitBreaker ; ne jamais rejouer les erreurs métier.*
- **Spring Cloud sur Kubernetes** — les ConfigMaps remplacent Config Server, le DNS des Services remplace Eureka ; Gateway, Resilience4j et le tracing restent utiles.
- **Messagerie** — `@RabbitListener`/`@KafkaListener` sont at-least-once : handler idempotent, DLQ, outbox pour l'atomicité BD + événement.
- **Tracing** — utiliser le `RestClient.Builder` injecté, pas `new`, pour propager le trace id. *Échantillonner en production.*
- **Conteneur** — buildpacks ou jar en couches, `MaxRAMPercentage`, arrêt gracieux plus court que le délai de grâce du pod.
- **Threads virtuels** — `spring.threads.virtual.enabled=true` : le code bloquant simple passe à nouveau à l'échelle ; le pool de connexions devient la limite.
