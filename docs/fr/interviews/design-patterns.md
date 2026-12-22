# Design Patterns

À lire de haut en bas : chaque groupe s'appuie sur le précédent. 🟢 à apprendre d'abord · 🟡 piège ou nuance senior ·
🔴 discussion de conception ouverte. Inutile de mémoriser tous les patterns : connaissez le **problème** que chacun résout.

## 1. Les bases

Les idées sur lesquelles reposent tous les patterns. Lisez-les toutes avant les patterns, en commençant par le couplage et
la cohésion.

### Q1. 🟢 Qu'est-ce qu'un design pattern, et quelles sont les trois familles GoF ? {#what-is-design-pattern}

**En une phrase :** un design pattern (patron de conception) est une manière connue et réutilisable de résoudre un
problème qui revient souvent dans le code.

**Analogie du quotidien :** une technique de cuisine. « Fais-le braiser » n'est pas une recette complète, mais tout
cuisinier comprend.

**Le problème :** sans noms partagés, on réexplique la même conception à chaque discussion, et chaque développeur la
réinvente avec ses propres bugs.

**Les trois familles** viennent du livre de 1994 du « Gang of Four » (**GoF**, ses quatre auteurs), qui liste 23 patterns :

| Famille | Question traitée | Exemples |
|---|---|---|
| **Création** | Comment **créer** les objets ? | Singleton, Factory, Builder |
| **Structure** | Comment **assembler** les objets ? | Adapter, Decorator, Facade |
| **Comportement** | Comment les objets **communiquent et se répartissent le travail** ? | Strategy, Observer, State |

**Exemple :** vous en utilisez déjà trois en Java pur :

```java
var sb = new StringBuilder().append("a").append("b");       // proche de Builder
var in = new BufferedInputStream(new FileInputStream(f));   // Decorator
names.sort(Comparator.reverseOrder());                      // Strategy
```

**Piège :** un pattern est un outil, pas un but. Commencez par le code le plus simple, et utilisez un pattern quand vous
ressentez vraiment le problème qu'il résout.

### Q2. 🟢 Que sont le couplage et la cohésion ? {#coupling-cohesion}

**En une phrase :** le **couplage** mesure à quel point une classe dépend d'une autre ; la **cohésion**, à quel point ce
qu'une classe contient va ensemble. Visez **couplage faible, cohésion forte**.

**Analogie du quotidien :** une lampe avec une prise (couplage faible : on la remplace en quelques secondes) contre une
lampe câblée dans le mur. Une boîte contenant seulement des outils d'électricien est cohésive ; un tiroir fourre-tout ne
l'est pas.

**Le problème :** avec un couplage fort, un changement casse du code éloigné. Avec une cohésion faible, une classe change
pour des raisons sans rapport et personne ne sait où se trouve la logique.

**Exemple :**

```java
// Mauvais : lié à MySQL et SMTP, et fait des travaux sans rapport
class OrderManager {
    MySqlDatabase db = new MySqlDatabase();
    void save(Order o) { db.insert(o); }
    void sendEmail(Order o) { /* code SMTP */ }
    String toPdf(Order o) { /* code PDF */ return ""; }
}

// Mieux : un rôle par classe, dépendance vers une interface
class OrderService {
    private final OrderRepository repo;           // interface : MySQL, Postgres, mémoire
    OrderService(OrderRepository repo) { this.repo = repo; }
    void place(Order o) { repo.save(o); }
}
```

**Piège :** le couplage zéro n'existe pas. Dépendre de `String` ou `List` ne pose aucun problème ; dépendez faiblement de
ce qui est **susceptible de changer** (base de données, API externe, règles métier).

### Q3. 🟢 Que signifient DRY, KISS et YAGNI ? {#dry-kiss-yagni}

| Règle | En clair | Analogie du quotidien |
|---|---|---|
| **DRY** : Don't Repeat Yourself (ne vous répétez pas) | chaque règle métier est écrite à **un seul** endroit | un seul calendrier de référence, pas trois qui se contredisent |
| **KISS** : Keep It Simple (restez simple) | choisir la conception la plus simple qui fonctionne | une poignée de porte, pas une porte motorisée |
| **YAGNI** : You Aren't Gonna Need It (vous n'en aurez pas besoin) | ne pas construire pour un besoin imaginé | ne pas acheter un bus au cas où on aurait six enfants |

**Exemple :**

```java
// DRY : la règle de TVA n'existe qu'une fois
static final BigDecimal VAT = new BigDecimal("0.20");
BigDecimal withVat(BigDecimal net) { return net.add(net.multiply(VAT)); }

// KISS : pas de VatStrategyFactory pour un seul taux fixe
// YAGNI : pas de « système de plugins de devises » tant que la boutique ne vend qu'en euros
```

**Piège :** DRY concerne la **connaissance**, pas les lignes qui se ressemblent. Deux règles qui ont aujourd'hui le même
code (la TVA sur les biens, une commission de 20 %) changeront séparément : les fusionner les couple.

### Q4. 🟢 Que veut dire « programmer vers une interface, pas une implémentation » ? {#program-to-interface}

**En une phrase :** déclarez variables et paramètres avec **le type le plus général qui suffit**, pour que la classe
concrète puisse changer sans toucher à l'appelant.

**Analogie du quotidien :** une prise murale. Votre ordinateur ne se soucie que de la forme de la prise, pas de la
centrale qui est derrière.

**Le problème :** un code qui nomme partout une classe concrète doit être modifié partout quand on la remplace.

**Exemple :**

```java
interface MessageSender { void send(String to, String text); }
class SmsSender implements MessageSender { public void send(String to, String text) { /* ... */ } }
class EmailSender implements MessageSender { public void send(String to, String text) { /* ... */ } }

class Alerts {
    private final MessageSender sender;                       // pas « EmailSender »
    Alerts(MessageSender sender) { this.sender = sender; }
    void warn(String user) { sender.send(user, "Low balance"); }
}
```

**Vous l'utilisez déjà :** `List<String> names = new ArrayList<>();` — le reste du code ne connaît que `List`.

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

