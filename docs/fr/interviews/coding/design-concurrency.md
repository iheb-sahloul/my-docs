# Conception & concurrence

**En mots simples :** ici on construit une petite classe qui garde des données, ou on fait travailler plusieurs **threads** (ouvriers) ensemble sans dégâts.

**Dans la vraie vie :** deux caissiers écrivant dans le même registre peuvent écraser la ligne de l'autre. Un verrou, c'est le stylo unique qu'ils doivent partager.

**À utiliser quand** vous entendez : « implémentez un cache / un limiteur », « thread-safe », « en parallèle », « au plus N à la fois ».

## Concevoir une structure

#### Q52. 🟡 Implémentez un cache LRU avec `get` et `put` en O(1). {#implement-lru-cache-o-1}
**Réponse :** Il faut une recherche en O(1) (une table de hachage) et des opérations « passer en plus récent » et
« évincer le plus ancien » en O(1) (une liste doublement chaînée). En Java, `LinkedHashMap` avec `accessOrder = true`
et une redéfinition de `removeEldestEntry` fournit exactement cela en quelques lignes. Les intervieweurs demandent
souvent ensuite de le construire à la main (map de clé vers nœud, plus une liste doublement chaînée avec des
sentinelles en tête et en queue) : soyez prêt pour les deux. La sûreté multi-thread et les compromis de mémoire bornée
sont traités dans [Java Q48](../java-core-jvm.md#design-thread-safe-bounded-lru).

**Exemple :**

```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) { super(16, 0.75f, true); this.capacity = capacity; }   // ordre d'accès
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) { return size() > capacity; }
}
```

**Pourquoi c'est un piège :** une `LinkedList` simple avec `remove(Object)` pour déplacer une clé semble correcte mais
coûte O(n) par accès.

#### Q53. 🟡 Implémenter un cache LFU. {#lfu-cache-implementation}
**Réponse :** LFU évince la clé **la moins fréquemment utilisée** (égalités départagées par la moins récemment utilisée). Conception en O(1) : `Map<K, Node>` pour les valeurs, `Map<K, Integer>` pour la fréquence, et `Map<Integer, LinkedHashSet<K>>` associant chaque fréquence aux clés par ordre de récence, plus un pointeur `minFreq`.

```java
class LFUCache {
    private final int cap; private int minFreq;
    private final Map<Integer, Integer> val = new HashMap<>(), freq = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Integer>> buckets = new HashMap<>();
    LFUCache(int cap) { this.cap = cap; }

    int get(int k) {
        if (!val.containsKey(k)) return -1;
        touch(k);
        return val.get(k);
    }
    void put(int k, int v) {
        if (cap == 0) return;
        if (val.containsKey(k)) { val.put(k, v); touch(k); return; }
        if (val.size() == cap) {                          // évince le LFU, le plus ancien parmi les égalités
            int old = buckets.get(minFreq).iterator().next();
            buckets.get(minFreq).remove(old); val.remove(old); freq.remove(old);
        }
        val.put(k, v); freq.put(k, 1); minFreq = 1;
        buckets.computeIfAbsent(1, f -> new LinkedHashSet<>()).add(k);
    }
    private void touch(int k) {
        int f = freq.get(k);
        buckets.get(f).remove(k);
        if (buckets.get(f).isEmpty() && f == minFreq) minFreq++;
        freq.put(k, f + 1);
        buckets.computeIfAbsent(f + 1, x -> new LinkedHashSet<>()).add(k);
    }
}
```
Non thread-safe ; rendre les méthodes `synchronized` ou utiliser Caffeine (W-TinyLFU) en production.

#### Q54. 🔴 Concevez et codez une classe de rate limiter pour une seule instance de service. {#design-code-rate-limiter-class}
**Réponse :** Clarifiez d'abord : par utilisateur ou global, limite et fenêtre, comportement en cas de rejet, besoin
de sûreté multi-thread. Un **token bucket** est la réponse habituelle : chaque clé a un seau de capacité C rempli à R
jetons par seconde ; une requête prend un jeton ou est rejetée. Stockez l'état par clé dans une `ConcurrentHashMap` et
mettez-le à jour de façon atomique (`compute`, ou synchronisation sur le seau). Utilisez une `Clock` ou un fournisseur
de nanoTime pour que les tests contrôlent le temps. Discutez ensuite des limites : la mémoire pour de nombreuses clés
(évincer les seaux inactifs), et la limitation distribuée, qui nécessite Redis (voir
[System Design Q78](../system-design.md#compare-rate-limiting-algorithms-one)).

**Exemple :**

```java
class TokenBucketLimiter {
    private record Bucket(double tokens, long lastNanos) {}
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();
    private final double capacity, refillPerNano;
    private final LongSupplier nanoTime;

    TokenBucketLimiter(double capacity, double refillPerSecond, LongSupplier nanoTime) {
        this.capacity = capacity; this.refillPerNano = refillPerSecond / 1e9; this.nanoTime = nanoTime;
    }

    boolean tryAcquire(String key) {
        boolean[] allowed = new boolean[1];
        buckets.compute(key, (k, b) -> {
            long now = nanoTime.getAsLong();
            double tokens = b == null ? capacity : Math.min(capacity, b.tokens() + (now - b.lastNanos()) * refillPerNano);
            allowed[0] = tokens >= 1;
            return new Bucket(allowed[0] ? tokens - 1 : tokens, now);
        });
        return allowed[0];
    }
}
```

#### Q55. 🟡 Implémenter du rate limiting d'API en Java : au plus 5 requêtes par utilisateur et par minute. {#rate-limiting-five-requests-per-user-per-minute-java}
**Réponse :** Un **journal à fenêtre glissante** par utilisateur est exact et simple : garder une deque d'horodatages de requêtes, retirer ceux de plus de 60 s, autoriser s'il en reste moins de 5.

```java
class RateLimiter {
    private final int max; private final long windowMs;
    private final ConcurrentHashMap<String, Deque<Long>> hits = new ConcurrentHashMap<>();
    RateLimiter(int max, long windowMs) { this.max = max; this.windowMs = windowMs; }

    boolean allow(String user) {
        long now = System.currentTimeMillis();
        Deque<Long> q = hits.computeIfAbsent(user, k -> new ArrayDeque<>());
        synchronized (q) {                                // verrou par utilisateur, pas global
            while (!q.isEmpty() && now - q.peekFirst() >= windowMs) q.pollFirst();
            if (q.size() >= max) return false;            // -> répondre 429 + Retry-After
            q.addLast(now);
            return true;
        }
    }
}
```
Coûte O(max) mémoire par utilisateur. Alternatives : compteur à **fenêtre fixe** (peu coûteux mais autorise 2× de rafale à la frontière), **token bucket** (lisse, autorise les rafales, état en O(1)). En déploiement multi-instances, les compteurs doivent être partagés (Redis `INCR` + `EXPIRE`, ou script Lua) ou appliqués à la gateway. Évincer les utilisateurs inactifs pour éviter une map non bornée.

## Threads

#### Q56. 🟡 Implémenter un compteur thread-safe. {#implement-thread-safe-counter}
**Réponse :** `count++` fait trois étapes (lire, ajouter, écrire), donc deux threads peuvent lire 5 et écrire tous deux 6 : une
mise à jour perdue. Options, de la plus simple à la plus scalable : (1) des méthodes **`synchronized`** ou un `ReentrantLock` :
correct, mais les threads font la queue à chaque appel ; (2) **`AtomicLong`/`AtomicInteger`** : `incrementAndGet()` utilise un
compare-and-swap matériel, sans verrou, et c'est le bon choix par défaut pour un compteur dont on lit aussi la valeur ; sous
très forte contention la boucle CAS réessaie beaucoup ; (3) **`LongAdder`** : répartit les mises à jour sur des cellules
internes et les additionne dans `sum()`, bien plus rapide sous forte contention en écriture (métriques, compteurs de
requêtes), mais `sum()` n'est pas un instantané atomique et il n'offre pas de compare-and-set, donc il est inadapté pour
« incrémenter *seulement si* sous une limite ». (4) Ne pas partager du tout : des compteurs par thread fusionnés à la fin. Un
`volatile long` seul **ne suffit pas** : il garantit la visibilité mais pas l'atomicité de `++` (voir
[Java Q67](../java-core-jvm.md#real-synchronized-volatile)). Pour un compteur borné (limite de débit, « maximum 3 réservations »), utilisez une boucle CAS
avec `updateAndGet`/`compareAndSet` pour que le test et l'incrément forment une seule étape atomique. Testez avec beaucoup de
threads et vérifiez le total exact ; un test mono-thread ne prouve rien.

**Exemple :**

```java
class Counter {
    private final AtomicLong value = new AtomicLong();
    long increment() { return value.incrementAndGet(); }
    long get()       { return value.get(); }
}

class BoundedCounter {                                    // test et incrément doivent former une seule étape atomique
    private final AtomicInteger value = new AtomicInteger();
    boolean tryIncrement(int max) {
        int cur;
        do { cur = value.get(); if (cur >= max) return false; }
        while (!value.compareAndSet(cur, cur + 1));
        return true;
    }
}

// Test : 100 threads x 10_000 incréments doivent donner exactement 1_000_000
ExecutorService pool = Executors.newFixedThreadPool(100);
Counter c = new Counter();
List<Future<?>> fs = IntStream.range(0, 100).mapToObj(i -> pool.submit(() -> { for (int j = 0; j < 10_000; j++) c.increment(); })).toList();
for (Future<?> f : fs) f.get();
assertEquals(1_000_000, c.get());
```

**Pourquoi c'est un piège :** `volatile` et `ConcurrentHashMap<String, Integer>` avec `map.put(k, map.get(k) + 1)` semblent
thread-safe et ne le sont pas ; utilisez `merge(k, 1, Integer::sum)` ou une valeur `LongAdder`. De plus, un compteur atomique
protège un nombre, pas un invariant portant sur deux champs.

#### Q57. 🟡 Implémenter une logique de nouvelle tentative (retry) avec un nombre maximal de tentatives. {#implement-retry-logic-maximum-number}
**Réponse :** Un utilitaire de retry reçoit une opération, un nombre maximal de tentatives, une politique de délai et un
prédicat indiquant quels échecs sont rejouables. Décisions à énoncer : (1) **ne rejouer que les erreurs transitoires**
(timeouts, `503`, connexion coupée, victime de deadlock), jamais les erreurs de validation ou `4xx`, et **seulement les
opérations idempotentes**, ou protégées par une clé d'idempotence, sinon un retry après une réponse perdue duplique un
paiement ou une réservation (voir [REST API Q18](../rest-api.md#idempotency-rest-api-post-need)) ; (2) **le borner** : un nombre maximal de
tentatives (par ex. 3) et une échéance globale ; (3) **attente exponentielle avec jitter** (100 ms, 200 ms, 400 ms,
randomisés) pour que de nombreux clients ne rejouent pas en phase et n'écrasent pas un service en récupération (*tempête de
retries*) ; (4) **relancer le dernier échec en y attachant les précédents** (`addSuppressed`) pour ne rien perdre ; (5)
**rétablir le drapeau d'interruption** si l'attente est interrompue et s'arrêter ; (6) les retries se multiplient entre les
couches (3 retries sur 3 couches = 27 appels), donc rejouez à une seule couche et combinez avec un circuit breaker. Avec
Spring, `@Retryable`/Spring Retry (ou le `Retry` de Resilience4j) le font de façon déclarative, mais l'écrire à la main est la
question de live coding. Testez avec un faux qui échoue N fois : vérifiez exactement `max` tentatives, aucun retry sur une
exception non rejouable, et des délais croissants (injectez le « sleeper » pour que les tests n'attendent pas vraiment).

**Exemple :**

```java
static <T> T retry(int maxAttempts, Duration baseDelay, Predicate<Exception> retryable,
                   Callable<T> op, LongConsumer sleeper) throws Exception {
    if (maxAttempts < 1) throw new IllegalArgumentException("maxAttempts must be >= 1");
    Exception last = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return op.call();
        } catch (Exception e) {
            if (!retryable.test(e)) throw e;                           // échec permanent : ne pas rejouer
            if (last != null) e.addSuppressed(last);
            last = e;
            if (attempt == maxAttempts) break;
            long exp = baseDelay.toMillis() << (attempt - 1);          // 100, 200, 400 ...
            long jitter = ThreadLocalRandom.current().nextLong(exp / 2 + 1);
            try { sleeper.accept(exp / 2 + jitter); }                  // « equal jitter »
            catch (RuntimeException ie) { Thread.currentThread().interrupt(); throw e; }
        }
    }
    throw last;
}
// usage: retry(3, Duration.ofMillis(100), e -> e instanceof IOException, () -> client.call(),
//              ms -> { try { Thread.sleep(ms); } catch (InterruptedException e) { throw new RuntimeException(e); } });
```

**Pourquoi c'est un piège :** rejouer des appels non idempotents, rejouer indéfiniment, pas de jitter, et avaler l'exception
d'origine sont les quatre erreurs classiques. Rappelez-vous aussi qu'un retry n'est pas gratuit : avec une dépendance lente il
garde threads et connexions occupés plus longtemps, donc associez-le à des timeouts et à un circuit breaker (voir
[Spring Q98](../spring-architecture.md#circuit-breaker-pattern-service-need)).

#### Q58. 🟡 Afficher alternativement les nombres pairs et impairs avec deux threads, et implémenter Producteur-Consommateur avec `wait()`/`notify()`. {#alternate-odd-even-threads-producer-consumer-wait-notify}
**Réponse :** Les deux reposent sur un **moniteur partagé**, une **condition testée dans une boucle `while`** (protège des réveils parasites) et `notifyAll`. **Affichage impair/pair** :

```java
class OddEven {
    private int n = 1; private final int max = 10;
    synchronized void print(boolean odd) throws InterruptedException {
        while (n <= max) {
            if ((n % 2 == 1) != odd) wait();             // pas mon tour
            else { System.out.println(Thread.currentThread().getName() + " " + n++); notifyAll(); }
        }
        notifyAll();                                     // libère l'autre thread à la fin
    }
}
// new Thread(() -> o.print(true), "odd").start(); new Thread(() -> o.print(false), "even").start();
```
**Producteur-Consommateur** avec un tampon borné :

```java
class Buffer<T> {
    private final Queue<T> q = new ArrayDeque<>(); private final int cap;
    Buffer(int cap) { this.cap = cap; }
    synchronized void put(T t) throws InterruptedException {
        while (q.size() == cap) wait();                  // plein : le producteur attend
        q.add(t); notifyAll();
    }
    synchronized T take() throws InterruptedException {
        while (q.isEmpty()) wait();                      // vide : le consommateur attend
        T t = q.poll(); notifyAll(); return t;
    }
}
```
En vrai code, préférer `BlockingQueue` (`ArrayBlockingQueue`) qui fait exactement cela ; montrer qu'on connaît `wait/notify` en dessous. `wait` doit être appelé en détenant le moniteur et le libère pendant l'attente.

#### Q59. 🟡 Comment lancer deux appels en parallèle et combiner les résultats ? {#completablefuture-parallel-calls}
**Réponse :** `CompletableFuture` : lancer les deux, puis `thenCombine`. Toujours prévoir un timeout et un repli. Comme commander café et tartine en même temps au lieu de l'un après l'autre.

```java
static String dashboard() {
    CompletableFuture<String> user   = CompletableFuture.supplyAsync(() -> "Ana");
    CompletableFuture<Integer> count = CompletableFuture.supplyAsync(() -> 3);
    return user.thenCombine(count, (u, c) -> u + " has " + c + " orders")
               .orTimeout(2, TimeUnit.SECONDS)
               .exceptionally(e -> "unavailable")
               .join();
}
```

**Erreur fréquente :** appeler `join()` sur le premier avant de lancer le second, ce qui les rend à nouveau séquentiels.

#### Q60. 🟡 Qu'est-ce qu'un deadlock et comment l'éviter ? {#deadlock-lock-ordering}
**Réponse :** Le thread 1 tient A et attend B ; le thread 2 tient B et attend A. Les deux attendent pour toujours. Le remède simple : **tout le monde prend les verrous dans le même ordre**. Autres : un seul verrou à la fois, ou `tryLock` avec timeout.

```java
static final class Account {
    final long id; long balance;
    Account(long id, long balance) { this.id = id; this.balance = balance; }
}

static void transfer(Account from, Account to, long amount) {
    Account first  = from.id < to.id ? from : to;     // everyone locks in the same order
    Account second = from.id < to.id ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.balance -= amount;
            to.balance += amount;
        }
    }
}
```

**Erreur fréquente :** verrouiller « source puis destination », ce qui bloque quand deux virements vont en sens opposés.

#### Q61. 🟡 Comment autoriser au plus N tâches en même temps ? {#semaphore-limit-concurrency}
**Réponse :** Un **sémaphore** détient N permis, comme un parking de N places. `acquire` en prend un (attend s'il n'y en a pas), `release` le rend, toujours dans `finally`.

```java
static final class Downloader {
    private final Semaphore permits = new Semaphore(3);     // at most 3 at the same time

    void download(Runnable job) throws InterruptedException {
        permits.acquire();
        try { job.run(); }
        finally { permits.release(); }
    }
}
```

**Erreur fréquente :** libérer hors de `finally` : une exception perd un permis pour toujours.

#### Q62. 🟡 Comment aborder les questions « prédire la sortie » sur les Collections, les chaînes et le multithreading ? {#predict-the-output-collections-strings-threads}
**Réponse :** Dérouler le code sur papier, pas à pas, et vérifier les pièges classiques : **String** : `==` vs `equals` (les littéraux sont internés, `new String` non ; `s1 + s2` à l'exécution crée un nouvel objet, les constantes de compilation sont internées), immutabilité (`s.concat("x")` sans affectation ne change rien), `intern()`. **Collections** : `Arrays.asList` est de taille fixe (`add` lève une exception), `List.of` est immuable (et refuse `null`), `remove(int)` vs `remove(Object)` sur `List<Integer>`, `ConcurrentModificationException` en modifiant pendant un for-each (utiliser `Iterator.remove`/`removeIf`), `HashSet` d'objets sans `hashCode`/`equals`, clés mutables dans une `HashMap`, `TreeSet` qui utilise le comparateur pour l'égalité, cache d'autoboxing des `Integer` (`127 == 127` vrai, `128 == 128` faux). **Threads** : `run()` vs `start()` (run s'exécute sur le thread appelant), entrelacements non déterministes (sans `join`, l'ordre d'affichage n'est pas défini : le dire), `volatile`/synchronisation manquants (visibilité, mises à jour perdues sur `count++`), `finally` + `return`, ordre d'initialisation statique. Énoncer la réponse et la *règle* sous-jacente, et signaler quand la sortie est non déterministe.

## 🏋️ Exercices

**Exercice 1.** Concevez une structure avec `insert`, `remove` et `getRandom`, toutes en O(1).

<details markdown="1">
<summary>Voir la solution</summary>

```java
static final class RandomSet {
    private final List<Integer> values = new ArrayList<>();
    private final Map<Integer, Integer> index = new HashMap<>();
    boolean insert(int x) {
        if (index.containsKey(x)) return false;
        index.put(x, values.size());
        values.add(x);
        return true;
    }
    boolean remove(int x) {
        Integer i = index.get(x);
        if (i == null) return false;
        int last = values.removeLast();
        if (i < values.size()) { values.set(i, last); index.put(last, i); }   // last fills the hole
        index.remove(x);
        return true;
    }
    int getRandom() { return values.get(ThreadLocalRandom.current().nextInt(values.size())); }
}
```

</details>

**Exercice 2.** Comptez les requêtes des 5 dernières minutes (`hit(t)`, `count(t)`, temps en secondes, croissant).

<details markdown="1">
<summary>Voir la solution</summary>

```java
static final class Hits {
    private final Deque<Integer> times = new ArrayDeque<>();
    void hit(int t) { times.addLast(t); }
    int count(int now) {
        while (!times.isEmpty() && times.peekFirst() <= now - 300) times.pollFirst();
        return times.size();
    }
}
```

</details>
