# Observabilité et performance

Comment voir ce que fait un système et à quelle vitesse : télémétrie, percentiles, SLO et alerting, puis tests de charge (k6, Gatling), chasse aux goulots et capacité. L'exercice p95 de bout en bout est la [Full Stack Q61](fullstack-devops-k8s.md#reducing-endpoint-p95-latency-9) ; les règles sont dans [Bonnes pratiques › Observabilité](../best-practices/observability.md).

## 🟢 Fondamentaux

#### Q1. Quelle différence entre monitoring et observabilité ? {#monitoring-observability}
**Réponse :** Le monitoring vérifie des modes de panne connus avec des tableaux de bord et alertes prédéfinis. L'observabilité permet de poser de **nouvelles** questions sur des pannes inconnues à partir de la télémétrie émise (événements riches à forte cardinalité, traces, métriques). En pratique : logs structurés avec contexte, traces entre services et métriques pour les SLI, pour passer d'un symptôme à une cause sans déployer de nouveau code.

#### Q2. Quels sont les trois piliers de l'observabilité, et qu'est-ce que chacun vous apprend réellement ? {#three-pillars-observability-each-one}
Les **Logs** sont des événements discrets et horodatés — ce qui s'est passé précisément, avec du détail (un message
d'erreur, les paramètres d'une requête donnée) — idéaux pour creuser une occurrence précise
quand on sait déjà à peu près où regarder. Les **Metrics** sont des mesures numériques agrégées dans
le temps (débit de requêtes, taux d'erreur, percentiles de latence, usage CPU/mémoire) — idéales pour voir les tendances,
définir des seuils d'alerte et répondre à « le système est-il sain en ce moment » d'un coup d'œil, mais
sans le détail d'un événement particulier. Les **Traces** suivent le chemin d'une requête à travers un
système distribué, en montrant le timing de chaque hop/span — idéales pour répondre à « où, dans cette
chaîne d'appels multi-services, le temps est-il passé, ou où cela a-t-il échoué » pour une requête précise. Les trois
sont complémentaires, pas substituables : les metrics disent que quelque chose ne va pas et à peu près où ; les traces
identifient quel hop précis ; les logs donnent le détail exact de ce qui s'y est passé.

**Exemple :**

```text
métrique (agrégat) : « quelque chose va-t-il mal ? »
http_requests_total{route="/pay",status="500"}  -> error rate 4% since 14:02

trace (une requête) : « où est passé le temps ? »
trace 4bf92f35  POST /pay 2.3s
 ├─ api-gateway           12ms
 ├─ payment-service      2.2s
 │   └─ SELECT orders     2.1s   <-- le span lent

log (un événement) : « que s'est-il passé exactement ? »
{"ts":"14:02:07","level":"error","trace_id":"4bf92f35","msg":"pool timeout after 2000ms"}
```

#### Q3. Que sont les méthodes RED et USE, et sur quelles métriques alertez-vous ? {#red-methods-metrics-alert}
**Réponse :** **RED** pour les services : Rate (débit), Errors, Duration (par endpoint). **USE** pour les ressources : Utilisation, Saturation, Erreurs. Alertez sur les **symptômes ressentis par les utilisateurs** (taux d'erreur, SLI de latence consommant le budget), pas sur chaque cause (CPU 80 %). Les causes vont sur des tableaux de bord pour le diagnostic.

#### Q4. Que disent les latences p50, p95 et p99, et pourquoi la moyenne est-elle trompeuse ? {#p50-p95-p99-latency-average}
**Réponse :** Un percentile répond à « sous quelle latence reste *cette fraction* des requêtes ? ». Le **p50** (médiane) est
la requête typique ; le **p95** signifie qu'une requête sur 20 est plus lente ; le **p99**, une sur 100. La **moyenne**
cache la forme de la distribution : la latence est presque jamais une cloche mais une distribution à longue queue, donc
quelques requêtes à 5 secondes bougent à peine une moyenne de 120 ms tout en ruinant l'expérience d'utilisateurs réels. La
latence de queue compte plus qu'il n'y paraît à cause du *fan-out et de la répétition* : une page qui appelle 10 services
ayant chacun 1 % de queue lente est lente pour environ 10 % des chargements, et un utilisateur qui fait 50 requêtes dans une
session tombera presque sûrement sur une requête p99. Les percentiles pilotent aussi les **SLO** (« 99 % des appels de
réservation sous 500 ms sur 30 jours ») et les **budgets d'erreur** (voir [Observabilité Q14](observability.md#slos-error-budgets-drive-release)). Règles
pratiques : (1) mesurez des **histogrammes côté serveur** (Micrometer `publishPercentileHistogram`, Prometheus
`histogram_quantile`) et ne moyennez jamais des percentiles entre instances : agrégez les buckets, puis calculez le
quantile ; (2) regardez p50, p95 et p99 ensemble : p50 en hausse signifie que tout est plus lent (CPU, algorithme), p50 stable
mais p99 en hausse signifie qu'un sous-ensemble est lent (pauses GC, contention de verrou, cache froid, un réplica
défaillant, une requête lente sur quelques tenants) ; (3) méfiez-vous de l'**omission coordonnée** dans les tests de charge :
si l'outil attend les réponses lentes avant d'envoyer la requête suivante, il sous-estime la queue ; utilisez un injecteur en
modèle ouvert (voir [Spring Q86](spring-architecture.md#load-test-rest-api-gatling)).

**Exemple :**

```text
1000 requêtes : 950 prennent 100 ms, 40 prennent 800 ms, 10 prennent 5 s
moyenne = (950*0,1 + 40*0,8 + 10*5) / 1000 = 0,177 s   <- semble correct
p50  = 100 ms     p95 = 800 ms     p99 = 5 s            <- la réalité
```

```promql
# p95 sur 5 min, agrégé sur tous les pods :
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{uri="/appointments"}[5m])))
```

**Pourquoi c'est un piège :** annoncer « latence moyenne 177 ms » dans un tableau de bord ou en entretien cache la queue
lente, et moyenner des p99 par pod n'a aucun sens mathématique. De plus, les percentiles des requêtes *réussies seulement*
cachent les timeouts jamais terminés : suivez erreurs et latence ensemble.

#### Q5. Que sont les tests de charge, de stress, de pic et d'endurance (soak), et que trouve chacun ? {#load-stress-spike-soak-tests}
**Réponse :** **Charge** : trafic attendu, vérifie le respect du SLO. **Stress** : montée au-delà de la capacité pour trouver le point de rupture et la façon dont le système échoue (proprement ou non). **Pic** : saut brutal, teste l'autoscaling et les files. **Soak** : charge modérée pendant des heures, révèle fuites, épuisement de connexions et dégradation lente. À exécuter sur un environnement proche de la production avec un volume de données réaliste.

#### Q6. Comment écrivez-vous un test de charge avec k6 ou Gatling, et qu'est-ce qui le rend réaliste ? {#write-load-test-k6-gatling}
**Réponse :** Modélisez des **parcours utilisateur** avec temps de réflexion, pas un seul endpoint chaud ; variez les données (pas le même id, qui tape dans les caches) ; montez progressivement ; fixez des **seuils** qui font échouer l'exécution. Utilisez un modèle ouvert (débit d'arrivée fixe) pour les API publiques, fermé (utilisateurs fixes) pour les outils internes.

**Exemple :**

```javascript
export const options = {
  scenarios: { api: { executor: 'constant-arrival-rate', rate: 100, timeUnit: '1s',
                      duration: '5m', preAllocatedVUs: 200 } },
  thresholds: { http_req_failed: ['rate<0.01'], http_req_duration: ['p(95)<300'] },
};
```

## 🟡 Pièges seniors

#### Q7. Comment corrélez-vous logs, métriques et traces entre services ? {#correlate-logs-metrics-traces-across}
**Réponse :** Propagez un **contexte de trace** (W3C `traceparent`) à chaque saut, HTTP et messagerie ; mettez `traceId`/`spanId` dans chaque ligne de log via le MDC pour passer d'une recherche de logs à la trace et inversement. Utilisez les exemplars sur les métriques pour relier un bucket lent à une trace d'exemple. Avec Spring Boot 3, cela vient de Micrometer Tracing avec un pont OpenTelemetry.

**Exemple :**

```text
2026-10-13 10:02:11 INFO  traceId=4bf92f35 spanId=00f067aa  Payment captured id=981
```

#### Q8. Mettez en pratique les trois piliers de l'observabilité — à quoi ressemble concrètement le « bon » pour chacun ? {#put-three-pillars-observability-practice}
**Réponse :** **Structured logging** : émettre les logs sous forme de données structurées (JSON, pas du texte libre) avec
des champs cohérents (un ID de requête/trace, le nom du service, la sévérité) afin qu'ils soient consultables et
corrélables entre services, et pas seulement lisibles par un humain un à un. **Metrics** : la méthode RED
pour les services pilotés par requêtes (Rate, Errors, Duration — par endpoint) et la méthode USE pour
les ressources (Utilization, Saturation, Errors — par CPU/mémoire/disque/file) donnent une checklist structurée et
reproductible de ce qu'il faut instrumenter, plutôt qu'une collection ad hoc de metrics qui
semblaient intéressantes sur le moment. **Distributed tracing** : propager un trace ID à travers
chaque hop (headers HTTP, métadonnées de message pour les hops asynchrones — voir [Messaging](messaging-rabbitmq-kafka.md)) en utilisant un
standard (OpenTelemetry) afin que le chemin complet et le timing d'une requête à travers les services soient
reconstituables, et pas seulement la vue isolée de chaque service.

**Exemple :**

```json
{"ts":"2024-03-11T10:00:00Z","level":"error","service":"orders","traceId":"a1b2c3","msg":"payment failed"}
```

**Pourquoi c'est un piège :** traiter « on a des logs » comme équivalent à « on a de l'observabilité » —
des logs non structurés et intraçables, sans trace ID partagé entre services, vous laissent toujours corréler à la main
des timestamps à travers une douzaine de services pendant un incident, exactement le mode de défaillance de
diagnostic lent que le structured logging plus le tracing existent pour éliminer.

#### Q9. Qu'est-ce que la cardinalité d'une métrique, et comment fait-elle exploser la facture de monitoring ? {#metric-cardinality-blow-up-monitoring}
**Réponse :** Chaque combinaison unique de valeurs de labels est une série temporelle distincte. Des labels comme `userId`, `orderId`, une URL complète ou un message d'exception multiplient les séries par millions, avec pression mémoire et coût. Gardez des labels bornés (gabarit d'endpoint, classe de statut, région) ; mettez le détail à forte cardinalité dans les logs et traces.

#### Q10. Échantillonnage de traces head-based vs tail-based : comment choisir ? {#head-based-tail-based-trace}
**Réponse :** Le head-based décide au début (par ex. 5 % des requêtes) : peu coûteux et simple mais peut perdre les traces intéressantes. Le tail-based décide après la fin de la trace dans un collecteur, en gardant toutes les erreurs et requêtes lentes plus un échantillon du reste : plus utile mais exige du buffering et plus de mémoire. Gardez toujours les traces en erreur ou à forte latence.

#### Q11. Qu'est-ce que la coordinated omission, et pourquoi certains tests de charge affichent-ils des latences trop belles ? {#coordinated-omission-some-load-tests}
**Réponse :** Un outil en boucle fermée qui attend chaque réponse avant d'envoyer la suivante masque les blocages : pendant un gel de 5 s il n'envoie rien, donc la période lente est sous-comptée et le p99 paraît bon. Utilisez un modèle ouvert à débit d'arrivée fixe, ou un outil qui corrige (wrk2, HdrHistogram, executors arrival-rate de k6), et rapportez toujours p95/p99/max, jamais la seule moyenne.

#### Q12. Comment trouvez-vous le goulot quand le débit ne progresse plus ? {#find-bottleneck-throughput-stops-growing}
**Réponse :** Appliquez la **méthode USE** par ressource (Utilisation, Saturation, Erreurs) : CPU, mémoire, disque, réseau, puis ressources logicielles comme pools de connexions, pools de threads et verrous. Cherchez celle qui sature : un pool à 100 % avec une file d'attente croissante, un cœur CPU saturé, des pauses GC, ou une base à sa limite de connexions. Confirmez avec un profileur ou des traces, changez une chose, retestez.

#### Q13. Quel lien entre la loi de Little, le pool de connexions et la capacité ? {#little-law-connection-pool-relate}
**Réponse :** Loi de Little : concurrence = débit × latence. À 200 req/s avec 100 ms de latence, il faut environ 20 requêtes en vol. Un pool BD de 10 vous plafonne alors vers 100 req/s quel que soit le CPU. Dimensionnez les pools avec cette arithmétique, et rappelez-vous que plus de threads que la base ne peut servir allonge seulement les files.

## 🔴 Expert / Ouvert

#### Q14. Comment les SLOs et les error budgets peuvent-ils piloter les décisions de release, et que faire quand le budget est épuisé ? {#slos-error-budgets-drive-release}
Un **SLI** est un indicateur mesuré de la qualité visible par l'utilisateur (la fraction de requêtes qui réussissent et se terminent en moins de 300 ms), un
**SLO** est la cible associée sur une fenêtre (99,9 % sur 30 jours), et l'**error budget** est la défaillance autorisée restante
(0,1 % ≈ 43 minutes d'indisponibilité totale par mois). Le budget transforme le débat « livrer plus vite » vs « être plus fiable » en une règle partagée et fondée sur les données :
tant qu'il reste du budget, les équipes peuvent prendre des risques — déployer souvent, mener des expériences, faire des migrations ; quand il brûle trop vite, les releases de
fonctionnalités ralentissent et l'effort d'ingénierie se déplace vers le travail de fiabilité jusqu'à sa récupération. Pour le rendre opérationnel : définir les SLIs du point de vue de l'utilisateur (pas du CPU),
alerter sur le **burn rate** avec plusieurs fenêtres (un burn rapide déclenche une page immédiate, un burn lent ouvre un ticket) plutôt que sur des seuils bruts
qui oscillent ([Full Stack S22](fullstack-devops-k8s.md#call-phone-rings-dozens-times)), et laisser le pipeline de déploiement consulter le budget — la progressive delivery arrête un canary qui consomme trop vite du budget
([Full Stack Q50](fullstack-devops-k8s.md#compare-blue-green-canary-rolling)). Convenez au préalable de la **politique** en cas d'épuisement (geler les releases non critiques, prioriser les action items du postmortem) et faites-la signer par la direction produit
et ingénierie, sinon elle reste sans mordant. Pièges : un SLO à 99,99 % dont personne n'a besoin (chaque neuf supplémentaire coûte de façon disproportionnée
plus cher), des SLOs sur des composants internes que aucun utilisateur ne remarque, des budgets jamais appliqués, et une mesure côté serveur qui ignore ce que
vit le client. Une bonne réponse note aussi qu'un service *trop* fiable (un budget jamais entamé) est un signal pour livrer plus vite ou assouplir le SLO.

**Exemple :**

```text
SLO: 99.9% des requêtes réussissent en < 300 ms sur 30 jours
Error budget = 0,1 % de 30 j = 43,2 min (ou 1 requête sur 1 000)

Burn rate = taux d'erreur réel / taux d'erreur autorisé
taux d'erreur 1,44 % => burn 14,4x => 2 % du budget consommé par heure => page
taux d'erreur 0,1 %  => burn 1x    => le budget dure exactement 30 jours => ticket au plus
Budget épuisé -> gel des releases non critiques jusqu'à récupération
```

Définissez un SLI (par ex. part des requêtes sous 300 ms et hors 5xx) et un SLO (99,9 % sur 30 jours), ce qui donne un budget d'erreur. Alertez sur le **burn rate** : une fenêtre rapide (par ex. 14× sur 1 h) déclenche une page immédiate, une fenêtre lente (par ex. 2× sur 6 h) ouvre un ticket. Cela réduit le bruit des à-coups courts tout en attrapant les fuites lentes.

#### Q15. Concevez de zéro la stack d'observabilité d'une nouvelle plateforme de microservices. {#design-observability-stack-new-microservices}
Standardisez l'instrumentation *avant* que les services ne se multiplient — adoptez OpenTelemetry comme standard
commun à tous les services pour les traces et les metrics dès le premier jour (rétrofiter un tracing cohérent
sur un parc déjà fragmenté et important coûte bien plus cher que de partir cohérent), avec
chaque service propageant le contexte de trace à travers les frontières synchrones (headers HTTP) et asynchrones
(métadonnées de message, [Messaging](messaging-rabbitmq-kafka.md)). Un structured logging (Q8) expédié vers un
agrégateur central (plutôt que des logs de chaque service vivant uniquement sur son propre host/pod, inaccessibles une fois
ce pod disparu) avec un schéma cohérent incluant le trace ID, de sorte qu'une trace précise puisse être
recoupée directement avec ses lignes de log correspondantes dans chaque service traversé. Des metrics
suivant RED/USE (Q8) collectées centralement (Prometheus ou équivalent) avec des dashboards construits autour de
véritables service-level objectives (SLOs) plutôt qu'un mur brut de toutes les metrics disponibles, et
un alerting lié à ces SLOs (basé sur les symptômes : « le budget d'erreurs/de latence est en train de brûler »,
détecté à partir de l'impact côté utilisateur) plutôt que des alertes purement basées sur les causes (une metric
interne précise franchissant un seuil qui peut ou non avoir un impact utilisateur réel) — l'alerting
basé sur les symptômes passe bien mieux à l'échelle quand le nombre de services croît, puisqu'il n'exige pas d'anticiper
et d'alerter individuellement sur chaque mode de défaillance interne possible. La décision précoce au plus fort levier
est le standard de tracing et la discipline de propagation, puisque tous les autres piliers
gagnent énormément en valeur dès que les traces permettent de recouper logs et metrics avec le chemin réel
d'une requête précise.

**Exemple :**

```yaml
# OpenTelemetry Collector : un seul pipeline, chaque service parle OTLP
receivers:
  otlp: { protocols: { grpc: {}, http: {} } }
exporters:
  otlp/tempo: { endpoint: tempo:4317 }                      # traces
  prometheusremotewrite: { endpoint: http://mimir/api/v1/push }   # metrics
  loki: { endpoint: http://loki:3100/loki/api/v1/push }     # logs (avec trace_id)
service:
  pipelines:
    traces:  { receivers: [otlp], exporters: [otlp/tempo] }
    metrics: { receivers: [otlp], exporters: [prometheusremotewrite] }
    logs:    { receivers: [otlp], exporters: [loki] }
```

#### Q16. Comment intégrer des contrôles de performance en CI/CD sans résultats instables ? {#put-performance-checks-ci-cd}
**Réponse :** Lancez une petite charge de fumée fixe à chaque merge sur un environnement stable et comparez à une référence avec tolérance (par ex. p95 à ±15 %) ; lancez soak/stress longs la nuit. Échouez sur les seuils de SLO, conservez les résultats dans le temps et isolez les voisins bruyants (runners dédiés). Traitez une régression comme un test en échec : bissectez jusqu'au commit.

## 🎯 Scénarios réels

### S1. Des clients signalent des erreurs, mais tous les tableaux de bord sont verts {#customers-report-errors-but-all}
- **Symptômes :** Les tickets du support mentionnent des paiements échoués dans une région ; les tableaux de taux d'erreur et de CPU paraissent normaux.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Les moyennes masquent une panne partielle. Découpez le taux d'erreur par région, endpoint et version, puis suivez la trace d'une requête en échec jusqu'à la dépendance fautive.
- **Résolution :** Corrigez ou annulez la cause, puis ajoutez le SLI manquant (taux de succès par région) et une alerte de burn rate dessus.
- **Prévention :** Alertez sur des SLI orientés utilisateur avec des dimensions pertinentes, et lancez des sondes synthétiques par région.

</details>

### S2. Les utilisateurs se plaignent de paiements échoués 40 minutes avant la première alerte {#alert-fires-after-users-notice}
- **Symptômes :** La chronologie du post-mortem montre des tickets support à 14:05 et l'astreinte appelée à 14:45. L'alerte était `error_rate > 5% for 30m` sur toute l'API.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** L'alerte moyenne le checkout (faible volume, critique) avec des endpoints à fort volume en bonne santé : 30 % d'échecs sur le checkout sont dilués sous 5 %. La longue fenêtre `for:` ajoute 30 minutes.
- **Exemple :**

  ```promql
  # burn rate par SLO, fenêtre rapide : 2 % d'un budget de 30 jours en 1h
  sum(rate(http_requests_total{route="/checkout",code=~"5.."}[5m]))
    / sum(rate(http_requests_total{route="/checkout"}[5m])) > 14.4 * 0.001
  ```

- **Résolution :** Définissez un SLO par parcours critique (checkout, login), alertez sur le burn rate multi-fenêtres (rapide 1h/5m + lent 6h/30m) plutôt qu'un seuil global, et ajoutez une sonde synthétique qui fait un vrai checkout chaque minute.
- **Prévention :** Chaque post-mortem note le « temps de détection » et « qui a détecté » ; si ce sont les clients, une action sur l'alerting est obligatoire.

</details>

### S3. Prometheus redémarre en boucle en OOM après une release d'apparence anodine {#prometheus-oom-label-cardinality}
- **Symptômes :** Les dashboards sont vides, la mémoire de Prometheus passe de 6 Go à 40 Go en quelques heures après un déploiement ; `prometheus_tsdb_head_series` passe de 800k à 12M.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Un nouveau label porte une valeur non bornée : `userId`, un chemin brut avec des IDs (`/orders/8812`) ou un message d'exception. Chaque valeur distincte crée une nouvelle série.
- **Exemple :**

  ```promql
  topk(10, count by (__name__)({__name__=~".+"}))
  # puis, pour la métrique en tête :
  count(count by (uri) (http_server_requests_seconds_count))
  ```

- **Résolution :** Supprimez ou réécrivez le label fautif au scrape (`metric_relabel_configs` avec `labeldrop`), annulez ou corrigez l'instrumentation pour utiliser le template de route (`/orders/{id}`), puis redémarrez Prometheus sans les séries fautives.
- **Prévention :** Règle de revue : un label a un ensemble de valeurs borné ; les IDs vont dans les logs et les traces, pas dans les métriques. Ajoutez un `sample_limit` par job de scrape et une alerte sur la croissance des séries.

</details>

### S4. Les traces s'arrêtent au producteur Kafka, et personne ne sait pourquoi certaines commandes prennent 10 minutes de bout en bout {#trace-breaks-at-kafka-hop}
- **Symptômes :** Dans l'outil de tracing, la trace `POST /orders` se termine à `kafka.send` ; côté consommateur apparaissent des centaines de traces racines sans lien avec la requête.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le contexte de trace n'est pas propagé dans les en-têtes du message : soit le producteur n'est pas instrumenté, soit un serializer/wrapper maison perd les en-têtes, soit le consommateur traite dans un pool de threads où le contexte se perd.
- **Exemple :**

  ```text
  en-têtes du record produit : traceparent: 00-4bf92f35...-00f067aa0ba902b7-01
  consommateur : extraire le contexte des en-têtes -> nouveau span lié (ou enfant)
  ```

- **Résolution :** Utilisez l'instrumentation OpenTelemetry Kafka (ou l'observation Spring Kafka) des deux côtés pour que `traceparent` voyage dans les en-têtes, propagez le contexte dans les threads d'exécuteur, et mesurez le temps en file (consommation − production) comme attribut/métrique.
- **Prévention :** Un test de contrat qui vérifie la présence de `traceparent` sur les messages produits, et un dashboard de latence de bout en bout séparant « en file » et « traitement ».

</details>

### S5. La facture de logs triple en un mois et la recherche devient trop lente pour servir pendant les incidents {#log-bill-explodes-debug-left-on}
- **Symptômes :** L'ingestion passe de 200 Go/jour à 1,5 To/jour ; l'essentiel est constitué de lignes `DEBUG` d'un seul service et de corps de requêtes/réponses complets.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Regroupez l'ingestion par service et par niveau. Causes typiques : un niveau `DEBUG` activé pour un incident et jamais remis, des payloads loggés dans une boucle, ou une boucle de retry qui logge une stack trace par tentative.
- **Résolution :** Remettez le niveau (l'`/actuator/loggers` de Spring Boot permet de le changer à chaud sans redéploiement, dans les deux sens), arrêtez de logger les corps (aussi un risque RGPD), une ligne par échec plutôt que par tentative, et une rétention par index (ex. 7 jours pour le debug, 30 pour l'audit).
- **Prévention :** Niveau `INFO` par défaut vérifié en revue de config, niveaux debug temporaires avec date d'expiration, quotas/alertes d'ingestion par service et échantillonnage des logs de succès à fort volume.

</details>

### S6. Le p99 est bon à 50 % de charge mais explose à 8 s vers 80 % de CPU {#p99-fine-50-load-but}
- **Symptômes :** La latence médiane est stable, la queue de distribution explose quand la charge monte et les erreurs arrivent par rafales.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Mise en file : près de la saturation, le temps d'attente croît de façon non linéaire. Vérifiez attente des pools, pauses GC, thread dumps et retries qui amplifient la charge.
- **Résolution :** Ajoutez de la capacité ou réduisez le travail par requête, bornez files et timeouts, ajoutez du load shedding et des retries plafonnés avec jitter, et déclenchez l'autoscaling vers 60 % plutôt que 90 %.
- **Prévention :** Testez en charge jusqu'au coude de la courbe avant le lancement et alertez sur la saturation (profondeur de file, attente de pool), pas seulement sur le CPU.

</details>

### S7. Le test de charge passait à 3× le trafic prévu, et pourtant la prod tombe le jour du lancement à 1× {#load-test-green-prod-falls-over}
- **Symptômes :** Le rapport k6 montrait un p95 de 120 ms à 3000 req/s. En prod, à 1000 req/s, le p95 est à 4 s et le CPU de la base à 100 %.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Comparez le test à la réalité : 50 utilisateurs de test sur les mêmes 10 produits (tout en cache), un petit jeu de données de staging où chaque index tient en mémoire, pas de think time, un modèle fermé qui ralentit quand le système ralentit (coordinated omission) et aucun job de fond.
- **Exemple :**

  ```javascript
  // modèle ouvert : les arrivées n'attendent pas les réponses lentes
  export const options = { scenarios: { launch: {
    executor: 'constant-arrival-rate', rate: 1000, timeUnit: '1s',
    duration: '15m', preAllocatedVUs: 500 } } };
  ```

- **Résolution :** Scale out / ajoutez l'index manquant pour tenir, puis reconstruisez le test : données anonymisées de taille prod, distribution de clés réaliste (longue traîne, pas 10 produits chauds), modèle ouvert à taux d'arrivée constant, et les mêmes crons actifs pendant le test.
- **Prévention :** Traitez le test de charge comme un produit : revue de son réalisme comme du code, comparaison trimestrielle du mix de trafic avec les access logs de prod, et exécution en CI sur un environnement proche de la prod avant les gros lancements.

</details>

### S8. Le débit plafonne à ~400 req/s quel que soit le nombre de pods, et le CPU reste à 30 % {#throughput-plateaus-cpu-idle}
- **Symptômes :** Passer de 4 à 8 pods ne change pas le débit ; la latence croît linéairement avec la charge ; ni le CPU de l'app ni celui de la base ne sont saturés.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Une ressource partagée et bornée est le goulot : c'est de l'attente, pas du calcul. Cherchez ce qui attend : `hikaricp_connections_pending`, un `max_connections` de la base réparti entre pods, un rate limit en aval, une file à une seule partition, ou un verrou (`pg_stat_activity` avec `wait_event_type = 'Lock'`).
- **Exemple :**

  ```text
  8 pods × pool 10 = 80 connexions, mais RDS max_connections = 100 et une ligne chaude
  UPDATE stock SET qty = qty - 1 WHERE sku = 'BESTSELLER'  -> chaque requête se sérialise sur un verrou de ligne
  ```

- **Résolution :** Corrigez la ressource contendue : supprimez l'update de ligne chaude (table de réservation, compteurs shardés ou décrément asynchrone), dimensionnez les pools d'après le nombre de cœurs de la base, ajoutez un pooler (PgBouncer) si les pods doivent encore scaler.
- **Prévention :** Les tests de charge rapportent les métriques de saturation (attente de pool, attente de verrous, profondeur de file), pas seulement la latence ; appliquez la méthode USE à chaque ressource partagée du chemin de requête.

</details>

### S9. Après une release, le p50 est inchangé mais le p99 a doublé, et le diff semble anodin {#p99-regression-after-release}
- **Symptômes :** Latence médiane identique, p99 de 180 ms à 400 ms ; pas plus d'erreurs ; CPU légèrement plus haut.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Une régression qui ne touche que la queue signifie souvent quelque chose de périodique ou qui alloue beaucoup : comparez les pauses GC (`jvm_gc_pause_seconds`) avant/après, puis profilez avec async-profiler en mode allocation. Coupable fréquent : un nouveau mapping JSON, du logging ou un pipeline `stream()` qui alloue de gros objets temporaires par requête.
- **Exemple :**

  ```bash
  # flame graph d'allocation sur un pod pendant 60 s
  ./asprof -e alloc -d 60 -f /tmp/alloc.html <pid>
  ```

- **Résolution :** Supprimez le point chaud d'allocation (réutiliser l'`ObjectMapper`, ne pas construire de chaînes pour des niveaux de log désactivés, streamer plutôt que matérialiser de grandes listes), ou ajustez heap/GC si le live set a réellement grandi.
- **Prévention :** Une barrière de performance en CI qui compare p99 et taux d'allocation au build précédent sur le même benchmark, avec une tolérance ; profilage continu en prod pour comparer les releases.

</details>

### S10. Chaque jour ouvré à 09:00, la latence explose pendant 10 minutes, puis revient quand l'autoscaling rattrape {#autoscaling-lags-morning-spike}
- **Symptômes :** Le HPA passe de 4 à 16 pods, mais les nouveaux pods mettent 90 s à être prêts et le HPA ne réagit qu'après un CPU haut prolongé ; erreurs et timeouts pendant la montée.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Tracez la chronologie : le trafic monte en 2 minutes ; synchro HPA + délai des métriques ≈ 1 min ; provisionnement de nœud (cluster autoscaler) 2–4 min ; démarrage JVM + warm-up 90 s. La somme dépasse la durée du pic.
- **Résolution :** Pré-scalez selon un planning avant le pic connu (scaler cron KEDA ou changement planifié de `minReplicas`), gardez de la marge (CPU cible 50–60 %), réduisez le temps de démarrage (CDS/AppCDS, init paresseuse, image plus petite) et utilisez une readiness probe qui attend le warm-up.
- **Prévention :** Testez la montée en charge elle-même, pas seulement le régime établi ; mesurez le « temps entre décision de scale et pod prêt » ; revue de capacité avant les événements connus (campagnes, jour de paie).

</details>

## 🎤 Quiz oral

Répondez à chaque question **à voix haute en 2–3 minutes**, sans regarder : contexte → options → décision → compromis. Relisez ensuite la question liée et notez-vous : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège.

1. Q1. Quelle différence entre monitoring et observabilité ?
2. Q3. Que sont les méthodes RED et USE, et sur quelles métriques alertez-vous ?
3. Q4. Que disent les latences p50, p95 et p99, et pourquoi la moyenne est-elle trompeuse ?
4. Q7. Comment corrélez-vous logs, métriques et traces entre services ?
5. Q9. Qu'est-ce que la cardinalité d'une métrique, et comment fait-elle exploser la facture de monitoring ?
6. Q11. Qu'est-ce que la coordinated omission, et pourquoi certains tests de charge affichent-ils des latences trop belles ?
7. Q12. Comment trouvez-vous le goulot quand le débit ne progresse plus ?
8. Q14. Comment les SLOs et les error budgets peuvent-ils piloter les décisions de release, et que faire quand le budget est épuisé ?
9. S1. Des clients signalent des erreurs, mais tous les tableaux de bord sont verts
10. S6. Le p99 est bon à 50 % de charge mais explose à 8 s vers 80 % de CPU

## 📌 Cheat-sheet

- **Monitoring vs observabilité** — pannes connues vs nouvelles questions. *Émettez du contexte riche, pas seulement des compteurs.*
- **RED / USE** — services : débit, erreurs, durée ; ressources : utilisation, saturation, erreurs. *Alertez sur les symptômes.*
- **Corrélation** — `traceparent` à chaque saut et `traceId` dans chaque ligne de log. *Les exemplars relient métriques et traces.*
- **Cardinalité** — labels bornés uniquement. *Jamais `userId` ni URL complète dans les métriques.*
- **Échantillonnage et SLO** — le tail-based garde erreurs/lenteurs ; alertes de burn rate (fenêtres rapide + lente). *Moins de pages, moins d'oublis.*
- **Types de tests** — charge = attendu, stress = au-delà, pic = brutal, soak = long. *Chacun trouve une panne différente.*
- **Réalisme** — parcours, temps de réflexion, données variées, seuils. *Modèle ouvert pour les API publiques.*
- **Percentiles** — rapportez p95/p99/max, jamais la moyenne seule. *Attention à la coordinated omission.*
- **Goulot** — méthode USE par ressource ; concurrence = débit × latence. *Dimensionnez les pools avec ce calcul.*
- **CI** — petite charge fixe par merge vs référence, longs tests la nuit. *Isolez les runners bruyants.*
- **Observabilité** — metrics (est-ce sain, où grosso modo) → traces (quel hop) → logs (détail exact). *Complémentaires, pas substituables.*
- **SLO / error budget** — SLO = objectif de fiabilité ; les SLIs (les mesures) sont pris du point de vue de l'utilisateur ; budget = 1 − SLO. *Prédéfinir ce qui se passe à l'épuisement (ex. gel des releases).*
- **Alerting sur le burn rate** — alerter sur la vitesse de consommation du budget, sur plusieurs fenêtres de temps. *Attrape les burns rapides et lents.* *(avancé)*
- **Fatigue d'alerte** — paginez sur les symptômes visibles par l'utilisateur/le burn SLO, pas sur les causes. *Ajoutez `for:` (attendre avant de déclencher), regroupement et inhibition ; chaque page a besoin d'un propriétaire et d'un runbook.*
