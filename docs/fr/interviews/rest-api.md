# Conception d'API REST

Ce module est organisé comme un **parcours d'apprentissage** : commencez en haut si vous débutez, allez directement à un thème si vous révisez. Chaque thème commence par une analogie en langage courant, puis va de la question de base (🟢) au piège posé aux profils seniors (🟡) et à la question experte / ouverte (🔴). Les règles sont dans [Bonnes pratiques › API REST](../best-practices/rest-api.md).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel, `E` = exercice.

**Exemple fil rouge :** l'API d'une petite boutique en ligne, avec des produits, des commandes et des paiements. Le code serveur est en **Spring Boot** (3 ou plus).

```text
/products        le catalogue
/products/42     un produit
/orders          les commandes du client connecté
/orders/123      une commande
/payments        les mouvements d'argent
```

## 🧭 Parcours

Suivez les thèmes dans cet ordre ; chacun s'appuie sur le précédent.

1. [Qu'est-ce qu'une API et REST](#topic-api-rest) — Q1–Q2
2. [Les bases de HTTP](#topic-http) — Q3–Q4
3. [Ressources et URLs](#topic-resources) — Q5–Q6
4. [Méthodes et mises à jour](#topic-methods) — Q7–Q8
5. [Codes de statut](#topic-status) — Q9
6. [Conception des données échangées](#topic-payloads) — Q10
7. [Construire l'API avec Spring](#topic-spring) — Q11–Q13
8. [Erreurs](#topic-errors) — Q14–Q15
9. [Listes : pagination et filtres](#topic-lists) — Q16–Q17
10. [Réessayer sans danger](#topic-idempotency) — Q18
11. [Performance et limites](#topic-performance) — Q19–Q20
12. [Sécurité](#topic-security) — Q21–Q23
13. [Au-delà du CRUD](#topic-beyond-crud) — Q24–Q27
14. [Contrat et documentation](#topic-contract) — Q28
15. [Tests](#topic-testing) — Q29
16. [Faire évoluer l'API](#topic-evolution) — Q30
17. [En production](#topic-production) — Q31–Q33
18. [Alternatives à REST](#topic-alternatives) — Q34–Q35
19. [Exercice de conception](#topic-design) — Q36

Entraînez-vous ensuite avec les [scénarios réels](#scenarios), les [exercices](#exercises), le [quiz oral](#oral-quiz) et la [cheat-sheet](#cheat-sheet).

## 📘 Les thèmes (débutant → expert)

### 1. Qu'est-ce qu'une API et REST {#topic-api-rest}

**L'image à retenir :** un restaurant. Vous n'entrez pas en cuisine ; vous lisez une carte et commandez auprès d'un serveur. La carte est l'API : elle dit ce que vous pouvez demander et ce que vous recevrez, et elle cache le fonctionnement de la cuisine.

#### Q1. 🟢 Qu'est-ce qu'une API, et qu'est-ce qu'une API REST ? {#what-is-api-rest}
**Réponse :**

- Une **API** (Application Programming Interface) est la liste de ce qu'un programme permet aux autres programmes de lui demander.
- Une **API web** s'appelle à travers le réseau avec **HTTP**, le protocole du web.
- Une **API REST** est une API web organisée autour de **ressources** (des choses qui ont une URL : un produit, une commande). On agit sur elles avec les méthodes HTTP standard, et on échange une **représentation** de la ressource, en général en **JSON**.
- Le **client** demande (un navigateur, une application mobile, un autre service) ; le **serveur** répond.

**Exemple :**

```http
GET /products/42 HTTP/1.1
Host: api.shop.com

HTTP/1.1 200 OK
Content-Type: application/json

{ "id": 42, "name": "Casque de vélo", "price": { "amount": "39.90", "currency": "EUR" } }
```

**Pourquoi c'est un piège :** « du JSON sur HTTP » n'est pas automatiquement du REST. `POST /api {"action": "getProduct", "id": 42}` est un appel de procédure à distance (RPC) : les caches, proxies et outils ne peuvent pas savoir qu'il ne fait que lire.

#### Q2. 🔴 Quelles sont les contraintes REST, et que sont les niveaux de maturité de Richardson et HATEOAS ? {#rest-constraints-richardson-hateoas}
**Réponse :** REST est un style décrit par Roy Fielding, défini par des contraintes :

| Contrainte | En clair |
|---|---|
| Client–serveur | Les deux côtés évoluent séparément |
| **Sans état** (stateless) | Chaque requête contient tout ce qu'il faut pour la traiter ; le serveur ne garde pas la conversation en mémoire |
| Cacheable | Une réponse dit si elle peut être réutilisée |
| Interface uniforme | La même façon de faire partout : URLs, méthodes, codes de statut |
| Système en couches | Un proxy, une gateway ou un CDN peut s'intercaler sans que le client le sache |
| Code à la demande (optionnel) | Le serveur peut envoyer du code à exécuter, par exemple du JavaScript |

Le **modèle de maturité de Richardson** mesure à quel point on utilise HTTP :

- **Niveau 0 :** une URL, une méthode, l'action est dans le corps.
- **Niveau 1 :** plusieurs ressources (`/orders/123`).
- **Niveau 2 :** les bonnes méthodes et les bons codes de statut. **La plupart des bonnes API s'arrêtent là.**
- **Niveau 3 :** **HATEOAS** (Hypermedia As The Engine Of Application State) : les réponses contiennent des liens vers ce qu'on peut faire ensuite.

**Exemple (niveau 3) :**

```json
{
  "id": 123,
  "status": "CREATED",
  "_links": {
    "self":   { "href": "/orders/123" },
    "pay":    { "href": "/payments?orderId=123" },
    "cancel": { "href": "/orders/123/cancellation" }
  }
}
```

**Pourquoi c'est un piège :** « sans état » ne veut pas dire « sans données ». Les commandes sont bien stockées en base. Cela veut dire que le serveur ne garde pas *votre session* en mémoire : n'importe quelle instance peut répondre à la requête suivante.

### 2. Les bases de HTTP {#topic-http}

**L'image à retenir :** envoyer un colis. L'étiquette dit quoi faire et où aller (méthode et URL), les autocollants donnent des informations en plus (en-têtes), et le contenu est à l'intérieur (corps). Vous recevez un reçu avec un résultat (code de statut).

Le [module React & TypeScript](react-typescript.md#topic-web-platform) détaille le côté navigateur.

#### Q3. 🟢 Que contiennent une requête et une réponse HTTP ? {#http-request-response-anatomy}
**Réponse :**

- Une **requête** a une **méthode** (`POST`), une **URL**, des **en-têtes** (paires nom : valeur) et un **corps** optionnel.
- Une **réponse** a un **code de statut** (`201`), des en-têtes et un corps optionnel.
- Le **JSON** est un texte avec des objets `{}`, des tableaux `[]`, des chaînes, des nombres, des booléens et `null`.
- **HTTPS**, c'est HTTP dans une connexion chiffrée.

Une URL se découpe en parties :

```text
https://api.shop.com/orders/123?include=items
└schéma┘└───hôte───┘└──chemin─┘└───query───┘
```

**Exemple :**

```http
POST /orders HTTP/1.1
Host: api.shop.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...

{ "items": [ { "productId": 42, "quantity": 2 } ] }
```

```http
HTTP/1.1 201 Created
Location: /orders/123
Content-Type: application/json

{ "id": 123, "status": "CREATED", "total": { "amount": "79.80", "currency": "EUR" } }
```

Ce qui se passe en chemin :

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as Application Spring
    participant D as Base de données
    C->>G: POST /orders (HTTPS)
    G->>A: transmet la requête
    A->>A: authentifie, valide
    A->>D: INSERT commande
    D-->>A: enregistrée
    A-->>G: 201 Created + Location
    G-->>C: 201 Created + Location
```

Lancez `curl -v https://api.shop.com/products/42` pour tout voir ([DevOps Q8](fullstack-devops-k8s.md#curl-verbose-https-request-steps)).

#### Q4. 🟢 Quels en-têtes comptent pour une API, et qu'est-ce que la négociation de contenu ? {#headers-content-negotiation}
**Réponse :** les en-têtes portent des informations *sur* le message.

| En-tête | Envoyé par | Signification |
|---|---|---|
| `Content-Type` | les deux | Format de **ce** corps |
| `Accept` | client | Format que le client veut recevoir |
| `Authorization` | client | Qui appelle |
| `Location` | serveur | URL de la ressource qui vient d'être créée |
| `Cache-Control`, `ETag` | serveur | Comment la mettre en cache, de quelle version il s'agit |
| `Retry-After` | serveur | Quand réessayer |

La **négociation de contenu** : le client dit ce qu'il préfère (`Accept`, `Accept-Language`, `Accept-Encoding`) et le serveur choisit. S'il ne peut pas le produire : `406 Not Acceptable`. S'il ne sait pas lire le corps envoyé : `415 Unsupported Media Type`.

**Exemple :**

```http
GET /orders/123/invoice
Accept: application/pdf        -> 200, Content-Type: application/pdf

POST /orders
Content-Type: text/xml         -> 415 Unsupported Media Type
```

**Pourquoi c'est un piège :** oublier `Content-Type: application/json` sur un `POST` est une cause très fréquente de `415` avec Spring.

### 3. Ressources et URLs {#topic-resources}

**L'image à retenir :** les dossiers de votre ordinateur. Un chemin nomme une chose (`photos/2024/plage.jpg`) ; ce que vous en faites (ouvrir, supprimer) est une action à part.

#### Q5. 🟢 Comment modélisez-vous les ressources et choisissez-vous méthodes HTTP et codes de statut ? {#model-resources-http-methods-status}
**Réponse :** modélisez des **noms**, pas des actions : `/orders/123`, et non `/getOrder?id=123`. Le verbe, c'est la méthode HTTP.

- Des noms au pluriel pour les collections : `/orders`, puis `/orders/123` pour un élément.
- Imbriquez pour montrer l'appartenance, sur deux niveaux au maximum : `/orders/123/items`.
- Une action qui n'entre pas dans créer/lire/modifier/supprimer (**CRUD**) devient une sous-ressource : `POST /orders/123/cancellation`.
- Renvoyez un code de statut précis ([Q9](#status-code-which-when)), jamais `200` avec une erreur dans le corps.
- Gardez la même forme et les mêmes conventions de nommage sur tous les endpoints.

**Exemple :**

```http
GET    /orders/123            -> 200 OK            (lecture)
POST   /orders                -> 201 Created       Location: /orders/124
PUT    /orders/123            -> 200 OK            (remplacement complet)
PATCH  /orders/123            -> 200 OK            (modification partielle)
DELETE /orders/123            -> 204 No Content
GET    /orders/999            -> 404 Not Found
POST   /orders {"items": []}  -> 422 Unprocessable Content
```

**Pourquoi c'est un piège :** des URLs copiées sur la base (`/tbl_order_lines`) lient les clients à vos tables. Modélisez ce dont le client a besoin.

#### Q6. 🟢 Paramètre de chemin, paramètre de requête ou corps : qu'est-ce qui va où ? {#path-vs-query-parameters}
**Réponse :**

- Le **chemin** identifie *quelle* ressource : `/products/42`.
- La **query** (paramètres après `?`) règle *comment* lire une collection : filtres, tri, page : `/products?category=bike&sort=price`.
- Le **corps** porte les données à créer ou modifier (`POST`, `PUT`, `PATCH`).

**Exemple :**

```java
@GetMapping("/products/{id}")
ProductResponse one(@PathVariable long id) { ... }

@GetMapping("/products")
List<ProductResponse> search(@RequestParam(required = false) String category,
                             @RequestParam(defaultValue = "20") int size) { ... }
```

**Pourquoi c'est un piège :** ne mettez jamais de secret ni de donnée personnelle dans une URL. Les URLs finissent dans les access logs, l'historique du navigateur et les logs des proxies.

### 4. Méthodes et mises à jour {#topic-methods}

**L'image à retenir :** un bouton d'ascenseur. Appuyer cinq fois sur « 3e étage » vous mène quand même au 3e étage (idempotent). Appuyer cinq fois sur « commander une pizza » vous donne cinq pizzas (non idempotent).

#### Q7. 🟢 Que signifient « sûre » et « idempotente » pour les méthodes HTTP ? {#safe-idempotent-methods}
**Réponse :**

- **Sûre** (safe) : la requête ne change rien sur le serveur. Elle ne fait que lire.
- **Idempotente** : l'envoyer une ou plusieurs fois laisse le serveur dans le même état.

| Méthode | Usage | Sûre | Idempotente |
|---|---|---|---|
| `GET` | lire | oui | oui |
| `HEAD` | lire les en-têtes seulement | oui | oui |
| `OPTIONS` | demander ce qui est permis | oui | oui |
| `POST` | créer, ou déclencher une action | non | **non** |
| `PUT` | remplacer (ou créer à une URL connue) | non | oui |
| `PATCH` | modification partielle | non | pas garantie |
| `DELETE` | supprimer | non | oui |

**Exemple :** `DELETE /orders/123` renvoie `204`, puis `404`. La réponse change mais l'état est le même (la commande a disparu) : la méthode reste idempotente.

**Pourquoi c'est un piège :** un `GET` qui modifie des données (`GET /orders/123/cancel`) est déclenché par les aperçus de liens, les robots d'indexation et le préchargement du navigateur.

#### Q8. 🟡 Quelle différence entre `PUT` et `PATCH`, et comment gérer les mises à jour concurrentes ? {#put-patch-handle-concurrent-updates}
**Réponse :** `PUT` remplace toute la ressource (les champs absents sont réinitialisés) ; `PATCH` ne modifie que les champs envoyés (**JSON Merge Patch**, ou **JSON Patch** pour une liste d'opérations). Les deux peuvent perdre une mise à jour quand deux personnes modifient en même temps : renvoyez un `ETag` (une étiquette de version) au `GET`, exigez `If-Match` à l'écriture et répondez `412 Precondition Failed` si la version a changé. C'est du **verrouillage optimiste** en HTTP : aucun verrou n'est posé, les conflits sont détectés.

**Exemple :**

```http
PUT   /products/42   {"name": "Casque"}        -> le prix est maintenant vide
PATCH /products/42   {"name": "Casque"}        -> le prix est conservé
                     Content-Type: application/merge-patch+json
```

```http
GET /products/42          -> 200, ETag: "7"
PUT /products/42
If-Match: "7"             -> 412 Precondition Failed   (quelqu'un a enregistré la version 8)
```

```java
@PutMapping("/products/{id}")
ResponseEntity<ProductResponse> update(@PathVariable long id,
        @RequestHeader("If-Match") String ifMatch, @Valid @RequestBody UpdateProduct body) {
    long expected = Long.parseLong(ifMatch.replace("\"", ""));
    var saved = service.update(id, expected, body);       // lève un 412 si la version a changé
    return ResponseEntity.ok().eTag("\"" + saved.version() + "\"").body(saved);
}
```

**Pourquoi c'est un piège :** ajouter `@Version` en JPA ne suffit pas. Si le service charge la dernière entité puis y applique les données du client, la version correspond toujours. C'est la version **du client** qu'il faut comparer.

### 5. Codes de statut {#topic-status}

**L'image à retenir :** des feux de circulation pour les programmes. 2xx : ça a marché. 4xx : *vous* avez fait une erreur, ne renvoyez pas la même chose. 5xx : *j'ai* échoué, réessayez plus tard.

#### Q9. 🟢 Quel code de statut renvoyer, et quand ? {#status-code-which-when}
**Réponse :**

| Code | Nom | À utiliser quand |
|---|---|---|
| `200` | OK | Une lecture ou modification a réussi |
| `201` | Created | Une ressource a été créée ; ajoutez `Location` |
| `202` | Accepted | Le travail est en file, pas terminé ([Q25](#long-running-operations-202)) |
| `204` | No Content | Succès sans rien à renvoyer |
| `301` / `308` | Moved / Permanent Redirect | L'URL a changé définitivement ; `308` conserve la méthode |
| `304` | Not Modified | La copie en cache du client est toujours valide |
| `400` | Bad Request | La requête est incompréhensible (JSON cassé, mauvais type) |
| `401` | Unauthorized | Non authentifié : qui êtes-vous ? |
| `403` | Forbidden | Authentifié, mais pas autorisé |
| `404` | Not Found | La ressource n'existe pas |
| `405` | Method Not Allowed | L'URL existe, pas avec cette méthode ; ajoutez `Allow` |
| `409` | Conflict | Conflit avec l'état actuel (e-mail déjà utilisé) |
| `412` | Precondition Failed | `If-Match` ne correspond pas |
| `415` | Unsupported Media Type | Format du corps non accepté |
| `422` | Unprocessable Content | Syntaxe valide, mais une règle métier est violée |
| `428` | Precondition Required | `If-Match` est obligatoire et absent |
| `429` | Too Many Requests | Limite de débit atteinte ; ajoutez `Retry-After` |
| `500` | Internal Server Error | Bug inattendu |
| `502` / `503` / `504` | Gateway / Unavailable / Timeout | Voir [R1](#http-500-502-503-504) |

**Exemple :**

```http
POST /orders  {json cassé               -> 400
POST /orders  (sans token)              -> 401
DELETE /products/42  (client normal)    -> 403
POST /users  {e-mail déjà utilisé}      -> 409
POST /orders  {"items": []}             -> 422
```

**Pourquoi c'est un piège :** un `500` pour une saisie invalide réveille l'astreinte pour une erreur du client, et un `200` avec `{"error": ...}` est compté comme un succès par les tableaux de bord et les caches. À noter : par défaut, Spring renvoie `400` (et non `422`) quand `@Valid` échoue ; les deux conviennent si vous restez cohérent.

### 6. Conception des données échangées {#topic-payloads}

**L'image à retenir :** un formulaire papier. Si tout le monde écrit les dates, les montants et les cases vides de la même façon, personne n'a à deviner.

#### Q10. 🟡 Comment concevez-vous le JSON envoyé et reçu ? {#payload-design-conventions}
**Réponse :**

- **Noms :** choisissez un style (`camelCase`) et tenez-vous-y.
- **Dates :** ISO 8601 avec fuseau, en UTC : `2026-03-01T10:15:30Z`.
- **Argent :** une **chaîne** décimale (ou des centimes en entier) plus la devise. Jamais un nombre à virgule flottante.
- **Enums :** des chaînes stables (`"SHIPPED"`), pas des numéros.
- **Identifiants :** chaînes ou entiers, partout pareil. JavaScript perd en précision au-delà de 2⁵³.
- **`null` ou absent :** dans un merge patch, absent signifie « ne pas toucher » et `null` signifie « effacer ».
- **Listes :** emballez-les dans un objet pour pouvoir ajouter des champs plus tard : `{ "items": [], "nextCursor": null }`.

**Exemple :**

```json
// ⛔
{ "date": "03/04/26", "price": 19.989999, "status": 2 }

// ✅
{ "createdAt": "2026-04-03T09:00:00Z",
  "price": { "amount": "19.99", "currency": "EUR" },
  "status": "SHIPPED" }
```

```http
PATCH /customers/42  {}                    -> rien ne change
PATCH /customers/42  {"phone": null}       -> le téléphone est effacé
```

**Pourquoi c'est un piège :** un record Java ordinaire ne distingue pas « absent » de `null` : les deux arrivent en `null`. Pour les mises à jour partielles, utilisez `JsonNullable` ou lisez l'arbre JSON.

### 7. Construire l'API avec Spring {#topic-spring}

**L'image à retenir :** un guichet. L'agent (controller) prend la demande et vérifie le formulaire ; le bureau à l'arrière (service) fait le travail ; le client ne voit que le reçu (DTO), jamais les dossiers internes (entités).

#### Q11. 🟢 Comment écrit-on un controller REST avec Spring Boot ? {#spring-rest-controller}
**Réponse :** `@RestController` marque une classe dont les méthodes renvoient des données (transformées en JSON par Jackson). Le controller ne fait que traduire HTTP ↔ Java ; les règles métier vont dans un service.

**Exemple :**

```java
@RestController
@RequestMapping("/orders")
class OrderController {
    private final OrderService service;
    OrderController(OrderService service) { this.service = service; }

    @GetMapping("/{id}")
    OrderResponse get(@PathVariable long id) { return service.get(id); }

    @PostMapping
    ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrder body) {
        var order = service.create(body);
        return ResponseEntity.created(URI.create("/orders/" + order.id())).body(order);  // 201
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    void delete(@PathVariable long id) { service.delete(id); }
}
```

Pour aller plus loin : [`@Controller` ou `@RestController`](spring-architecture.md#controller-vs-restcontroller), [le mapping des requêtes](spring-architecture.md#request-mapping-params-responseentity).

#### Q12. 🟢 Pourquoi renvoyer un DTO et pas l'entité JPA ? {#dto-not-entity}
**Réponse :** un **DTO** (Data Transfer Object) est une classe qui décrit seulement ce qui circule sur le réseau. L'**entité** décrit la table en base. Renvoyer l'entité :

- transforme un renommage de colonne en changement cassant de l'API ;
- peut divulguer des champs internes (`passwordHash`, `costPrice`) ;
- provoque des erreurs de lazy loading ou des boucles sans fin à la sérialisation JSON ;
- en entrée, permet au client de modifier des champs interdits (**mass assignment**).

**Exemple :**

```java
record OrderResponse(long id, String status, BigDecimal total, Instant createdAt) {
    static OrderResponse from(Order o) {
        return new OrderResponse(o.getId(), o.getStatus().name(), o.getTotal(), o.getCreatedAt());
    }
}
```

Pour aller plus loin : [Spring Q28](spring-architecture.md#dto-vs-entity-mapping).

#### Q13. 🟢 Comment valider ce que le client envoie ? {#validate-request-input}
**Réponse :** ne faites jamais confiance à l'entrée, même venant de votre propre frontend. Vérifiez par couches :

1. Le **format**, avec les annotations Bean Validation sur le DTO d'entrée et `@Valid` dans le controller.
2. Les **règles métier** dans le service (le produit est-il en stock ?).
3. Les **contraintes en base** comme dernier filet (`UNIQUE`, `NOT NULL`).

Renvoyez **toutes** les erreurs de champs en une fois.

**Exemple :**

```java
record CreateOrder(@NotEmpty List<@Valid Line> items, @Email String contactEmail) {}
record Line(@NotNull Long productId, @Min(1) @Max(100) int quantity) {}
```

```http
POST /orders {"items":[{"productId":42,"quantity":0}], "contactEmail":"abc"}  -> 400
```

**Pourquoi c'est un piège :** sans `@Valid` sur l'élément imbriqué, les règles de `Line` sont ignorées sans rien dire ([Spring Q30](spring-architecture.md#doesn-valid-automatically-validate-nested)).

### 8. Erreurs {#topic-errors}

**L'image à retenir :** un bon message d'erreur au guichet : « il manque la date sur votre formulaire », pas un haussement d'épaules, ni une visite des bureaux internes.

#### Q14. 🟡 Quel format d'erreur renvoyez-vous, et que ne faut-il jamais divulguer ? {#error-format-return-never-leak}
**Réponse :** utilisez un format unique, idéalement **RFC 9457 Problem Details** (`application/problem+json`) : `type`, `title`, `status`, `detail`, plus vos propres champs comme `errors[]`. Ne divulguez jamais stack traces, SQL, noms de classes ni l'existence d'un utilisateur. Journalisez les détails côté serveur avec un **identifiant de corrélation** (un id unique par requête) et renvoyez cet id pour que le support retrouve la cause.

**Exemple :**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.shop.com/problems/validation",
  "title": "Validation échouée",
  "status": 400,
  "errors": [ { "field": "items[0].quantity", "message": "doit valoir au moins 1" } ],
  "traceId": "8f1c2a"
}
```

#### Q15. 🟢 Comment gérer les exceptions à un seul endroit ? {#global-exception-handling}
**Réponse :** placez une classe `@RestControllerAdvice` à côté des controllers. Elle transforme les exceptions en réponses, si bien que les controllers ne contiennent aucun `try/catch`. En héritant de `ResponseEntityExceptionHandler`, les erreurs propres à Spring (`405`, `415`, JSON cassé) sortent aussi en Problem Details.

**Exemple :**

```java
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        log.error("Erreur inattendue", ex);                    // le détail reste dans les logs
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "Une erreur est survenue");
    }
}
```

**Pourquoi c'est un piège :** un attrape-tout sur `Exception` peut avaler l'`AccessDeniedException` de Spring Security levée par `@PreAuthorize` et transformer un `403` en `500`. Relancez-la ou traitez-la explicitement. Pour aller plus loin : [Spring Q31](spring-architecture.md#handle-exceptions-globally-spring-boot).

### 9. Listes : pagination et filtres {#topic-lists}

**L'image à retenir :** un gros livre. Vous ne le photocopiez pas en entier ; vous lisez une page et gardez un marque-page.

#### Q16. 🟡 Pagination offset ou keyset (curseur) : comment choisir ? {#offset-keyset-cursor-pagination}
**Réponse :** **paginer**, c'est renvoyer une liste par tranches. Tout endpoint de liste en a besoin, avec une taille par défaut et une taille maximale.

- L'**offset** (`?page=3&size=20`, `LIMIT/OFFSET`) est simple et permet de sauter à la page N. Mais le coût croît avec l'offset (la base lit et jette les lignes sautées) et les lignes se décalent aux insertions, ce qui cause des doublons ou des trous.
- Le **keyset**, ou **curseur** (`?after=…`), demande « les lignes après la dernière que j'ai vue ». Il reste rapide avec un index et stable, mais ne saute pas à une page arbitraire.

Avec le keyset, ajoutez toujours une colonne unique de départage (`id`), renvoyez un `nextCursor` **opaque** (le client le renvoie sans l'interpréter) et plafonnez `limit`.

**Exemple :**

```sql
-- offset : lit 1 000 020 lignes pour en renvoyer 20
SELECT * FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 1000000;

-- keyset : saute directement au bon endroit grâce à l'index
SELECT * FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC LIMIT 20;
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: GET /orders?limit=20
    A-->>C: 20 commandes + nextCursor "abc"
    C->>A: GET /orders?limit=20&cursor=abc
    A-->>C: 20 commandes + nextCursor "def"
    C->>A: GET /orders?limit=20&cursor=def
    A-->>C: 7 commandes + nextCursor null (fin)
```

#### Q17. 🟢 Comment proposer filtres, tri et choix des champs ? {#filtering-sorting-fields}
**Réponse :** avec des paramètres de requête, en n'acceptant qu'une **liste blanche** (une liste fixe de valeurs autorisées).

- Filtre : `?status=PAID&createdAfter=2026-01-01`
- Tri : `?sort=createdAt,desc`
- Choix des champs (seulement si les clients en ont besoin) : `?fields=id,total`
- Plafonnez la taille de page.

**Exemple :**

```java
private static final Set<String> SORTABLE = Set.of("createdAt", "total");

@GetMapping
List<OrderResponse> list(@RequestParam(required = false) OrderStatus status, Pageable pageable) {
    if (!pageable.getSort().stream().allMatch(o -> SORTABLE.contains(o.getProperty())))
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Champ de tri non supporté");
    return service.list(status, pageable);
}
```

```properties
spring.data.web.pageable.max-page-size=100
```

**Pourquoi c'est un piège :** passer `sort` tel quel à la base permet à un appelant de trier sur des colonnes non indexées ou secrètes (`sort=passwordHash`).

### 10. Réessayer sans danger {#topic-idempotency}

**L'image à retenir :** vous envoyez « merci de payer cette facture » et n'avez aucune réponse. Est-elle arrivée ? Un numéro de référence sur la facture permet de la renvoyer sans payer deux fois.

#### Q18. 🟡 Que signifie l'idempotence pour une API REST, et pourquoi `POST` nécessite-t-il un traitement spécial ? {#idempotency-rest-api-post-need}
**Réponse :** `GET`, `PUT` et `DELETE` sont idempotents par définition ([Q7](#safe-idempotent-methods)) ; `POST` ne l'est pas. Si le réseau coupe après que le serveur a traité un `POST`, le client ne peut pas le savoir, réessaie et crée un doublon.

La solution est une **clé d'idempotence** : le client génère un UUID une fois par opération logique, l'envoie dans un en-tête et renvoie **la même** clé à chaque nouvel essai. Le serveur stocke la clé avec le résultat. Une clé déjà connue renvoie le résultat stocké au lieu de refaire le travail. La même idée protège les consommateurs de messages ([Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system), [Messaging Q14](messaging-rabbitmq-kafka.md#common-idempotency-strategies-message-consumer)).

**Exemple :**

```http
POST /payments
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7

{ "orderId": 123, "amount": "79.80" }
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Base de données
    C->>A: POST /payments (clé K)
    A->>D: paiement + clé K (une transaction)
    A--xC: réponse perdue
    C->>A: nouvel essai POST /payments (clé K)
    A->>D: la clé K existe-t-elle ?
    D-->>A: oui, réponse stockée
    A-->>C: même 201, pas de second débit
```

**Pourquoi c'est un piège :** « vérifier si la clé existe, puis insérer » crée une course : deux essais simultanés ne voient rien ni l'un ni l'autre. Posez une contrainte `UNIQUE` sur la clé pour que la base n'en laisse gagner qu'un.

### 11. Performance et limites {#topic-performance}

**L'image à retenir :** une boulangerie. Gardez le pain le plus demandé sur le comptoir (cache), limitez la quantité par personne (rate limiting) et emballez serré (compression).

#### Q19. 🟡 Comment utilisez-vous le cache HTTP et le rate limiting sur une API ? {#http-caching-rate-limiting-api}
**Réponse :** le **cache** réutilise une réponse précédente. `Cache-Control` dit combien de temps (`max-age`) et qui peut la garder (`private` : seulement le navigateur de l'utilisateur ; `public` : aussi les caches partagés). Les validateurs (`ETag`, `Last-Modified`) permettent un **GET conditionnel** : « ne l'envoie que si elle a changé », auquel on répond par un `304` vide. `Vary` indique quels en-têtes de requête changent la réponse. Ne mettez jamais de données propres à un utilisateur dans un cache partagé.

Le **rate limiting** plafonne les requêtes par client (par clé d'API ou utilisateur), en général à la gateway avec un **token bucket** (des jetons se rechargent à rythme constant, chaque requête en consomme un). Au-delà : `429` avec `Retry-After`. Protégez plus strictement les endpoints coûteux.

**Exemple :**

```http
GET /products/42
-> 200, Cache-Control: public, max-age=60, ETag: "7"

GET /products/42
If-None-Match: "7"
-> 304 Not Modified            (sans corps)

(après 100 appels en une minute)
-> 429 Too Many Requests, Retry-After: 30
```

Les algorithmes sont comparés dans [System Design Q78](system-design.md#compare-rate-limiting-algorithms-one), un limiteur distribué dans [System Design Q79](system-design.md#design-rate-limiter-distributed-system). Évitez une simple fenêtre fixe : elle laisse passer une rafale ×2 à la frontière de fenêtre.

#### Q20. 🟢 Comment rendre les réponses plus petites et plus rapides ? {#compression-http2-payload}
**Réponse :**

1. Renvoyer moins : paginer, et ne pas envoyer des champs que personne ne lit.
2. **Compresser** (gzip ou Brotli) : le JSON rétrécit souvent de plusieurs fois.
3. Utiliser **HTTP/2** (plusieurs requêtes sur une connexion) ou HTTP/3.
4. Éviter « un appel par élément » côté client : proposer un filtre comme `?ids=1,2,3`.
5. Placer un **CDN** (des serveurs proches des utilisateurs) devant les lectures publiques.

**Exemple :**

```properties
server.compression.enabled=true
server.compression.mime-types=application/json
server.http2.enabled=true
```

```http
GET /products
Accept-Encoding: gzip     -> 200, Content-Encoding: gzip
```

**Pourquoi c'est un piège :** la plupart des API lentes le sont à cause de la base (index manquant, **requêtes N+1** : une requête par ligne), pas à cause de la taille du JSON. Mesurez d'abord.

### 12. Sécurité {#topic-security}

**L'image à retenir :** un immeuble de bureaux. HTTPS est l'enveloppe scellée, l'authentification est le badge à l'entrée, l'autorisation désigne les pièces que ce badge ouvre.

#### Q21. 🟢 Comment un client prouve-t-il son identité : clé d'API, JWT ou OAuth2 ? {#api-authentication-methods}
**Réponse :** **authentification** = qui êtes-vous ; **autorisation** = qu'avez-vous le droit de faire. Toujours en **HTTPS**.

| Méthode | Ce que c'est | Usage typique |
|---|---|---|
| Clé d'API | Un long secret par application appelante | Serveur à serveur, partenaires |
| Cookie de session | Le serveur se souvient de vous ; le navigateur envoie un id | Application web sur le même site |
| **JWT** | Un token signé contenant des informations (utilisateur, rôles, expiration) | API sans état |
| **OAuth 2.0 / OpenID Connect** | Un standard pour *obtenir* des tokens auprès d'un fournisseur d'identité | « Se connecter avec… », accès délégué |

**Exemple :**

```http
GET /orders
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
```

```properties
# Spring vérifie la signature, l'expiration et l'émetteur de chaque token
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://auth.shop.com
```

**Pourquoi c'est un piège :** un JWT est **signé, pas chiffré** : tout le monde peut le lire, n'y mettez aucun secret. Vérifiez aussi l'audience ([Security Q10](security.md#exactly-validate-jwt-before-trusting)). Pour aller plus loin : [OAuth2 et OIDC](security.md#oauth-2-0-openid-connect), [quel flow](security.md#oauth2-flow-client), [JWT avec Spring](spring-architecture.md#jwt-resource-server-spring).

#### Q22. 🟡 Un utilisateur est authentifié : qu'est-ce qui peut encore mal tourner côté autorisation ? {#object-level-authorization-mass-assignment}
**Réponse :** les deux failles classiques :

- **IDOR** (Insecure Direct Object Reference, ou BOLA) : un utilisateur remplace `/orders/123` par `/orders/124` et lit la commande d'un autre. Vérifiez la **propriété** de chaque objet.
- **Mass assignment :** un utilisateur ajoute `"role": "ADMIN"` ou `"price": 0` au corps et le serveur le recopie. Liez à un DTO qui ne contient que les champs autorisés.

**Exemple :**

```java
// ⛔ tout utilisateur connecté peut lire n'importe quelle commande
repo.findById(id);

// ✅ seulement le propriétaire ; les autres reçoivent 404, qui ne révèle pas que la commande existe
repo.findByIdAndCustomerId(id, currentUser.id())
    .orElseThrow(() -> new OrderNotFoundException(id));
```

**Pourquoi c'est un piège :** une règle comme « le rôle CUSTOMER peut appeler `/orders/**` » ne dit rien sur *quelle* commande. Voir [Security Q12](security.md#idor-broken-object-level-authorization).

#### Q23. 🟡 Que sont CORS et CSRF ? {#cors-csrf-basics}
**Réponse :**

- **CORS** (Cross-Origin Resource Sharing) : un navigateur empêche le JavaScript de `shop.com` de lire une réponse de `api.shop.com` tant que l'API n'autorise pas cette origine. Pour certaines requêtes, le navigateur envoie d'abord un **preflight** `OPTIONS`.
- **Preflight :** envoyé pour une méthode autre que `GET`/`HEAD`/`POST`, un corps JSON ou un en-tête comme `Authorization`. Le serveur doit répondre `2xx` avec l'origine, les méthodes et les en-têtes autorisés (`Access-Control-Max-Age` met la réponse en cache), sinon la vraie requête n'est jamais envoyée.
- **Cookies entre sites :** il faut `SameSite=None; Secure` (le défaut est `Lax`), `credentials: "include"` côté navigateur, et `Access-Control-Allow-Credentials: true` avec une origine explicite, jamais `*`, plus `Vary: Origin`. Les navigateurs peuvent quand même bloquer les cookies tiers ; `app.example.com` avec `api.example.com` (même site), ou un reverse proxy de même origine, évite le problème.
- **CSRF** (Cross-Site Request Forgery) : un autre site fait envoyer une requête par votre navigateur, et vos **cookies partent avec, automatiquement**. Il faut s'en protéger quand on s'authentifie par cookie, pas quand le client ajoute lui-même un en-tête `Bearer`.

**Exemple :**

```java
@Bean
WebMvcConfigurer cors() {
    return new WebMvcConfigurer() {
        @Override public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/**")
                    .allowedOrigins("https://shop.com")
                    .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE");
        }
    };
}
```

Avec Spring Security, activez aussi `http.cors(Customizer.withDefaults())`, pour que CORS soit traité **avant** l'authentification : un preflight ne porte aucun identifiant et recevrait `401`. Une réponse d'erreur sans en-têtes CORS (souvent un `502` de gateway) apparaît comme une « erreur CORS » et cache le vrai statut.

**Pourquoi c'est un piège :** CORS n'est **pas** une sécurité serveur : `curl` l'ignore. Pour aller plus loin : [Spring Q65](spring-architecture.md#csrf-cors-spring-security).

### 13. Au-delà du CRUD {#topic-beyond-crud}

**L'image à retenir :** un pressing. Vous n'attendez pas votre costume au comptoir ; vous recevez un ticket, puis vous revenez ou on vous appelle.

#### Q24. 🟡 Comment créer ou modifier beaucoup d'éléments en un seul appel ? {#bulk-operations}
**Réponse :** proposez un endpoint en masse (bulk) et décidez de la règle en cas d'échec :

- **Tout ou rien :** une seule transaction ; un élément invalide fait tout rejeter. Le plus simple.
- **Succès partiel :** renvoyez un résultat pour **chaque** élément.

Limitez la taille du lot. Pour les très gros imports, utilisez une tâche en arrière-plan ([Q25](#long-running-operations-202)).

**Exemple :**

```http
POST /products/batch
[ { "sku": "A1", "name": "Casque" }, { "sku": "A2" } ]

200 OK
{ "results": [
    { "index": 0, "status": 201, "id": 42 },
    { "index": 1, "status": 422, "error": "name est obligatoire" }
] }
```

**Pourquoi c'est un piège :** répondre un simple `200` sans résultat par élément masque les échecs.

#### Q25. 🟡 Comment exposer une opération qui prend plusieurs minutes ? {#long-running-operations-202}
**Réponse :** ne gardez pas la requête ouverte. Répondez `202 Accepted` avec l'URL d'une **ressource de statut**, faites le travail en arrière-plan et laissez le client interroger (polling) ou recevoir un webhook.

**Exemple :**

```http
POST /reports          -> 202 Accepted, Location: /reports/jobs/77
GET  /reports/jobs/77  -> 200 {"status": "RUNNING"}
GET  /reports/jobs/77  -> 200 {"status": "DONE", "resultUrl": "/reports/9"}
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant W as Worker
    C->>A: POST /reports
    A->>W: met la tâche en file
    A-->>C: 202 + Location /reports/jobs/77
    C->>A: GET /reports/jobs/77
    A-->>C: RUNNING
    W->>A: rapport prêt
    C->>A: GET /reports/jobs/77
    A-->>C: DONE + resultUrl
```

**Pourquoi c'est un piège :** une tâche gardée seulement en mémoire (`@Async` seul) est perdue au redémarrage. Persistez la tâche ou utilisez une file.

#### Q26. 🟢 Comment gérer l'envoi et le téléchargement de fichiers ? {#file-upload-download}
**Réponse :** on envoie en `multipart/form-data` (un corps en plusieurs parties). Limitez la taille, vérifiez le vrai type du fichier, n'utilisez jamais le nom fourni par le client comme chemin, et stockez les fichiers hors de la base (stockage objet). Pour les gros fichiers, donnez au client une **URL pré-signée** (un lien temporaire pour envoyer directement au stockage). Au téléchargement, envoyez en **flux** (streaming) au lieu de charger le fichier en mémoire.

**Exemple :**

```java
@PostMapping(value = "/products/{id}/image", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
ResponseEntity<Void> upload(@PathVariable long id, @RequestPart MultipartFile file) { ... }

@GetMapping("/invoices/{id}")
ResponseEntity<Resource> download(@PathVariable long id) {
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"facture.pdf\"")
            .contentType(MediaType.APPLICATION_PDF)
            .body(storage.load(id));
}
```

```properties
# au-delà de cette limite -> 413
spring.servlet.multipart.max-file-size=5MB
```

**Gros fichiers, le parcours pré-signé :**

```text
1. POST /api/uploads {name, size, type}    -> l'API vérifie droits, taille et type, renvoie une URL PUT valable 5 min
2. PUT https://bucket.s3.../tmp/uuid       -> le navigateur envoie directement au stockage (multipart, reprise possible)
3. événement du stockage -> antivirus, vérification du vrai type -> l'API marque l'envoi READY
```

Si le fichier doit passer par Spring, utilisez `MultipartFile.getInputStream()` ou `StreamingResponseBody`, jamais `getBytes()`, et réglez la même limite de taille et les mêmes timeouts sur le proxy ou l'Ingress.

**Pourquoi c'est un piège :** ça marche en test avec de petits fichiers, puis quelques envois de 500 Mo en même temps provoquent une `OutOfMemoryError` qui emporte toutes les autres requêtes.

#### Q27. 🔴 Qu'est-ce qu'un webhook, et comment le rendre fiable et sûr ? {#webhooks-design}
**Réponse :** un **webhook** est un appel d'API à l'envers : *votre serveur appelle l'URL du client* quand quelque chose se produit. Au lieu de demander « est-ce payé ? » chaque seconde, le client est prévenu.

- **Signez** le corps avec un secret partagé (HMAC) pour que le destinataire vérifie que cela vient de vous.
- Ajoutez un horodatage et un identifiant d'événement.
- **Réessayez** avec backoff en cas d'échec ; la livraison est « au moins une fois », le destinataire doit donc ignorer les doublons.
- Le destinataire répond vite en `2xx` et traite ensuite.

**Exemple :**

```http
POST https://partner.com/hooks/shop
Webhook-Signature: sha256=9b2c...
{ "eventId": "evt_81", "type": "order.paid", "orderId": 123 }
```

```java
boolean isValid(byte[] rawBody, byte[] receivedSignature) throws GeneralSecurityException {
    var mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret, "HmacSHA256"));
    return MessageDigest.isEqual(mac.doFinal(rawBody), receivedSignature);  // comparaison à temps constant
}
```

**Pourquoi c'est un piège :** vérifiez les **octets bruts** reçus. Lire le JSON puis le réécrire change des espaces ou l'ordre des champs et casse la signature. Et si les utilisateurs choisissent l'URL du webhook, bloquez les adresses internes (**SSRF** : on piège votre serveur pour qu'il appelle votre propre réseau privé).

### 14. Contrat et documentation {#topic-contract}

**L'image à retenir :** un plan d'architecte. Le maçon et l'acheteur travaillent à partir du même dessin.

#### Q28. 🟡 OpenAPI contract-first ou code-first, et comment garder le client React synchronisé avec l'API Spring ? {#contract-first-code-first-openapi}
**Réponse :** **OpenAPI** est un fichier standard qui décrit chaque endpoint, paramètre et réponse ; Swagger UI en fait une documentation cliquable.

- Le **code-first** le génère depuis les controllers (springdoc-openapi) : c'est rapide et il suit le code, mais la conception est dictée par des annotations Java et revue tard.
- Le **contract-first** écrit d'abord le fichier, le revoit avec les consommateurs, puis génère les interfaces serveur et les clients (openapi-generator) : préférable pour les API publiques ou multi-équipes, au prix de plus d'outillage.

Dans les deux cas, **générez le client et les types TypeScript** depuis le fichier en CI (openapi-typescript, Orval) au lieu de les écrire à la main, et ajoutez un **contrôle de diff OpenAPI** pour signaler les changements cassants.

**Exemple :**

```text
CI backend :  ./gradlew generateOpenApiDocs  -> openapi.json (artefact)
              oasdiff breaking main.json openapi.json --fail-on ERR
CI frontend : npx openapi-typescript openapi.json -o src/api/schema.d.ts && tsc --noEmit
```

**Pourquoi c'est un piège :** des interfaces TypeScript écrites à la main compilent sans broncher contre une API qui a changé la semaine dernière ; la sûreté de typage est une illusion tant que les types ne viennent pas du vrai contrat. Pour aller plus loin : [configurer springdoc](spring-architecture.md#openapi-springdoc).

### 15. Tests {#topic-testing}

**L'image à retenir :** vérifier un distributeur : mettez une bonne pièce, une mauvaise pièce et aucune pièce, et regardez ce qui sort à chaque fois.

#### Q29. 🟡 Comment tester une API REST ? {#testing-rest-api}
**Réponse :** à trois niveaux :

1. **Tests du controller** (`@WebMvcTest` + `MockMvc`) : routes, codes de statut, validation, forme du JSON, sécurité. Rapides, le service est simulé (mock).
2. **Tests d'intégration** (`@SpringBootTest` + Testcontainers, qui lance une vraie base dans Docker) : le chemin complet.
3. **Tests de contrat :** vérifier que l'API fournit toujours à chaque consommateur ce sur quoi il compte ([Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)).

Testez les échecs, pas seulement le cas qui marche : `400`, `401`, `403`, `404`, `409`.

**Exemple :**

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService service;

    @Test
    @WithMockUser
    void rejectsEmptyOrder() throws Exception {
        mvc.perform(post("/orders").with(csrf())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"items\": []}"))
           .andExpect(status().isBadRequest());
    }
}
```

Pour aller plus loin : [Spring Q75](spring-architecture.md#webmvctest-mockmvc-mockitobean).

### 16. Faire évoluer l'API {#topic-evolution}

**L'image à retenir :** rénover un magasin qui reste ouvert. On ouvre la nouvelle porte avant de fermer l'ancienne.

#### Q30. 🔴 Comment faire évoluer une API sans casser les clients ? {#evolve-api-breaking-clients}
**Réponse :** des clients que vous ne pouvez pas redéployer (applications mobiles, partenaires) dépendent de votre JSON.

- Les changements **compatibles** ne demandent pas de nouvelle version : un nouveau champ optionnel, un nouvel endpoint. Les clients doivent être des **lecteurs tolérants** qui ignorent les champs inconnus.
- Les changements **cassants** : supprimer ou renommer un champ, changer son type ou son sens, ajouter un paramètre obligatoire. Ne les faites jamais sur place.
- Quand une rupture est inévitable, **versionnez** : dans le chemin (`/v2/orders` : visible, facile à router) ou dans un en-tête (URL stable, moins découvrable). C'est le dernier recours, car il faut ensuite maintenir deux versions.

Le **cycle de dépréciation** : ajouter le nouveau → annoncer (en-têtes `Deprecation` et `Sunset`, changelog) → mesurer qui appelle encore l'ancien → supprimer. La même discipline s'applique aux schémas de messages ([Messaging Q28](messaging-rabbitmq-kafka.md#schema-evolution-matter-messages-tools)).

**Exemple :**

```http
GET /v1/customers/7 -> {"name": "Ann", "fullName": "Ann"}      # étape 1 : servir les deux
                       Deprecation: @1798761600                # déprécié depuis le 01/01/2027
                       Sunset: Thu, 01 Jul 2027 00:00:00 GMT   # cessera de fonctionner
GET /v2/customers/7 -> {"fullName": "Ann"}
```

**Pourquoi c'est un piège :** monter de version à chaque changement oblige tous les clients à migrer pour quelque chose qui était compatible. Attention aussi : une nouvelle **valeur d'enum** peut casser un client qui fait un switch dessus.

### 17. En production {#topic-production}

**L'image à retenir :** un appel à un fournisseur. Vous raccrochez si personne ne répond, vous ne rappelez pas toutes les secondes et vous notez chaque appel.

#### Q31. 🟡 Comment timeouts, retries et circuit breakers protègent-ils une API ? {#timeouts-retries-circuit-breaker}
**Réponse :**

- **Timeout :** arrêter d'attendre. Sans lui, les appels lents s'empilent jusqu'à épuiser les threads.
- **Retry :** réessayer, seulement pour les appels idempotents et les erreurs temporaires, avec **backoff** (attendre de plus en plus longtemps) et **jitter** (un délai aléatoire, pour que les clients ne réessaient pas tous ensemble).
- **Circuit breaker** (disjoncteur) : après beaucoup d'échecs, arrêter d'appeler un moment et échouer tout de suite.
- **Fallback :** une réponse réduite (les produits sans recommandations).

**Exemple :**

```java
var httpClient = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build();
var factory = new JdkClientHttpRequestFactory(httpClient);
factory.setReadTimeout(Duration.ofSeconds(2));
var client = RestClient.builder().requestFactory(factory).build();

@CircuitBreaker(name = "reco", fallbackMethod = "noRecommendations")   // Resilience4j
@Retry(name = "reco")
List<Product> recommendations(long id) { ... }
```

**Pourquoi c'est un piège :** des retries à plusieurs niveaux se multiplient : 3 × 3 × 3 = 27 appels vers un service déjà en difficulté. Pour aller plus loin : [System Design R24](system-design.md#retry-storm-backoff-jitter-circuit-breaker), [Resilience4j](spring-architecture.md#resilience4j-retry-timelimiter-bulkhead-ratelimiter).

#### Q32. 🟢 Que journaliser et mesurer sur une API ? {#api-logging-metrics}
**Réponse :**

- **Logs** (ce qui s'est passé) : méthode, route, statut, durée, identifiant de corrélation. Jamais de mot de passe, de token ni de numéro de carte.
- **Métriques** (combien) : débit, taux d'erreur et latence, par route. Suivez les **p95/p99** (le temps sous lequel 95 % ou 99 % des requêtes se terminent), pas la moyenne.
- **Traces** (où est passé le temps) : une requête suivie à travers les services.
- **Health checks** pour que la plateforme sache s'il faut envoyer du trafic.

**Exemple :**

```properties
management.endpoints.web.exposure.include=health,prometheus
```

```text
POST /orders 201 143ms traceId=8f1c2a
```

`/actuator/prometheus` nécessite la dépendance `micrometer-registry-prometheus` ; ne l'exposez pas publiquement. Voir [Observabilité](observability.md).

#### Q33. 🟢 Que fait une API gateway ? {#api-gateway-role}
**Réponse :** une **gateway** est la porte d'entrée unique placée devant vos services. Elle route les requêtes et prend en charge ce dont toute API a besoin : TLS, vérification des tokens, rate limiting, journalisation, parfois du cache. N'y mettez pas de règles métier.

**Exemple :**

```text
client -> gateway -> /products/**  -> service catalogue
                  -> /orders/**    -> service commandes
                  -> /payments/**  -> service paiements
```

Pour aller plus loin : [System Design Q18](system-design.md#api-gateway-centralize-put-front).

### 18. Alternatives à REST {#topic-alternatives}

**L'image à retenir :** les véhicules. Une voiture (REST) convient à la plupart des trajets, mais il faut parfois une camionnette ou une moto.

#### Q34. 🔴 REST, GraphQL ou gRPC ? {#rest-vs-graphql-vs-grpc}
**Réponse :**

| | REST | GraphQL | gRPC |
|---|---|---|---|
| Principe | Des ressources et HTTP | Le client demande exactement les champs voulus | Appeler une fonction distante |
| Format | JSON | JSON | Protocol Buffers (binaire) |
| Adapté à | API publiques, CRUD standard | Beaucoup d'écrans aux besoins différents | Appels rapides entre services |
| Attention | Trop ou trop peu de données par appel | Cache plus difficile ; requêtes coûteuses | Les navigateurs ont besoin d'un proxy (gRPC-Web) |

**Exemple :**

```graphql
query { order(id: 123) { status items { name quantity } } }
```

```protobuf
service Orders { rpc GetOrder (OrderId) returns (Order); }
```

Pour aller plus loin : [System Design Q7](system-design.md#rest-grpc-graphql-paginate-large).

#### Q35. 🟡 Comment pousser des mises à jour du serveur vers le client ? {#push-updates-sse-websocket}
**Réponse :** en REST simple, c'est toujours le client qui parle en premier. Les options :

- **Polling :** demander toutes les quelques secondes. Le plus simple, mais gaspilleur.
- **SSE** (Server-Sent Events) : le serveur garde une réponse HTTP ouverte et envoie des messages dans un seul sens. Bon pour les notifications et la progression.
- **WebSocket :** canal dans les deux sens. Bon pour le chat, les jeux, la collaboration.
- **Webhook :** de serveur à serveur ([Q27](#webhooks-design)).

**Exemple :**

```java
@GetMapping(value = "/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
SseEmitter follow(@PathVariable long id) { return notifications.subscribe(id); }
```

**Passer à l'échelle :** ces connexions durent longtemps. Avec plusieurs instances, un message produit sur l'instance A doit atteindre un utilisateur connecté à l'instance B : utilisez un canal **pub/sub** entre elles (Redis, Kafka, un relais de broker STOMP). Vérifiez le timeout d'inactivité de l'Ingress et le nombre de connexions par instance, laissez les clients se reconnecter (SSE le fait seul, avec `Last-Event-ID`), et utilisez les threads virtuels ou WebFlux pour que les connexions inactives n'occupent pas chacune un thread.

Pour aller plus loin : [Spring Q37](spring-architecture.md#websocket-sse-spring).

### 19. Exercice de conception {#topic-design}

**L'image à retenir :** un examen qui utilise tout ce qui précède à la fois.

#### Q36. 🔴 Concevez l'API REST d'une recherche produit avec facettes. {#design-rest-search-api-facets}
**Réponse :** les **facettes** sont les filtres avec compteurs affichés à côté des résultats (« Decathlon (412) »). La recherche s'appuie ici sur **Elasticsearch** (ES), un moteur de recherche.

- `GET` : une recherche est une lecture, cacheable et partageable par URL.
- Des paramètres explicites. N'exposez **jamais** la requête Elasticsearch brute au client : une couche **traduit** les paramètres en requête ES, les valide (`size` ≤ 100, tri dans une liste blanche), bloque l'injection de syntaxe et ajoute les filtres de **droits** côté serveur.
- La réponse contient résultats, facettes et pagination.
- `total` : au-delà de 10 000, ES renvoie `relation: gte` par défaut (`track_total_hits`) ; affichez « plus de 10 000 » plutôt que de payer le comptage exact.
- Curseur opaque (valeurs `search_after` d'ES encodées en base64).
- Un **timeout** sur l'appel ES et une réponse dégradée (sans facettes) plutôt qu'une erreur si le cluster est lent.
- Journalisez chaque recherche (requête, nombre de résultats, latence) : c'est la matière première pour améliorer la pertinence.

**Exemple :**

```http
GET /api/products/search?q=vélo+électrique&brand=decathlon&brand=btwin&price_min=300&price_max=1500&sort=relevance&size=24&cursor=eyJzIjpbMTIuMyw0Ml19
```

```json
{
  "total": { "value": 1342, "relation": "eq" },
  "items": [ { "sku": "8529", "title": "Vélo électrique pliant", "price": { "amount": "899.00", "currency": "EUR" },
               "highlight": { "title": "<mark>Vélo électrique</mark> pliant" } } ],
  "facets": {
    "brand": [ { "value": "decathlon", "count": 412, "selected": true },
               { "value": "btwin", "count": 120, "selected": true },
               { "value": "moustache", "count": 64, "selected": false } ],
    "price": [ { "from": 300, "to": 1000, "count": 801 } ]
  },
  "nextCursor": "eyJzIjpbMTEuOCw5OF19",
  "didYouMean": null
}
```

## 🎯 Scénarios réels {#scenarios}

Les scénarios suivent l'ordre des thèmes. Posez votre propre diagnostic avant d'ouvrir chaque réponse.

### S1. Deux utilisateurs du back-office modifient le même client et l'un perd ses changements sans le savoir {#concurrent-edits-silently-overwrite}
- **Symptômes :** Un agent du support met à jour l'adresse, un collègue met à jour le téléphone une minute plus tard depuis un onglet ouvert avant ; l'adresse est revenue à l'ancienne valeur. Aucune erreur nulle part.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Lost update classique : l'UI envoie l'objet complet en `PUT` (ou un `PATCH` construit depuis un état périmé), le dernier qui écrit gagne. Rien dans la requête n'indique quelle version le client a éditée.
- **Exemple :**

  ```http
  GET /customers/42        -> 200, ETag: "7"
  PATCH /customers/42
  If-Match: "7"            -> 412 Precondition Failed si quelqu'un a sauvé la version 8 entre-temps
  ```

- **Résolution :** Renvoyez un `ETag` (version de l'entité, ex. `@Version` JPA) sur le `GET`, exigez `If-Match` sur `PUT`/`PATCH`, répondez `412` en cas d'écart (`428` s'il manque) et laissez l'UI proposer recharger/fusionner. N'envoyez que les champs modifiés en `PATCH`.
- **Prévention :** Verrouillage optimiste par défaut pour les ressources éditables, un test d'intégration avec deux mises à jour concurrentes, et des guidelines API qui rendent `If-Match` obligatoire en écriture.

</details>

### S2. Un partenaire envoie une requête un peu fausse et l'astreinte est réveillée pour des erreurs `500` {#invalid-input-returns-500}
- **Symptômes :** Un pic de `500` sur `POST /orders` venant d'un seul client. Les logs montrent des `NullPointerException` et des `DataIntegrityViolationException`.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Aucune validation d'entrée : un champ manquant atteint le service ou la base et échoue là. L'erreur du client est signalée comme un bug serveur, et le client ne sait pas quoi corriger.
- **Exemple :**

  ```http
  POST /orders {"items": [{"quantity": 1}]}   -> 500  (productId est null)
  ```

- **Résolution :** Ajoutez Bean Validation et `@Valid` (éléments imbriqués compris), et un `@RestControllerAdvice` qui renvoie un `400` Problem Details avec les noms des champs.
- **Prévention :** Un test de controller par cas invalide, et une alerte qui sépare les `4xx` des `5xx`.

</details>

### S3. Un endpoint de liste ralentit chaque mois et renvoie parfois des doublons {#list-endpoint-gets-slower-every}
- **Symptômes :** La page 1 est rapide, les pages profondes prennent plusieurs secondes et les clients voient parfois le même élément sur deux pages.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Pagination offset sur une table croissante, triée par une colonne non unique. Vérifiez dans `EXPLAIN` un gros tri/saut et les colonnes de l'`ORDER BY`.
- **Résolution :** Passez à la pagination keyset sur un index `(created_at, id)`, renvoyez `nextCursor`, plafonnez la taille de page et ne gardez l'offset que pour de petites listes d'admin.
- **Prévention :** Règle de revue : tout endpoint de liste exige un ordre total stable, un `limit` maximal et un test de charge avec des pages profondes.

</details>

### S4. Un client mobile sur un réseau instable est débité deux fois pour un seul paiement {#retried-post-double-payment}
- **Symptômes :** Deux lignes `payment` à quelques secondes d'écart, même montant et même panier ; l'access log montre deux `POST /payments` du même appareil, le premier terminé par un timeout côté client.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** La première requête a réussi côté serveur mais la réponse a été perdue ; le client (ou un proxy/SDK) a rejoué. `POST` n'est pas idempotent et le serveur ne peut pas savoir qu'il s'agit de la même intention.
- **Exemple :**

  ```http
  POST /payments
  Idempotency-Key: 4f1c2b9e-...

  # serveur : INSERT INTO idempotency(key, request_hash, response) ... ON CONFLICT (key) DO NOTHING
  # rejeu avec la même clé    -> renvoie la réponse stockée, pas de nouveau débit
  # même clé, autre corps     -> 422
  ```

- **Résolution :** Remboursez le doublon ; exigez un en-tête `Idempotency-Key` sur les `POST` qui déplacent de l'argent, stockez clé + hash de requête + réponse dans la même transaction que le paiement (contrainte unique), rejouez la réponse stockée, expirez les clés après 24–48 h.
- **Prévention :** Clés d'idempotence obligatoires dans les guidelines API pour les `POST` à effet de bord, un test de chaos qui perd les réponses et rejoue, et transmettez la clé au PSP (il la supporte aussi).

</details>

### S5. La synchro nocturne d'un partenaire devient une tempête de retries qui dégrade l'API pour tout le monde {#partner-retry-storm-429}
- **Symptômes :** À 02:00 le trafic est multiplié par 20, presque entièrement depuis une seule clé d'API ; la plupart des réponses sont des `429`, pourtant le débit continue d'augmenter et le p99 des autres clients triple.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Le rate limiting fonctionne, mais le client du partenaire rejoue chaque `429` immédiatement et en parallèle. Le limiteur (et l'auth, les logs, le TLS) coûte du CPU à chaque appel rejeté : rejeter ne suffit pas à protéger le service.
- **Exemple :**

  ```http
  HTTP/1.1 429 Too Many Requests
  Retry-After: 30
  RateLimit-Policy: 100;w=60
  RateLimit: remaining=0, reset=30
  ```

- **Résolution :** À court terme : baissez le quota de cette clé et bloquez au niveau gateway/WAF (la couche la moins chère). Ensuite, renvoyez les en-têtes `Retry-After` et `RateLimit`, et convenez avec le partenaire d'un backoff exponentiel avec jitter, d'un plafond de concurrence et d'un endpoint d'export en masse plutôt que des milliers de petits appels.
- **Prévention :** Quotas par client appliqués en bordure, un contrat de retry documenté dans le guide API, une alerte sur le taux de `429` par clé, et un SDK qui implémente correctement le backoff.

</details>

### S6. Un client signale qu'il voit la commande d'un autre client {#user-reads-another-users-order}
- **Symptômes :** Un utilisateur a changé le numéro dans `/orders/1042` et a vu le nom et l'adresse de quelqu'un d'autre. Toutes les requêtes étaient authentifiées et ont renvoyé `200`.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** IDOR : l'endpoint vérifie que l'appelant est connecté, pas que la commande est la sienne. Cherchez dans les access logs un utilisateur qui lit beaucoup d'identifiants qui se suivent.
- **Exemple :**

  ```java
  repo.findById(id);                                  // ⛔
  repo.findByIdAndCustomerId(id, currentUser.id());   // ✅ -> 404 pour les autres
  ```

- **Résolution :** Filtrez par propriétaire dans la requête, auditez chaque endpoint qui prend un identifiant, et traitez l'incident comme une fuite de données (prévenez les équipes sécurité et protection des données).
- **Prévention :** Un test automatisé « l'utilisateur B ne peut pas lire la ressource de A » pour chaque endpoint. Des identifiants aléatoires (UUID) ralentissent les devinettes mais ne **remplacent pas** la vérification.

</details>

### S7. Un renommage de champ part en prod le vendredi et l'app mobile plante pour tous ceux restés sur la version du mois dernier {#renamed-field-breaks-mobile-app}
- **Symptômes :** Le web fonctionne (déployé en même temps), mais les crash reports Android/iOS explosent : `NullPointerException` en parsant `customerName`, devenu `fullName`.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Comparez la spec OpenAPI entre les deux releases (`oasdiff breaking old.yaml new.yaml`). On ne force pas la mise à jour d'un client mobile : tout champ supprimé/renommé, nouveau champ requis en entrée ou enum restreint est un breaking change pendant des semaines.
- **Exemple :**

  ```text
  error  response-property-removed  GET /customers/{id}  200  'customerName'
  ```

- **Résolution :** Corrigez en avant en réintroduisant `customerName` (les deux champs servis), puis dépréciez-le via les en-têtes `Deprecation`/`Sunset` et ne le retirez que lorsque les analytics montrent les anciennes versions sous un seuil convenu.
- **Prévention :** Contrôle des breaking changes sur la spec en CI (build en échec), tests de contrat pilotés par le consommateur avec l'équipe mobile, règle expand → migrate → contract pour tout changement de champ.

</details>

### S8. Un seul service partenaire lent fait que toute l'API ne répond plus {#slow-dependency-exhausts-threads}
- **Symptômes :** Le fournisseur d'estimation de livraison ralentit à 60 s. Bientôt `GET /products`, qui ne l'appelle jamais, tombe aussi en timeout.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** L'appel sortant n'a pas de timeout. Chaque thread serveur (ou connexion à la base, si l'appel est fait dans une transaction) reste bloqué à attendre. Un thread dump les montre tous dans le même appel HTTP.
- **Exemple :**

  ```text
  "http-nio-8080-exec-197" RUNNABLE
      at java.net.SocketInputStream.read(...)
      at com.shop.delivery.DeliveryClient.estimate(...)
  ```

- **Résolution :** Fixez des timeouts de connexion et de lecture, ajoutez un circuit breaker avec fallback (« estimation indisponible ») et sortez l'appel de la transaction.
- **Prévention :** Aucun client sortant sans timeout, un test qui simule une dépendance lente, et une alerte sur l'usage des pools et des threads.

</details>

## 🛠️ Exercices pratiques {#exercises}

Écrivez votre réponse avant d'ouvrir la solution.

### E1. Concevez les endpoints d'un panier
Un client peut voir son panier, ajouter un produit, changer une quantité, retirer un produit et passer commande.

<details markdown="1">
<summary>Afficher une solution</summary>

```http
GET    /cart                      -> 200
POST   /cart/items                -> 201   {"productId": 42, "quantity": 1}
PATCH  /cart/items/{itemId}       -> 200   {"quantity": 3}
DELETE /cart/items/{itemId}       -> 204
POST   /orders                    -> 201   {"cartId": "c1"}  + Idempotency-Key
```

`/cart` n'a pas besoin d'identifiant : il appartient à l'utilisateur authentifié, ce qui supprime aussi un risque d'IDOR. Passer commande crée une **commande** (un nom), pas `/cart/checkout`.

</details>

### E2. Choisissez le code de statut
1. Il manque une accolade dans le JSON. 2. Le token est expiré. 3. Un client appelle un endpoint d'administration. 4. Commander 5 casques quand il en reste 2. 5. Un import CSV accepté pour traitement ultérieur. 6. Le prestataire de paiement ne répond pas à temps.

<details markdown="1">
<summary>Afficher une solution</summary>

1. `400` 2. `401` 3. `403` 4. `409` (conflit avec le stock actuel ; `422` se défend) 5. `202` 6. `504` si vous agissez en passerelle, ou `503` avec `Retry-After`. Jamais un `200`.

</details>

### E3. Rendez un paiement sûr à rejouer
`POST /payments` débite à chaque appel. Modifiez-le pour qu'un nouvel essai ne débite jamais deux fois.

<details markdown="1">
<summary>Afficher une solution</summary>

```sql
CREATE TABLE idempotency (
  key          varchar(64) PRIMARY KEY,
  request_hash varchar(64) NOT NULL,
  response     jsonb
);
```

```java
@PostMapping("/payments")
ResponseEntity<PaymentResponse> pay(@RequestHeader("Idempotency-Key") String key,
                                    @Valid @RequestBody PayRequest body) {
    var payment = service.payOnce(key, body);   // insère d'abord la clé ; un doublon renvoie le résultat stocké
    return ResponseEntity.status(HttpStatus.CREATED).body(payment);
}
```

Aussi : limitez la clé à un client donné, rejetez la même clé avec un corps différent (`422`), et transmettez la clé au prestataire de paiement, car son appel ne peut pas être annulé par votre transaction.

</details>

### E4. Renommez un champ sans casser personne
`phone` doit devenir `mobilePhone` dans la ressource client.

<details markdown="1">
<summary>Afficher une solution</summary>

1. **Étendre :** renvoyer les deux champs ; accepter les deux en entrée.
2. **Annoncer :** changelog, `deprecated: true` dans OpenAPI, en-têtes `Deprecation`/`Sunset`.
3. **Migrer :** les consommateurs basculent ; mesurer qui envoie encore `phone`.
4. **Contracter :** supprimer `phone` quand l'usage est nul ou sous le seuil convenu.

</details>

## 🗣️ Questions posées en entretien

Questions rapportées d'entretiens réels, regroupées par sujet. Chacune a une courte réponse type : approfondissez avec les questions et scénarios détaillés ci-dessus, et dites la réponse à voix haute.

### HTTP & conception d'API

#### R1. Quelle différence entre les codes HTTP 500, 502, 503 et 504 ? {#http-500-502-503-504}
**Réponse :** **500 Internal Server Error** : le serveur a rencontré un bug ou une exception non gérée. **502 Bad Gateway** : une passerelle/un proxy a reçu une réponse *invalide* de l'amont (l'application a planté ou fermé la connexion). **503 Service Unavailable** : le serveur est *volontairement ou temporairement* incapable de répondre (surcharge, démarrage, maintenance, circuit ouvert) ; en général avec `Retry-After`. **504 Gateway Timeout** : la passerelle n'a *pas reçu de réponse à temps* de l'amont (application, base ou appel aval lent). Diagnostic : 500 → logs applicatifs ; 502/504 → comparer les timeouts du proxy et la latence de l'application, vérifier la santé de l'amont ; 503 → capacité, readiness, rate limiting. Ne réessayer une 5xx avec backoff que si l'appel est idempotent.

#### R2. Comment concevoir une API REST scalable ? {#design-scalable-rest-api}
**Réponse :** La rendre **sans état** (pas de session serveur : n'importe quelle instance sert n'importe quelle requête, scalabilité horizontale derrière un load balancer). Modéliser des ressources avec les bons verbes/codes ; **paginer** toute collection (keyset pour les gros volumes) avec sélection de champs/filtres ; rendre les écritures **idempotentes** (`Idempotency-Key`) pour que les clients puissent réessayer ; utiliser le **cache HTTP** (`ETag`, `Cache-Control`) et un CDN pour les lectures ; ajouter du **rate limiting** et des timeouts ; garder des handlers non bloquants ou bornés, et déporter le travail lent vers une file (réponse `202 Accepted` + URL de statut). Faire aussi monter en charge la couche données (index, réplicas de lecture, cache), versionner l'API, compresser les réponses et l'observer (percentiles de latence, taux d'erreur, saturation). Mesurer d'abord : le goulot est généralement la base, pas le contrôleur.

## 🎤 Quiz oral {#oral-quiz}

Répondez à chaque question **à voix haute en 2–3 minutes**, sans regarder : contexte → options → décision → compromis. Relisez ensuite la question liée et notez-vous : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège.

1. [Q1](#what-is-api-rest). Qu'est-ce qu'une API REST, et en quoi diffère-t-elle du RPC sur HTTP ?
2. [Q3](#http-request-response-anatomy). Décrivez tout ce que contiennent une requête et une réponse HTTP.
3. [Q5](#model-resources-http-methods-status). Comment modélisez-vous les ressources et choisissez-vous les méthodes ?
4. [Q7](#safe-idempotent-methods). Quelles méthodes sont sûres, lesquelles sont idempotentes, et pourquoi est-ce important ?
5. [Q8](#put-patch-handle-concurrent-updates). `PUT` ou `PATCH`, et comment gérez-vous les mises à jour concurrentes ?
6. [Q9](#status-code-which-when). `401` ou `403`, `400`, `409` ou `422` ?
7. [Q10](#payload-design-conventions). Comment envoyez-vous les dates, l'argent et `null` ?
8. [Q12](#dto-not-entity). Pourquoi ne pas renvoyer l'entité JPA ?
9. [Q14](#error-format-return-never-leak). À quoi ressemble une réponse d'erreur ?
10. [Q16](#offset-keyset-cursor-pagination). Pagination offset ou keyset ?
11. [Q18](#idempotency-rest-api-post-need). Comment rendre un `POST` sûr à rejouer ?
12. [Q19](#http-caching-rate-limiting-api). Comment utilisez-vous le cache HTTP et le rate limiting ?
13. [Q22](#object-level-authorization-mass-assignment). Qu'est-ce qu'une faille IDOR ?
14. [Q23](#cors-csrf-basics). CORS ou CSRF ?
15. [Q25](#long-running-operations-202). Comment exposer une opération de dix minutes ?
16. [Q27](#webhooks-design). Comment concevoir un webhook fiable ?
17. [Q28](#contract-first-code-first-openapi). Contract-first ou code-first ?
18. [Q29](#testing-rest-api). Que testez-vous sur une API ?
19. [Q30](#evolve-api-breaking-clients). Comment faire évoluer une API sans casser les clients ?
20. [Q31](#timeouts-retries-circuit-breaker). Timeouts, retries, circuit breaker : à quoi sert chacun ?
21. [Q34](#rest-vs-graphql-vs-grpc). REST, GraphQL ou gRPC ?

## 📌 Cheat-sheet {#cheat-sheet}

- **REST** — des ressources avec des URLs, des méthodes standard, sans état. *On vise en général le niveau 2 (méthodes + codes de statut).*
- **HTTP** — méthode + URL + en-têtes + corps ; statut + en-têtes + corps. *`Content-Type` décrit ce corps, `Accept` demande un format.*
- **URLs** — noms au pluriel ; chemin = lequel, query = comment lire. *Aucun secret dans les URLs.*
- **Méthodes** — `GET` sûr ; `PUT`/`DELETE` idempotents ; `POST` ni l'un ni l'autre.
- **Concurrence** — `ETag` + `If-Match` → `412`. *Comparez la version du client.*
- **Codes de statut** — `201`+`Location`, `202` en file, `401` qui êtes-vous, `403` interdit, `409` conflit, `429` ralentissez. *Jamais `200` pour une erreur.*
- **Données** — ISO 8601 UTC, argent en chaîne + devise, enums en chaînes, listes emballées dans un objet.
- **Spring** — `@RestController`, DTO en records, `@Valid`, `@RestControllerAdvice`.
- **Erreurs** — RFC 9457 `problem+json` + identifiant de corrélation. *Ne divulguez jamais de stack trace.*
- **Listes** — toujours paginer ; keyset pour les grosses tables avec un départage unique ; liste blanche des champs de tri.
- **Retries** — `Idempotency-Key` + contrainte `UNIQUE`.
- **Performance** — `Cache-Control`/`ETag` → `304`, gzip, rate limit → `429` + `Retry-After`.
- **Sécurité** — HTTPS, vérifier la propriété de chaque objet, lier à des DTO. *CORS est une règle du navigateur ; CSRF concerne les cookies.*
- **Au-delà du CRUD** — bulk avec résultat par élément, `202` + URL de statut, fichiers en flux, webhooks signés.
- **Contrat** — OpenAPI, clients générés, diff en CI.
- **Tests** — `MockMvc` pour le comportement HTTP, Testcontainers pour le chemin complet, tests de contrat pour les consommateurs.
- **Évolution** — changements additifs, lecteurs tolérants, `Deprecation`/`Sunset`. *Ne versionnez que si la rupture est inévitable.*
- **Production** — des timeouts partout, retry avec backoff et jitter, circuit breaker, p95/p99 par route.
- **Alternatives** — GraphQL pour des lectures flexibles, gRPC entre services, SSE/WebSocket pour pousser.
