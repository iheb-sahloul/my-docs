# React & TypeScript

This module is ordered as a **learning path**: start at the top if you are new, jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the expert / internals question (🔴).

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario, `R` = question reported from real interviews.

## 🧭 Study path

Follow the topics in this order; each one builds on the previous.

1. [The web platform: browser, HTML, HTTP](#topic-web-platform) — Q1–Q5
2. [JavaScript essentials](#topic-javascript) — Q6–Q12, R6, R8–R9
3. [Asynchronous JavaScript](#topic-async) — Q13–Q15, R4–R5, R7
4. [TypeScript basics](#topic-typescript) — Q16–Q23, R3
5. [React basics: JSX, components, props, lists](#topic-react-basics) — Q24–Q28, R10
6. [State and events](#topic-state-events) — Q29–Q34, R12
7. [Forms](#topic-forms) — Q35–Q36, R2
8. [Effects and refs](#topic-effects) — Q37–Q43, R1
9. [Sharing logic and state: custom hooks, context, reducer](#topic-sharing) — Q44–Q48, R11
10. [Styling](#topic-styling) — Q49–Q51
11. [Routing](#topic-routing) — Q52
12. [Data fetching and server state](#topic-data) — Q53–Q57
13. [Client state libraries](#topic-state-libraries) — Q58–Q59
14. [Errors, Suspense and React 19](#topic-errors-suspense) — Q60–Q62
15. [Rendering and performance](#topic-performance) — Q63–Q69
16. [Advanced TypeScript in React](#topic-typescript-react) — Q70–Q74
17. [Testing](#topic-testing) — Q75–Q78
18. [Accessibility and internationalisation](#topic-a11y-i18n) — Q79–Q81
19. [Frontend security](#topic-security) — Q82–Q84
20. [Tooling, build and deployment](#topic-tooling) — Q85–Q88
21. [Next.js and rendering strategies](#topic-nextjs) — Q89–Q92
22. [Architecture and design exercises](#topic-architecture) — Q93, R13–R14

Then practise with the [real-world scenarios](#scenarios), the [oral quiz](#oral-quiz) and the [cheat-sheet](#cheat-sheet).

## 📘 Core topics (beginner → expert)

### 1. The web platform: browser, HTML, HTTP {#topic-web-platform}

**Think of it like this:** HTML is the walls of a house, CSS is the paint, JavaScript is the electricity. The browser is the builder that reads the plans and can rewire things while you live there.

```html
<button class="primary">Pay</button>   <!-- structure -->
<style>.primary { color: white; background: navy; }</style>   <!-- look -->
<script>document.querySelector('button').onclick = () => alert('Paid');</script>  <!-- behaviour -->
```

#### Q1. 🟢 What happens between typing a URL and seeing a React page? {#url-to-rendered-page}
**Answer:**

1. **DNS** turns the domain name into an IP address.
2. The browser opens a secure connection (**TCP + TLS**, the "S" in HTTPS) and sends an **HTTP request**.
3. The server, or a **CDN** (a network of servers close to users), answers with HTML.
4. The browser reads the HTML and builds the **DOM** (Document Object Model: the page as a tree of objects). It reads CSS and builds the **CSSOM** (the style rules).
5. DOM + CSSOM → **layout** (where each box goes) → **paint** (pixels).
6. The browser downloads and runs JavaScript. In a client-rendered React app the HTML is almost empty, and React builds the DOM now.

**Example:**

```html
<!-- index.html of a React app built with Vite -->
<body>
  <div id="root"></div>                          <!-- empty: the user sees nothing yet -->
  <script type="module" src="/src/main.tsx"></script>
</body>
```

```tsx
// main.tsx: React fills the empty div
createRoot(document.getElementById('root')!).render(<App />);
```

**Why it's a trap:** people say "React loads the page". The browser does; React only starts after its JavaScript has been downloaded and run. That is why bundle size matters, and why some apps render HTML on the server ([Q91](#spa-ssr-ssg-react-server)).

#### Q2. 🟢 What is the DOM, and why doesn't React ask you to edit it by hand? {#dom-declarative-vs-imperative}
**Answer:** The DOM is the live tree of objects the browser draws. Plain JavaScript edits it **imperatively**: "find this element, change its text, add this class". React is **declarative**: you describe what the screen should look like for the current data, and React works out which DOM changes to make. You change the data; the screen follows. The benefit: the screen cannot drift from the data because you forgot one update.

**Example:**

```js
// Imperative: you must remember every place to update
count++;
document.querySelector('#count').textContent = count;
document.querySelector('#badge').hidden = count === 0;
```

```tsx
// Declarative: describe the result once
return (
  <>
    <span>{count}</span>
    {count > 0 && <Badge />}
  </>
);
```

**Why it's a trap:** editing the DOM by hand inside a React app (`element.innerHTML = ...`) is overwritten or breaks on the next render. When you really need the DOM (focus, scroll, a chart library), use a ref ([Q42](#dom-ref-focus-measure)).

#### Q3. 🟢 What do you need to know about HTTP as a frontend developer? {#http-basics-methods-status}
**Answer:** HTTP is a request and a response. A request has a **method**, a URL, **headers** and sometimes a body.

| Method | Meaning | Safe to repeat? |
|---|---|---|
| `GET` | read | yes |
| `POST` | create / do something | no |
| `PUT` | replace | yes |
| `PATCH` | change a part | not guaranteed |
| `DELETE` | remove | yes |

"Safe to repeat" is called **idempotent**: doing it twice gives the same state as once. Status codes by family: `2xx` success, `3xx` redirect, `4xx` the client's mistake (`400` invalid, `401` not logged in, `403` not allowed, `404` not found, `409` conflict, `429` too many requests), `5xx` the server's mistake.

**Example:**

```ts
const res = await fetch('/api/orders', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ productId: 42, qty: 1 }),
});
if (res.status === 409) showMessage('This item was just sold out');
```

**Why it's a trap:** a double click on "Pay" sends two `POST`s. Disabling the button helps the user, but only the server can guarantee one payment (an idempotency key, see [REST API](rest-api.md)).

#### Q4. 🟡 What is CORS, and why does my request work in Postman but fail in the browser? {#cors-browser-same-origin}
**Answer:** An **origin** is scheme + domain + port (`https://app.example.com:443`). The browser's **same-origin policy** stops a page from *reading* responses from another origin, so an evil site cannot read your bank data with your cookies. **CORS** is how a server says "this other origin may read me", with the `Access-Control-Allow-Origin` header. For requests that are not "simple" (JSON body, custom header, `PUT`, `DELETE`), the browser first sends an `OPTIONS` **preflight** to ask permission. Postman is not a browser, so it applies none of this. The fix is on the **server** (or a dev proxy), never in React code.

**Example:**

```ts
// vite.config.ts: in development, the browser only talks to localhost:5173
export default defineConfig({
  server: { proxy: { '/api': 'http://localhost:8080' } },
});
```

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

**Why it's a trap:** `mode: 'no-cors'` seems to "fix" the error but gives you an unreadable response. CORS also is not authentication: it protects users of browsers, not your API from scripts.

#### Q5. 🟢 Cookies, `localStorage` and `sessionStorage`: what is the difference? {#cookies-localstorage-sessionstorage}
**Answer:**

| | Sent to the server automatically | Lives until | Readable by JavaScript |
|---|---|---|---|
| Cookie | yes, with every matching request | its expiry date | yes, unless `HttpOnly` |
| `localStorage` | no | deleted | yes |
| `sessionStorage` | no | the tab closes | yes |

Use cookies with `HttpOnly; Secure; SameSite` for sessions, `localStorage` for harmless preferences (theme), `sessionStorage` for one-tab drafts. `localStorage` only stores strings.

**Example:**

```ts
localStorage.setItem('prefs', JSON.stringify({ theme: 'dark' }));
const prefs = JSON.parse(localStorage.getItem('prefs') ?? '{}');
```

**Why it's a trap:** anything JavaScript can read, injected JavaScript can steal. Do not put tokens in `localStorage` without weighing that ([Q83](#token-storage-auth-frontend)).

### 2. JavaScript essentials {#topic-javascript}

**Think of it like this:** a variable is a label stuck on a box, not the box itself. Two labels can be on the same box, so a change through one is visible through the other.

```js
const cart = { items: 1 };
const sameCart = cart;      // second label, same box
sameCart.items = 2;
console.log(cart.items);    // 2
```

#### Q6. 🟢 `var`, `let`, `const`: what is the difference, and what is hoisting? {#var-let-const-hoisting}
**Answer:** `const` cannot be **reassigned**, `let` can. Both exist only inside the `{ }` block where they are declared. `var` is old: it ignores blocks and belongs to the whole function. **Hoisting** means declarations are known from the top of their scope: a `var` read too early gives `undefined`; a `let` or `const` read too early throws (the "temporal dead zone"); a `function` declaration can be called before it appears. Use `const` by default, `let` when you must reassign, never `var`.

**Example:**

```js
console.log(a); // undefined  (var is hoisted, not yet assigned)
var a = 1;

console.log(b); // ReferenceError
let b = 1;

const user = { name: 'Lina' };
user.name = 'Sam';     // allowed: const protects the label, not the content
user = {};             // TypeError: reassignment
```

**Why it's a trap:** "`const` makes it immutable" is false. For that you copy instead of mutating ([R12](#react-reset-state-avoid-mutating-state-what-happens-on-update)).

#### Q7. 🟢 What are scope and closures? {#scope-closures}
**Answer:** **Scope** is where a variable is visible. A **closure** is a function that remembers the variables around it, even after the outer function has finished. It is everywhere in React: every event handler and effect is a closure over the values of one render.

**Example:**

```js
function makeCounter() {
  let count = 0;                 // private: nobody outside can touch it
  return () => ++count;          // this function "closes over" count
}

const next = makeCounter();
next(); // 1
next(); // 2
```

**Why it's a trap:** a closure keeps the value *it was created with access to*. In React each render creates new variables, so an old function still sees old values: the stale closure ([Q40](#stale-closure-useeffect-dependency-array)).

#### Q8. 🟡 How does `this` work, and why are arrow functions different? {#this-arrow-functions}
**Answer:** In a normal function, `this` is decided by **how the function is called**: `obj.method()` → `obj`; a plain call → `undefined` in modules and strict mode; `new Fn()` → the new object. An **arrow function** has no `this` of its own: it uses the one from the place where it was written. React function components do not use `this` at all, which removes a whole family of bugs.

**Example:**

```js
const timer = {
  name: 'tea',
  start()  { setTimeout(function () { console.log(this?.name); }, 10); }, // not timer: called by the timer
  start2() { setTimeout(() => console.log(this.name), 10); },             // 'tea': arrow keeps this
};

const { start2 } = timer;
start2(); // TypeError: this is undefined, the method lost its object
```

**Why it's a trap:** passing `obj.method` as a callback detaches it. Write `() => obj.method()` or use `bind`.

#### Q9. 🟢 What are destructuring, spread, rest, `?.` and `??`? {#destructuring-spread-optional-chaining}
**Answer:** **Destructuring** takes values out of an object or array into variables. **Spread** (`...x` on the right) copies the content into a new object or array. **Rest** (`...x` on the left) collects what remains. `?.` stops and returns `undefined` when something is missing. `??` gives a fallback only for `null` or `undefined`.

**Example:**

```js
const product = { id: 1, name: 'Pen', price: 0, stock: { qty: 3 } };

const { name, ...others } = product;          // name = 'Pen', others = {id, price, stock}
const cheaper = { ...product, price: 1 };     // copy, then override
const list = [...[1, 2], 3];                  // [1, 2, 3]

product.supplier?.email;                      // undefined, no crash
product.price || 10;                          // 10  (wrong: 0 is a real price)
product.price ?? 10;                          // 0   (right)
```

**Why it's a trap:** spread is a **shallow** copy. `cheaper.stock` is the same object as `product.stock`; copy each level you change.

#### Q10. 🟢 Which array methods do you need every day? {#array-methods-map-filter-reduce}
**Answer:**

| Method | Returns | Changes the original? |
|---|---|---|
| `map` | a new array, same length | no |
| `filter` | the items that pass | no |
| `find` | the first item that passes | no |
| `some` / `every` | `true` / `false` | no |
| `reduce` | one value built from all | no |
| `toSorted`, `toReversed` | a sorted / reversed copy | no |
| `push`, `splice`, `sort`, `reverse` | various | **yes** |

In React, state must not be changed in place, so prefer the "no" rows.

**Example:**

```js
const cart = [{ name: 'Pen', price: 2, qty: 3 }, { name: 'Bag', price: 30, qty: 1 }];

cart.map(i => i.name);                               // ['Pen', 'Bag']
cart.filter(i => i.price > 10);                      // [Bag]
cart.reduce((sum, i) => sum + i.price * i.qty, 0);   // 36
cart.toSorted((a, b) => a.price - b.price);          // new array
```

**Why it's a trap:** `[10, 1, 5].sort()` gives `[1, 10, 5]`, because it compares text. Always pass a comparator for numbers.

#### Q11. 🟡 What are prototypes and classes in JavaScript? {#prototypes-classes}
**Answer:** Every object has a hidden link to another object, its **prototype**. When a property is not found on the object, JavaScript looks up that chain. `class` is a nicer way to write this: methods are stored once on the prototype and shared by all instances. In modern React you rarely write classes; error boundaries are the main exception ([Q60](#react-error-boundaries-catch-explicitly)).

**Example:**

```js
class Animal {
  #name;                                   // private field
  constructor(name) { this.#name = name; }
  speak() { return `${this.#name} makes a sound`; }
}
class Dog extends Animal {
  speak() { return super.speak() + ': woof'; }
}

const d = new Dog('Rex');
Object.hasOwn(d, 'speak');                 // false: it lives on the prototype
d.speak();                                 // 'Rex makes a sound: woof'
```

**Why it's a trap:** JavaScript classes look like Java classes but are prototypes underneath: methods can be replaced at runtime, and `this` still depends on the call ([Q8](#this-arrow-functions)).

#### Q12. 🟢 How do ES modules work (`import` / `export`)? {#es-modules-import-export}
**Answer:** Each file is a **module** with its own scope. It shares things with `export` and uses others with `import`. A file has any number of **named** exports and at most one **default** export. `import()` (with parentheses) loads a module later, on demand: this is the base of code splitting ([Q61](#suspense-enable-code-splitting)).

**Example:**

```ts
// money.ts
export const format = (n: number) => `${n.toFixed(2)} €`;
export default function total(items: number[]) { return items.reduce((a, b) => a + b, 0); }

// cart.ts
import total, { format } from './money';
const { jsPDF } = await import('jspdf');   // downloaded only when this line runs
```

**Why it's a trap:** "barrel" files (`index.ts` that re-exports everything) look tidy but can pull the whole folder into your bundle.

#### R6. 🟢 Loose (`==`) vs strict (`===`) equality: what differs, and is there a performance impact? {#loose-vs-strict-equality}
**Answer:** `===` compares value **and type**. `==` first **converts** the types, with surprising rules. Always use `===`; the one accepted exception is `x == null`, which means "null or undefined". The speed difference is negligible: choose for correctness. `Object.is` is like `===` but treats `NaN` as equal to `NaN` and `-0` as different from `0`; React uses it to compare state.

**Example:**

```js
0 == '0';              // true
[] == false;           // true
null == undefined;     // true
0 === '0';             // false
NaN === NaN;           // false
Object.is(NaN, NaN);   // true
({}) === ({});         // false: two different objects
```

#### R8. 🟡 What happens when you deep clone with `JSON.parse(JSON.stringify(obj))`? {#deep-clone-json-parse-stringify-pitfalls}
**Answer:** It works only for plain JSON data. `undefined`, functions and symbols **disappear**; `Date` becomes a string; `Map` and `Set` become `{}`; `NaN` and `Infinity` become `null`; class instances lose their methods; circular references and `BigInt` **throw**. Use the built-in `structuredClone` (handles dates, maps, sets and cycles, but not functions or class prototypes). Often the best answer is not to deep clone at all: copy only the path you change.

**Example:**

```js
const src = { when: new Date(), tags: new Set(['a']), note: undefined };

JSON.parse(JSON.stringify(src)); // { when: '2026-01-01T…', tags: {} }   note is gone
structuredClone(src);            // Date and Set preserved

const next = { ...state, user: { ...state.user, name: 'Sam' } }; // copy only what changes
```

#### R9. 🟡 How do you optimise large `map`/`filter`/`reduce` operations? {#optimise-large-map-filter-reduce}
**Answer:** **Measure first**: a few thousand items rarely matter. Then: replace a lookup inside a loop by a `Map` (O(n²) → O(n)); stop early with `find`/`some`; merge several passes into one loop if profiling says so; memoise the result so it is not recomputed on every render; move very heavy work to a **Web Worker** (a background thread); and do not *display* 10,000 rows ([Q68](#large-data-table-becomes-noticeably)).

**Example:**

```js
// Slow: for each order, scan all users
orders.map(o => ({ ...o, user: users.find(u => u.id === o.userId) }));

// Fast: build the index once
const byId = new Map(users.map(u => [u.id, u]));
orders.map(o => ({ ...o, user: byId.get(o.userId) }));
```

### 3. Asynchronous JavaScript {#topic-async}

**Think of it like this:** a single cook. While the pasta boils he does not stare at the pot: he chops onions, and comes back when the timer rings.

```js
console.log('1. put water on');
setTimeout(() => console.log('3. pasta ready'), 0);
console.log('2. chop onions');
```

#### Q13. 🟢 What are promises and `async`/`await`? {#promises-async-await}
**Answer:** A **promise** is a value that will arrive later. It is **pending**, then **fulfilled** (with a result) or **rejected** (with an error). `async`/`await` is a readable way to use promises: `await` pauses that function (not the whole page) until the promise settles, and errors are caught with `try`/`catch`.

**Example:**

```js
async function loadProfile(id) {
  try {
    const user = await getUser(id);
    const orders = await getOrders(user.id);   // needs user: must wait
    return { user, orders };
  } catch (e) {
    console.error('Loading failed', e);
    throw e;                                    // do not swallow errors
  }
}
```

**Why it's a trap:** forgetting `await` gives you a promise instead of the value (`if (isAdmin())` is always true), and its error is never caught by your `try`.

#### Q14. 🟡 `Promise.all`, `allSettled`, `race`, `any`: when do you use each? {#promise-all-allsettled-race}
**Answer:** Start independent requests **together**; awaiting them one by one creates a "waterfall".

| Method | Finishes when | Use for |
|---|---|---|
| `all` | all succeed, or the first fails | everything is required |
| `allSettled` | all are done, success or not | optional widgets |
| `race` | the first is done | a timeout |
| `any` | the first success | several mirrors |

**Example:**

```js
// 2 s + 2 s = 4 s
const a = await getUser();
const b = await getOrders();

// 2 s in total
const [user, orders] = await Promise.all([getUser(), getOrders()]);

const results = await Promise.allSettled([getNews(), getWeather()]);
results.filter(r => r.status === 'fulfilled').map(r => r.value);
```

**Why it's a trap:** `array.forEach(async ...)` does not wait at all. Use `for...of` (one by one) or `await Promise.all(array.map(...))` (together).

#### Q15. 🟢 How do you use `fetch` correctly: errors, cancellation, timeout? {#fetch-errors-abort}
**Answer:** `fetch` rejects only when the request cannot be done (network down, CORS, abort). A `404` or `500` is a **successful** promise: check `res.ok`. To cancel, pass an `AbortSignal`: from an `AbortController`, or `AbortSignal.timeout(ms)`.

**Example:**

```ts
async function getJson(url: string, signal?: AbortSignal) {
  const res = await fetch(url, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

const controller = new AbortController();
getJson('/api/products', controller.signal);
controller.abort();                                   // the promise rejects with AbortError

getJson('/api/products', AbortSignal.timeout(5000));  // give up after 5 s
```

**Why it's a trap:** without the `res.ok` check, an error page is parsed as data and crashes far away with a confusing message.

#### R4. 🟡 Explain the JavaScript event loop and how async tasks run. {#js-event-loop-async-tasks}
**Answer:** JavaScript runs on **one thread** with a **call stack**. The browser handles timers and network in the background and puts your callback in a queue when done. The **event loop** works like this: when the stack is empty, run **all microtasks** (promise `.then`, code after `await`), then **one macrotask** (`setTimeout`, click, network event), then possibly repaint, and start again.

**Example:**

```js
console.log('A');
setTimeout(() => console.log('B'), 0);          // macrotask
Promise.resolve().then(() => console.log('C')); // microtask
console.log('D');
// A D C B
```

**Why it's a trap:** a long loop blocks everything: no clicks, no repaint. `setTimeout(fn, 0)` is not "now", and endless microtasks also prevent repainting. Split long work or use a Web Worker.

#### R5. 🟢 Debouncing vs throttling: what is the difference and when do you use each? {#debounce-vs-throttle}
**Answer:** **Debounce**: wait until events **stop** for N ms, then run once (a search box). **Throttle**: run **at most once** every N ms while events keep coming (scroll, mouse move). Debounce when only the final value matters; throttle when you want regular updates.

**Example:**

```js
function debounce(fn, ms) {
  let id;
  return (...args) => { clearTimeout(id); id = setTimeout(() => fn(...args), ms); };
}

function throttle(fn, ms) {
  let last = 0;
  return (...args) => { if (Date.now() - last >= ms) { last = Date.now(); fn(...args); } };
}
```

In React, a debounced function must stay the same between renders: debounce the **value** with a hook instead ([R13](#design-reusable-form-dropdown-debounce-hook)).

#### R7. 🟡 How do you debug complex async code, and how would you write a custom event emitter? {#debug-async-code-custom-event-emitter}
**Answer:** **Debugging:** use `async`/`await` for readable stack traces; set breakpoints and "pause on exceptions"; log a request id to follow one flow; look for a missing `await`, `forEach` with `async`, and responses arriving out of order; check the Network tab. An **event emitter** lets parts of a program subscribe to named events.

**Example:**

```js
class Emitter {
  #h = new Map();
  on(e, fn) {
    if (!this.#h.has(e)) this.#h.set(e, new Set());
    this.#h.get(e).add(fn);
    return () => this.off(e, fn);                    // returns "unsubscribe"
  }
  off(e, fn)     { this.#h.get(e)?.delete(fn); }
  once(e, fn)    { const off = this.on(e, (...a) => { off(); fn(...a); }); return off; }
  emit(e, ...a)  { [...(this.#h.get(e) ?? [])].forEach(fn => fn(...a)); } // copy: safe to unsubscribe
}
```

### 4. TypeScript basics {#topic-typescript}

**Think of it like this:** types are labels on kitchen jars. They stop you from putting salt in the sugar jar *while you cook*. Nobody checks the labels once the cake is served: types disappear when the code runs.

```ts
let sugarGrams: number = 100;
sugarGrams = 'a lot';   // error in the editor, before running anything
```

#### Q16. 🟢 What is TypeScript, and what are the basic types? {#typescript-basic-types-inference}
**Answer:** TypeScript is JavaScript plus **types**, checked before the code runs, then removed. Basic types: `string`, `number`, `boolean`, `null`, `undefined`, arrays (`string[]`), tuples (`[string, number]`) and objects. You often do not write them: TypeScript **infers** them from the value. Write types for function parameters and public contracts, let inference do the rest.

**Example:**

```ts
let city = 'Paris';                         // inferred: string
const roles: string[] = [];
const point: [number, number] = [48.8, 2.3];

function total(price: number, qty = 1): number {
  return price * qty;
}
total('3');                                 // error: string is not number
```

**Why it's a trap:** types give **no runtime protection**. Data from an API can be anything ([S1](#app-crashes-production-runtime-type), the scenario).

#### Q17. 🟢 How do you type objects and functions? {#typing-objects-functions}
**Answer:** Describe an object's shape with `type` or `interface`. `?` marks an optional property, `readonly` forbids reassignment. A function type lists parameters and return value. TypeScript uses **structural typing**: any object with the right shape is accepted, whatever its name.

**Example:**

```ts
type Product = {
  readonly id: number;
  name: string;
  description?: string;                      // string | undefined
};

type Formatter = (p: Product) => string;
const label: Formatter = p => `${p.name} (#${p.id})`;

const fromApi = { id: 1, name: 'Pen', color: 'blue' };
label(fromApi);                              // OK: it has at least id and name
```

**Why it's a trap:** structural typing means `UserId` and `OrderId`, both `string`, can be swapped without any error.

#### Q18. 🟢 What are unions and narrowing? {#unions-narrowing}
**Answer:** A **union** (`A | B`) means "one of these". Before using something specific to `A`, you **narrow**: check which one you have with `typeof`, `in`, `===`, `instanceof` or `Array.isArray`. TypeScript follows your `if`s.

**Example:**

```ts
type Status = 'idle' | 'loading' | 'error';       // only these three words

function format(id: string | number) {
  if (typeof id === 'number') return id.toFixed(0); // here: number
  return id.toUpperCase();                          // here: string
}

type Card = { last4: string };
type Paypal = { email: string };
const show = (m: Card | Paypal) => ('email' in m ? m.email : `**** ${m.last4}`);
```

**Why it's a trap:** `value!` (non-null assertion) and `value as X` silence the compiler without checking anything. Narrow instead.

#### Q19. 🟢 What are generics? {#generics-basics}
**Answer:** A **generic** is a type with a blank to fill in later, written `<T>`. It keeps the link between input and output: "whatever type goes in, the same comes out". Without it you would use `any` and lose the information. `extends` limits what `T` can be.

**Example:**

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
first([1, 2]);        // number | undefined
first(['a']);         // string | undefined

function byId<T extends { id: number }>(items: T[], id: number) {
  return items.find(i => i.id === id);   // T is guaranteed to have id
}
```

**Why it's a trap:** a `<T>` used only once (`parse<T>(s: string): T`) checks nothing: it is a disguised `as T`.

#### Q20. 🟡 Which utility types should you know? {#utility-types-partial-pick-omit}
**Answer:** Built-in helpers that derive a new type from an existing one, so you do not copy fields by hand.

| Utility | Result |
|---|---|
| `Partial<T>` / `Required<T>` | all fields optional / required |
| `Pick<T, K>` / `Omit<T, K>` | keep / remove some fields |
| `Record<K, V>` | object with keys `K` and values `V` |
| `Readonly<T>` | no reassignment |
| `ReturnType<F>`, `Awaited<P>` | what a function returns / a promise gives |

**Example:**

```ts
type User = { id: string; name: string; password: string };

type PublicUser = Omit<User, 'password'>;
type UserPatch  = Partial<Pick<User, 'name' | 'password'>>;
type ByCountry  = Record<'fr' | 'tn', PublicUser[]>;
type Loaded     = Awaited<ReturnType<typeof getUser>>;
```

**Why it's a trap:** `Omit` only changes the **type**. The object still contains the password at runtime: the server must not send it.

#### Q21. 🟢 TypeScript `interface` vs `type`: what's the practical difference, and when do you pick one over the other? {#typescript-interface-type-practical-pick}
**Answer:** For an object shape they do almost the same. Differences: `interface` can be declared twice and **merges** (useful to extend a library's types) and uses `extends`; `type` can also name unions, tuples, intersections (`A & B`) and mapped or conditional types. A common rule: `interface` for object contracts meant to be extended, `type` for everything else. Being consistent matters more than the choice.

**Example:**

```ts
interface User { id: string }
interface Admin extends User { role: 'admin' }
interface Window { appVersion: string }          // merges with the global Window

type Status = 'idle' | 'loading' | 'error';      // only type can do this
type Audited = User & { updatedAt: Date };
```

#### R3. 🟢 `type` vs `interface` in TypeScript. {#type-interface-typescript}
**Answer:** The short version to say aloud: both describe shapes; `interface` extends and merges; `type` also does unions and compositions. Full answer: [Q21](#typescript-interface-type-practical-pick).

#### Q22. 🟢 Why is `unknown` considered safer than `any` in TypeScript? {#unknown-considered-safer-any-typescript}
**Answer:** `any` switches type checking **off**: everything is allowed, including nonsense. `unknown` accepts any value but lets you do **nothing** with it until you check what it is. Use `unknown` for data you do not control: parsed JSON, an API response, the error in a `catch`.

**Example:**

```ts
function shout(x: any)      { return x.toUpperCase(); }   // compiles, crashes with a number
function safeShout(x: unknown) {
  if (typeof x === 'string') return x.toUpperCase();      // the check is mandatory
  return '';
}

try { pay(); }
catch (e) {                                               // e is unknown in strict mode
  const message = e instanceof Error ? e.message : 'Unknown error';
}
```

**Why it's a trap:** `any` spreads silently: one `any` from `JSON.parse` makes everything derived from it unchecked.

#### Q23. 🟡 Which `tsconfig` options matter? {#tsconfig-strict-options}
**Answer:** `tsconfig.json` configures the compiler. The key one is `strict: true`, which includes `strictNullChecks` (you must handle `null`/`undefined`) and `noImplicitAny`. Also useful: `noUncheckedIndexedAccess` (`array[0]` may be `undefined`), `jsx: "react-jsx"`, and `paths` for import aliases. Vite removes types **without checking them**: run `tsc --noEmit` in CI.

**Example:**

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "jsx": "react-jsx",
    "module": "esnext",
    "moduleResolution": "bundler",
    "noEmit": true
  },
  "include": ["src"]
}
```

**Why it's a trap:** "the app runs, so types are fine". Without a type-check step in CI, type errors reach production.

### 5. React basics: JSX, components, props, lists {#topic-react-basics}

**Think of it like this:** components are LEGO bricks. You build small bricks (a button, a price), snap them into bigger ones (a product card), and reuse them everywhere. Props are the options you choose when you take a brick.

```tsx
const Price = ({ value }: { value: number }) => <strong>{value} €</strong>;
const Card = () => <article><h2>Pen</h2><Price value={2} /></article>;
```

#### Q24. 🟢 What is a component, and how do components compose with `children`? {#component-composition-children}
**Answer:** A **component** is a function that receives **props** and returns what to show. Its name starts with a capital letter. You build screens by putting components inside each other. The special prop `children` is whatever you write between the opening and closing tags: it lets a component be a frame for any content. React prefers this **composition** over inheritance.

**Example:**

```tsx
function Panel({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      {children}
    </section>
  );
}

<Panel title="Your cart">
  <CartList />
  <CheckoutButton />
</Panel>
```

**Why it's a trap:** never declare a component *inside* another component ([S4](#every-keystroke-form-field-loses), the scenario).

#### Q25. 🟢 What is JSX, and what does it actually compile to? {#jsx-compile}
**Answer:** **JSX** is HTML-like syntax inside JavaScript. A build tool turns each tag into a function call that returns a **plain object** describing what you want (type and props). It is not a DOM node; React creates DOM nodes later. That explains the rules: `{ }` holds any JavaScript expression; use `className` and `htmlFor`; return one root (or a fragment `<>…</>`); a lowercase tag is an HTML element, a capitalised one is your component.

**Example:**

```jsx
// what you write
const el = <Button color="blue">Save</Button>;

// what is emitted (React 17+)
import { jsx as _jsx } from 'react/jsx-runtime';
const el2 = _jsx(Button, { color: 'blue', children: 'Save' });

// the result: { type: Button, props: { color: 'blue', children: 'Save' }, key: null }
```

**Why it's a trap:** `if` and `for` are statements, so they cannot go inside `{ }`: use `? :`, `&&` or `map`.

#### Q26. 🟢 How do you render conditionally? {#conditional-rendering}
**Answer:** With ordinary JavaScript: an early `return`, the ternary `cond ? a : b`, or `cond && a`. `null`, `undefined` and booleans render nothing. Removing an element also destroys its state; to only hide it, use CSS or `<Activity>` ([Q43](#activity-useeffectevent)).

**Example:**

```tsx
function Orders({ loading, orders }: { loading: boolean; orders: Order[] }) {
  if (loading) return <Spinner />;
  return (
    <>
      {orders.length === 0 ? <p>No orders yet</p> : <OrderList orders={orders} />}
      {orders.length > 0 && <ExportButton />}
    </>
  );
}
```

**Why it's a trap:** `{count && <Badge />}` shows a `0` on screen when `count` is 0, because `0` is a value React prints. Write `count > 0 && …`.

#### Q27. 🟢 What's the difference between props and state, and why does data flow "down" only? {#props-state-data-flow-down}
**Answer:** **Props** are what a component *receives* from its parent: read-only. **State** is what a component *owns* and can change; changing it redraws the component. Data goes **down** (parent → child) through props. To talk back, the child calls a function the parent passed down. So for any value on screen you can find the single component that owns it.

**Example:**

```tsx
function Parent() {
  const [count, setCount] = useState(0);               // owned by Parent
  return <Child count={count} onAdd={() => setCount(c => c + 1)} />;
}

function Child({ count, onAdd }: { count: number; onAdd: () => void }) {
  // count++;                                          // never modify props
  return <button onClick={onAdd}>{count}</button>;     // data down, event up
}
```

**Why it's a trap:** copying a prop into state creates two versions of the truth ([Q41](#copying-prop-local-state-via)).

#### Q28. 🟢 Why does React re-render, and how do keys affect reconciliation of a list? {#react-re-render-keys-affect}
**Answer:** A **render** is React calling your component to get the new description. It happens when the component's state changes, a context it reads changes, or its **parent re-renders** (even if props are equal). React then compares the new description with the old one (**reconciliation**) and changes only what differs in the DOM. In a list, the **`key`** tells React which item is which between two renders. Use a stable id from your data.

**Example:**

```jsx
{items.map((item, index) => <Row key={index} item={item} />)}   // fragile: position is not identity
{items.map(item => <Row key={item.id} item={item} />)}          // stable
```

**Why it's a trap:** index keys look fine until you delete or reorder: then the text typed in row 1 appears in row 2.

#### R10. 🟡 What is the difference between a React node, element and component, and what are Fragments, Portals and `forwardRef` for? {#react-node-element-component-fragments-portals-forwardref}
**Answer:**

- **Component**: a function that returns UI (`Button`).
- **Element**: the object describing one use of it (`<Button />`).
- **Node**: anything React can render: element, string, number, `null`, array.
- **Fragment** (`<>…</>`): group without an extra DOM tag; use `<Fragment key={…}>` in lists.
- **Portal** (`createPortal`): render somewhere else in the DOM (a modal in `body`), while context and events still behave as if it were in place.
- **`forwardRef`**: let a parent reach a child's DOM node. Since React 19, `ref` is a normal prop, so new code does not need it.

**Example:**

```tsx
function Modal({ children }: { children: React.ReactNode }) {
  return createPortal(<div role="dialog">{children}</div>, document.body);
}

// React 19: ref is just a prop
function TextInput({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}
```

### 6. State and events {#topic-state-events}

**Think of it like this:** state is a whiteboard. You do not repaint the room: you write a new value, and React photographs the board again. Each photo (render) shows the values at that moment.

```tsx
const [likes, setLikes] = useState(0);
return <button onClick={() => setLikes(likes + 1)}>{likes}</button>;
```

#### Q29. 🟢 What are hooks, and what problem did they solve versus class components? {#hooks-problem-solve-class-components}
**Answer:** **Hooks** are functions starting with `use` that give a function component memory (`useState`), side effects (`useEffect`) and more. Before them, you needed classes, where one feature (subscribe, then unsubscribe) was split across several lifecycle methods. With hooks the related code stays together, and you can move it into your own **custom hook** and reuse it.

**Example:**

```tsx
// Class: one concern in two places
componentDidMount()    { chat.subscribe(this.props.id, this.onMsg); }
componentWillUnmount() { chat.unsubscribe(this.props.id, this.onMsg); }

// Hooks: together and reusable
function useChat(id: string, onMsg: (m: string) => void) {
  useEffect(() => {
    chat.subscribe(id, onMsg);
    return () => chat.unsubscribe(id, onMsg);
  }, [id, onMsg]);
}
```

#### Q30. 🟢 How do events work in React? {#events-handling}
**Answer:** Pass a function to `onClick`, `onChange`, `onSubmit`… React gives it an event object that behaves like the browser's. Pass the function, do not call it. `event.preventDefault()` stops the browser's default action (a form reloading the page); `event.stopPropagation()` stops the event from **bubbling** up to parents. Internally React listens once at the root and dispatches.

**Example:**

```tsx
function Row({ id, onOpen, onDelete }: Props) {
  return (
    <li onClick={() => onOpen(id)}>
      Order {id}
      <button onClick={e => { e.stopPropagation(); onDelete(id); }}>Delete</button>
    </li>
  );
}
```

**Why it's a trap:** `onClick={remove(id)}` runs during render, not on click. Write `onClick={() => remove(id)}`.

#### Q31. 🟡 When does state update, and what is batching? {#state-updates-batching-functional}
**Answer:** `setX` does not change the variable you already have. It asks React to **render again** with the new value. Inside one render the value is a fixed **snapshot**. React **batches** several updates made together into one render. When the next value depends on the previous one, pass a function: `setX(prev => …)`.

**Example:**

```tsx
function onClick() {             // count is 0
  setCount(count + 1);
  setCount(count + 1);
  console.log(count);            // 0: still the old snapshot
}                                // result: 1

function onClickFixed() {
  setCount(c => c + 1);
  setCount(c => c + 1);
}                                // result: 2
```

**Why it's a trap:** reading state right after setting it, to send it to the server, sends the old value. Compute the new value in a variable and use that.

#### R12. 🟡 How do you reset a component's state, why must state never be mutated, and what happens inside React when state updates? {#react-reset-state-avoid-mutating-state-what-happens-on-update}
**Answer:** **Reset:** change the component's `key`; React throws the old one away and creates a new one. **Never mutate:** React compares with `Object.is`; if you push into the same array, it is "the same value" and nothing may redraw. Create a new object or array. **What happens:** `setState` schedules a render → React calls the component → compares old and new element trees → **commits** the changes to the DOM → layout effects → the browser paints → `useEffect`s run.

**Example:**

```tsx
setTodos([...todos, todo]);                                  // add
setTodos(todos.filter(t => t.id !== id));                    // remove
setTodos(todos.map(t => t.id === id ? { ...t, done: true } : t)); // change one
setForm({ ...form, address: { ...form.address, city } });    // nested: copy each level

<ProfileForm key={userId} />                                 // new user = fresh form
```

For deeply nested state, the `immer` library lets you write mutations on a draft.

#### Q32. 🟡 What are the Rules of Hooks, and why can't a hook be called conditionally? {#rules-hooks-hook-called-conditionally}
**Answer:** Call hooks only at the **top level** of a component or custom hook: never in an `if`, a loop, a nested function or after an early `return`. React does not know hooks by name; it knows them by **order**: "the 1st state, the 2nd state". If a condition skips one, all the following ones get the wrong data. (`use` is the exception: [Q62](#react-19-actions-useactionstate-useoptimistic).)

**Example:**

```jsx
function Profile({ showBio }) {
  if (showBio) {
    const [bio, setBio] = useState('');   // wrong: the order now depends on a prop
  }
  const [name, setName] = useState('');   // sometimes 1st, sometimes 2nd
}
// Fix: always declare, and put the condition in the JSX
```

**Why it's a trap:** it may work until the day the condition changes while the page is open. Enable the `react-hooks/rules-of-hooks` lint rule.

#### Q33. 🟢 `useState` vs `useRef`: when do you reach for each? {#usestate-useref-each}
**Answer:** Changing **state** redraws the screen: use it for what the user sees. A **ref** (`useRef`) is a box `{ current }` that survives renders and whose change redraws **nothing**: use it for a timer id, a DOM node, or a value you only need in handlers.

**Example:**

```tsx
function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);                 // shown → state
  const timer = useRef<number | undefined>(undefined);       // not shown → ref
  const [running, setRunning] = useState(false);

  function toggle() {
    if (running) clearInterval(timer.current);
    else timer.current = window.setInterval(() => setElapsed(e => e + 1), 1000);
    setRunning(!running);
  }
  return <button onClick={toggle}>{elapsed}s</button>;
}
```

**Why it's a trap:** showing `ref.current` on screen gives a stale display, because nothing redraws.

#### Q34. 🟡 What's "prop drilling", and how do you decide between lifting state up and colocating it? {#prop-drilling-decide-lifting-state}
**Answer:** **Colocate**: keep state in the lowest component that needs it. **Lift it up** to the closest common parent only when two components must share it. **Prop drilling** is passing a value through layers that do not use it. Before adding a library, try **composition** (pass the ready-made element as `children`), then Context ([Q47](#performance-pitfall-react-context-become)).

**Example:**

```jsx
// Drilling: Layout and Sidebar only forward `user`
<Layout user={user} />  →  <Sidebar user={user} />  →  <Avatar user={user} />

// Composition: they do not need to know `user`
<Layout sidebar={<Sidebar><Avatar user={user} /></Sidebar>} />
```

**Why it's a trap:** lifting everything "just in case" makes the whole app re-render and couples unrelated components.

### 7. Forms {#topic-forms}

**Think of it like this:** a controlled input is a dictation (React writes every letter); an uncontrolled input is a paper form (you read it when the user hands it in).

```tsx
<input value={name} onChange={e => setName(e.target.value)} />  // controlled
<input name="name" defaultValue="" />                           // uncontrolled
```

#### Q35. 🟢 What's the difference between a controlled and an uncontrolled form input? {#controlled-uncontrolled-form-input}
**Answer:** **Controlled**: the value lives in React state (`value` + `onChange`). You can validate or format while the user types; each keystroke re-renders. **Uncontrolled**: the value lives in the DOM; you read it on submit with `FormData` or a ref. Start uncontrolled for simple submit forms; control the fields whose value you need while typing.

**Example:**

```tsx
// Controlled
const [email, setEmail] = useState('');
<input type="email" value={email} onChange={e => setEmail(e.target.value)} />

// Uncontrolled: read once
<form onSubmit={e => {
  e.preventDefault();
  const data = new FormData(e.currentTarget);
  login(String(data.get('email')));
}}>
  <label>Email <input type="email" name="email" required /></label>
  <button>Sign in</button>
</form>
```

**Why it's a trap:** `value={user?.name}` starts `undefined` (uncontrolled) and then becomes a string: React warns. Use `value={user?.name ?? ''}`. A `value` without `onChange` makes a field you cannot type in.

#### R2. 🟢 Controlled vs uncontrolled components. {#controlled-uncontrolled-components}
**Answer:** To say aloud: controlled = React state is the source of truth, easy validation, more re-renders; uncontrolled = the DOM holds the value, cheaper for big forms (React Hook Form works this way). Full answer: [Q35](#controlled-uncontrolled-form-input).

#### Q36. 🟡 How do you build a large form in React without re-render and validation problems? {#build-large-form-react-re}
**Answer:** Use **React Hook Form**: inputs stay uncontrolled, so typing does not re-render the whole form. Write the rules once as a **schema** (Zod) and get both the runtime check and the TypeScript type from it. Show errors after the field loses focus or on submit. Put the server's `400` errors back on the matching fields. The server must validate again: it is the only trustworthy check.

**Example:**

```tsx
const schema = z.object({
  email: z.email(),
  age: z.coerce.number().int().min(18),
});

const { register, handleSubmit, setError, formState: { errors, isSubmitting } } =
  useForm({ resolver: zodResolver(schema), mode: 'onBlur' });

const onSubmit = async (values: z.infer<typeof schema>) => {
  const res = await signUp(values);
  if (res.status === 409) setError('email', { message: 'Already registered' });
};

<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register('email')} aria-invalid={!!errors.email} />
  {errors.email && <p role="alert">{errors.email.message}</p>}
  <button disabled={isSubmitting}>Sign up</button>
</form>
```

**Why it's a trap:** one `useState` object for fifty fields feels fine in a demo and lags in production. Client-only validation is skipped by anyone calling the API directly. React 19 Actions cover simple forms ([Q62](#react-19-actions-useactionstate-useoptimistic)).

### 8. Effects and refs {#topic-effects}

**Think of it like this:** rendering is drawing a picture; an **effect** is plugging something in once the picture is on the wall (a socket, a timer). Whatever you plug in, you must unplug.

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);   // plug in
  return () => clearInterval(id);       // unplug
}, []);
```

#### Q37. 🟢 What is the component lifecycle, and how does `useEffect` express it? {#component-lifecycle-mount-update-unmount}
**Answer:** A component **mounts** (appears), **updates** (renders again) and **unmounts** (disappears). With hooks, think "keep this in sync" instead of lifecycle methods. The **dependency array** says when to synchronise again:

| Written | The effect runs |
|---|---|
| `useEffect(fn)` | after every render |
| `useEffect(fn, [])` | after mount only |
| `useEffect(fn, [a, b])` | after mount and when `a` or `b` change |

The returned **cleanup** runs before the next run and on unmount. In development, **StrictMode** mounts, unmounts and mounts again to reveal missing cleanups.

**Example:**

```tsx
useEffect(() => {
  const room = chat.join(roomId);   // runs for roomId = 'a'
  return () => room.leave();        // leaves 'a' before joining 'b'
}, [roomId]);
```

**Why it's a trap:** dependencies are not a list you choose: they are every prop, state or local value the effect reads.

#### Q38. 🟢 When does logic belong in an event handler and when in `useEffect`? {#logic-belong-event-handler-useeffect}
**Answer:** Ask **why** the code runs. The user did something → **event handler**. The component is on screen and must stay in sync with something outside React (server, socket, timer, browser API) → **effect**. The value can be computed from props or state → **just compute it** during render: no state, no effect.

**Example:**

```tsx
function Cart({ items }: { items: Item[] }) {
  const total = items.reduce((s, i) => s + i.price, 0);  // computed

  const order = () => api.post('/orders', items);        // user action

  useEffect(() => {                                      // outside world
    const ws = new WebSocket('wss://example.com/stock');
    return () => ws.close();
  }, []);

  return <button onClick={order}>Pay {total} €</button>;
}
```

**Why it's a trap:** "when `submitted` becomes true, send the form" in an effect adds a render, hides the cause, and can send twice.

#### Q39. 🟢 Why does `useEffect` need a cleanup function, and what happens if you skip it for a subscription? {#useeffect-need-cleanup-function-happens}
**Answer:** An effect can run many times, and the component will one day disappear. The function it returns undoes what it did. Without it, each run **adds** another timer or listener, and they all keep running after the component is gone: duplicated messages, wasted memory and battery.

**Example:**

```jsx
useEffect(() => {
  const onResize = () => setWidth(window.innerWidth);
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}, []);
```

**Why it's a trap:** unmounting a component stops nothing by itself. Timers, listeners and subscriptions belong to the browser, not to React.

#### Q40. 🟡 What is a stale closure in `useEffect`, and how does the dependency array relate to it? {#stale-closure-useeffect-dependency-array}
**Answer:** Each render has its own variables. An effect's function sees the variables of the render that **created** it ([Q7](#scope-closures)). If a value is missing from the dependencies, the effect is not recreated, so it keeps reading the old value. Fix: list what you read, or remove the need to read it (`setCount(c => c + 1)`).

**Example:**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => console.log(count), 1000); // always 0
    return () => clearInterval(id);
  }, []);                                                   // fix: [count]

  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

**Why it's a trap:** silencing the `exhaustive-deps` lint warning turns a visible warning into an invisible timing bug.

#### Q41. 🟡 Why is copying a prop into local state via `useEffect` considered an anti-pattern? {#copying-prop-local-state-via}
**Answer:** It creates **two sources of truth**. The screen first renders with the old copy, then the effect updates it, then it renders again. And if the user was editing the copy, a new prop **overwrites** their typing. If you only display the value, use the prop. If you need an editable draft, initialise state from the prop and give the component a `key`.

**Example:**

```jsx
// Anti-pattern
const [name, setName] = useState(user.name);
useEffect(() => { setName(user.name); }, [user.name]);

// Display only
const title = user.name.toUpperCase();

// Editable draft: a new user = a new form
<EditUser key={user.id} user={user} />
function EditUser({ user }) {
  const [name, setName] = useState(user.name);
  /* ... */
}
```

#### Q42. 🟢 How do you use a ref to reach a DOM element? {#dom-ref-focus-measure}
**Answer:** Create a ref and put it on an element: after React has updated the DOM, `ref.current` is that node. Use it for focus, scroll, measuring, media playback, or a non-React library. Read it in handlers and effects, **not during render**. `useImperativeHandle` lets a component expose a small custom API (`{ open() }`) instead of its whole node; use it rarely.

**Example:**

```tsx
function SearchBox() {
  const input = useRef<HTMLInputElement>(null);

  useEffect(() => { input.current?.focus(); }, []);

  return <input ref={input} type="search" aria-label="Search" />;
}
```

**Why it's a trap:** changing through the ref what React controls (text, children) breaks the next render.

#### R1. 🟡 `useEffect` vs `useLayoutEffect`. {#useeffect-uselayouteffect}
**Answer:** `useEffect` usually runs **after the browser has painted**: it does not delay the screen; use it by default. `useLayoutEffect` runs after the DOM update but **before paint**: use it only to measure and adjust layout, to avoid a visible jump. It blocks painting, so keep it short.

**Example:**

```tsx
useLayoutEffect(() => {
  const { height } = tooltip.current!.getBoundingClientRect();
  setPlacement(height > spaceAbove ? 'below' : 'above');   // no flicker
}, [spaceAbove]);
```

#### Q43. 🔴 What are `<Activity>` and `useEffectEvent`? {#activity-useeffectevent}
**Answer:** Two additions of React 19.2. `<Activity mode="hidden">` **hides** a part of the UI but keeps its state and DOM, and stops its effects until it is shown again (good for tabs). `useEffectEvent` creates a function that an effect can call to read the **latest** values without restarting when they change.

**Example:**

```tsx
<Activity mode={tab === 'search' ? 'visible' : 'hidden'}>
  <SearchPanel />   {/* the typed query survives a tab switch */}
</Activity>

function Chat({ roomId, theme }: Props) {
  const onConnected = useEffectEvent(() => toast('Connected', theme)); // always the latest theme

  useEffect(() => {
    const c = connect(roomId);
    c.on('open', onConnected);
    return () => c.close();
  }, [roomId]);                  // changing the theme does not reconnect
}
```

**Why it's a trap:** call an effect event only from effects, never put it in the dependency array, and do not use it just to silence the linter.

### 9. Sharing logic and state: custom hooks, context, reducer {#topic-sharing}

**Think of it like this:** a custom hook is a **recipe** (each cook makes their own dish); a context is a **radio station** (everyone tuned in hears the same thing).

```tsx
const online = useOnline();           // recipe: reusable logic
const theme = useContext(ThemeContext); // radio: shared value
```

#### Q44. 🟢 How do you write a custom hook? {#custom-hooks}
**Answer:** A **custom hook** is a function whose name starts with `use` and that calls other hooks. It shares **logic**, not data: two components calling it get two separate states. Extract one when two components repeat the same state + effect, or when a component mixes too many concerns.

**Example:**

```tsx
function useLocalStorage<T>(key: string, initial: T) {
  const [value, setValue] = useState<T>(() => {
    const saved = localStorage.getItem(key);
    return saved ? (JSON.parse(saved) as T) : initial;
  });
  useEffect(() => { localStorage.setItem(key, JSON.stringify(value)); }, [key, value]);
  return [value, setValue] as const;
}

const [theme, setTheme] = useLocalStorage('theme', 'light');
```

**Why it's a trap:** expecting two calls to share a value. For that, use context or a store.

#### Q45. 🟢 How does Context work? {#context-api-basics}
**Answer:** Context passes a value to any component below a **provider**, without props in between. Three steps: create it, provide it, read it with `useContext`. Good for theme, language, current user. In React 19 you can write `<ThemeContext value={…}>` directly.

**Example:**

```tsx
const ThemeContext = createContext<'light' | 'dark'>('light');   // default

function App() {
  return (
    <ThemeContext value="dark">
      <Page />            {/* no theme prop */}
    </ThemeContext>
  );
}

function Button() {
  const theme = useContext(ThemeContext);    // 'dark'
  return <button className={theme}>OK</button>;
}
```

**Why it's a trap:** context is a delivery mechanism, not a state manager. And every reader re-renders when the value changes.

#### Q46. 🟢 When does `useReducer` fit better than `useState`? {#usereducer-fit-better-usestate}
**Answer:** A **reducer** is a function `(state, action) => newState`. You **dispatch** an action that says what happened; the reducer decides what changes. Use it when several values change together, when the next state has real logic, or when many places trigger the same transitions. It is pure, so easy to test. For one boolean, `useState` is enough.

**Example:**

```tsx
type State = { items: string[]; error: string | null };
type Action = { type: 'add'; item: string } | { type: 'clear' };

function cartReducer(state: State, action: Action): State {
  switch (action.type) {
    case 'add':   return { items: [...state.items, action.item], error: null };
    case 'clear': return { items: [], error: null };
  }
}

const [cart, dispatch] = useReducer(cartReducer, { items: [], error: null });
dispatch({ type: 'add', item: 'Pen' });
```

**Why it's a trap:** mutating `state` inside the reducer (`state.items.push`) shows nothing on screen.

#### Q47. 🟡 What's the performance pitfall with React Context, and when does it become a real problem? {#performance-pitfall-react-context-become}
**Answer:** When the provided value changes, **every** component that reads that context re-renders, even if it uses only one field that did not change. It hurts when the value changes often and has many readers. An inline object `value={{ user, theme }}` is new on every render, which makes it worse. Fixes: split into small contexts, memoise the value (`useMemo`, or the React Compiler), or use a store with selectors ([Q59](#decide-context-usereducer-dedicated-state)).

**Example:**

```tsx
// New object each render → every reader re-renders
<AppContext value={{ user, theme }}>

// Better: separate, stable values
<UserContext value={user}>
  <ThemeContext value={theme}>
    <App />
  </ThemeContext>
</UserContext>
```

**Why it's a trap:** "context is slow" is too simple. It is fine for rarely changing values.

#### R11. 🟡 What are higher-order components, render props, the Flux pattern, and presentational vs container components? {#react-hoc-flux-presentational-container}
**Answer:**

- **HOC**: a function that takes a component and returns a richer one (`withAuth(Page)`).
- **Render prop**: a component calls a function you give it to decide what to draw.
- **Flux**: data flows one way: action → reducer → store → view. Redux and `useReducer` follow it.
- **Presentational / container**: one component only draws, another fetches and holds state.

Today **custom hooks** replace most HOCs, render props and containers.

**Example:**

```tsx
const withAuth = <P extends object>(Page: React.ComponentType<P>) => (props: P) =>
  useUser() ? <Page {...props} /> : <Login />;             // HOC

<List items={users} renderItem={u => <b>{u.name}</b>} />   // render prop

const user = useUser();                                     // the modern way
```

#### Q48. 🔴 What is `useSyncExternalStore` for? {#usesyncexternalstore}
**Answer:** It subscribes a component to data that lives **outside React** (a browser API, a third-party store) in a way that stays consistent during concurrent rendering. You give it a `subscribe` function and a `getSnapshot` function. Store libraries use it internally; you rarely write it for app code.

**Example:**

```tsx
function useOnline() {
  return useSyncExternalStore(
    callback => {
      window.addEventListener('online', callback);
      window.addEventListener('offline', callback);
      return () => {
        window.removeEventListener('online', callback);
        window.removeEventListener('offline', callback);
      };
    },
    () => navigator.onLine,   // on the client
    () => true,               // on the server
  );
}
```

**Why it's a trap:** `getSnapshot` must return the same value while nothing changed. Returning a new object every time loops forever.

### 10. Styling {#topic-styling}

**Think of it like this:** every element is a parcel: the content, the bubble wrap (`padding`), the cardboard (`border`), and the space to the next parcel (`margin`).

```css
.card { padding: 16px; border: 1px solid #ddd; margin: 8px; }
```

#### Q49. 🟢 What are the box model, specificity and the cascade? {#css-box-model-specificity}
**Answer:** The **box model** is content + padding + border + margin. With `box-sizing: border-box`, `width` includes padding and border, which is what you expect. When two rules target the same element, the more **specific** wins (inline style > `#id` > `.class` > `tag`); if equal, the last one wins. That is the **cascade**.

**Example:**

```css
*, *::before, *::after { box-sizing: border-box; }

p        { color: black; }
.warning { color: orange; }   /* beats p */
#total   { color: red; }      /* beats .warning */
```

**Why it's a trap:** `!important` wins today and starts a war tomorrow. Lower the specificity of the other rule instead.

#### Q50. 🟢 Flexbox vs Grid, and how do you make a page responsive? {#flexbox-grid-responsive}
**Answer:** **Flexbox** lays items in **one direction** (a row or a column): toolbars, centring. **Grid** lays out **rows and columns** together: page layouts, galleries. **Responsive** means it adapts to the screen: design for phones first, then add `@media (min-width: …)` rules; use relative units (`rem`, `%`, `fr`).

**Example:**

```css
.toolbar { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }

.gallery {                       /* as many columns as fit, no media query */
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr));
  gap: 1rem;
}

.layout { display: grid; }
@media (min-width: 768px) { .layout { grid-template-columns: 240px 1fr; } }
```

**Why it's a trap:** forgetting `<meta name="viewport" content="width=device-width, initial-scale=1">` makes phones show a tiny desktop page.

#### Q51. 🟡 How do you choose a styling approach in React? {#styling-approaches-css-modules-tailwind}
**Answer:**

| Approach | Good | Watch out |
|---|---|---|
| Plain CSS | nothing to install | global names collide |
| **CSS Modules** | class names are local to the file | more files |
| **Tailwind** (utility classes) | fast, consistent design scale | long class lists |
| **CSS-in-JS** (styled-components) | styles with props | runtime cost, awkward with Server Components |
| Component library (MUI, shadcn/ui) | ready, accessible parts | customisation limits |

Pick one per project. Keep colours and spacing as **design tokens** (CSS variables).

**Example:**

```tsx
// Button.module.css → .primary { background: var(--color-brand); }
import styles from './Button.module.css';
<button className={styles.primary}>Pay</button>

// Tailwind
<button className="rounded bg-blue-700 px-4 py-2 text-white">Pay</button>

// inline style: only for values computed at runtime
<div style={{ width: `${progress}%` }} />
```

**Why it's a trap:** building Tailwind classes dynamically (`` `bg-${color}-500` ``) does not work: the tool only sees complete class names.

### 11. Routing {#topic-routing}

**Think of it like this:** the URL is the address of a room in your app. Give a friend the address and they should land in the same room.

```tsx
<Route path="/orders/:id" element={<OrderPage />} />
```

#### Q52. 🟢 How does client-side routing work in a React SPA, and what belongs in the URL? {#client-side-routing-react-spa}
**Answer:** A **SPA** (single-page application) loads one HTML page. A **router** (React Router, TanStack Router) reads the URL and shows the matching component, using the browser's History API, with no reload. **Nested routes** share a layout through `<Outlet />`. **Loaders** fetch data before rendering. Put in the URL what must be **bookmarked, shared or restored with Back**: ids, filters, sort, page. The server must answer `index.html` for unknown paths, or a refresh gives 404.

**Example:**

```tsx
const router = createBrowserRouter([
  { path: '/', element: <AppLayout />, children: [        // layout with <Outlet />
    { path: 'orders', element: <OrdersPage />, loader: ordersLoader },
    { path: 'orders/:id', element: <OrderDetail /> },
    { path: '*', element: <NotFound /> },
  ]},
]);

const { id } = useParams();                        // /orders/42 → '42'
const [params, setParams] = useSearchParams();     // ?status=PAID&page=2
setParams({ status: 'PAID', page: '1' });
```

**Why it's a trap:** a "protected route" only hides a screen. The API must still check permissions: anyone can call it.

### 12. Data fetching and server state {#topic-data}

**Think of it like this:** data from the server is a **photocopy** of a document kept elsewhere. Your copy gets old; you must decide when to ask for a fresh one.

```tsx
const { data, isPending } = useQuery({ queryKey: ['orders'], queryFn: getOrders });
```

#### Q53. 🟢 How do you load data in a component, with loading and error states? {#fetch-data-in-component}
**Answer:** By hand: an effect that fetches, state for the result and the error, `res.ok` check, and an `AbortController` to cancel when the input changes or the component disappears. In a real app, use a library (React Query, SWR) or your framework's loader: they add caching, deduplication and retries.

**Example:**

```tsx
function Product({ id }: { id: string }) {
  const [state, setState] = useState<{ data?: Item; error?: string }>({});

  useEffect(() => {
    const c = new AbortController();
    setState({});
    getJson(`/api/products/${id}`, c.signal)
      .then(data => setState({ data }))
      .catch(e => { if (!c.signal.aborted) setState({ error: e.message }); });
    return () => c.abort();
  }, [id]);

  if (state.error) return <p role="alert">{state.error}</p>;
  if (!state.data) return <Spinner />;
  return <h1>{state.data.name}</h1>;
}
```

**Why it's a trap:** without cancellation, a slow answer for the previous id arrives last and overwrites the right one.

#### Q54. 🟢 What does React Query (TanStack Query) give you, and how do mutations work? {#react-query-basics-mutations}
**Answer:** It treats server data as a **cache**. `useQuery` reads: it gives `data`, `isPending`, `error`, shares one request between components, and refetches when data is stale. `useMutation` writes (create, update, delete). After a write, you tell the cache to reload with `invalidateQueries`.

**Example:**

```tsx
function Todos() {
  const qc = useQueryClient();
  const todos = useQuery({ queryKey: ['todos'], queryFn: getTodos });

  const add = useMutation({
    mutationFn: createTodo,
    onSuccess: () => qc.invalidateQueries({ queryKey: ['todos'] }),
  });

  if (todos.isPending) return <Spinner />;
  if (todos.error) return <p>{todos.error.message}</p>;
  return (
    <>
      <ul>{todos.data.map(t => <li key={t.id}>{t.title}</li>)}</ul>
      <button disabled={add.isPending} onClick={() => add.mutate({ title: 'Milk' })}>Add</button>
    </>
  );
}
```

**Why it's a trap:** copying `data` into `useState` freezes it: your copy never refreshes.

#### Q55. 🟡 How do query keys work in React Query, and why are they a classic source of stale or wrong data? {#query-keys-react-query-tanstack}
**Answer:** The **query key** is the name of a cache entry. Same key = same data, one request. So **every input of the fetch must be in the key**; otherwise page 2 shows page 1. `staleTime` = how long data is considered fresh (default 0). `gcTime` = how long unused data is kept (default 5 minutes). Structure keys from general to precise, to invalidate many at once.

**Example:**

```tsx
// Wrong: all filters share one entry
useQuery({ queryKey: ['orders'], queryFn: () => api.orders({ status, page }) });

// Right
const orderKeys = {
  all: ['orders'] as const,
  list: (status: string, page: number) => ['orders', 'list', { status, page }] as const,
};
useQuery({ queryKey: orderKeys.list(status, page), queryFn: () => api.orders({ status, page }), staleTime: 30_000 });

qc.invalidateQueries({ queryKey: orderKeys.all });   // every order query
```

**Why it's a trap:** a wrong key raises no error: it shows believable data from another query, only for some navigation paths. The `@tanstack/eslint-plugin-query` lint rule catches it.

#### Q56. 🟡 How do you push live data to a React app: polling, SSE or WebSocket? {#websocket-sse-polling}
**Answer:**

- **Polling**: ask again every N seconds. Simplest; some delay and waste.
- **SSE** (Server-Sent Events): one long HTTP response, server → client, reconnects by itself. Notifications, progress.
- **WebSocket**: two-way permanent connection. Chat, collaboration.

In all cases, open it in an effect, close it in the cleanup, and handle reconnection by refetching what you missed.

**Example:**

```tsx
useQuery({ queryKey: ['job', id], queryFn: () => getJob(id), refetchInterval: 5000 }); // polling

useEffect(() => {
  const events = new EventSource('/api/notifications');                               // SSE
  events.onmessage = () => qc.invalidateQueries({ queryKey: ['notifications'] });
  return () => events.close();
}, [qc]);
```

**Why it's a trap:** assuming the connection never drops. Phones change network all the time.

#### Q57. 🔴 Design a typed API client / data-fetching layer using TypeScript generics, with proper error handling. {#design-typed-api-client-data}
**Answer:** One function does the request for everyone. It checks `res.ok`, then **validates the JSON with a schema** (Zod): TypeScript types alone prove nothing about a server answer. It returns a **discriminated union** ([Q72](#prefer-discriminated-union-several-boolean)) so callers must handle each failure. Each endpoint is then one line.

**Example:**

```ts
type Result<T> =
  | { status: 'ok'; data: T }
  | { status: 'http-error'; code: number }
  | { status: 'invalid' }
  | { status: 'network-error' };

async function api<T>(url: string, schema: z.ZodType<T>, init?: RequestInit): Promise<Result<T>> {
  try {
    const res = await fetch(url, init);                       // rejects only on network failure
    if (!res.ok) return { status: 'http-error', code: res.status };
    const parsed = schema.safeParse(await res.json().catch(() => undefined));
    return parsed.success ? { status: 'ok', data: parsed.data } : { status: 'invalid' };
  } catch {
    return { status: 'network-error' };
  }
}

const User = z.object({ id: z.string(), name: z.string() });
const getUser = (id: string) => api(`/users/${id}`, User);    // Result<{ id: string; name: string }>
```

With React Query, `throw` for failures inside `queryFn`, so retries and `error` work.

**Why it's a trap:** `const user = (await res.json()) as User` looks typed and checks nothing.

### 13. Client state libraries {#topic-state-libraries}

**Think of it like this:** props are handing a note to your neighbour; a store is a noticeboard in the hall that anyone can read, and each person only watches their own line.

```tsx
const count = useCart(s => s.items.length);
```

#### Q58. 🟢 What do Redux Toolkit and Zustand look like? {#redux-toolkit-zustand-basics}
**Answer:** Both keep state in a **store** outside components; a component reads a slice with a **selector** and re-renders only when that slice changes. **Redux Toolkit** (the modern Redux) has slices, actions and excellent devtools: good for large teams. **Zustand** is a tiny hook-based store with little code.

**Example:**

```ts
// Zustand
const useCart = create<{ items: Item[]; add: (i: Item) => void }>()(set => ({
  items: [],
  add: item => set(s => ({ items: [...s.items, item] })),
}));
const add = useCart(s => s.add);

// Redux Toolkit
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] as Item[] },
  reducers: {
    added: (state, action: PayloadAction<Item>) => { state.items.push(action.payload); }, // Immer: safe
  },
});
const count = useSelector((s: RootState) => s.cart.items.length);
dispatch(cartSlice.actions.added(item));
```

**Why it's a trap:** a selector that builds a new array or object each time (`s => s.items.filter(…)`) re-renders on every change.

#### Q59. 🟡 How do you decide between Context + `useReducer`, and a dedicated library (Redux, Zustand, React Query)? {#decide-context-usereducer-dedicated-state}
**Answer:** First ask **what kind of state** it is.

| State | Tool |
|---|---|
| Used by one component | `useState` |
| Shared by neighbours | lift it up |
| Comes from the server | React Query / SWR / framework loader |
| Should survive a link or refresh | the URL |
| Rarely changes, used widely (theme, user) | Context |
| Client-only, large, changes often | Zustand or Redux |

**Example:**

```tsx
const { data: orders } = useQuery({ queryKey: ['orders'], queryFn: getOrders }); // server
const [cart, dispatch] = useReducer(cartReducer, initialCart);                    // small client state
const count = useCart(s => s.items.length);                                       // hot shared state
```

**Why it's a trap:** putting server data in a global store means rebuilding caching, refetching and errors by hand. Name the constraint that drives your choice, not your favourite library.

### 14. Errors, Suspense and React 19 {#topic-errors-suspense}

**Think of it like this:** boundaries are fire doors. `Suspense` is the "please wait" sign; an error boundary stops a fire in one room from burning the whole building.

```tsx
<ErrorBoundary><Suspense fallback={<Spinner />}><Reviews /></Suspense></ErrorBoundary>
```

#### Q60. 🟡 What do React error boundaries actually catch, and what do they not catch? {#react-error-boundaries-catch-explicitly}
**Answer:** An **error boundary** shows a fallback instead of crashing the whole app when something **below it throws during rendering**, in a lifecycle method or a constructor. It does **not** catch: event handlers, asynchronous code (`setTimeout`, promises), server-side rendering, or its own errors. It must be a class component (or use the `react-error-boundary` package).

**Example:**

```jsx
class ErrorBoundary extends React.Component {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  componentDidCatch(error) { reportError(error); }          // send to monitoring
  render() { return this.state.failed ? <p>Something went wrong</p> : this.props.children; }
}

<button onClick={() => { throw new Error('boom'); }} />     // NOT caught: use try/catch
```

**Why it's a trap:** one boundary around the app is not a safety net for everything. Put one around each independent area, and handle handler errors yourself.

#### Q61. 🟢 What is `Suspense`, and how does it enable code splitting? {#suspense-enable-code-splitting}
**Answer:** `Suspense` shows a fallback while something below it is **not ready**. With `React.lazy`, a component's code is put in a separate file (**chunk**) downloaded only when first shown: the first load gets smaller. Frameworks and libraries also use Suspense for data.

**Example:**

```tsx
const Editor = lazy(() => import('./Editor'));     // separate chunk

function Page() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Edit</button>
      {open && (
        <Suspense fallback={<Spinner />}>
          <Editor />                                  {/* downloaded now */}
        </Suspense>
      )}
    </>
  );
}
```

**Why it's a trap:** `Suspense` alone splits nothing, and it does **not** see a `fetch` done in an effect. Declare `lazy` outside the component.

#### Q62. 🔴 What do React 19's Actions, `useActionState`, `useOptimistic` and `use` change, and where are the traps? {#react-19-actions-useactionstate-useoptimistic}
**Answer:** They build "submit → pending → error → update" into React.

- **Action**: an async function given to `<form action={…}>` or `startTransition`; React tracks that it is running.
- `useActionState(fn, initial)` → `[state, action, isPending]`.
- `useFormStatus()`: a child of the form reads "is it pending?".
- `useOptimistic`: show the expected result at once; it goes back to the real state when the action ends.
- `use(promise or context)`: read it during render; it suspends while the promise is pending, and may be called in an `if`.

**Example:**

```tsx
function AddTodo({ todos, addTodo }: { todos: Todo[]; addTodo: (t: string) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic(todos,
    (current, title: string) => [...current, { id: 'temp', title }]);

  async function action(formData: FormData) {
    const title = String(formData.get('title'));
    addOptimistic(title);       // visible at once
    await addTodo(title);       // await it, or the item vanishes immediately
  }

  return (
    <form action={action}>
      <input name="title" required />
      <SubmitButton />
      <ul>{optimistic.map(t => <li key={t.id}>{t.title}</li>)}</ul>
    </form>
  );
}
const SubmitButton = () => <button disabled={useFormStatus().pending}>Add</button>;

// use(): the promise must be stable (created by a parent, a framework or a cache)
const user = use(userPromise);     // good
const bad = use(fetch('/me'));     // new promise on each render: never finishes
```

**Why it's a trap:** keeping your old `isLoading` flags next to these creates two truths. An optimistic value is a **guess**: the server can refuse it.

### 15. Rendering and performance {#topic-performance}

**Think of it like this:** a re-render is re-reading a recipe, not cooking again. Reading is cheap; worry only when the recipe is huge or read hundreds of times a second.

```tsx
const visible = useMemo(() => bigList.filter(matches), [bigList, matches]);
```

#### Q63. 🟡 What happens during render and commit, and what is the virtual DOM? {#render-commit-virtual-dom}
**Answer:** **Render**: React calls components and builds a tree of objects (often called the **virtual DOM**). **Diff**: it compares with the previous tree; a different element type replaces the whole subtree, the same type is updated; keys match list items. **Commit**: it applies the changes to the real DOM. Internally (**Fiber**) rendering is cut into small units that can be paused. So render must be **pure**: same inputs, same output, no side effects.

**Example:**

```tsx
// Impure: changes something outside during render
let nextId = 0;
function Row() { return <li id={`row-${nextId++}`} />; }   // different on each render

// Pure
function Row2() { const id = useId(); return <li id={id} />; }
```

**Why it's a trap:** "a re-render means the DOM is rebuilt" is false. If nothing differs, the DOM is not touched.

#### Q64. 🟡 When does `React.memo` help, and why does it sometimes silently do nothing? {#react-memo-help-sometimes-silently}
**Answer:** `memo(Component)` skips a re-render if each prop is the same as last time (compared one level deep, by reference). It helps a slow component whose props rarely change. It does nothing if the parent creates a **new** object, array or function each render: a new reference is "different". Stabilise those props too.

**Example:**

```jsx
const Row = memo(function Row({ id, onSelect }) { /* ... */ });

// useless: a new function every time
<Row id={1} onSelect={() => select(1)} />

// works: stable function
const onSelect = useCallback(id => select(id), []);
<Row id={1} onSelect={onSelect} />
```

**Why it's a trap:** adding `memo` feels like optimising. Check in the Profiler that the renders really stop.

#### Q65. 🟡 What do `useMemo` and `useCallback` solve, and what's the common misuse? {#problem-usememo-usecallback-each-solve}
**Answer:** `useMemo` remembers a computed **value**; `useCallback` remembers a **function**. Both recompute only when dependencies change. Use them for really expensive work, or to keep a reference stable for `memo` or another hook's dependencies. The misuse is wrapping everything: more code, more memory, no gain.

**Example:**

```jsx
const sorted = useMemo(() => heavySort(rows), [rows]);     // expensive: worth it
const save = useCallback(() => api.save(id), [id]);        // passed to a memo child

const label = useMemo(() => `${first} ${last}`, [first, last]);  // pointless
```

**Why it's a trap:** a memo with an inline object in its dependencies recomputes every time.

#### Q66. 🔴 What is the React Compiler? {#react-compiler}
**Answer:** A build tool (stable since version 1.0) that **adds memoisation for you**: it analyses components and caches values and elements automatically. You write plain code and need far fewer `useMemo`, `useCallback` and `memo`. It relies on the Rules of React (pure render, hooks rules); it skips components it cannot prove safe.

**Example:**

```bash
npm install -D babel-plugin-react-compiler
```

```tsx
// Written without memo: the compiler caches what it can
function List({ items, query }: Props) {
  const visible = items.filter(i => i.name.includes(query));
  return visible.map(i => <Row key={i.id} item={i} />);
}
```

**Why it's a trap:** it does not fix slow effects, huge DOM lists or network waterfalls. And mutating during render breaks its assumptions.

#### Q67. 🔴 What problem do `startTransition` and concurrent rendering solve? {#problem-starttransition-concurrent-rendering-solve}
**Answer:** A heavy update can freeze typing. **Concurrent rendering** lets React **interrupt** a render to handle something urgent. `startTransition` marks an update as not urgent. `useDeferredValue` does the same for a value you receive: the screen shows the old result while the new one is prepared.

**Example:**

```tsx
function Search() {
  const [query, setQuery] = useState('');
  const deferred = useDeferredValue(query);      // lags behind when busy

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />  {/* urgent */}
      <SlowResults query={deferred} />           {/* memoised, so it can be skipped */}
    </>
  );
}

// or: const [isPending, startTransition] = useTransition();
// startTransition(() => setTab('reports'));
```

**Why it's a trap:** never put the input's own state in a transition. Transitions change priority, they do not make the work faster, and they are not debounce.

#### Q68. 🔴 A large data table becomes janky when scrolling or filtering. Walk through diagnosing and fixing it. {#large-data-table-becomes-noticeably}
**Answer:**

1. **Measure** with the React DevTools Profiler: what renders, how long, why.
2. Too many DOM nodes? **Virtualise**: draw only the visible rows (TanStack Virtual, react-window). Usually the biggest win.
3. Every row re-renders on each keystroke? Check unstable props, move state down, use `memo` or the compiler.
4. Sorting or filtering each render? Memoise, or do it on the server with pagination.
5. Typing still slow? `useDeferredValue`.

**Example:**

```tsx
function Table({ rows }: { rows: Item[] }) {
  const parent = useRef<HTMLDivElement>(null);
  const virtual = useVirtualizer({
    count: rows.length, getScrollElement: () => parent.current, estimateSize: () => 36,
  });
  return (
    <div ref={parent} style={{ height: 600, overflow: 'auto' }}>
      <div style={{ height: virtual.getTotalSize(), position: 'relative' }}>
        {virtual.getVirtualItems().map(v => (       // about 20 rows, not 10,000
          <div key={rows[v.index].id}
               style={{ position: 'absolute', top: v.start, height: v.size, width: '100%' }}>
            {rows[v.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

**Why it's a trap:** sprinkling `memo` without measuring. Virtualised rows also break the browser's "find in page": think about accessibility.

#### Q69. 🔴 How do you measure and improve frontend performance in production? {#measure-improve-frontend-performance-production}
**Answer:** Measure **real users** with **Core Web Vitals** (the `web-vitals` library), at the 75th percentile:

| Metric | Question | Good | Typical fixes |
|---|---|---|---|
| **LCP** | when is the main content visible? | < 2.5 s | faster server, smaller and preloaded images, less blocking JS/CSS |
| **INP** | how fast do clicks and typing respond? | < 200 ms | split long tasks, transitions, virtualisation |
| **CLS** | does the page jump? | < 0.1 | image width/height, reserved space, stable fonts |

Also split code by route, analyse the bundle, and set a size budget in CI.

**Example:**

```text
Mobile p75:  LCP 4.1 s   INP 380 ms
LCP element: 1.8 MB PNG discovered late by JavaScript
  → preload + AVIF + srcset            LCP 2.2 s
INP: a filter re-renders 5,000 rows on each key
  → useDeferredValue + virtualisation  INP 140 ms
```

**Why it's a trap:** a Lighthouse score on a fast laptop says little about a cheap phone on a train.

### 16. Advanced TypeScript in React {#topic-typescript-react}

**Think of it like this:** good types are a mould: only a correct shape fits, so wrong combinations cannot even be written.

```ts
type Alert = { kind: 'success' } | { kind: 'error'; message: string };
```

#### Q70. 🟢 How do you type props, events, state and refs? {#typing-props-events-hooks}
**Answer:** Type props with a `type`. `children` is `React.ReactNode`. To accept all the attributes of an HTML element, use `React.ComponentProps<'button'>`. Inline handlers are inferred; separate ones use `React.ChangeEvent<…>`, `React.FormEvent<…>`. Give `useState` a type only when the first value is not enough. DOM refs start `null`.

**Example:**

```tsx
type Props = React.ComponentProps<'button'> & { loading?: boolean };

function Button({ loading, children, ...rest }: Props) {
  return <button disabled={loading} {...rest}>{loading ? '…' : children}</button>;
}

const [user, setUser] = useState<User | null>(null);
const input = useRef<HTMLInputElement>(null);
const onChange = (e: React.ChangeEvent<HTMLInputElement>) => setName(e.target.value);
```

**Why it's a trap:** `props: any` or `e: any` removes the help exactly where mistakes happen.

#### Q71. 🟡 Give a practical use of TypeScript generics in a React codebase. {#practical-case-typescript-generics-react}
**Answer:** A reusable component or hook that works with **any item type** and still knows which one: a list, a select, a table. The type flows from the data you pass to the callbacks.

**Example:**

```tsx
type SelectProps<T> = {
  options: T[];
  getKey: (o: T) => string;
  getLabel: (o: T) => string;
  onSelect: (o: T) => void;
};

function Select<T>({ options, getKey, getLabel, onSelect }: SelectProps<T>) {
  return (
    <ul>
      {options.map(o => (
        <li key={getKey(o)}><button onClick={() => onSelect(o)}>{getLabel(o)}</button></li>
      ))}
    </ul>
  );
}

<Select options={users} getKey={u => u.id} getLabel={u => u.name}
        onSelect={u => open(u.email)} />   // u is a User, with autocomplete
```

**Why it's a trap:** `useApi<User>(url)` looks safe but `<User>` is a promise from you, not a check. Validate the data ([Q57](#design-typed-api-client-data)).

#### Q72. 🟡 Why prefer a discriminated union over several booleans for request state? {#prefer-discriminated-union-several-boolean}
**Answer:** Four flags (`isLoading`, `isError`, `data`, `error`) allow impossible mixes, like loading **and** failed. A **discriminated union** is a union where each member has a shared tag (`status`). Only the listed shapes can exist, and checking the tag gives you the right fields.

**Example:**

```tsx
type Request<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

function View({ state }: { state: Request<User> }) {
  switch (state.status) {
    case 'idle':    return null;
    case 'loading': return <Spinner />;
    case 'success': return <p>{state.data.name}</p>;   // data exists only here
    case 'error':   return <p>{state.error}</p>;
  }
}
```

**Why it's a trap:** each new flag doubles the number of combinations to think about.

#### Q73. 🔴 What do `as const`, `satisfies` and an exhaustive `never` check give you? {#const-satisfies-exhaustive-never-check}
**Answer:** `as const` keeps the exact literal values (`'draft'`, not `string`) and makes them read-only for the compiler. `satisfies` **checks** a value against a type **without forgetting** its precise type. A `never` check makes the build fail when a new union member is not handled.

**Example:**

```ts
const STATUSES = ['draft', 'sent', 'paid'] as const;
type Status = (typeof STATUSES)[number];            // 'draft' | 'sent' | 'paid'

const labels = { draft: 'Draft', sent: 'Sent', paid: 'Paid' } satisfies Record<Status, string>;

function color(s: Status): string {
  switch (s) {
    case 'draft': return 'gray';
    case 'sent':  return 'blue';
    case 'paid':  return 'green';
    default: {
      const missing: never = s;                      // error if a status is added
      throw new Error(`Unhandled ${missing}`);
    }
  }
}
```

**Why it's a trap:** `as const` does not freeze at runtime (`Object.freeze` does). Prefer literal unions to `enum`, which generates runtime code.

#### Q74. 🔴 How do you type a polymorphic `Button` with an `as` prop? {#type-design-system-component-supports}
**Answer:** The component must accept the props of **the element it renders**: `href` for `<a>`, not for `<button>`. Make it generic over the element type and merge your props with that element's props. It is powerful and costs readability: in an app, two components (`Button`, `ButtonLink`) are often better; in a public design system the generic pays off.

**Example:**

```tsx
type ButtonProps<C extends React.ElementType> = {
  as?: C;
  variant?: 'primary' | 'ghost';
} & Omit<React.ComponentPropsWithoutRef<C>, 'as' | 'variant'>;

function Button<C extends React.ElementType = 'button'>({ as, variant = 'primary', ...rest }: ButtonProps<C>) {
  const Tag: React.ElementType = as ?? 'button';
  return <Tag className={`btn btn-${variant}`} {...rest} />;
}

<Button as="a" href="/home">Home</Button>     // OK
<Button href="/home">Home</Button>            // error: no href on <button>
```

**Why it's a trap:** `as="div"` with `onClick` loses keyboard and screen-reader support. Restrict the allowed elements.

### 17. Testing {#topic-testing}

**Think of it like this:** test the car by driving it, not by checking which screws the mechanic used.

```tsx
await user.click(screen.getByRole('button', { name: 'Add to cart' }));
expect(screen.getByText('1 item')).toBeVisible();
```

#### Q75. 🟢 What kinds of frontend tests are there, and with which tools? {#testing-types-vitest-rtl-playwright}
**Answer:**

| Level | Checks | Tools | How many |
|---|---|---|---|
| Static | types, obvious mistakes | TypeScript, ESLint | everywhere |
| Unit | pure functions, reducers | Vitest, Jest | many |
| Component / integration | a screen part, as a user | React Testing Library + **MSW** (fakes the server at network level) | most of the value |
| End to end | the whole app in a real browser | Playwright, Cypress | a few critical journeys |

**Example:**

```ts
// unit
test('total', () => expect(total([2, 3])).toBe(5));

// end to end (Playwright)
test('user can pay', async ({ page }) => {
  await page.goto('/cart');
  await page.getByRole('button', { name: 'Pay' }).click();
  await expect(page.getByText('Payment received')).toBeVisible();
});
```

**Why it's a trap:** chasing 100% coverage with tests that assert nothing useful.

#### Q76. 🟡 What should you actually test in a React component, per the React Testing Library philosophy? {#test-react-component-per-react}
**Answer:** **Behaviour**, as a user sees it: render, find elements by role, label or text, act, check what appears or what is called. Do not test state names, hooks used or internal structure: those tests break on a harmless refactor.

**Example:**

```tsx
test('shows an error for an invalid email', async () => {
  const user = userEvent.setup();
  render(<SignupForm />);

  await user.type(screen.getByLabelText('Email'), 'not-an-email');
  await user.click(screen.getByRole('button', { name: 'Sign up' }));

  expect(await screen.findByRole('alert')).toHaveTextContent('Invalid email');
});
```

"The more your tests resemble the way your software is used, the more confidence they give you." Render
the component, interact as a user would (`userEvent.click`, `userEvent.type`), and assert on what the user sees, not
on state or internal methods. Query in priority order: `getByRole` (with an accessible name), `getByLabelText`,
`getByText`, and only then `getByTestId`. Querying by role doubles as an accessibility check: if you can't find the
button by role and name, neither can a screen reader. Use `findBy*` for elements that appear asynchronously instead
of manual waits.

**Why it's a trap:** when tests break for no user-visible reason, the team stops trusting them.

#### Q77. 🟡 How do you mock HTTP calls in frontend tests? {#mock-http-calls-frontend-tests}
**Answer:** Mock at the **network boundary**, not the module boundary. Mock Service Worker (MSW) intercepts `fetch`
and XHR and returns responses from handlers you define, so your component, data-fetching library (React Query,
SWR) and serialization all run for real. Mocking `fetch` or your API module by hand skips that code and tends to
drift from the real contract. Define handlers per scenario (success, 500, slow response, empty list) and reuse the
same handlers in Storybook and in local development.

**Example:**

```ts
server.use(
  http.get('/api/orders', () => HttpResponse.json([], { status: 200 })),
);
render(<OrdersPage />);
expect(await screen.findByText(/no orders yet/i)).toBeInTheDocument();
```

**Why it's a trap:** `jest.mock('../api')` tests that the component calls a function, not that it handles the real
response shape, loading state and errors.

#### Q78. 🟡 How do you keep a Playwright/Cypress end-to-end suite fast and reliable? {#keep-playwright-cypress-end-end}
**Answer:** Cover only critical user journeys; push everything else down to component and API tests. Make each test
**independent**: create its own data through the API (not the UI) and don't depend on what another test left behind.
Use **resilient selectors** (role and accessible name, or `data-testid`), never CSS paths. Rely on the tool's
auto-waiting assertions instead of fixed timeouts. Stub third parties you don't control (payment sandbox, email) at
the network layer. Run tests in parallel with isolated accounts, record traces and videos on failure, and track
flakiness per test. Limit retries to one and treat a pass-on-retry as a flaky signal to fix.

**Example:**

```ts
test('checkout with a saved card', async ({ page, request }) => {
  const user = await createUserWithCart(request);          // setup via API, not UI
  await loginAs(page, user);
  await page.getByRole('button', { name: 'Checkout' }).click();
  await expect(page.getByRole('heading', { name: 'Order confirmed' })).toBeVisible();
});
```

### 18. Accessibility and internationalisation {#topic-a11y-i18n}

**Think of it like this:** a building with only stairs works for most people and locks some out. Accessibility is the ramp; translation is the signs in the visitor's language.

```tsx
<button aria-label="Close">×</button>
```

#### Q79. 🟢 What does accessibility (a11y) mean in practice for a React app? {#accessibility-a11y-practice-react-app}
**Answer:** Use the **right HTML element** first: `<button>` for actions, `<a href>` for navigation, `<label>` for inputs, headings in order. You get keyboard and screen-reader support for free. Then: everything works with the keyboard and focus is visible; move focus sensibly in modals and on page changes; images have `alt`; do not rely on colour; contrast at least 4.5:1; announce updates with `aria-live`. **ARIA** attributes are a last resort.

**Example:**

```tsx
<div onClick={save}>Save</div>                      // no focus, no keyboard, no role
<button type="button" onClick={save}>Save</button>  // all three

<label htmlFor="email">Email</label>
<input id="email" aria-invalid={!!error} aria-describedby={error ? 'email-error' : undefined} />
{error && <p id="email-error" role="alert">{error}</p>}
```

**Why it's a trap:** it is a legal requirement in many markets (European Accessibility Act, June 2025), and fixing it later costs much more. Check with `eslint-plugin-jsx-a11y`, axe, and a keyboard-only pass.

#### Q80. 🔴 How do you build an accessible slot picker for booking an appointment? {#build-accessible-slot-picker-booking}
**Answer:** Use native controls: each day is a `<fieldset>` with a `<legend>` (the full date), each slot a radio button with a label. Keyboard, screen reader and form submission work without custom code. Show the time zone if it can differ. Announce "loading", "no availability" and errors in an `aria-live` region. If the slot was just taken (`409`), keep the other choices, refresh, and move focus to the message.

**Example:**

```tsx
function DaySlots({ label, slots, selected, onSelect }: Props) {
  return (
    <fieldset>
      <legend>{label}</legend>
      {slots.length === 0 && <p>No availability</p>}
      {slots.map(s => (
        <label key={s.start}>
          <input type="radio" name="slot" value={s.start}
                 checked={selected === s.start} onChange={() => onSelect(s.start)} />
          {s.time}
        </label>
      ))}
    </fieldset>
  );
}
```

**Why it's a trap:** a grid of clickable `<div>`s looks right and works only with a mouse.

#### Q81. 🔴 How do you handle translations, dates and time zones in a React app used in several countries? {#handle-translations-dates-time-zones}
**Answer:**

- **Text**: an i18n library (react-intl, i18next) with plural rules and variables; never glue strings together; load one language bundle at a time.
- **Dates**: the API sends an instant in ISO-8601 UTC (`2026-10-19T08:00:00Z`) plus the place's **time zone** (`Europe/Paris`). Format with `Intl`.
- **Numbers and money**: `Intl.NumberFormat`.

**Example:**

```tsx
const when = new Intl.DateTimeFormat(locale, {
  dateStyle: 'medium', timeStyle: 'short', timeZone: appointment.timeZone,
}).format(new Date(appointment.start));

new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(12.5); // 12,50 €

<FormattedMessage id="slots" values={{ count }}
  defaultMessage="{count, plural, =0 {No slot} one {# slot} other {# slots}}" />
```

**Why it's a trap:** formatting in the browser's time zone (a patient in Lisbon sees a Paris appointment one hour off), and `new Date('2026-10-19')`, read as UTC midnight, which can show the day before.

### 19. Frontend security {#topic-security}

**Think of it like this:** the browser is the user's house, not yours. Anything you send there can be read and changed; only the server is your locked office.

```ts
if (user.isAdmin) showDeleteButton(); // comfort only: the server must check too
```

#### Q82. 🟡 What is XSS, and how does React protect you? {#xss-react-protection}
**Answer:** **XSS** (cross-site scripting) is an attacker's script running in your page, able to act as the user. React **escapes** text in `{ }`, so `<script>` shows as text. The holes: `dangerouslySetInnerHTML`, links built from user data (`javascript:` URLs), writing to the DOM through refs, and vulnerable packages. Sanitise HTML with DOMPurify and add a **Content-Security-Policy** header.

**Example:**

```tsx
<p>{comment}</p>                                          // safe: shown as text

<div dangerouslySetInnerHTML={{ __html: comment }} />     // dangerous
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment) }} />

const safeHref = /^https?:\/\//i.test(url) ? url : '#';
<a href={safeHref}>Website</a>
```

**Why it's a trap:** "React is safe from XSS" is only true for text. See [Security](security.md).

#### Q83. 🟡 Where do you store authentication tokens in the browser? {#token-storage-auth-frontend}
**Answer:** `localStorage` is easy but any injected script can read it. An **`HttpOnly` cookie** cannot be read by JavaScript; add `Secure` and `SameSite`, and protect against CSRF. A strong option for web apps is a **BFF** (backend for frontend): your server keeps the OAuth tokens, the browser holds only a session cookie. If you must keep a token in the browser, keep a short-lived one in memory. For login, use the OAuth authorization code flow with **PKCE**.

**Example:**

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

```ts
fetch('/api/me', { credentials: 'include' });   // the browser adds the cookie
```

**Why it's a trap:** no storage choice saves you from XSS: the attacker can still send requests as the user. `HttpOnly` stops the theft of the token, not the abuse of the session.

#### Q84. 🟡 What is CSRF? {#csrf-protection}
**Answer:** **CSRF** (cross-site request forgery): another site makes your browser send a request to your bank, and the browser **adds your cookies** automatically. Defences: `SameSite=Lax` or `Strict` cookies, a secret **CSRF token** the other site cannot read, checking the `Origin` header, and never changing data with `GET`.

**Example:**

```html
<!-- on evil.example -->
<form action="https://bank.example/transfer" method="POST">
  <input name="amount" value="1000" />
</form>
<script>document.forms[0].submit();</script>
```

```ts
fetch('/transfer', { method: 'POST', headers: { 'X-CSRF-Token': token }, body });
```

**Why it's a trap:** CORS does not stop this: it blocks *reading* the answer, not *sending* a simple request.

### 20. Tooling, build and deployment {#topic-tooling}

**Think of it like this:** you write in a comfortable language; a factory translates, packs and compresses it into something small that every browser understands.

```bash
npm create vite@latest shop -- --template react-ts
```

#### Q85. 🟢 What are npm, `package.json` and the lock file? {#npm-package-json-lockfile}
**Answer:** **npm** (or pnpm, yarn) installs libraries. `package.json` lists what you want and your scripts. The **lock file** records the exact versions installed, so everyone gets the same ones: commit it. `dependencies` are used by the app, `devDependencies` only to build and test. Version `^1.4.0` accepts `1.x` newer than `1.4.0`.

**Example:**

```json
{
  "scripts": { "dev": "vite", "build": "tsc --noEmit && vite build", "test": "vitest" },
  "dependencies": { "react": "^19.2.0", "react-dom": "^19.2.0" },
  "devDependencies": { "vite": "^7.0.0", "typescript": "^5.9.0", "vitest": "^4.0.0" }
}
```

```bash
npm ci        # CI: install exactly the lock file
npm audit     # known vulnerabilities
```

**Why it's a trap:** every dependency is code you ship and trust. Check size and maintenance before adding one.

#### Q86. 🟢 What does Vite (or a bundler) do? {#vite-bundler-build}
**Answer:** Browsers do not understand TSX. In **development**, Vite serves your files almost as they are, translating on demand, with **HMR** (the screen updates on save, keeping state). For **production** it **bundles**: joins and splits files, removes unused code (**tree shaking**), minifies, and adds a hash to file names so they can be cached forever. Create React App is deprecated.

**Example:**

```text
src/*.tsx  ──vite build──▶  dist/index.html
                            dist/assets/index-8f3a1c.js      (first load)
                            dist/assets/Editor-02be9d.js     (lazy chunk)
```

**Why it's a trap:** Vite strips types without checking them: keep `tsc --noEmit` in the build.

#### Q87. 🟢 What are ESLint and Prettier for? {#eslint-prettier}
**Answer:** **ESLint** finds likely **bugs** and bad patterns. **Prettier** decides **formatting**, so nobody argues about it. For React, enable `eslint-plugin-react-hooks` (hooks rules and dependencies) and `jsx-a11y`. Run both in the editor and in CI.

**Example:**

```js
// eslint.config.js
import js from '@eslint/js';
import ts from 'typescript-eslint';
import hooks from 'eslint-plugin-react-hooks';

export default [js.configs.recommended, ...ts.configs.recommended, hooks.configs.flat.recommended];
```

**Why it's a trap:** `// eslint-disable-next-line` without a reason usually hides a real bug.

#### Q88. 🟡 How do environment variables work, and how do you deploy a SPA? {#env-variables-deployment}
**Answer:** Frontend variables are **replaced at build time** and visible to everyone: never put a secret there. With Vite, only names starting with `VITE_` are exposed. Deploy the `dist` folder to a CDN or a web server; answer `index.html` for unknown paths; cache hashed assets for a long time and `index.html` not at all. A CI pipeline runs lint, type check, tests, build, then deploy.

**Example:**

```ts
const apiUrl = import.meta.env.VITE_API_URL;   // public
```

```nginx
location /assets/ { add_header Cache-Control "public, max-age=31536000, immutable"; }
location / {
  try_files $uri /index.html;                  # client-side routes
  add_header Cache-Control "no-cache";
}
```

**Why it's a trap:** one build per environment (because of baked-in values) means you do not deploy what you tested. Load runtime configuration if you want one artefact. After a deploy, old tabs may ask for chunks that no longer exist: keep them or reload.

### 21. Next.js and rendering strategies {#topic-nextjs}

**Think of it like this:** a restaurant can cook when you order (SSR), prepare sandwiches in the morning (SSG), or give you the ingredients to cook yourself (SPA).

```tsx
export default async function Page() { return <h1>{(await getProduct()).name}</h1>; }
```

#### Q89. 🟢 What is Next.js, and how does the App Router work? {#nextjs-app-router-basics}
**Answer:** **Next.js** is a React **framework**: routing, server rendering, data loading and build in one. In the **App Router**, folders are URLs: `page.tsx` is a page, `layout.tsx` wraps its children, `loading.tsx` and `error.tsx` are the Suspense and error boundaries, `[id]` is a dynamic part, `route.ts` is an API endpoint. Components are **Server Components** unless the file starts with `'use client'`.

**Example:**

```text
app/
  layout.tsx              → <html><body>{children}</body></html>
  page.tsx                → /
  products/[id]/page.tsx  → /products/42
  products/[id]/loading.tsx
  api/health/route.ts     → GET /api/health
```

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);
  return <Link href="/">{product.name}</Link>;
}
```

**Why it's a trap:** adding `'use client'` everywhere turns it back into a SPA with more complexity.

#### Q90. 🔴 How do Server Actions and caching work in Next.js? {#nextjs-server-actions-caching}
**Answer:** A **Server Action** is a server function (`'use server'`) you can call from a form or a client component: no API route to write. It is a **public endpoint**: check authentication and validate input inside it. **Caching**: since Next.js 15, `fetch` is not cached by default. In Next.js 16 with `cacheComponents` enabled, you opt in with `'use cache'`, set a lifetime with `cacheLife`, tag entries, and refresh them with `updateTag` (at once) or `revalidateTag` (in the background).

**Example:**

```tsx
// read, cached
async function getProducts() {
  'use cache';
  cacheLife('hours');
  cacheTag('products');
  return db.product.findMany();
}

// write
async function createProduct(formData: FormData) {
  'use server';
  await requireAdmin();                              // never trust the caller
  const data = ProductSchema.parse(Object.fromEntries(formData));
  await db.product.create({ data });
  updateTag('products');                             // the next read is fresh
}

<form action={createProduct}>…</form>
```

**Why it's a trap:** caching defaults changed between versions 14, 15 and 16. Say which version you mean. Caching user-specific data under a shared key leaks it to others.

#### Q91. 🔴 SPA, SSR, SSG or React Server Components: how do you choose a rendering strategy? {#spa-ssr-ssg-react-server}
**Answer:** Decide **per page**, from SEO, freshness, personalisation and infrastructure.

| Strategy | HTML built | Fits | Cost |
|---|---|---|---|
| **SPA** | in the browser | apps behind login | slower first load, weak SEO |
| **SSG** | at build | docs, marketing | stale until rebuilt |
| **ISR** | at build, then refreshed | catalogues | cache rules |
| **SSR** | at each request | fresh and public or personal pages | a server to run |

With SSR/SSG the page is visible before it is clickable: **hydration** is React attaching its handlers to the server HTML. **Server Components** are a separate idea: components that never ship JavaScript.

**Example:**

```text
Online shop:   home, blog        → SSG
               product pages     → ISR
               search results    → SSR
               back office       → SPA
```

**Why it's a trap:** choosing SSR "for performance" for an internal dashboard adds a server for no benefit.

#### Q92. 🔴 When would you adopt React Server Components, and what do they cost you? {#adopt-react-server-components-rsc}
**Answer:** A **Server Component** runs only on the server. It can read a database directly, and its code and libraries are **not** sent to the browser. It cannot use state, effects or event handlers: those go in **Client Components** (`'use client'`). Gains: smaller bundle, fewer request chains, streaming. Costs: two environments to understand, only serialisable props across the border, a framework requirement, a server, cache rules.

**Example:**

```tsx
// Server Component: secrets and heavy libraries stay here
export default async function Page() {
  const product = await db.product.find(1);
  return (
    <section>
      <h1>{product.name}</h1>
      <AddToCart id={product.id} />   {/* only plain data crosses */}
    </section>
  );
}

// AddToCart.tsx
'use client';
export function AddToCart({ id }: { id: number }) {
  const [added, setAdded] = useState(false);
  return <button onClick={() => setAdded(true)}>{added ? 'Added' : 'Add'}</button>;
}
```

**Why it's a trap:** one `'use client'` high in the tree sends everything it imports to the browser. Push it down to the leaves.

### 22. Architecture and design exercises {#topic-architecture}

**Think of it like this:** a city is not one giant house. Give each district clear borders, shared roads (the design system) and rules.

```text
src/features/{cart,search,account}/   src/shared/{ui,api}/
```

#### Q93. 🔴 When are micro-frontends a good idea, and what are the alternatives? {#micro-frontends-good-idea-alternatives}
**Answer:** **Micro-frontends** split one web app into parts that are built and deployed separately. They solve a **people** problem (many teams blocking each other on releases) or a gradual migration. They do not make anything faster or simpler: risk of duplicated React, inconsistent UI, harder auth and routing, more pipelines. Try first: a **modular monorepo** with enforced borders, a versioned design system, feature flags.

**Example:**

```js
// Module Federation: the shell loads another team's app at runtime
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { checkout: 'checkout@https://cdn.example.com/checkout/remoteEntry.js' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },  // one React only
});
```

**Why it's a trap:** adopting them with one team gives all the costs and none of the benefit. Split by business domain, never by component.

#### R13. 🔴 Design a reusable validated form, a searchable multi-select dropdown and a `useDebounce` hook. {#design-reusable-form-dropdown-debounce-hook}
**Answer:**

- **Form**: take a schema and field definitions; React Hook Form + Zod; errors linked with `aria-describedby`; disable submit while pending.
- **Multi-select**: controlled (`value`, `options`, `onChange`); local state for query and open; keyboard (arrows, Enter, Escape, Backspace); the **combobox** ARIA pattern (or a proven library); virtualise long lists.
- **Debounce hook**: delay the value and cancel the timer in the cleanup.

**Example:**

```tsx
function useDebounce<T>(value: T, ms = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), ms);
    return () => clearTimeout(t);          // the next keystroke cancels this one
  }, [value, ms]);
  return debounced;
}

const q = useDebounce(query);
useQuery({ queryKey: ['users', q], queryFn: () => search(q), enabled: q.length > 1 });
```

#### R14. 🔴 Architect a dashboard with 100+ pages, a component library shared by several teams, and a frontend for 1M+ daily users. {#architect-dashboard-component-library-1m-users}
**Answer:** Start by asking about users, teams, SEO and devices. Then:

- **100+ pages**: folders by feature with enforced borders; lazy-loaded routes; React Query for server data; little global state; a shared API client; error boundaries per widget; virtualised tables.
- **Shared library**: its own versioned package; design tokens; accessible primitives; Storybook; semantic versioning and a deprecation policy.
- **1M+ users**: CDN with hashed files; SSR/SSG for public pages; performance budgets and real-user monitoring; error tracking; feature flags with progressive rollout; a backend for frontend to combine API calls.

**Example:**

```text
apps/dashboard
packages/ui          design system (Storybook)
packages/api-client  types generated from OpenAPI
packages/config      eslint, tsconfig
```

**Why it's a trap:** listing tools without saying which problem each one solves.

## 🎯 Real-world scenarios {#scenarios}

The scenarios follow the order of the topics. Say your own diagnosis before opening each answer.

### S1. The TypeScript build passes, but production crashes with a type error {#app-crashes-production-runtime-type}
- **Symptoms:** the build reports 0 errors, yet error tracking shows `TypeError: Cannot read properties of undefined` on a value the types said was always there.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** types are removed when the code runs. Search for `as` and `any` near the crash: data from outside (API, `localStorage`, an untyped library) was declared to have a shape that nobody checked.
- **Example:**

  ```ts
  const user = JSON.parse(text) as User;   // the compiler believes you
  user.email.toLowerCase();                // crash: the API did not send email
  ```

- **Resolution:** validate at the boundary with a schema (Zod), so bad data fails there, with a clear message.
- **Prevention:** in review, question every `as SomeType` on outside data. Default to `unknown` plus validation ([Q22](#unknown-considered-safer-any-typescript), [Q57](#design-typed-api-client-data)).

</details>

### S2. A clean build, but the app crashes on a third-party API response {#typescript-build-clean-but-app}
- **Symptoms:** a partner API sometimes returns `null` in a field your interface declares as `string`, and a string method on it crashes.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the interface was written by hand from one sample response and forced onto the JSON. TypeScript types are erased at build time (the same idea as [Java Q37](java-core-jvm.md#type-erasure-break)), so nothing checks the real answer.
- **Example:**

  ```ts
  interface ApiUser { id: string; email: string }
  const user = (await res.json()) as ApiUser;
  user.email.toLowerCase();   // email is null for unverified accounts
  ```

- **Resolution:** validate the response with a schema, learn the real nullability, and type it (`string | null`) so the compiler forces you to handle it.
- **Prevention:** treat any API you do not control as `unknown` until validated.

</details>

### S3. After reordering a list, ticks and typed text move to the wrong rows {#items-reorderable-list-occasionally-show}
- **Symptoms:** in a drag-and-drop list, or after deleting a row in the middle, a checkbox or typed value appears on another item.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the `key` is the array index. React matches rows by key, so after a reorder it keeps each row's state at the same **position** and only feeds it different data.
- **Example:**

  ```jsx
  {todos.map((todo, i) => <TodoRow key={i} todo={todo} />)}
  ```

- **Resolution:** use a stable id from the data: `key={todo.id}`.
- **Prevention:** lint against index keys. They are only safe for a list that never reorders, filters or loses items.

</details>

### S4. A form field loses focus after every character {#every-keystroke-form-field-loses}
- **Symptoms:** you type one letter and the cursor disappears. The bug appeared after someone "tidied up" by extracting a sub-component.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a component is declared **inside** another one. Each parent render creates a new function, so React sees a new component type: it removes the old input (with its focus and state) and creates another. Confirm with an effect with `[]` in the child: it runs on every keystroke.
- **Example:**

  ```tsx
  function Settings() {
    const [name, setName] = useState('');
    function NameField() {                       // new type on every render
      return <input value={name} onChange={e => setName(e.target.value)} />;
    }
    return <NameField />;
  }
  ```

- **Resolution:** declare the component at the top level of the file and pass values as props.
- **Prevention:** enable `react/no-unstable-nested-components`.

</details>

### S5. A component re-renders forever and freezes the tab {#component-enters-infinite-re-render}
- **Symptoms:** the tab stops responding; the console shows "Maximum update depth exceeded" or "Too many re-renders".

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** look for a `setState` called during render, or an effect that updates a value listed in its own dependencies. Also a dependency that is a new object on every render.
- **Example:**

  ```jsx
  function Broken() {
    const [count, setCount] = useState(0);
    setCount(count + 1);       // render → set → render → set …
    return <div>{count}</div>;
  }
  ```

- **Resolution:** move the update into an event handler. If it really belongs in an effect, add a condition. If the value can be computed, compute it instead of storing it.
- **Prevention:** keep the hooks lint rules on; do not silence them.

</details>

### S6. A `setInterval` counter is stuck on the same value {#counter-displayed-via-setinterval-inside}
- **Symptoms:** a timer started in `useEffect` should count up, but it goes to 1 and stays there.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a stale closure ([Q40](#stale-closure-useeffect-dependency-array)). With `[]`, the callback was created once and always sees the first `count`.
- **Example:**

  ```jsx
  useEffect(() => {
    const id = setInterval(() => setCount(count + 1), 1000);  // always 0 + 1
    return () => clearInterval(id);
  }, []);
  ```

- **Resolution:** use `setCount(c => c + 1)`: no need to read `count`, so `[]` is correct. Adding `count` to the dependencies also works but restarts the timer each time.
- **Prevention:** treat `exhaustive-deps` warnings as bugs.

</details>

### S7. The same API call is made twice when a component appears {#api-endpoint-called-twice-single}
- **Symptoms:** in development, the Network tab shows the same `GET` twice. The team does not know if production does it too.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `StrictMode` mounts, unmounts and mounts again **in development only**, to reveal effects without cleanup. If production also calls twice, look for a changing dependency or a component mounted twice.
- **Example:**

  ```text
  GET /api/user  200   first mount
  GET /api/user  200   StrictMode's second mount
  ```

- **Resolution:** make the effect safe to run twice (abort in cleanup), or use React Query, which shares identical requests. A `POST` caused by a user action belongs in the event handler, not in an effect.
- **Prevention:** do not remove `StrictMode` to hide the symptom.

</details>

### S8. "Can't perform a React state update on an unmounted component" {#console-repeatedly-logs-perform-react}
- **Symptoms:** the warning appears when users leave a page quickly on a slow network.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a request or subscription started by the component finishes after it has gone. **React 18 removed this warning**, so seeing it means an older version. The update itself is harmless; the missing cleanup may not be (wasted requests, live subscriptions, wrong-order answers).
- **Example:**

  ```jsx
  useEffect(() => { getUser(id).then(setUser); }, [id]);   // nothing cancels it
  ```

- **Resolution:** abort the request or unsubscribe in the cleanup ([Q15](#fetch-errors-abort)). If it cannot be cancelled, set an `ignore` flag in the cleanup and check it.
- **Prevention:** every effect that starts something says how to stop it. Do not add `isMounted` flags just to silence a message.

</details>

### S9. A displayed value drifts away from the prop it should show {#component-displayed-value-silently-drifts}
- **Symptoms:** an edit form sometimes shows old data, or the user's typing is suddenly overwritten.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a prop is copied into state and re-synced by an effect ([Q41](#copying-prop-local-state-via)): two sources of truth.
- **Example:**

  ```jsx
  const [draft, setDraft] = useState(props.value);
  useEffect(() => { setDraft(props.value); }, [props.value]);  // wipes the user's edit
  ```

- **Resolution:** display only → use the prop directly. Editable draft → initialise once and give the component `key={entity.id}`.
- **Prevention:** question every "prop → state → effect" in code review.

</details>

### S10. A long-running app gets slower until the tab crashes {#long-lived-single-page-app}
- **Symptoms:** a dashboard left open all day becomes slow; memory grows with each refresh or page change; handlers fire several times.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** compare two **heap snapshots** (DevTools → Memory) before and after repeating an action. Usual causes: listeners, intervals or sockets never removed; lists that only grow; module-level caches holding old data.
- **Example:**

  ```tsx
  useEffect(() => {
    const onMessage = (m: Message) => setMessages(all => [...all, m]);  // grows forever
    socket.on('message', onMessage);                                    // never removed
  }, []);
  ```

- **Resolution:** remove the listener in cleanup (`return () => socket.off('message', onMessage)`), keep only the last N items, abort requests. Repeat the measurement: memory stays flat.
- **Prevention:** keep `StrictMode`, add a soak test for long-running screens, and check every `subscribe` has its `unsubscribe`.

</details>

### S11. Passing one new value down five layers means a huge diff {#refactor-pass-new-value-five}
- **Symptoms:** to give one deep component a new value, every component on the way must change, although none of them uses it.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** prop drilling ([Q34](#prop-drilling-decide-lifting-state)) has become expensive.
- **Example:**

  ```jsx
  <Page locale={locale}><Layout locale={locale}><Sidebar locale={locale}>
    <Widget locale={locale} />
  </Sidebar></Layout></Page>
  ```

- **Resolution:** first try composition (`children`). For widely used, rarely changing values (user, theme, locale) use Context; for large or fast-changing state, a store ([Q59](#decide-context-usereducer-dedicated-state)).
- **Prevention:** when adding a value, ask which components really need it.

</details>

### S12. Toggling dark mode re-renders the whole app {#changing-small-piece-app-wide}
- **Symptoms:** changing one global setting makes large, unrelated parts of the page re-render and stutter.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** one big context holds everything; every reader re-renders when any part changes ([Q47](#performance-pitfall-react-context-become)).
- **Example:**

  ```jsx
  <AppContext value={{ theme, user, flags }}>   {/* new object each render */}
    <App />
  </AppContext>
  ```

- **Resolution:** split into `ThemeContext`, `UserContext`, `FlagsContext`; memoise each value. For a theme, CSS variables on `<html>` often need no re-render at all.
- **Prevention:** group in a context only what changes together.

</details>

### S13. Search results sometimes show an older query {#search-results-occasionally-show-results}
- **Symptoms:** after typing quickly, the list jumps back to results for a shorter word, while the input shows the full word.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a **race condition**: answers do not arrive in the order requests were sent. A slow answer for "ca" lands after the answer for "cart".
- **Example:**

  ```jsx
  useEffect(() => {
    fetch(`/search?q=${query}`).then(r => r.json()).then(setResults);
  }, [query]);
  ```

- **Resolution:** abort the previous request in the cleanup, or use React Query with `query` in the key. Debouncing reduces requests but does not fix the order.
- **Prevention:** any fetch driven by fast-changing input needs an answer for out-of-order responses.

</details>

### S14. After editing a record, the list still shows the old data {#after-editing-record-list-page}
- **Symptoms:** you rename a customer, go back to the list, and see the old name until you reload.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the cache does not know your write changed the list ([Q55](#query-keys-react-query-tanstack)). Nothing invalidated it, or the invalidation key does not match the list's key. React Query DevTools shows the list still "fresh".
- **Example:**

  ```tsx
  const update = useMutation({ mutationFn: api.updateCustomer });   // no cache handling
  // list:   ['customer-list', { page }]     detail: ['customer', id]
  ```

- **Resolution:** restructure keys as `['customers','list',…]` and `['customers','detail',id]`, then invalidate `['customers']` in `onSuccess`. For instant feedback, also `setQueryData` with the returned record.
- **Prevention:** keep a key factory next to the API functions; for each mutation ask "which screens show this?".

</details>

### S15. An optimistic "like" button flickers and shows the wrong count {#like-button-optimistic-update-flickers}
- **Symptoms:** on double clicks the count jumps up and down; on bad networks it shows "liked" although nothing was saved.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** three things are missing: cancelling refetches that overwrite the guess, **rollback** on failure, and handling several clicks whose answers arrive out of order.
- **Example:**

  ```tsx
  useMutation({
    mutationFn: api.like,
    onMutate: id => {
      qc.setQueryData<Post>(['post', id], p => p && { ...p, likes: p.likes + 1 });
    },                              // no cancel, no snapshot, no onError
  });
  ```

- **Resolution:** in `onMutate`, `cancelQueries`, save the previous value and write the guess; in `onError`, restore it; in `onSettled`, invalidate. Send the wanted state (`liked: true`) rather than "+1", so retries do not count twice.
- **Prevention:** one shared pattern for optimistic updates, and a test with a failing, slow mock response.

</details>

### S16. An error in `onClick` is not caught by the error boundary {#error-thrown-inside-button-onclick}
- **Symptoms:** the app has an error boundary, yet a bug in a click handler shows no fallback, only an error in the console and a button that does nothing.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** boundaries only catch errors thrown while rendering and in lifecycle code ([Q60](#react-error-boundaries-catch-explicitly)). Handlers run outside that.
- **Example:**

  ```jsx
  <ErrorBoundary>
    <button onClick={() => { throw new Error('boom'); }}>Pay</button>
  </ErrorBoundary>
  ```

- **Resolution:** `try`/`catch` in the handler and show a message. To send it to the boundary on purpose, store the error in state and throw during render, or use `showBoundary` from `react-error-boundary`.
- **Prevention:** write the rule down in team conventions and add global error reporting.

</details>

### S17. Typing in an input feels laggy {#typing-text-input-feels-laggy}
- **Symptoms:** letters appear with a visible delay, especially on a large page.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** profile one keystroke. The state sits high in the tree, so a heavy part re-renders before the letter shows.
- **Example:**

  ```jsx
  function Page() {
    const [text, setText] = useState('');
    return (<>
      <input value={text} onChange={e => setText(e.target.value)} />
      <ExpensiveChart data={text} />
    </>);
  }
  ```

- **Resolution:** move the state down next to the input; if the heavy part needs the value, pass `useDeferredValue(text)` to a memoised component.
- **Prevention:** keep form state as local as possible, and profile before adding debounce.

</details>

### S18. A table becomes janky with a few thousand rows {#large-table-becomes-visibly-janky}
- **Symptoms:** smooth with 100 rows, dropped frames and slow filtering with 5,000.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the Profiler shows every row rendering, and all rows exist in the DOM although about 20 are visible.
- **Example:**

  ```text
  keystroke in filter → 4,000 <Row> renders, ~20 visible
  ```

- **Resolution:** virtualise the list ([Q68](#large-data-table-becomes-noticeably)), memoise filtering, or paginate on the server.
- **Prevention:** agree a row count above which lists must be virtualised or paginated.

</details>

### S19. A refactor with no visible change breaks many tests {#refactor-doesn-change-any-user}
- **Symptoms:** renaming a state variable or moving to `useReducer` breaks dozens of tests, though the screen behaves the same.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the tests check **implementation** (internal state, component tree) instead of behaviour ([Q76](#test-react-component-per-react)).
- **Example:**

  ```jsx
  expect(wrapper.instance().state.isOpen).toBe(true);   // breaks on refactor
  expect(screen.getByRole('dialog')).toBeVisible();     // survives
  ```

- **Resolution:** rewrite them to act like a user: find by role or label, click, type, check what is visible.
- **Prevention:** prefer `getByRole` and `getByLabelText` over `getByTestId`.

</details>

### S20. The first load is slow and there is one huge JavaScript file {#initial-page-load-time-slow}
- **Symptoms:** the landing page takes seconds; the bundle analyser shows one big file with admin and editor code.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** no code splitting: every visitor downloads every feature.
- **Example:**

  ```bash
  npx source-map-explorer dist/assets/index-*.js   # build with source maps
  ```

- **Resolution:** split by route with `React.lazy` + `Suspense` ([Q61](#suspense-enable-code-splitting)); load heavy editors and charts when the user opens them.
- **Prevention:** watch bundle size in CI.

</details>

### S21. The initial bundle tripled after a "harmless" change {#initial-javascript-bundle-doubled-after}
- **Symptoms:** the main file goes from 300 KB to 900 KB; the change only imported an icon and a helper.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** open a bundle analyser. Typical culprits: a **barrel file**, a CommonJS library that cannot be tree-shaken, or a heavy module imported statically.
- **Example:**

  ```ts
  import { format } from 'lodash';          // whole library
  import { Icon } from '@/components';      // barrel: may pull everything
  import { HugeChart } from './HugeChart';  // in the first load
  ```

- **Resolution:** `lodash-es` or `lodash/…` paths, import from the component's own file, lazy-load heavy parts, set `sideEffects` correctly in your packages.
- **Prevention:** a size budget that fails the pull request (`size-limit`).

</details>

### S22. "Text content does not match server-rendered HTML" {#console-shows-text-content-match}
- **Symptoms:** on a server-rendered page the console reports a hydration mismatch; users see a flash of the wrong time or a logged-out header.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the first client render must produce the same HTML as the server. Suspects: `new Date()`, `Math.random()`, `window`/`localStorage`, locale or time zone formatting, invalid nesting (`<div>` inside `<p>`).
- **Example:**

  ```tsx
  function Greeting() {
    const hour = new Date().getHours();             // server and user differ
    const theme = localStorage.getItem('theme');    // does not exist on the server
    return <p className={theme ?? 'light'}>{hour < 12 ? 'Good morning' : 'Good afternoon'}</p>;
  }
  ```

- **Resolution:** render a server-safe value first and update it in an effect; use `useId` for ids; pass time and locale from the server; load truly client-only widgets without SSR. `suppressHydrationWarning` only for a single unavoidable difference.
- **Prevention:** run end-to-end tests on the production build and fail on hydration errors.

</details>

### S23. The end-to-end suite fails 10% of the time, and the team now ignores its failures {#end-end-suite-fails-10}
- **Symptoms:** Nightly end-to-end runs are red most mornings; reruns usually pass; a real regression shipped last
  week because its failure was dismissed as "flaky again".

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Classify the last 30 failures from traces: timing (fixed waits, animations), shared test data
  (two tests using the same account), environment instability (a dependency down), and selectors broken by UI
  changes. Usually two or three causes explain most failures.
- **Example:**

  ```text
  12 failures: shared user "e2e@test.com" modified by a parallel test
   8 failures: waitForTimeout(2000) too short on CI
   5 failures: payment sandbox timeout
   5 failures: real bugs
  ```

- **Resolution:** Give each test its own data created through the API, replace fixed waits with web-first assertions,
  stub the payment sandbox, and move non-critical journeys down to component tests.
- **Prevention:** Publish a per-test flakiness dashboard, quarantine with an owner and deadline, cap the suite size,
  and make a red end-to-end run block the release until someone triages it.

</details>

### S24. A visual bug ships even though snapshot tests cover the component, because the snapshot was just updated {#snapshot-tests-rubber-stamped}
- **Symptoms:** The checkout button disappears on mobile; the PR contained a 900-line `__snapshots__` diff that the reviewer approved with "snapshots updated".

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** Large snapshots fail on every change, so the team runs `-u` by reflex. They assert 'nothing changed', not 'the behavior is correct', and nobody reads a 900-line DOM diff.
- **Resolution:** Replace big component snapshots with behavior assertions (Testing Library: `getByRole('button', { name: /pay/i })` is visible and enabled), keep small inline snapshots only for stable serialized output, and add visual regression screenshots (Playwright) for key pages reviewed as images.
- **Prevention:** Review rule: a snapshot update must be explained in the PR; lint rule capping snapshot size; CI that fails if snapshots are updated without the `snapshot-update` label.

</details>

## 🎤 Oral quiz {#oral-quiz}

Ten questions picked across the levels. Answer each **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Then open the answer and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. [Q7. 🟢 What are scope and closures?](#scope-closures)
2. [R4. 🟡 Explain the JavaScript event loop and how async tasks run.](#js-event-loop-async-tasks)
3. [Q28. 🟢 Why does React re-render, and how do keys affect reconciliation of a list?](#react-re-render-keys-affect)
4. [Q40. 🟡 What is a stale closure in `useEffect`, and how does the dependency array relate to it?](#stale-closure-useeffect-dependency-array)
5. [Q47. 🟡 What's the performance pitfall with React Context, and when does it become a real problem?](#performance-pitfall-react-context-become)
6. [Q55. 🟡 How do query keys work in React Query, and why are they a classic source of stale or wrong data?](#query-keys-react-query-tanstack)
7. [Q68. 🔴 A large data table becomes janky when scrolling or filtering. Walk through diagnosing and fixing it.](#large-data-table-becomes-noticeably)
8. [Q83. 🟡 Where do you store authentication tokens in the browser?](#token-storage-auth-frontend)
9. [S5. A component re-renders forever and freezes the tab](#component-enters-infinite-re-render)
10. [S14. After editing a record, the list still shows the old data](#after-editing-record-list-page)

## 📌 Cheat-sheet {#cheat-sheet}

### Web, JavaScript, TypeScript

> **Start here:** the browser runs one thread, copy instead of mutating, and types do not exist at runtime.

- **Page load**: DNS → HTTP → HTML → DOM + CSSOM → layout → paint → JavaScript.
- **CORS**: the server allows the origin; nothing to fix in React. Not authentication.
- **`const`** protects the name, not the content; spread is shallow.
- **Closure**: a function remembers the variables around it.
- **Event loop**: synchronous code, then all microtasks, then one macrotask.
- **`fetch`**: check `res.ok`; cancel with `AbortSignal`; run independent requests with `Promise.all`.
- **`unknown` over `any`**; unions + narrowing; validate outside data with a schema.

### React basics

> **Start here:** props come down, events go up, state drives the screen.

- **JSX** = function calls returning objects. **`key`** = stable id, never the index of a changing list.
- **Never** declare a component inside a component.
- **State** is a snapshot per render; use `setX(prev => …)`; never mutate.
- **Hooks**: top level only, same order every render.
- **`useState`** redraws, **`useRef`** does not.
- **Forms**: controlled to react while typing; React Hook Form + Zod for big forms; validate on the server too.

### Effects and sharing

> **Start here:** user action → handler; outside system → effect with cleanup; derivable → compute.

- **Dependencies** = everything the effect reads. **Cleanup** = undo.
- **Stale closure**: add the dependency or use a functional update.
- **Do not** sync props into state; use `key` to reset.
- **Custom hooks** share logic, not state. **Context** re-renders all readers. **Reducer** for linked transitions.

### Styling and routing

> **Start here:** flexbox for one direction, grid for two, shareable state in the URL.

- `box-sizing: border-box`; mobile first; CSS Modules or Tailwind.
- A protected route hides a screen; the API protects the data.

### Data and state

> **Start here:** server data goes in React Query, not in your own `useState`.

- **Query key** lists every input; invalidate after writes.
- **`staleTime`** freshness, **`gcTime`** unused-data lifetime.
- **Optimistic**: cancel, snapshot, write, roll back, invalidate.
- **Stores**: select the smallest slice.

### Errors, React 19 and performance

> **Start here:** measure first; fix the real cause.

- **Error boundaries**: render errors only, not handlers or async.
- **Lazy + Suspense**: smaller first load.
- **React 19**: Actions, `useActionState`, `useOptimistic`, `use` (stable promise).
- **`memo`** fails with new objects or functions; the React Compiler automates most of it.
- **Big lists**: virtualise. **Web Vitals**: LCP < 2.5 s, INP < 200 ms, CLS < 0.1.

### Quality, security, delivery

> **Start here:** test behaviour, use real HTML elements, trust nothing from the browser.

- **Tests**: Testing Library by role; MSW for the API; a few Playwright journeys.
- **A11y**: `button`, `label`, keyboard, focus, contrast.
- **i18n**: ISO-8601 UTC + place time zone; `Intl`.
- **XSS**: never unsanitised `dangerouslySetInnerHTML`. **CSRF**: `SameSite` + token. **Tokens**: `HttpOnly` cookie or BFF.
- **Build**: `tsc --noEmit` in CI; frontend env variables are public.
- **Next.js**: server by default, `'use client'` at the leaves, Server Actions are public endpoints.
- **Micro-frontends** solve team scaling, not speed.
- **RTL** — query by role/label/text; `userEvent`; `findBy*` for async. *Role queries double as accessibility checks.*
- **MSW** — mock HTTP at the network layer; reuse handlers in Storybook and dev.
- **Playwright/Cypress** — few journeys, own data via API, resilient selectors, auto-waiting, max one retry.
