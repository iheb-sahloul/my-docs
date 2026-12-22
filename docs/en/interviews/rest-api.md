# REST API Design

This module is ordered as a **learning path**: start at the top if you are new, jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the expert / open question (🔴). Rules live in [Best practices › REST API](../best-practices/rest-api.md).

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario, `E` = exercise.

**Running example:** the API of a small online shop, with products, orders and payments. The server code is **Spring Boot** (3 or later).

```text
/products        the catalogue
/products/42     one product
/orders          the orders of the connected customer
/orders/123      one order
/payments        money movements
```

## 🧭 Study path

Follow the topics in this order; each one builds on the previous.

1. [What an API and REST are](#topic-api-rest) — Q1–Q2
2. [HTTP basics](#topic-http) — Q3–Q4
3. [Resources and URLs](#topic-resources) — Q5–Q6
4. [Methods and updates](#topic-methods) — Q7–Q8
5. [Status codes](#topic-status) — Q9
6. [Payload design](#topic-payloads) — Q10
7. [Building it in Spring](#topic-spring) — Q11–Q13
8. [Errors](#topic-errors) — Q14–Q15
9. [Lists: pagination and filtering](#topic-lists) — Q16–Q17
10. [Safe retries](#topic-idempotency) — Q18
11. [Performance and limits](#topic-performance) — Q19–Q20
12. [Security](#topic-security) — Q21–Q23
13. [Beyond CRUD](#topic-beyond-crud) — Q24–Q27
14. [Contract and documentation](#topic-contract) — Q28
15. [Testing](#topic-testing) — Q29
16. [Evolving the API](#topic-evolution) — Q30
17. [Running in production](#topic-production) — Q31–Q33
18. [Alternatives to REST](#topic-alternatives) — Q34–Q35
19. [Design exercise](#topic-design) — Q36

Then practise with the [real-world scenarios](#scenarios), the [exercises](#exercises), the [oral quiz](#oral-quiz) and the [cheat-sheet](#cheat-sheet).

## 📘 Core topics (beginner → expert)

### 1. What an API and REST are {#topic-api-rest}

**Think of it like this:** a restaurant. You do not walk into the kitchen; you read a menu and order from a waiter. The menu is the API: it says what you can ask for and what you will get back, and it hides how the kitchen works.

#### Q1. 🟢 What is an API, and what is a REST API? {#what-is-api-rest}
**Answer:**

- An **API** (Application Programming Interface) is the list of things one program allows other programs to ask it.
- A **web API** is reached over the network with **HTTP**, the protocol of the web.
- A **REST API** is a web API organised around **resources** (things with a URL: a product, an order). You act on them with the standard HTTP methods, and you exchange a **representation** of the resource, usually **JSON**.
- The **client** asks (a browser, a mobile app, another service); the **server** answers.

**Example:**

```http
GET /products/42 HTTP/1.1
Host: api.shop.com

HTTP/1.1 200 OK
Content-Type: application/json

{ "id": 42, "name": "Bike helmet", "price": { "amount": "39.90", "currency": "EUR" } }
```

**Why it's a trap:** "JSON over HTTP" is not automatically REST. `POST /api {"action": "getProduct", "id": 42}` is a remote procedure call (RPC): caches, proxies and tools cannot tell that it only reads.

#### Q2. 🔴 What are the REST constraints, and what are the Richardson maturity levels and HATEOAS? {#rest-constraints-richardson-hateoas}
**Answer:** REST is a style described by Roy Fielding, defined by constraints:

| Constraint | In plain words |
|---|---|
| Client–server | The two sides evolve separately |
| **Stateless** | Each request carries everything needed to handle it; the server keeps no conversation in memory |
| Cacheable | A response says whether it can be reused |
| Uniform interface | Same way of working everywhere: URLs, methods, status codes |
| Layered system | A proxy, gateway or CDN can sit in the middle without the client knowing |
| Code on demand (optional) | The server may send code to run, such as JavaScript |

The **Richardson maturity model** grades how much of HTTP you use:

- **Level 0:** one URL, one method, the action is in the body.
- **Level 1:** several resources (`/orders/123`).
- **Level 2:** correct methods and status codes. **Most good APIs stop here.**
- **Level 3:** **HATEOAS** (Hypermedia As The Engine Of Application State): responses contain links to what you can do next.

**Example (level 3):**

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

**Why it's a trap:** "stateless" does not mean "no data". Orders are still stored in the database. It means the server does not keep *your session* in its memory, so any instance can answer the next request.

### 2. HTTP basics {#topic-http}

**Think of it like this:** posting a parcel. The label says what to do and where it goes (method and URL), the stickers give extra information (headers), and the content is inside (body). You get back a receipt with a result (status code).

The [React & TypeScript module](react-typescript.md#topic-web-platform) explains the browser side in more detail.

#### Q3. 🟢 What is inside an HTTP request and an HTTP response? {#http-request-response-anatomy}
**Answer:**

- A **request** has a **method** (`POST`), a **URL**, **headers** (name: value pairs) and an optional **body**.
- A **response** has a **status code** (`201`), headers and an optional body.
- **JSON** is text with objects `{}`, arrays `[]`, strings, numbers, booleans and `null`.
- **HTTPS** is HTTP inside an encrypted connection.

A URL has parts:

```text
https://api.shop.com/orders/123?include=items
└scheme┘└───host───┘└───path──┘└────query───┘
```

**Example:**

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

What happens on the way:

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as Spring app
    participant D as Database
    C->>G: POST /orders (HTTPS)
    G->>A: forwards the request
    A->>A: authenticate, validate
    A->>D: INSERT order
    D-->>A: saved
    A-->>G: 201 Created + Location
    G-->>C: 201 Created + Location
```

Run `curl -v https://api.shop.com/products/42` to see all of it ([DevOps Q8](fullstack-devops-k8s.md#curl-verbose-https-request-steps)).

#### Q4. 🟢 Which headers matter for an API, and what is content negotiation? {#headers-content-negotiation}
**Answer:** headers carry information *about* the message.

| Header | Sent by | Meaning |
|---|---|---|
| `Content-Type` | both | Format of **this** body |
| `Accept` | client | Format the client wants back |
| `Authorization` | client | Who is calling |
| `Location` | server | URL of the resource just created |
| `Cache-Control`, `ETag` | server | How to cache it, which version it is |
| `Retry-After` | server | When to try again |

**Content negotiation** means the client says what it prefers (`Accept`, `Accept-Language`, `Accept-Encoding`) and the server picks one. If it cannot produce it: `406 Not Acceptable`. If it cannot read the body sent: `415 Unsupported Media Type`.

**Example:**

```http
GET /orders/123/invoice
Accept: application/pdf        -> 200, Content-Type: application/pdf

POST /orders
Content-Type: text/xml         -> 415 Unsupported Media Type
```

**Why it's a trap:** forgetting `Content-Type: application/json` on a `POST` is a very common cause of `415` in Spring.

### 3. Resources and URLs {#topic-resources}

**Think of it like this:** folders on your computer. A path names a thing (`photos/2024/beach.jpg`); what you do with it (open, delete) is a separate action.

#### Q5. 🟢 How do you model resources and choose HTTP methods and status codes? {#model-resources-http-methods-status}
**Answer:** model **nouns**, not actions: `/orders/123`, not `/getOrder?id=123`. The HTTP method is the verb.

- Use plural nouns for collections: `/orders`, then `/orders/123` for one item.
- Nest to show ownership, at most two levels: `/orders/123/items`.
- An action that does not fit create/read/update/delete (**CRUD**) becomes a sub-resource: `POST /orders/123/cancellation`.
- Return a precise status code ([Q9](#status-code-which-when)), never `200` with an error inside the body.
- Keep the same shape and naming on every endpoint.

**Example:**

```http
GET    /orders/123            -> 200 OK            (read)
POST   /orders                -> 201 Created       Location: /orders/124
PUT    /orders/123            -> 200 OK            (full replace)
PATCH  /orders/123            -> 200 OK            (partial change)
DELETE /orders/123            -> 204 No Content
GET    /orders/999            -> 404 Not Found
POST   /orders {"items": []}  -> 422 Unprocessable Content
```

**Why it's a trap:** URLs copied from the database (`/tbl_order_lines`) tie clients to your tables. Model what the client needs.

#### Q6. 🟢 Path parameter, query parameter or body: what goes where? {#path-vs-query-parameters}
**Answer:**

- **Path** identifies *which* resource: `/products/42`.
- **Query** adjusts *how* you read a collection: filters, sort, page: `/products?category=bike&sort=price`.
- **Body** carries the data to create or change (`POST`, `PUT`, `PATCH`).

**Example:**

```java
@GetMapping("/products/{id}")
ProductResponse one(@PathVariable long id) { ... }

@GetMapping("/products")
List<ProductResponse> search(@RequestParam(required = false) String category,
                             @RequestParam(defaultValue = "20") int size) { ... }
```

**Why it's a trap:** never put secrets or personal data in a URL. URLs end up in access logs, browser history and proxy logs.

### 4. Methods and updates {#topic-methods}

**Think of it like this:** a lift button. Pressing "3rd floor" five times still takes you to the 3rd floor (idempotent). Pressing "order a pizza" five times gets you five pizzas (not idempotent).

#### Q7. 🟢 What do "safe" and "idempotent" mean for HTTP methods? {#safe-idempotent-methods}
**Answer:**

- **Safe:** the request does not change anything on the server. It only reads.
- **Idempotent:** sending it once or many times leaves the server in the same state.

| Method | Use | Safe | Idempotent |
|---|---|---|---|
| `GET` | read | yes | yes |
| `HEAD` | read headers only | yes | yes |
| `OPTIONS` | ask what is allowed | yes | yes |
| `POST` | create, or trigger an action | no | **no** |
| `PUT` | replace (or create at a known URL) | no | yes |
| `PATCH` | partial change | no | not guaranteed |
| `DELETE` | remove | no | yes |

**Example:** `DELETE /orders/123` returns `204`, then `404`. The response differs but the state is the same (the order is gone), so it is still idempotent.

**Why it's a trap:** a `GET` that changes data (`GET /orders/123/cancel`) gets triggered by link previews, crawlers and browser prefetching.

#### Q8. 🟡 What is the difference between `PUT` and `PATCH`, and how do you handle concurrent updates? {#put-patch-handle-concurrent-updates}
**Answer:** `PUT` replaces the whole resource (missing fields are reset); `PATCH` changes only the fields sent (**JSON Merge Patch**, or **JSON Patch** for a list of operations). Both can lose an update when two people edit at once: return an `ETag` (a version tag) on `GET`, require `If-Match` on write, and answer `412 Precondition Failed` if the version moved. This is **optimistic locking** over HTTP: no lock is taken, conflicts are detected.

**Example:**

```http
PUT   /products/42   {"name": "Helmet"}        -> price is now empty
PATCH /products/42   {"name": "Helmet"}        -> price is kept
                     Content-Type: application/merge-patch+json
```

```http
GET /products/42          -> 200, ETag: "7"
PUT /products/42
If-Match: "7"             -> 412 Precondition Failed   (someone else saved version 8)
```

```java
@PutMapping("/products/{id}")
ResponseEntity<ProductResponse> update(@PathVariable long id,
        @RequestHeader("If-Match") String ifMatch, @Valid @RequestBody UpdateProduct body) {
    long expected = Long.parseLong(ifMatch.replace("\"", ""));
    var saved = service.update(id, expected, body);       // throws 412 if the version moved
    return ResponseEntity.ok().eTag("\"" + saved.version() + "\"").body(saved);
}
```

**Why it's a trap:** adding `@Version` in JPA is not enough. If the service loads the latest entity and applies the client's data to it, the version always matches. The **client's** version must be compared.

### 5. Status codes {#topic-status}

**Think of it like this:** traffic lights for programs. 2xx: it worked. 4xx: *you* made a mistake, do not resend the same thing. 5xx: *I* failed, you may try again later.

#### Q9. 🟢 Which status code do you return, and when? {#status-code-which-when}
**Answer:**

| Code | Name | Use it when |
|---|---|---|
| `200` | OK | A read or update worked |
| `201` | Created | A resource was created; add `Location` |
| `202` | Accepted | Work is queued, not finished ([Q25](#long-running-operations-202)) |
| `204` | No Content | It worked and there is nothing to return |
| `301` / `308` | Moved / Permanent Redirect | The URL changed for good; `308` keeps the method |
| `304` | Not Modified | The client's cached copy is still valid |
| `400` | Bad Request | The request cannot be understood (broken JSON, wrong type) |
| `401` | Unauthorized | Not authenticated: who are you? |
| `403` | Forbidden | Authenticated, but not allowed |
| `404` | Not Found | No such resource |
| `405` | Method Not Allowed | The URL exists, not with this method; add `Allow` |
| `409` | Conflict | Clashes with the current state (email already used) |
| `412` | Precondition Failed | `If-Match` does not match |
| `415` | Unsupported Media Type | Body format not accepted |
| `422` | Unprocessable Content | Valid syntax, but it breaks a business rule |
| `428` | Precondition Required | `If-Match` is mandatory and missing |
| `429` | Too Many Requests | Rate limit reached; add `Retry-After` |
| `500` | Internal Server Error | Unexpected bug |
| `502` / `503` / `504` | Gateway / Unavailable / Timeout | See [R1](#http-500-502-503-504) |

**Example:**

```http
POST /orders  {broken json             -> 400
POST /orders  (no token)               -> 401
DELETE /products/42  (normal customer) -> 403
POST /users  {email already used}      -> 409
POST /orders  {"items": []}            -> 422
```

**Why it's a trap:** a `500` for bad input pages the on-call team for a client mistake, and a `200` with `{"error": ...}` is counted as a success by dashboards and caches. Note that Spring returns `400` (not `422`) for a failed `@Valid` by default; either is fine if you are consistent.

### 6. Payload design {#topic-payloads}

**Think of it like this:** a paper form. If everyone writes dates, amounts and empty boxes the same way, nobody has to guess.

#### Q10. 🟡 How do you design the JSON you send and receive? {#payload-design-conventions}
**Answer:**

- **Names:** pick one style (`camelCase`) and keep it.
- **Dates:** ISO 8601 with time zone, in UTC: `2026-03-01T10:15:30Z`.
- **Money:** a decimal **string** (or cents as an integer) plus the currency. Never a floating-point number.
- **Enums:** stable strings (`"SHIPPED"`), not numbers.
- **IDs:** strings or integers, the same everywhere. JavaScript loses precision above 2⁵³.
- **`null` vs absent:** in a merge patch, absent means "do not touch" and `null` means "erase".
- **Lists:** wrap them in an object so you can add fields later: `{ "items": [], "nextCursor": null }`.

**Example:**

```json
// ⛔
{ "date": "03/04/26", "price": 19.989999, "status": 2 }

// ✅
{ "createdAt": "2026-04-03T09:00:00Z",
  "price": { "amount": "19.99", "currency": "EUR" },
  "status": "SHIPPED" }
```

```http
PATCH /customers/42  {}                    -> nothing changes
PATCH /customers/42  {"phone": null}       -> phone is erased
```

**Why it's a trap:** a plain Java record cannot tell "absent" from `null`: both arrive as `null`. For partial updates use `JsonNullable`, or read the JSON tree.

### 7. Building it in Spring {#topic-spring}

**Think of it like this:** a shop counter. The clerk (controller) takes the request and checks the form; the back office (service) does the work; the customer only sees the receipt (DTO), never the internal files (entities).

#### Q11. 🟢 How do you write a REST controller in Spring Boot? {#spring-rest-controller}
**Answer:** `@RestController` marks a class whose methods return data (turned into JSON by Jackson). The controller only translates HTTP ↔ Java; business rules go in a service.

**Example:**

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

More: [`@Controller` vs `@RestController`](spring-architecture.md#controller-vs-restcontroller), [request mapping](spring-architecture.md#request-mapping-params-responseentity).

#### Q12. 🟢 Why return a DTO and not the JPA entity? {#dto-not-entity}
**Answer:** a **DTO** (Data Transfer Object) is a class that only describes what goes over the network. The **entity** describes the database table. Returning the entity:

- turns a column rename into a breaking API change;
- can leak internal fields (`passwordHash`, `costPrice`);
- triggers lazy loading errors or endless loops during JSON serialization;
- on input, lets the client set fields it should not (**mass assignment**).

**Example:**

```java
record OrderResponse(long id, String status, BigDecimal total, Instant createdAt) {
    static OrderResponse from(Order o) {
        return new OrderResponse(o.getId(), o.getStatus().name(), o.getTotal(), o.getCreatedAt());
    }
}
```

More: [Spring Q28](spring-architecture.md#dto-vs-entity-mapping).

#### Q13. 🟢 How do you validate what the client sends? {#validate-request-input}
**Answer:** never trust input, even from your own frontend. Check in layers:

1. **Format**, with Bean Validation annotations on the request DTO and `@Valid` in the controller.
2. **Business rules** in the service (is the product in stock?).
3. **Database constraints** as the last safety net (`UNIQUE`, `NOT NULL`).

Return **all** field errors at once.

**Example:**

```java
record CreateOrder(@NotEmpty List<@Valid Line> items, @Email String contactEmail) {}
record Line(@NotNull Long productId, @Min(1) @Max(100) int quantity) {}
```

```http
POST /orders {"items":[{"productId":42,"quantity":0}], "contactEmail":"abc"}  -> 400
```

**Why it's a trap:** without `@Valid` on the nested element, `Line` rules are silently ignored ([Spring Q30](spring-architecture.md#doesn-valid-automatically-validate-nested)).

### 8. Errors {#topic-errors}

**Think of it like this:** a good error message at a counter: "your form is missing the date", not a shrug, and not a tour of the staff room.

#### Q14. 🟡 What error format do you return, and what must never leak? {#error-format-return-never-leak}
**Answer:** use one consistent format, ideally **RFC 9457 Problem Details** (`application/problem+json`): `type`, `title`, `status`, `detail`, plus your own fields such as `errors[]`. Never leak stack traces, SQL, class names or whether a user exists. Log the details on the server with a **correlation id** (one unique id per request) and return that id so support can find the cause.

**Example:**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.shop.com/problems/validation",
  "title": "Validation failed",
  "status": 400,
  "errors": [ { "field": "items[0].quantity", "message": "must be at least 1" } ],
  "traceId": "8f1c2a"
}
```

#### Q15. 🟢 How do you handle exceptions in one place? {#global-exception-handling}
**Answer:** put a `@RestControllerAdvice` class next to the controllers. It turns exceptions into responses, so controllers contain no `try/catch`. Extending `ResponseEntityExceptionHandler` also formats Spring's own errors (`405`, `415`, broken JSON) as Problem Details.

**Example:**

```java
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    ProblemDetail unexpected(Exception ex) {
        log.error("Unexpected error", ex);                     // full detail in the logs only
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong");
    }
}
```

**Why it's a trap:** a catch-all for `Exception` can swallow Spring Security's `AccessDeniedException` thrown by `@PreAuthorize` and turn a `403` into a `500`. Rethrow it or handle it explicitly. More: [Spring Q31](spring-architecture.md#handle-exceptions-globally-spring-boot).

### 9. Lists: pagination and filtering {#topic-lists}

**Think of it like this:** a long book. You do not photocopy all of it; you read one page and keep a bookmark.

#### Q16. 🟡 Offset or keyset (cursor) pagination: how do you choose? {#offset-keyset-cursor-pagination}
**Answer:** **pagination** means returning a list in slices. Every list endpoint needs it, with a default and a maximum size.

- **Offset** (`?page=3&size=20`, `LIMIT/OFFSET`) is simple and allows jumping to page N. But cost grows with the offset (the database reads and discards the skipped rows), and rows shift when data is inserted, causing duplicates or gaps.
- **Keyset**, or **cursor** (`?after=…`), asks for "the rows after the last one I saw". It stays fast with an index and is stable, but cannot jump to an arbitrary page.

With keyset, always add a unique tie-breaker column (`id`), return an **opaque** `nextCursor` (the client passes it back without reading it) and cap `limit`.

**Example:**

```sql
-- offset: reads 1,000,020 rows to return 20
SELECT * FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 1000000;

-- keyset: jumps straight there through the index
SELECT * FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC LIMIT 20;
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    C->>A: GET /orders?limit=20
    A-->>C: 20 orders + nextCursor "abc"
    C->>A: GET /orders?limit=20&cursor=abc
    A-->>C: 20 orders + nextCursor "def"
    C->>A: GET /orders?limit=20&cursor=def
    A-->>C: 7 orders + nextCursor null (end)
```

#### Q17. 🟢 How do you offer filtering, sorting and field selection? {#filtering-sorting-fields}
**Answer:** use query parameters, and accept only an **allowlist** (a fixed list of accepted values).

- Filter: `?status=PAID&createdAfter=2026-01-01`
- Sort: `?sort=createdAt,desc`
- Select fields (only if clients need it): `?fields=id,total`
- Cap the page size.

**Example:**

```java
private static final Set<String> SORTABLE = Set.of("createdAt", "total");

@GetMapping
List<OrderResponse> list(@RequestParam(required = false) OrderStatus status, Pageable pageable) {
    if (!pageable.getSort().stream().allMatch(o -> SORTABLE.contains(o.getProperty())))
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Unsupported sort field");
    return service.list(status, pageable);
}
```

```properties
spring.data.web.pageable.max-page-size=100
```

**Why it's a trap:** passing `sort` straight to the database lets a caller sort on unindexed or secret columns (`sort=passwordHash`).

### 10. Safe retries {#topic-idempotency}

**Think of it like this:** you send "please pay this bill" and hear nothing back. Did it arrive? A reference number on the bill lets you resend without paying twice.

#### Q18. 🟡 What does idempotency mean for a REST API, and why does `POST` need special handling for it? {#idempotency-rest-api-post-need}
**Answer:** `GET`, `PUT` and `DELETE` are idempotent by definition ([Q7](#safe-idempotent-methods)); `POST` is not. If the network drops after the server processed a `POST`, the client cannot know, retries, and creates a duplicate.

The fix is an **idempotency key**: the client generates a UUID once per logical operation, sends it in a header, and resends the **same** key on every retry. The server stores the key with the result. A known key returns the stored result instead of doing the work again. The same idea protects message consumers ([Messaging Q13](messaging-rabbitmq-kafka.md#consumer-idempotent-even-messaging-system), [Messaging Q14](messaging-rabbitmq-kafka.md#common-idempotency-strategies-message-consumer)).

**Example:**

```http
POST /payments
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7

{ "orderId": 123, "amount": "79.80" }
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    C->>A: POST /payments (key K)
    A->>D: save payment + key K (one transaction)
    A--xC: response lost
    C->>A: retry POST /payments (key K)
    A->>D: key K already there?
    D-->>A: yes, stored response
    A-->>C: same 201, no second charge
```

**Why it's a trap:** "check if the key exists, then insert" has a race: two simultaneous retries both see nothing. Put a `UNIQUE` constraint on the key, so the database lets only one win.

### 11. Performance and limits {#topic-performance}

**Think of it like this:** a bakery. Keep popular bread on the counter (cache), limit how many each person takes (rate limit), and pack it compactly (compression).

#### Q19. 🟡 How do you use HTTP caching and rate limiting on an API? {#http-caching-rate-limiting-api}
**Answer:** **Caching** reuses a previous response. `Cache-Control` says for how long (`max-age`) and who may keep it (`private`: only the user's browser; `public`: shared caches too). Validators (`ETag`, `Last-Modified`) allow a **conditional GET**: "send it only if it changed", answered by an empty `304`. `Vary` says which request headers change the response. Never put per-user data in a shared cache.

**Rate limiting** caps requests per client (per API key or user), usually at the gateway with a **token bucket** (tokens refill at a steady rate, each request spends one). Over the limit: `429` with `Retry-After`. Protect expensive endpoints more tightly.

**Example:**

```http
GET /products/42
-> 200, Cache-Control: public, max-age=60, ETag: "7"

GET /products/42
If-None-Match: "7"
-> 304 Not Modified            (no body)

(after 100 calls in a minute)
-> 429 Too Many Requests, Retry-After: 30
```

The algorithms are compared in [System Design Q78](system-design.md#compare-rate-limiting-algorithms-one), a distributed limiter in [System Design Q79](system-design.md#design-rate-limiter-distributed-system). Avoid a plain fixed window: it allows a 2× burst at the window boundary.

#### Q20. 🟢 How do you make responses smaller and faster? {#compression-http2-payload}
**Answer:**

1. Return less: paginate, and do not send fields nobody reads.
2. **Compress** (gzip or Brotli): JSON often shrinks several times.
3. Use **HTTP/2** (many requests on one connection) or HTTP/3.
4. Avoid "one call per item" from the client: offer a filter such as `?ids=1,2,3`.
5. Put a **CDN** (servers close to users) in front of public reads.

**Example:**

```properties
server.compression.enabled=true
server.compression.mime-types=application/json
server.http2.enabled=true
```

```http
GET /products
Accept-Encoding: gzip     -> 200, Content-Encoding: gzip
```

**Why it's a trap:** most slow APIs are slow because of the database (missing index, **N+1 queries**: one query per row), not because of JSON size. Measure first.

### 12. Security {#topic-security}

**Think of it like this:** an office building. HTTPS is the sealed envelope, authentication is the badge at the door, authorization is which rooms the badge opens.

#### Q21. 🟢 How does a client prove who it is: API key, JWT or OAuth2? {#api-authentication-methods}
**Answer:** **authentication** = who are you; **authorization** = what may you do. Always over **HTTPS**.

| Method | What it is | Typical use |
|---|---|---|
| API key | A long secret per calling application | Server-to-server, partners |
| Session cookie | The server remembers you; the browser sends an id | Web app on the same site |
| **JWT** | A signed token containing claims (user, roles, expiry) | Stateless APIs |
| **OAuth 2.0 / OpenID Connect** | A standard for *obtaining* tokens from an identity provider | "Log in with…", delegated access |

**Example:**

```http
GET /orders
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
```

```properties
# Spring checks the signature, expiry and issuer of each token
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://auth.shop.com
```

**Why it's a trap:** a JWT is **signed, not encrypted**: anyone can read it, so put no secrets inside. Also check the audience ([Security Q10](security.md#exactly-validate-jwt-before-trusting)). More: [OAuth2 and OIDC](security.md#oauth-2-0-openid-connect), [which flow](security.md#oauth2-flow-client), [JWT in Spring](spring-architecture.md#jwt-resource-server-spring).

#### Q22. 🟡 A user is authenticated: what can still go wrong with authorization? {#object-level-authorization-mass-assignment}
**Answer:** the two classic holes:

- **IDOR** (Insecure Direct Object Reference, or BOLA): a user changes `/orders/123` to `/orders/124` and reads someone else's order. Check **ownership** on every object.
- **Mass assignment:** a user adds `"role": "ADMIN"` or `"price": 0` to the body and the server copies it. Bind to a DTO containing only allowed fields.

**Example:**

```java
// ⛔ any logged-in user can read any order
repo.findById(id);

// ✅ only the owner; others get 404, which does not reveal that the order exists
repo.findByIdAndCustomerId(id, currentUser.id())
    .orElseThrow(() -> new OrderNotFoundException(id));
```

**Why it's a trap:** a rule such as "role CUSTOMER may call `/orders/**`" says nothing about *which* order. See [Security Q12](security.md#idor-broken-object-level-authorization).

#### Q23. 🟡 What are CORS and CSRF? {#cors-csrf-basics}
**Answer:**

- **CORS** (Cross-Origin Resource Sharing): a browser blocks JavaScript on `shop.com` from reading a response of `api.shop.com` unless the API allows that origin. For some requests the browser first sends an `OPTIONS` **preflight**.
- **Preflight:** sent for a method other than `GET`/`HEAD`/`POST`, a JSON body or a header such as `Authorization`. The server must answer `2xx` with the allowed origin, methods and headers (`Access-Control-Max-Age` caches the answer), or the real request is never sent.
- **Cookies across sites:** they need `SameSite=None; Secure` (the default is `Lax`), `credentials: "include"` in the browser, and `Access-Control-Allow-Credentials: true` with one explicit origin, never `*`, plus `Vary: Origin`. Browsers may still block third-party cookies; `app.example.com` with `api.example.com` (same site), or one same-origin reverse proxy, avoids the problem.
- **CSRF** (Cross-Site Request Forgery): another site makes your browser send a request, and your **cookies go with it automatically**. You need protection when you authenticate with cookies, not when the client adds a `Bearer` header itself.

**Example:**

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

With Spring Security, also enable `http.cors(Customizer.withDefaults())`, so CORS is handled **before** authentication: a preflight carries no credentials and would get `401`. An error response without CORS headers (often a gateway `502`) shows up as a "CORS error" and hides the real status.

**Why it's a trap:** CORS is **not** server security: `curl` ignores it. More: [Spring Q65](spring-architecture.md#csrf-cors-spring-security).

### 13. Beyond CRUD {#topic-beyond-crud}

**Think of it like this:** a dry cleaner. You do not wait at the counter for your suit; you get a ticket, and you come back or they call you.

#### Q24. 🟡 How do you create or change many items in one call? {#bulk-operations}
**Answer:** offer a bulk endpoint, and decide the failure rule:

- **All or nothing:** one transaction; any invalid item rejects everything. Simplest.
- **Partial success:** return a result for **each** item.

Limit the batch size. For very large imports, use a background job ([Q25](#long-running-operations-202)).

**Example:**

```http
POST /products/batch
[ { "sku": "A1", "name": "Helmet" }, { "sku": "A2" } ]

200 OK
{ "results": [
    { "index": 0, "status": 201, "id": 42 },
    { "index": 1, "status": 422, "error": "name is required" }
] }
```

**Why it's a trap:** answering a plain `200` without per-item results hides failures.

#### Q25. 🟡 How do you expose an operation that takes minutes? {#long-running-operations-202}
**Answer:** do not keep the request open. Answer `202 Accepted` with the URL of a **status resource**, do the work in the background, and let the client poll (ask again) or receive a webhook.

**Example:**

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
    A->>W: queue the job
    A-->>C: 202 + Location /reports/jobs/77
    C->>A: GET /reports/jobs/77
    A-->>C: RUNNING
    W->>A: report ready
    C->>A: GET /reports/jobs/77
    A-->>C: DONE + resultUrl
```

**Why it's a trap:** a job kept only in memory (`@Async` alone) is lost on restart. Persist the job, or use a queue.

#### Q26. 🟢 How do you handle file upload and download? {#file-upload-download}
**Answer:** upload with `multipart/form-data` (a body made of several parts). Set a size limit, check the real file type, never reuse the client's file name as a path, and store files outside the database (object storage). For large files, give the client a **pre-signed URL** (a temporary link to upload directly to storage). **Stream** downloads instead of loading the file in memory.

**Example:**

```java
@PostMapping(value = "/products/{id}/image", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
ResponseEntity<Void> upload(@PathVariable long id, @RequestPart MultipartFile file) { ... }

@GetMapping("/invoices/{id}")
ResponseEntity<Resource> download(@PathVariable long id) {
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"invoice.pdf\"")
            .contentType(MediaType.APPLICATION_PDF)
            .body(storage.load(id));
}
```

```properties
# above this limit -> 413
spring.servlet.multipart.max-file-size=5MB
```

**Large files, the pre-signed flow:**

```text
1. POST /api/uploads {name, size, type}    -> API checks rights, size and type, returns a PUT URL valid 5 min
2. PUT https://bucket.s3.../tmp/uuid       -> the browser uploads straight to storage (multipart, resumable)
3. storage event -> virus scan, check the real content type -> API marks the upload READY
```

If the file must go through Spring, use `MultipartFile.getInputStream()` or `StreamingResponseBody`, never `getBytes()`, and set the same body limit and timeouts on the proxy or Ingress.

**Why it's a trap:** it works in tests with small files, then a few 500 MB uploads at once cause `OutOfMemoryError` and take every other request down with them.

#### Q27. 🔴 What is a webhook, and how do you make it reliable and safe? {#webhooks-design}
**Answer:** a **webhook** is an API call in reverse: *your server calls the client's URL* when something happens. Instead of asking "is it paid yet?" every second, the client is told.

- **Sign** the body with a shared secret (HMAC) so the receiver can verify it came from you.
- Include a timestamp and an event id.
- **Retry** with backoff on failure; delivery is "at least once", so the receiver must ignore duplicates.
- The receiver answers `2xx` quickly and processes afterwards.

**Example:**

```http
POST https://partner.com/hooks/shop
Webhook-Signature: sha256=9b2c...
{ "eventId": "evt_81", "type": "order.paid", "orderId": 123 }
```

```java
boolean isValid(byte[] rawBody, byte[] receivedSignature) throws GeneralSecurityException {
    var mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret, "HmacSHA256"));
    return MessageDigest.isEqual(mac.doFinal(rawBody), receivedSignature);  // constant-time compare
}
```

**Why it's a trap:** verify the **raw bytes** received. Parsing the JSON and writing it again changes spaces or field order and breaks the signature. And if users choose the webhook URL, block internal addresses (**SSRF**: your server is tricked into calling your own private network).

### 14. Contract and documentation {#topic-contract}

**Think of it like this:** an architect's plan. Both the builder and the buyer work from the same drawing.

#### Q28. 🟡 Contract-first or code-first OpenAPI, and how do you keep the React client in sync with the Spring API? {#contract-first-code-first-openapi}
**Answer:** **OpenAPI** is a standard file that describes every endpoint, parameter and response; Swagger UI turns it into clickable documentation.

- **Code-first** generates it from controllers (springdoc-openapi): quick and it follows the code, but the design is driven by Java annotations and reviewed late.
- **Contract-first** writes the file first, reviews it with the consumers, then generates server interfaces and clients (openapi-generator): better for public or multi-team APIs, at the cost of more tooling.

Either way, **generate the TypeScript client and types** from the file in CI (openapi-typescript, Orval) instead of writing them by hand, and add an **OpenAPI diff check** to flag breaking changes.

**Example:**

```text
backend CI:  ./gradlew generateOpenApiDocs  -> openapi.json (artifact)
             oasdiff breaking main.json openapi.json --fail-on ERR
frontend CI: npx openapi-typescript openapi.json -o src/api/schema.d.ts && tsc --noEmit
```

**Why it's a trap:** hand-written TypeScript interfaces compile happily against an API that changed last week; the type safety is an illusion unless the types come from the real contract. More: [springdoc setup](spring-architecture.md#openapi-springdoc).

### 15. Testing {#topic-testing}

**Think of it like this:** checking a vending machine: put in a right coin, a wrong coin and no coin, and check what comes out each time.

#### Q29. 🟡 How do you test a REST API? {#testing-rest-api}
**Answer:** three levels:

1. **Controller tests** (`@WebMvcTest` + `MockMvc`): routes, status codes, validation, JSON shape, security. Fast, the service is mocked.
2. **Integration tests** (`@SpringBootTest` + Testcontainers, which runs a real database in Docker): the whole path.
3. **Contract tests:** check that the API still gives each consumer what it relies on ([Spring Q87](spring-architecture.md#consumer-driven-contract-testing-worth)).

Test the failures, not only the happy path: `400`, `401`, `403`, `404`, `409`.

**Example:**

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

More: [Spring Q75](spring-architecture.md#webmvctest-mockmvc-mockitobean).

### 16. Evolving the API {#topic-evolution}

**Think of it like this:** renovating a shop that stays open. You add a new door before closing the old one.

#### Q30. 🔴 How do you evolve an API without breaking clients? {#evolve-api-breaking-clients}
**Answer:** clients you cannot redeploy (mobile apps, partners) depend on your JSON.

- **Compatible** changes need no new version: a new optional field, a new endpoint. Clients must be **tolerant readers** that ignore unknown fields.
- **Breaking** changes: removing or renaming a field, changing its type or meaning, adding a required parameter. Never do them in place.
- When a break is unavoidable, **version**: in the path (`/v2/orders`: visible, easy to route) or in a header (stable URL, less discoverable). It is the last resort, because you then maintain two versions.

The **deprecation lifecycle**: add the new → announce (`Deprecation` and `Sunset` headers, changelog) → measure who still calls the old one → remove. The same discipline applies to message schemas ([Messaging Q28](messaging-rabbitmq-kafka.md#schema-evolution-matter-messages-tools)).

**Example:**

```http
GET /v1/customers/7 -> {"name": "Ann", "fullName": "Ann"}      # step 1: serve both
                       Deprecation: @1798761600                # deprecated since 2027-01-01
                       Sunset: Thu, 01 Jul 2027 00:00:00 GMT   # will stop working
GET /v2/customers/7 -> {"fullName": "Ann"}
```

**Why it's a trap:** bumping the version for every change forces all clients to migrate for something that was compatible. Also, a new **enum value** can break a client that switches on it.

### 17. Running in production {#topic-production}

**Think of it like this:** a phone call to a supplier. You hang up if nobody answers, you do not redial every second, and you keep a note of each call.

#### Q31. 🟡 How do timeouts, retries and circuit breakers protect an API? {#timeouts-retries-circuit-breaker}
**Answer:**

- **Timeout:** stop waiting. Without one, slow calls pile up until no thread is left.
- **Retry:** try again, only for idempotent calls and temporary errors, with **backoff** (wait longer each time) and **jitter** (a random delay, so clients do not retry together).
- **Circuit breaker:** after many failures, stop calling for a while and fail fast.
- **Fallback:** a reduced answer (products without recommendations).

**Example:**

```java
var httpClient = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(1)).build();
var factory = new JdkClientHttpRequestFactory(httpClient);
factory.setReadTimeout(Duration.ofSeconds(2));
var client = RestClient.builder().requestFactory(factory).build();

@CircuitBreaker(name = "reco", fallbackMethod = "noRecommendations")   // Resilience4j
@Retry(name = "reco")
List<Product> recommendations(long id) { ... }
```

**Why it's a trap:** retries at several layers multiply: 3 × 3 × 3 = 27 calls to a service that is already struggling. More: [System Design R24](system-design.md#retry-storm-backoff-jitter-circuit-breaker), [Resilience4j](spring-architecture.md#resilience4j-retry-timelimiter-bulkhead-ratelimiter).

#### Q32. 🟢 What do you log and measure on an API? {#api-logging-metrics}
**Answer:**

- **Logs** (what happened): method, route, status, duration, correlation id. Never passwords, tokens or card numbers.
- **Metrics** (how much): request rate, error rate and latency, per route. Watch **p95/p99** (the time under which 95% or 99% of requests finish), not the average.
- **Traces** (where the time went): one request followed across services.
- **Health checks** so the platform knows whether to send traffic.

**Example:**

```properties
management.endpoints.web.exposure.include=health,prometheus
```

```text
POST /orders 201 143ms traceId=8f1c2a
```

`/actuator/prometheus` needs the `micrometer-registry-prometheus` dependency; do not expose it publicly. See [Observability](observability.md).

#### Q33. 🟢 What does an API gateway do? {#api-gateway-role}
**Answer:** a **gateway** is the single front door placed before your services. It routes requests and handles what every API needs: TLS, token checks, rate limiting, logging, sometimes caching. Keep business rules out of it.

**Example:**

```text
client -> gateway -> /products/**  -> catalogue service
                  -> /orders/**    -> order service
                  -> /payments/**  -> payment service
```

More: [System Design Q18](system-design.md#api-gateway-centralize-put-front).

### 18. Alternatives to REST {#topic-alternatives}

**Think of it like this:** vehicles. A car (REST) suits most trips, but sometimes you need a van or a motorbike.

#### Q34. 🔴 REST, GraphQL or gRPC? {#rest-vs-graphql-vs-grpc}
**Answer:**

| | REST | GraphQL | gRPC |
|---|---|---|---|
| Idea | Resources and HTTP | The client asks for exactly the fields it wants | Call a remote function |
| Format | JSON | JSON | Protocol Buffers (binary) |
| Good for | Public APIs, standard CRUD | Many screens needing different data | Fast service-to-service calls |
| Watch out | Too much or too little data per call | Caching is harder; expensive queries | Browsers need a proxy (gRPC-Web) |

**Example:**

```graphql
query { order(id: 123) { status items { name quantity } } }
```

```protobuf
service Orders { rpc GetOrder (OrderId) returns (Order); }
```

More: [System Design Q7](system-design.md#rest-grpc-graphql-paginate-large).

#### Q35. 🟡 How do you push updates from the server to the client? {#push-updates-sse-websocket}
**Answer:** in plain REST the client always speaks first. Options:

- **Polling:** ask every few seconds. Simplest, wasteful.
- **SSE** (Server-Sent Events): the server keeps one HTTP response open and sends messages one way. Good for notifications and progress.
- **WebSocket:** two-way channel. Good for chat, games, collaboration.
- **Webhook:** server to server ([Q27](#webhooks-design)).

**Example:**

```java
@GetMapping(value = "/orders/{id}/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
SseEmitter follow(@PathVariable long id) { return notifications.subscribe(id); }
```

**Scaling it:** these connections are long-lived. With several instances, a message produced on instance A must reach a user connected to instance B: use a **pub/sub** channel between them (Redis, Kafka, a STOMP broker relay). Check the Ingress idle timeout and the connections per instance, let clients reconnect (SSE does it itself, with `Last-Event-ID`), and use virtual threads or WebFlux so idle connections do not each hold a thread.

More: [Spring Q37](spring-architecture.md#websocket-sse-spring).

### 19. Design exercise {#topic-design}

**Think of it like this:** an exam that uses everything above at once.

#### Q36. 🔴 Design the REST API of a product search with facets. {#design-rest-search-api-facets}
**Answer:** **facets** are the filters with counts shown beside search results ("Decathlon (412)"). The search is here backed by **Elasticsearch** (ES), a search engine.

- `GET`: a search is a read, cacheable and shareable by URL.
- Explicit parameters. **Never** expose the raw Elasticsearch query to the client: a layer **translates** parameters into the ES query, validates them (`size` ≤ 100, sort from an allowlist), blocks query syntax injection, and adds **permission** filters on the server.
- The response holds results, facets and pagination.
- `total`: beyond 10,000, ES returns `relation: gte` by default (`track_total_hits`); show "more than 10,000" rather than pay for the exact count.
- Opaque cursor (ES `search_after` values encoded in base64).
- A **timeout** on the ES call and a degraded response (without facets) rather than an error if the cluster is slow.
- Log every search (query, result count, latency): it is the raw material for improving relevance.

**Example:**

```http
GET /api/products/search?q=electric+bike&brand=decathlon&brand=btwin&price_min=300&price_max=1500&sort=relevance&size=24&cursor=eyJzIjpbMTIuMyw0Ml19
```

```json
{
  "total": { "value": 1342, "relation": "eq" },
  "items": [ { "sku": "8529", "title": "Folding electric bike", "price": { "amount": "899.00", "currency": "EUR" },
               "highlight": { "title": "Folding <mark>electric bike</mark>" } } ],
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

## 🎯 Real-world scenarios {#scenarios}

The scenarios follow the order of the topics. Say your own diagnosis before opening each answer.

### S1. Two back-office users edit the same customer and one of them silently loses their changes {#concurrent-edits-silently-overwrite}
- **Symptoms:** A support agent updates the address, a colleague updates the phone number a minute later from a tab opened earlier; the address is back to the old value. No error anywhere.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Classic lost update: the UI sends the full object with `PUT` (or a `PATCH` built from stale state), last write wins. Nothing in the request says which version the client edited.
- **Example:**

  ```http
  GET /customers/42        -> 200, ETag: "7"
  PATCH /customers/42
  If-Match: "7"            -> 412 Precondition Failed if someone saved version 8 meanwhile
  ```

- **Resolution:** Return an `ETag` (entity version, e.g. JPA `@Version`) on `GET`, require `If-Match` on `PUT`/`PATCH`, answer `412` on mismatch (`428` if missing), and let the UI show a reload/merge dialog. Send only changed fields with `PATCH`.
- **Prevention:** Optimistic locking as the default for editable resources, an integration test with two concurrent updates, and API guidelines that make `If-Match` mandatory on writes.

</details>

### S2. A partner sends a slightly wrong request and the on-call is paged for `500` errors {#invalid-input-returns-500}
- **Symptoms:** A spike of `500` on `POST /orders` from one client. The logs show `NullPointerException` and `DataIntegrityViolationException`.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** No input validation: a missing field reaches the service or the database and fails there. The client mistake is reported as a server bug, and the client cannot tell what to fix.
- **Example:**

  ```http
  POST /orders {"items": [{"quantity": 1}]}   -> 500  (productId is null)
  ```

- **Resolution:** Add Bean Validation and `@Valid` (nested elements too), and a `@RestControllerAdvice` returning `400` Problem Details with the field names.
- **Prevention:** A controller test per invalid case, and an alert that separates `4xx` from `5xx`.

</details>

### S3. A list endpoint gets slower every month and sometimes returns duplicate items {#list-endpoint-gets-slower-every}
- **Symptoms:** Page 1 is fast, deep pages take seconds, and clients occasionally see the same item twice across pages.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Offset pagination on a growing table, ordered by a non-unique column. Check `EXPLAIN` for a large sort/skip and the `ORDER BY` columns.
- **Resolution:** Switch to keyset pagination on an indexed `(created_at, id)`, return `nextCursor`, cap the page size, and keep offset only for small admin lists.
- **Prevention:** Review rule: any list endpoint needs a stable total order, a max `limit` and a load test with deep pages.

</details>

### S4. A mobile client on a flaky network is charged twice for one checkout {#retried-post-double-payment}
- **Symptoms:** Two `payment` rows a few seconds apart, same amount and cart; the access log shows two `POST /payments` from the same device, the first one ending in a client-side timeout.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The first request succeeded on the server but the response was lost; the client (or a proxy/SDK) retried. `POST` is not idempotent and the server has no way to know it's the same intent.
- **Example:**

  ```http
  POST /payments
  Idempotency-Key: 4f1c2b9e-...

  # server: INSERT INTO idempotency(key, request_hash, response) ... ON CONFLICT (key) DO NOTHING
  # replay with same key  -> return stored response, no new charge
  # same key, other body  -> 422
  ```

- **Resolution:** Refund the duplicate; require an `Idempotency-Key` header on money-moving `POST`s, store key + request hash + response in the same transaction as the payment (unique constraint), replay the stored response on retry, expire keys after 24–48 h.
- **Prevention:** Idempotency keys mandatory in the API guidelines for side-effecting `POST`s, a chaos test that drops responses and retries, and pass the key through to the payment provider (they support it too).

</details>

### S5. A partner's nightly sync turns into a retry storm that degrades the API for everyone {#partner-retry-storm-429}
- **Symptoms:** At 02:00 traffic jumps 20×, almost all from one API key; most responses are `429`, yet the request rate keeps rising and p99 for other clients triples.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Rate limiting works, but the partner's client retries every `429` immediately and in parallel. The limiter itself (and auth, logging, TLS) still costs CPU on every rejected call, so rejections alone don't protect the service.
- **Example:**

  ```http
  HTTP/1.1 429 Too Many Requests
  Retry-After: 30
  RateLimit-Policy: 100;w=60
  RateLimit: remaining=0, reset=30
  ```

- **Resolution:** Short term: lower that key's quota and block at the gateway/WAF (cheapest layer). Then send `Retry-After` and `RateLimit` headers, and agree with the partner on exponential backoff with jitter, a concurrency cap and a bulk/export endpoint instead of thousands of small calls.
- **Prevention:** Per-client quotas enforced at the edge, a documented retry contract in the API guide, an alert on `429` rate per key, and an SDK that implements backoff correctly.

</details>

### S6. A customer reports seeing another customer's order {#user-reads-another-users-order}
- **Symptoms:** A user changed the number in `/orders/1042` and saw someone else's name and address. Every request was authenticated and returned `200`.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** IDOR: the endpoint checks that the caller is logged in, not that the order is theirs. Search the access logs for one user reading many sequential ids.
- **Example:**

  ```java
  repo.findById(id);                                  // ⛔
  repo.findByIdAndCustomerId(id, currentUser.id());   // ✅ -> 404 for others
  ```

- **Resolution:** Filter by owner in the query, audit every endpoint taking an id, and treat it as a data breach (inform security and privacy teams).
- **Prevention:** An automated test "user B cannot read user A's resource" for each endpoint. Random ids (UUID) slow guessing down but do **not** replace the check.

</details>

### S7. A field rename ships on Friday and the mobile app crashes for every user still on last month's version {#renamed-field-breaks-mobile-app}
- **Symptoms:** Web works (deployed in lockstep), but Android/iOS crash reports spike: `NullPointerException` parsing `customerName`, now `fullName`.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Diff the OpenAPI spec between the two releases (`oasdiff breaking old.yaml new.yaml`). Mobile clients can't be force-upgraded: any removed/renamed field, new required request field, or narrowed enum is a breaking change for weeks.
- **Example:**

  ```text
  error  response-property-removed  GET /customers/{id}  200  'customerName'
  ```

- **Resolution:** Roll forward by re-adding `customerName` (serve both fields), then deprecate it with a `Deprecation`/`Sunset` header and remove only once analytics show old app versions below an agreed threshold.
- **Prevention:** Breaking-change check on the spec in CI (fails the build), consumer-driven contract tests with the mobile team, expand → migrate → contract as the rule for any field change.

</details>

### S8. One slow partner service makes the whole API stop answering {#slow-dependency-exhausts-threads}
- **Symptoms:** The delivery-estimate provider slows down to 60 s. Soon `GET /products`, which never calls it, times out too.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** The outbound call has no timeout. Every server thread (or database connection, if the call is made inside a transaction) is stuck waiting. A thread dump shows them all in the same HTTP client call.
- **Example:**

  ```text
  "http-nio-8080-exec-197" RUNNABLE
      at java.net.SocketInputStream.read(...)
      at com.shop.delivery.DeliveryClient.estimate(...)
  ```

- **Resolution:** Set connect and read timeouts, add a circuit breaker with a fallback ("estimate unavailable"), and move the call outside the transaction.
- **Prevention:** No outbound client without a timeout, a test that simulates a slow dependency, and an alert on pool and thread usage.

</details>

## 🛠️ Practice exercises {#exercises}

Write your answer before opening the solution.

### E1. Design the endpoints of a shopping cart
A customer can see their cart, add a product, change a quantity, remove a product and check out.

<details markdown="1">
<summary>Show a solution</summary>

```http
GET    /cart                      -> 200
POST   /cart/items                -> 201   {"productId": 42, "quantity": 1}
PATCH  /cart/items/{itemId}       -> 200   {"quantity": 3}
DELETE /cart/items/{itemId}       -> 204
POST   /orders                    -> 201   {"cartId": "c1"}  + Idempotency-Key
```

`/cart` needs no id: it belongs to the authenticated user, which also removes an IDOR risk. Checkout creates an **order** (a noun), not `/cart/checkout`.

</details>

### E2. Pick the status code
1. The JSON has a missing bracket. 2. The token is expired. 3. A customer calls an admin endpoint. 4. Ordering 5 helmets when 2 are in stock. 5. A CSV import accepted for later processing. 6. The payment provider does not answer in time.

<details markdown="1">
<summary>Show a solution</summary>

1. `400` 2. `401` 3. `403` 4. `409` (conflicts with current stock; `422` is defensible) 5. `202` 6. `504` if you are acting as a gateway, or `503` with `Retry-After`. Never a `200`.

</details>

### E3. Make a payment retry-safe
`POST /payments` currently charges on every call. Change it so that a retry never charges twice.

<details markdown="1">
<summary>Show a solution</summary>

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
    var payment = service.payOnce(key, body);   // inserts the key first; a duplicate returns the stored result
    return ResponseEntity.status(HttpStatus.CREATED).body(payment);
}
```

Also: scope the key per customer, reject the same key with a different body (`422`), and send the key to the payment provider, since their call cannot be rolled back by your transaction.

</details>

### E4. Rename a field without breaking anyone
`phone` must become `mobilePhone` in the customer resource.

<details markdown="1">
<summary>Show a solution</summary>

1. **Expand:** return both fields; accept both on input.
2. **Announce:** changelog, `deprecated: true` in OpenAPI, `Deprecation`/`Sunset` headers.
3. **Migrate:** consumers switch; measure who still sends `phone`.
4. **Contract:** remove `phone` once usage is zero or below the agreed threshold.

</details>

## 🗣️ Reported interview questions

Questions reported from real interviews, grouped by topic. Each has a short model answer: expand it with the detailed questions and scenarios above, and say the answer aloud.

### HTTP & API design

#### R1. What is the difference between HTTP 500, 502, 503 and 504? {#http-500-502-503-504}
**Answer:** **500 Internal Server Error**: the server hit an unexpected bug or unhandled exception. **502 Bad Gateway**: a gateway/proxy got an *invalid* response from the upstream (the app crashed, or closed the connection). **503 Service Unavailable**: the server is *deliberately or temporarily* unable to serve (overloaded, starting up, in maintenance, circuit open); usually with `Retry-After`. **504 Gateway Timeout**: the gateway got *no response in time* from the upstream (slow app, DB, downstream call). Diagnosis: 500 → application logs; 502/504 → compare proxy timeouts vs app latency, check upstream health; 503 → capacity, readiness, rate limiting. 5xx should be retried with backoff only when the call is idempotent.

#### R2. How do you design a scalable REST API? {#design-scalable-rest-api}
**Answer:** Make it **stateless** (no server session, so any instance can serve any request and you scale horizontally behind a load balancer). Model resources and use correct verbs/status codes; **paginate** every collection (keyset for big data) and allow field selection/filters; make writes **idempotent** (`Idempotency-Key`) so clients can retry; use **HTTP caching** (`ETag`, `Cache-Control`) and a CDN for reads; add **rate limiting** and timeouts; keep handlers non-blocking or bounded, and offload slow work to a queue (return `202 Accepted` + status URL). Scale the data tier too (indexes, read replicas, cache), version the API, compress responses, and observe it (latency percentiles, error rate, saturation). Measure first: the bottleneck is usually the database, not the controller.

## 🎤 Oral quiz {#oral-quiz}

Answer each question **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Then re-read the linked question and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall.

1. [Q1](#what-is-api-rest). What is a REST API, and how does it differ from RPC over HTTP?
2. [Q3](#http-request-response-anatomy). Describe everything in an HTTP request and response.
3. [Q5](#model-resources-http-methods-status). How do you model resources and choose methods?
4. [Q7](#safe-idempotent-methods). Which methods are safe, which are idempotent, and why does it matter?
5. [Q8](#put-patch-handle-concurrent-updates). `PUT` vs `PATCH`, and how do you handle concurrent updates?
6. [Q9](#status-code-which-when). `401` vs `403`, `400` vs `409` vs `422`?
7. [Q10](#payload-design-conventions). How do you send dates, money and `null`?
8. [Q12](#dto-not-entity). Why not return the JPA entity?
9. [Q14](#error-format-return-never-leak). What does an error response look like?
10. [Q16](#offset-keyset-cursor-pagination). Offset or keyset pagination?
11. [Q18](#idempotency-rest-api-post-need). How do you make a `POST` safe to retry?
12. [Q19](#http-caching-rate-limiting-api). How do you use HTTP caching and rate limiting?
13. [Q22](#object-level-authorization-mass-assignment). What is IDOR?
14. [Q23](#cors-csrf-basics). CORS vs CSRF?
15. [Q25](#long-running-operations-202). How do you expose a ten-minute operation?
16. [Q27](#webhooks-design). How do you design a reliable webhook?
17. [Q28](#contract-first-code-first-openapi). Contract-first or code-first?
18. [Q29](#testing-rest-api). What do you test on an API?
19. [Q30](#evolve-api-breaking-clients). How do you evolve an API without breaking clients?
20. [Q31](#timeouts-retries-circuit-breaker). Timeouts, retries, circuit breaker: what does each do?
21. [Q34](#rest-vs-graphql-vs-grpc). REST, GraphQL or gRPC?

## 📌 Cheat-sheet {#cheat-sheet}

- **REST** — resources with URLs, standard methods, stateless. *Level 2 (methods + status codes) is the usual target.*
- **HTTP** — method + URL + headers + body; status + headers + body. *`Content-Type` describes this body, `Accept` asks for a format.*
- **URLs** — plural nouns; path = which one, query = how to read. *No secrets in URLs.*
- **Methods** — `GET` safe; `PUT`/`DELETE` idempotent; `POST` neither.
- **Concurrency** — `ETag` + `If-Match` → `412`. *Compare the client's version.*
- **Status codes** — `201`+`Location`, `202` queued, `401` who are you, `403` not allowed, `409` conflict, `429` slow down. *Never `200` for an error.*
- **Payloads** — ISO 8601 UTC, money as string + currency, enum strings, lists wrapped in an object.
- **Spring** — `@RestController`, record DTOs, `@Valid`, `@RestControllerAdvice`.
- **Errors** — RFC 9457 `problem+json` + correlation id. *Never leak stack traces.*
- **Lists** — always paginate; keyset for big tables with a unique tie-breaker; allowlist sort fields.
- **Retries** — `Idempotency-Key` + `UNIQUE` constraint.
- **Performance** — `Cache-Control`/`ETag` → `304`, gzip, rate limit → `429` + `Retry-After`.
- **Security** — HTTPS, check ownership of every object, bind to DTOs. *CORS is a browser rule; CSRF concerns cookies.*
- **Beyond CRUD** — bulk with per-item results, `202` + status URL, streamed files, signed webhooks.
- **Contract** — OpenAPI, generated clients, diff check in CI.
- **Testing** — `MockMvc` for HTTP behaviour, Testcontainers for the whole path, contract tests for consumers.
- **Evolution** — additive changes, tolerant readers, `Deprecation`/`Sunset`. *Version only when a break is unavoidable.*
- **Production** — timeouts everywhere, retry with backoff and jitter, circuit breaker, p95/p99 per route.
- **Alternatives** — GraphQL for flexible reads, gRPC between services, SSE/WebSocket to push.
