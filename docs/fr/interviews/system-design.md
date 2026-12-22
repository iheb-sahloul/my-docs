# System Design

Ce module est ordonné comme un **parcours d'apprentissage** : commencez au début si vous débutez, allez directement à un sujet si vous révisez. Chaque sujet commence par une image simple, puis va de la question de base (🟢) au piège posé aux seniors (🟡) et à la question experte / ouverte (🔴).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel, `R` = question rapportée d'un vrai entretien, `E` = exercice. Un sigle inconnu ? Voir le [glossaire](#glossary).

**Exemple fil rouge :** une petite boutique en ligne, avec des produits, des commandes et des paiements.

```mermaid
flowchart LR
  C[Client : navigateur ou appli] --> S[Serveur de la boutique] --> DB[(Base de données)]
```

Ce schéma représente toute la boutique le premier jour. Chaque sujet ci-dessous ajoute une boîte ou une règle, et explique pourquoi.

## 🧭 Parcours d'apprentissage

Suivez les sujets dans cet ordre ; chacun s'appuie sur les précédents.

1. [Qu'est-ce que le system design](#topic-method)
2. [Le voyage d'une requête](#topic-network)
3. [Chiffres et estimation](#topic-numbers)
4. [Disponibilité](#topic-availability)
5. [Grandir à partir d'un seul serveur](#topic-scaling)
6. [La porte d'entrée : load balancer et gateway](#topic-front-door)
7. [Stocker les données](#topic-storage)
8. [Cache et CDN](#topic-caching)
9. [Réplication et cohérence](#topic-replication)
10. [Partitionnement et sharding](#topic-partitioning)
11. [Traitement asynchrone](#topic-async)
12. [Mises à jour en temps réel](#topic-realtime)
13. [Recherche](#topic-search)
14. [Fiabilité](#topic-reliability)
15. [Coordination distribuée](#topic-coordination)
16. [Styles d'architecture](#topic-architecture)
17. [Exploitation et régions](#topic-operations)
18. [Sécurité](#topic-security)
19. [Exercices de conception](#topic-design)

Entraînez-vous ensuite avec les [scénarios réels](#scenarios), les [questions rapportées](#reported), les [exercices](#exercises), le [quiz oral](#oral-quiz) et l'[aide-mémoire](#cheat-sheet).

## 🗺️ La carte : six problèmes {#p0}

Presque toute question de system design est l'un de **six problèmes**. Nommez d'abord le symptôme, puis choisissez l'outil. Ne choisissez pas les outils d'abord (« ajoutons Kafka ! ») : c'est ainsi qu'on sur-conçoit.

| Symptôme | Problème | Outils (du moins cher au plus lourd) | Sujet |
|---|---|---|---|
| Trop de lectures ? | Passer les lectures à l'échelle | Index en base, cache, réplicas en lecture | [7](#topic-storage), [8](#topic-caching), [9](#topic-replication) |
| Trop d'écritures ? | Passer les écritures à l'échelle | Batching, écritures asynchrones, sharding | [10](#topic-partitioning), [11](#topic-async) |
| Mises à jour en direct ? | Temps réel | Long polling, server-sent events, WebSockets | [12](#topic-realtime) |
| Tâches lentes ? | Traitements en arrière-plan | File de messages, pool de workers | [11](#topic-async) |
| Des pannes vont arriver ? | Fiabilité | Retries + backoff, idempotence, circuit breaker | [14](#topic-reliability) |
| Lectures et écritures se gênent ? | Les séparer | CQRS | [16](#topic-architecture) |

Trois règles :

- **Mesurez avant de corriger.** « C'est lent » n'est pas un symptôme. « La requête `orders` prend 2 s et s'exécute 800 fois par seconde » en est un.
- **Commencez par l'outil le moins cher** (un index avant un cache, un cache avant un réplica, un réplica avant le sharding).
- **Chaque outil a un prix.** Les caches se périment, les réplicas prennent du retard, les files dupliquent, les shards compliquent les requêtes.

### Un exemple : la boutique pendant le Black Friday {#p7}

Les problèmes d'une boutique en ligne le jour du « Black Friday », chacun relié au bon problème :

| Ce qui casse | Problème | Premier correctif |
|---|---|---|
| Pages produit lentes, CPU BD à 90 % sur des `SELECT` | Lectures | index sur `category_id`, cache des pages produit (TTL 5 min + jitter) |
| Les insertions de commandes s'empilent pendant les soldes | Écritures | batcher les événements analytiques, les mettre en file (asynchrone) |
| « Votre commande est en préparation » demande un statut en direct | Temps réel | SSE sur la page commande |
| L'e-mail de confirmation + la facture PDF ralentissent le paiement | Tâches lentes | file + pool de workers, renvoyer `202` |
| Le prestataire de paiement expire parfois | Fiabilité | timeout + backoff/jitter, clé d'idempotence, circuit breaker avec repli « réessayez plus tard » |
| Les rapports bloquent les paiements | Séparer | modèle de lecture / réplica pour les rapports (CQRS niveau 1–2) |

Notez qu'aucun problème n'a demandé *tous* les outils. Corrigez celui que vous pouvez mesurer, puis mesurez à nouveau.

## 📘 Sujets essentiels (débutant → expert)

### 1. Qu'est-ce que le system design {#topic-method}

**Imaginez :** le plan d'un architecte avant de construire une maison. On demande qui y vivra et avec quel budget, on dessine les pièces, puis on décide où passent les tuyaux. On ne commence pas par acheter des briques.

#### Q1. 🟢 Qu'est-ce que le system design ? {#what-is-system-design}

**Réponse :**

- Le **system design** (conception de systèmes) consiste à décider de quelles pièces un logiciel a besoin (serveurs, bases, files...), comment elles se parlent, et pourquoi.
- Le but est un système qui fait le travail, reste disponible, reste assez rapide et coûte un prix raisonnable.
- Il n'y a pas une seule bonne réponse. Chaque choix est un **compromis** : on gagne quelque chose et on paie quelque chose.

**Exemple :** pour la boutique, « afficher un produit » demande un serveur et une base. « Afficher un produit à 100 000 personnes à la fois, même si un serveur meurt » demande en plus plusieurs serveurs, un load balancer et un cache.

#### Q2. 🟢 Quelle est la différence entre exigences fonctionnelles et non fonctionnelles ? {#functional-non-functional-requirements}

**Réponse :**

- Les exigences **fonctionnelles** : *ce que* fait le système (« un client peut passer commande »).
- Les exigences **non fonctionnelles** : *à quel niveau* il le fait : combien d'utilisateurs, à quelle vitesse, combien de temps il peut être en panne, quelle fraîcheur des données, à quel coût.
- Les premières donnent l'API et les données. Les secondes décident de l'architecture.

**Exemple :**

```text
Fonctionnel :      parcourir les produits, ajouter au panier, payer, suivre la commande
Non fonctionnel :  10 000 commandes/jour, pages en moins de 300 ms, disponible à 99,9 %,
                   ne jamais débiter deux fois, un prix peut avoir 1 minute de retard
```

#### Q3. 🟢 Quelles étapes suivez-vous dans un entretien de system design, et comment répartissez-vous les 45 minutes ? {#steps-follow-system-design-interview}

**Réponse :**

Suivez ces étapes, dans cet ordre :

| Étape | Temps | Ce que vous faites |
|---|---|---|
| 1. Exigences | 5 min | Demander ce qu'il doit faire (fonctionnel) et à quel niveau (échelle, latence, cohérence, disponibilité) |
| 2. Estimation | 5 min | Chiffres grossiers : requêtes par seconde, stockage |
| 3. API et modèle de données | 5 min | Les endpoints et les principales tables |
| 4. Conception de haut niveau | 10 min | Des boîtes et des flèches |
| 5. Approfondissement | 15 min | La ou les deux parties qui intéressent l'interviewer |
| 6. Goulots d'étranglement | 5 min | Ce qui casse en premier, les compromis, la suite |

- Dites vos hypothèses à voix haute (« je suppose 100 M d'utilisateurs par jour, 100 lectures pour 1 écriture »), pour que l'interviewer vous corrige tôt.
- Menez la conversation. Le but est de montrer une méthode, pas de réciter une architecture apprise par cœur.

Exemple (conception d'un fil d'actualité, 10 premières minutes) :

```text
Clarify:  "100M DAU, read-heavy 100:1, p99 < 300 ms, a few seconds of staleness OK?"   <- exigences non fonctionnelles d'abord
Numbers:  100M x 10 views/day = 10^9/day ~ 12k req/s avg, ~50k peak   <- les chiffres décident cache/sharding
API:      GET /feed?cursor=...&limit=20      POST /posts   <- pagination par curseur (Q7)
Data:     posts(id, author, body, ts), follows(follower, followee)   <- puis boîtes et flèches (Q12), puis approfondissement
```

#### Q4. 🟢 Quelle est la différence entre la conception de haut niveau (HLD) et la conception de bas niveau (LLD) ? {#high-level-design-hld-low}

**Réponse :**

- Le **HLD (high-level design)** est la vue d'ensemble : les grandes pièces (serveurs, base, cache, file, CDN) et le trajet d'une requête. Questions : où sont stockées les données, qu'est-ce qui casse en premier quand le trafic monte ?
- Le **LLD (low-level design)** zoome sur une fonctionnalité : quelle fonction la traite, quelle table et quelle contrainte, que se passe-t-il si l'utilisateur le fait deux fois ?
- En entretien comme dans un vrai document de conception, on commence par le HLD, puis on descend en LLD sur une ou deux parties.

**Exemple (bouton « like ») :** le HLD dit *où* vivent les likes (app → BDD → cache) ; le LLD décide de la mécanique exacte.

```sql
-- LLD : la clé primaire rend le double like impossible, le compteur ne bouge que sur un vrai insert
WITH ins AS (
  INSERT INTO likes (post_id, user_id) VALUES (:post, :user)
  ON CONFLICT DO NOTHING RETURNING 1
)
UPDATE posts SET like_count = like_count + 1
WHERE id = :post AND EXISTS (SELECT 1 FROM ins);
```

### 2. Le voyage d'une requête {#topic-network}

**Imaginez :** envoyer une lettre. Vous cherchez l'adresse (DNS), la poste l'achemine (IP), vous choisissez le recommandé ou la carte postale (TCP ou UDP), et la lettre est écrite dans une langue comprise des deux côtés (HTTP).

#### Q5. 🟢 Que se passe-t-il entre la saisie de l'adresse d'une boutique et l'affichage de la page ? {#request-journey-dns-ip}

**Réponse :**

1. Le **DNS** (Domain Name System), l'annuaire d'Internet, transforme `shop.example.com` en **adresse IP** (le numéro d'une machine sur le réseau).
2. Le navigateur ouvre une connexion **TCP** vers cette adresse, sur un **port** (443 pour HTTPS).
3. Une poignée de main **TLS** chiffre la connexion et prouve que le serveur est bien `shop.example.com`.
4. Le navigateur envoie une requête **HTTP** (`GET /products/42`).
5. La requête traverse le **CDN** et le **load balancer** jusqu'à un serveur applicatif, qui lit la base et répond.
6. Le navigateur dessine la page et va chercher images, CSS et JavaScript.

```mermaid
sequenceDiagram
  Navigateur->>DNS: où est shop.example.com ?
  DNS-->>Navigateur: 203.0.113.10
  Navigateur->>Serveur: poignée de main TCP + TLS
  Navigateur->>Serveur: GET /products/42
  Serveur->>Base: SELECT ... WHERE id = 42
  Base-->>Serveur: ligne
  Serveur-->>Navigateur: 200 OK + HTML ou JSON
```

**Exemple :** les réponses DNS sont mises en cache pendant un **TTL** (time to live, durée de vie). Baissez le TTL *avant* de déplacer la boutique sur un nouveau serveur, sinon des clients continueront d'aller à l'ancienne adresse pendant des heures.

#### Q6. 🟢 TCP, UDP, HTTP, HTTPS : à quoi sert chacun ? {#tcp-udp-http-tls}

**Réponse :**

| Nom | Rôle | En clair |
|---|---|---|
| **IP** | Transporte des paquets entre machines | L'adresse et l'itinéraire |
| **TCP** | Flux fiable et ordonné au-dessus d'IP | Le recommandé : les paquets perdus sont renvoyés |
| **UDP** | Paquets isolés, sans garantie | La carte postale : rapide, peut se perdre. Visio, jeux, DNS |
| **TLS** | Chiffrement et identité | Une enveloppe scellée avec un expéditeur vérifié |
| **HTTP** | Format des requêtes et réponses | La langue du web : méthode, URL, en-têtes, corps |
| **HTTPS** | HTTP dans TLS | Ce que tout site public devrait utiliser |

- **HTTP/1.1** traite une requête à la fois par connexion. **HTTP/2** en envoie beaucoup sur une connexion. **HTTP/3** repose sur **QUIC** (construit sur UDP) : un paquet perdu ne bloque plus les autres requêtes.
- Ouvrir une connexion coûte des allers-retours, donc les services **réutilisent** les connexions (keep-alive, pools de connexions).

**Exemple :**

```bash
curl -v https://shop.example.com/products/42
# * Trying 203.0.113.10:443...        <- TCP vers l'IP renvoyée par le DNS
# * SSL connection using TLSv1.3      <- TLS
# > GET /products/42 HTTP/2           <- HTTP
# < HTTP/2 200
```

#### Q7. 🟡 REST, gRPC ou GraphQL — comment choisir, et comment paginer une grande liste ? {#rest-grpc-graphql-paginate-large}

**Réponse :**

Ce sont trois façons d'organiser la conversation au-dessus de HTTP :

| Style | Pour quoi | Prix |
|---|---|---|
| **REST** | API publiques centrées sur des ressources, faciles à mettre en cache | Formes de réponse fixes |
| **gRPC** | Appels entre services internes : binaire, typé, streaming, faible latence | Illisible à l'œil, limité dans les navigateurs |
| **GraphQL** | Beaucoup de clients différents qui veulent chacun leurs champs | Cache plus difficile, il faut limiter les requêtes coûteuses |

Pour les longues listes, utilisez la **pagination par curseur (keyset)** (`WHERE id < :last ORDER BY id DESC LIMIT 20`) plutôt que `OFFSET` :

- `OFFSET` lit puis jette toutes les lignes sautées : les pages profondes ralentissent.
- `OFFSET` saute ou répète des lignes si les données changent entre deux requêtes.

Plus de détails dans le [module REST API](rest-api.md).

**Exemple :**

```text
GET /posts?limit=2            -> {"items":[{"id":98},{"id":97}], "next_cursor":"97"}
GET /posts?limit=2&cursor=97  -> SELECT ... WHERE id < 97 ORDER BY id DESC LIMIT 2   -- recherche d'index, même coût page 1 ou page 10 000
                                 (a post inserted meanwhile does not shift the pages)
```

*Voir aussi :* [Persistence Q21](persistence-sql-postgres.md#offset-pagination-get-slower-less) pour la dégradation de `OFFSET` et le fonctionnement de la pagination keyset en SQL.

### 3. Chiffres et estimation {#topic-numbers}

**Imaginez :** cuisiner pour des invités. On ne compte pas les grains de riz, mais il faut savoir s'il y a 4 invités ou 400.

#### Q8. 🟢 Que sont la latence, le débit et les percentiles ? {#latency-throughput-percentiles}

**Réponse :**

- **Latence** : la durée d'une requête.
- **Débit** (throughput) : le nombre de requêtes par seconde (**RPS** ou **req/s**) que le système traite.
- **Percentile** : **p99 = 800 ms** signifie que 99 % des requêtes sont plus rapides que 800 ms et 1 % plus lentes. p50 est la médiane.
- Regardez les percentiles, pas la moyenne : la moyenne cache les malchanceux.

**Exemple :**

```text
100 requêtes : 99 durent 50 ms, 1 dure 5 s
moyenne = 99,5 ms   <- semble correct
p50     = 50 ms
pire    = 5 s       <- un client a attendu 5 s pour payer
```

L'autoroute est une bonne image : la latence est la durée de votre trajet, le débit est le nombre de voitures par heure. Près de la capacité maximale, la latence grimpe brutalement.

#### Q9. 🟢 Quels ordres de grandeur faut-il connaître par cœur ? {#back-envelope-numbers-know-heart}

**Réponse :**

Il faut l'ordre de grandeur, pas la précision.

| Quantité | Valeur |
|---|---|
| Secondes dans un jour | ~86 400 (≈ 10⁵) |
| 1 M de requêtes/jour | ≈ 12 req/s en moyenne |
| Facteur de pointe | 2–10× la moyenne |
| Lecture RAM | ~100 ns |
| Lecture aléatoire SSD | ~100 µs |
| Aller-retour dans le même datacenter | ~0,5 ms |
| Aller-retour entre continents | ~100–150 ms |
| Un nœud Postgres | ~1–10 k requêtes simples/s, ~des To de données |
| Un nœud Redis | ~100 k opérations/s |
| Serveur applicatif typique (stateless) | ~1–5 k req/s |
| Enregistrement texte / image / une minute de vidéo | ~1 Ko / ~200 Ko / ~50 Mo |

**DAU** signifie utilisateurs actifs par jour.

**Exemple :** 100 M d'utilisateurs actifs × 10 lectures/jour = 10⁹ lectures/jour ≈ 12k lectures/s en moyenne, ~50k en
pointe → quelques dizaines de serveurs d'appli plus un cache ; 100 M × 1 post/jour × 1 Ko ≈ 100 Go/jour ≈ 36 To/an de
texte seul → il faut du sharding ou du stockage objet.

### 4. Disponibilité {#topic-availability}

**Imaginez :** une boutique avec un seul caissier. S'il est malade, la boutique est fermée. Avec deux caissiers, elle reste ouverte, plus lentement.

#### Q10. 🟢 Que veulent dire « trois neuf », SLA, SLO et SLI ? {#availability-nines-sla-slo}

**Réponse :**

- La **disponibilité** est la part du temps (ou des requêtes) pendant laquelle le système fonctionne.

| Disponibilité | Panne par an | Par mois (30 jours) |
|---|---|---|
| 99 % (deux neuf) | 3,65 jours | 7,2 h |
| 99,9 % (trois neuf) | 8,8 h | 43 min |
| 99,99 % (quatre neuf) | 53 min | 4,3 min |
| 99,999 % (cinq neuf) | 5 min | 26 s |

- **SLI** (indicateur) : ce que vous mesurez, par exemple la part de requêtes réussies.
- **SLO** (objectif) : la cible que l'équipe se fixe, par exemple 99,9 %.
- **SLA** (accord) : la promesse du contrat, avec pénalité. Elle est moins stricte que le SLO.
- **Budget d'erreur** : ce que le SLO vous laisse casser (0,1 %). Une fois consommé, arrêtez les changements risqués et réparez la fiabilité.
- Chaque neuf supplémentaire coûte bien plus que le précédent.

**Exemple :** les pièces en chaîne se multiplient. Appli 99,9 % × base 99,9 % × prestataire de paiement 99,9 % = **99,7 %**, pire que chaque pièce seule.

#### Q11. 🟢 Qu'est-ce qu'un point de défaillance unique, et comment la redondance le supprime-t-elle ? {#redundancy-spof-failover}

**Réponse :**

- Un **point de défaillance unique (SPOF)** est une pièce dont la panne arrête tout.
- La **redondance** consiste à en avoir plusieurs.
- Le **failover** (basculement) est le passage sur la pièce de secours. Un **health check** (petite requête « es-tu vivant ? ») détecte quand basculer.
- **Actif-passif** : le secours attend. **Actif-actif** : toutes les copies servent du trafic.
- **AZ** (zone de disponibilité) : un datacenter séparé dans la même région. Une **région** est une zone géographique. Répartissez les copies entre elles.

```mermaid
flowchart LR
  LB[Paire de load balancers] --> A1[Appli, zone A]
  LB --> A2[Appli, zone B]
  A1 & A2 --> P[(Base primaire, zone A)]
  P -. réplication .-> S[(Base de secours, zone B)]
```

**Exemple :** deux composants en parallèle, chacun disponible à 99 %, ne tombent ensemble que 1 % × 1 % du temps : **99,99 %**. Cela ne vaut que s'ils ne tombent pas pour la même raison (même baie, même mauvais déploiement).

### 5. Grandir à partir d'un seul serveur {#topic-scaling}

**Imaginez :** un food truck qui devient une chaîne. D'abord un plus gros gril, puis un deuxième cuisinier, puis une réserve commune, puis d'autres boutiques.

#### Q12. 🟢 Un serveur unique manque de CPU et de RAM. Décrivez l'évolution de l'architecture. {#single-server-runs-out-cpu}

**Réponse :**

Chaque étape corrige le goulot réellement observé :

1. **Machine plus grosse** (mise à l'échelle verticale) : le moins cher, mais avec un plafond.
2. **Load balancer + plusieurs serveurs applicatifs** (ils doivent être stateless, voir plus bas).
3. La base devient la limite : **cache** des lectures fréquentes (Redis), puis **réplicas en lecture**.
4. Images et fichiers vont dans un **stockage objet + CDN**.
5. Le travail lent ou en rafales va dans une **file + workers**.
6. Quand un seul primaire n'encaisse plus les écritures : **sharding**.

L'erreur à éviter est de sauter à l'étape 6 dès le premier jour.

```mermaid
flowchart LR
  C[Client] --> CDN
  C --> LB[Load balancer]
  LB --> A1[App]
  LB --> A2[App]
  A1 & A2 --> R[(Cache Redis)]
  A1 & A2 --> P[(BD primaire)]
  P --> RR[(Répliques en lecture)]
  A1 & A2 --> Q[[File]] --> W[Workers]
  CDN --> S3[(Stockage objet)]
```

#### Q13. 🟡 Mise à l'échelle horizontale vs verticale — quel est le vrai compromis ? {#horizontal-vertical-scaling-trade-off}

**Réponse :**

| | Verticale (une plus grosse machine) | Horizontale (plus de machines) |
|---|---|---|
| Complexité | Simple : pas de changement de code | Load balancing, données réparties, appels réseau, plus d'exploitation |
| Limite | La plus grosse machine achetable | Pratiquement aucune |
| Panne | Une machine = point de défaillance unique | Un nœud peut mourir |

La plupart des systèmes grandissent verticalement tant que c'est raisonnable, puis horizontalement quand le plafond ou le point de défaillance unique devient un vrai problème.

**Exemple :**

```text
Vertical: db.small -> db.large -> db.2xlarge -> db.8xlarge -> ... -> biggest instance money buys
          one machine, one failure domain, zero coordination code

Horizontal: 1 node -> 3 nodes -> 20 nodes -> ...
          needs: a load balancer, a partitioning/sharding scheme, replica consistency,
          and monitoring for N failure domains instead of one
```

**Pourquoi c'est un piège :** « Il suffit de passer en horizontal, c'est plus moderne » est la réponse naïve. Nommez ce que cela coûte (partitionnement, cohérence, exploitation), et dites quand une plus grosse machine reste le bon choix.

#### Q14. 🟢 Que signifie pour un service d'être stateless, et pourquoi est-ce important pour la mise à l'échelle et la résilience ? {#service-stateless-matter-scaling-resilience}

**Réponse :**

Un service **stateless** (sans état) ne garde rien sur un utilisateur dans sa mémoire ou son disque entre deux requêtes. Tout ce qu'il lui faut arrive avec la requête (un jeton) ou vient d'un stockage partagé (base, Redis, stockage objet).

N'importe quelle instance peut donc servir n'importe quelle requête, ce qui permet :

- d'ajouter des instances pour encaisser plus,
- de remplacer une instance plantée sans perdre de données,
- de déployer une instance à la fois et d'autoscaler librement.

L'état ne disparaît pas ; il passe dans une pièce faite pour le porter. Là où l'état se glisse, et le remède :

| État caché | Remède |
|---|---|
| Sessions en mémoire du serveur | Stockage de sessions partagé, ou jeton signé |
| Fichiers sur le disque local | Stockage objet |
| Cache in-process différent d'une instance à l'autre | L'accepter, ou utiliser un cache partagé |
| Tâche planifiée qui tourne sur chaque instance | Un lock ou un leader ([Q63](#isn-distributed-lock-redis-set)) |
| Connexions WebSocket ouvertes | Un canal pub/sub partagé entre instances |

Un état local est acceptable si le perdre ne coûte que de la vitesse, jamais de l'exactitude.

Pas besoin de sessions collantes : un simple round-robin suffit.

**Exemple :**

```text
Stateful:   POST /login  -> session kept in app-1's memory
            next request lands on app-2 -> 401, user logged out   <- sticky sessions nécessaires, un crash perd toutes les sessions
Stateless:  POST /login  -> signed JWT (or session id stored in Redis)
            any instance validates it -> kill app-1 at any time, nobody notices
```

#### Q15. 🟡 Comment fonctionnent l'autoscaling et la planification de capacité ? {#autoscaling-capacity-planning}

**Réponse :**

- **Planification de capacité** : estimer la pointe, diviser par ce qu'une instance encaisse, ajouter une marge.
- **Autoscaling** : ajouter ou retirer des instances automatiquement d'après un signal (CPU, requêtes par seconde, profondeur de file).
- Grandir prend des minutes (démarrer la machine, l'application, la chauffer), un pic prend des secondes. Gardez de la réserve, et **pré-scalez** avant les événements connus.
- Autoscaler l'application n'agrandit pas la base. 50 instances avec 20 connexions chacune ouvrent 1 000 connexions.

**Exemple :**

```text
Pointe : 3 000 req/s. Une instance : 500 req/s à 60 % de CPU.
3 000 / 500 = 6 instances, plus 2 de réserve (N+2) = 8
Règle : ajouter une instance si le CPU moyen > 60 % pendant 2 minutes, en retirer une sous 30 % pendant 10 minutes
```

### 6. La porte d'entrée : load balancer et gateway {#topic-front-door}

**Imaginez :** l'accueil d'une clinique. Les visiteurs n'entrent pas dans n'importe quel bureau ; l'accueil vérifie qui ils sont et les envoie vers quelqu'un de libre.

#### Q16. 🟢 Qu'est-ce qu'un load balancer, et quel problème précis résout-il ? {#load-balancer-specific-problem-solve}

**Réponse :**

Ajouter un deuxième serveur n'aide que si les requêtes l'atteignent vraiment. Un **load balancer** (répartiteur de charge) se place devant les serveurs et :

- envoie chaque requête à l'un d'eux,
- cesse d'envoyer du trafic à un serveur en panne.

C'est la première pièce que la plupart des conceptions ajoutent quand elles dépassent un serveur.

**Exemple :**

```nginx
upstream app {
    least_conn;   # envoie vers l'instance ayant le moins de connexions actives
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;   # 3 échecs -> retirée de la rotation pendant 10 s
    server 10.0.1.12:8080 max_fails=3 fail_timeout=10s;
}
server { listen 80; location / { proxy_pass http://app; } }
```

#### Q17. 🟢 Reverse proxy, répartiteur L4 ou L7, et quel algorithme de répartition ? {#reverse-proxy-l4-l7-algorithms}

**Réponse :**

- Un **reverse proxy** se place devant vos serveurs et reçoit les requêtes à leur place : TLS, compression, cache et routage. Un load balancer est un reverse proxy qui répartit la charge.
- Les répartiteurs **L4** (couche 4) routent des connexions TCP par IP et port : très rapides, aveugles au contenu.
- Les répartiteurs **L7** (couche 7) lisent HTTP : ils routent par chemin ou en-tête, réessaient et terminent le TLS.

| Algorithme | Comment il choisit | Adapté quand |
|---|---|---|
| Round-robin | L'un après l'autre | Les requêtes coûtent à peu près pareil |
| Pondéré | Les gros serveurs reçoivent plus | Les serveurs diffèrent |
| Least connections | Le moins occupé | Les durées des requêtes varient |
| Hachage de l'IP ou d'une clé | Le même client va sur le même serveur | Cache local ou sessions collantes |

Le répartiteur ne doit pas être lui-même un point de défaillance unique : mettez-en deux, ou prenez un service managé.

**Exemple :**

```text
/api/*     -> serveurs applicatifs  (routage L7 par chemin)
/images/*  -> stockage objet
Le TLS se termine au proxy ; l'application reçoit du HTTP simple dans le réseau privé
```

#### Q18. 🟡 Que centralise une API Gateway, et pourquoi la placer devant une architecture de microservices ? {#api-gateway-centralize-put-front}

**Réponse :**

Une **API gateway** est le point d'entrée unique devant plusieurs services backend. Elle fait une fois ce que chaque service répéterait sinon :

- authentification et autorisation,
- rate limiting,
- routage, traduction de protocole, parfois agrégation de plusieurs réponses.

Le prix : c'est une nouvelle pièce critique. Si elle tombe, tous les services derrière sont injoignables. Rendez-la donc redondante et gardez-la **fine** : pas de logique métier.

**Exemple :**

```text
client -> [API Gateway: authn, rate-limit, route] -> user-service
                                                    -> order-service
                                                    -> notification-service

Gateway goes down -> every service behind it becomes unreachable, even though each
individual service is still healthy on its own.
```

**Pourquoi c'est un piège :** Les candidats présentent la gateway comme un pur bénéfice (« l'auth au même endroit ! »). Dites ce qui arrive quand la gateway elle-même tombe.

### 7. Stocker les données {#topic-storage}

**Imaginez :** organiser une bibliothèque. Des livres sur des étagères étiquetées (tables), un fichier pour les retrouver (index), et un entrepôt pour les objets encombrants (stockage objet).

#### Q19. 🟢 Comment choisit-on entre une base relationnelle (SQL) et un store NoSQL lors de la conception d'un système ? {#relational-sql-database-nosql-store}

**Réponse :**

Partez de la façon dont vous lirez et écrirez les données, et du niveau d'exactitude requis. Pas de la mode.

Le **relationnel (SQL)** est le choix par défaut pour des données avec des relations et des règles (commandes, paiements, stock) : transactions **ACID**, contraintes, jointures, et requêtes que vous n'aviez pas prévues. Un primaire PostgreSQL avec des réplicas va très loin.

**NoSQL** est une famille ; chaque type répond à une pression :

| Type | Exemple | Pour quoi |
|---|---|---|
| Clé-valeur / document | DynamoDB, Redis, MongoDB | Lectures par clé à très grande échelle, schéma souple |
| Colonnes larges | Cassandra | Très gros volume d'écritures, plusieurs régions, cohérence réglable |
| Moteur de recherche | Elasticsearch, OpenSearch | Recherche plein texte et à facettes |
| Graphe | Neo4j | Données très connectées |
| Séries temporelles | TimescaleDB, InfluxDB | Métriques dans le temps |

Ce qu'on abandonne en général : les requêtes hors du chemin d'accès prévu, les transactions multi-lignes et les clés étrangères. On modélise autour des requêtes et on maintient soi-même les doublons cohérents.

Règle pragmatique : SQL est la **source de vérité** ; ajoutez un stockage spécialisé comme **copie** quand un besoin mesuré apparaît. « Sans schéma » n'est pas un avantage en soi : le schéma existe toujours, dans votre code.

Ne choisissez NoSQL comme stockage **principal** que pour une raison nommable : plus d'écritures ou de données qu'un cluster relationnel n'en supporte, des accès par clé qui n'auront jamais besoin de jointures, ou des écritures depuis plusieurs régions.

**Exemple :**

```text
orders, payments, inventory     -> PostgreSQL (ACID, FK, joins, ad-hoc reports)
session by token, rate counters -> Redis (key lookup, sub-ms)
product search with facets      -> Elasticsearch (derived copy of the SQL data)
10M writes/s of device events   -> Cassandra / DynamoDB (partition key = device_id)   <- seulement ici on renonce aux jointures et aux transactions
```

#### Q20. 🟢 Comment modéliser les données, et quand dénormaliser ? {#data-modelling-normalisation}

**Réponse :**

- Listez les objets (client, commande, produit) et leurs relations (un client a plusieurs commandes).
- **Normaliser** : stocker chaque fait une seule fois. Pas de contradictions, mises à jour faciles, jointures à la lecture.
- **Dénormaliser** : copier des données pour éviter des jointures. Lectures plus rapides, mais chaque copie doit être mise à jour.
- Commencez normalisé. Dénormalisez une lecture précise une fois sa lenteur mesurée.

**Exemple :**

```sql
CREATE TABLE orders (id bigint PRIMARY KEY, customer_id bigint REFERENCES customers, created_at timestamptz);
CREATE TABLE order_lines (order_id bigint REFERENCES orders, product_id bigint, quantity int,
                          unit_price numeric);  -- copie voulue : le prix payé ne doit pas changer ensuite
```

#### Q21. 🟢 Que veulent dire ACID, BASE et niveaux d'isolation ? {#acid-base-isolation}

**Réponse :**

- Une **transaction** regroupe plusieurs changements pour qu'ils réussissent ou échouent ensemble.
- **ACID** : **A**tomique (tout ou rien), **C**ohérent (les règles restent vraies), **I**solé (les transactions concurrentes ne voient pas le travail à moitié fait des autres), **D**urable (une donnée validée survit à une panne).
- **BASE** (**B**asically **A**vailable, **S**oft state, **E**ventually consistent) : le style de beaucoup de bases distribuées. Rester disponible et laisser les copies se mettre d'accord un peu plus tard.
- Les **niveaux d'isolation** règlent la sévérité du « I », du plus faible au plus fort : read uncommitted, read committed (défaut de PostgreSQL), repeatable read, serializable. Plus fort signifie plus sûr, avec plus d'attente ou de reprises.

**Exemple :**

```sql
BEGIN;
UPDATE stock SET remaining = remaining - 1 WHERE product_id = 42 AND remaining > 0;  -- 0 ligne : épuisé, rollback
INSERT INTO orders(customer_id, product_id) VALUES (7, 42);
COMMIT;  -- les deux ont lieu, ou aucun
```

Détails et anomalies : [Persistance & SQL](persistence-sql-postgres.md).

#### Q22. 🟢 Comment un index de base de données accélère-t-il les lectures ? {#database-index-reads}

Un index est une structure de recherche triée (souvent un arbre B) que la base maintient à côté de la table, comme l'index à la fin d'un livre. Sans lui, la base lit toutes les lignes (*full table scan*).

```sql
-- 10 M de lignes, pas d'index sur email : parcourt tout, ~2 s
SELECT * FROM users WHERE email = 'ana@example.com';

CREATE INDEX idx_users_email ON users(email);  -- <- maintenant ~1 ms : saute directement à la ligne

-- vérifier qu'il est vraiment utilisé :
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ana@example.com';  -- chercher « Index Scan », pas « Seq Scan »
```

**Pièges**

- Chaque index **ralentit les écritures** (chaque `INSERT`/`UPDATE` doit aussi mettre l'index à jour) et consomme du disque. N'indexez pas toutes les colonnes « au cas où ».
- N'indexez que les colonnes utilisées pour filtrer, joindre ou trier. Une colonne à 2 valeurs (`is_active`) vaut rarement un index seul.
- Un index *composite* `(a, b)` aide `WHERE a = ?` et `WHERE a = ? AND b = ?`, mais **pas** `WHERE b = ?` seul (l'ordre des colonnes compte).
- Les fonctions neutralisent les index : `WHERE lower(email) = ...` ignore l'index sur `email`. Créez plutôt un index sur `lower(email)`.
- `LIKE '%terme'` (joker en tête) ne peut pas utiliser un index classique.

**Évolutions :** index composites et partiels (`WHERE status = 'PENDING'`), index couvrants (incluent les colonnes lues, la table n'est pas touchée), recherche plein texte pour le texte (voir [Q53](#search-feature-fit-design-just)).

#### Q23. 🟡 B-tree ou arbre LSM : pourquoi certaines bases écrivent-elles mieux ? {#btree-vs-lsm}

**Réponse :** elles organisent différemment les données sur le disque.

| | B-tree (PostgreSQL, MySQL) | Arbre LSM (Cassandra, RocksDB) |
|---|---|---|
| Écriture | Modifie les pages sur place : écritures disque aléatoires | Tamponne en mémoire, puis écrit des fichiers triés d'un coup : séquentiel |
| Lecture | Une descente dans l'arbre | Peut consulter plusieurs fichiers (un filtre de Bloom en écarte la plupart) |
| Travail de fond | Vacuum, découpage de pages | **Compaction** : fusionne les fichiers |
| Adapté à | Lectures, transactions, usage général | Écritures massives, événements, séries temporelles |

**Exemple :** les commandes d'une boutique tiennent dans un B-tree. 500 000 clics par seconde appellent un arbre LSM.

#### Q24. 🟢 Stockage fichier, bloc ou objet : où mettre les images ? {#file-block-object-storage}

**Réponse :**

| Type | Ce que c'est | Pour quoi |
|---|---|---|
| Bloc (EBS) | Un disque virtuel brut pour une machine | Fichiers de base de données |
| Fichier (NFS, EFS) | Une arborescence de dossiers partagée | Anciennes applis partageant des fichiers |
| Objet (S3) | Des fichiers par clé via HTTP, quasi illimité, peu cher | Images, vidéos, sauvegardes, logs |

Ne stockez pas les images dans la base ni sur le disque du serveur applicatif. Mettez-les dans un stockage objet et gardez seulement la **clé** en base.

**Exemple :**

```text
products(id=42, image_key="products/42/main.jpg")
envoi :          l'API renvoie une URL pré-signée (permission temporaire), le navigateur envoie direct vers S3
téléchargement : CDN -> S3
```

### 8. Cache et CDN {#topic-caching}

**Imaginez :** afficher les réponses aux questions fréquentes sur un panneau à l'accueil de la bibliothèque, au lieu de fouiller les rayons à chaque fois.

#### Q25. 🟢 Qu'est-ce que le caching, et quelle est l'idée de base de l'invalidation du cache ? {#caching-basic-idea-behind-cache}

**Réponse :**

Un **cache** garde une copie des données dans un endroit plus rapide (mémoire, ou près de l'utilisateur), pour ne pas refaire le travail coûteux (requête lente, calcul, appel réseau).

La difficulté est l'**invalidation** : quand la vraie donnée change, la copie doit être mise à jour ou expirée, sinon les utilisateurs voient de l'ancien. Les outils de base :

- **TTL** (time to live) : la copie expire après un moment,
- supprimer la copie quand la donnée est écrite,
- une stratégie d'écriture (voir plus bas).

**Exemple :**

```text
SET product:42 '{"price":19.9}' EX 300   # en cache 5 min : le TTL borne l'obsolescence
GET product:42   # hit : aucune requête BDD
-- price changes in the DB (source of truth)
DEL product:42   # invalidation explicite à l'écriture ; la lecture suivante recharge
```

#### Q26. 🟢 Comment ajouter un cache à une application ? {#add-cache-aside-to-application}

Un cache garde une copie d'une réponse coûteuse en mémoire rapide (Redis, en processus) pour que la requête suivante évite la base. La recette standard est **cache-aside** : regarder dans le cache, et en cas d'absence lire la BD puis stocker le résultat.

```java
public Product getProduct(long id) {
    String key = "product:" + id;
    Product cached = redis.get(key);          // 1. regarder d'abord dans le cache
    if (cached != null) return cached;        // hit : aucune requête BD
    Product p = repo.findById(id);            // 2. miss : interroger la base
    redis.set(key, p, Duration.ofMinutes(5)); // 3. stocker ; le TTL borne la péremption
    return p;
}

public void updateProduct(Product p) {
    repo.save(p);                  // écrire d'abord en BD
    redis.delete("product:" + p.id());  // puis SUPPRIMER la clé (ne pas la mettre à jour) ; la lecture suivante la recrée
}
```

**Pièges**

- **Données périmées.** Le cache peut afficher l'ancien prix jusqu'à la fin du TTL ou à la suppression de la clé. Mettez toujours un TTL et décidez quelle péremption est acceptable par type de donnée ([Q25](#caching-basic-idea-behind-cache), [Q29](#invalidate-cached-entry-race-hides)).
- **Cache stampede.** Une clé populaire expire, 5 000 requêtes ratent en même temps et frappent toutes la BD. Solution : TTL avec jitter (aléa) et verrou « une seule requête recharge » ([S1](#after-deploy-every-cache-entry), [S7](#cache-expiring-hot-key-causes)).
- **Mettre en cache ce qui est bon marché ou rarement répété** ajoute de la complexité pour rien. Cachez ce qui est *lu souvent, change rarement et coûte cher à calculer*.
- **Le cache comme seule copie.** Traitez-le comme jetable. Si Redis tombe, l'appli doit continuer (plus lentement) — voir [R17](#redis-cache-crashes-unexpectedly-application).

**Évolutions :** stratégies write-through / write-behind ([Q27](#cache-aside-write-write-behind)), un CDN pour le contenu statique ou partagé ([Q30](#cdn-solve-help)), un cache à deux niveaux (en processus + Redis).

#### Q27. 🟡 Cache-aside, write-through ou write-behind — comment choisir une stratégie d'écriture de cache ? {#cache-aside-write-write-behind}

**Réponse :**

| Stratégie | Fonctionnement | Avantage | Prix |
|---|---|---|---|
| **Cache-aside** (chargement paresseux) | L'appli lit le cache ; en cas d'absence, elle lit la base et remplit le cache | Simple, seules les données utiles sont en cache | Première lecture lente, périmé jusqu'au TTL ou à la suppression |
| **Write-through** | Chaque écriture va au cache et à la base ensemble | Le cache reste à jour | Écritures plus lentes, met en cache ce que personne ne lira peut-être |
| **Write-behind** (write-back) | Écrire dans le cache, vider vers la base plus tard | Écritures les plus rapides | Données perdues si le cache meurt avant le vidage |

Gardez un TTL avec chacune, comme filet de sécurité.

**Exemple :**

```python
# Cache-aside
def get_user(id):
    if (u := cache.get(id)) is not None:
        return u
    u = db.query(id)
    cache.set(id, u, ttl=300)
    return u
```

**Pourquoi c'est un piège :** « Il suffit d'ajouter un cache » sans nommer de stratégie ni son prix en fraîcheur et en latence est l'anti-pattern. Choisissez-en une d'après votre ratio lectures/écritures.

#### Q28. 🟢 Que supprime un cache plein, et où peut-on mettre en cache ? {#cache-eviction-layers}

**Réponse :**

- **LRU** (least recently used) : jeter ce qui n'a pas été lu depuis le plus longtemps. Le choix habituel.
- **LFU** (least frequently used) : jeter ce qui est rarement lu. Bon quand la popularité est stable.
- **FIFO** (premier entré, premier sorti) et **aléatoire** : simples, moins malins.
- **Taux de succès** (hit ratio) = part des lectures servies par le cache. Surveillez-le : s'il est faible, le cache n'aide pas.

Les couches, de la plus proche de l'utilisateur à la plus lointaine :

```text
cache du navigateur -> CDN -> reverse proxy -> cache in-process (Caffeine) -> Redis -> mémoire de la base
```

**Exemple :** Redis avec `maxmemory 2gb` et `maxmemory-policy allkeys-lru` supprime les clés les moins récemment utilisées au lieu de refuser les écritures. Voir [Caching & Redis](caching-redis.md).

#### Q29. 🟡 Comment invalider une entrée de cache, et quelle race se cache derrière l'invalidation à l'écriture ? {#invalidate-cached-entry-race-hides}

**Réponse :**

Quatre façons d'invalider :

1. **TTL seul** : simple ; les données sont périmées au plus pendant le TTL.
2. **Supprimer à l'écriture** (après le commit en base) : plus frais, mais il y a une race (voir plus bas).
3. **Piloté par événements** : écouter les changements de la base (**CDC**, change data capture) et supprimer les clés.
4. **Clés versionnées** (`user:42:v17`) : on ne supprime jamais, on lit une nouvelle clé.

Gardez toujours un TTL comme filet de sécurité.

**Exemple :**

```text
T1 lecteur : cache miss, lit la BD (ancienne valeur)
T2 écrivain : met à jour la BD, supprime la clé du cache
T1 lecteur : écrit l'ANCIENNE valeur dans le cache   <- périmé jusqu'au TTL
```

**Pourquoi c'est un piège :** « Mettre à jour le cache à l'écriture » a la même race, plus des problèmes d'ordre. Supprimer est plus sûr que mettre à jour, et aucun des deux ne remplace un TTL.

#### Q30. 🟡 Que résout réellement un CDN, et quand n'aide-t-il pas ? {#cdn-solve-help}

**Réponse :**

Un **CDN** (content delivery network) garde des copies sur des serveurs répartis dans le monde, près des utilisateurs. Il réduit la latence et soulage votre serveur.

- Très bon pour un contenu **identique pour tous** : images, JavaScript et CSS, vidéo, et pages qui peuvent dater de quelques secondes.
- Inutile pour un contenu **par utilisateur et en temps réel** : soit vous servez les données de l'un à un autre, soit vous cachez si finement que rien n'est partagé.

**Exemple :**

```text
Cache-Control: public, max-age=86400          # product image — great CDN hit rate
Cache-Control: private, no-store               # "your account balance" — must not be cached
Cache-Control: private, max-age=0, must-revalidate  # personalized feed — edge can't help here
```

**Pourquoi c'est un piège :** « Mettez un CDN devant » n'est pas de la vitesse gratuite. Vérifiez d'abord que la réponse peut être partagée entre utilisateurs.

### 9. Réplication et cohérence {#topic-replication}

**Imaginez :** des photocopies du carnet de commandes dans plusieurs bureaux. Lire est facile. Garder toutes les copies identiques à chaque instant est la partie difficile.

#### Q31. 🟢 Qu'est-ce qu'un réplica en lecture et quel problème résout-il ? {#read-replicas-scale-reads}

Un réplica en lecture est une copie de la base qui reçoit chaque changement du primaire et ne sert que les lectures. Les écritures vont toujours au primaire.

```text
            écritures                   réplication (asynchrone)
  App ───────────────► Primaire ────────────────────────► Réplica 1
   │                                                  └──► Réplica 2
   └─ lectures (SELECT) ──────────────────────────────────► Réplica 1 / 2
```

```java
@Transactional(readOnly = true)   // <- routé vers un réplica par un DataSource de routage
public List<Order> history(long userId) { ... }
```

**Pièges**

- **Retard de réplication.** Les réplicas ont un peu de retard. Un utilisateur enregistre son profil, la page se recharge depuis un réplica et l'ancienne valeur apparaît (« ça n'a pas sauvegardé ! »). Routez la lecture suivant l'écriture vers le primaire pour cet utilisateur ([Q34](#read-own-writes-break-under), [S10](#user-immediately-re-reads-own)).
- Les réplicas n'aident que les **lectures**. Si le problème vient des écritures, ils ne changent rien (voir [sujet 10](#topic-partitioning)).
- Le primaire reste un point de défaillance unique pour les écritures sans bascule (failover) ([Q32](#synchronous-asynchronous-database-replication-each)).

**Évolutions :** failover automatique, routage par requête (« cet endpoint tolère la péremption »), puis sharding quand même le primaire ne suit plus ([sujet 10](#topic-partitioning)).

#### Q32. 🟡 Quelle est la différence entre la réplication de base de données synchrone et asynchrone, et que sacrifie chacune ? {#synchronous-asynchronous-database-replication-each}

**Réponse :**

| | Synchrone | Asynchrone |
|---|---|---|
| Le client reçoit « OK » quand | Le réplica a aussi l'écriture | Le primaire l'a |
| Latence d'écriture | Plus haute (attend le réplica le plus lent) | Plus basse |
| Si le réplica est injoignable | L'écriture bloque ou échoue | Les écritures continuent |
| Le primaire meurt | Aucune écriture confirmée n'est perdue | Les dernières écritures peuvent être perdues |

La plupart des grands systèmes utilisent l'**asynchrone** et surveillent le **retard de réplication**, et gardent le **synchrone** pour les données où perdre quelques secondes est inacceptable.

**Exemple :**

```text
Sync:  client -> primary -> [wait for replica ack] -> ack to client   (higher latency, no lag)
Async: client -> primary -> ack to client -> (replica catches up later)  (lower latency, lag window)

Primary fails during the lag window -> failover promotes the replica ->
any write the replica hadn't yet applied is gone.
```

**Pourquoi c'est un piège :** L'asynchrone n'est pas simplement « moins bien » : il achète de la latence et de la disponibilité. Et tout rendre synchrone « par sécurité » fait payer à toutes les données une garantie dont seules certaines ont besoin ([Q35](#concrete-practical-choosing-eventual-consistency)).

#### Q33. 🟡 Réplication à un leader, multi-leader ou sans leader ? {#replication-topologies}

**Réponse :**

| Montage | Qui accepte les écritures | Avantage | Prix | Exemples |
|---|---|---|---|---|
| **Un seul leader** | Un primaire ; les followers le copient | Simple, pas de conflits d'écriture | Le leader limite les écritures ; failover nécessaire | PostgreSQL, MySQL |
| **Multi-leader** | Plusieurs leaders, souvent un par région | Écritures locales, survit à la perte d'une région | Deux leaders peuvent changer la même ligne : **conflits** | Montages multi-régions |
| **Sans leader** (leaderless) | N'importe quel réplica ; le client écrit sur plusieurs | Pas d'étape de failover, très disponible | On règle des quorums et on répare les écarts | Cassandra, bases de type Dynamo |

```mermaid
flowchart LR
  W[Écritures] --> L[(Leader)]
  L --> F1[(Follower)]
  L --> F2[(Follower)]
```

**Exemple :** deux leaders acceptent à la même seconde « changer l'adresse de la commande 42 » avec des adresses différentes. L'une doit gagner (**last write wins**, l'autre est perdue en silence), ou l'application doit les fusionner.

#### Q34. 🟡 Pourquoi read-your-own-writes se brise-t-il sous réplication asynchrone, et comment le corriger pour les données qui en ont besoin ? {#read-own-writes-break-under}

**Réponse :**

En réplication asynchrone, le primaire dit « OK » avant que les réplicas aient l'écriture. Si la lecture suivante du même utilisateur va sur un réplica en retard, il voit l'ancienne valeur : « je viens d'enregistrer, c'est passé où ? »

Remèdes :

- après une écriture, envoyer pendant un court moment les lectures de cet utilisateur au **primaire**,
- retenir la position d'écriture et n'utiliser un réplica que s'il l'a rattrapée,
- afficher à l'écran ce que l'utilisateur vient d'écrire, sans le relire.

**Exemple :**

```text
t=0.00  user PATCHes /profile {bio: "new bio"} -> primary commits, acks -> client shows "saved"
t=0.05  client re-fetches /profile to confirm -> load balancer routes to replica-3
t=0.05  replica-3 hasn't applied the write yet -> returns bio: "old bio"
        user sees their own save appear to have been silently reverted
```

**Pourquoi c'est un piège :** Ce n'est pas la même chose que « la cohérence à terme suffit ». Qu'un autre voie une donnée ancienne passe en général inaperçu ; que *l'auteur* la voie ressemble à un bug.

#### Q35. 🟡 Donnez un exemple concret et pratique où l'on choisit la cohérence à terme plutôt que la cohérence forte, et expliquez pourquoi c'est le bon choix dans ce cas. {#concrete-practical-choosing-eventual-consistency}

**Réponse :**

**Cohérence à terme** (eventual consistency) : les copies peuvent différer un instant, puis concordent. **Cohérence forte** : toute lecture voit la dernière écriture.

- Un **compteur de likes** peut avoir quelques secondes de retard ; personne n'est lésé. Le rendre fortement cohérent ajouterait de la latence et réduirait la disponibilité pour rien.
- Un **stock au paiement** ou un **solde de compte** ne le peut pas : être périmé, c'est vendre deux fois le dernier article ou dépenser deux fois l'argent.

**Exemple :**

```text
Like count:       read from any replica, cached, off by a few -> nobody notices
Checkout balance:  read must reflect the latest committed write, or two concurrent
                    checkouts can both succeed against the same last unit of stock
```

**Pourquoi c'est un piège :** « À terme partout pour l'échelle » et « forte partout par sécurité » sont deux erreurs. Décidez donnée par donnée, d'après ce que coûte une valeur périmée.

#### Q36. 🟡 Quels modèles de cohérence existent, et qu'est-ce qu'un quorum (R + W > N) ? {#consistency-models-quorum}

**Réponse :**

| Modèle | Promesse |
|---|---|
| **Forte** (linéarisable) | Toute lecture voit la dernière écriture, comme s'il n'y avait qu'une copie |
| **Causale** | La cause est vue avant l'effet (une réponse n'apparaît jamais avant la question) |
| **Read-your-writes** | On voit toujours ses propres changements |
| **Lectures monotones** | On ne voit jamais les données reculer dans le temps |
| **À terme** | Les copies finissent par concorder |

Un **quorum** règle cela. Avec **N** copies, une écriture en attend **W** et une lecture en interroge **R**. Si **R + W > N**, au moins une copie lue a la dernière écriture.

**Exemple :**

```text
N = 3
W = 2, R = 2  -> 2 + 2 > 3 : les lectures voient la dernière écriture, un nœud peut être en panne
W = 1, R = 1  -> le plus rapide, peut lire de l'ancien
W = 3, R = 1  -> lectures rapides, mais les écritures échouent si un nœud est en panne
```

Un quorum seul ne donne pas la linéarisabilité complète (les écritures concurrentes ou partiellement échouées restent à gérer).

#### Q37. 🟡 Expliquez le théorème CAP avec un exemple concret — pourquoi un système distribué ne peut-il pas avoir les trois ? {#cap-theorem-concrete-distributed-system}

**Réponse :**

**CAP** signifie Consistency (cohérence), Availability (disponibilité), Partition tolerance (tolérance au partitionnement). Une **partition** est une coupure réseau entre nœuds, et dans un vrai système elle arrivera. **Pendant** cette coupure, il faut choisir :

- **CP** : rester exact, refuser certaines requêtes (ZooKeeper, etcd).
- **AP** : continuer à répondre, accepter que les deux côtés divergent un moment, et fusionner ensuite (Cassandra dans ses réglages usuels, un panier).

C'est un choix par cas d'usage : un grand livre bancaire penche CP, « ajouter au panier » penche AP.

**Exemple :**

```text
Network link between region A and region B drops for 90 seconds.

CP system (etcd-style):
  region B (minority side) -> write request -> "unavailable: no quorum" (fails loudly)
  region A (majority side) -> keeps serving, single source of truth preserved

AP system (Cassandra-style, quorum relaxed to ONE):
  region A -> accepts writes locally
  region B -> also accepts writes locally
  partition heals -> both sides' writes get reconciled/merged, possibly with conflicts
```

**Pourquoi c'est un piège :** « Choisir deux sur trois » est trompeur : la tolérance au partitionnement n'est pas optionnelle. Le vrai choix est C ou A *pendant une partition*, et il faut dire quelle défaillance est la pire ici : une lecture périmée ou une requête refusée.

#### Q38. 🟡 CAP est cité dans chaque entretien — qu'ajoute PACELC ? {#cap-gets-quoted-every-interview}

**Réponse :**

CAP ne parle que des partitions. **PACELC** ajoute le jour normal :

- s'il y a une **P**artition, choisir **A** ou **C** ;
- sinon (**E**lse), choisir la **L**atence ou la **C**ohérence.

Copier en synchrone vers une autre région donne la cohérence mais ajoute un aller-retour inter-régions à chaque écriture. Copier en asynchrone est rapide mais les lecteurs peuvent voir de l'ancien. Les partitions sont rares ; la latence se paie à chaque requête.

**Exemple :**

```text
DynamoDB (défaut)    : PA/EL  -> disponible en partition, faible latence, lectures cohérentes à terme
Spanner / CockroachDB: PC/EC  -> toujours cohérent, paie commit-wait / latence inter-région
```

**Pourquoi c'est un piège :** N'étiquetez pas une base « CP » ou « AP » comme si c'était fixe. Beaucoup laissent choisir par opération ; nommez le coût en latence de chaque choix.

### 10. Partitionnement et sharding {#topic-partitioning}

**Imaginez :** une poste avec plusieurs guichets, chacun servant une plage de noms de famille. Plus de guichets servent plus de monde, mais il faut savoir auquel aller.

#### Q39. 🟢 Que sont le partitionnement et le sharding, et quand en a-t-on besoin ? {#sharding-partitioning-methods}

**Réponse :**

- **Partitionnement** : découper une grosse table en morceaux. **Sharding** : placer ces morceaux sur **des machines différentes**.

| Méthode | Règle | Avantage | Risque |
|---|---|---|---|
| **Par plage** | Les commandes de janvier ici, de février là | Requêtes par plage, archivage facile | La partition la plus récente reçoit toutes les écritures |
| **Par hachage** | `hash(user_id) % 4` | Répartition régulière | Les requêtes par plage touchent tous les shards |
| **Par annuaire** | Une table de correspondance dit où vit chaque clé | Déplacements souples | Une pièce de plus, qui doit être rapide et disponible |
| **Vertical** | Séparer colonnes ou tables par domaine | Premier pas simple | N'aide pas une table énorme |

Répartissez les données sur plusieurs bases (*shards*), chacune détenant une tranche, pour étaler les écritures. Une **clé de shard** décide où vit une ligne, ex. `shard = hash(user_id) % 4`.

```text
user_id 17 ─ hash ─► Shard B     user_id 18 ─ hash ─► Shard D
Chaque shard gère ~1/4 des écritures et détient ~1/4 des données.
```

**Pièges**

- **Le sharding est le dernier recours**, pas le premier. Il rend difficiles les jointures et transactions entre shards et le rééquilibrage. Essayez d'abord index, batching, un matériel plus gros et le partitionnement dans une seule BD ([Q13](#horizontal-vertical-scaling-trade-off)).
- **Mauvaise clé = shard chaud.** Sharder par `country` met l'essentiel du trafic sur un shard ; par `created_at`, toutes les nouvelles écritures vont au dernier shard ([Q40](#database-shard-key-happens-bad), [S11](#one-database-shard-consistently-far)).
- `hash % N` redistribue presque toutes les lignes quand N change. Utilisez le hachage cohérent ou un annuaire ([Q41](#consistent-hashing-used-distributed-caches)).
- Les requêtes sans la clé de shard doivent interroger **tous les shards** (scatter-gather) et deviennent lentes.

**Évolutions :** hachage cohérent, service d'annuaire, shards par tenant, ou une base conçue pour l'écriture horizontale (Cassandra, DynamoDB, CockroachDB) quand vous savez d'avance que vous en aurez besoin.

#### Q40. 🟡 Comment choisit-on une clé de sharding de base de données, et que se passe-t-il avec un mauvais choix ? {#database-shard-key-happens-bad}

**Réponse :**

La **clé de sharding** décide quel shard détient une ligne. Une bonne clé répartit les données et surtout le **trafic**.

Une mauvaise clé crée un **shard chaud** :

- peu de valeurs distinctes (`pays`, quand 80 % des utilisateurs sont dans un seul),
- activité déséquilibrée (quelques comptes font l'essentiel du travail).

La corriger plus tard veut dire **re-sharder** un système en production, l'une des migrations les plus pénibles. Choisissez avec soin avant de construire autour.

**Exemple :**

```text
Sharded by `country`: 4 shards, one per region
  shard(US) -> 80% of all users and all traffic  <- hot shard
  shard(NZ), shard(IS), shard(LU) -> nearly idle

Cluster-wide CPU on the main dashboard reads "35% utilized" while shard(US) sits at 95%.
```

**Pourquoi c'est un piège :** Les moyennes cachent un shard chaud : le cluster semble occupé à 35 % alors qu'un shard est à 95 %. Surveillez chaque shard.

#### Q41. 🟡 Qu'est-ce que le consistent hashing, et pourquoi l'utilise-t-on pour les caches distribués et le sharding plutôt que le simple hashing modulo ? {#consistent-hashing-used-distributed-caches}

**Réponse :**

Avec `hash(clé) % N`, changer N (serveur ajouté ou retiré) déplace **presque toutes les clés**. Pour un cache, il se vide d'un coup et la base reçoit tout le trafic.

Le **consistent hashing** (hachage cohérent) place serveurs et clés sur un anneau imaginaire. Une clé appartient au serveur suivant dans le sens horaire. Ajouter ou retirer un serveur ne déplace que les clés entre lui et son voisin.

En pratique, chaque serveur reçoit plusieurs points sur l'anneau (**nœuds virtuels**), pour équilibrer la charge.

**Exemple :**

```text
Modulo, N=4->5 servers:  hash(key) % 4  vs  hash(key) % 5  -> ~80% of keys remap

Consistent hashing, ring with a 5th server added:
  only the keys between the new server and its counter-clockwise neighbor move
  -> roughly 1/5 of keys remap, not 4/5
```

**Pourquoi c'est un piège :** « Le consistent hashing aide » est un nom, pas une explication. Sachez dire pourquoi seule cette tranche de clés se déplace.

#### Q42. 🟡 Pourquoi ne pas utiliser partout des auto-increments ou des UUID aléatoires dans un système distribué ? {#auto-increment-ids-random-uuids}

**Réponse :**

- L'**auto-increment** (1, 2, 3...) demande un compteur central, et révèle combien vous avez de commandes.
- Les **UUID aléatoires** (UUIDv4) ne demandent aucune coordination, mais s'insèrent à des endroits aléatoires d'un index B-tree, ce qui ralentit les écritures.
- Préférez des **identifiants ordonnés dans le temps** : UUIDv7, ULID ou Snowflake.

Détails : [Persistance](persistence-sql-postgres.md#auto-increment-bigint-random-uuid). Le générateur est conçu dans [Q77](#design-distributed-unique-id-generator).

### 11. Traitement asynchrone {#topic-async}

**Imaginez :** un restaurant. Le serveur donne votre commande à la cuisine sur un ticket et passe à la table suivante. Les cuisiniers prennent les tickets quand ils sont libres.

#### Q43. 🟢 Quand place-t-on une file de messages dans une conception, et qu'apporte-t-elle ? {#put-message-queue-design-buy}

**Réponse :**

Une **file de messages** stocke les messages entre un **producteur** (qui envoie) et un **consommateur** (qui traite). Utilisez-la quand l'émetteur ne doit pas attendre :

- **Découplage** : l'émetteur fonctionne même si le récepteur est en panne.
- **Lissage de charge** : un pic devient une file d'attente au lieu d'une panne.
- **Nouvelle tentative** : les messages en échec sont réessayés ; les cas désespérés vont dans une **dead-letter queue (DLQ)**.

Le prix : le résultat arrive plus tard (cohérence à terme), les messages peuvent arriver **deux fois** donc les consommateurs doivent être idempotents (le faire deux fois = le faire une fois), l'ordre demande réflexion, et il y a une chose de plus à exploiter.

Pour les e-mails, les miniatures, l'indexation, l'analytique. Pas quand l'utilisateur a besoin de la réponse tout de suite.

**Exemple :**

```text
POST /signup -> INSERT user -> publish user.created -> 201 (fast)
consumers: welcome-email | analytics | search-index (independent, each retries then DLQ)
spike: 5k msg/s in, workers do 1k/s -> backlog grows 4k/s during the spike, drains after;
without the queue the same spike hits the email provider directly and times out.
```

#### Q44. 🟢 Comment sortir une tâche lente d'une requête HTTP ? {#background-jobs-message-queue}

**Symptôme :** une requête envoie un e-mail, génère un PDF ou appelle un partenaire lent. L'utilisateur regarde un spinner et les requêtes expirent. Si l'utilisateur n'a pas besoin du résultat pour voir la réponse, ne le faites pas dans la requête.

```text
Navigateur ─ POST /reports ─► API ─ met le job en file ─► renvoie 202 + jobId (en ~20 ms)
                                        │
                              File  ◄───┘
                                ├──► Worker 1 ─► génère le PDF ─► stocke le fichier, marque le job DONE
                                └──► Worker 2
Navigateur ─ GET /reports/jobId ─► "RUNNING" ... puis "DONE" + lien de téléchargement
```

Une file (RabbitMQ, SQS, Kafka, Redis streams) stocke durablement les jobs entre le producteur (API) et les consommateurs (workers). Elle les découple : l'API se moque que les workers soient lents, redémarrent ou soient multipliés.

```java
// producteur : rapide, renvoie immédiatement
@PostMapping("/reports")
public ResponseEntity<?> create(@RequestBody ReportRequest req) {
    String jobId = jobs.createPending(req);           // enregistrer la ligne du job : statut PENDING
    rabbit.convertAndSend("reports", new ReportJob(jobId));
    return ResponseEntity.accepted().body(Map.of("jobId", jobId));  // 202 Accepted
}
```

**Pièges**

- **Livraison au moins une fois.** Si un worker plante en plein job, le message est relivré : le même job peut tourner deux fois. Le job doit être **idempotent** ([sujet 14](#topic-reliability)) : ex. « si le rapport X est déjà DONE, ignorer ».
- **Messages empoisonnés.** Un job qui échoue toujours sera réessayé indéfiniment et bloquera le reste. Limitez les tentatives et envoyez-le dans une **dead-letter queue (DLQ)** pour inspection humaine.
- **Le retard cache les problèmes.** L'API semble saine pendant que la file grossit des heures. Alertez sur la profondeur de la file et l'*âge du plus vieux message* ([S3](#message-queue-backlog-grows-hours), [Q59](#backpressure-load-shedding-keep-overloaded)).
- Ne perdez pas le job entre « enregistrer en BD » et « publier dans la file » — utilisez le pattern outbox ([Q48](#update-database-publish-event-losing)).
- Les files non bornées transforment une panne en énorme tempête différée ; bornez-les.

**Évolutions :** files prioritaires (e-mail de réinitialisation avant la newsletter), jobs différés/planifiés ([Q84](#design-distributed-job-scheduler-cron)), files par tenant pour qu'un client n'affame pas les autres.

#### Q45. 🟡 De combien de workers avez-vous besoin ? {#worker-pool-sizing}

Un nombre fixe de workers qui prennent les jobs dans la file. La taille du pool est votre **limite de concurrence** : elle protège la base et les partenaires d'être inondés.

```java
@RabbitListener(queues = "reports", concurrency = "4-8")   // de 4 à 8 workers en parallèle
public void handle(ReportJob job) {
    if (jobs.isDone(job.id())) return;     // idempotent : sûr si livré deux fois
    byte[] pdf = generator.build(job);
    storage.save(job.id(), pdf);
    jobs.markDone(job.id());               // acquitter le message seulement après ce succès
}
```

**Pièges**

- **Trop peu de workers** → le retard grandit ; **trop** → vous surchargez la base ou l'API tierce. Dimensionnez avec les chiffres : jobs/s × secondes par job = workers nécessaires (100 jobs/s × 0,5 s ≈ 50 workers).
- Ne gardez pas une transaction BD ouverte pendant l'appel à un service externe lent.
- Donnez un **timeout** à chaque job pour qu'un job bloqué n'occupe pas un worker à jamais.
- À l'arrêt, terminez ou rendez les jobs en cours (arrêt gracieux) au lieu de les tuer.

**Évolutions :** autoscaling des workers sur la profondeur de file (Kubernetes KEDA), pools séparés pour jobs rapides et lents, un moteur de workflow (Temporal, Step Functions) pour les jobs multi-étapes avec état et retries.

#### Q46. 🟡 File ou publication/abonnement, et que veut dire « au plus / au moins / exactement une fois » ? {#queue-vs-pubsub-delivery-guarantees}

**Réponse :**

- **File** : chaque message est traité par **un seul** worker (on partage le travail).
- **Publication/abonnement** (pub/sub) : chaque message est livré à **chaque** groupe abonné (on annonce un fait : « commande passée »).
- **Kafka** est un journal : les messages restent, chaque groupe de consommateurs lit à son rythme, et l'ordre est garanti dans une **partition**.

| Garantie | Signification | Risque |
|---|---|---|
| Au plus une fois | Envoyé, jamais réessayé | Perte |
| **Au moins une fois** | Réessayé jusqu'à l'accusé de réception | Doublons (le choix habituel) |
| Exactement une fois | Inatteignable de bout en bout entre systèmes | On obtient l'effet avec au-moins-une-fois + traitement idempotent |

**Exemple :**

```text
OrderPlaced (clé = id de commande)
  -> groupe e-mail :      envoie la confirmation
  -> groupe analytique :  compte la vente
  -> groupe stock :       réserve les articles
```

Voir [Messaging](messaging-rabbitmq-kafka.md).

#### Q47. 🟡 Comment absorber plus d'écritures que la base n'en supporte ? {#batching-async-writes}

Les lectures peuvent être mises en cache ; pas les écritures : chacune doit atteindre un stockage durable. Avant d'ajouter des machines, groupez les écritures, puis différez-les.

**Batching**

Regroupez beaucoup de petites écritures en une opération plus grosse. Chaque aller-retour et chaque commit de transaction a un coût fixe ; le payer une fois pour 500 lignes vaut mieux que 500 fois.

```sql
-- lent : 1 000 allers-retours, 1 000 commits
INSERT INTO events(user_id, type) VALUES (1, 'click');   -- x1000

-- rapide : 1 aller-retour, 1 commit
INSERT INTO events(user_id, type) VALUES (1,'click'), (2,'view'), ... ;  -- 1000 lignes
```

```java
// Spring JDBC : envoyer les lignes par paquets de 500
jdbc.batchUpdate("INSERT INTO events(user_id, type) VALUES (?, ?)", events, 500,
    (ps, e) -> { ps.setLong(1, e.userId()); ps.setString(2, e.type()); });
```

**Pièges**

- Des lots plus gros signifient **plus de latence** pour le premier élément (il attend que le lot se remplisse) et **plus de perte** si le processus plante avant l'envoi. Vidangez sur *taille ou durée*, selon le premier atteint (ex. 500 lignes ou 200 ms).
- Une mauvaise ligne peut faire échouer tout le lot. Décidez : réessayer ligne par ligne, ou envoyer les mauvaises lignes vers une table de rejet.
- Les lots énormes gardent des verrous et gonflent le journal de transactions. Restez modéré (quelques centaines à quelques milliers).

**Évolutions :** `COPY` (chargement en masse Postgres), tampons d'écriture vidangés par minuterie, puis écritures asynchrones (ci-dessous).

**Écritures asynchrones**

Acceptez l'écriture rapidement, mettez-la dans une file ou un journal durable, et laissez un consommateur l'écrire en base au rythme que la base supporte. L'utilisateur reçoit une réponse rapide (« reçu »), pas « enregistré ».

```text
Client ─► API ─► File (Kafka/RabbitMQ) ─► Consommateur ─► Base
          └ renvoie 202 Accepted        (absorbe les pics ; la BD voit un flux régulier)
```

**Pièges**

- Le client ne peut pas relire immédiatement son écriture (elle n'est pas encore stockée). Renvoyez un id et laissez l'UI afficher « en attente », ou interrogez le statut.
- Ordre et doublons : les files livrent en général *au moins une fois*, donc les consommateurs doivent être idempotents ([sujet 14](#topic-reliability)).
- Si la file est en panne ou pleine, vous avez déplacé la panne, pas supprimé. Bornez la file et surveillez le retard (voir [Q59](#backpressure-load-shedding-keep-overloaded), [S3](#message-queue-backlog-grows-hours)).
- Ne l'utilisez pas pour les écritures où l'utilisateur attend un oui/non immédiat (autorisation de paiement, réservation de place).

**Évolutions :** journal partitionné (Kafka) pour l'ordre par clé, pattern outbox pour que « enregistrer + publier » ne réussisse pas à moitié ([Q48](#update-database-publish-event-losing)).

#### Q48. 🟡 Comment mettre à jour la base *et* publier un événement sans perdre l'un des deux ? {#update-database-publish-event-losing}

**Réponse :**

Le problème : « enregistrer la commande, puis publier `OrderPlaced` » peut planter entre les deux.

L'**outbox transactionnelle** :

1. Dans **une seule** transaction locale, écrire la ligne de commande **et** une ligne `outbox`.
2. Un relais lit l'outbox et publie l'événement (au moins une fois).
3. Les consommateurs sont idempotents, donc un doublon ne fait aucun mal.

Détails : [outbox en messaging](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve) et [double écriture vs polling vs CDC](messaging-rabbitmq-kafka.md#compare-dual-writes-polling-outbox).

#### Q49. 🟡 Traitement par lots ou en flux ? {#batch-vs-stream-processing}

**Réponse :**

| | Par lots (batch) | En flux (stream) |
|---|---|---|
| Traite | Un gros ensemble d'un coup, à heures fixes | Chaque événement à son arrivée |
| Délai | Minutes à heures | Millisecondes à secondes |
| Outils | Spark, jobs SQL, Airflow pour planifier | Kafka Streams, Flink |
| Exemple | Le rapport des ventes de la nuit | Alerte à la fraude au moment du paiement |

Le flux est plus dur à exploiter (événements en retard, état, rejeu). Si un résultat par heure suffit, faites du batch.

**Exemple :**

```text
batch :  chaque nuit  SELECT day, sum(total) FROM orders GROUP BY day
stream : OrderPaid -> ajouter au total de la minute en cours -> tableau de bord en direct
```

### 12. Mises à jour en temps réel {#topic-realtime}

**Imaginez :** attendre un colis. On peut appeler toutes les quelques minutes, rester en ligne jusqu'à avoir une nouvelle, ou demander à recevoir un SMS.

#### Q50. 🟢 Comment le serveur peut-il dire au navigateur que quelque chose a changé ? {#realtime-long-polling}

**Symptôme.** L'utilisateur doit voir les changements sans rafraîchir : messages de chat, un chauffeur sur une carte, un score en direct, un badge de notification. HTTP simple ne permet que au client de demander ; le serveur ne peut pas parler le premier. Trois façons de contourner :

| | Long polling | Server-sent events (SSE) | WebSocket |
|---|---|---|---|
| Direction | serveur → client (le client redemande) | serveur → client seulement | dans les deux sens |
| Connexion | requêtes HTTP répétées, chacune maintenue ouverte | une longue réponse HTTP | une connexion TCP persistante « upgradée » |
| Reconnexion intégrée | à écrire | oui (`EventSource`) | à écrire |
| Passe les proxys | partout | presque partout | en général, config requise |
| À utiliser pour | mises à jour simples/rares, legacy | notifications, flux en direct, tableaux de bord, barres de progression | chat, jeux, édition collaborative |

**Règle de base :** commencez par le plus simple qui convient. Si le serveur ne fait que *pousser*, utilisez SSE. Passez au WebSocket seulement quand le client envoie aussi beaucoup de messages.

**Long polling**

Le client demande « du nouveau ? » et le serveur **garde la requête ouverte** jusqu'à ce qu'il y ait du nouveau (ou ~30 s), puis répond ; le client redemande aussitôt.

```js
async function poll() {
  while (true) {
    const res = await fetch('/updates?since=' + lastId);  // le serveur attend jusqu'à 30 s
    if (res.status === 200) { render(await res.json()); lastId = ...; }
    // 204 (rien de neuf) -> on reboucle et on redemande
  }
}
```

**Pièges :** chaque mise à jour coûte une requête/réponse HTTP complète (en-têtes, auth) ; un trou entre deux requêtes peut faire rater des événements, donc envoyez toujours « depuis le dernier id ». Beaucoup de requêtes en attente bloquent des threads sur les serveurs bloquants.
**Évolution :** passer à SSE ou WebSocket pour une latence plus basse ou beaucoup de clients.

#### Q51. 🟢 Quand les server-sent events suffisent-ils ? {#server-sent-events}

Une réponse HTTP normale qui ne se termine jamais ; le serveur écrit des lignes `data: ...` quand il veut. `EventSource` du navigateur se reconnecte automatiquement et peut reprendre avec `Last-Event-ID`.

```java
@GetMapping(value = "/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter track(@PathVariable long id) {
    SseEmitter emitter = new SseEmitter(0L);          // pas de timeout
    registry.add(id, emitter);                          // plus tard : emitter.send("PREPARING")
    emitter.onCompletion(() -> registry.remove(id, emitter));  // <- nettoyer sinon fuite mémoire
    return emitter;
}
```

```js
const es = new EventSource('/orders/42/events');
es.onmessage = e => showStatus(e.data);
```

**Pièges :** un seul sens ; les navigateurs limitent à ~6 connexions par domaine en HTTP/1.1 (sans souci en HTTP/2) ; les proxys qui mettent les réponses en tampon peuvent retarder les événements (désactiver le buffering, envoyer un commentaire périodique comme heartbeat).
**Évolution :** WebSocket si le client doit aussi envoyer des messages fréquents.

#### Q52. 🟡 Que changent les WebSockets, et que coûtent-ils ? {#websockets-cost}

Une seule connexion TCP « upgradée » depuis HTTP (`Upgrade: websocket`) qui reste ouverte ; chaque côté envoie des messages à tout moment avec très peu de surcoût.

```js
const ws = new WebSocket('wss://chat.example.com/ws');   // wss = chiffré
ws.onmessage = e => addMessage(JSON.parse(e.data));
ws.send(JSON.stringify({ room: 'general', text: 'hi' }));
```

**Pièges**

- **Les connexions ont un état**, donc on ne peut pas traiter les serveurs comme « juste sans état » ([Q14](#service-stateless-matter-scaling-resilience)). Avec 3 serveurs, A et B peuvent être connectés à des serveurs différents. Utilisez un canal pub/sub (Redis, Kafka) ou une table utilisateur → passerelle pour relayer les messages ([Q87](#design-chat-system-like-whatsapp)).
- 100 000 connexions ouvertes consomment mémoire et descripteurs de fichiers ; prévoyez la capacité par nœud et scalez les passerelles séparément de la logique métier.
- Il faut écrire la reconnexion avec backoff (voir [sujet 14](#topic-reliability)), des heartbeats (ping/pong) pour détecter les connexions mortes, et l'authentification à la connexion (les jetons expirent alors que la socket reste ouverte).
- Les load balancers doivent supporter les WebSockets et de longs timeouts d'inactivité.
- À la reconnexion, le client a pu rater des messages : donnez des ids/numéros de séquence aux messages et laissez le client demander « tout après #1234 ».

**Évolutions :** une passerelle managée (API Gateway WebSocket, Pusher, Ably) plutôt que la vôtre, ou une bibliothèque avec solutions de repli (Socket.IO).

### 13. Recherche {#topic-search}

**Imaginez :** l'index à la fin d'un livre : on cherche un mot, on obtient les numéros de page.

#### Q53. 🟢 Comment une fonction de recherche s'intègre-t-elle ? Pourquoi pas simplement `LIKE '%terme%'` sur la base principale ? {#search-feature-fit-design-just}

**Réponse :**

`LIKE '%portable%'` ne peut pas utiliser un index normal : il lit toutes les lignes. La recherche a besoin d'un **index inversé** (mot → liste de documents), avec classement, formes des mots (courir, courant) et tolérance aux fautes.

- Outils : la recherche plein texte de PostgreSQL, ou Elasticsearch / OpenSearch.
- L'index de recherche est une **copie**. SQL reste la source de vérité, les changements arrivent à l'index par une outbox ou du CDC, et l'index peut toujours être reconstruit.
- La recherche est donc un peu en retard (cohérente à terme).
- Commencez avec PostgreSQL si les données sont petites ; passez à un moteur de recherche quand la pertinence, les filtres ou le volume l'exigent.

Voir [Elasticsearch & OpenSearch](elasticsearch-opensearch.md).

Dans PostgreSQL, l'index est une colonne `tsvector` ; les moteurs classent les résultats avec une formule comme **BM25** et ajoutent des facettes (filtres avec compteurs).

**Exemple :**

```sql
-- scans the whole table: a leading wildcard cannot use a B-tree index
SELECT id FROM products WHERE title LIKE '%laptop%';

-- Postgres full-text: inverted index (GIN) + ranking
ALTER TABLE products ADD COLUMN tsv tsvector GENERATED ALWAYS AS
  (to_tsvector('english', title || ' ' || coalesce(description, ''))) STORED;
CREATE INDEX ON products USING gin (tsv);
SELECT id FROM products WHERE tsv @@ plainto_tsquery('english', 'laptop bag')
ORDER BY ts_rank(tsv, plainto_tsquery('english', 'laptop bag')) DESC LIMIT 20;
```

### 14. Fiabilité {#topic-reliability}

**Imaginez :** appeler un collègue débordé. On n'attend pas indéfiniment (timeout), on rappelle un peu plus tard (retry avec backoff), on évite de donner deux fois la même consigne (idempotence), et après plusieurs échecs on arrête d'appeler un moment (circuit breaker).

Les réseaux perdent des paquets, les services redémarrent, les partenaires expirent. À grande échelle, quelque chose est *toujours* en panne. Le but n'est pas « ne jamais échouer » mais « échouer sans que les utilisateurs le remarquent et sans aggraver les choses ».

#### Q54. 🟢 Pourquoi mettre un timeout sur chaque appel, et qu'est-ce qu'un bulkhead ? {#timeouts-bulkheads}

**Réponse :**

- Un **timeout** est la durée maximale d'attente. Sans lui, une dépendance muette retient vos threads jusqu'à ce qu'il n'en reste aucun.
- Fixez un timeout de **connexion** et un timeout de **lecture**, plus courts que celui de votre propre appelant.
- Un **bulkhead** (cloison) donne à chaque dépendance son propre pool limité, comme les compartiments étanches d'un navire : l'un peut se remplir sans couler le reste.
- **Dégradation progressive** : masquer ou simplifier une fonction secondaire au lieu de faire échouer la page.

**Exemple :**

```java
var client = HttpClient.newBuilder().connectTimeout(Duration.ofMillis(500)).build();
var request = HttpRequest.newBuilder(uri).timeout(Duration.ofSeconds(2)).build();  // jamais plus de 2 s

var recoPermits = new Semaphore(10);   // bulkhead : au plus 10 appels aux recommandations à la fois
if (!recoPermits.tryAcquire()) return popularProducts();
```

#### Q55. 🟢 Comment réessayer sans risque ? {#retries-backoff-jitter}

Une panne transitoire (timeout, `503`) réussit souvent un instant plus tard, donc on réessaie. Mais **attendez plus longtemps à chaque fois** (backoff exponentiel : 1 s, 2 s, 4 s, 8 s) et ajoutez du **jitter** (un aléa), pour que des milliers de clients ne réessaient pas au même instant.

```java
Duration delay = Duration.ofMillis(200);
for (int attempt = 1; attempt <= 4; attempt++) {
    try { return client.call(); }                       // toujours mettre un timeout sur cet appel
    catch (TransientException e) {
        if (attempt == 4) throw e;                       // abandonner : plafonner les tentatives
        long jitter = ThreadLocalRandom.current().nextLong(delay.toMillis() / 2 + 1);
        sleep(delay.toMillis() + jitter);                // 200, 400, 800 ms + aléa
        delay = delay.multipliedBy(2);
    }
}
```

**Pièges**

- **Tempête de retries.** Si un service peine déjà et que chaque client réessaie 3 fois, la charge triple au pire moment. Plafonnez les tentatives, utilisez du jitter et un *budget de retries* (retries ≤ ~10 % du trafic) ([S14](#slow-dependency-triggers-full-system)).
- **Ne réessayez que ce qui est réessayable** : timeouts, `502/503/504`, `429` (en respectant `Retry-After`). Ne réessayez jamais `400`/`404`/erreurs de validation — elles échoueront pareil.
- **Réessayez à un seul niveau.** Si A réessaie B, B réessaie C et C réessaie D, 3 × 3 × 3 = 27 appels frappent D.
- Réessayer une écriture sans protection peut la **dupliquer** (outil suivant).
- Pas de timeout = pas de signal d'échec. Définissez toujours des timeouts de connexion et de lecture.

**Évolutions :** bibliothèques (Resilience4j `@Retry`, Spring Retry), budgets de retries, et dead-letter queue pour les jobs quand les retries sont épuisés.

#### Q56. 🟢 Qu'est-ce que l'idempotence et comment l'implémenter ? {#idempotency-basics}

Une opération est **idempotente** si la faire deux fois a le même effet que la faire une fois. `PUT /users/1 {name: "Ana"}` est naturellement idempotent. « Débiter 50 € » ne l'est pas : si la réponse est perdue et que le client réessaie, le client est débité deux fois.

La solution : le client génère une **clé d'idempotence** unique par action logique et l'envoie à chaque retry. Le serveur mémorise le résultat de cette clé.

```http
POST /payments
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7
{"amount": 50, "currency": "EUR"}
```

```sql
-- la base garantit « une seule fois » même avec des retries concurrents
CREATE TABLE payments (
  idempotency_key text PRIMARY KEY,   -- <- la contrainte d'unicité est la vraie protection
  status text, response jsonb
);
INSERT INTO payments(idempotency_key, status) VALUES (:key, 'PROCESSING')
ON CONFLICT (idempotency_key) DO NOTHING;   -- 0 ligne insérée => doublon : renvoyer la réponse stockée
```

**Pièges**

- « Vérifier si ça existe, puis insérer » dans le code applicatif est une **race condition** : deux retries concurrents passent la vérification. Utilisez une contrainte d'unicité ou un insert atomique ([Q57](#idempotency-key-trap-client-retries)).
- Même clé avec un **corps différent** doit être rejetée (`422`), pas acceptée silencieusement.
- Gardez les clés assez longtemps pour couvrir la plus longue fenêtre de retry (ex. 24 h), puis expirez-les.
- Les consommateurs de messages en ont besoin aussi : stockez les ids traités, ou rendez la mise à jour naturellement idempotente (`SET status = 'SHIPPED'` plutôt que `quantity = quantity - 1`).
- Un timeout signifie *inconnu*, pas *échoué*. Pour l'argent, interrogez le statut avant de réessayer ([Q92](#design-payment-flow-never-charge)).

**Évolutions :** stocker la réponse complète pour qu'un rejeu renvoie la réponse d'origine ; utiliser des clés naturelles (id de commande) quand elles existent ; dédupliquer avec le pattern outbox/inbox.

#### Q57. 🟡 Quel est le piège de l'idempotency key quand un client retente une écriture après un timeout ? {#idempotency-key-trap-client-retries}

**Réponse :**

Le serveur a enregistré la commande, mais la réponse s'est perdue. Le client ne peut pas le savoir, il renvoie la requête, et sans protection vous obtenez une deuxième commande et un deuxième débit.

Le remède est une **clé d'idempotence** :

1. Le client crée une clé par action (pas par tentative HTTP).
2. Le serveur stocke la clé avec le résultat.
3. Sur une clé répétée, il renvoie le résultat stocké.

La garantie doit venir d'une **contrainte d'unicité** dans le stockage ; une vérification en mémoire laisse passer deux tentatives simultanées.

**Exemple :**

```sql
POST /orders
Idempotency-Key: 7f3a9c21-...   <- same key on every retry of THIS logical request

Attempt 1: times out client-side after the server already committed the order
Attempt 2 (retry, same key): server finds the key already recorded -> returns the
                              original order's result, does NOT insert a new row

CREATE UNIQUE INDEX ON idempotency_keys (key);  -- the actual enforcement point
```

**Pourquoi c'est un piège :** « Il suffit de réessayer après un timeout » est vrai pour les lectures, faux pour les écritures. Un timeout ne veut pas dire que la requête a échoué.

#### Q58. 🟢 Qu'est-ce qu'un circuit breaker ? {#circuit-breaker-basics}

Si une dépendance est clairement en panne, l'appeler plus fort gaspille threads et temps. Un circuit breaker (comme le disjoncteur de votre tableau électrique) **arrête les appels un moment** et échoue vite.

```text
CLOSED ──(taux d'échec > 50 % sur les 20 derniers appels)──► OPEN
  ▲                                                          │ tous les appels échouent instantanément
  │                                                          │ pendant 30 s
  └──(l'appel de test réussit)── HALF-OPEN ◄──(attente finie)┘
                          (laisse passer quelques appels de test)
```

```java
@CircuitBreaker(name = "recommendations", fallbackMethod = "defaultRecs")
public List<Item> recommendations(long userId) { return recoClient.fetch(userId); }

private List<Item> defaultRecs(long userId, Throwable t) {
    return popularItems.top(10);       // réponse dégradée mais utile plutôt qu'une page d'erreur
}
```

**Pièges**

- Sans **repli (fallback)**, le breaker transforme juste des erreurs lentes en erreurs rapides. Décidez du comportement dégradé : données en cache, valeur par défaut, ou masquer la fonctionnalité.
- Seuils trop sensibles → le circuit s'ouvre et se referme sur quelques erreurs ; trop laxistes → il ne s'ouvre jamais. Réglez avec le trafic réel et surveillez les changements d'état.
- Un breaker ne remplace pas les **timeouts** — il en a besoin pour détecter les pannes.
- Ne mettez pas un seul breaker autour de *tout* ; un par dépendance, pour qu'un partenaire défaillant ne coupe pas les sains (idée du *bulkhead*).

**Évolutions :** bulkheads (pools de threads/connexions séparés par dépendance), load shedding ([Q59](#backpressure-load-shedding-keep-overloaded)), un service mesh (Istio/Envoy) qui applique retries et breakers hors du code. Voir l'histoire complète d'une panne dans [S14](#slow-dependency-triggers-full-system) et [R1](#service-calls-b-calls-c).

#### Q59. 🟡 Comment le backpressure et le load shedding maintiennent-ils un système surchargé en vie, et que se passe-t-il sans eux ? {#backpressure-load-shedding-keep-overloaded}

**Réponse :**

Quand il arrive plus de travail que le système ne peut en faire, il s'empile dans des files. La latence monte, la mémoire se remplit, les timeouts tombent, les clients réessaient, et les retries ajoutent de la charge. Le système peut rester à terre même après la fin du pic.

Deux défenses :

- **Backpressure** : dire à l'émetteur de ralentir (files bornées, consommateurs qui tirent à leur rythme).
- **Load shedding** (délestage) : refuser tôt et à peu de frais le travail en trop (`429` ou `503` avec `Retry-After`), pour que les requêtes acceptées restent rapides. Sacrifier d'abord le moins important.

Habitudes complémentaires : timeouts, retries avec backoff et budget, circuit breakers, bulkheads. L'autoscaling aide mais prend des minutes ; la surcharge arrive en secondes.

Exemples de backpressure : une file bornée qui refuse quand elle est pleine, la demande des reactive streams, les fenêtres TCP, les consommateurs Kafka qui tirent.
- En délestant, gardez les health checks et les clients payants avant le trafic batch, et transmettez l'échéance aux appels en aval.
- Un système qui reste à terre après la fin du pic est une **panne métastable** ([S14](#slow-dependency-triggers-full-system)).

**Exemple :**

```java
// Bounded work queue: when full, reject immediately instead of queueing forever.
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    16, 16, 0, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200),                    // bounded: at most 200 waiting
    new ThreadPoolExecutor.AbortPolicy());            // -> RejectedExecutionException

@PostMapping("/reports")
ResponseEntity<?> create(@RequestBody ReportRequest r) {
    try {
        pool.execute(() -> reports.generate(r));
        return ResponseEntity.accepted().build();
    } catch (RejectedExecutionException e) {
        return ResponseEntity.status(503).header("Retry-After", "5").build();   // shed load early
    }
}
```

**Pourquoi c'est un piège :** Les équipes disent « ajoutons des serveurs » et laissent les files sans limite. Une file sans limite transforme la surcharge en minutes de latence, puis en plantage par manque de mémoire.

### 15. Coordination distribuée {#topic-coordination}

**Imaginez :** une équipe qui travaille par courrier sans horloge commune : qui commande, qu'est-ce qui s'est passé en premier, et le collègue silencieux est-il parti ou juste lent ?

#### Q60. 🟡 Que sont le consensus et l'élection de leader ? {#consensus-leader-election}

**Réponse :**

- **Consensus** : plusieurs nœuds se mettent d'accord sur une valeur même si certains tombent. Algorithmes : **Raft**, **Paxos**.
- **Élection de leader** : ils s'accordent sur qui commande. Seul le leader écrit ou exécute la tâche.
- Il faut une **majorité** : 3 nœuds survivent à 1 panne, 5 à 2. Un nombre pair n'apporte rien.
- **Split brain** : deux nœuds se croient leader en même temps. La règle de majorité l'empêche : le côté minoritaire ne peut pas gagner.
- N'écrivez pas le vôtre : utilisez etcd, ZooKeeper, ou votre base.

**Exemple :**

```text
5 nœuds, le réseau se coupe en 3 | 2
côté à 3 : élit un leader, continue de travailler
côté à 2 : pas de majorité, refuse les écritures
```

#### Q61. 🟡 Pourquoi ne peut-on pas se fier aux horloges pour ordonner les événements ? {#clocks-ordering-events}

**Réponse :**

- Chaque machine a son horloge, et elles diffèrent de quelques millisecondes ou plus (**NTP**, le protocole de synchronisation, ne fait que réduire l'écart).
- « L'horodatage le plus récent gagne » peut donc jeter en silence la vraie dernière écriture.
- Une **horloge logique** (de Lamport) est un compteur qui voyage avec les messages : un effet a toujours un nombre plus grand que sa cause.
- Une **horloge vectorielle** garde un compteur par nœud, et sait en plus dire que deux changements étaient **concurrents** (un vrai conflit).
- Solution la plus simple : un seul écrivain qui distribue des **numéros de séquence** (par conversation, par compte).

**Exemple :**

```text
A envoie « question » avec le compteur 4 -> B la reçoit et met son compteur à max(le sien, 4) + 1 = 5
La « réponse » de B porte 5 : tout le monde peut la placer après la question
```

#### Q62. 🟡 Comment les nœuds savent-ils qu'un autre est mort ? {#failure-detection-gossip}

**Réponse :**

- **Heartbeat** : chaque nœud dit régulièrement « je suis vivant ». Un silence trop long signifie « soupçonné mort ».
- On ne peut jamais distinguer mort et lent. Un délai court écarte des nœuds sains ; un long réagit tard.
- **Gossip** (rumeur) : chaque nœud dit à quelques autres, au hasard, ce qu'il sait. La nouvelle atteint vite tout le cluster, sans superviseur central (Cassandra, Consul).

**Exemple :**

```text
un heartbeat par seconde, suspect après 5 manqués -> 5 s pour s'en apercevoir
une pause du ramasse-miettes de 7 s ressemble exactement à un plantage
```

#### Q63. 🔴 Pourquoi un lock distribué (Redis `SET NX`, ZooKeeper, ligne de base de données) n'est-il pas aussi sûr qu'il en a l'air, et que sont les fencing tokens ? {#isn-distributed-lock-redis-set}

**Réponse :**

Un **lock distribué** doit laisser un seul worker agir à la fois. Le piège : son détenteur peut se tromper en croyant le détenir encore.

1. Le lock expire après un **TTL** (pour qu'un détenteur planté ne bloque pas tout le monde).
2. Le worker A se fige (longue pause du ramasse-miettes, réseau lent) et le lock expire.
3. Le worker B prend le lock.
4. A se réveille et écrit. Les deux ont écrit.

Vérifier « est-ce que je le détiens encore ? » juste avant d'écrire n'aide pas : la pause peut survenir après la vérification.

Le remède est un **fencing token** : le service de lock donne un numéro toujours croissant ; le stockage refuse une écriture dont le numéro est inférieur à un numéro déjà vu.

Si ce n'est pas possible, rendez l'action idempotente, ou utilisez une écriture conditionnelle (`WHERE version = ?`). Utilisez les locks pour éviter le travail en double (efficacité), pas pour garantir l'exactitude.

Il arrive la même chose avec des horloges décalées, ou si le primaire Redis tombe avant d'avoir copié la clé du lock sur son réplica. Pour une vraie exclusion mutuelle, préférez les verrous de ligne ou contraintes d'unicité de la base, ou etcd/ZooKeeper avec fencing.

**Exemple :**

```text
worker A: acquires lock, token=33   ── long GC pause ──────────────► writes (token=33)  REJECTED
lock TTL expires
worker B: acquires lock, token=34 ──► writes (token=34) OK   (storage remembers max token = 34)

storage rule:  if request.token < max_seen_token: reject
```

```sql
-- Optimistic alternative: the write only succeeds if nobody changed the row meanwhile.
update accounts set balance = :new, version = version + 1
where id = :id and version = :expected_version;      -- 0 rows updated -> conflict, retry
```

**Pourquoi c'est un piège :** `SET key value NX PX 30000` ressemble à un mutex. Il ne casse que pendant de rares pauses et failovers que les tests ne montrent jamais.

#### Q64. 🔴 Filtre de Bloom, HyperLogLog, count-min sketch, arbre de Merkle : à quoi servent-ils ? {#probabilistic-data-structures}

**Réponse :** de petites structures qui répondent à une question sur d'énormes données avec très peu de mémoire.

| Structure | Question | Erreur | Usage |
|---|---|---|---|
| **Filtre de Bloom** | Cet élément est-il dans l'ensemble ? | « Non » est certain, « oui » peut être faux | Éviter des lectures disque pour des clés absentes ; « URL déjà explorée ? » |
| **HyperLogLog** | Combien d'éléments *distincts* ? | Environ 1 % | Visiteurs uniques (Redis `PFADD`, `PFCOUNT`) |
| **Count-min sketch** | Combien de fois cet élément est-il apparu ? | Peut surestimer | Produits les plus vus, clés chaudes |
| **Arbre de Merkle** | Ces deux copies diffèrent-elles, et où ? | Aucune | Synchroniser des réplicas, Git, ne transférer que ce qui a changé |

**Exemple :**

```text
1 milliard d'URL dans un ensemble exact de hachés : des dizaines de Go
filtre de Bloom à 1 % de faux positifs :            environ 1,2 Go
```

Un arbre de Merkle compare un seul haché au sommet ; s'il diffère, il ne descend que dans les branches différentes.

### 16. Styles d'architecture {#topic-architecture}

**Imaginez :** un grand magasin avec des rayons (monolithe) ou une rue de petites boutiques spécialisées (microservices). La rue est souple, mais les marchandises doivent maintenant traverser la chaussée.

#### Q65. 🟢 Monolithe, monolithe modulaire, microservices : quelle différence ? {#monolith-microservices-styles}

**Réponse :**

| Style | Forme | Avantage | Prix |
|---|---|---|---|
| **Monolithe** | Une application, un déploiement | Simple à construire, tester et exploiter | Les équipes se gênent quand il grandit |
| **Monolithe modulaire** | Un déploiement, des modules internes stricts | Frontières claires, toujours simple | Demande de la discipline |
| **Microservices** | Plusieurs services, chacun avec ses données | Déploiement et échelle indépendants | Pannes réseau, données distribuées, exploitation lourde |

Dans une application, les **couches** séparent les rôles : contrôleur (HTTP) → service (règles métier) → repository (base).

**Exemple :**

```text
monolithe :     shop.jar (catalogue + commandes + paiements) -> une base
microservices : catalogue-svc -> db1,  order-svc -> db2,  payment-svc -> db3
```

#### Q66. 🟡 Quand un monolithe est-il préférable aux microservices, et quel est le vrai coût de choisir les microservices trop tôt ? {#monolith-better-choice-microservices-real}

**Réponse :**

Un monolithe est le meilleur choix par défaut pour une petite équipe, un produit jeune, ou un domaine pas encore clair.

Découper trop tôt coûte cher :

- de mauvaises frontières sont bien plus dures à corriger entre services que dans une même base de code,
- une petite équipe exploite alors un système distribué dont elle n'a pas besoin.

Les microservices paient quand l'indépendance des équipes, du déploiement ou de l'échelle est un problème que vous avez **maintenant**.

**Exemple :**

```text
Year 1, 4-person team splits into "user-service", "order-service", "notification-service" —
the actual bounded contexts weren't known yet, so "order" needs "user" data on every
request: a chatty network call replaces what used to be one in-process join, and the team
now debugs 3 deployments instead of 1 for every feature.
```

**Pourquoi c'est un piège :** « Les microservices sont le choix moderne et scalable » n'est pas un argument. Nommez la contrainte qui justifie le découpage.

#### Q67. 🔴 Two-phase commit vs sagas — comment garde-t-on des données cohérentes entre plusieurs services sans base de données partagée ? {#two-phase-commit-sagas-keep}

**Réponse :**

**Two-phase commit (2PC)** : un coordinateur demande à chaque participant de *se préparer* (et de verrouiller), puis dit à tous de *valider*.

- Vraiment atomique.
- Mais les verrous restent tenus pendant l'échange, un coordinateur en panne laisse les participants **bloqués**, et beaucoup de brokers, d'API SaaS et de bases NoSQL ne le gèrent pas.

**Saga** : une chaîne de transactions locales. Si une étape échoue, les précédentes sont annulées par des **actions de compensation** (rembourser, libérer le stock).

- **Chorégraphie** : les services réagissent aux événements des autres. Simple avec peu d'étapes, dur à suivre ensuite.
- **Orchestration** : un coordinateur garde l'état du processus. Plus facile à comprendre, surveiller et limiter dans le temps.

Concevez en conséquence :

- les états intermédiaires sont visibles (une commande reste « en attente »),
- les compensations sont idempotentes, peuvent échouer, et demandent alors des retries ou un humain,
- les étapes irréversibles (envoyer un e-mail, expédier) passent **en dernier**,
- chaque étape publie son événement via une outbox.

Le mieux est d'éviter la transaction distribuée : gardez les données fortement liées dans un même service.

Le 2PC (standard **XA**) réduit aussi le débit : gardez-le pour une plateforme de confiance où tous les participants le gèrent.

**Exemple :**

```text
Order saga (orchestrated):
  1. Orders:    create order PENDING                  compensation: mark CANCELLED
  2. Payments:  charge card                            compensation: refund
  3. Inventory: reserve stock                          compensation: release stock
  4. Shipping:  create shipment (irreversible - last)  compensation: n/a
  step 3 fails  ->  refund (2), cancel order (1); each compensation is idempotent and retried
```

**Pourquoi c'est un piège :** « On utilise une saga » sans échec de compensation, idempotence, états intermédiaires visibles ni outbox est incomplet. « Exactement une fois » entre services veut en général dire au-moins-une-fois plus traitement idempotent.

*Voir aussi :* [Messaging Q26](messaging-rabbitmq-kafka.md#saga-pattern-orchestration-choreography-trade) (orchestration vs chorégraphie) et [Messaging Q31](messaging-rabbitmq-kafka.md#design-saga-order-payment-inventory) (une saga détaillée).

#### Q68. 🟡 Que sont l'architecture orientée événements et l'event sourcing ? {#event-driven-event-sourcing}

**Réponse :**

- **Orientée événements** : un service publie ce qui s'est passé (`OrderPlaced`) ; d'autres réagissent. L'émetteur ne sait pas qui écoute.
  - Avantage : couplage faible, un consommateur peut être en panne, facile d'en ajouter un.
  - Prix : cohérence à terme, traçage plus dur, doublons et changements de schéma.
- **Event sourcing** : stocker la **liste des événements** comme vérité, et en calculer l'état courant.
  - Avantage : historique complet, on peut reconstruire n'importe quelle vue.
  - Prix : bien plus complexe ; les schémas des vieux événements vivent pour toujours.
- Ce sont deux choses différentes : on peut échanger des événements entre services et garder des tables ordinaires.

**Exemple :**

```text
table ordinaire : compte 7, solde = 70
event sourcing :  Deposited 100, Withdrew 50, Deposited 20  -> solde = 70 (et on sait pourquoi)
```

#### Q69. 🟡 Qu'est-ce que CQRS, et quand cela vaut-il le coup ? {#cqrs-separate-reads-writes}

**Symptôme.** Un seul modèle de données doit servir deux métiers opposés. Les écritures veulent un schéma **normalisé**, des règles strictes et de petites transactions. Les lectures veulent des formes **dénormalisées, pré-jointes** (« commande avec client, lignes et totaux ») et une mise à l'échelle différente. Les gros rapports verrouillent des lignes et ralentissent les paiements ; ajouter un index pour les lectures ralentit les écritures ; le modèle unique devient un compromis mauvais partout.

**CQRS** (Command Query Responsibility Segregation) = utiliser un chemin séparé pour les **commandes** (écritures qui changent l'état) et les **requêtes** (lectures qui renvoient des données). Les deux côtés peuvent avoir un code, un modèle et même une base différents.

```text
                 Côté COMMANDE                              Côté REQUÊTE
Client ─ POST /orders ─► valide les règles ─► BD d'écriture (normalisée, ACID)
                                    │
                           publie l'événement « OrderPlaced » (outbox)
                                    ▼
                          projecteur / consommateur ─► BD de lecture / cache / index de recherche
                                                       (dénormalisée : une ligne par page commande)
Client ─ GET /orders/42/summary ─────────────────────► lit la BD de lecture (rapide, sans jointure)
```

```java
// Commande : intention + règles, ne renvoie pas de données
record PlaceOrder(long customerId, List<Line> lines) {}
void handle(PlaceOrder cmd) { Order o = Order.create(cmd); orders.save(o); outbox.add(new OrderPlaced(o.id(), ...)); }

// Requête : juste la forme dont l'écran a besoin
record OrderSummary(long id, String customerName, BigDecimal total, String status) {}
OrderSummary get(long id) { return summaryReadModel.find(id); }   // table pré-jointe ou document Redis
```

**Niveaux, du moins cher au plus lourd** (prenez le plus bas qui résout votre problème) :

1. **Même base, code séparé** : classes différentes pour commandes et requêtes, requêtes en SQL écrit à la main ou vues. Presque gratuit.
2. **Réplica en lecture ou vue matérialisée** pour le côté requête.
3. **Magasin de lecture séparé** (Elasticsearch, Redis, table dénormalisée) alimenté par des événements. C'est ici qu'apparaît la cohérence à terme.
4. **Event sourcing** (stocker les événements comme source de vérité). Puissant, mais gros saut de complexité — seulement avec un besoin clair comme un historique d'audit complet.

**Pièges**

- **Cohérence à terme.** Le côté lecture est mis à jour un instant après l'écriture. Après `POST /orders`, `GET /orders` peut ne pas encore montrer la nouvelle commande. Gérez-le : renvoyez l'objet créé dans l'appel d'écriture, affichez-le de façon optimiste dans l'UI, ou lisez côté écriture pour cet utilisateur ([Q35](#concrete-practical-choosing-eventual-consistency), [Q34](#read-own-writes-break-under)).
- **Taxe de complexité.** Deux modèles, un projecteur, des schémas d'événements, du rejeu, la surveillance du retard de projection. Pour une simple appli CRUD (create/read/update/delete), c'est de la sur-ingénierie — n'utilisez pas CQRS « parce que c'est moderne ».
- **Des événements perdus** cassent silencieusement le modèle de lecture. Utilisez l'outbox ([Q48](#update-database-publish-event-losing)), rendez les projecteurs idempotents ([sujet 14](#topic-reliability)) et gardez la possibilité de reconstruire un modèle de lecture de zéro.
- Ne l'appliquez pas à tout le système ; seulement à la partie en conflit (ex. la recherche de commandes, le tableau de bord).

**Évolutions :** plusieurs modèles de lecture pour différents écrans, index de recherche pour les requêtes texte ([Q53](#search-feature-fit-design-just)), event sourcing pour les domaines riches en audit.

### 17. Exploitation et régions {#topic-operations}

**Imaginez :** conduire une voiture. Un tableau de bord (supervision), des changements prudents (déploiements sûrs) et une roue de secours (reprise après sinistre).

#### Q70. 🟢 Que sont les logs, les métriques et les traces ? {#observability-logs-metrics-traces}

**Réponse :**

| Signal | Répond à | Exemple |
|---|---|---|
| **Métriques** | Y a-t-il un problème ? | Taux d'erreur, p99, CPU |
| **Logs** | Que s'est-il passé ? | `order 42 payment refused: card expired` |
| **Traces** | Où est passé le temps ? | Une requête à travers gateway → commande → paiement |

- Surveillez les quatre **signaux d'or** : latence, trafic, erreurs, saturation (à quel point c'est plein).
- Alertez sur ce que ressentent les utilisateurs (erreurs, latence), pas sur chaque pic de CPU.
- Mettez un **trace id** dans chaque ligne de log, pour suivre une requête entre services.

**Exemple :**

```text
alerte : taux d'erreur au paiement > 1 % pendant 5 min
la métrique dit « appels de paiement lents » -> la trace montre 4,8 s chez le prestataire -> le log montre « timeout after retry 3 »
```

Voir [Observabilité](observability.md).

#### Q71. 🟢 Comment publier une nouvelle version sans risque ? {#deployment-strategies}

**Réponse :**

| Stratégie | Comment | Avantage | Prix |
|---|---|---|---|
| **Rolling** | Remplacer les instances une par une | Pas de capacité en plus | Deux versions tournent ensemble |
| **Blue-green** | Démarrer un second environnement complet, basculer le trafic | Retour arrière instantané | Double capacité un moment |
| **Canary** | Envoyer 1 à 5 % des utilisateurs sur la nouvelle version, puis élargir | Impact limité | Demande de bonnes métriques |
| **Feature flag** | Livrer le code désactivé, l'activer plus tard | Publier sans déployer | Il faut retirer les vieux flags |

Les changements de base doivent marcher avec les deux versions : **étendre** (ajouter la nouvelle colonne), migrer, puis **contracter** (supprimer l'ancienne).

**Exemple :**

```text
canary 5 % -> surveiller erreurs et p99 pendant 15 min -> 25 % -> 100 %
les erreurs montent ? renvoyer vers l'ancienne version (rollback), puis enquêter
```

#### Q72. 🟡 Que signifient RTO et RPO dans la planification de la reprise après sinistre, et comment guident-ils les décisions d'architecture ? {#rto-rpo-disaster-recovery-planning}

**Réponse :**

- **RTO** (Recovery Time Objective) : combien de temps le système peut-il être en panne ? Il guide le failover et les serveurs de secours.
- **RPO** (Recovery Point Objective) : combien de données récentes peut-on perdre, mesurées en temps ? Il guide la réplication et les sauvegardes.

Le métier les décide ; vous les traduisez en mécanismes, et vous dites quand une cible (« zéro perte, zéro interruption ») coûte plus qu'elle ne vaut.

Testez aussi les restaurations : une sauvegarde jamais restaurée n'est qu'un espoir.

**Exemple :**

```text
RTO = 5 min   -> needs automated failover to a hot standby, health checks, auto-promotion
RPO = 0       -> needs synchronous replication for the affected data (Q32), not async
RTO = 4 hours -> a documented manual runbook and a warm (not hot) standby is enough
```

**Pourquoi c'est un piège :** Construire le montage le plus solide possible quelles que soient les cibles est de la sur-ingénierie, pas un choix prudent.

#### Q73. 🔴 Comment concevriez-vous un service pour qu'il s'exécute en active-active sur deux régions, et à quoi devez-vous renoncer ? {#design-service-run-active-active}

**Réponse :**

**Actif-actif** : les deux régions servent les utilisateurs **et acceptent des écritures**. Les utilisateurs ont un serveur proche, et perdre une région coûte peu d'interruption.

La partie difficile, ce sont les données :

| Choix | Résultat |
|---|---|
| Réplication asynchrone, les deux écrivent le même enregistrement | Rapide, mais **conflits** et perte de données égale au retard |
| Réplication synchrone (consensus, comme Spanner) | Pas de conflits, mais chaque écriture paie un aller-retour inter-régions |
| **Région d'attache par utilisateur** (la conception pratique) | Les écritures de chacun vont dans une région ; l'autre en garde une copie |

Les conflits se résolvent par last-write-wins (perd des mises à jour), des **CRDT** (types de données qui fusionnent sans conflit) ou la logique applicative. Gardez soldes et stocks à écrivain unique.

Il faut aussi :

- une bascule du trafic pilotée par health checks (geo-DNS ou load balancer global),
- gérer le read-your-writes ([Q34](#read-own-writes-break-under)),
- des consommateurs idempotents, des identifiants sans collision entre régions,
- une **capacité de réserve** : la région survivante prend 100 % du trafic,
- des déploiements une région à la fois.

Cela double à peu près le coût. Beaucoup de systèmes sont mieux avec de l'**actif-passif** et un failover testé ; un vrai besoin de RTO/RPO ([Q72](#rto-rpo-disaster-recovery-planning)) doit justifier l'actif-actif.

- des bases qui acceptent les écritures multi-régions (DynamoDB global tables, Cassandra, CockroachDB, Spanner),
- chaque région chargée à moins de 50 % (ou avec un autoscaling rapide), car un mauvais déploiement ou une région perdue a un gros impact.

**Exemple :**

```text
user 42, home = eu-west:  writes -> eu-west | reads -> nearest region | us-east holds an async replica
eu-west dies: health check flips geo-DNS -> us-east serves user 42; replication lag was 2 s -> RPO ~ 2 s
capacity: 2 regions x 50% load each; the survivor must absorb 100% -> run below 50% or autoscale fast
```

### 18. Sécurité {#topic-security}

**Imaginez :** un immeuble de bureaux : un badge à l'entrée (authentification), des règles sur les salles qu'il ouvre (autorisation), et des armoires fermées à clé (chiffrement).

#### Q74. 🟢 Authentification, autorisation, sessions, jetons : qui est quoi ? {#authentication-authorisation-oauth-jwt}

**Réponse :**

- **Authentification** : *qui êtes-vous ?* **Autorisation** : *qu'avez-vous le droit de faire ?*
- **Session** : le serveur garde votre connexion et donne au navigateur un identifiant dans un cookie. Facile à révoquer.
- **JWT** (JSON Web Token) : un jeton signé qui porte votre identité. N'importe quel serveur peut le vérifier sans base, mais il est difficile à révoquer avant expiration : gardez-le court. Signé ne veut pas dire chiffré : chacun peut le lire.
- **OAuth 2.0** : permet à une application d'agir pour vous sans votre mot de passe. **OpenID Connect** ajoute « se connecter avec... ».
- **Chiffrez** en transit (TLS) et au repos. Ne stockez les mots de passe que sous forme de hachés lents et salés (bcrypt, Argon2). Gardez les secrets dans un gestionnaire de secrets, pas dans le code.

**Exemple :**

```text
401 Unauthorized -> on ne sait pas qui vous êtes (connectez-vous)
403 Forbidden    -> on le sait, et vous n'avez pas le droit de voir la commande 42 (ce n'est pas la vôtre)
```

#### Q75. 🟡 Citez plusieurs risques de l'OWASP Top 10 et comment vous atténuez chacun au niveau de la conception du système. {#name-several-owasp-top-10}

**Réponse :**

L'**OWASP** est une communauté qui recense les risques de sécurité web les plus courants.

| Risque | Défense |
|---|---|
| **Injection** (SQL, commande) | Requêtes paramétrées ; jamais de concaténation d'entrées dans une requête |
| **Authentification défaillante** | MFA (plusieurs facteurs), bibliothèques éprouvées, pas de crypto maison |
| **Exposition de données sensibles** | TLS, chiffrement au repos, pas de données sensibles dans les logs, collecter moins |
| **Contrôle d'accès défaillant** | Vérifier les droits sur le serveur à chaque requête ; refuser par défaut |
| **Mauvaise configuration** | Pas de mots de passe par défaut, surface exposée minimale, dépendances à jour |
| **XSS** (cross-site scripting) | Échapper les saisies affichées ; utiliser l'échappement du framework |
| **Désérialisation non sûre** | Ne jamais transformer une entrée non fiable en objets arbitraires sans validation |

La sécurité se conçoit : décidez où l'entrée est validée, la sortie échappée et les droits vérifiés.

Imposez aussi des règles de mot de passe solides et une gestion de session sûre.

**Exemple :**

```java
// Injection — vulnerable:
String sql = "SELECT * FROM users WHERE email = '" + input + "'"; // attacker: ' OR '1'='1

// Fixed — parameterized, input is always data, never concatenated into the query text:
PreparedStatement ps = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
ps.setString(1, input);
```

**Pourquoi c'est un piège :** Lister les risques ne suffit pas. Dites *où* chaque défense est appliquée et si un appelant peut la contourner. Un contrôle fait seulement dans le navigateur est la faille classique.

Voir aussi : le module [Sécurité](security.md) pour les détails au niveau du code (JWT, IDOR, SSRF, CSRF, supply chain).

### 19. Exercices de conception {#topic-design}

**Imaginez :** de vrais examens. Chacun réutilise les briques précédentes. Essayez 30 à 45 minutes avec la méthode du sujet 1 avant de lire. Ils vont du plus facile au plus difficile.

#### Q76. 🟡 Concevez un raccourcisseur d'URL (bit.ly). Couvrez génération d'ID, stockage, redirections et échelle. {#design-url-shortener-bit-ly}

**Exigences :** créer un lien court, rediriger, alias personnalisé/expiration optionnels, analytics. Non fonctionnel :
redirection p99 < 50 ms, lecture:écriture 100:1, hautement disponible, liens jamais réutilisés.

**Estimation :** 100 M de nouveaux liens/mois ≈ 40 écritures/s ; 4 Md de redirections/mois ≈ 1,5k lectures/s en moyenne,
~15k en pointe. 500 o par enregistrement × 100 M × 12 × 5 ans ≈ 3 To — tient confortablement sur un store clé-valeur shardé.

**Conception :**

```mermaid
flowchart LR
  U[Utilisateur] --> LB --> API[API raccourcisseur]
  API --> IDG[Générateur d'ID]
  API --> KV[(Store KV : code -> url)]
  U -->|GET /abc123| LB --> RED[Service de redirection]
  RED --> CACHE[(Redis)] --> KV
  RED -. événement de clic .-> K[[File]] --> AN[(Analytics)]
```

- **Génération du code :** une chaîne base62 de 7 caractères donne 62⁷ ≈ 3,5 billions de codes. Prenez un entier unique
  d'un service compteur qui alloue des plages (chaque serveur d'appli loue un bloc de 1 000 ids) et encodez-le en base62
  — pas de collisions, pas de race check-then-insert. Hasher l'URL (MD5 tronqué) impose de gérer les collisions.
- **Stockage :** accès clé-valeur par code uniquement → DynamoDB/Cassandra ou une table SQL shardée par code.
- **Redirection :** un `301` est mis en cache par les navigateurs (moins de charge, mais on perd les analytics de clics) ;
  un `302` vous sollicite à chaque fois. Mettez en cache les ~20 % chauds dans Redis (TTL long, les liens sont immuables).
- **Analytics :** jamais sur le chemin de redirection — émettre un événement dans une file, agréger en asynchrone.

**Compromis à citer :** les codes séquentiels sont énumérables (ajoutez une permutation Feistel si la confidentialité
compte) ; les alias personnalisés exigent une contrainte d'unicité ; l'abus/phishing demande un contrôle de réputation de
l'URL à la création.

#### Q77. 🟡 Concevez un générateur d'identifiants uniques distribué (et dites ce que vous sacrifiez). {#design-distributed-unique-id-generator}

Exigences : 64 bits, approximativement ordonné dans le temps, pas de goulot central, ~100k ids/s pour le cluster.

- **Layout Snowflake :** 1 bit de signe | 41 bits de timestamp (≈ 69 ans) | 10 bits d'id worker | 12 bits de séquence.
  Chaque worker génère localement ; la séquence repart à zéro chaque milliseconde.
- Les **ids de worker** viennent de ZooKeeper/etcd ou d'un bail en BD au démarrage ; un worker qui perd son bail doit
  cesser d'émettre.
- **Régression d'horloge :** si `now < lastTimestamp`, attendre ou échouer — ne jamais émettre d'ids. Surveiller la dérive NTP.
- **Alternatives :** serveurs de tickets en BD (auto-increment avec pas N, un par nœud — simple, goulot), UUIDv7
  (128 bits, pas de registre de workers), service compteur à plages (utilisé en Q76).
- **Sacrifie :** l'ordre global strict — les ids ne sont ordonnés qu'à l'écart de millisecondes entre workers ; ne les
  utilisez donc jamais pour décider « qui est arrivé en premier » entre machines ; utilisez une horloge logique ou un
  écrivain unique pour cela.

**Exemple :**

```python
def next_id():
    ts = now_ms()
    if ts < last_ts: raise ClockMovedBackwards   # refuser d'émettre plutôt que risquer des doublons
    if ts == last_ts:
        seq = (seq + 1) & 0xFFF   # 4096 ids par ms et par worker
        if seq == 0: ts = wait_next_ms()
    else:
        seq = 0
    last_ts = ts
    return ((ts - EPOCH) << 22) | (worker_id << 12) | seq
```

#### Q78. 🟡 Comparez les algorithmes de rate limiting. Lequel choisir et où stocker les compteurs ? {#compare-rate-limiting-algorithms-one}

**Réponse :**

Un **rate limiter** plafonne le nombre de requêtes d'un client sur une période.

| Algorithme | Idée | Remarque |
|---|---|---|
| Fenêtre fixe | Compter par minute | Simple, autorise le double de la limite à la jonction des fenêtres |
| Journal glissant | Garder chaque horodatage | Exact, consomme de la mémoire |
| Compteur à fenêtre glissante | Mélange pondéré de la fenêtre courante et de la précédente | Peu coûteux et suffisant |
| **Token bucket** | Des jetons se rechargent à rythme constant ; une requête en dépense un | Autorise des rafales contrôlées ; le choix de la plupart des gateways |
| Leaky bucket | Les requêtes sortent à débit constant | Sortie lissée |

Stockez les compteurs dans Redis, mis à jour **atomiquement** (script Lua, ou `INCR` + `EXPIRE`), par utilisateur, clé d'API ou IP.

**Exemple :**

```text
-- token bucket dans Redis (Lua, atomique)
tokens = min(capacity, tokens + (now - last) * refill_rate)
if tokens >= 1 then tokens = tokens - 1; allow else reject(429, Retry-After) end
```

**Pourquoi c'est un piège :** Lire puis écrire depuis le serveur applicatif crée une race. Et si Redis tombe, décidez : **fail open** (laisser passer, le service reste disponible) ou **fail closed** (bloquer, il reste protégé).

#### Q79. 🔴 Concevez un rate limiter comme composant de système distribué. Quelles sont les considérations d'échelle ? {#design-rate-limiter-distributed-system}

**Réponse :**

Choisissez d'abord l'algorithme (en général token bucket, voir [Q78](#compare-rate-limiting-algorithms-one)). La question difficile est **où vit le compteur** quand il y a plusieurs instances.

- Un compteur dans chaque instance est faux : N instances autorisent N fois la limite.
- Utilisez un stockage **partagé** (Redis, opérations atomiques).
- Ce stockage est alors sur le chemin critique : choisissez fail open ou fail closed, et gardez l'aller-retour supplémentaire rapide.

**Exemple :**

```text
Per-instance counter (wrong at scale):
  instance-1: allows 100/min   instance-2: allows 100/min   instance-3: allows 100/min
  -> a client behind a load balancer effectively gets ~300/min, not the intended 100/min

Shared Redis counter (correct):
  INCR rate:user123:2026-09-16T10:05      # atomic; EXPIRE ... 60 only when the result is 1
  every instance checks the SAME counter -> the limit is 100/min, cluster-wide

Scale: 1M checks/s vs ~100k ops/s per Redis node -> shard counters by key over 10+ nodes,
       or let each instance lease a batch of tokens (e.g. 50) and sync every 100 ms
```

**Pourquoi c'est un piège :** Les candidats sur-préparent l'algorithme. Le bug qui casse à l'échelle est de garder l'état par instance.

#### Q80. 🔴 Concevez un store clé-valeur distribué. {#design-key-value-store}

**Exigences :** `put(clé, valeur)` et `get(clé)`, des données plus grosses qu'une machine, disponible quand des nœuds meurent. Non fonctionnel : latence de quelques ms, cohérence réglable.

**Conception :**

```mermaid
flowchart LR
  C[Client] --> CO[Nœud coordinateur]
  CO --> N1[(Nœud 1)]
  CO --> N2[(Nœud 2)]
  CO --> N3[(Nœud 3)]
  N1 <-. gossip .-> N2 <-. gossip .-> N3
```

| Besoin | Outil | Sujet |
|---|---|---|
| Répartir les données | Consistent hashing avec nœuds virtuels | [10](#topic-partitioning) |
| Survivre aux pannes | Copier chaque clé sur les N = 3 nœuds suivants de l'anneau | [9](#topic-replication) |
| Choisir la cohérence | Quorum : W et R | [9](#topic-replication) |
| Écritures rapides | Sur chaque nœud : journal d'écriture anticipée + arbre LSM | [7](#topic-storage) |
| Détecter les nœuds morts | Gossip et heartbeats | [15](#topic-coordination) |
| Nœud brièvement absent | **Hinted handoff** : un autre nœud garde ses écritures et les lui rend | |
| Réparer les copies | Arbres de Merkle | [15](#topic-coordination) |
| Écritures concurrentes | Horloges vectorielles, ou last write wins | [15](#topic-coordination) |

**Compromis :** disponible et cohérent à terme (Dynamo, Cassandra) ou cohérent avec un leader par partition (style etcd). Pas de jointures, pas de requêtes par valeur.

**Exemple :**

```text
put("cart:42", ...) avec N=3, W=2 : envoyé à 3 nœuds, OK après 2 réponses
un nœud en panne : ça fonctionne encore ; il rattrape ensuite grâce au hinted handoff
```

#### Q81. 🔴 Concevez la saisie semi-automatique (typeahead) d'une barre de recherche. {#design-typeahead-search-autocomplete-search}

**Exigences :** suggestions en ~100 ms pendant la frappe, top-k par popularité, assez frais pour les tendances.

- **Structure de données :** un **trie** où chaque nœud met en cache ses top-k complétions ; la recherche est en O(longueur
  du préfixe). En pratique, garder préfixe → top-10 dans un store clé-valeur/Redis, précalculé hors ligne.
- **Pipeline :** logs de requêtes → agrégation stream/batch (ex. comptages horaires, avec décroissance pour la fraîcheur)
  → reconstruction de la table de préfixes → publication d'un snapshot versionné ; la couche de service bascule
  atomiquement.
- **Astuces de latence :** cache CDN/navigateur pour les préfixes courts, debounce des frappes côté client (~100–150 ms),
  annulation des requêtes en vol, n'interroger qu'à partir de 2–3 caractères.
- **Échelle :** shard par plage de préfixes, mais les préfixes courts (`a`, `th`) sont chauds — répliquez-les plutôt que
  de les sharder.
- **Qualité :** filtrer les termes offensants, personnaliser légèrement, gérer les fautes de frappe via un repli par
  distance d'édition.

**Compromis :** temps réel contre coût de reconstruction — une petite surcouche « tendances » fusionnée à la lecture
couvre les requêtes fraîches sans reconstruire toute la structure.

**Exemple :**

```text
sug:v42:ip   -> ["iphone 15", "iphone case", "ipad", ...]   # top-10 précalculé par préfixe, snapshot versionné
GET /suggest?q=iph  ->  GET sug:v42:iph   (one key lookup, no trie walk at request time)
publish sug:v43:* offline, then flip the "current version" pointer atomically
```

#### Q82. 🔴 Concevez un robot d'exploration du web (web crawler). {#design-web-crawler}

**Exigences :** télécharger des milliards de pages, suivre leurs liens, les revisiter. Non fonctionnel : scalable, **poli** (ne jamais inonder un site), robuste face aux pièges.

**Estimation :** 1 milliard de pages par mois ≈ 400 pages/s ; 100 Ko par page ≈ 100 To par mois.

**Conception :**

```mermaid
flowchart LR
  F[[Frontière d'URL : une file par site]] --> W[Workers de téléchargement] --> P[Analyseur]
  W --> DNS[Cache DNS]
  P --> S3[(Stockage des pages)]
  P --> D{URL vue ? contenu vu ?}
  D -->|nouveau| F
```

- **Frontière :** la file des URL à visiter, avec priorités et **une file par hôte**, pour qu'un seul worker à la fois visite un site, avec un délai.
- **Politesse :** respecter `robots.txt` (les règles du site pour les robots).
- **Doublons :** un filtre de Bloom pour les URL déjà vues ; un haché du contenu pour les pages identiques.
- **Pièges :** calendriers infinis et liens générés : limiter la profondeur et la longueur des URL, plafonner les pages par site.
- **Pannes :** timeouts, retries avec backoff, sauvegarder la frontière sur disque pour reprendre après redémarrage.
- **Échelle :** partager la frontière par haché de l'hôte, pour que la politesse reste locale à un groupe de workers.

**Compromis :** fraîcheur contre couverture : revisiter souvent les pages d'actualité, rarement les pages statiques.

**Exemple :**

```text
frontière[shop.example.com] = [/products/1, /products/2]   prochain téléchargement autorisé à 12:00:02
frontière[news.example.org] = [/today]                     prochain téléchargement autorisé maintenant
```

#### Q83. 🔴 Concevez un système de notifications (email, SMS, push) qui sert de nombreuses équipes produit. Puis approfondissez les garanties de livraison. {#design-notification-system-email-sms}

**Réponse :**

**À clarifier d'abord :** canaux, volume (disons 50 M par jour avec des pics à 10×), vitesse d'arrivée selon le type (un code de connexion en secondes, une newsletter en heures), désabonnements, ordre et doublons.

**Flux :**

```mermaid
flowchart LR
  P[Services produit] --> API[API de notification] --> Q1[[File : e-mail]] --> W1[Workers] --> SES[Fournisseur e-mail]
  API --> Q2[[File : SMS, priorité haute]] --> W2[Workers] --> TW[Fournisseur SMS]
  API --> Q3[[File : push]] --> W3[Workers] --> FCM[APNs / FCM]
```

- L'API valide, applique les préférences, les heures calmes et le consentement, et génère le contenu depuis le gabarit.
- **Une file par canal et par priorité**, pour qu'une campagne marketing ne retarde pas les codes de connexion.
- Les workers appellent les fournisseurs, avec un second en secours, des limites de débit et du backoff.
- Chaque notification a un état (`QUEUED → SENT → DELIVERED / FAILED`) ; les webhooks des fournisseurs signalent livraisons, rebonds et plaintes, qui alimentent une liste de suppression.

**Garanties de livraison :**

- Au moins une fois, donc des doublons sont possibles : une **clé d'idempotence** par notification avec contrainte d'unicité.
- Pour un code de connexion, un doublon vaut mieux qu'une perte ; pour le marketing, l'inverse.
- Retry avec backoff et jitter, puis dead-letter queue avec alertes. Arrêter sur les adresses invalides.

**Échelle et exploitation :** limites par utilisateur et par locataire (un producteur bogué ne doit pas spammer tout le monde), protéger la réputation d'envoi, surveiller l'âge des files, la latence de livraison et le taux de rebond.

**Compromis :** quel broker, envoi synchrone des codes ou tout en file, regrouper en résumés, construire ou acheter.

**Aussi :** les gabarits sont localisés, les règles légales (désabonnement, consentement) s'appliquent, et un nouveau domaine d'envoi monte en charge progressivement.

**Exemple (envoi idempotent) :**

```sql
INSERT INTO notifications (id, dedupe_key, channel, status)
VALUES (gen_random_uuid(), 'order-4471:shipped:sms', 'sms', 'QUEUED')
ON CONFLICT (dedupe_key) DO NOTHING;   -- contrainte d'unicité = point de déduplication (Q57)
-- 0 rows inserted -> already handled, the worker acks and skips the provider call
```

#### Q84. 🔴 Concevez un ordonnanceur de jobs distribué (cron à grande échelle) : exécuter de façon fiable des millions de jobs planifiés et différés. {#design-distributed-job-scheduler-cron}

**Exigences :** planifier des jobs ponctuels (« envoyer un rappel à 09:00 ») et récurrents (expressions cron), retries
avec backoff, exécution at-least-once, visibilité (statut, historique) et annulation. Non fonctionnel : survivre aux
pannes de nœuds, s'exécuter à l'heure (à quelques secondes près), monter en charge horizontalement.

**Estimation :** 10 M de jobs planifiés, 2 k arrivant à échéance par seconde au pic (souvent aux heures rondes :
09:00:00 est un pic).

**Conception :**

```mermaid
flowchart LR
  C[Clients] --> API[API d'ordonnancement] --> DB[(Table des jobs, partitionnée par échéance)]
  P[Pollers x N] -->|réclament les jobs échus| DB
  P --> Q[[File de travail]] --> W[Workers x M]
  W -->|statut, retry| DB
```

- **Stockage :** `jobs(id, due_at, status, payload, attempts, lease_until)` avec un index sur `(status, due_at)`. Pour
  les jobs récurrents, stockez l'expression cron et calculez le prochain `due_at` après chaque exécution.
- **Réclamer sans double exécution :** les pollers prennent les jobs échus avec `SELECT ... WHERE status='SCHEDULED'
  AND due_at <= now() ORDER BY due_at LIMIT 500 FOR UPDATE SKIP LOCKED`, les marquent `RUNNING` avec un bail, et les
  poussent dans une file. Plusieurs pollers travaillent en parallèle sans leader.
- **Pannes :** un worker qui meurt laisse expirer son bail, et le job est réclamé à nouveau. L'exécution est donc
  at-least-once, et les jobs doivent être **idempotents** (utilisez l'id du job comme clé d'idempotence). Les retries
  utilisent un backoff exponentiel jusqu'à une limite, puis le job passe en état d'échec avec une alerte.
- **Montée en charge :** partitionnez la table par tranche de temps ou shardez par id de job ; étalez les jobs
  récurrents avec du jitter pour éviter le troupeau de 09:00:00 ; séparez les files par priorité ou par tenant pour
  qu'un tenant lourd ne retarde pas les autres.
- **Sur étagère :** Quartz (en cluster via JDBC), db-scheduler ou JobRunr dans un monolithe Java ; Temporal pour les
  workflows longs en plusieurs étapes ; les ordonnanceurs cloud (EventBridge Scheduler) pour les cas simples.

**Compromis à mentionner :** l'exécution exactly-once est impossible, donc concevez pour l'idempotence ; le polling est
simple mais ajoute de la latence (une timing wheel ou une file différée est plus précise) ; les fuseaux horaires et
changements d'heure des jobs récurrents doivent être gérés explicitement.

#### Q85. 🟡 Fan-out à l'écriture ou à la lecture pour un fil d'actualité — et que casse l'échelle « célébrité » ? {#fan-out-write-fan-out}

**Réponse :**

Un fil montre les publications des comptes suivis. Deux façons de le construire :

| | Fan-out à l'écriture (push) | Fan-out à la lecture (pull) |
|---|---|---|
| À la publication | Copier dans le fil de chaque abonné | Stocker une fois |
| À l'ouverture du fil | Une lecture rapide | Rassembler et fusionner les posts de tous les comptes suivis |
| Problème | Un compte à 50 M d'abonnés = 50 M d'écritures | Lectures lentes et chères |

Les vrais systèmes sont **hybrides** : push pour les comptes normaux, pull pour les célébrités, fusion à la lecture.

**Exemple :**

```text
read(timeline):
  ids = redis.lrange("tl:" + user, 0, 100)            # posts poussés
  ids += recent_posts(celebrities_followed(user))      # tirés à la lecture
  return hydrate(sort_by_rank(ids))[:20]
```

**Pourquoi c'est un piège :** « Push, car les lectures dominent » oublie les célébrités et les inactifs : on construit des fils que personne ne lit.

#### Q86. 🔴 Concevez le feed d'Instagram à haut niveau, puis approfondissez un composant. {#design-instagram-feed-high-level}

**Réponse :**

**Exigences :** publier une photo, suivre, voir un fil, liker et commenter. Beaucoup de lectures, fil rapide ; de petits retards sont acceptables.

**Conception de haut niveau :**

```mermaid
flowchart LR
  U[Utilisateur] --> PS[Service de publication] --> DB[(Métadonnées des posts)]
  PS --> S3[(Images)] --> CDN --> U
  U --> FS[Service d'abonnement] --> G[(Qui suit qui)]
  PS --> Q[[File]] --> FG[Workers de fil] --> R[(Fils dans Redis)]
  U --> FEED[API du fil] --> R
```

**Approfondissement :** le stockage des fils, avec le fan-out hybride de [Q85](#fan-out-write-fan-out).

**Exemple (dimensionner le store du fil) :**

```text
Feed = Redis list per user, post ids only, capped at 800 (8 B each ~ 6.4 KB)
500M users x 6.4 KB ~ 3.2 TB  -> shard by user_id over ~50 nodes of 64 GB
Normal post (500 followers): 500 LPUSH+LTRIM, done async by workers off a queue
Celebrity (> 1M followers): flagged, skipped by the fan-out, merged at read time
```

**Pourquoi c'est un piège :** Présenter le push comme simplement « l'option rapide » sans nommer le cas des célébrités : le premier compte à des millions d'abonnés surcharge les workers.

#### Q87. 🔴 Concevez un système de chat type WhatsApp ou Slack (1:1 et groupes, accusés de réception, utilisateurs hors ligne). {#design-chat-system-like-whatsapp}

**Exigences :** envoi/réception en temps réel, historique, groupes, envoyé/délivré/lu, push vers les appareils hors
ligne. Non fonctionnel : faible latence, ordre par conversation, aucune perte de message.

**Conception :**

```mermaid
flowchart LR
  A[Client A] <-->|WebSocket| G1[Gateway chat 1]
  B[Client B] <-->|WebSocket| G2[Gateway chat 2]
  G1 --> MS[Service de messages]
  MS --> DB[(Messages : Cassandra, partition = conversation)]
  MS --> BUS[[Pub/Sub par gateway]]
  BUS --> G2
  MS --> PN[Notifications push] -.hors ligne.-> B
  G1 & G2 --> PR[(Présence / table de sessions dans Redis)]
```

- **Connexions :** WebSockets longue durée sur des gateways quasi stateless ; une table Redis `user → gateway` indique au
  service de messages où livrer. Une gateway gère ~100k connexions, donc 50 M d'utilisateurs simultanés ≈ 500+ gateways.
- **Flux :** persister d'abord, puis router : écrire dans le store → publier vers la gateway du destinataire → ack à
  l'émetteur (`sent`) → ack du destinataire (`delivered`) → accusé de lecture. Les utilisateurs hors ligne reçoivent un
  push et récupèrent depuis le store à la reconnexion via `since=last_seen_id`.
- **Ordre et ids :** un numéro de séquence monotone par conversation (écrivain unique par partition de conversation) —
  pas l'heure murale. Les clients dédoublonnent par id de message car les retries sont at-least-once.
- **Groupes :** les petits groupes font un fan-out à l'écriture par membre ; les très gros canaux stockent une fois et
  laissent les membres lire.
- **Stockage :** lourd en écriture, append-only, accès par conversation + plage de temps → store wide-column partitionné
  par `conversation_id`, clusterisé par id de message.

**Compromis :** le chiffrement de bout en bout déplace la gestion des clés vers les clients et casse la recherche côté
serveur ; les mises à jour de présence sont bavardes — limitez et groupez-les.

#### Q88. 🔴 Concevez un service de stockage et de synchronisation de fichiers (Dropbox / Google Drive). {#design-file-storage-sync-service}

**Idée centrale :** séparer les **métadonnées** (petites, transactionnelles, SQL) des **blocs** (gros, immuables, stockage objet).

```mermaid
flowchart LR
  CL[Client + watcher local] -->|upload des blocs| BS[Service de blocs] --> S3[(Stockage objet)]
  CL -->|commit de version| MD[Service de métadonnées] --> DB[(SQL : fichiers, versions, listes de blocs)]
  MD --> N[[File de notifications]] --> CL2[Autres appareils]
```

- **Découpage :** découper les fichiers en blocs d'environ 4 Mo, hasher chacun (SHA-256). N'uploader que les blocs que le
  serveur n'a pas — d'où **sync delta**, **déduplication** entre versions et utilisateurs, et uploads reprenables.
- **Commit :** une version de fichier est une liste de hashes de blocs ; le commit de métadonnées est atomique et utilise
  un contrôle de version (concurrence optimiste) — en cas de conflit, garder les deux et créer une « copie en conflit ».
- **Sync :** les appareils gardent un canal long-poll/WebSocket vers le service de notifications, puis tirent les
  changements depuis leur dernier curseur.
- **Durabilité :** stockage objet avec réplication inter-AZ ou erasure coding ; ramasser les blocs non référencés avec un
  délai, car un bloc peut redevenir référencé par un upload concurrent.

**Compromis :** la déduplication entre utilisateurs révèle « ce fichier existe-t-il » sauf si limitée à un tenant ; des
blocs plus gros donnent moins de requêtes mais une moins bonne efficacité du delta.

#### Q89. 🔴 Concevez un service de streaming vidéo (YouTube / Netflix) : upload, traitement et lecture. {#design-video-streaming-youtube-netflix}

```mermaid
flowchart LR
  U[Uploader] -->|upload reprenable| RAW[(Bucket brut)]
  RAW --> Q[[File de jobs]] --> T[Workers de transcodage : 240p...4K, HLS/DASH]
  T --> OUT[(Bucket de segments)] --> CDN
  CDN --> P[Player]
  P --> MAN[Manifeste / API de métadonnées] --> DB[(BD de métadonnées)]
```

- **Chemin d'upload (écriture, rare) :** direct vers le stockage objet via URLs pré-signées pour que les serveurs d'appli
  ne fassent jamais transiter des gigaoctets ; une file déclenche le transcodage en plusieurs résolutions/débits,
  découpées en **segments** de 2–10 s (HLS/DASH) pour paralléliser le travail entre workers.
- **Chemin de lecture (énorme) :** le player récupère un manifeste puis les segments depuis le CDN, et **adapte le
  débit** à la bande passante mesurée. Plus de 95 % des octets sont servis par l'edge : le CDN est le vrai levier
  d'échelle.
- **Chiffres :** 1 heure de 1080p ≈ 3–5 Go ; 1 M de spectateurs simultanés × 5 Mbit/s = 5 Tbit/s — aucune origine ne peut
  servir cela, d'où CDN plus caches dans les FAI (Netflix Open Connect). Le contenu populaire est pré-positionné en heures
  creuses ; la longue traîne est tirée à la demande.
- Les **métadonnées** (titre, vues, commentaires) sont une BD shardée classique + cache ; les compteurs de vues utilisent
  des compteurs approximatifs (incréments groupés via une file).

**Compromis :** plus de rendus coûtent du stockage et du temps de transcodage (encoder plus agressivement les titres
populaires, paresseusement les rares) ; le DRM et les URLs signées compliquent le chemin CDN.

#### Q90. 🔴 Concevez un classement (leaderboard) ou un « top K ». {#design-leaderboard-top-k}

**Exigences :** un score par joueur ou produit ; afficher le top 10 et « mon rang » ; mises à jour visibles en quelques secondes.

**Estimation :** 10 M de joueurs, 5 k mises à jour/s. Quelques centaines d'octets par entrée : quelques Go, cela tient en mémoire.

**Conception :** un **sorted set** Redis garde les membres triés par score ; mettre à jour et lire un rang coûtent O(log N).

```mermaid
flowchart LR
  G[Serveur de jeu] --> K[[File d'événements]] --> C[Consommateur] --> Z[(Sorted set Redis)]
  C --> DB[(Base : source de vérité)]
  API[API du classement] --> Z
```

**Exemple :**

```text
ZINCRBY board:2026-12 50 player:42     # ajouter 50 points
ZREVRANGE board:2026-12 0 9 WITHSCORES # top 10
ZREVRANK board:2026-12 player:42       # mon rang (0 = premier)
```

- **Périodes :** une clé par semaine ou par mois, avec un TTL.
- **Très grande échelle :** répartir les joueurs sur plusieurs ensembles, prendre le top 10 de chacun et fusionner ; un rang global exact demande alors d'additionner des comptes entre shards, ou une approximation.
- **Top K sur un flux** (produits les plus vendus de la dernière heure) : compter par fenêtre de temps avec un processeur de flux, ou un count-min sketch plus un petit tas des meilleurs.
- **Égalités et triche :** départager par date ; n'accepter les scores que de vos serveurs.

**Compromis :** exact et coûteux, ou approché et peu cher. Redis est une copie rapide ; reconstruisez-le depuis la base ou le journal d'événements.

#### Q91. 🔴 Concevez l'agrégation de clics publicitaires (ou de métriques). {#design-ad-click-aggregation}

**Exigences :** compter les clics par publicité et par minute, interroger par période, résultats en moins d'une minute, les comptes servant à la facturation doivent être justes.

**Estimation :** 1 milliard de clics/jour ≈ 12 k/s en moyenne, ~50 k/s en pointe ; 200 octets chacun ≈ 200 Go/jour.

**Conception :**

```mermaid
flowchart LR
  B[Navigateur] --> C[Collecteur] --> K[[Kafka, partitionné par id de pub]]
  K --> S[Processeur de flux : fenêtres d'1 minute] --> A[(Base des agrégats)] --> D[Tableau de bord]
  K --> R[(Événements bruts en stockage objet)]
  R --> BJ[Batch de nuit : recalcul et rapprochement] --> A
```

- **Collecter vite :** le collecteur ne fait que valider et ajouter à Kafka.
- **Agréger :** grouper par (pub, minute) ; écrire une ligne par groupe, pas une par clic.
- **Événements en retard :** utiliser l'heure du clic, attendre un peu (**watermark**), puis corriger.
- **Doublons :** chaque clic a un identifiant ; dédupliquer, et écrire les agrégats en « remplacer », pas « ajouter », pour qu'un rejeu soit sans risque.
- **Pub très populaire :** découper sa clé (`ad42#1`, `ad42#2`) et additionner ensuite.
- **Garder les événements bruts :** le batch de nuit corrige les erreurs du flux et permet de nouvelles questions plus tard.
- **Stockage :** base de séries temporelles ou en colonnes ; agréger les minutes en heures et en jours.

**Compromis :** frais mais approché (flux) contre tardif mais exact (batch). Faire les deux coûte deux chemins de code.

**Exemple :**

```text
clic(id=c1, ad=42, at=12:00:59) -> fenêtre (42, 12:00) -> compteur 1 204
le même clic livré à nouveau    -> id c1 déjà vu       -> ignoré
```

#### Q92. 🔴 Concevez un flux de paiement qui ne doit jamais débiter deux fois. Comment gérer les timeouts ? {#design-payment-flow-never-charge}

Combinez trois idées : des **clés d'idempotence** (le client en génère une par tentative de paiement ; le serveur stocke
clé → résultat sous contrainte d'unicité — mécanique en Q57), une **machine à états** (`CREATED → AUTHORIZED → CAPTURED / FAILED`,
transitions seulement vers l'avant, persistées avant et après chaque appel externe) et une **réconciliation** (un job
compare votre grand livre au rapport de règlement du prestataire). Sur un timeout du prestataire vous ne **connaissez
pas** le résultat : ne supposez jamais l'échec ; interrogez le prestataire par votre clé d'idempotence, ou rejouez la même
clé, jusqu'à connaître l'état réel.

```mermaid
sequenceDiagram
  Client->>API: POST /pay (Idempotency-Key: k1)
  API->>DB: insert payment(k1, CREATED)
  API->>PSP: authorize(k1)
  PSP--xAPI: timeout
  API->>PSP: GET status(k1)
  PSP-->>API: AUTHORIZED
  API->>DB: update payment(k1, AUTHORIZED)
  API-->>Client: 200
```

**Compromis :** les lignes d'un grand livre en partie double sont append-only (corriger les erreurs par des écritures
compensatoires, jamais par `UPDATE`) ; l'argent est un entier en unités mineures, jamais un float.

*Voir aussi :* [Messaging Q29](messaging-rabbitmq-kafka.md#design-exactly-once-processing-payment) pour le côté consommateur de la même garantie.

#### Q93. 🔴 Concevez un système de réservation de billets ou de places (concerts, vols) où deux personnes ne doivent jamais obtenir la même place. {#design-ticket-seat-booking-system}

**Exigences :** parcourir les événements et plans de salle, bloquer des places quelques minutes pendant le paiement,
payer, confirmer ; pics énormes à l'ouverture des ventes populaires. Non fonctionnel : **aucune double réservation**
(cohérence forte par place), lecture rapide du plan de salle, équité pendant les pics.

**Estimation :** une grosse mise en vente : 1 M d'utilisateurs arrivant en quelques minutes pour 50 k places ; les
lectures (plans de salle) écrasent les écritures ; les écritures se concentrent sur très peu de lignes (le même
événement).

**Conception :**

```mermaid
flowchart LR
  U[Utilisateur] --> Q[Salle d'attente virtuelle] --> API[API de réservation]
  API --> R[(Redis : cache du plan de salle)]
  API --> DB[(Postgres : places, blocages, réservations)]
  API --> PAY[Prestataire de paiement]
  JOB[Job d'expiration des blocages] --> DB
```

- **Bloquer une place :** une mise à jour conditionnelle fait foi :
  `UPDATE seat SET status='HELD', hold_id=?, held_until=now()+'10 min' WHERE id=? AND status='AVAILABLE'` ; 1 ligne
  modifiée signifie que vous l'avez, 0 que quelqu'un d'autre l'a eue. Pas besoin de verrou distribué : la ligne en base
  est le verrou, avec une contrainte unique sur `(event_id, seat_id)` dans les réservations comme seconde garde.
- **Expiration :** les blocages expirent ; un job (ou une vérification à la lecture) libère les blocages expirés. La
  confirmation du paiement vérifie que le blocage est toujours valide et appartient à cet utilisateur, dans la même
  transaction que la création de la réservation.
- **Paiement :** une clé d'idempotence par blocage (voir Q92) ; si le paiement réussit après l'expiration du blocage,
  remboursez ou revérifiez la disponibilité ; ne réservez jamais en silence.
- **Pics :** une **salle d'attente** admet les utilisateurs à un rythme contrôlé ; les plans de salle sont servis
  depuis le cache avec des TTL courts, et la disponibilité n'est revérifiée qu'au moment du blocage.
- **Placement libre** (sans numéro de place) : un compteur de stock,
  `UPDATE ... SET remaining = remaining - n WHERE remaining >= n`.

**Compromis à mentionner :** un événement très demandé, ce sont des lignes chaudes ; partitionnez par événement et
gardez des transactions minuscules. Un plan de salle en cache peut être légèrement périmé, ce qui est acceptable car le
chemin d'écriture fait foi. Les bots et revendeurs exigent des limites de débit, des jetons de file d'attente et des
plafonds par compte.

#### Q94. 🔴 Concevez un système de prise de rendez-vous médicaux (type plateforme de santé), avec prévention des doubles réservations, annulations et pics de charge. {#design-doctor-appointment-booking-system}

**Exigences :**
- Fonctionnelles : les praticiens publient leurs disponibilités ; les patients cherchent par spécialité, lieu et date,
  réservent, annulent et déplacent ; des rappels sont envoyés. Hors périmètre : paiement, téléconsultation.
- Non fonctionnelles : **jamais de double réservation** (invariant strict), la recherche peut être légèrement périmée,
  forte disponibilité (les patients se soignent), confidentialité (données liées à la santé : RGPD, piste d'audit), pics le
  lundi matin et après un événement médiatique.

**Estimation :** 100 k praticiens, 40 M de patients, 3 M de réservations/jour. Environ 35/s en moyenne avec des pics à x20,
soit ~700/s. La recherche est dominée par la lecture, environ 100 lectures par réservation, soit ~3,5 k/s en moyenne et des
dizaines de milliers en pointe : elle doit être servie par une couche de recherche/cache, pas par la table des réservations.

**Conception :**

```mermaid
flowchart LR
  P[Appli patient] --> GW[Passerelle API + auth]
  GW --> S[Service de recherche]
  GW --> B[Service de réservation]
  S --> ES[(Index de recherche<br/>projection des disponibilités)]
  B --> DB[(PostgreSQL<br/>créneaux + rendez-vous)]
  B --> OB[(Outbox)]
  OB --> K[[Kafka]]
  K --> N[Service de notification]
  K --> S
  K --> AU[Journal d'audit]
```

- **Modèle** : `practitioner`, `patient`, `slot(id, practitioner_id, start, end, status)` ou un modèle *règles + exceptions*
  (planning hebdomadaire plus absences) qui génère les créneaux ; `appointment(id, slot_id, patient_id, status, version)`.
  Heures en UTC avec le fuseau du praticien, et gestion de l'heure d'été.
- **Empêcher la double réservation dans la base** (source de vérité) : contrainte d'unicité / d'exclusion sur
  `(practitioner_id, plage horaire) WHERE status = 'CONFIRMED'`, ou
  `UPDATE slot SET status='BOOKED' WHERE id=? AND status='FREE'` en vérifiant le nombre de lignes, puis `409` pour le perdant
  (voir [Persistence Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)). Rendez `POST /appointments` idempotent avec un
  `Idempotency-Key` pour que les nouvelles tentatives ne créent pas une seconde réservation.
- **Réservation temporaire** (confort UX) : quand le patient ouvre l'écran de confirmation, posez une retenue avec TTL (clé
  Redis `SET NX PX 300000` ou statut de créneau `HELD` avec expiration) pour que le créneau ne disparaisse pas pendant la
  saisie ; la retenue est un confort, la contrainte de base reste le garde-fou.
- **Annulation / déplacement** : annuler = changement de statut + libération du créneau dans la même transaction ; déplacer =
  réserver le nouveau créneau et annuler l'ancien de façon atomique (une transaction, nouveau créneau d'abord, pour que le
  patient ne se retrouve jamais sans rien) ; l'annulation émet un événement qui re-propose le créneau (liste d'attente).
- **Recherche** : un modèle de lecture (Elasticsearch/OpenSearch ou tables dénormalisées) alimenté depuis Kafka par le
  **pattern outbox** (voir [System Design Q48](system-design.md#update-database-publish-event-losing)). Il est *éventuellement cohérent* : un créneau « disponible »
  périmé est revérifié à la réservation et l'utilisateur reçoit un « vient d'être pris, voici des alternatives ».
- **À mettre en cache** : profils de praticiens, résultats de recherche quelques secondes, listes de créneaux à TTL court ;
  **jamais** la décision de réservation.
- **Pics de charge** : pods de réservation sans état derrière un autoscaler ; partitionner par praticien (les praticiens très
  demandés sont le point de contention, pas le volume total) ; mettre les notifications en file, jamais dans la transaction
  de réservation ; limiter le débit par utilisateur et ajouter une salle d'attente virtuelle pour les pics extrêmes ;
  protéger la BD par un pool de connexions borné et du délestage (voir [System Design Q59](system-design.md#backpressure-load-shedding-keep-overloaded)).
- **Confidentialité** : chiffrement en transit et au repos, minimiser ce que la recherche indexe (pas de diagnostic), accès
  par rôle, audit de chaque lecture/écriture de données patient (voir [Security Q19](security.md#design-protection-sensitive-healthcare-data)).

**Compromis à mentionner :** cohérence forte pour la réservation vs éventuelle pour la recherche ; TTL de retenue vs
simplicité ; une base par région (résidence des données) vs recherche globale ; complexité de l'outbox vs événements perdus ;
verrou pessimiste vs contrainte (choisir la contrainte).

#### Q95. 🔴 Comment extrayez-vous un service d'un monolithe sans perturber les utilisateurs ? Traitez frontières, étapes de migration et propriété des données. {#extract-service-monolith-disrupting-users}

**Exigences :** un monolithe de réservation partage une seule base ; le module de notification (ou de facturation) change
chaque semaine, monte en charge différemment et bloque les livraisons. Objectif : l'extraire sans interruption et sans
réécriture « big bang ».

**Conception :**
- **Se demander d'abord s'il faut extraire** (voir [System Design Q66](system-design.md#monolith-better-choice-microservices-real)) : on extrait quand un module a une
  frontière métier claire, un rythme de livraison ou un profil de charge indépendants, ou une équipe qui le possède de bout en
  bout ; on n'extrait **pas** pour « faire moderne ». Un *monolithe modulaire* (frontières de modules imposées, aucun accès
  inter-modules aux tables) suffit souvent.
- **Trouver la frontière** : regrouper par capacité métier et propriété des données (contexte borné DDD), et regarder le
  couplage : quelles tables, transactions et appels traversent la ligne ? Une bonne couture a peu d'interactions, grossières
  et asynchrones ; une mauvaise exige cinq jointures et une transaction partagée.
- **Migration en étrangleur (strangler fig)** : (1) rendre la frontière explicite *dans* le monolithe (une interface, puis un
  paquet/module séparé, ses propres tables derrière un dépôt) ; (2) placer une **façade/routeur** (passerelle API ou adaptateur
  dans le monolithe) devant, pour que les appelants ne changent pas ; (3) construire le nouveau service et lui **dupliquer le
  trafic** (shadow : comparer les résultats, sans impact utilisateur) ; (4) **lancement sombre / canary** par feature flag par
  tenant ou pourcentage, avec retour arrière immédiat ; (5) basculer les écritures, retirer l'ancien code. Chaque étape est
  réversible.
- **Propriété des données** : le nouveau service **possède ses données** ; aucun autre service ne lit ses tables. Migrer par
  phases : répliquer (CDC avec Debezium ou double lecture) → le nouveau service devient l'écrivain → l'ancien code lit via l'API
  du service → supprimer les anciennes tables. Évitez les **doubles écritures** durables (elles divergent) : écrire une fois et
  propager via outbox/CDC (voir [System Design Q48](system-design.md#update-database-publish-event-losing)).
- **Transactions distribuées** : l'ancienne transaction ACID unique disparaît. Remplacez-la par une **saga** (transactions
  locales + compensations, voir [System Design Q67](system-design.md#two-phase-commit-sagas-keep)), des consommateurs idempotents et une outbox ; acceptez
  la cohérence éventuelle là où le métier le permet, et gardez les invariants fortement cohérents *à l'intérieur d'un seul
  service*.
- **Transverse** : propagation de l'authentification, traçage, contrats versionnés (tests pilotés par les consommateurs, voir
  [Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)), observabilité avant la bascule, SLO par service.

**Compromis à mentionner :** la latence réseau et les pannes partielles remplacent les appels en processus (ajouter timeouts,
retries, circuit breakers) ; coût opérationnel (pipelines, tableaux de bord, astreinte par service) ; la cohérence des
données devient votre problème ; l'équipe doit être prête à l'exploiter (« you build it, you run it »). Résultat fréquent :
extraire 1 à 3 services là où la douleur est réelle et garder un cœur bien structuré.

## 🎯 Scénarios réels {#scenarios}

### S1. Après un déploiement, toutes les entrées du cache expirent d'un coup et la base s'effondre {#after-deploy-every-cache-entry}

- **Symptômes :** Au début de l'heure, le CPU de la BD atteint 100 %, la latence passe de 20 ms à plusieurs secondes et le
  taux de hit du cache chute de 95 % à presque zéro avant de remonter lentement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Un cache froid (redémarrage, flush ou chargement en masse avec des TTL identiques) fait rater toutes
  les clés en même temps — un thundering herd. Vérifiez le taux de hit dans le temps, la distribution des TTL (échantillon
  de `TTL`) et la chronologie déploiement/flush.
- **Exemple :**

  ```text
  cache hit ratio: 95% -> 3% at 14:00:00 -> 40% at 14:05 -> 94% at 14:20
  db active connections: 40 -> 500 (pool max) at 14:00:05
  ```

- **Résolution :** Délester ou limiter la charge pour protéger la BD, réchauffer le cache depuis un snapshot ou une
  réplique avant de router le trafic, et activer le single-flight (coalescence des requêtes) par clé.
- **Prévention :** Ajouter du jitter aléatoire aux TTL, réchauffer les caches avant de basculer le trafic, redémarrer les
  nœuds de cache en rolling, et tester en charge avec un cache froid.

</details>

### S2. Les utilisateurs voient d'anciennes données pendant plusieurs secondes après une écriture, uniquement le soir {#users-see-old-data-several}

- **Symptômes :** « J'ai enregistré mon profil et l'ancienne photo s'affiche » ; les plaintes corrèlent avec les heures de
  pointe ; la base primaire est saine.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Lag de réplication sous forte charge d'écriture ; les lectures vont aux répliques. Vérifiez le replay lag
  de `pg_stat_replication` ou `Seconds_Behind_Master`, et les requêtes longues sur la réplique qui bloquent le replay.
- **Exemple :**

  ```sql
  SELECT application_name, replay_lag FROM pg_stat_replication;  -- replay_lag: 00:00:07
  ```

- **Résolution :** Router les requêtes read-after-write (les lectures suivantes de l'auteur) vers le primaire ou vers une
  réplique ayant atteint le LSN de l'auteur ; tuer ou déplacer les requêtes de reporting lourdes hors de la réplique.
- **Prévention :** Alerter sur le lag de réplication, donner sa propre réplique à l'analytics, et rendre le routage
  read-your-writes explicite dans la couche d'accès aux données plutôt qu'ad hoc.

</details>

### S3. Le backlog de la file de messages grossit pendant des heures alors que les consommateurs semblent sains {#message-queue-backlog-grows-hours}

- **Symptômes :** La profondeur de la file augmente régulièrement, l'âge du plus vieux message est de 3 heures, le CPU des
  consommateurs est bas, aucune erreur dans les logs.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Un CPU bas avec un backlog signifie que les consommateurs *attendent* : un aval lent (appel HTTP, lock
  BD), trop peu de partitions pour paralléliser, ou un message « poison » lent qui bloque la tête d'une partition.
  Comparez le débit de consommation au débit de publication, le temps de traitement par message et le lag par partition.
- **Exemple :**

  ```text
  publish 1,200 msg/s ; consume 300 msg/s ; processing p99 = 2.4 s (downstream /pricing call)
  one partition lag = 1.8M, the others ~0
  ```

- **Résolution :** Monter les consommateurs jusqu'au nombre de partitions, corriger ou cloisonner (bulkhead) la
  dépendance lente, déplacer le message poison vers une dead-letter queue, et ajouter des partitions ou une meilleure clé
  si une clé est chaude.
- **Prévention :** Alerter sur l'âge du plus vieux message (pas seulement la profondeur), poser des timeouts de traitement
  et une DLQ avec plafond de retries, et tester la capacité de consommation face au pic de publication.

</details>

### S4. Une panne régionale devient mondiale quand le trafic bascule {#regional-outage-turns-global-one}

- **Symptômes :** La région A tombe, le trafic bascule vers la région B, et en quelques minutes B devient aussi
  indisponible.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** La région B était dimensionnée pour sa propre part de 50 %, pas pour 100 % ; le failover envoie aussi
  une tempête de retries et un cache froid. Vérifiez la saturation CPU/connexions de B, les limites d'autoscaling et les
  quotas, et les taux de retry.
- **Exemple :**

  ```text
  A: 50k req/s (down)  ->  B: 50k + 50k = 100k req/s, capacity 70k req/s, cache hit 20%
  ```

- **Résolution :** Délester le trafic non critique et dégrader des fonctionnalités (couper les recommandations) pour
  tenir la capacité, relever les quotas, plafonner les retries avec backoff et jitter.
- **Prévention :** Dimensionner chaque région pour absorber la perte d'une autre (N+1), exécuter régulièrement des game
  days de failover, préchauffer les caches et garder des quotas pré-approuvés prêts.

</details>

### S5. Un seul élément viral rend un shard de base de données inaccessible {#single-viral-item-one-database}

- **Symptômes :** Un shard est à 100 % CPU alors que les autres sont au repos ; les requêtes pour un produit ou un
  utilisateur précis expirent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Une partition chaude : ajouter des shards ne peut pas scinder une clé unique. Trouvez les clés les plus
  sollicitées (logs de proxy, `pg_stat_statements`, Redis `--hotkeys`).
- **Exemple :**

  ```text
  GET /products/918 -> 62% of all reads, all routed to shard 3
  ```

- **Résolution :** Servir l'élément depuis un cache local en processus et le CDN, répliquer cette clé entre nœuds (lire
  depuis des répliques aléatoires), et coalescer les chargements concurrents.
- **Prévention :** Surveiller le skew par clé et par shard, concevoir les compteurs d'écriture comme des sous-compteurs
  shardés (`key#0..N`) sommés à la lecture, et tester en charge avec un skew réaliste plutôt que des clés uniformes.

</details>

### S6. La panne d'un seul serveur met hors service toute l'application {#single-server-outage-takes-down}

- **Symptômes :** Un serveur plante ou devient injoignable, et l'application est entièrement hors service
  pour tous les utilisateurs jusqu'à ce qu'il soit redémarré ou remplacé manuellement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Aucune redondance n'existe — une instance unique sans load balancer devant elle et
  sans standby est un point unique de défaillance d'école ; la « cause » n'est pas vraiment le plantage lui-même
  (les serveurs plantent) mais le manque de tolérance de l'architecture à cet événement parfaitement normal.
- **Exemple :**

  ```text
  10:14:02  app-01 (only instance) OOM-killed by the orchestrator
  10:14:02  no other instance registered -> 100% of traffic returns connection refused
  10:19:41  app-01 manually restarted -> service recovers, 5 minutes of full outage
  ```

- **Résolution :** Rétablir le service immédiatement (redémarrer, remplacer l'instance), puis, comme vrai
  correctif, introduire un load balancer avec au moins deux instances derrière, afin que la défaillance de n'importe quelle instance
  dégrade la capacité au lieu de faire tomber tout le système.
- **Prévention :** Traiter « que se passe-t-il quand ce composant unique tombe en panne » comme une question de conception
  obligatoire pour chaque composant d'une architecture de production, et non comme une réflexion après coup traitée seulement
  après la première panne qu'elle provoque.

</details>

### S7. L'expiration d'un cache sur une hot key provoque un pic soudain de charge sur la base de données {#cache-expiring-hot-key-causes}

- **Symptômes :** Un pic de charge bref mais sévère sur la base de données (et souvent un pic de latence ou une
  vague de timeouts correspondant) survient à intervalle prévisible, en corrélation avec l'expiration du TTL d'un élément populaire en cache.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Cache stampede — de nombreuses requêtes concurrentes pour la même hot key désormais expirée manquent toutes
  simultanément le cache et frappent la base de données pour recalculer/récupérer la même valeur en même temps,
  au lieu qu'une seule requête la rafraîchisse pendant que les autres attendent ou servent brièvement des données périmées.
- **Exemple :**

  ```text
  14:00:00.000  hot key "homepage:featured" TTL expires
  14:00:00.010-14:00:00.300  4,800 concurrent requests all miss cache simultaneously
  14:00:00.310  database connection pool exhausted -> unrelated queries start timing out too
  ```

- **Résolution :** Ajouter du request coalescing (une seule requête interroge réellement la base de données lors d'un
  miss pour une clé donnée ; les requêtes concurrentes pour la même clé attendent ce seul résultat), ou servir
  des données légèrement périmées tout en rafraîchissant de façon asynchrone en arrière-plan (« stale-while-revalidate »),
  ou échelonner les TTL avec du jitter pour que de nombreuses clés n'expirent pas exactement au même instant.
- **Prévention :** Pour toute hot key à une échelle où des cache misses simultanés pourraient plausiblement
  submerger la source de vérité, le request coalescing ou le TTL jitter doit faire partie de la conception du caching
  dès le départ, et non d'un correctif réactif après le premier incident causé par un stampede.

</details>

### S8. La requête retentée d'un client après un timeout crée une commande en double au lieu d'une seule {#client-retried-request-after-timeout}

- **Symptômes :** Un client est débité deux fois, ou voit deux commandes identiques pour un seul clic de paiement,
  et les tickets de support mentionnent « je n'ai cliqué qu'une fois ».

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Tracer les logs de requêtes pour la paire en double — vérifier si les deux requêtes viennent
  du même client dans une courte fenêtre (un retry côté client après un timeout) et si
  l'API a accepté l'écriture sans aucun mécanisme de dédoublonnage (Q57).
- **Exemple :**

  ```text
  10:02:01  POST /orders  (attempt #1) -> server commits order #4471, response lost in transit
  10:02:04  client times out waiting for a response -> automatically retries
  10:02:04  POST /orders  (attempt #2, no idempotency key) -> server has no way to
            recognize this as the same logical request -> commits a second order #4472
  ```

- **Résolution :** Ajouter une exigence d'idempotency key sur l'endpoint d'écriture, adossée à une contrainte
  d'unicité au niveau de la base de données, et rembourser/fusionner manuellement les commandes en double déjà créées
  pour les clients concernés.
- **Prévention :** Exiger une idempotency key sur chaque endpoint d'écriture exposé aux clients dès le départ,
  signalée spécifiquement en design review d'API pour tout endpoint qu'un client pourrait retenter (paiements, création
  de commande, tout ce qui est déclenché par un bouton sur lequel un utilisateur pourrait double-cliquer ou qu'un client mobile pourrait
  retenter en cas de connectivité instable).

</details>

### S9. Deux moitiés d'un système distribué acceptent indépendamment des écritures conflictuelles pendant une partition réseau {#two-halves-distributed-system-independently}

- **Symptômes :** Après la résolution d'une partition réseau entre deux data centers (ou deux ensembles de nœuds),
  des données conflictuelles sont découvertes — les deux côtés ont accepté des écritures pour ce qui aurait dû être
  le même enregistrement logique unique, et ils divergent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est un résultat de « split-brain », conséquence directe et attendue d'un
  choix de conception de système AP (favorisant la disponibilité) pendant une partition (Q37) — les deux côtés ont continué à
  servir des requêtes pendant la partition (par conception, pour la disponibilité), et la réconciliation du
  conflit qui en résulte est le coût que ce choix a toujours reporté au moment de la récupération de la partition.
- **Exemple :**

  ```text
  region A (majority) accepts: UPDATE inventory SET qty = qty - 1 WHERE sku = 'X'  (5 -> 4)
  region B (minority, still serving for availability) accepts the same decrement independently
  partition heals: both sides claim qty = 4, but 2 units actually sold -> real qty should be 3
  ```

- **Résolution :** Appliquer la stratégie de résolution de conflits choisie par le système (last-write-wins par
  timestamp, une fonction de merge personnalisée, ou dans les cas réellement ambigus, faire remonter le conflit pour une
  résolution manuelle/au niveau métier) — le mécanisme précis aurait dû être décidé en choisissant AP dès le
  départ, et non improvisé pendant l'incident lui-même.
- **Prévention :** Si un système est conçu AP, la résolution de conflits doit être une partie de premier plan de l'architecture,
  conçue et testée dès le premier jour, et non une supposition que les partitions
  « n'arriveront probablement pas » — elles arriveront, un jour, et le système doit avoir une vraie réponse prête.

</details>

### S10. Un utilisateur relit immédiatement ses données tout juste sauvegardées et voit l'ancienne valeur {#user-immediately-re-reads-own}

- **Symptômes :** Un utilisateur met à jour son profil/ses paramètres, voit une confirmation « saved », mais au
  chargement de page suivant l'ancienne valeur est de retour — le support reçoit des signalements « mes changements ne sont pas sauvegardés »
  alors que l'écriture a clairement réussi côté serveur.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Vérifier si les lectures sont réparties entre les répliques indépendamment de l'endroit où
  l'écriture précédente a atterri (Q34) — confirmer en vérifiant si la valeur « revenue en arrière » réapparaît
  de façon constante après un court délai (le replication lag qui rattrape) plutôt que de rester fausse indéfiniment.
- **Exemple :**

  ```text
  10:00:00.000  PATCH /settings {theme: "dark"}  -> primary commits, ack sent
  10:00:00.050  GET /settings                    -> routed to replica-2, lag = 180ms
  10:00:00.050  replica-2 still has theme: "light" -> UI reverts to light before the
                replica catches up 130ms later
  ```

- **Résolution :** Router la lecture immédiate après écriture de cet utilisateur vers le primaire (ou une réplique
  confirmée comme à jour) pendant une courte fenêtre, ou faire en sorte que le client fasse confiance à sa propre écriture optimiste
  au lieu de re-fetcher immédiatement.
- **Prévention :** Traiter « ce flux relit-il sa propre écriture » comme une vérification obligatoire pour toute fonctionnalité
  avec un pattern de confirmation puis réaffichage immédiat, avant sa mise en production sur une configuration
  de read replicas avec load balancing.

</details>

### S11. Un shard de base de données est constamment bien plus chargé que les autres, et sa surcharge dégrade périodiquement tout le système {#one-database-shard-consistently-far}

- **Symptômes :** La supervision montre un shard précis avec un CPU/une latence disproportionnément élevés
  par rapport à ses semblables, et sa dégradation corrèle avec des ralentissements plus larges du système.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Un hot shard dû à un mauvais choix de clé de sharding (Q40) — un petit nombre de clés très actives
  atterrissant sur le même shard génèrent une part disproportionnée de la charge totale, et la
  capacité propre du shard est le vrai goulot d'étranglement alors que la capacité globale du cluster semble correcte en
  agrégé.
- **Exemple :**

  ```text
  shard-us: cpu 94%, p99 latency 890ms
  shard-eu, shard-apac, shard-latam: cpu 20-30%, p99 latency 40ms
  cluster-wide average CPU reported on the main dashboard: 36% ("looks healthy")
  ```

- **Résolution :** Une atténuation à court terme peut consister à isoler manuellement ou à mettre spécialement en cache les
  données de la ou des hot keys concernées ; le correctif durable est un re-sharding avec une clé (ou une stratégie intégrant le
  consistent hashing, Q41, ou le fractionnement supplémentaire d'une clé aberrante) qui répartit la charge plus uniformément.
- **Prévention :** Modéliser un biais réaliste du pattern d'accès (pas seulement le volume de stockage) lors du
  choix initial d'une clé de sharding, en vérifiant spécifiquement les aberrations connues ou plausibles à forte activité avant de
  s'engager sur une clé qui les concentrerait sur un seul shard.

</details>

### S12. Le choix de la réplication asynchrone pour la disponibilité mène à un vrai incident de perte de données, visible des utilisateurs, lors d'un failover {#choosing-asynchronous-replication-availability-leads}

- **Symptômes :** La défaillance d'une base de données primaire déclenche un failover vers une réplique, et des utilisateurs signalent que des données
  qu'ils avaient récemment soumises (dans les secondes précédant la panne) sont absentes de la
  réplique promue.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** C'est la conséquence directe et connue du choix de conception de la réplication async
  (Q32) qui se manifeste pour de vrai — le replication lag signifiait que la réplique n'était pas complètement à jour au
  moment du failover, et toute écriture non encore répliquée à cet instant est réellement perdue.
- **Exemple :**

  ```text
  10:41:03  primary DB fails
  10:41:03  replica was 1.8s behind at time of failure (normal lag for this system)
  10:41:05  replica promoted -> the last ~40 writes in that 1.8s window are gone,
            confirmed missing when customers report orders they placed "disappeared"
  ```

- **Résolution :** Communiquer en toute transparence avec les utilisateurs concernés sur les données perdues précises si
  elles sont identifiables, et réévaluer si le RPO (Q72) que cet incident vient de démontrer en
  pratique correspond réellement à ce que le métier avait prévu lors du choix de la réplication async — si la
  tolérance a été surestimée, c'est le déclencheur pour revenir vers une conception à RPO plus strict pour les
  données précises où cela compte le plus.
- **Prévention :** Faire du compromis de RPO une décision explicite et documentée, communiquée aux
  parties prenantes lors du choix de la réplication async, formulée en termes concrets : « cela signifie que jusqu'à N secondes
  d'écritures récentes peuvent être perdues lors d'un failover non planifié ».

</details>

### S13. Un service central devient le goulot d'étranglement dominant du système alors que le trafic de l'entreprise est multiplié par 10 {#core-service-becomes-system-dominant}

- **Symptômes :** Un service conçu des années plus tôt pour une échelle bien plus petite est désormais constamment
  le facteur limitant du débit et de la latence globaux du système, malgré diverses optimisations
  tactiques déjà appliquées.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Distinguer un vrai plafond architectural (la conception actuelle ne peut fondamentalement
  pas monter plus en charge quel que soit le tuning) d'une inefficacité soluble (une requête non optimisée, un
  cache manquant) confondue avec un problème d'architecture — le correctif et son coût diffèrent grandement
  selon le cas.
- **Exemple :**

  ```text
  order-service p99 latency: 80ms (2 years ago, 500 req/s) -> 1,400ms (today, 6,000 req/s)
  already applied: query caching, connection pool tuning, read replicas
  still degrading linearly with load -> single-writer primary is the actual ceiling,
  not a fixable inefficiency
  ```

- **Résolution :** Si c'est réellement architectural, c'est là que les décisions de la Q66 (monolithe vers microservices)
  ou de sharding de la Q40 sont revisitées avec l'avantage de connaître désormais réellement les vrais
  patterns d'accès et le vrai goulot d'étranglement — proposer une ré-architecture précise ciblant le goulot d'étranglement
  mesuré, pas une réécriture générale pour elle-même.
- **Prévention :** Revisiter proactivement les hypothèses d'architecture aux jalons de croissance significatifs —
  un système conçu pour l'ordre de grandeur d'échelle précédent est exactement le genre de chose
  qui mérite d'être explicitement réévalué avant qu'il ne devienne ce qui bloque l'ordre de grandeur suivant.

</details>

### S14. Une dépendance lente déclenche une panne complète du système qui se poursuit longtemps après le rétablissement de la dépendance {#slow-dependency-triggers-full-system}

- **Symptômes :** Le service de recommandations devient lent pendant deux minutes (un mauvais déploiement, depuis annulé). En
  cinq minutes, la page produit, le paiement et le login échouent tous avec des timeouts. La dépendance est de nouveau saine, pourtant la plateforme reste hors service
  pendant 40 minutes de plus et ne se rétablit qu'après que les ingénieurs ont redémarré des services et bloqué le trafic au load balancer.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Une **défaillance en cascade et métastable** (Q59). Tracer le chemin de la requête : le service produit appelle les recommandations de façon synchrone avec un
  timeout de 10 secondes, donc pendant le ralentissement chaque thread worker est en attente ; le thread pool et le connection pool
  saturent, les health checks échouent, les instances sont redémarrées (caches froids, démarrage coûteux), et les clients et services en amont **retentent**, multipliant la charge
  par 2–3. Même quand la dépendance se rétablit, le trafic de retries plus le démarrage à froid maintiennent le système au-dessus de sa capacité, donc il reste hors service — le déclencheur a disparu mais la boucle de rétroaction l'entretient.
  Preuves : longueur de la file du thread pool et nombre de threads actifs bloqués au maximum, débit de requêtes vers chaque couche supérieur au
  débit de requêtes utilisateur, et une chronologie montrant les retries comme trafic dominant.
- **Exemple :**

  ```text
  user req/s:               1,000  (constant)
  product -> reco calls:    1,000 -> 3,000 req/s (3 attempts, no backoff, no budget)
  reco capacity:            1,500 req/s   => stays overloaded although the original bug is fixed
  ```

- **Résolution :** Briser la boucle : rejeter de la charge à la périphérie (rate-limit ou rejet d'une part du trafic avec `503`), désactiver l'appel non essentiel (feature flag sur les recommandations),
  scaler out des instances préchauffées, et rouvrir le trafic progressivement. Puis corriger la conception : des timeouts courts (bien en dessous du budget côté utilisateur), un **circuit breaker avec un
  fallback** (afficher des recommandations génériques), des pools bulkheadés pour qu'une dépendance optionnelle ne puisse pas prendre tous les threads, des retries avec backoff, jitter et budget de retries, et des files bornées. Vérifier avec un
  test de game-day qui injecte 5 s de latence dans les recommandations et confirme que le paiement reste sain.
- **Prévention :** Classer les dépendances en critiques vs optionnelles et dégrader gracieusement pour les secondes ; propager les deadlines ; alerter sur la saturation (profondeur de file, usage des threads) autant que sur les erreurs ;
  pratiquer régulièrement l'injection de pannes ; inclure « comment cela se comporte-t-il quand la dépendance est lente, et non en panne ? » dans chaque design review.

</details>

### S15. Une clé Redis reçoit l'essentiel du trafic ; ce nœud sature alors que la moyenne du cluster paraît correcte {#one-redis-key-receives-most}

- **Symptômes :** Pendant une vente flash, un nœud Redis Cluster est à 100 % de CPU avec une latence croissante et des timeouts, alors que les autres nœuds sont à 10 %.
  Ajouter des nœuds et resharder n'aide pas. La page de détail produit de l'article en vente est lente pour tout le monde.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Une **hot key** : une clé est mappée sur un slot d'un nœud, donc ajouter des shards ne peut pas répartir sa charge (la leçon de la clé de sharding de la Q40, dans un cache). Confirmer avec
  `redis-cli --hotkeys` (nécessite la politique LFU) ou un échantillonnage bref de `MONITOR`, des métriques d'accès par clé dans le client, et le CPU/réseau au niveau des nœuds comparés sur le cluster.
  Lié au stampede d'expiration de cache de la S7 : vérifier si la clé expire aussi simultanément pour tous les clients.
- **Exemple :**

  ```text
  GET product:99871      # 180,000 req/s -> all routed to the node owning slot 4128
  other keys             # ~2,000 req/s per node
  ```

- **Résolution :** Réduire la charge sur la clé unique : ajouter un petit **cache local in-process** (un TTL de quelques secondes via Caffeine) pour que la plupart des lectures ne quittent jamais l'instance applicative ; **répliquer
  la hot key** sous plusieurs noms (`product:99871#0..7`, en choisir un au hasard en lecture, écrire dans tous) pour la répartir sur les nœuds ; utiliser des read replicas pour les lectures ; servir la
  page via le CDN (Q30). Se protéger du stampede d'expiration avec des TTL jitterés et du request coalescing/single-flight. Vérifier avec un test de charge aux débits de vente flash qu'aucun nœud isolé
  ne dépasse ~60 % de CPU.
- **Prévention :** Tester en charge avec des distributions *biaisées* réalistes (Zipf), pas des clés uniformes ; surveiller le trafic par clé ou par slot ; préchauffer et prérépliquer les articles chauds connus
  (produits de campagne) avant un événement ; concevoir les clés pour que les articles extrêmement populaires disposent d'un cache à plusieurs niveaux.

</details>

### S16. La facture cloud mensuelle est 3× la prévision et personne ne sait pourquoi {#monthly-cloud-bill-3-forecast}

- **Symptômes :** La finance signale une facture de 180 k$ contre les 60 k$ attendus. Il n'y a pas eu de croissance de trafic de cet ordre, et personne ne peut désigner
  un changement précis ; le dashboard de coûts montre « EC2-Other » et « Data Transfer » comme lignes les plus importantes.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Décomposer le coût par **service, compte, région et tag** (requêtes Cost Explorer / CUR) et regarder *quand* il a augmenté, puis corréler avec l'historique de déploiements
  et de changements. Coupables typiques : **NAT gateway / transfert de données inter-AZ / inter-régions** (un service bavard dans une autre zone, du trafic vers S3 via un NAT plutôt que via un gateway endpoint),
  une **explosion de logs ou de métriques** (logging debug laissé activé, labels à haute cardinalité), des ressources oubliées (volumes non attachés, load balancers inactifs, anciens snapshots, clusters de test abandonnés),
  un autoscaling qui monte mais ne redescend jamais, des instances surdimensionnées, des invocations serverless non plafonnées issues d'une boucle de retry ou d'un déclencheur infini, et une rétention de stockage illimitée. L'absence de tagging
  est elle-même la cause racine du « personne ne sait ».
- **Exemple :**

  ```text
  Cost Explorer, group by usage type (month over month):
    NatGateway-Bytes           $ 4,200 -> $ 61,000     <- a new service reads S3 through the NAT
    CloudWatch Logs ingestion  $ 3,100 -> $ 38,000     <- DEBUG level enabled in production
  ```

- **Résolution :** Arrêter d'abord la fuite la plus importante (ajouter le gateway endpoint S3, rétablir les niveaux de log, fixer une politique de rétention), supprimer les ressources orphelines, redimensionner et régler le scale-in
  de l'autoscaling ; puis confirmer que la courbe de coût quotidienne s'infléchit en quelques jours. Négocier avec les propriétaires à partir de données, pas de blâme, et consigner les économies.
- **Prévention :** **Tags d'allocation des coûts** obligatoires (équipe, service, environnement) imposés au déploiement ; budgets et **alertes de détection d'anomalies** par compte/équipe ; revue des coûts en
  architecture review (estimer la facture d'une nouvelle conception à 10× le trafic) ; montrer aux équipes leurs propres dépenses (FinOps) ; valeurs par défaut de cycle de vie et de rétention pour les logs, snapshots et buckets.

</details>

### S17. Une migration de données big-bang échoue à mi-parcours du cutover, et l'équipe ne peut pas revenir en arrière proprement {#big-bang-data-migration-fails}

- **Symptômes :** Lors d'un cutover un samedi vers une nouvelle base de données (ou un nouveau service) après un projet de migration de six mois, le script de migration échoue à 60 % à cause de données
  inattendues (lignes legacy malformées). L'application a déjà basculé certains écrivains vers le nouveau système, donc les deux stores contiennent maintenant des données différentes. L'équipe débat
  pendant des heures entre rouler en avant et revenir en arrière ; la direction demande une ETA que personne ne peut donner.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le plan manquait d'un **chemin réversible et incrémental** : il dépendait d'une copie unique à un instant donné, sans
  validation préalable de la qualité des données, sans moyen de garder les deux systèmes synchronisés, et avec un plan de rollback jamais répété (et impossible une fois que les nouvelles écritures allaient uniquement vers le nouveau système). Les
  causes racines sont le big bang lui-même et des hypothèses non testées sur les données de production ; le besoin immédiat est de déterminer exactement quelles écritures existent dans quel système.
- **Exemple :**

  ```text
  T-0   switch writes to new DB              (old DB frozen, no reverse sync)
  T+2h  migration of history fails at 60%    (legacy rows violate new constraints)
  T+3h  new DB has 3h of writes not in old DB -> "rollback" would lose 3h of customer data
  ```

- **Résolution :** Stabiliser : arrêter tout changement supplémentaire, **décider à partir des données** — mettre l'application en mode maintenance/lecture seule si nécessaire, et réconcilier en rejouant les écritures post-cutover dans l'ancien système
  (depuis le change log/l'outbox) ou terminer le fix-forward si la défaillance est comprise et bornée. Communiquer honnêtement et régulièrement. Après la reprise, refaire la migration avec le pattern sûr :
  **expand/contract** et **dual-write ou synchronisation basée sur CDC** pour que l'ancien et le nouveau restent cohérents, des **shadow reads** comparant les résultats, un **backfill par lots** idempotent
  et redémarrable, un basculement progressif du trafic par pourcentage ou par tenant, et un **rollback répété** valide à chaque étape jusqu'à la mise hors service de l'ancien système. Vérifier par une
  réconciliation automatisée (nombres de lignes, checksums, comparaisons par échantillonnage) avant chaque étape.
- **Prévention :** Ne jamais planifier une migration dont le seul rollback est la restauration d'une sauvegarde ; profiler tôt les données de production pour repérer les anomalies ; répéter le tout sur une copie de taille production avec chronométrage ; définir à l'avance des critères go/no-go et des points d'abandon ;
  garder l'ancien système en lecture seule et disponible pendant une période fixe après le cutover ; et traiter la mise hors service de l'ancien système comme une décision séparée, ultérieure.

</details>

### S18. Le trafic de réservation est multiplié par 50 à l'ouverture d'une campagne de vaccination, et l'API de réservation tombe {#booking-traffic-jumps-50x-vaccination}

- **Symptômes :** À 8 h, la campagne est annoncée à la télévision. En quelques minutes, le p99 de la recherche de disponibilités monte à 10 s, la réservation renvoie des 5xx, le pool de connexions à la base est épuisé, et les utilisateurs qui réessaient aggravent la situation.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le trafic de lecture (recherche de disponibilités) et d'écriture (réservation) partagent la même base primaire et le même pool. Chaque recherche recalcule les créneaux depuis la table des rendez-vous. Quelques centres populaires deviennent des lignes chaudes, si bien que les réservations attendent des verrous et gardent leurs connexions plus longtemps. Les relances client sans backoff multiplient la charge. Vérifiez le temps d'attente du pool, les attentes de verrous dans `pg_stat_activity`, les requêtes les plus coûteuses en temps total et le nombre de requêtes par utilisateur.
- **Résolution :** Placez une **salle d'attente virtuelle** en bordure qui admet les utilisateurs au rythme que le backend peut absorber. Servez les disponibilités depuis un cache ou un réplica avec un TTL court (quelques secondes de retard sont acceptables, car la réservation revérifie). Gardez la transaction de réservation courte, imposez l'absence de chevauchement en base ([Persistence Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)) et renvoyez vite un `409` quand le créneau est pris. Limitez le débit par utilisateur et par IP, et ajoutez des instances aux couches sans état.
- **Prévention :** Faites un test de charge sur un profil « ouverture de campagne » (spike test, voir [Observabilité Q5](observability.md#load-stress-spike-soak-tests)). Pré-dimensionnez avant les annonces connues, gardez la salle d'attente derrière un feature flag, séparez les pools de lecture et d'écriture, et alertez sur la saturation du pool et le taux d'erreur des réservations.

</details>

## 🗣️ Questions rapportées d'entretiens {#reported}

Des questions rapportées de vrais entretiens, groupées par thème. Chacune a une courte réponse modèle : développez-la avec les questions détaillées et les scénarios ci-dessus, et dites la réponse à voix haute.

### Microservices et résilience

#### R1. Le service A appelle B, qui appelle C, et C est en panne. Comment empêcher la propagation de la panne ? {#service-calls-b-calls-c}

**Réponse :**

- **Timeouts** sur chaque appel.
- **Circuit breaker** : échouer vite dès que C est malade.
- **Bulkheads** : un pool séparé par dépendance.
- Peu de retries, avec backoff et jitter.
- **Fallback** : données en cache ou fonctionnalité dégradée.
- Messagerie asynchrone quand aucune réponse immédiate n'est nécessaire.
- Health checks, délestage, alertes.

#### R2. Un microservice devient lent et affecte tout le système. Quels patterns mettre en place ? {#one-microservice-becomes-slow-affects}

**Réponse :**

- Timeouts, circuit breaker, bulkhead.
- Rate limiting, délestage, backpressure.
- Cache, ou file pour découpler.
- Autoscaling ; des retries seulement dans un budget, sinon ils aggravent.
- Trouver la dépendance lente avec le traçage distribué.

#### R3. Comment gérer les pannes en cascade dans les microservices ? {#handle-cascading-failures-microservices}

**Réponse :**

- **Échouer vite** : timeouts, circuit breakers.
- **Isoler** : bulkheads.
- **Dégrader** : fallbacks, cache périmé.
- **Délester**, et éviter les longues chaînes d'appels synchrones.
- **Tester** les pannes avec du chaos engineering et des tests de charge.

#### R4. Comment tracer une requête à travers 15 microservices ? {#trace-request-across-15-microservices}

**Réponse :**

- Utiliser le **traçage distribué** : un **trace id** (en-tête W3C `traceparent`) transmis par les en-têtes HTTP et les métadonnées des messages.
- Instrumenter avec **OpenTelemetry** ; collecter dans Tempo, Jaeger ou Zipkin.
- Mettre le trace id dans chaque ligne de log, pour relier logs, métriques et traces.

- En Java, le **MDC** (mapped diagnostic context) des logs ajoute l'identifiant à chaque ligne.

#### R5. Un microservice doit communiquer avec un autre. REST, Kafka ou gRPC ? Pourquoi ? {#one-microservice-communicate-another-rest}

**Réponse :**

| Besoin | Choisir |
|---|---|
| Une réponse immédiate, contrat simple | REST |
| Faible latence, contrat typé, interne, streaming | gRPC |
| Envoyer sans attendre, plusieurs consommateurs, récepteur peut-être absent, rejeu | Kafka |

Dites le compromis : les appels synchrones couplent la disponibilité ; les messages asynchrones ajoutent de la complexité et de la cohérence à terme.

#### R6. Un client signale que le même paiement a été traité deux fois. Comment éviter le traitement en double ? {#customer-reports-same-payment-was}

**Réponse :**

- Le client envoie une **clé d'idempotence**.
- Le serveur la stocke avec le résultat sous une contrainte d'unicité et renvoie ce résultat en cas de nouvelle tentative.
- Les consommateurs sont idempotents aussi (table de déduplication ou upsert).
- Utiliser l'outbox pour éviter de publier deux fois.

Voir aussi la réponse sur les paiements en double dans [Java Core & JVM](java-core-jvm.md).

#### R23. Comment fonctionnent la découverte de services et la répartition de charge en microservices (Eureka/Consul, Kubernetes), et que fait l'API gateway ? {#service-discovery-load-balancing-gateway}

**Réponse :**

Les instances vont et viennent : les appelants ne peuvent pas coder des adresses IP en dur.

- **Découverte de services** : chaque instance s'inscrit dans un registre (Eureka, Consul) et envoie des heartbeats ; les appelants cherchent les instances saines par nom.
- La **répartition côté client** (Spring Cloud LoadBalancer) choisit dans cette liste ; **côté serveur**, on met un répartiteur devant.
- Sur **Kubernetes**, Eureka est en général inutile : un `Service` donne un nom DNS stable et répartit sur les pods prêts.
- L'**API gateway** est l'entrée externe : routage, TLS, authentification, rate limiting, agrégation, versionnement.
- Faire évoluer les API en ajoutant d'abord, et faire tourner l'ancienne et la nouvelle version côte à côte.

#### R24. Pourquoi réessayer 10 fois immédiatement aggrave-t-il une panne, et comment combiner retries, circuit breaker, timeouts et fallbacks ? {#retry-storm-backoff-jitter-circuit-breaker}

**Réponse :**

Des retries immédiats multiplient la charge d'un service déjà en difficulté : une **tempête de retries** qui l'empêche de se relever.

- Ne réessayer que les appels **idempotents** et les erreurs temporaires (5xx, timeouts, pas les 4xx).
- **Backoff exponentiel avec jitter** (`délai = aléa(0, base·2^n)`).
- Peu de tentatives, et un **budget de retries**.
- Combiner : **timeout**, puis retry, puis **circuit breaker** (ouvert, refroidissement, semi-ouvert), un **bulkhead**, un **fallback**.
- Si A réessaie sans fin un B qui ne revient pas, la pièce manquante est le circuit breaker.
- Ordre habituel de Resilience4j : Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead.

#### R25. Qu'est-ce que l'architecture orientée événements, et quels en sont des exemples concrets ? {#event-driven-architecture-examples}

**Réponse :**

Les services publient des **événements** (des faits : `OrderPlaced`) vers un broker ; les services intéressés réagissent.

- **Bénéfices :** couplage faible, passage à l'échelle indépendant, un consommateur peut être absent, piste d'audit, facile d'ajouter des consommateurs.
- **Coûts :** cohérence à terme, débogage plus dur, ordre, doublons, changements de schéma.
- **Exemples :** e-commerce (paiement, stock, e-mail réagissent à une commande), banque (détection de fraude sur les transactions), flux de capteurs IoT, CDC (les changements de la base mettent à jour l'index de recherche), positions dans le VTC.
- **Va avec :** outbox, consommateurs idempotents, sagas, event sourcing, CQRS.

#### R26. Comment déployer une nouvelle version d'un service sans interruption ? {#zero-downtime-deployment-new-version}

**Réponse :**

Ne jamais arrêter l'ancienne version avant que la nouvelle soit prête.

- **Stratégies :** rolling update (`maxUnavailable: 0`, `maxSurge: 1`), blue-green, canary (Argo Rollouts, Flagger).
- **Readiness probes** : seuls les pods prêts reçoivent du trafic.
- **Arrêt gracieux** : sur `SIGTERM`, ne plus accepter et finir les requêtes en cours (Spring `server.shutdown=graceful`, `terminationGracePeriodSeconds`, un `sleep` en `preStop`).
- **Changements de base compatibles** : ajouter une colonne nullable → déployer → remplir → basculer → supprimer plus tard.
- Les **feature flags** séparent le déploiement de la mise à disposition ; avoir un rollback testé.

- Le `sleep` en `preStop` laisse le load balancer retirer le pod d'abord ; les formats d'API et d'événements doivent aussi rester compatibles.

#### R27. Un microservice est très lent à cause d'appels à des API externes. Comment l'optimiser ? {#slow-microservice-external-api-optimise}

**Réponse :**

Mesurer d'abord (quel appel domine ?), puis :

1. Timeouts et circuit breaker.
2. Appeler les API indépendantes **en parallèle** (`CompletableFuture.allOf`, threads virtuels) : la latence devient celle du plus lent, pas la somme.
3. Mettre en cache les réponses qui changent peu (Redis, Caffeine, stale-while-revalidate).
4. Réutiliser les connexions (keep-alive, HTTP/2).
5. Grouper et dédupliquer les appels.
6. Mettre le travail non critique en file et renvoyer `202`.
7. Agréger plusieurs appels derrière un endpoint (**BFF**, backend for frontend).
8. Un bulkhead par dépendance, et respecter le quota du fournisseur.
9. Fallbacks.

#### R28. Concevoir une architecture de bout en bout pour une application microservices réelle. {#end-to-end-microservices-architecture}

**Réponse :**

- **Bordure :** CDN et **WAF** (pare-feu applicatif web) → API gateway (TLS, auth, rate limit).
- **Services :** un par domaine métier (utilisateurs, catalogue, commandes, paiements, notifications), chacun avec **sa propre base**, stateless, sur Kubernetes.
- **Communication :** REST/gRPC quand une réponse est nécessaire, **événements Kafka** pour les changements d'état (outbox, consommateurs idempotents, sagas).
- **Données :** PostgreSQL, Redis, un moteur de recherche, du stockage objet.
- **Résilience :** timeouts, retries, circuit breakers, bulkheads, dégradation.
- **Sécurité :** OAuth2/OIDC, mTLS (les deux côtés présentent un certificat) ou service mesh, gestionnaire de secrets.
- **Livraison :** un pipeline par service, conteneurs, GitOps, canary.
- **Observabilité :** logs avec identifiants de corrélation, métriques, traces, alertes sur SLO.
- **Compromis :** commencer avec peu de services, plus gros.

#### R43. Pourquoi utiliser une architecture microservices, et quels sont ses avantages (et ce qu'on paie en échange) ? {#why-microservices-architecture-advantages}

**Réponse :** Les microservices découpent une application en petits services, chacun construit autour d'une **capacité métier** (un bounded context : commandes, paiements, catalogue), avec **sa propre base de données**, déployé indépendamment et communiquant par le réseau (REST, gRPC, événements). On le choisit surtout pour des raisons **organisationnelles** : plusieurs équipes doivent livrer sans s'attendre (loi de Conway), et certaines parties du système ont des besoins de charge ou de fiabilité très différents.

**Avantages :**

- **Déploiement indépendant** : une équipe livre son service plusieurs fois par jour sans release globale ; des déploiements plus petits = rayon d'impact réduit et rollback plus simple.
- **Scalabilité indépendante** : on scale uniquement la partie chaude (10 pods checkout, 2 pods back-office) au lieu de répliquer tout le monolithe.
- **Isolation des pannes** : un crash ou une fuite mémoire dans les recommandations ne tue pas le checkout (avec timeouts, circuit breakers, bulkheads : R1–R3).
- **Autonomie et ownership des équipes** : une équipe possède un service de bout en bout (« you build it, you run it ») ; frontières claires, moins de conflits de merge.
- **Liberté technologique** : le bon outil par service (Java pour les paiements, Python pour le ML, Elasticsearch pour la recherche) et montée de version des frameworks service par service.
- **Bases de code plus petites** : plus faciles à comprendre, builds et tests plus rapides, onboarding plus rapide.
- **Résilience au changement** : un service peut être réécrit ou remplacé derrière son API sans toucher aux autres.

**Ce qu'on paie (toujours le dire) :** latence réseau et pannes partielles, **données distribuées** (pas de jointures ni de transactions ACID inter-services → sagas, outbox, cohérence à terme), **ops** lourdes (CI/CD par service, Kubernetes, service discovery, gateway), **observabilité** obligatoire (tracing, correlation IDs), tests de bout en bout et versionnement des contrats plus difficiles.

**Exemple :**

```text
E-commerce pendant le Black Friday : trafic checkout x20, back-office stable.
Monolithe -> tout scaler x20 (gaspillage), un bug dans le reporting peut faire tomber le checkout.
Services  -> autoscaling du seul checkout + paiement ; le reporting peut crasher, les commandes passent ;
             l'équipe paiements déploie un correctif à 14h sans attendre l'équipe catalogue.
```

**Pourquoi c'est un piège :** ne citer que les avantages fait junior. Une réponse senior donne les avantages **et** les coûts, relie le choix à une contrainte réelle (taille des équipes, scalabilité indépendante, contention sur les déploiements), et dit que le choix par défaut est un **monolithe modulaire** découpé plus tard selon des frontières éprouvées ([Q66](#monolith-better-choice-microservices-real), [Q95](#extract-service-monolith-disrupting-users)).

### Paiements / virement de fonds

#### R7. Concevez un système de virement capable de gérer des millions de transactions. {#design-fund-transfer-system-capable}

**Réponse :**

- Clarifier cohérence, latence et volume.
- `POST /transfers` idempotent.
- La ligne du virement et un **grand livre en partie double** (chaque mouvement est un débit et un crédit) dans une transaction ACID, partitionné par compte.
- Événements via une outbox vers Kafka (clé = compte) pour les notifications, le risque, les rapports.
- Une saga pour les étapes entre services.
- Cohérence forte pour les soldes, à terme pour les vues de lecture.
- Piste d'audit, job de rapprochement, observabilité.

- Des réplicas et des caches servent les lectures.

#### R8. Que se passe-t-il si le compte A est débité mais que le crédit du compte B échoue ? {#happens-account-debited-but-account}

**Réponse :**

Ne jamais laisser le travail à moitié fait.

- **Une seule base :** une transaction annule les deux.
- **Plusieurs services :** une **saga** : état en attente, retries idempotents du crédit, puis **compensation** (annuler le débit).
- Un job de rapprochement repère les virements bloqués. Les écritures du grand livre rendent chaque mouvement traçable.

#### R9. Comment éviter les transactions en double si l'utilisateur clique plusieurs fois ? {#prevent-duplicate-transactions-user-clicks}

**Réponse :**

- Désactiver le bouton (confort seulement).
- Imposer côté serveur avec une **clé d'idempotence** et une contrainte d'unicité : les répétitions renvoient le premier résultat.
- Ajouter un verrou ou un changement d'état conditionnel sur le virement.

#### R10. Comment garantir que les transactions d'un compte sont traitées dans l'ordre ? {#ensure-transactions-account-processed-order}

**Réponse :**

- **Partitionner par compte** : clé Kafka = id du compte, un seul consommateur traite les événements d'un compte dans l'ordre.
- Ou une file ou un verrou par compte.
- Un numéro de séquence par compte ; retenir les événements arrivés trop tôt.

#### R11. Quelle conception pour éviter les doublons et garantir un traitement correct ? {#design-avoid-duplicate-transactions-ensure}

**Réponse :**

- Clé d'idempotence avec contrainte d'unicité.
- Outbox transactionnelle, consommateurs idempotents (une table **inbox** des messages traités).
- Partitionner par compte pour l'ordre.
- Écritures ACID au grand livre, saga avec compensation.
- Le rapprochement comme filet de sécurité.

#### R12. Expliquez comment le pattern Saga peut servir au virement de fonds. {#saga-pattern-used-fund-transfer}

**Réponse :**

- Étapes locales : débiter (ou bloquer) A → créditer B → confirmer.
- Chaque étape a une compensation (libérer le blocage, rembourser A).
- Si le crédit de B échoue malgré les retries, compenser dans l'ordre inverse.
- Orchestration (un coordinateur, plus facile à suivre) ou chorégraphie (événements, plus lâche, plus dur à tracer).

#### R13. Expliquez l'architecture/le flux d'un système de virement basé sur une Saga. {#architecture-flow-saga-based-fund}

**Réponse :**

1. `POST /transfers` avec clé d'idempotence → le service de virement stocke `PENDING` et un événement outbox.
2. Le service de comptes débite ou bloque A, émet `Debited`.
3. B est crédité, émet `Credited`.
4. Le virement passe à `COMPLETED`.

En cas d'échec : `CreditFailed` → rembourser A → `FAILED`. Toutes les étapes idempotentes, état sauvegardé, timeouts et job de reprise pour les sagas bloquées, DLQ et alertes.

#### R14. Quelle base de données choisir et pourquoi ? {#database}

**Réponse :**

- Une base relationnelle **ACID** (PostgreSQL) pour le grand livre et les soldes.
- Redis pour l'idempotence et le cache, Kafka pour les événements, un store de lecture pour les requêtes et rapports.
- Sharder par compte si un nœud ne suffit pas.

### Passage à l'échelle et exploitation cloud

#### R15. Votre API reçoit 100 000 requêtes par minute. Comment la faire passer à l'échelle ? {#api-receives-100-000-requests}

**Réponse :**

Cela fait environ 1 700 req/s : modeste.

- Instances stateless derrière un load balancer, autoscaling.
- Pool de connexions dimensionné pour la base.
- Cache (CDN, Redis), réplicas en lecture.
- Files pour le travail lent, rate limiting.
- Test de charge pour trouver le premier goulot (souvent la base), et corriger les requêtes lentes avant d'ajouter des machines.

#### R16. Des utilisateurs abusent de votre API. Comment implémenter le rate limiting ? {#users-abusing-api-implement-rate}

**Réponse :**

- À la bordure (gateway, WAF, CDN) et dans l'application.
- Token bucket ou fenêtre glissante par clé d'API, utilisateur ou IP.
- Compteurs dans Redis, atomiques.
- Renvoyer `429` avec `Retry-After` ; limites par offre ; bloquer les récidivistes.

#### R17. Votre cache Redis tombe de façon inattendue. Comment l'application doit-elle se comporter ? {#redis-cache-crashes-unexpectedly-application}

**Réponse :**

- Le cache est optionnel : se replier sur la base, avec timeouts et circuit breaker.
- Protéger la base contre la ruée (une seule requête recharge une clé, TTL avec jitter, rate limit).
- Accepter une latence plus élevée.
- Utiliser la réplication Redis, Sentinel ou Cluster, et préchauffer le cache après le rétablissement.

#### R18. Un déploiement augmente la latence. Comment trouver la cause et revenir en arrière sans risque ? {#deployment-causes-increased-latency-identify}

**Réponse :**

- Faire correspondre le changement de latence avec l'heure du déploiement (tableaux de bord, traces, erreurs, saturation).
- Comparer la version : code, configuration, dépendances, migrations de base.
- Si le SLO est menacé, revenir d'abord en arrière (`kubectl rollout undo`), après avoir vérifié que les migrations sont rétrocompatibles.
- Prévenir avec du canary ou blue-green et un rollback automatique.

### Plateforme de réservation médicale

#### R19. Des patients cherchent « dermatologue près de chez moi, première disponibilité ». Comment servir cela à l'échelle ? {#patients-search-dermatologist-near-earliest}

**Réponse :**

Séparer la recherche de la réservation.

- Un **index de recherche** avec lieu, spécialité, langues, secteur et un **prochain créneau libre** précalculé.
- Ce champ est mis à jour par les événements de réservation (Kafka) et réparé par un recalcul périodique.
- La recherche est cohérente à terme et brièvement mise en cache.
- La réservation revérifie en base ([Persistance Q44](persistence-sql-postgres.md#prevent-two-concurrent-requests-booking)).
- Les lectures dépassent de loin les écritures : passer les lectures à l'échelle, garder le chemin d'écriture petit et fortement cohérent.

Voir aussi [Q94](#design-doctor-appointment-booking-system).

- Les créneaux détaillés d'un praticien viennent du service de disponibilités.

#### R20. Concevez des rappels SMS et e-mail envoyés 24 h et 2 h avant des millions de rendez-vous. {#design-sms-email-reminders-sent}

**Réponse :**

- Une table `(appointment_id, type, send_at, status)`, unique sur `(appointment_id, type)`, indexée sur `send_at`.
- Les workers prennent des lots : `SELECT … WHERE send_at <= now() AND status = 'PENDING' FOR UPDATE SKIP LOCKED LIMIT 500`.
- **Relire le rendez-vous** avant d'envoyer : rien pour ceux qui sont annulés.
- Fournisseur de secours, limites de débit, clé d'idempotence ; respecter fuseau horaire, heures calmes, désabonnement.
- Marquer `SENT`, réessayer avec backoff, puis dead-letter.
- Mesurer le retard après `send_at` et le taux d'échec par fournisseur.

Voir [Q83](#design-notification-system-email-sms) et [Messaging Q39](messaging-rabbitmq-kafka.md#consumer-sends-appointment-reminder-sms).

#### R21. Comment permettre à un praticien de partager un document médical avec un patient en toute sécurité ? {#let-practitioner-share-medical-document}

**Réponse :**

- Envoyer vers un stockage objet dans une région certifiée pour les données de santé, après analyse antivirus.
- **Chiffrement par enveloppe** : chaque document a sa propre clé, elle-même chiffrée par un service de gestion de clés (**KMS**).
- Métadonnées et liste d'accès dans la base.
- Un téléchargement vérifie d'abord les droits côté serveur (contre l'**IDOR**, lire l'objet d'un autre en changeant un identifiant, voir [Sécurité Q12](security.md#idor-broken-object-level-authorization)), puis renvoie une **URL signée de courte durée**.
- Journal d'audit en ajout seul, règles de conservation, révocation.
- Option la plus forte : chiffrement de bout en bout ([Sécurité Q20](security.md#end-end-encryption-patientpractitioner-messages)), qui limite les fonctions serveur.

- Conserver le consentement du patient avec la liste d'accès.

#### R22. Concevez la téléconsultation (vidéo entre un patient et un praticien). {#design-teleconsultation-video-patient-practitioner}

**Réponse :**

- **WebRTC** : les navigateurs échangent directement audio et vidéo chiffrés.
- Un service de **signalisation** (WebSocket) échange les informations de connexion.
- **STUN** trouve les adresses publiques ; **TURN** relaie pour les réseaux qui bloquent les connexions directes (environ 10 à 20 % des appels).
- À plus de deux : un serveur média qui retransmet les flux (**SFU**).
- Salle d'attente, jeton de courte durée pour les deux participants seulement, pas d'enregistrement par défaut.
- Surveiller la qualité des appels, proposer un repli téléphonique. La difficulté est la fiabilité, pas l'échelle.

- Les flux sont chiffrés en DTLS-SRTP ; la signalisation transporte l'offre, la réponse et les candidats ICE (chemins réseau possibles).

### Autres exercices de conception

#### R29. Concevoir un tunnel de paiement e-commerce (checkout). {#design-ecommerce-checkout}

**Réponse :**

**But :** ne jamais survendre, ne jamais débiter deux fois.

1. Le service panier garde les articles.
2. Le paiement crée une commande `PENDING` avec une clé d'idempotence.
3. Réserver le stock avec une expiration courte (update conditionnel ou `SELECT … FOR UPDATE`).
4. Débiter via le prestataire de paiement (idempotent, résultat par webhook).
5. Succès : marquer `PAID`, émettre `OrderPaid` par outbox. Échec ou timeout : libérer le stock (compensation de saga).

**Pièges :** stocker le prix au moment de l'achat, gérer les doubles clics, interroger le prestataire quand un webhook se perd. Salle d'attente et limites de débit pour les ventes flash.

**Échelle :** mettre en cache les lectures du catalogue, mettre en file le travail après paiement (e-mail, analytique), et orchestrer commande → stock → paiement en saga.

#### R30. Concevoir une application de VTC : comment trouver les chauffeurs proches avec un très haut débit de requêtes (type Uber) ? {#design-ride-hailing-nearby-drivers}

**Réponse :**

- Garder les **positions en direct en mémoire** (Redis `GEOADD`/`GEOSEARCH`), shardées par **case de carte** (geohash, S2, hexagones H3). Une recherche lit la case du passager et ses voisines.
- Les positions arrivent par WebSocket ou MQTT dans Kafka ; l'historique est enregistré en asynchrone.
- L'**appariement** classe les chauffeurs (temps d'arrivée, note) et fait une offre atomique : une offre par chauffeur, avec un délai.
- À très haut débit : sharder par ville, mettre en cache les cases chargées, pousser au lieu d'interroger, accepter des positions vieilles de quelques secondes.
- Une *course* est fortement cohérente ; la carte non.

- En surcharge, dégrader en douceur : cases plus grandes, positions un peu plus anciennes.

#### R31. Concevoir Google Docs (édition collaborative en temps réel). {#design-google-docs-collaborative-editing}

**Réponse :**

La difficulté : plusieurs personnes modifient le même texte.

- **WebSocket** vers un serveur qui détient la session du document (router tous les éditeurs d'un document vers lui).
- Fusionner les modifications avec **OT** (operational transformation : un serveur ordonne et ajuste les opérations) ou des **CRDT** (les opérations fusionnent dans n'importe quel ordre, bon hors ligne).
- Sauvegarder un **journal d'opérations en ajout seul** plus des **instantanés** : charger = dernier instantané + opérations récentes ; historique et annulation sont offerts.
- Curseurs et présence par pub/sub ; permissions ; tampon hors ligne et reconnexion.
- Sharder par document.

#### R32. Concevoir une bourse (moteur d'appariement d'ordres). {#design-stock-exchange}

**Réponse :**

**But :** appariement strictement ordonné, très rapide, rien de perdu ni doublé.

- Des passerelles valident les ordres et contrôlent le risque.
- Un **séquenceur** numérote chaque ordre et l'écrit dans un journal durable.
- Un **moteur d'appariement mono-thread par titre** tient le **carnet d'ordres** (files d'achat et de vente par prix puis heure) et émet les transactions.
- Même entrée, même sortie : un secours rejoue le journal pour prendre le relais.
- Les données de marché sont diffusées ; règlement et audit lisent le journal ensuite.
- Sharder par titre ; garder le chemin rapide en mémoire.

- Sur le chemin rapide, éviter les pauses du ramasse-miettes et les sauts réseau ; rendre chaque étape idempotente et auditable.

#### R33. Concevoir un service de stockage objet comme AWS S3. {#design-aws-s3-object-storage}

**Réponse :**

API : `PUT/GET/DELETE bucket/clé`, listage par préfixe, envoi en plusieurs parties.

- Un **service de métadonnées** (clé → taille, version, droits, emplacement des morceaux), shardé et répliqué par consensus.
- Une **couche de données** : les objets découpés en blocs sur des nœuds de stockage.
- Durabilité : 3 copies dans des zones différentes, ou **erasure coding** (des morceaux de parité reconstruisent les perdus, moins cher), sommes de contrôle et réparation en fond.
- Écrire les blocs d'abord, les métadonnées en dernier, pour que l'objet apparaisse d'un coup.
- Aussi : versionnement, déplacement des vieilles données vers un stockage froid, suppression des blocs orphelins.

- Viser environ 11 neuf de durabilité ; l'erasure coding (par exemple 8+4) échange du CPU contre de l'espace.
- Confirmer une écriture après un quorum de nœuds, gérer les lectures par plage, limiter les préfixes chauds.

#### R34. Concevoir un réseau social de type Bluesky (décentralisé, flux personnalisés). {#design-bluesky-decentralised-social-feed}

**Réponse :**

- Les données de chaque utilisateur sont un dépôt signé sur un **PDS** (serveur de données personnel) ; les identités sont portables.
- Un **relais** fusionne tous les changements en un flux d'événements (le **firehose**).
- Des **AppViews** le consomment pour construire fils, recherche et compteurs.
- Des **générateurs de fils** indépendants renvoient des listes de posts classées.
- Fan-out hybride, cohérence à terme, modération en couche d'étiquetage séparée, médias derrière un CDN.
- À retenir : le flux d'événements est la vérité ; tout le reste en dérive.

#### R35. Concevoir Reddit (communautés, posts, votes, flux classés, arbres de commentaires). {#design-reddit}

**Réponse :**

- **Votes** : beaucoup de petites écritures. Les accepter dans Redis ou Kafka, agréger ensuite ; une ligne `(utilisateur, élément)` rend le vote idempotent.
- **Classement** (hot, top, new) : calculé périodiquement par communauté et mis en cache dans des sorted sets.
- **Commentaires** : un arbre (`parent_id` plus un chemin) ; charger les meilleures branches d'abord.
- **Fil d'accueil** : fan-out à la lecture sur les communautés suivies, mis en cache.
- Moteur de recherche, files de modération, limites de débit, CDN pour les lecteurs anonymes.

#### R36. Concevoir Spotify (streaming musical et playlists). {#design-spotify-music-streaming}

**Réponse :**

- **Catalogue** (artistes, titres, playlists) avec index de recherche, séparé de la **diffusion audio**.
- Audio en plusieurs qualités, découpé en petits **segments** en stockage objet, servi par CDN, préchargé par l'application.
- URL signées et contrôle des licences.
- Recommandations calculées hors ligne en batch.
- Les écoutes passent par Kafka vers l'analytique et les redevances (qui doivent être exactes).
- Surveiller le taux de succès du CDN et le délai avant lecture.

- Aussi : débit adaptatif, téléchargements hors ligne chiffrés, licences par pays et saisie semi-automatique.

#### R37. Concevoir Tinder (swipe géolocalisé et matching). {#design-tinder-matching-app}

**Réponse :**

- Flux : candidats → swipe → match → chat.
- Trouver les candidats par **case de carte** plus des filtres ; préparer un lot de 100 par utilisateur en excluant ceux déjà vus.
- Les swipes sont très écrivants : un store clé-valeur indexé par `(swipeur, cible)`.
- Sur un like, vérifier le like inverse : s'il existe, créer le match **une seule fois** (atomique) et émettre `MatchCreated`.
- CDN pour les photos, détection de faux profils, limites de swipes.

#### R38. Comment concevoir les métadonnées et les vues d'un YouTube sur MySQL ? {#design-youtube-on-mysql}

**Réponse :**

MySQL garde les **métadonnées** ; les fichiers vidéo vont dans le stockage objet et le CDN. Grandir par étapes :

1. Index et optimisation des requêtes.
2. Réplicas en lecture (l'auteur lit sur le primaire).
3. Un cache pour les pages des vidéos populaires.
4. Sharding par `video_id` ou `user_id` (**Vitess** le masque à l'application).

Ne jamais faire `UPDATE views = views + 1` à chaque vue : tamponner dans Redis ou Kafka et écrire par lots. Paginer les commentaires par keyset. Déplacer ailleurs recherche et recommandations.

#### R39. Comment concevoir une plateforme serverless/de fonctions traitant ~11,5 M d'appels par seconde (type Meta) ? {#design-meta-serverless-11m-calls-per-second}

**Réponse :**

La difficulté est de bien utiliser les machines avec une charge en pics et mélangée.

- Les appels vont d'abord dans une **file durable**.
- Un **ordonnanceur** décide où et quand (priorité, échéance, ressources) et diffère le travail non urgent pour aplanir les pics.
- Les workers sont préchauffés et partagés, pour réduire les **démarrages à froid** (le délai de lancement d'une nouvelle instance).
- Le travail se déplace vers les régions qui ont de la réserve.
- Quotas et backpressure protègent les services en aval.
- Exécution au moins une fois, fonctions idempotentes, retries, dead-letter queues.
- Compromis : utilisation contre latence, donc séparer l'urgent du différable.

- Exemple réel : la plateforme XFaaS de Meta.

#### R40. Concevoir un système de service de LLM de type ChatGPT. {#design-llm-serving-chatgpt-style}

**Réponse :**

- **Entrée :** gateway avec authentification et quotas ; les réponses sont **diffusées au fil de l'eau** (SSE ou WebSocket).
- **Service de conversation :** garde l'historique et construit le prompt qui tient dans la fenêtre de contexte du modèle.
- **Inférence :** des workers GPU avec **continuous batching** (les requêtes entrent et sortent d'un lot en cours), réutilisation du **KV cache** (travail déjà fait sur le même début de prompt), parallélisme et **quantification** (nombres plus petits) pour tenir en mémoire.
- **Ordonnanceur :** files par offre, refus poli quand c'est plein.
- **Surveiller :** délai du premier token, tokens par seconde, coût par requête.
- Filtres de sécurité, autoscaling sur la profondeur de file, retries qui ne facturent pas deux fois.

- Mettre en cache le prompt système commun (**prefix caching**) et prévoir un failover vers une autre région.

#### R41. Concevoir une plateforme de livraison type Glovo, avec l'appariement des coursiers en cas de forte concurrence pour les commandes. {#design-glovo-delivery-platform-courier-matching}

**Réponse :**

- **Services :** commerçants, commandes, appariement, position des coursiers, paiements, notifications, estimation d'arrivée.
- **Événements** sur Kafka : créée → acceptée → coursier assigné → récupérée → livrée, avec outbox et consommateurs idempotents ; paiements en saga.
- **Positions :** cases de carte dans Redis ; suivi en direct par WebSocket ou SSE.
- **Appariement :** rassembler commandes et coursiers pendant une courte **fenêtre**, puis affecter ensemble (plus équitable que premier arrivé, premier servi) ; rendre chaque offre atomique (une offre par coursier, un coursier par commande), l'expirer après environ 15 s.
- Circuit breakers sur l'itinéraire et les paiements ; repli sur une estimation à vol d'oiseau.

#### R42. Concevoir un système qui traite des milliards d'enregistrements. {#design-system-processing-billions-of-records}

**Réponse :**

Demander d'abord le volume, le délai admis (heures ou secondes) et l'exactitude requise.

- **Batch** (Spark, fichiers Parquet en stockage objet, Airflow) ou **flux** (Kafka + Flink).
- **Partitionner** pour travailler en parallèle.
- Chaque tâche **idempotente avec points de reprise** (elle repart où elle s'est arrêtée).
- Ne traiter que les données **nouvelles ou modifiées**.
- Formats en colonnes ; éviter de déplacer les données entre nœuds et le **déséquilibre** (une clé bien plus grosse que les autres ; ajouter un suffixe pour la découper).
- Écrire en masse ; envoyer les mauvais enregistrements vers une dead-letter.
- Surveiller débit et retard ; grandir en ajoutant des workers.

- Détecter les nouvelles données par CDC ou watermarks, et laisser les requêtes sauter les données inutiles (predicate pushdown).

## 🧩 Exercices pratiques {#exercises}

Écrivez votre réponse avant d'ouvrir la solution.

### E1. Estimer la charge de la boutique

2 M d'utilisateurs par jour voient 20 produits et passent 0,05 commande chacun. Requêtes par seconde en moyenne et en pointe ? Facteur de pointe 5.

<details markdown="1">
<summary>Solution</summary>

Lectures : 2 M × 20 = 40 M/jour ≈ 40 M / 86 400 ≈ **460/s**, pointe ≈ **2 300/s**. Commandes : 100 000/jour ≈ **1,2/s**, pointe ≈ **6/s**. Conclusion : mettre les lectures en cache ; une base suffit pour les écritures.

</details>

### E2. Estimer le stockage

100 000 commandes par jour, 2 Ko chacune, gardées 5 ans, 3 copies.

<details markdown="1">
<summary>Solution</summary>

100 000 × 2 Ko = 200 Mo/jour ≈ 73 Go/an ≈ 365 Go sur 5 ans, ≈ **1,1 To** avec 3 copies. Pas besoin de sharding.

</details>

### E3. Calculer la disponibilité

Une requête a besoin d'une gateway (99,99 %), d'une appli (99,9 %) et d'une base (99,9 %). Quel total ? Que change-t-on avec deux bases indépendantes dont une seule suffit ?

<details markdown="1">
<summary>Solution</summary>

0,9999 × 0,999 × 0,999 ≈ **99,79 %** (environ 18 h de panne par an). Deux bases : 1 − 0,001² = 99,9999 % pour cette couche, total ≈ **99,89 %**. L'application devient le point faible.

</details>

### E4. Trouver le problème

Les pages produit mettent 3 s. Le CPU de la base est à 95 %, et un `SELECT` par `category_id` parcourt 5 M de lignes. Que faites-vous, dans quel ordre ?

<details markdown="1">
<summary>Solution</summary>

1. Ajouter l'index sur `category_id` et vérifier avec `EXPLAIN ANALYZE`. 2. Paginer. 3. Mettre la page en cache avec un TTL avec jitter. 4. Seulement ensuite un réplica en lecture. Mesurer après chaque étape.

</details>

### E5. Choisir le mode d'envoi

Polling, SSE ou WebSocket : (a) page de suivi de commande, (b) chat, (c) un rapport prêt en quelques minutes.

<details markdown="1">
<summary>Solution</summary>

(a) SSE : seul le serveur pousse. (b) WebSocket : les deux côtés envoient souvent. (c) Polling simple : rare et pas urgent.

</details>

### E6. Rendre une nouvelle tentative sans risque

`POST /orders/42/cancel` rembourse aussi le client. Un client réessaie après un timeout. Comment éviter deux remboursements ?

<details markdown="1">
<summary>Solution</summary>

Changer l'état sous condition (`UPDATE orders SET status='CANCELLED' WHERE id=42 AND status='PAID'`) ; rembourser seulement si 1 ligne a changé, via un événement outbox ; envoyer au prestataire une clé d'idempotence construite à partir de l'id de commande.

</details>

### E7. Choisir une clé de sharding

Une application de chat stocke les messages. Sharder par `message_id`, `user_id` ou `conversation_id` ?

<details markdown="1">
<summary>Solution</summary>

`conversation_id` : une conversation se lit d'un bloc et garde son ordre. `message_id` disperse chaque lecture sur tous les shards ; `user_id` duplique les messages de groupe. Surveiller un groupe énorme (shard chaud) et ajouter une tranche de temps à sa clé.

</details>

### E8. Mini conception

En 20 minutes : un bouton « prévenez-moi du retour en stock » pour la boutique, avec 100 000 personnes qui attendent un produit.

<details markdown="1">
<summary>Solution</summary>

Table `(product_id, user_id)` avec contrainte d'unicité. Le réassort publie un événement via l'outbox. Un worker lit les abonnés par lots et met en file une notification chacun, avec une clé de déduplication et un débit d'envoi accepté par le fournisseur. Supprimer l'abonnement après envoi. À discuter : 100 000 personnes pour 10 articles, donc envoyer par vagues.

</details>

## 🎤 Quiz oral {#oral-quiz}

Dix questions choisies parmi les sujets. Répondez à chacune **à voix haute en 2 à 3 minutes** sans regarder, sous la forme contexte → options → décision → compromis. Puis ouvrez la question et notez-vous : **0** blanc · **1** définition seule · **2** avec un exemple · **3** avec compromis et piège. Sous 24/30, refaites les faibles deux semaines plus tard.

1. [Q3. Quelles étapes suivez-vous dans un entretien de system design ?](#steps-follow-system-design-interview)
2. [Q12. Comment évolue l'architecture d'un serveur unique ?](#single-server-runs-out-cpu)
3. [Q57. Un client retente une écriture après un timeout : quel est le piège ?](#idempotency-key-trap-client-retries)
4. [Q38. Qu'ajoute PACELC à CAP ?](#cap-gets-quoted-every-interview)
5. [Q85. Fan-out à l'écriture ou à la lecture pour un fil ?](#fan-out-write-fan-out)
6. [Q48. Comment mettre à jour la base et publier un événement ?](#update-database-publish-event-losing)
7. [Q76. Concevez un raccourcisseur d'URL.](#design-url-shortener-bit-ly)
8. [Q94. Concevez un système de prise de rendez-vous médicaux.](#design-doctor-appointment-booking-system)
9. [S1. Toutes les entrées du cache expirent d'un coup](#after-deploy-every-cache-entry)
10. [S4. Une panne régionale devient mondiale](#regional-outage-turns-global-one)

## 📌 Aide-mémoire {#cheat-sheet}

### Méthode et chiffres

> **Pour commencer :** (1) demander les exigences fonctionnelles et non fonctionnelles ; (2) suivre les étapes ; (3) faire un calcul grossier ; (4) corriger seulement le goulot observé ; (5) dire ses hypothèses.

- **Méthode** : exigences → estimation → API et données → haut niveau → approfondissement → goulots.
- **HLD vs LLD** : grandes boîtes et flux, puis le détail d'une fonctionnalité.
- **Chiffres** : 86 400 s/jour ; 1 M de requêtes/jour ≈ 12/s ; pointe 2 à 10×.
- **Latence** : RAM 100 ns, SSD 100 µs, même datacenter 0,5 ms, entre continents 150 ms.
- **Percentiles** : regarder le p99, pas la moyenne.
- **Disponibilité** : 99,9 % ≈ 8,8 h de panne par an ; en chaîne on multiplie ; la redondance supprime les points de défaillance uniques.
- **Trajet d'une requête** : DNS → TCP → TLS → HTTP → load balancer → appli → base.

### Passage à l'échelle et données

> **Pour commencer :** (1) des services stateless grandissent en ajoutant des instances ; (2) base relationnelle par défaut ; (3) supprimer la clé de cache après le commit, avec un TTL ; (4) pagination par curseur ; (5) choisir une clé de sharding qui équilibre la charge.

- **Chemin de montée en charge** : grosse machine → load balancer + applis stateless → cache + réplicas → CDN et stockage objet → files → sharding.
- **Vertical vs horizontal** : simple avec un plafond, ou illimité avec la complexité distribuée.
- **Load balancer** : L4 par connexion, L7 par HTTP ; round-robin ou least connections.
- **API gateway** : un seul endroit pour auth, limites et routage ; fine et redondante.
- **SQL vs NoSQL** : SQL par défaut ; stockages spécialisés en copie ; NoSQL primaire seulement pour une raison nommable.
- **Index** : lectures plus rapides, écritures plus lentes. B-tree en général, LSM pour des écritures massives.
- **Fichiers** : stockage objet, clé en base.
- **Cache** : cache-aside par défaut ; toujours un TTL ; supprimer plutôt que mettre à jour ; éviction LRU.
- **CDN** : contenu partagé seulement.
- **Réplicas** : passent les lectures à l'échelle ; le retard casse le read-your-writes.
- **Quorum** : R + W > N.
- **Clé de sharding** : équilibrer la *charge* ; consistent hashing pour déplacer peu de clés ; plus de shards ne découpent pas une clé chaude (cache local, réplication ou découpage de compteur).
- **Identifiants** : ordonnés dans le temps (UUIDv7, Snowflake) ; attention aux horloges qui reculent.
- **Pagination** : keyset plutôt qu'`OFFSET`.
- **Recherche** : index inversé, copie dérivée.

### Asynchrone et temps réel

> **Pour commencer :** (1) le travail lent va en file ; (2) attendre des doublons ; (3) utiliser une outbox ; (4) SSE avant WebSocket.

- **File** : découple, lisse la charge, réessaie ; alerter sur l'âge du plus vieux message ; mettre en dead-letter les messages empoisonnés.
- **Workers** : jobs/s × secondes par job = workers nécessaires.
- **Outbox** : ligne métier et ligne d'événement dans une transaction.
- **Batch vs flux** : batch sauf si les secondes comptent.
- **Mises à jour en direct** : long polling (simple), SSE (serveur → client), WebSocket (deux sens, avec état).

### Cohérence et systèmes distribués

> **Pour commencer :** (1) CAP et PACELC sont des choix par cas d'usage ; (2) forte pour l'argent et le stock, à terme pour les likes ; (3) les clés d'idempotence arrêtent les doublons ; (4) la majorité décide ; (5) les locks servent l'efficacité, pas l'exactitude.

- **CAP** : pendant une partition, cohérence ou disponibilité. **PACELC** : sinon, latence ou cohérence.
- **Réplication synchrone vs asynchrone** : pas de perte mais lent, ou rapide avec perte possible au failover.
- **Double réservation** : contrainte en base ou update conditionnel, jamais lire puis écrire.
- **2PC vs saga** : atomique mais bloquant, ou étapes locales avec compensations.
- **Consensus** : 3 nœuds survivent à 1 panne, 5 à 2.
- **Horloges** : ne pas ordonner les événements à l'heure murale.
- **Lock distribué** : peut expirer pendant qu'on le croit détenu ; utiliser des fencing tokens.
- **Filtre de Bloom** : « non » est certain. **HyperLogLog** : compte des distincts. **Arbre de Merkle** : trouver les différences.

### Fiabilité, exploitation et sécurité

> **Pour commencer :** (1) borner chaque file ; (2) timeout + backoff + jitter ; (3) délester ; (4) dimensionner chaque région pour absorber l'autre ; (5) répéter les pannes.

- **Retries** : appels idempotents et erreurs temporaires seulement, à une seule couche, avec un budget.
- **Circuit breaker** et **bulkhead** : ne plus appeler ce qui est cassé ; isoler ce qui est lent.
- **Surcharge** : files bornées, backpressure, `429`/`503` + `Retry-After`.
- **Panne en cascade** : lent est pire qu'en panne.
- **Monolithe d'abord** ; découper pour une contrainte actuelle et réelle.
- **CQRS** : seulement là où lectures et écritures se gênent vraiment.
- **Observabilité** : métriques, logs, traces ; alerter sur ce que ressentent les utilisateurs.
- **Déploiement** : rolling, blue-green, canary ; étendre/contracter pour les schémas.
- **RTO/RPO** : interruption admise / perte de données admise, décidées par le métier.
- **Sécurité** : authentifier, autoriser côté serveur, requêtes paramétrées, TLS, chiffrement au repos.
- **Rate limit** : token bucket dans Redis ; choisir fail-open ou fail-closed.
- **Coût cloud** : vérifier transferts de données, logs, cardinalité des métriques, ressources orphelines.
- **Migrations** : étendre, copier, vérifier, basculer, supprimer ; garder un retour arrière.

### Conceptions classiques (une ligne chacune)

> **Pour commencer :** retenir une idée et un compromis par conception.

- **Raccourcisseur d'URL** : base62 d'une plage de compteur louée, store clé-valeur, redirections en cache. `301` ou `302`.
- **Générateur d'identifiants** : horodatage + id de worker + séquence.
- **Rate limiter** : compteurs partagés atomiques.
- **Store clé-valeur** : consistent hashing, réplication, quorum, LSM.
- **Saisie semi-automatique** : préfixe précalculé → meilleurs résultats.
- **Web crawler** : files par hôte, politesse, filtre de Bloom.
- **Notifications** : une file par canal et priorité, clé d'idempotence.
- **Ordonnanceur** : prendre les jobs dus avec `SKIP LOCKED` et un bail.
- **Fil** : push pour les comptes normaux, pull pour les célébrités.
- **Chat** : passerelles WebSocket, persister puis router, séquence par conversation.
- **Synchro de fichiers** : métadonnées en SQL, blocs hachés en stockage objet.
- **Vidéo** : upload direct, transcodage parallèle, CDN.
- **Classement** : sorted set Redis.
- **Agrégation de clics** : Kafka, fenêtres de temps, événements bruts gardés pour le rapprochement.
- **Paiements** : clé d'idempotence + machine à états + rapprochement ; argent en centimes entiers.
- **Réservation** : la base impose « une réservation par créneau ».

## 📖 Glossaire {#glossary}

| Terme | En clair |
|---|---|
| ACID | Transactions atomiques, cohérentes, isolées, durables |
| API | La liste des requêtes qu'un programme accepte d'autres programmes |
| AZ | Zone de disponibilité : un datacenter séparé dans une région |
| Backpressure | Dire à l'émetteur de ralentir |
| CAP | Cohérence ou disponibilité pendant une partition réseau |
| CDC | Change data capture : diffuser les changements de la base |
| CDN | Serveurs dans le monde qui gardent des copies près des utilisateurs |
| CQRS | Chemins séparés pour écritures et lectures |
| CRDT | Type de données dont les copies fusionnent sans conflit |
| DAU | Utilisateurs actifs par jour |
| DLQ | Dead-letter queue : où l'on met de côté les messages en échec |
| DNS | Transforme les noms en adresses IP |
| Idempotent | Le faire deux fois a le même effet qu'une fois |
| Jitter | Un délai aléatoire en plus |
| JWT | Jeton signé qui porte une identité |
| Latence | Durée d'une requête |
| LB | Load balancer, répartiteur de charge |
| LSM | Arbre log-structured merge, une organisation favorable aux écritures |
| NTP | Protocole qui synchronise les horloges |
| OOM | Manque de mémoire |
| p99 | 99 % des requêtes sont plus rapides que cela |
| PACELC | CAP plus : sinon, latence ou cohérence |
| Quorum | Nombre minimal de copies qui doivent répondre |
| RPO | Perte de données acceptée, en temps |
| RPS | Requêtes par seconde |
| RTO | Interruption acceptée |
| Sharding | Répartir les données sur plusieurs machines |
| SLA / SLO / SLI | Promesse contractuelle / objectif interne / mesure |
| SPOF | Point de défaillance unique |
| SSE | Server-sent events |
| Débit | Travail fait par seconde |
| TLS | Chiffrement utilisé par HTTPS |
| TTL | Time to live : durée de validité d'une copie |
| WebRTC | Audio et vidéo directs entre navigateurs |
| WebSocket | Connexion où les deux côtés écrivent à tout moment |
