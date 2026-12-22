# Entretiens blancs

Vue d'ensemble des modules et planning de révision : [`index.md`](index.md). Cette page est la checklist de préparation pour la veille. Pour la progression de carrière à long terme, voir la [grille d'auto-évaluation](../index.md#self-assessment-checklist).

## Checklist de préparation à l'entretien

### Java, Spring, SQL & patterns

- [ ] Je sais expliquer interface vs classe abstraite à partir d'une vraie décision de conception, pas seulement la définition de manuel.
- [ ] Je sais retracer ce qui se passe en interne lors d'un put/get dans une HashMap, et expliquer pourquoi un mauvais hashCode() est un vrai
bug de performance.
- [ ] Je sais expliquer ConcurrentModificationException et montrer le bon correctif, de mémoire, avec du code.
- [ ] Je sais nommer les quatre stratégies d'implémentation d'un Singleton thread-safe et expliquer pourquoi Bill Pugh / la classe
interne statique est préférée.
- [ ] Je sais expliquer la différence entre synchronized et volatile sans confondre exclusion mutuelle
et visibilité.
- [ ] Je sais expliquer l'analyse d'accessibilité (reachability), les GC Roots et au moins deux algorithmes de GC nommés.
- [ ] Je sais expliquer pourquoi l'injection par champ est plus difficile à tester que l'injection par constructeur.
- [ ] Je sais expliquer en détail pourquoi @Transactional échoue silencieusement lors d'une auto-invocation — et nommer les quatre correctifs.
- [ ] Je sais expliquer la différence entre flush() et commit().
- [ ] Je sais expliquer pourquoi les méthodes @Async perdent le contexte Spring Security.
- [ ] Je sais expliquer les quatre états d'une entité Hibernate avec un exemple d'usage pour chacun.
- [ ] Je sais expliquer le problème N+1 et au moins deux façons de le corriger.
- [ ] Je sais expliquer le verrouillage optimiste vs pessimiste en termes de contention, pas seulement de définition.
- [ ] Je sais dérouler un exemple de normalisation de la 1NF à la 3NF sur un tableau blanc.
- [ ] Je sais expliquer l'ordre d'exécution logique du SQL et pourquoi WHERE ne peut pas référencer un alias du SELECT.
- [ ] Je sais expliquer les cinq design patterns qui sous-tendent Spring lui-même, pas seulement lister des noms de patterns GoF.
- [ ] Je sais expliquer la vraie différence entre hachage, encodage et chiffrement — et pourquoi l'encodage n'est pas de la sécurité.
- [ ] Je sais expliquer pourquoi le Singleton est considéré comme un anti-pattern par de nombreux seniors, bien qu'il soit facile à implémenter correctement.

### React & TypeScript

- [ ] Je sais expliquer ce qu'est une closure périmée (stale closure) dans `useEffect`, et la corriger avec le tableau de dépendances. ([Q40](react-typescript.md#stale-closure-useeffect-dependency-array))
- [ ] Je sais expliquer comment les `key` pilotent la réconciliation des listes, et ce qui casse avec des clés d'index. ([Q28](react-typescript.md#react-re-render-keys-affect))
- [ ] Je sais expliquer pourquoi `React.memo` ne fait parfois silencieusement rien. ([Q64](react-typescript.md#react-memo-help-sometimes-silently))
- [ ] Je sais expliquer pourquoi copier une prop dans le state via `useEffect` est un anti-pattern, et quoi faire à la place. ([Q41](react-typescript.md#copying-prop-local-state-via))
- [ ] Je sais expliquer ce que les error boundaries interceptent et ce qu'elles n'interceptent pas. ([Q60](react-typescript.md#react-error-boundaries-catch-explicitly))

### Angular & TypeScript

- [ ] Je sais expliquer pourquoi modifier un tableau dans un signal ne met pas l'écran à jour. ([S5](angular-typescript.md#signal-mutation-stale-view))
- [ ] Je sais expliquer ce qui déclenche la détection de changements d'un composant `OnPush`. ([Q60](angular-typescript.md#change-detection-onpush))
- [ ] Je sais trouver et corriger une fuite d'abonnements qui grossit à chaque navigation. ([S7](angular-typescript.md#subscription-leak))
- [ ] Je sais expliquer pourquoi `switchMap` corrige des résultats de recherche périmés. ([S9](angular-typescript.md#search-race-condition))
- [ ] Je sais expliquer pourquoi un guard de route n'est pas un contrôle de sécurité. ([S14](angular-typescript.md#guard-is-not-security))

### Messaging

- [ ] Je sais expliquer at-most-once vs at-least-once vs exactly-once, et pourquoi « exactly-once » exige des consumers idempotents. ([Q6](messaging-rabbitmq-kafka.md#most-once-least-once-exactly))
- [ ] Je sais expliquer la différence de fond RabbitMQ vs Kafka et choisir l'un des deux avec des arguments. ([Q8](messaging-rabbitmq-kafka.md#core-architectural-rabbitmq-kafka-drive))
- [ ] Je sais expliquer ce que fait un rebalance Kafka et pourquoi il peut provoquer des traitements en double. ([Q19](messaging-rabbitmq-kafka.md#happens-during-kafka-consumer-group))
- [ ] Je sais expliquer ce qu'est une dead-letter queue et comment je traite un poison pill. ([Q23](messaging-rabbitmq-kafka.md#dead-letter-queue-production-system))
- [ ] Je sais expliquer saga par orchestration vs chorégraphie avec un compromis concret. ([Q26](messaging-rabbitmq-kafka.md#saga-pattern-orchestration-choreography-trade))
- [ ] Je sais expliquer le pattern outbox, et pourquoi les doubles écritures sont risquées. ([Q27](messaging-rabbitmq-kafka.md#outbox-pattern-problem-solve))

### Docker, Kubernetes & DevOps

- [ ] Je sais expliquer les premières commandes `kubectl`, dans l'ordre, pour un pod en échec. ([Q49](fullstack-devops-k8s.md#pod-isn-working-first-kubectl))
- [ ] Je sais expliquer un conteneur qui sort avec le code 137, de bout en bout. ([Q24](fullstack-devops-k8s.md#diagnosing-docker-container-exits-code))
- [ ] Je sais expliquer les probes liveness vs readiness vs startup et ce qui arrive quand elles sont mal réglées. ([Q40](fullstack-devops-k8s.md#kubernetes-liveness-readiness-startup-probes))
- [ ] Je sais expliquer un rolling update avec `maxSurge`/`maxUnavailable` et l'arrêt gracieux. ([Q43](fullstack-devops-k8s.md#kubernetes-rolling-update-maxsurge-maxunavailable))
- [ ] Je sais expliquer blue-green vs canary vs rolling, et quand utiliser chacun. ([Q50](fullstack-devops-k8s.md#compare-blue-green-canary-rolling))
- [ ] Je sais expliquer comment les SLO et error budgets pilotent les décisions de release. ([Observabilité Q14](observability.md#slos-error-budgets-drive-release))

### API, sécurité & persistance (approfondissement)

- [ ] Je sais expliquer l'idempotence REST et pourquoi `POST` nécessite une clé d'idempotence. ([REST API Q18](rest-api.md#idempotency-rest-api-post-need))
- [ ] Je sais expliquer pourquoi CORS échoue dans le navigateur mais pas avec curl, et comment fonctionne le preflight. ([API REST Q23](rest-api.md#cors-csrf-basics))
- [ ] Je sais expliquer les compromis entre JWT dans `localStorage`, cookie `HttpOnly` et session serveur. ([Sécurité Q14](security.md#browser-app-store-tokens-bff))
- [ ] Je sais expliquer lire la sortie d'`EXPLAIN ANALYZE` et trouver l'index manquant. ([Q51](persistence-sql-postgres.md#read-analyze-output-diagnose-slow))
- [ ] Je sais expliquer les niveaux d'isolation et l'anomalie que chacun empêche. ([Q40](persistence-sql-postgres.md#name-transaction-isolation-levels-anomalies))
- [ ] Je sais expliquer ajouter une colonne `NOT NULL` à une table de 50 M de lignes sans interruption. ([Q64](persistence-sql-postgres.md#safely-add-null-column-50))
- [ ] Je sais expliquer ce que résolvent les virtual threads et leurs limites. ([Q80](java-core-jvm.md#problem-virtual-threads-project-loom))
- [ ] Je sais expliquer choisir entre G1, ZGC et Shenandoah pour un service sensible à la latence. ([Q85](java-core-jvm.md#choosing-g1-zgc-shenandoah-latency))

### Tests

- [ ] Je sais expliquer mock vs stub vs fake, et ce que je ne mocke jamais. ([Q70](spring-architecture.md#mock-stub-fake-spy-each), [Q73](spring-architecture.md#mockito-well-never-mock))
- [ ] Je sais expliquer pourquoi H2 est un piège pour les tests de repository et ce que j'utilise à la place. ([Q77](spring-architecture.md#h2-repository-tests))
- [ ] Je sais expliquer pourquoi une suite de tests Spring devient lente et comment fonctionne le cache de contexte. ([Q78](spring-architecture.md#spring-test-suite-slow-make))
- [ ] Je sais expliquer pourquoi la couverture est un mauvais objectif et ce qu'apporte le mutation testing. ([Q82](spring-architecture.md#80-code-coverage-good-target))
- [ ] Je sais expliquer le contract testing piloté par le consommateur et quand il remplace les tests E2E. ([Q87](spring-architecture.md#consumer-driven-contract-testing-worth))

### Sécurité

- [ ] Je sais expliquer OAuth2 vs OIDC et choisir le bon flux pour une SPA, un backend et un batch. ([Q3](security.md#oauth-2-0-openid-connect), [Q4](security.md#oauth2-flow-client))
- [ ] Je sais lister tout ce qu'il faut valider sur un JWT, et expliquer comment en révoquer un. ([Q10](security.md#exactly-validate-jwt-before-trusting), [Q11](security.md#revoke-jwt-refresh-tokens-fit))
- [ ] Je sais dérouler la filter chain de Spring Security et expliquer 401 vs 403. ([Q8](security.md#spring-security-filter-chain-process))
- [ ] Je sais expliquer l'IDOR et le corriger dans la requête, pas seulement avec un contrôle de rôle. ([Q12](security.md#idor-broken-object-level-authorization))
- [ ] Je sais expliquer quand la protection CSRF est nécessaire et quand on peut la désactiver. ([Q7](security.md#csrf-need-csrf-protection))

### Live coding

- [ ] Je suis clarifier → force brute → optimiser → tester à voix haute, sans me taire. ([Q1](coding/getting-started.md#approach-live-coding-exercise), [S1](coding/getting-started.md#stuck-halfway-problem-interviewer-silent))
- [ ] Je sais donner la complexité de ma solution et choisir une complexité cible selon la taille de l'entrée. ([Q2](coding/getting-started.md#big-o-complexities-know-heart))
- [ ] Je reconnais les problèmes de hachage, fenêtre glissante, BFS/DFS, tas et DP. ([Q7](coding/arrays-strings-hashing.md#hash-map-turn-o-n2), [Q18](coding/two-pointers-windows.md#two-pointer-sliding-window-patterns), [Q38](coding/graphs.md#bfs-dfs-each-solve-number), [Q35](coding/trees-heaps.md#heap-right-tool-solve-top), [Q46](coding/dynamic-programming.md#dynamic-programming-spot-dp-problem))
- [ ] Je sais coder un cache LRU et un rate limiter token bucket en Java. ([Q52](coding/design-concurrency.md#implement-lru-cache-o-1), [Q54](coding/design-concurrency.md#design-code-rate-limiter-class))

### Cloud (AWS)

- [ ] Je sais expliquer comment un workload obtient des identifiants AWS sans clés statiques. ([Q1](cloud-aws.md#aws-iam-spring-boot-service), [Q6](cloud-aws.md#apply-least-privilege-iam-blocking))
- [ ] Je sais dessiner un VPC avec sous-réseaux publics/privés sur deux AZ et expliquer NAT vs VPC endpoints. ([Q2](cloud-aws.md#vpc-public-private-subnets-fit))
- [ ] Je sais justifier ECS Fargate vs EKS vs Lambda pour un service donné. ([Q3](cloud-aws.md#ec2-ecs-eks-lambda-run), [Q11](cloud-aws.md#serverless-right-architecture-java-team))
- [ ] Je sais citer les surprises de coût AWS habituelles et comment les trouver. ([Q8](cloud-aws.md#drives-aws-bill-web-application), [S2](cloud-aws.md#aws-bill-doubled-month-nobody))

### API REST, observabilité & performance

- [ ] Je sais expliquer la pagination keyset vs offset et pourquoi un ordre de tri stable compte. ([S3](rest-api.md#list-endpoint-gets-slower-every))
- [ ] Je sais expliquer comment `ETag`/`If-Match` évite les mises à jour perdues. ([S1](rest-api.md#concurrent-edits-silently-overwrite))
- [ ] Je sais expliquer comment faire évoluer une API sans casser les anciens clients mobiles. ([S7](rest-api.md#renamed-field-breaks-mobile-app))
- [ ] Je sais expliquer les alertes de burn rate SLO et pourquoi un seuil global de taux d'erreur rate des incidents. ([S2](observability.md#alert-fires-after-users-notice))
- [ ] Je sais expliquer la cardinalité des labels et pourquoi les IDs ne vont jamais dans les labels de métriques. ([S3](observability.md#prometheus-oom-label-cardinality))
- [ ] Je sais expliquer la coordinated omission et les modèles de charge ouvert vs fermé. ([Observabilité S7](observability.md#load-test-green-prod-falls-over))
- [ ] Je sais trouver le vrai goulot quand ajouter des pods n'augmente pas le débit. ([Observabilité S8](observability.md#throughput-plateaus-cpu-idle))

### Kotlin

- [ ] Je sais expliquer pourquoi `@Transactional` exige le plugin `kotlin-spring`. ([S3](kotlin.md#transactional-ignored-final-class))
- [ ] Je sais expliquer pourquoi une entité JPA ne doit pas être une `data class`. ([S4](kotlin.md#data-class-entity-equals-breaks))
- [ ] Je sais expliquer pourquoi `runBlocking` n'a rien à faire sur un thread de requête. ([S5](kotlin.md#runblocking-in-request-thread))

### Cache & Redis

- [ ] Je sais choisir une `maxmemory-policy` pour un cache et pour un datastore, et expliquer le piège de `noeviction`. ([Q3](caching-redis.md#ttl-eviction-maxmemory-policy))
- [ ] Je sais citer trois défenses contre un cache stampede. ([Q5](caching-redis.md#cache-stampede-prevent))
- [ ] Je sais expliquer pourquoi `@CacheEvict` dans une transaction peut laisser une valeur périmée. ([S1](caching-redis.md#stale-price-after-update))
- [ ] Je sais expliquer pourquoi un verrou Redis convient pour l'efficacité mais pas pour la correction. ([Q9](caching-redis.md#redis-lock-redlock-debate))
- [ ] Je sais expliquer pourquoi `KEYS *` bloque tous les clients. ([S3](caching-redis.md#redis-blocked-keys-command))

### Elasticsearch & OpenSearch

- [ ] Je sais expliquer pourquoi une requête `term` sur un champ `text` ne trouve rien. ([Q3](elasticsearch-opensearch.md#text-keyword-analyzer))
- [ ] Je sais expliquer la différence entre `refresh` et `flush`, et pourquoi une écriture est durable avant d'être cherchable. ([Q6](elasticsearch-opensearch.md#refresh-flush-translog))
- [ ] Je sais changer le type d'un champ sans interruption grâce à un alias. ([Q13](elasticsearch-opensearch.md#reindex-zero-downtime-alias))
- [ ] Je sais garder un index synchronisé avec une base quand les événements arrivent dans le désordre. ([Q20](elasticsearch-opensearch.md#sync-index-with-database))
- [ ] Je sais trouver pourquoi un cluster est rouge et dire ce que je lance en premier. ([S1](elasticsearch-opensearch.md#red-cluster-unassigned-shards))

### System design

- [ ] Je sais expliquer les étapes d'un entretien de system design et comment je répartis les 45 minutes. ([Q3](system-design.md#steps-follow-system-design-interview))
- [ ] Je sais expliquer le théorème CAP avec un exemple concret. ([Q37](system-design.md#cap-theorem-concrete-distributed-system))
- [ ] Je sais expliquer comment choisir une shard key, et ce que coûte un mauvais choix. ([Q40](system-design.md#database-shard-key-happens-bad))
- [ ] Je sais expliquer les stratégies d'écriture/invalidation de cache et leurs compromis. ([Q27](system-design.md#cache-aside-write-write-behind))
- [ ] Je sais expliquer une estimation de capacité « back-of-envelope » au tableau. ([Q9](system-design.md#back-envelope-numbers-know-heart))
- [ ] Je sais expliquer concevoir un rate limiter distribué. ([Q79](system-design.md#design-rate-limiter-distributed-system))
- [ ] Je sais expliquer ce qui se passe entre la saisie d'une URL et l'affichage de la page. ([Q5](system-design.md#request-journey-dns-ip))
- [ ] Je sais expliquer les « neuf » de disponibilité, SLA/SLO et comment supprimer un point de défaillance unique. ([Q10](system-design.md#availability-nines-sla-slo))
- [ ] Je sais expliquer les types de réplication, les modèles de cohérence et les quorums. ([Q36](system-design.md#consistency-models-quorum))
- [ ] Je sais expliquer file vs publication/abonnement et les garanties de livraison. ([Q46](system-design.md#queue-vs-pubsub-delivery-guarantees))

### Dev assisté par IA

- [ ] Je sais expliquer la boucle agentique et ce que pilote `stop_reason`. ([Q6](claude-code.md#basic-agentic-loop-stop-reason))
- [ ] Je sais expliquer prompt engineering vs context engineering. ([Q3](claude-code.md#prompt-engineering-context-engineering-distinction))
- [ ] Je sais expliquer comment l'injection de prompt est neutralisée structurellement, pas par « ignore les instructions injectées ». ([Q40](claude-code.md#prompt-injection-defeated-structurally-doesn))
- [ ] Je sais expliquer pourquoi les hooks valent mieux que des instructions de prompt pour les règles strictes. ([Q18](claude-code.md#hooks-better-place-hard-rules))
- [ ] Je sais expliquer comment évaluer une fonctionnalité LLM au-delà de « ça avait l'air de marcher ». ([Q45](claude-code.md#evaluate-llm-powered-application-quality))

## Plan sur 3 jours avec durées

À utiliser quand tu as trois jours, pas trois semaines. Chaque bloc est un minuteur : arrête-toi quand il sonne.

| Jour | Bloc | Durée | À faire |
|------|------|-------|---------|
| 1 | Échauffement | 30 min | Relire les cheat-sheets Java, Spring et SQL ; repérer les points faibles |
| 1 | Quiz oral | 90 min | Répondre à voix haute aux quiz Java, Spring, Persistance (2–3 min chacun), te noter |
| 1 | Live coding | 60 min | Deux problèmes chronométrés : un hachage/two-pointer ([Q7](coding/arrays-strings-hashing.md#hash-map-turn-o-n2), [Q18](coding/two-pointers-windows.md#two-pointer-sliding-window-patterns)), un de conception ([Q52](coding/design-concurrency.md#implement-lru-cache-o-1)) |
| 2 | Conception | 90 min | Un system design complet en 45 min ([Q3](system-design.md#steps-follow-system-design-interview)), puis comparaison avec la réponse |
| 2 | Plateforme | 60 min | Quiz DevOps/K8s, sécurité et tests à voix haute |
| 3 | Entretien blanc | 60 min | Passage complet avec un ami ou un enregistrement : 2 techniques, 1 coding, 1 system design, tes questions |
| 3 | Points faibles | 60 min | Relire seulement les points notés sous 2 |
| 3 | Stop | repos | Vérifier la logistique, dormir tôt |

## Comment te noter

Réponds à chaque point à voix haute en 2–3 minutes, puis note-toi : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège. Relis la question liée pour tout ce qui est sous 2, et retente après deux semaines.
