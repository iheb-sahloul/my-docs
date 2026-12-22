# Préparation d'entretien — Full Stack Java / React (Senior)

## Modules

| # | Module                                                         | Focus                                                                 |
|---|----------------------------------------------------------------|-----------------------------------------------------------------------|
| 1 | [`Java Core & JVM`](java-core-jvm.md)                       | records, sealed, virtual threads, concurrence, GC                     |
| 2 | [`Design Patterns`](design-patterns.md)                     | Principes, tous les patterns GoF, applicatifs, concurrence et distribués, quand (ne pas) les utiliser |
| 3 | [`Persistance & SQL`](persistence-sql-postgres.md)          | SQL de zéro, vues, procédures, internes PG, index, ORM            |
| 4 | [`Spring & Architecture`](spring-architecture.md)           | Parcours Spring : Boot, web, JDBC/JPA/MyBatis, sécurité, tests, batch, cloud, hexagonal|
| 5 | [`Conception d'API REST`](rest-api.md) | Bases HTTP, ressources et codes de statut, données, Spring, erreurs, pagination, idempotence, cache, sécurité, asynchrone et webhooks, tests, évolution, production |
| 6 | [`Sécurité`](security.md) | OAuth2/OIDC, JWT, Spring Security, injection/XSS/CSRF/IDOR/SSRF, supply chain |
| 7 | [`React & TypeScript`](react-typescript.md)                 | Web, JS, TS, React, Next.js, sécurité, tests                                        |
| 8 | [`Angular & TypeScript`](angular-typescript.md) | TS, composants, signals, DI, routage, formulaires, RxJS, performance, tests |
| 9 | [`Cache & Redis`](caching-redis.md) | Structures de données Redis, éviction, stampede, pièges de Spring Cache, verrous, Cluster |
| 10 | [`Messaging`](messaging-rabbitmq-kafka.md)                  | RabbitMQ vs Kafka, idempotence, sagas                                 |
| 11 | [`Elasticsearch & OpenSearch`](elasticsearch-opensearch.md) | Lucene, mappings, shards, pertinence, exploitation de cluster, labs Elastic Certified Engineer |
| 12 | [`Full Stack & DevOps`](fullstack-devops-k8s.md)            | Linux, réseau, Git, Docker, CI/CD, K8s, Terraform |
| 13 | [`Cloud (AWS)`](cloud-aws.md) | IAM, VPC, ECS/EKS/Lambda, données & messaging managés, hébergement SPA, HA, coûts |
| 14 | [`Observabilité & performance`](observability.md) | RED/USE, percentiles, corrélation, cardinalité, alertes SLO, k6/Gatling, coordinated omission, capacité |
| 15 | [`System Design`](system-design.md)                       | Méthode, bases réseau, estimation, disponibilité, stockage, passage à l'échelle, systèmes distribués, exercices, glossaire |
| 16 | [`Kotlin`](kotlin.md) | Null safety, classes sealed/value, coroutines, plugins Spring + JPA, interop Java |
| 17 | [`Ingénierie IA & Claude Code`](claude-code.md)        | Bases LLM, Claude Code de la 1re session aux plugins, spec-driven, RAG, sécurité |
| 18 | [`Live coding`](coding/index.md) | Méthode, Big-O, patterns clés (hachage, fenêtres, BFS/DFS, tas, DP), pièges Java, take-homes |
| ✓ | [`Entretien blanc`](mock-interview.md)                      | Checklist de préparation pour la veille                               |

Les liens sélectionnés par sujet se trouvent dans **Ressources › [Pour aller plus loin](../resources/further-reading.md)**.

## Planning de révision suggéré (J-7)

| Jour | Matin                          | Après-midi                    |
|------|--------------------------------|-------------------------------|
| J-7  | Module 1 (Java Core)           | Module 4 (Spring)             |
| J-6  | Module 3 (SQL/Persistance)     | Module 4 : tests (partie 5) + révision Module 1 |
| J-5  | Module 10 (Messaging) | Module 7 (React) |
| J-4  | Modules 12 + 13 (DevOps/K8s, Cloud) | Module 6 (Sécurité) + révision Modules 3, 7 + 10 |
| J-3  | Module 15 (System Design) | Module 17 (Ingénierie IA) |
| J-2  | Module 2 (Design Patterns) + cheat-sheets | Module 18 (Live coding, 2 problèmes chronométrés) + mock interview (à voix haute) |
| J-1  | Points faibles identifiés      | Repos + relecture légère      |

## Légende de difficulté

- 🟢 **Fondamentaux** — attendus de tout développeur confirmé.
- 🟡 **Pièges seniors** — ce qui distingue un senior.
- 🔴 **Expert / Ouvert** — architecture, arbitrages, questions ouvertes.

## Structure d'un module

| Section                  | Contenu                                        |
|--------------------------|------------------------------------------------|
| 🟢 Fondamentaux          | attendus de tout développeur confirmé          |
| 🟡 Pièges seniors        | ce qui distingue un senior                     |
| 🔴 Expert / Ouvert       | architecture et questions ouvertes             |
| 🎯 Scénarios réels       | cas détaillés issus de la production           |
| 🗣️ Questions posées      | questions d'entretiens réels avec courtes réponses types (`R1`, `R2`…) : Java, Spring, SQL, REST, Design Patterns, Cache, Messaging, React, System Design, Cloud, Sécurité, DevOps, Claude Code |
| 🎤 Quiz oral             | dix questions à traiter à voix haute, auto-notées |
| 📌 Cheat-sheet           | Révision rapide la veille                      |

**Elasticsearch & OpenSearch** ajoute une section **🏅 Labs Elastic Certified Engineer** : des tâches pratiques dans le style de l'examen, numérotées comme des scénarios et résolues sur un cluster réel.

## Format des scénarios

Chaque scénario suit le même plan :

1. **Symptômes** — ce que l'on observe concrètement (métriques, erreurs, plaintes).
2. **Diagnostic** — étapes d'investigation, avec l'outil utilisé et l'hypothèse testée.
3. **Résolution** — mitigation immédiate, correction de fond, vérification.
4. **Prévention** — garde-fous durables (test, alerte, règle d'équipe).

### En entretien

Dérouler ce plan à voix haute montre une méthode d'ingénieur plutôt qu'une réponse apprise par cœur. Précisez toujours comment vous vérifiez que le correctif fonctionne.

## Conseils d'entretien

- **Structurez vos réponses** : contexte → options → décision → compromis.
- **Pensez à voix haute.**
- **Donnez des exemples concrets tirés de votre expérience.**
- **Admettez ce que vous ne savez pas**, puis raisonnez.
- **En system design**, clarifiez les exigences (charge, latence, cohérence) avant de dessiner.
- **En coding** ([module 18](coding/index.md)), discutez de la complexité, des cas limites et des tests.

## Checklist finale

Une fois tous les modules parcourus, [`mock-interview.md`](mock-interview.md) est une checklist compacte
d'auto-évaluation pour la veille — parcourez-la et soyez honnête sur les points que vous ne savez pas
encore expliquer de mémoire, avec du code, sur le moment.