**Piège :** une interface avec une seule implémentation, « au cas où », est du bruit. Voir
[Q50](#design-pattern-engineering-right-call).

### Q5. 🟢 Que veut dire « préférer la composition à l'héritage » ? {#composition-over-inheritance}

**En une phrase :** la **composition** (« a un ») signifie qu'une classe contient un autre objet et l'utilise ;
l'**héritage** (« est un ») signifie qu'elle étend une classe. Préférez « a un ».

**Analogie du quotidien :** une voiture **a** un moteur. On peut changer le moteur sans inventer une nouvelle espèce de
voiture.

**Le problème :** une sous-classe est collée à son parent : un changement du parent peut la casser, et combiner des
fonctionnalités demande une sous-classe par combinaison.

**Exemple :**

```java
// Héritage : une Stack EST une ArrayList, on peut donc insérer au milieu et la casser
class BadStack<T> extends ArrayList<T> { void push(T t) { add(t); } }

// Composition : une Stack A une liste, et n'expose que les opérations d'une pile
class GoodStack<T> {
    private final Deque<T> items = new ArrayDeque<>();
    void push(T t) { items.push(t); }
    T pop() { return items.pop(); }
}
```

**Vous l'utilisez déjà :** `java.util.Stack extends Vector` est l'exemple de cette erreur dans le JDK.

**Piège :** l'héritage reste juste pour un vrai « est un » où l'enfant tient toutes les promesses du parent (voir le L
dans [Q6](#solid-principles)). Beaucoup de patterns (Strategy, Decorator, State) sont de la composition appliquée à un
problème précis.

### Q6. 🟢 Que sont les principes SOLID, avec un exemple de code pour chacun ? {#solid-principles}

**En une phrase :** cinq règles pour que le code soit plus facile à changer sans casser ce qui marche.

| Lettre | Principe | En clair |
|---|---|---|
| **S** | Responsabilité unique | une classe n'a **qu'une raison de changer** |
| **O** | Ouvert/Fermé | ajouter un comportement en ajoutant du code, pas en modifiant du code qui marche |
| **L** | Substitution de Liskov | une sous-classe peut remplacer son parent sans surprise |
| **I** | Ségrégation des interfaces | plusieurs petites interfaces plutôt qu'une grosse |
| **D** | Inversion des dépendances | le code métier dépend d'**interfaces**, pas de détails techniques |

**Analogie du quotidien :** S : le chef cuisine, le caissier encaisse. O : ajouter une application sans ouvrir le
téléphone. L : n'importe quelle pile AA fonctionne dans la télécommande. I : une télécommande de télé sans les boutons de
la machine à laver. D : la lampe dépend de la prise, pas de la centrale.

**Exemple :**

```java
// S : une seule raison de changer
// Mauvais : OrderService calcule le prix, enregistre en base ET envoie l'e-mail
class OrderService {
    void place(Order o) { price(o); repo.save(o); mailer.send(o); }   // trois raisons de changer
}
// Mieux : PricingService, OrderRepository, NotificationService ; OrderService ne fait que coordonner

// O : ajouter un comportement sans toucher au code existant
interface DiscountPolicy { BigDecimal apply(BigDecimal amount); }
class VipDiscount implements DiscountPolicy { public BigDecimal apply(BigDecimal a) { return a.multiply(new BigDecimal("0.90")); } }
class BlackFridayDiscount implements DiscountPolicy { /* une nouvelle classe, rien d'autre à modifier */ }
// Mauvais : if (type.equals("VIP")) ... else if ... modifié à chaque nouvelle remise

// L : la promesse du parent doit rester vraie
class Rectangle { void setWidth(int w) { this.w = w; } void setHeight(int h) { this.h = h; } int area() { return w * h; } }
class Square extends Rectangle {
    @Override void setWidth(int w) { this.w = w; this.h = w; }   // surprise : changer la largeur change la hauteur
}
// setWidth(5); setHeight(4); on attend area() == 20, un Square donne 16
// Correction : Square n'étend pas Rectangle ; les deux implémentent une interface Shape avec area()

// I : ne pas forcer une classe à implémenter ce qu'elle n'utilise pas
interface Worker { void work(); void eat(); }   // un Robot n'a que faire de eat()
interface Workable { void work(); }
interface Feedable { void eat(); }              // Human implémente les deux, Robot seulement Workable

// D : dépendre de l'interface, recevoir l'implémentation de l'extérieur
class PaymentService {
    private final PaymentGateway gateway;                              // interface
    PaymentService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

**Piège :**

- Appliquer **O** partout crée des hiérarchies inutiles : ajoutez l'abstraction à la deuxième variante, pas à la première
  (voir S4).
- **L** est le plus souvent violé par une sous-classe qui lève `UnsupportedOperationException`
  (`Collections.unmodifiableList(...).add(...)` est l'exemple du JDK).
- **D** ne veut pas dire « injecter avec Spring ». Ce qui compte, c'est que le code métier **possède** l'interface ;
  l'injection est seulement la façon dont l'implémentation arrive.

### Q7. 🟢 Qu'est-ce que l'injection de dépendances, et pourquoi est-ce important ? {#dependency-injection}

**En une phrase :** une classe ne crée pas les objets dont elle a besoin ; on les lui fournit, en général par le
constructeur.

**Analogie du quotidien :** un chirurgien ne va pas acheter un scalpel en pleine opération ; on le lui tend.

**Le problème :** `new StripeClient()` dans un service empêche de le remplacer, et un test appellerait le vrai Stripe.

**Exemple :**

```java
// Mauvais : la dépendance est cachée et figée
class Checkout {
    private final StripeClient stripe = new StripeClient();
}

// Bien : injectée
class Checkout {
    private final PaymentGateway gateway;
    Checkout(PaymentGateway gateway) { this.gateway = gateway; }
}

new Checkout(new StripeGateway());   // production
new Checkout(new FakeGateway());     // test, sans réseau
```

**Vous l'utilisez déjà :** Spring crée vos beans et les passe aux constructeurs. Le framework qui fait cela s'appelle un
**conteneur IoC** (inversion de contrôle : c'est lui, et non votre code, qui contrôle la création).

```mermaid
flowchart LR
  Container[Conteneur Spring] -->|crée| G[StripeGateway]
  Container -->|le passe à| C[Checkout]
```

**Piège :** l'injection par champ (`@Autowired` sur un champ) cache les dépendances et interdit `final`. Utilisez le
constructeur ; dix paramètres de constructeur signalent que la classe en fait trop.

## 2. Patterns de création

Ils contrôlent **la façon de créer les objets**, pour que les appelants ne dépendent pas des détails de construction.
Apprenez d'abord les factories et Builder : vous les croiserez tous les jours.

### Q8. 🟢 Quel problème résout le Singleton, et comment l'implémenter de façon thread-safe en Java ? {#problem-singleton-solve-implement-thread}

**En une phrase :** une classe qui a exactement **une instance**, accessible de partout.

**Analogie du quotidien :** un pays a une seule banque centrale ; on n'en ouvre pas une nouvelle à chaque besoin.

**Le problème :** certaines choses sont uniques dans un programme (un registre de configuration, un pool de connexions).
Deux copies se contrediraient ou gaspilleraient des ressources.

**Exemple :** le naïf `if (instance == null) instance = new Foo();` n'est **pas** thread-safe : deux threads peuvent voir
`null` en même temps et créer deux objets. Utilisez l'une de ces formes :

```java
// 1. Enum : la forme correcte la plus courte ; résiste aussi à la réflexion et à la sérialisation
public enum ConfigRegistry {
    INSTANCE;
    public String get(String key) { /* ... */ return null; }
}

// 2. Classe « holder » : créée seulement à la première utilisation, sans verrou
public class ConnectionSettings {
    private ConnectionSettings() {}
    private static class Holder { static final ConnectionSettings INSTANCE = new ConnectionSettings(); }
    public static ConnectionSettings getInstance() { return Holder.INSTANCE; }
}

// 3. Immédiate (eager) : la plus simple, toujours créée
public class Clock { public static final Clock INSTANCE = new Clock(); private Clock() {} }
```

**Vous l'utilisez déjà :** `Runtime.getRuntime()`. Un bean Spring est « une instance **par conteneur** », sans l'accès
global.

**Piège :** le double-checked locking sans `volatile` semble correct et ne l'est pas : un autre thread peut voir un objet
à moitié construit. Si vous l'utilisez, le champ doit être `private static volatile Foo instance;`. Voir
[Java Q74](java-core-jvm.md#name-thread-safe-singleton-implementation) pour la mécanique JVM, et lisez
[Q9](#many-senior-engineers-treat-singleton) avant d'utiliser un Singleton.

### Q9. 🟡 Pourquoi de nombreux ingénieurs seniors traitent-ils le Singleton comme un anti-pattern ? {#many-senior-engineers-treat-singleton}

**En une phrase :** c'est une **variable globale** avec un plus joli nom. (Un **anti-pattern** est une solution courante
qui cause généralement plus de problèmes qu'elle n'en résout.)

**Analogie du quotidien :** le tableau blanc partagé du bureau : tout le monde peut le modifier, et on ne sait jamais qui
l'a fait.

**Le problème :** la dépendance est **invisible** dans le constructeur, on **ne peut pas la remplacer** dans un test, et
son état **fuit d'un test à l'autre** dans la même JVM : des tests échouent au hasard (voir S1).

**Exemple :**

```java
// Dépendance cachée
class ReportGenerator {
    void generate() { String key = ConfigRegistry.INSTANCE.get("api.key"); }
}

// Même « instance unique », mais visible et remplaçable
class ReportGenerator {
    private final Config config;
    ReportGenerator(Config config) { this.config = config; }
}
```

Avec Spring, un bean normal fournit déjà une instance unique, injectée : voir [Q7](#dependency-injection).

**Piège :** répondre « ça va, le mien est thread-safe » passe à côté. L'objection porte sur la testabilité et le couplage
caché, pas sur la concurrence. Un singleton sans état ou en lecture seule est bien moins nuisible qu'un singleton mutable.

### Q10. 🟢 Que sont une simple factory et une méthode de fabrique statique ? {#simple-static-factory}

**En une phrase :** une méthode dont le travail est de **construire et retourner** un objet, pour éviter aux appelants
d'écrire `new` avec tous les détails.

**Analogie du quotidien :** au comptoir vous commandez « un cappuccino » ; vous ne l'assemblez pas vous-même.

**Le problème :** tous les constructeurs portent le nom de la classe, ils ne peuvent donc pas s'expliquer, et le choix de
la classe concrète se retrouve copié dans tout le code.

**Exemple :**

```java
// Méthode de fabrique statique : un constructeur avec un nom
class Money {
    private final long cents;
    private Money(long cents) { this.cents = cents; }
    static Money ofEuros(long euros) { return new Money(euros * 100); }
    static Money ofCents(long cents) { return new Money(cents); }
}

// Simple factory : un seul endroit qui choisit la classe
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

**Vous l'utilisez déjà :** `List.of()`, `Optional.of()`, `LocalDate.now()`, `Integer.valueOf()` (qui peut retourner un
objet mis en cache, ce qu'un constructeur ne peut pas faire).

**Piège :** aucune des deux ne fait partie des 23 patterns GoF. Ne les appelez pas « Factory Method » en entretien : c'est
la question suivante.

### Q11. 🟢 Quelle est la différence entre Factory Method et Abstract Factory ? {#factory-method-abstract-factory}

**En une phrase :** **Factory Method** laisse une sous-classe décider **un** produit à créer ; **Abstract Factory** crée
une **famille** de produits qui doivent aller ensemble.

**Analogie du quotidien :** Factory Method : chaque pizzeria d'une chaîne décide comment faire « sa pizza ». Abstract
Factory : une collection de meubles, où chaise, table et canapé sont du même style.

**Le problème :** sans Abstract Factory, on peut obtenir un bouton sombre à côté d'une case à cocher claire.

**Exemple :**

```java
// Factory Method : un produit, choisi par la sous-classe
abstract class DocumentExporter {
    abstract Exporter createExporter();
    void export(Document d) { createExporter().write(d); }
}
class PdfDocumentExporter extends DocumentExporter {
    Exporter createExporter() { return new PdfExporter(); }
}

// Abstract Factory : toute une famille assortie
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

**Vous l'utilisez déjà :** `Collection.iterator()` est une Factory Method. La `Connection` JDBC qui crée des `Statement`
assortis fonctionne comme une Abstract Factory.

**Piège :** réciter les deux définitions sans le mot « famille » sonne appris par cœur. Et ajouter un **nouveau produit**
à une Abstract Factory oblige à modifier toutes les factories.

### Q12. 🟢 Quand un Builder est-il préférable à de longs constructeurs ou à des setters ? {#builder-beat-telescoping-constructor-plain}

**En une phrase :** on fixe les éléments **par leur nom, un par un**, puis on appelle `build()` pour obtenir l'objet fini.

**Analogie du quotidien :** commander un sandwich : le pain, puis la garniture, puis la sauce, puis « c'est tout ».

**Le problème :** `new Pizza(12, true, false, true)` — quel `boolean` est lequel ? Cet empilement de constructeurs est dit
**télescopique**. Les setters se lisent bien mais laissent un objet à moitié rempli et modifiable.

**Exemple :**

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
            if (size == null) throw new IllegalStateException("size is required");  // les règles entre champs vont ici
            return new Pizza(this);
        }
    }
}
```

**Vous l'utilisez déjà :** `HttpRequest.newBuilder()`, `Stream.builder()`, le `@Builder` de Lombok.

**Piège :** sur une classe à deux champs, c'est du pur code répétitif ; un `record` suffit. Builder est rentable avec
beaucoup de valeurs optionnelles, des règles entre champs et un objet qui ne doit pas changer.

### Q13. 🟡 Quel est le piège de concurrence avec un Builder partagé ? {#concurrency-trap-shared-mutable-builder}

**En une phrase :** l'objet construit peut être immuable, mais le **builder ne l'est pas** : le partager entre threads
mélange leurs valeurs.

**Analogie du quotidien :** deux serveurs qui notent deux commandes sur la même page du carnet.

**Le problème :** quelqu'un garde un builder dans un champ « pour économiser de la mémoire ». Les appels simultanés
s'écrasent, sans aucune exception.

**Exemple :**

```java
class Client {
    private final RequestBuilder builder = new RequestBuilder();   // partagé : erreur

    Request forTenant(String tenant) {
        builder.header("X-Tenant", tenant);      // le thread B peut écraser ceci...
        return builder.build();                  // ...et le thread A envoie le tenant de B
    }
}
// Correction : créer un nouveau builder dans la méthode
Request forTenant(String tenant) { return new RequestBuilder().header("X-Tenant", tenant).build(); }
```

**Piège :** un builder est **à usage unique et mono-thread**. Le réutiliser pour éviter une allocation minuscule peut
divulguer les données d'un client à un autre.

### Q14. 🟢 Quand Prototype (le clonage) est-il préférable à `new` ? {#prototype-pattern-cloning-beat-calling}

**En une phrase :** créer un nouvel objet en **copiant** un objet existant et déjà configuré.

**Analogie du quotidien :** photocopier un formulaire rempli et ne changer que le nom.

**Le problème :** construire l'objet coûte cher (lectures en base, calculs lourds), ou bien on ne dispose que d'une
instance dont on ignore la classe exacte.

**Exemple :**

```java
class Report {
    private final String title;
    private final List<String> sections;
    Report(String title, List<String> sections) { this.title = title; this.sections = sections; }

    Report copy() { return new Report(title, new ArrayList<>(sections)); }   // copier aussi la liste
}

Report template = loadMonthlyTemplate();   // lent, fait une seule fois
Report january = template.copy();          // rapide
```

**Vous l'utilisez déjà :** `new ArrayList<>(other)` est un constructeur de copie. Le scope `prototype` de Spring n'a que
le nom en commun : il crée un nouveau bean à chaque fois, il n'en copie pas.

**Piège :** une **copie superficielle** copie les références : l'original et la copie partagent la même liste, et modifier
l'un modifie l'autre. `Object.clone()` est superficiel et malcommode : préférez une méthode ou un constructeur de copie
explicite.

## 3. Patterns de structure

Ils contrôlent **la façon d'assembler les objets**. Apprenez d'abord Adapter et Facade ; Decorator et Proxy se
ressemblent, lisez-les ensemble.

### Q15. 🟢 Comment Adapter relie-t-il deux interfaces incompatibles ? {#adapter-reconcile-two-incompatible-interfaces}

**En une phrase :** une petite classe qui **traduit** l'interface dont vous disposez en celle dont vous avez besoin.

**Analogie du quotidien :** un adaptateur de prise de voyage.

**Le problème :** une bibliothèque tierce a d'autres noms de méthodes et d'autres types que ceux attendus par votre code,
et vous ne pouvez pas la modifier.

**Exemple :**

```java
interface PaymentGateway { void pay(BigDecimal euros); }           // ce que notre code attend

class LegacyBankSdk { void makeTransfer(long cents) { /* ... */ } } // ce qu'on nous donne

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
  BankAdapter --> LegacyBankSdk : traduit vers
```

Un **adaptateur d'objet** (ci-dessus) contient l'objet adapté. Un **adaptateur de classe** en hérite, ce qui demande
l'héritage multiple de classes : en Java, on écrit donc presque toujours la forme objet.

**Vous l'utilisez déjà :** `Arrays.asList(array)`, `new InputStreamReader(inputStream)` (des octets vers des caractères).

**Piège :** adapter votre **propre** code pour masquer une interface mal conçue n'ajoute qu'une couche. Corrigez plutôt
l'interface.

### Q16. 🟢 Quel problème résout Facade ? {#specific-problem-facade-solve-complex}

**En une phrase :** une **méthode simple** devant un ensemble compliqué de classes.

**Analogie du quotidien :** le bouton de démarrage d'une voiture : il pilote pour vous l'essence, l'allumage et le
démarreur.

**Le problème :** chaque appelant doit apprendre le sous-système et appeler ses parties dans le bon ordre.

**Exemple :**

```java
class CheckoutFacade {
    private final Inventory inventory;
    private final Payments payments;
    private final Shipping shipping;
    // constructeur omis

    void checkout(Order order) {          // les appelants n'ont besoin que de ceci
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

**Vous l'utilisez déjà :** SLF4J est une façade devant les bibliothèques de logs ; `JdbcTemplate` cache les étapes de
JDBC.

**Piège :** une façade qui gagne un paramètre pour chaque option redevient le sous-système entier. Laissez les appelants
avancés utiliser le sous-système directement ; une façade simplifie, ce n'est pas une barrière de sécurité.

### Q17. 🟢 En quoi Decorator diffère-t-il de l'héritage ? {#decorator-differ-just-subclassing-add}

**En une phrase :** **envelopper** un objet dans un autre de même interface pour ajouter un comportement.

**Analogie du quotidien :** des couches de vêtements : un pull, puis un imperméable ; dessous, c'est toujours vous.

**Le problème :** avec des sous-classes il faut `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`... une
classe par combinaison.

**Exemple :**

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

Coffee order = new Sugar(new Milk(new SimpleCoffee()));   // 2.7, tous les mélanges, aucune nouvelle classe
```

```mermaid
flowchart LR
  Call["cost()"] --> Sugar --> Milk --> SimpleCoffee
```

**Vous l'utilisez déjà :** `new BufferedInputStream(new FileInputStream(f))`, `Collections.synchronizedList(list)`.

**Piège :** chaque couche garde la **même** interface. Si le nouveau comportement exige de nouvelles méthodes, Decorator
n'est pas le bon outil.

### Q18. 🟡 Quand empiler des Decorator devient-il pire que l'héritage ? {#stacking-decorators-become-worse-inheritance}

**En une phrase :** quand l'**ordre** des enveloppes compte et que rien ne vous l'indique.

**Analogie du quotidien :** les chaussettes puis les chaussures, ça marche ; l'inverse non, et personne ne l'a écrit.

**Le problème :** cinq enveloppes imbriquées, construites à différents endroits, sont difficiles à lire et à déboguer.

**Exemple :**

```java
Service a = new Caching(new Authorizing(real));   // bug : une réponse en cache saute le contrôle d'accès
Service b = new Authorizing(new Caching(real));   // correct : vérifier d'abord, puis utiliser le cache
// mêmes classes, les deux compilent
```

**Piège :** au-delà de trois ou quatre couches avec des règles d'ordre, construisez la chaîne dans **une seule** méthode
avec un commentaire expliquant pourquoi, ou utilisez une liste ordonnée explicite (voir S3).

### Q19. 🟢 Qu'est-ce qu'un Proxy, ses variantes, et en quoi diffère-t-il de Decorator ? {#proxy-variants-differ-decorator}

**En une phrase :** un remplaçant de même interface qui **contrôle l'accès** à l'objet réel.

**Analogie du quotidien :** un réceptionniste : vous lui parlez, et il décide quand et si vous voyez le directeur.

**Le problème :** on veut du chargement différé, des contrôles de droits, du cache ou des transactions sans mettre ce code
dans la classe.

| Variante | Ce qu'elle fait |
|---|---|
| **Virtuel** | ne crée l'objet coûteux qu'à la première utilisation |
| **De protection** | vérifie les droits avant de déléguer |
| **Distant** | représente un objet situé sur une autre machine |
| **Journalisation / cache** | trace les appels, ou répond sans appeler |

**Exemple :**

```java
interface Image { void display(); }
class RealImage implements Image {
    RealImage(String path) { /* lent : lit le fichier */ }
    public void display() { }
}
class LazyImage implements Image {
    private final String path;
    private RealImage real;
    LazyImage(String path) { this.path = path; }
    public void display() {
        if (real == null) real = new RealImage(path);   // chargée seulement si affichée (pas thread-safe)
        real.display();
    }
}
```

**Proxy ou Decorator :** le code se ressemble, l'**intention** diffère. Un Decorator ajoute un comportement que vous avez
choisi d'empiler ; un Proxy contrôle l'accès, souvent à l'insu de l'appelant.

**Vous l'utilisez déjà :** `@Transactional`, `@Cacheable`, `@Async` et les annotations de sécurité de Spring.

```mermaid
flowchart LR
  Appelant --> P["Proxy (JDK ou CGLIB)"] --> I["Intercepteur : transaction, cache, sécurité"] --> B[Bean réel]
```

```java
// Un proxy dynamique JDK qui chronomètre chaque appel
PaymentService proxy = (PaymentService) Proxy.newProxyInstance(
        PaymentService.class.getClassLoader(),
        new Class<?>[] { PaymentService.class },
        (p, method, args) -> {
            long t0 = System.nanoTime();
            try { return method.invoke(real, args); }
            finally { System.out.println(method.getName() + ": " + (System.nanoTime() - t0) + " ns"); }
        });
```

- **Proxy JDK :** exige une interface et génère une classe qui l'implémente. **CGLIB :** génère une **sous-classe** de la
  cible ; c'est le mode par défaut de Spring Boot.

**Piège :**

- **Auto-invocation :** `this.other()` à l'intérieur d'un bean **contourne** le proxy, donc `@Transactional`, `@Cacheable`
  et `@Async` ne s'appliquent pas. Déplacez la méthode dans un autre bean.
- CGLIB ne peut pas intercepter les méthodes `final` ou `private`, et la classe ne doit pas être `final`.
- Les classes `@Configuration` sont aussi proxifiées : c'est pourquoi appeler une méthode `@Bean` retourne la même
  instance.
- Une association Hibernate `LAZY` est un proxy, `getClass()` peut donc surprendre : utilisez `Hibernate.unproxy`.

Voir [Spring Q54, proxies JDK et CGLIB](spring-architecture.md#practical-jdk-dynamic-proxies-cglib) et
[Spring Q55, `@Transactional` et le proxy](spring-architecture.md#since-transactional-relies-proxy-pattern).

### Q20. 🟢 Qu'est-ce que Composite ? {#composite-pattern}

**En une phrase :** traiter de la même façon **un élément** et un **groupe d'éléments**.

**Analogie du quotidien :** un carton peut contenir des objets et d'autres cartons ; « combien ça pèse ? » vaut pour les
deux.

**Le problème :** un code rempli de `if (c'est un dossier) boucle... else ...` pour chaque opération sur un arbre.

**Exemple :**

```java
interface Node { long size(); }

record FileNode(long bytes) implements Node {
    public long size() { return bytes; }
}
record Folder(List<Node> children) implements Node {
    public long size() { return children.stream().mapToLong(Node::size).sum(); }   // la récursion fait le travail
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

**Vous l'utilisez déjà :** le DOM HTML, les arbres de composants React, `java.awt.Container`.

**Piège :** ne mettez pas `add()` et `remove()` sur l'interface commune : un fichier devrait lever une exception, ce qui
viole le L de SOLID.

### Q21. 🟡 Qu'est-ce que Bridge ? {#bridge-pattern}

**En une phrase :** quand une chose varie selon **deux axes indépendants**, on la sépare en deux hiérarchies reliées par
composition.

**Analogie du quotidien :** télécommandes et télés : tout modèle de télécommande marche avec toute marque de télé, et
chacun évolue seul.

**Le problème :** type de message (alerte, rappel) × canal (SMS, e-mail) donne `SmsAlert`, `EmailAlert`, `SmsReminder`,
`EmailReminder`... Le nombre se multiplie.

**Exemple :**

```java
interface Channel { void deliver(String text); }                    // axe 1 : comment envoyer
class Sms implements Channel { public void deliver(String t) { } }
class Email implements Channel { public void deliver(String t) { } }

abstract class Message {                                            // axe 2 : quoi envoyer
    protected final Channel channel;                                // le « pont »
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
  Message o-- Channel : pont
  Message <|-- Alert
  Message <|-- Reminder
  Channel <|.. Sms
  Channel <|.. Email
```

**Vous l'utilisez déjà :** JDBC : votre code utilise l'API JDBC, le pilote de chaque base est l'autre côté. SLF4J et ses
implémentations de logs.

**Piège :** face à Adapter : Bridge est **conçu dès le départ** pour que les deux côtés grandissent ; Adapter **répare**
une incompatibilité après coup. Avec un seul axe de variation, c'est Strategy qu'il faut.

### Q22. 🟡 Qu'est-ce que Flyweight ? {#flyweight-pattern}

**En une phrase :** **partager** des objets immuables identiques au lieu d'en créer des milliers de copies.

**Analogie du quotidien :** une bibliothèque : cent lecteurs se partagent quelques exemplaires au lieu d'imprimer chacun
le sien.

**Le problème :** un document d'un million de caractères n'a pas besoin d'un million d'objets « police ».

**Exemple :**

```java
record CharStyle(String font, int size) { }                  // partagé, immuable

class Styles {
    private static final Map<CharStyle, CharStyle> CACHE = new ConcurrentHashMap<>();
    static CharStyle of(String font, int size) {
        return CACHE.computeIfAbsent(new CharStyle(font, size), k -> k);
    }
}

record Glyph(char c, int x, int y, CharStyle style) { }      // position propre, style partagé
```

La partie partagée (police, taille) est l'état **intrinsèque** ; ce qui change à chaque usage (la position) est l'état
**extrinsèque**.

**Vous l'utilisez déjà :** `Integer.valueOf` met en cache -128 à 127, c'est pourquoi `==` sur des `Integer` marche pour
127 et échoue pour 128. Le pool de chaînes suit la même idée.

**Piège :** c'est une optimisation mémoire : mesurez d'abord. Les objets partagés doivent être immuables, et un cache sans
limite est lui-même une fuite mémoire.

## 4. Patterns de comportement

Ils contrôlent **la façon dont les objets se répartissent le travail et se parlent**. Apprenez d'abord Strategy, Template
Method et Observer : ils sont partout.

### Q23. 🟢 Qu'apporte Strategy par rapport à un gros `if`/`switch` ? {#strategy-buy-large-switch-behavior}

**En une phrase :** mettre chaque variante d'un algorithme dans sa propre classe, et **brancher** celle que l'on veut.

**Analogie du quotidien :** aller à l'aéroport : bus, taxi ou vélo. Même but, des moyens interchangeables.

**Le problème :** chaque nouvelle variante oblige à modifier un `if`/`else` qui grossit, au risque de casser les branches
qui marchent.

**Exemple :**

```java
interface DiscountStrategy { BigDecimal apply(BigDecimal price); }
class NoDiscount implements DiscountStrategy { public BigDecimal apply(BigDecimal p) { return p; } }
class VipDiscount implements DiscountStrategy {
    public BigDecimal apply(BigDecimal p) { return p.multiply(new BigDecimal("0.90")); }
}

class Checkout {
    private final DiscountStrategy discount;                 // aucun if/switch ici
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

Quand une variante tient en une ligne, une lambda suffit :

```java
Map<String, UnaryOperator<BigDecimal>> discounts = Map.of(
        "VIP",   a -> a.multiply(new BigDecimal("0.90")),
        "STAFF", a -> a.multiply(new BigDecimal("0.80")));
BigDecimal price = discounts.getOrDefault(type, UnaryOperator.identity()).apply(amount);
```

**Vous l'utilisez déjà :** `Comparator` (tri), `RejectedExecutionHandler` (pool de threads), les beans Spring injectés en
`Map<String, Strategy>` ([Spring Q110](spring-architecture.md#strategy-pattern-spring-beans-simple)).

**Piège :** citez le **bénéfice** (ajouter une variante sans modifier, tester chacune seule), pas seulement le nom. Et
voyez la question suivante.

### Q24. 🟡 Quand Strategy est-il plus complexe qu'un simple `if`/`switch` ? {#introducing-strategy-add-more-complexity}

**En une phrase :** quand il n'y a que deux ou trois variantes minuscules et stables.

**Analogie du quotidien :** embaucher trois spécialistes pour actionner trois interrupteurs.

**Le problème :** la logique est éparpillée dans plusieurs fichiers, et le lecteur doit sauter partout pour comprendre ce
que fait chaque option.

**Exemple :**

```java
double shipping(String method) {          // très bien tel quel
    return switch (method) {
        case "STANDARD"  -> 5.0;
        case "EXPRESS"   -> 15.0;
        case "OVERNIGHT" -> 30.0;
        default -> throw new IllegalArgumentException(method);
    };
}
```

Utilisez Strategy quand les variantes **continuent d'arriver** (plugins, règles par client) ou que chacune a une vraie
logique et ses propres tests. Pour un ensemble fermé de types, une interface `sealed` avec un `switch` exhaustif fait
signaler les cas manquants par le compilateur.

**Piège :** « zéro condition » n'est pas un objectif.

### Q25. 🟢 Que corrige Template Method ? {#template-method-fix-differ-just}

**En une phrase :** la classe mère fixe l'**ordre des étapes** ; les sous-classes remplissent certaines étapes.

**Analogie du quotidien :** la recette du thé ou du café : bouillir l'eau, ajouter *quelque chose*, verser. Seul le milieu
change.

**Le problème :** plusieurs classes recopient la même séquence, et quelqu'un finit par oublier l'étape de validation.

**Exemple :**

```java
abstract class DataImporter {
    final void run(File f) {              // le squelette fixe : final, personne ne le réordonne
        Data raw = read(f);
        Data valid = validate(raw);
        persist(valid);
    }
    abstract Data read(File f);           // obligatoire
    Data validate(Data d) { return d; }   // « hook » : peut être redéfini
    abstract void persist(Data d);
}
class CsvImporter extends DataImporter {
    Data read(File f) { /* lire le CSV */ return null; }
    void persist(Data d) { }
}
```

```mermaid
flowchart LR
  R["run()"] --> A["read (sous-classe)"] --> B["validate (hook)"] --> C["persist (sous-classe)"]
```

**Vous l'utilisez déjà :** `AbstractList`, `HttpServlet.service()` qui appelle vos `doGet`/`doPost`. `JdbcTemplate` suit la
même idée, avec une lambda à la place d'une sous-classe.

**Piège :** oublier `final` permet à une sous-classe de remplacer toute la séquence. Le pattern repose sur l'héritage :
si les étapes varient indépendamment, passez plutôt des Strategy.

### Q26. 🟢 Comment Observer découple-t-il émetteurs et abonnés ? {#observer-decouple-publishers-subscribers-classic}

**En une phrase :** un objet tient une **liste d'abonnés** et les prévient tous quand quelque chose arrive.

**Analogie du quotidien :** une newsletter : on s'abonne, on reçoit chaque numéro, on peut se désabonner.

**Le problème :** `OrderService` ne devrait pas connaître l'e-mail, l'analytique et le stock, ni être modifié pour chaque
nouveau venu.

**Exemple :**

```java
interface OrderListener { void onOrderPlaced(Order o); }

class OrderService {
    private final List<OrderListener> listeners = new CopyOnWriteArrayList<>();
    void subscribe(OrderListener l)   { listeners.add(l); }
    void unsubscribe(OrderListener l) { listeners.remove(l); }   // facile à oublier
    void place(Order o)               { listeners.forEach(l -> l.onOrderPlaced(o)); }
}

orders.subscribe(o -> emailService.confirm(o));
```

```mermaid
sequenceDiagram
  OrderService->>EmailListener: onOrderPlaced
  OrderService->>StockListener: onOrderPlaced
```

**Vous l'utilisez déjà :** les écouteurs d'événements d'interface graphique, le `@EventListener` de Spring.

**Piège :** par défaut les appels sont **synchrones** : un abonné lent ou défaillant ralentit ou casse `place`. Et oublier
de se désabonner fait fuir la mémoire (question suivante).

### Q27. 🟡 Que se passe-t-il quand les abonnés Observer ne sont jamais désinscrits ? {#happens-observer-subscribers-never-unregistered}

**En une phrase :** l'émetteur garde une référence vers eux, le ramasse-miettes **ne peut donc pas les libérer**.

**Analogie du quotidien :** les journaux qui s'empilent pour un locataire parti sans résilier.

**Le problème :** la mémoire croît lentement jusqu'à un `OutOfMemoryError`, des jours plus tard, sans erreur avant.

**Exemple :**

```java
class ScreenController implements OrderListener {
    private final OrderService orders;
    ScreenController(OrderService orders) { this.orders = orders; orders.subscribe(this); }
    public void onOrderPlaced(Order o) { }
    void close() { orders.unsubscribe(this); }   // sans cela, chaque écran fermé reste en mémoire
}
```

**Piège :** aucune pile d'appels ne désigne la cause : il faut un **heap dump** (une photo de la mémoire) pour voir la
liste d'abonnés retenir des milliers d'objets (voir S2).

### Q28. 🟢 Qu'est-ce qu'Iterator ? {#iterator-pattern}

**En une phrase :** parcourir une collection **un élément à la fois** sans savoir comment elle est stockée.

**Analogie du quotidien :** le bouton « suivant » d'une télécommande : peu importe comment les chaînes sont rangées.

**Le problème :** les appelants devraient savoir s'il s'agit d'un tableau, d'un arbre ou de résultats d'API paginés.

**Exemple :**

```java
class PagedOrders implements Iterable<Order> {          // cache la pagination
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

**Vous l'utilisez déjà :** chaque boucle `for (x : list)`.

**Piège :** supprimer dans une `ArrayList` pendant un for-each lève `ConcurrentModificationException` ; utilisez
`list.removeIf(...)`.

### Q29. 🟢 Qu'apporte Command au-delà de l'appel direct d'une méthode ? {#command-buy-beyond-just-call}

**En une phrase :** transformer une action en **objet**, pour pouvoir la conserver, la mettre en file, la tracer ou
l'annuler.

**Analogie du quotidien :** le bon de commande au restaurant : le serveur l'écrit, le cuisinier l'exécute plus tard.

**Le problème :** un appel de méthode a lieu tout de suite puis disparaît ; on ne peut ni le rejouer ni le défaire.

**Exemple :**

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
  Bouton --> Command["Objet Command"] --> Receiver[Document]
  Command --> History
```

**Vous l'utilisez déjà :** les `Runnable` et `Callable` soumis à un executor.

**Piège :** pour une action ponctuelle jamais mise en file, tracée ou annulée, c'est de la cérémonie.

### Q30. 🟢 En quoi State diffère-t-il de Strategy ? {#state-differ-strategy-given-class}

**En une phrase :** avec State, un objet **change de comportement quand sa situation change**.

**Analogie du quotidien :** un distributeur automatique : le même bouton agit différemment avant et après avoir mis une
pièce.

**Le problème :** un `switch (status)` répété dans chaque méthode, et une action interdite (expédier avant de payer) passe
entre les mailles.

**Exemple :**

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
// dans Order :  void pay() { state = state.pay(this); }
```

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Paid : pay
  Paid --> Shipped : ship
```

**State ou Strategy :** même forme. **Strategy** est choisi de **l'extérieur** et reste en général. **State** change **de
lui-même**, et chaque état connaît le suivant.

**Piège :** pour deux ou trois états simples, un `enum` avec un `switch` est plus clair. Un objet état qui contient les
données d'une commande ne doit pas être partagé.

### Q31. 🟢 Qu'est-ce que Chain of Responsibility, et où l'utilisez-vous déjà ? {#chain-responsibility-right-fit-already}

**En une phrase :** faire passer une demande dans une **file de gestionnaires** ; chacun la traite ou la transmet.

**Analogie du quotidien :** le support client : niveau 1, puis niveau 2, puis le spécialiste.

**Le problème :** une méthode géante qui fait authentification, limitation de débit et journalisation, impossible à
réordonner ou réutiliser.

**Exemple :**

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

**Vous l'utilisez déjà :** les filtres servlet, la chaîne de filtres de Spring Security, les middlewares Express.

**Piège :** l'ordre compte et rien ne le vérifie ; oublier `next.run()` avale silencieusement la demande. Contrairement à
un Decorator, un gestionnaire **peut arrêter** la chaîne.

### Q32. 🟡 Qu'est-ce que Mediator ? {#mediator-pattern}

**En une phrase :** les objets parlent à **un coordinateur** au lieu de se parler entre eux.

**Analogie du quotidien :** le contrôle aérien : les avions ne négocient pas entre eux.

**Le problème :** si chaque composant connaît tous les autres, 10 composants peuvent donner 45 liens.

**Exemple :**

```java
class ChatRoom {                                  // le médiateur
    private final List<User> users = new ArrayList<>();
    void join(User u) { users.add(u); }
    void send(User from, String msg) {
        users.stream().filter(u -> u != from).forEach(u -> u.receive(msg));
    }
}
class User {
    private final ChatRoom room;
    User(ChatRoom room) { this.room = room; room.join(this); }
    void say(String msg) { room.send(this, msg); }   // ne connaît que le salon
    void receive(String msg) { }
}
```

```mermaid
flowchart TD
  A[User A] <--> R[ChatRoom]
  B[User B] <--> R
  C[User C] <--> R
```

**Vous l'utilisez déjà :** le `DispatcherServlet` de Spring qui coordonne contrôleurs et vues ; un composant formulaire
qui coordonne ses champs.

**Piège :** le médiateur peut devenir une « god class » qui sait tout. Face à Observer : Observer ne fait que diffuser ; un
Mediator contient les **règles de coordination**.

### Q33. 🟡 Qu'est-ce que Memento ? {#memento-pattern}

**En une phrase :** enregistrer une **photo** de l'état d'un objet pour le restaurer, sans exposer son intérieur.

**Analogie du quotidien :** un point de sauvegarde dans un jeu vidéo.

**Le problème :** annuler exige l'ancien état, mais rendre tous les champs publics casse l'encapsulation.

**Exemple :**

```java
class Editor {
    private String text = "";
    private int cursor = 0;

    record Snapshot(String text, int cursor) { }          // le memento, immuable

    void type(String s) { text += s; cursor = text.length(); }
    Snapshot save()            { return new Snapshot(text, cursor); }
    void restore(Snapshot s)   { text = s.text(); cursor = s.cursor(); }
}

var history = new ArrayDeque<Editor.Snapshot>();
history.push(editor.save());
editor.type("oops");
editor.restore(history.pop());
```

**Vous l'utilisez déjà :** les savepoints d'une base de données suivent la même idée.

**Piège :** beaucoup de grosses photos consomment la mémoire : limitez l'historique. Face à l'annulation par Command :
Command **inverse l'action**, Memento **restaure l'état** (plus simple quand l'action est difficile à inverser).

### Q34. 🔴 Qu'est-ce que Visitor, et quand vaut-il mieux que des méthodes sur les nœuds de l'arbre ? {#composite-plus-visitor-tree-shaped}

**En une phrase :** garder une **opération** hors des classes sur lesquelles elle travaille, pour ajouter des opérations
sans les modifier.

**Analogie du quotidien :** un inspecteur des impôts visite chaque boutique ; les boutiques n'apprennent pas le droit
fiscal.

**Le problème :** un arbre construit avec [Q20](#composite-pattern) a besoin de taxe, d'affichage, d'export... et chacun ajoute
une méthode à toutes les classes de nœuds.

**Exemple :**

```java
interface Node { void accept(Visitor v); }
interface Visitor { void visit(LineItem i); void visit(Group g); }

record LineItem(double price) implements Node { public void accept(Visitor v) { v.visit(this); } }
record Group(List<Node> children) implements Node { public void accept(Visitor v) { v.visit(this); } }

class TaxVisitor implements Visitor {                   // une nouvelle opération ; nœuds intacts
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

**Le compromis :**

| Ce qui change souvent | Meilleur choix |
|---|---|
| de nouvelles **opérations**, types de nœuds stables | Visitor |
| de nouveaux **types de nœuds**, opérations stables | méthodes sur les nœuds (sinon tous les visitors sont à modifier) |

**Vous l'utilisez déjà :** `Files.walkFileTree` avec un `FileVisitor`. En Java 21, une interface `sealed` avec un `switch`
à pattern matching remplace souvent Visitor avec moins de code.

**Piège :** l'aller-retour `accept` / `visit` est difficile à lire ; ne l'utilisez pas pour une seule opération.

### Q35. 🔴 Qu'est-ce qu'Interpreter ? {#interpreter-pattern}

**En une phrase :** représenter les règles d'un **mini-langage** par des objets capables de s'évaluer.

**Analogie du quotidien :** lire une partition : chaque symbole a un sens, et leur combinaison donne un air.

**Le problème :** le métier veut combiner des règles comme « VIP et montant supérieur à 100 » sans nouveau code à chaque
fois.

**Exemple :**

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

**Vous l'utilisez déjà :** `java.util.regex.Pattern`, Spring Expression Language.

**Piège :** c'est rarement la bonne réponse : pour une vraie grammaire, utilisez une bibliothèque de parsing ou un langage
d'expressions existant. N'évaluez jamais une saisie non fiable avec un langage puissant.

## 5. Patterns applicatifs

Hors GoF, mais présents dans toute application d'entreprise. Apprenez d'abord MVC, DTO et Repository.

### Q36. 🟢 Qu'est-ce que MVC ? {#mvc-pattern}

**En une phrase :** découper une fonctionnalité visible en **Modèle** (données et règles), **Vue** (ce qui est affiché) et
**Contrôleur** (reçoit les entrées et coordonne).

**Analogie du quotidien :** au restaurant, le serveur (Contrôleur) prend la commande, la cuisine (Modèle) prépare, et
l'assiette (Vue) est ce que vous voyez.

**Le problème :** SQL, règles métier et HTML dans un seul fichier : tout changement met tout en danger.

**Exemple :**

```java
@Controller
class OrderController {                                   // Contrôleur
    private final OrderService orders;
    OrderController(OrderService orders) { this.orders = orders; }

    @GetMapping("/orders/{id}")
    String show(@PathVariable long id, Model model) {
        model.addAttribute("order", orders.find(id));     // données du Modèle
        return "order";                                   // Vue : le template order.html
    }
}
```

```mermaid
flowchart LR
  Utilisateur --> Controller --> Model
  Controller --> View --> Utilisateur
```

**Vous l'utilisez déjà :** Spring MVC. Dans une API REST, la « vue » est le JSON.

**Piège :** les **contrôleurs obèses**. Un contrôleur traduit HTTP ; les règles métier vont dans le modèle ou la couche
service.

### Q37. 🟢 Qu'est-ce qu'un DTO ? {#dto-pattern}

**En une phrase :** un **Data Transfer Object** (objet de transfert de données) est un objet simple qui transporte
exactement les données franchissant une frontière, par exemple le JSON de votre API.

**Analogie du quotidien :** une carte de visite : elle donne ce dont les autres ont besoin, pas tout votre dossier.

**Le problème :** retourner l'entité de base de données expose `passwordHash`, et renommer une colonne casse tous les
clients.

**Exemple :**

```java
@Entity class User { Long id; String email; String passwordHash; }   // forme en base

record UserDto(Long id, String email) {                             // forme dans l'API
    static UserDto from(User u) { return new UserDto(u.id, u.email); }
}

@GetMapping("/users/{id}")
UserDto get(@PathVariable Long id) { return UserDto.from(service.find(id)); }
```

**Vous l'utilisez déjà :** les records de requête et de réponse d'un contrôleur REST.

**Piège :** des DTO entre classes d'une même couche, c'est du travail inutile. En entrée, un DTO empêche aussi un client
de fixer des champs comme `isAdmin` (**mass assignment**, affectation massive).

### Q38. 🟢 Quelle est la différence entre DAO et Repository ? {#dao-repository-pattern}

**En une phrase :** les deux cachent la base ; un **DAO** (Data Access Object) parle en **tables et requêtes**, un
**Repository** se comporte comme une **collection d'objets métier**.

**Analogie du quotidien :** DAO : les codes d'étagères d'un entrepôt. Repository : demander au bibliothécaire « les livres
empruntés sur ma carte ».

**Le problème :** du SQL éparpillé dans le code métier se teste et se modifie mal.

**Exemple :**

```java
class OrderDao {                                        // proche de la base
    void insertOrderRow(OrderRow row) { /* SQL */ }
    void insertLineRow(LineRow row)   { /* SQL */ }
}

interface OrderRepository {                             // proche du métier
    Optional<Order> findById(OrderId id);
    void save(Order order);                             // enregistre la commande et ses lignes ensemble
}
```

```mermaid
flowchart LR
  Service --> Repository --> ORM["DAO / JPA / SQL"] --> DB[(Base de données)]
```

**Vous l'utilisez déjà :** le `JpaRepository` de Spring Data.

**Piège :** un repository générique exposant toutes les requêtes fait refuir la base dans le code métier. Un Repository
au-dessus d'un ORM qui n'ajoute rien peut être omis ou réduit au minimum.

### Q39. 🟢 Qu'est-ce que le pattern Null Object ? {#null-object-pattern}

**En une phrase :** au lieu de `null`, passer un objet qui **ne fait rien, sans danger**.

**Analogie du quotidien :** un répondeur en mode « ne pas déranger » plutôt que pas de téléphone du tout.

**Le problème :** des `if (notifier != null)` partout, et un seul oubli donne une `NullPointerException`.

**Exemple :**

```java
interface Notifier { void send(String msg); }
class EmailNotifier implements Notifier { public void send(String m) { /* ... */ } }
class NoNotifier implements Notifier    { public void send(String m) { /* rien */ } }

class Checkout {
    private final Notifier notifier;                  // jamais null
    Checkout(Notifier notifier) { this.notifier = notifier; }
    void done() { notifier.send("Thanks"); }          // aucune vérification
}
```

**Vous l'utilisez déjà :** `Collections.emptyList()`, un logger inactif.

**Piège :** il peut **masquer des erreurs**. Si l'absence est un bug, échouez bruyamment. Pour « peut-être aucun
résultat », retournez un `Optional`.

### Q40. 🟡 Qu'est-ce que le pattern Specification ? {#specification-pattern}

**En une phrase :** chaque règle métier est un objet qui répond **oui ou non**, et les règles se combinent avec et, ou,
non.

**Analogie du quotidien :** les filtres d'une boutique en ligne que l'on coche et combine.

**Le problème :** `findActiveVipWithBigOrders`, `findActiveVip`, `findVipWithBigOrders`... une méthode par combinaison.

**Exemple :**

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

**Vous l'utilisez déjà :** `Predicate`, et la `Specification<T>` de Spring Data qui construit des requêtes de la même façon.

**Piège :** un `Predicate` en mémoire charge toutes les lignes avant de filtrer ; pour de gros volumes, utilisez une
spécification traduite en SQL.

### Q41. 🟡 Qu'est-ce qu'Object Pool ? {#object-pool-pattern}

**En une phrase :** garder un ensemble d'objets coûteux prêts à l'emploi, en **emprunter** un, puis le **rendre**.

**Analogie du quotidien :** les vélos en libre-service d'une station.

**Le problème :** ouvrir une connexion à la base demande des allers-retours réseau ; le faire à chaque requête est lent et
peut saturer la base.

**Exemple :**

```java
class Pool<T> {
    private final BlockingQueue<T> free;
    Pool(Collection<T> items) { free = new ArrayBlockingQueue<>(items.size(), false, items); }
    T borrow() throws InterruptedException { return free.take(); }   // attend s'il n'y en a plus
    void giveBack(T item) { free.add(item); }
}

T c = pool.borrow();
try { use(c); }
finally { pool.giveBack(c); }          // toujours
```

```mermaid
flowchart LR
  Request -->|emprunte| Pool -->|rend| Pool
```

**Vous l'utilisez déjà :** HikariCP (connexions JDBC), les pools de threads.

**Piège :** ne pas rendre un objet (une **fuite**) vide le pool et tout le monde attend. Utilisez `try`/`finally`, un
délai maximal, et réinitialisez l'état avant réutilisation. Ne mettez pas en pool des objets bon marché : la JVM les
alloue plus vite.

## 6. Patterns de concurrence

Des façons de faire plusieurs choses à la fois sans danger. Apprenez d'abord Thread Pool : les deux autres s'appuient
dessus.

### Q42. 🟢 Qu'est-ce qu'un Thread Pool ? {#thread-pool-pattern}

**En une phrase :** une équipe fixe de threads qui prend les tâches dans une file, au lieu de créer un thread par tâche.

**Analogie du quotidien :** trois caisses au supermarché et une seule file de clients.

**Le problème :** les threads système coûtent cher ; 10 000 requêtes créant 10 000 threads peuvent faire tomber le service.

**Exemple :**

```java
ExecutorService pool = new ThreadPoolExecutor(
        4, 4, 0, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),                        // file bornée
        new ThreadPoolExecutor.CallerRunsPolicy());           // si pleine, l'appelant fait le travail

pool.submit(() -> sendInvoice(order));
pool.shutdown();
```

```mermaid
flowchart LR
  Tasks --> Q[(File)] --> T1[Thread 1]
  Q --> T2[Thread 2]
  Q --> T3[Thread 3]
```

**Vous l'utilisez déjà :** les threads de requêtes de Tomcat, `@Async`, `ForkJoinPool.commonPool()`.

**Piège :** `Executors.newFixedThreadPool` a une file **non bornée** : sous charge, la mémoire croît jusqu'au crash. Les
**threads virtuels** de Java 21 sont bon marché et ne doivent pas être mis en pool.

### Q43. 🟡 Qu'est-ce que Producteur-Consommateur ? {#producer-consumer-pattern}

**En une phrase :** certaines parties **produisent** du travail, d'autres le **consomment**, avec une file entre les deux.

**Analogie du quotidien :** le rail à bons d'une cuisine : les serveurs accrochent, les cuisiniers prennent à leur rythme.

**Le problème :** un producteur rapide submerge un consommateur lent, ou les deux se bloquent en s'attendant.

**Exemple :**

```java
BlockingQueue<Order> queue = new ArrayBlockingQueue<>(100);

Runnable producer = () -> {
    try { queue.put(nextOrder()); }          // attend si pleine : c'est la « contre-pression » (backpressure)
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
Runnable consumer = () -> {
    try { while (true) process(queue.take()); }   // attend si vide
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
```

```mermaid
flowchart LR
  Producer -->|put| Q[(File bornée)] -->|take| Consumer
```

**Vous l'utilisez déjà :** à l'intérieur de tout pool de threads ; entre services avec Kafka ou RabbitMQ.

**Piège :** une file en mémoire est perdue au redémarrage. Si les messages doivent survivre, utilisez un broker.

### Q44. 🟡 Que sont Future et Promise ? {#future-promise-pattern}

**En une phrase :** un objet qui représente un résultat **pas encore prêt**.

**Analogie du quotidien :** le bipeur d'un stand de restauration : vous attendez ailleurs, il sonne quand c'est prêt.

**Le problème :** appeler deux services lents l'un après l'autre additionne leurs durées.

**Exemple :**

```java
var price = CompletableFuture.supplyAsync(() -> priceService.get(id), pool);
var stock = CompletableFuture.supplyAsync(() -> stockService.get(id), pool);

var page = price.thenCombine(stock, ProductPage::new)    // les deux tournent en même temps
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(e -> ProductPage.unavailable())
        .join();
```

```mermaid
flowchart LR
  Start --> price --> Combine
  Start --> stock --> Combine --> ProductPage
```

Un **Future** est le côté lecture (« donne-moi le résultat ») ; une **Promise** est le côté écriture qui le complète. Le
`CompletableFuture` de Java est les deux.

**Vous l'utilisez déjà :** les `Promise` et `async`/`await` de JavaScript.

**Piège :** appeler `get()`/`join()` tout de suite redevient séquentiel. Sans executor, `supplyAsync` utilise le pool
commun partagé, que des appels bloquants peuvent affamer.

## 7. Patterns distribués

Pour les systèmes faits de plusieurs services, où le réseau tombe en panne. Versions courtes ici, avec des liens vers le
traitement complet. Apprenez d'abord Circuit Breaker.

### Q45. 🟡 Qu'est-ce qu'un Circuit Breaker ? {#circuit-breaker}

**En une phrase :** après trop d'échecs, **cesser d'appeler** le service en panne un moment et échouer vite.

**Analogie du quotidien :** un disjoncteur électrique : il coupe le courant avant que la maison brûle.

**Le problème :** chaque requête attend le timeout d'un service mort, les threads s'accumulent, et votre service meurt
aussi.

**Exemple :**

```java
@CircuitBreaker(name = "payments", fallbackMethod = "later")      // Resilience4j
PaymentResult charge(Payment p) { return paymentClient.charge(p); }

PaymentResult later(Payment p, Throwable cause) { return PaymentResult.pending(); }
```

```mermaid
stateDiagram-v2
  Closed --> Open : trop d'échecs
  Open --> HalfOpen : après une pause
  HalfOpen --> Closed : les appels test réussissent
  HalfOpen --> Open : les appels test échouent
```

**Closed** (fermé) = les appels passent ; **Open** (ouvert) = rejetés immédiatement ; **HalfOpen** = quelques appels test.

**Piège :** il ne remplace pas les timeouts, et le repli doit être honnête (ne jamais annoncer un paiement comme fait).
Traitement complet : [Spring Q98](spring-architecture.md#circuit-breaker-pattern-service-need).

### Q46. 🔴 Qu'est-ce qu'une Saga ? {#saga-pattern}

**En une phrase :** une transaction sur plusieurs services faite par **étapes**, chacune avec une **étape d'annulation**.

**Analogie du quotidien :** réserver un voyage : si l'hôtel échoue, vous annulez le vol déjà réservé.

**Le problème :** chaque service a sa propre base, il n'existe donc pas de `ROLLBACK` unique.

**Exemple :**

```java
void placeOrder(Order o) {
    payments.charge(o);
    try {
        inventory.reserve(o);
    } catch (OutOfStockException e) {
        payments.refund(o);              // action compensatrice
        orders.cancel(o);
    }
}
```

Ceci montre l'idée ; une vraie saga enregistre sa progression pour reprendre après un crash.

```mermaid
flowchart LR
  Charge --> Reserve --> Ship
  Reserve -. échec .-> Refund
```

**Orchestration :** un coordinateur appelle les étapes. **Chorégraphie :** chaque service réagit à l'événement du
précédent.

**Piège :** les autres voient l'état intermédiaire, et les étapes peuvent s'exécuter deux fois : rendez-les
**idempotentes** (les exécuter deux fois a le même effet qu'une). Traitement complet :
[System Design Q67](system-design.md#two-phase-commit-sagas-keep).

### Q47. 🔴 Qu'est-ce que la Transactional Outbox ? {#transactional-outbox}

**En une phrase :** écrire le message dans une **table, dans la même transaction** que vos données, et l'envoyer ensuite.

**Analogie du quotidien :** déposer une lettre dans la bannette de départ en classant le contrat ; le coursier la prend
plus tard.

**Le problème :** enregistrer en base et publier sur Kafka concernent deux systèmes : un crash entre les deux en perd un.

**Exemple :**

```java
@Transactional
void place(Order o) {
    orderRepository.save(o);
    outboxRepository.save(new OutboxMessage("order-placed", toJson(o)));   // même commit
}
// un relais séparé lit la table outbox et publie sur Kafka
```

```mermaid
flowchart LR
  Service -->|une transaction| DB[(commandes + outbox)]
  DB --> Relay --> Kafka
```

**Piège :** le relais peut envoyer un message deux fois, les consommateurs doivent donc être idempotents. Traitement
complet : [Spring Q104](spring-architecture.md#kafkalistener-spring-kafka-outbox).

### Q48. 🔴 Qu'est-ce que CQRS ? {#cqrs-pattern}

**En une phrase :** **Command Query Responsibility Segregation** : un modèle pour **écrire**, un autre pour **lire**.

**Analogie du quotidien :** les livres de comptes d'une boutique et sa vitrine : organisés pour des usages différents.

**Le problème :** un modèle réglé pour des écritures sûres est lent et malcommode pour des écrans complexes.

**Exemple :**

```java
class OrderCommands {                                   // écritures : règles et cohérence
    void place(PlaceOrder cmd) { /* valider, enregistrer, publier un événement */ }
}
class OrderQueries {                                    // lectures : vue prête, sans règles
    List<OrderSummary> forCustomer(String id) { return summaryTable.findByCustomer(id); }
}
```

```mermaid
flowchart LR
  Command --> W[(Base d'écriture)] -->|événements| R[(Base de lecture)] --> Query
```

**Piège :** avec des bases séparées, le côté lecture est **un peu en retard** (cohérence à terme). Inutile pour du simple
CRUD. Voir [System Design P6](system-design.md#topic-architecture).

## 8. Jugement de conception

Savoir quand **ne pas** utiliser un pattern est ce que les entretiens testent chez les seniors. À lire après les patterns.

### Q49. 🟡 Qu'est-ce que le piège du « modèle de domaine anémique » ? {#anemic-domain-model-trap-uncritical}

**En une phrase :** des objets métier qui ne contiennent que des données, pendant que toutes les règles vivent ailleurs.
(**Modèle de domaine** = les classes qui représentent le métier ; **anémique** = sans vie.)

**Analogie du quotidien :** un coffre sans serrure, qui compte sur chacun pour respecter les règles.

**Le problème :** n'importe quel code peut mettre l'objet dans un état impossible.

**Exemple :**

```java
// Anémique : rien n'empêche un état faux
class Order { List<Item> items; String status; }
class OrderService { void markShipped(Order o) { o.status = "SHIPPED"; } }   // même sans article

// Riche : l'objet se protège
class Order {
    private final List<Item> items = new ArrayList<>();
    private Status status = Status.NEW;
    void markShipped() {
        if (items.isEmpty()) throw new IllegalStateException("cannot ship an empty order");
        status = Status.SHIPPED;
    }
}
```

**Piège :** déplacer la logique dans des classes Strategy ou service peut être un bon découplage, ou vider l'objet.
Demandez-vous : « **qui peut mettre cet objet dans un état invalide ?** »

### Q50. 🔴 Quand un pattern est-il de la sur-ingénierie, et comment en décider en revue de code ? {#design-pattern-engineering-right-call}

**En une phrase :** quand il prépare un changement dont personne ne peut montrer qu'il arrive.

**Analogie du quotidien :** construire une autoroute à six voies vers une maison avec une seule voiture.

**Le problème :** chaque lecteur doit comprendre la couche en plus, puis découvre qu'elle ne sert à rien.

**Exemple :**

```java
// Sur-conçu
interface PaymentProvider { Receipt charge(Money m); }   // une implémentation
class PaymentProviderFactory { }                         // qui crée cette unique implémentation

// Bien dimensionné : une classe simple jusqu'à ce qu'un second cas soit réel
class StripeClient { Receipt charge(Money m) { return null; } }
```

**En revue, demandez :** quel est le second cas réel ? Prévu ou imaginé ? L'erreur inverse existe aussi : trois branches
`if` presque identiques qui se répètent déjà méritent le refactoring maintenant.

**Piège :** « c'est plus flexible » n'est pas un argument sans besoin nommé (voir S4). Une interface à une vraie frontière
(une API externe que l'on simule dans les tests) se justifie avec une seule implémentation.

### Q51. 🔴 Quel lien entre les patterns GoF et les Repository, Factory et Aggregate du DDD ? {#gof-creational-structural-patterns-relate}

**En une phrase :** le **DDD** (Domain-Driven Design : modéliser le code autour du métier) réutilise ces idées pour des
rôles précis.

| Terme DDD | En clair | Idée GoF la plus proche |
|---|---|---|
| **Aggregate** | un groupe d'objets modifiés ensemble via une « racine » qui fait respecter les règles | aucune : c'est une frontière de cohérence |
| **Factory** | construit un Aggregate valide dès le départ | Factory / Builder |
| **Repository** | charge et enregistre des Aggregates entiers, comme une collection | une Facade sur la persistance |

**Exemple :**

```java
class Order {                                   // racine d'Aggregate : seule façon de modifier ses lignes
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
  Factory -->|crée| A["Order (racine) + OrderLines"]
  Repository -->|charge et enregistre| A
```

**Piège :** un repository par **Aggregate**, pas par table : un `OrderLineRepository` séparé permet de contourner les
règles.

### Q52. 🔴 Concevez une architecture de plugins avec Strategy, Factory et un registre. {#design-plugin-architecture-using-strategy}

**En une phrase :** un contrat commun, une table des implémentations, et un seul endroit qui choisit la bonne.

**Analogie du quotidien :** une perceuse : une forme d'emmanchement, beaucoup de forets, on prend celui qu'il faut.

Trois éléments :

1. **Contrat** (Strategy) : l'interface que tout plugin implémente.
2. **Registre :** où les plugins sont listés par clé, sans modifier le code hôte (`Map<String, Plugin>` de Spring,
   `ServiceLoader` de Java).
3. **Recherche** (Factory) : retourne le plugin d'une clé.

**Exemple :**

```java
interface PaymentPlugin { PaymentResult process(Payment p); }

@Component("card")   class CardPlugin implements PaymentPlugin { /* ... */ }
@Component("paypal") class PaypalPlugin implements PaymentPlugin { /* ... */ }

@Component
class PaymentPluginRegistry {
    private final Map<String, PaymentPlugin> plugins;                 // Spring la remplit : nom du bean -> bean
    PaymentPluginRegistry(Map<String, PaymentPlugin> plugins) { this.plugins = plugins; }

    PaymentPlugin get(String key) {
        PaymentPlugin p = plugins.get(key);
        if (p == null) throw new IllegalArgumentException("no plugin for " + key);   // échouer vite
        return p;
    }
}
```

```mermaid
flowchart LR
  Request -->|clé| Registry
  Registry --> CardPlugin
  Registry --> PaypalPlugin
```

**Soulevez-le de vous-même :** que faire pour une clé inconnue (échouer vite ou valeur par défaut) ? Les plugins
dépendent-ils les uns des autres ou d'un ordre ? Un registre à plat ne peut pas l'exprimer.

## 🎯 Scénarios réels

### S1. Les tests d'intégration passent isolément mais échouent de façon intermittente quand toute la suite s'exécute {#integration-tests-pass-isolation-but}

- **Symptômes :** Un test échoue seulement avec les autres, et seulement parfois ; seul, il passe toujours.

> 🧠 **Essayez d'abord :** avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Voir le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** Cherchez un Singleton fait main ([Q8](#problem-singleton-solve-implement-thread),
  [Q9](#many-senior-engineers-treat-singleton)) utilisé par plusieurs tests : un champ statique (cache, compteur, « tenant
  courant ») rempli par un test et encore présent pour le suivant dans la même JVM.
- **Exemple :**

  ```java
  public enum TenantContext { INSTANCE; private String tenantId; /* écrit par le test A, lu par le test B */ }
  ```

- **Voir aussi :** [Spring S27](spring-architecture.md#test-passes-alone-but-fails), la méthode générale pour les tests dépendants de l'ordre (ordre aléatoire, bissection).
- **Résolution :** Réinitialisez l'état entre les tests, ou mieux, remplacez le Singleton par une instance injectée : chaque
  test en reçoit une neuve.
- **Prévention :** Signalez en revue tout Singleton à état **mutable**.

</details>

### S2. L'utilisation du tas croît régulièrement sur plusieurs jours d'activité, sans pic évident {#heap-usage-climbs-steadily-days}

- **Symptômes :** La mémoire croît avec la durée de fonctionnement (pas avec le trafic) et finit en `OutOfMemoryError` ;
  les logs ne montrent rien.

> 🧠 **Essayez d'abord :** avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Voir le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** Le heap dump montre une liste d'abonnés ([Q27](#happens-observer-subscribers-never-unregistered)) retenant
  des milliers d'objets qui auraient dû disparaître : personne n'a appelé `unsubscribe()`.
- **Exemple :**

  ```text
  Dominator tree: OrderService.listeners -> List<OrderListener> (48,203 entries, 1.2 GB retained)
  ```

- **Voir aussi :** [Java Core S5](java-core-jvm.md#heap-usage-climbs-steadily-never), même symptôme avec une autre cause (une `Map` `static` sans limite).
- **Résolution :** Appelez `unsubscribe()` à la fin de vie de l'abonné, ou utilisez des références faibles quand ce moment
  ne peut pas être connu.
- **Prévention :** Revoyez `subscribe`/`unsubscribe` par paire, et surveillez le nombre d'abonnés.

</details>

### S3. Un changement de comportement d'une ligne nécessite de toucher une chaîne de cinq décorateurs, et personne n'est sûr de l'ordre {#one-line-behavior-change-requires}

- **Symptômes :** « Journaliser avant le cache, pas après » devient un changement que personne ne veut relire.

> 🧠 **Essayez d'abord :** avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Voir le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** La chaîne ([Q18](#stacking-decorators-become-worse-inheritance)) est assemblée à plusieurs endroits ; l'ordre
  est une convention que personne n'a écrite.
- **Exemple :**

  ```java
  return new AuthDecorator(new RetryDecorator(new CachingDecorator(new LoggingDecorator(
      new MetricsDecorator(realService)))));
  // lesquels doivent s'exécuter d'abord, et pourquoi ? documenté nulle part
  ```

- **Résolution :** Construisez la chaîne dans une seule méthode de fabrique avec un commentaire donnant l'ordre et la
  raison, ou utilisez une liste ordonnée explicite.
- **Prévention :** Limitez la profondeur par convention et composez à un seul endroit.

</details>

### S4. Une abstraction de plugins « flexible » n'a exactement qu'une seule implémentation un an après sa sortie {#flexible-plugin-abstraction-has-exactly}

- **Symptômes :** Une interface, une Factory et une Strategy ont été construites pour de « futurs prestataires de
  paiement » ; un an plus tard, il n'y en a toujours qu'un.

> 🧠 **Essayez d'abord :** avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Voir le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** L'abstraction ([Q52](#design-plugin-architecture-using-strategy)) servait un cas imaginé ; chaque lecteur
  paie depuis la couche en plus.
- **Résolution :** Repliez-la dans la classe concrète. Réintroduisez-la quand un second cas réel existe et que vous savez ce
  qu'il demande.
- **Exemple :**

  ```diff
  - interface PaymentProvider { Receipt charge(Money m); }
  - class PaymentProviderFactory { static PaymentProvider forName(String n) { return new StripeProvider(); } }
  + class StripeProvider { Receipt charge(Money m) { ... } }
  - PaymentProvider p = PaymentProviderFactory.forName("stripe");
  + StripeProvider p = new StripeProvider();
  ```

- **Prévention :** Exigez un second cas d'usage nommé avant d'approuver une interface à implémentation unique
  ([Q50](#design-pattern-engineering-right-call)).

</details>

### S5. Un nouveau moyen de paiement oblige à modifier un `switch` de 300 lignes à cinq endroits {#new-payment-method-requires-editing}

- **Symptômes :** Chaque version ajoute un type de paiement et en casse un autre sans rapport.

> 🧠 **Essayez d'abord :** avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Voir le diagnostic, la résolution et la prévention</summary>

- **Diagnostic :** Le comportement qui varie selon le type est éparpillé dans des chaînes `switch`/`if` : une violation
  d'Ouvert/Fermé. Comptez les `switch` sur le même type.
- **Résolution :** Une classe `PaymentMethod` par type ([Q23](#strategy-buy-large-switch-behavior)), choisie via une map ou un
  bean Spring ; écrivez d'abord des tests du comportement actuel, puis déplacez chaque branche. Avec des types sealed, ne
  gardez `switch` que s'il est exhaustif.
- **Prévention :** Un second `switch` sur le même type est le signal pour extraire une stratégie.

</details>

## 🗣️ Questions fréquentes

Questions qui reviennent souvent en entretien sur ce sujet (un ensemble typique, non lié à un entretien précis). Chacune a
une courte réponse modèle : développez-la avec les sections ci-dessus et dites-la à voix haute.

### R1. Strategy vs State : quelle différence ? {#strategy-state}

**Réponse :** Les deux remplacent un comportement derrière une interface. Strategy est choisi par le client et les
algorithmes sont indépendants (ordre de tri, tarification) ; State change de lui-même au fil du cycle de vie de l'objet, et
les états connaissent les transitions (commande : NEW → PAID → SHIPPED).

### R2. Factory Method vs Abstract Factory. {#factory-method-abstract-factory-2}

**Réponse :** Factory Method est une méthode de création que décide une sous-classe (un produit). Abstract Factory crée une
famille de produits liés qui doivent aller ensemble (les widgets d'un thème). N'ajoutez ni l'un ni l'autre avant d'avoir
deux vraies variantes.

### R3. Observer vs publish/subscribe. {#observer-publish-subscribe}

**Réponse :** Observer : le sujet détient des références directes vers ses observateurs et les appelle dans le même
processus, de façon synchrone. Pub/sub : un broker ou un bus d'événements se place entre les deux, émetteurs et abonnés ne
se connaissent pas (Kafka, événements applicatifs Spring). Observer est plus simple ; le pub/sub avec un broker persistant
passe à l'échelle et survit aux redémarrages.

## 🎤 Quiz oral

Dix questions réparties entre les groupes. Répondez à chacune **à voix haute en 2 à 3 minutes** sans regarder, selon
contexte → options → décision → compromis. Ouvrez ensuite la question liée et notez-vous : **0** rien · **1** définition
seule · **2** avec un exemple · **3** avec compromis et un piège. Sous 24/30, refaites les points faibles après deux
semaines.

1. [Q5](#composition-over-inheritance) — Pourquoi préférer la composition à l'héritage ?
2. [Q8](#problem-singleton-solve-implement-thread) — Comment écrire un Singleton thread-safe ?
3. [Q11](#factory-method-abstract-factory) — Factory Method ou Abstract Factory ?
4. [Q19](#proxy-variants-differ-decorator) — Proxy ou Decorator, et pourquoi l'auto-invocation saute-t-elle `@Transactional` ?
5. [Q24](#introducing-strategy-add-more-complexity) — Quand un simple `switch` vaut-il mieux que Strategy ?
6. [Q30](#state-differ-strategy-given-class) — Modélisez le cycle de vie d'une commande.
7. [Q47](#transactional-outbox) — Comment enregistrer des données et publier un événement de façon fiable ?
8. [Q52](#design-plugin-architecture-using-strategy) — Concevez une architecture de plugins.
9. S1. Les tests d'intégration passent seuls mais échouent dans la suite complète.
10. S4. Une abstraction « flexible » n'a qu'une implémentation un an après.

## 📌 Cheat-sheet

### Les bases

- **Couplage / cohésion :** dépendre faiblement des autres ; garder ensemble ce qui va ensemble.
- **DRY / KISS / YAGNI :** un seul endroit par règle ; la conception la plus simple ; pas de besoins imaginés.
- **Interface, composition, injection :** dépendre d'interfaces, préférer « a un », recevoir les dépendances de l'extérieur.
- **SOLID :** une raison de changer · étendre sans modifier · les sous-classes tiennent les promesses · petites interfaces ·
  dépendre d'abstractions.

### Création (comment les objets sont créés)

- **Singleton :** une instance ; `enum` ou classe holder. *Souvent un anti-pattern : injectez un bean.*
- **Fabrique statique / simple factory :** une méthode nommée qui retourne un objet.
- **Factory Method :** un produit, choisi par une sous-classe. **Abstract Factory :** une famille assortie.
- **Builder :** étapes nommées puis `build()`. *Ne jamais partager un builder entre threads.*
- **Prototype :** copier un objet configuré. *Attention aux copies superficielles.*

### Structure (comment les objets sont assemblés)

- **Adapter :** traduire une interface. **Facade :** simplifier un sous-système.
- **Decorator :** ajouter un comportement en enveloppant ; l'ordre compte. **Proxy :** même forme, contrôle l'accès.
- **Composite :** un élément et un groupe se traitent pareil. **Bridge :** deux axes qui varient séparément.
- **Flyweight :** partager des objets immuables identiques.

### Comportement (comment les objets collaborent)

- **Strategy :** échanger un algorithme. **State :** le comportement suit le cycle de vie. **Template Method :** ordre fixe.
- **Observer :** prévenir les abonnés ; désabonner. **Mediator :** un coordinateur.
- **Command :** l'action comme objet (file, trace, annulation). **Memento :** photo à restaurer.
- **Chain of Responsibility :** gestionnaires en file, qui peuvent arrêter. **Iterator :** élément suivant.
- **Visitor :** ajouter des opérations sans modifier les nœuds. **Interpreter :** mini-langage de règles.

### Applicatif, concurrence, distribué

- **MVC :** modèle, vue, contrôleur. **DTO :** données franchissant une frontière. **DAO / Repository :** tables ou objets
  métier.
- **Null Object :** ne rien faire au lieu de `null`. **Specification :** règles combinables. **Object Pool :** emprunter,
  rendre.
- **Thread Pool :** threads et file bornés. **Producteur-Consommateur :** file entre deux rythmes. **Future :** résultat
  plus tard.
- **Circuit Breaker :** échouer vite. **Saga :** étapes avec annulation. **Outbox :** message dans le même commit.
  **CQRS :** modèles de lecture et d'écriture séparés.

### Jugement

- Exiger un **second cas d'usage concret** avant d'ajouter une abstraction.
- **Modèle anémique :** qui peut mettre l'objet dans un état invalide ?
