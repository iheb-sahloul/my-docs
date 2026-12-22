# Angular & TypeScript

This module is ordered as a **learning path**: start at the top if you are new, jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the expert / internals question (🔴).

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario.

**Version:** the examples use **Angular 22** and **TypeScript 6**. Older syntax you will meet in existing projects is mentioned where it matters and gathered in [Architecture and legacy code](#topic-architecture).

**Running example:** a small online shop with products, a cart and a checkout. Most snippets use these types:

```ts
export interface Product { id: number; name: string; price: number; stock: number; imageUrl?: string }
export interface CartLine { product: Product; qty: number }
```

## 🧭 Study path

Follow the topics in this order; each one builds on the previous.

1. [Before you start: the web and JavaScript](#topic-web-js) — Q1–Q2
2. [TypeScript basics](#topic-typescript) — Q3–Q7
3. [TypeScript going further](#topic-typescript-advanced) — Q8–Q13
4. [What Angular is](#topic-angular-intro) — Q14–Q16
5. [Components and templates](#topic-components) — Q17–Q20
6. [Component communication](#topic-communication) — Q21–Q23
7. [Directives](#topic-directives) — Q24–Q25
8. [Pipes](#topic-pipes) — Q26–Q27
9. [Services and dependency injection](#topic-di) — Q28–Q30
10. [Signals](#topic-signals) — Q31–Q35
11. [Lifecycle and DOM access](#topic-lifecycle) — Q36–Q37
12. [Routing](#topic-routing) — Q38–Q41
13. [Forms](#topic-forms) — Q42–Q45
14. [HTTP](#topic-http) — Q46–Q49
15. [RxJS](#topic-rxjs) — Q50–Q54
16. [State management](#topic-state) — Q55–Q57
17. [Styling](#topic-styling) — Q58–Q59
18. [Change detection and performance](#topic-performance) — Q60–Q63
19. [Server-side rendering and hydration](#topic-ssr) — Q64–Q65
20. [Testing](#topic-testing) — Q66–Q68
21. [Security, accessibility, internationalisation](#topic-security) — Q69–Q72
22. [Tooling, build and deployment](#topic-tooling) — Q73–Q75
23. [Architecture and legacy code](#topic-architecture) — Q76–Q79

Then practise with the [real-world scenarios](#scenarios), the [oral quiz](#oral-quiz) and the [cheat-sheet](#cheat-sheet).

## 📘 Core topics (beginner → expert)

### 1. Before you start: the web and JavaScript {#topic-web-js}

**Think of it like this:** HTML is the walls of a house, CSS is the paint, JavaScript is the electricity. Angular is a kit of prefabricated rooms with the wiring already planned.

The [React & TypeScript module](react-typescript.md#topic-web-platform) explains the browser, HTTP and JavaScript in detail. This is the minimum you need for Angular.

#### Q1. 🟢 What must I know about the browser before learning Angular? {#browser-minimum}
**Answer:**

- The server sends **HTML**; the browser turns it into the **DOM** (Document Object Model: the page as a tree of objects).
- **CSS** says how the tree looks. **JavaScript** changes the tree while the user clicks and types.
- The browser talks to your backend with **HTTP** requests, usually exchanging **JSON** (text that describes objects).
- A **SPA** (Single-Page Application) loads one HTML page, then redraws parts of it in JavaScript instead of loading a new page. Angular is mostly used this way.

**Example:**

```html
<p id="total">0 €</p>
<button onclick="document.getElementById('total').textContent = '20 €'">Add</button>
```

Angular does this update for you: you change a value, it changes the DOM.

**Why it's a trap:** anything that runs in the browser can be read and changed by the user. Prices, permissions and validation must be checked again on the server.

#### Q2. 🟢 Which JavaScript features do I use every day in Angular? {#javascript-minimum}
**Answer:**

| Feature | What it means | Example |
|---|---|---|
| `const` / `let` | a name that cannot / can be reassigned | `const tax = 0.2` |
| Arrow function | a short function that keeps the outer `this` | `p => p.price` |
| Destructuring | take values out of an object | `const { name } = product` |
| Spread `...` | copy and extend | `{ ...line, qty: 2 }` |
| `map`, `filter`, `reduce` | transform a list without changing it | see below |
| `?.` and `??` | "only if it exists" and "default if null or undefined" | `user?.name ?? 'Guest'` |
| `async` / `await` | wait for a slow operation without freezing the page | `await fetch(url)` |
| `import` / `export` | share code between files | `export class Cart {}` |

**Example:**

```ts
const total = lines
  .filter(line => line.qty > 0)
  .reduce((sum, line) => sum + line.product.price * line.qty, 0);
```

**Why it's a trap:** `push` changes the existing array, so Angular signals do not notice it ([Q34](#signal-immutability-equality)). Prefer `[...items, newItem]`. More in the [JavaScript](react-typescript.md#topic-javascript) and [asynchronous JavaScript](react-typescript.md#topic-async) topics.

### 2. TypeScript basics {#topic-typescript}

**Think of it like this:** types are labels on kitchen jars. They stop you from putting salt in the sugar jar *while you cook*. Nobody checks the labels once the cake is served: types disappear when the code runs.

```ts
let stock: number = 10;
stock = 'many';   // error in the editor, before running anything
```

#### Q3. 🟢 What is TypeScript and why does Angular use it? {#typescript-what-why}
**Answer:** TypeScript is JavaScript plus **types**. A **compiler** (`tsc`) checks the types, then removes them and produces plain JavaScript. Angular is written in TypeScript and also checks your **templates** with the same types, so a typo such as `product.pirce` fails the build instead of showing an empty cell to a customer.

**Example:**

```ts
function lineTotal(price: number, qty: number): number {
  return price * qty;
}
lineTotal(9.9, 2);     // ok
lineTotal('9.9', 2);   // compile error: string is not a number
```

**Why it's a trap:** types give **no protection at runtime**. If the API sends `"9.9"` as text, the program runs with a string, whatever your interface says ([Q12](#unknown-any-never)).

#### Q4. 🟢 What are the basic types, and what is type inference? {#basic-types-inference}
**Answer:**

```ts
const name: string = 'Mug';
const price: number = 9.9;              // no separate int / float
const inStock: boolean = true;
const tags: string[] = ['kitchen'];
const pair: [string, number] = ['Mug', 9.9];   // tuple: fixed positions
let coupon: string | null = null;       // union: one or the other
```

**Inference** means TypeScript guesses the type from the value, so you usually write nothing. Annotate function **parameters**, public return types and empty containers; let inference do the rest.

**Example:**

```ts
let qty = 1;                  // inferred: number
const status = 'PAID';        // inferred: the literal type 'PAID'
const items: Product[] = [];  // annotate: an empty array says nothing
```

**Why it's a trap:** `String`, `Number`, `Boolean` with capital letters are object wrappers, not the types you want. Always use lowercase.

#### Q5. 🟢 How do you type functions? {#typing-functions}
**Answer:** Type each parameter and, for public functions, the result. `?` makes a parameter optional, `= value` gives a default, `...` collects the rest. `void` means "returns nothing useful". An `async` function returns a `Promise<T>` (a value that arrives later).

**Example:**

```ts
function price(base: number, discount = 0, label?: string): string {
  const final = base * (1 - discount);
  return label ? `${label}: ${final}` : `${final}`;
}

const sum = (...values: number[]): number => values.reduce((a, b) => a + b, 0);

async function loadProduct(id: number): Promise<Product> {
  const res = await fetch(`/api/products/${id}`);
  return res.json();
}
```

**Why it's a trap:** an optional parameter `label?: string` has type `string | undefined` inside the function, so you must handle the missing case.

#### Q6. 🟢 `interface` or `type`: how do you describe objects? {#interface-vs-type}
**Answer:** Both describe the **shape** of an object. An `interface` can be extended and re-opened; a `type` alias can also name unions, tuples and computed types. A simple rule: `interface` for objects, `type` for everything else.

**Example:**

```ts
interface Product { id: number; name: string; readonly sku: string; note?: string }
interface DigitalProduct extends Product { downloadUrl: string }

type OrderStatus = 'NEW' | 'PAID' | 'SHIPPED';        // only a type can do this
type ProductPreview = Pick<Product, 'id' | 'name'>;
```

`readonly` forbids reassignment in your code; `?` marks an optional property.

**Why it's a trap:** TypeScript is **structural**: two types with the same shape are interchangeable, whatever their names. This differs from Java, where the class name matters.

#### Q7. 🟡 What are literal types and `enum`, and which should you prefer? {#literal-types-vs-enum}
**Answer:** A **literal type** allows exact values only: `'NEW' | 'PAID'`. An `enum` is a TypeScript construct that also creates a real object at runtime. Prefer literal unions: they are lighter, match JSON as is, and get full autocompletion.

**Example:**

```ts
type Status = 'NEW' | 'PAID' | 'SHIPPED';

// When you also need the list at runtime (a dropdown):
const STATUSES = ['NEW', 'PAID', 'SHIPPED'] as const;
type StatusFromList = (typeof STATUSES)[number];
```

**Why it's a trap:** a numeric `enum` starts at `0`, so `if (status)` is false for the first value.

### 3. TypeScript going further {#topic-typescript-advanced}

**Think of it like this:** a parcel that may contain a book or a cup. Before reading it, you open it and check which one it is. TypeScript forces you to check.

```ts
function show(value: string | number) {
  return typeof value === 'string' ? value.toUpperCase() : value.toFixed(2);
}
```

#### Q8. 🟡 What are unions, narrowing and discriminated unions? {#discriminated-unions-narrowing}
**Answer:** A **union** (`A | B`) means "one of these". **Narrowing** is how TypeScript learns which one, from checks such as `typeof`, `in`, `instanceof` or `===`. A **discriminated union** gives every variant a common field with a different literal value. It makes impossible states impossible to write.

**Example:**

```ts
type CartState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'ready'; lines: CartLine[] };

function title(state: CartState): string {
  switch (state.status) {
    case 'loading': return 'Loading…';
    case 'error':   return state.message;          // only exists here
    case 'ready':   return `${state.lines.length} items`;
    default: { const unreachable: never = state; return unreachable; }
  }
}
```

**Why it's a trap:** three booleans (`isLoading`, `hasError`, `isReady`) allow eight combinations, most of them nonsense. The `never` line makes the build fail when someone adds a variant and forgets the `case`.

#### Q9. 🟡 What are generics? {#generics-basics}
**Answer:** A **generic** is a type with a blank to fill in: "a box of *something*". You write the logic once and keep the precise type. You already use them: `Array<Product>`, `Promise<Product>`, `signal<number>`.

**Example:**

```ts
interface Page<T> { items: T[]; total: number }

function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

// "T can be anything that has an id"
function byId<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

const page: Page<Product> = { items: [], total: 0 };
```

**Why it's a trap:** `http.get<Product>(url)` does **not** check anything. The generic is a promise you make to the compiler about data it cannot see.

#### Q10. 🟡 Which utility types should you know? {#utility-types}
**Answer:** They build a new type from an existing one, so you do not copy fields by hand.

| Utility | Result |
|---|---|
| `Partial<T>` | all properties optional (a patch) |
| `Required<T>` | all properties mandatory |
| `Readonly<T>` | no reassignment |
| `Pick<T, K>` / `Omit<T, K>` | keep / remove some properties |
| `Record<K, V>` | an object with keys `K` and values `V` |
| `ReturnType<F>` | what function `F` returns |
| `Awaited<P>` | what a promise resolves to |

**Example:**

```ts
type NewProduct = Omit<Product, 'id'>;                 // the server creates the id
type ProductPatch = Partial<NewProduct>;
const labels: Record<OrderStatus, string> = { NEW: 'New', PAID: 'Paid', SHIPPED: 'Shipped' };
```

**Why it's a trap:** `Readonly` and `readonly` are shallow and exist only at compile time. Nested objects can still be changed.

#### Q11. 🟢 How do classes work in TypeScript? {#typescript-classes}
**Answer:** A **class** bundles data and functions; `new` creates an object from it. `private`, `protected` and `readonly` control access at compile time; `#field` is private even at runtime. In Angular, components and services are classes.

**Example:**

```ts
class Cart {
  private lines: CartLine[] = [];

  constructor(readonly currency: string = 'EUR') {}   // declares and assigns a property

  add(product: Product, qty = 1): void {
    this.lines = [...this.lines, { product, qty }];
  }

  get total(): number {
    return this.lines.reduce((sum, l) => sum + l.product.price * l.qty, 0);
  }
}
```

In Angular templates, use `protected` for members used only by the template, and `private` for the rest.

**Why it's a trap:** passing a method as a callback (`setTimeout(cart.add, 100)`) loses `this`. Use an arrow function: `setTimeout(() => cart.add(mug), 100)`.

#### Q12. 🟡 `unknown`, `any` and `never`: what is the difference? {#unknown-any-never}
**Answer:** `any` switches type checking **off**, and it spreads to everything it touches. `unknown` means "I do not know yet": you must check before using it. `never` means "this cannot happen". Use `unknown` for data from outside and validate it.

**Example:**

```ts
function isProduct(value: unknown): value is Product {   // type guard
  return typeof value === 'object' && value !== null
    && 'id' in value && typeof value.id === 'number'
    && 'price' in value && typeof value.price === 'number';
}

const data: unknown = JSON.parse(text);
if (isProduct(data)) console.log(data.price);   // safe here
```

For large APIs, a schema library such as **Zod** or types generated from the backend's **OpenAPI** description avoid writing guards by hand.

**Why it's a trap:** `data as Product` silences the compiler without checking anything.

#### Q13. 🔴 What are decorators and `strict` mode, and why do they matter in Angular? {#decorators-strict-mode}
**Answer:** A **decorator** (`@Something`) is a label on a class that gives extra information. Angular reads `@Component`, `@Directive`, `@Pipe`, `@Service` and `@Injectable` at build time to generate code.

`"strict": true` in `tsconfig.json` turns on the important checks, mainly `strictNullChecks` (`null` is not a `string`) and `noImplicitAny`. Angular's `strictTemplates`, on by default, applies the same rigour to HTML.

**Example:**

```jsonc
// tsconfig.json
{
  "compilerOptions": { "strict": true, "noImplicitOverride": true },
  "angularCompilerOptions": { "strictTemplates": true }
}
```

**Why it's a trap:** `product!.name` (the **non-null assertion**) hides the warning, not the bug. Use it only when you can prove the value exists.

### 4. What Angular is {#topic-angular-intro}

**Think of it like this:** React is a very good hammer; you choose the rest of the toolbox. Angular is the whole toolbox: screens, navigation, forms, HTTP and tests come in the box.

```ts
@Component({ selector: 'app-root', template: `<h1>{{ title }}</h1>` })
export class App {
  protected title = 'My shop';
}
```

#### Q14. 🟢 What is Angular, and how is it different from React and AngularJS? {#angular-what-is}
**Answer:** Angular is a **framework** from Google for building web applications in TypeScript. A framework gives you a structure and ready-made parts: components, **dependency injection** (Angular hands you the objects you ask for), router, forms, HTTP client, testing and a command-line tool.

| | Angular | React |
|---|---|---|
| Nature | complete framework | UI library |
| Markup | HTML templates | JSX (markup inside JavaScript) |
| Choices to make | few | many |

**AngularJS** (version 1) is a different, obsolete framework. "Angular" means version 2 and later.

**Example:** a team that needs routing, forms and HTTP gets them from `@angular/router`, `@angular/forms` and `@angular/common/http`, released together with the same version.

**Why it's a trap:** searching the web often returns old answers (`NgModule`, `*ngIf`). Check the version on [angular.dev](https://angular.dev).

#### Q15. 🟢 How do you create and run a project, and what are the files for? {#cli-project-structure}
**Answer:** The **CLI** (command-line interface) `ng` creates, runs, tests and builds the project.

```bash
npm install -g @angular/cli
ng new shop
cd shop
ng serve                        # http://localhost:4200
ng generate component product-card
ng test
ng build
```

```text
shop/
  angular.json        how to build
  package.json        dependencies and scripts
  tsconfig.json       TypeScript settings
  src/
    index.html        the single HTML page, contains <app-root>
    main.ts           starts the application
    styles.css        global styles
    app/
      app.ts          root component
      app.config.ts   application-wide providers
      app.routes.ts   URL → component
      products/       one folder per feature
```

**Why it's a trap:** recent versions name files `product-card.ts` and classes `ProductCard`. Older projects use `product-card.component.ts` and `ProductCardComponent`. Both work; follow the project's style.

#### Q16. 🟡 How does an Angular application start? {#bootstrap-application}
**Answer:** `main.ts` calls `bootstrapApplication` with the root component and a configuration. **Providers** are recipes that tell dependency injection what to create.

**Example:**

```ts
// main.ts
bootstrapApplication(App, appConfig).catch(err => console.error(err));

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
  ],
};
```

Angular finds `<app-root>` in `index.html` and draws `App` inside it.

**Why it's a trap:** old projects call `platformBrowserDynamic().bootstrapModule(AppModule)`. That is the `NgModule` style ([Q77](#ngmodule-vs-standalone)).

### 5. Components and templates {#topic-components}

**Think of it like this:** a component is a LEGO brick: its own shape (HTML), colour (CSS) and behaviour (TypeScript). A screen is bricks inside bricks.

```ts
@Component({
  selector: 'app-price',
  template: `<strong>{{ amount }} €</strong>`,
})
export class Price {
  protected amount = 9.9;
}
```

#### Q17. 🟢 What is a component made of? {#component-anatomy}
**Answer:**

- a **class**: the data and the actions;
- a **template**: the HTML, inline or in `templateUrl`;
- **styles**, which apply only to this component;
- a **selector**: the HTML tag that uses it;
- **imports**: the other components, directives and pipes the template needs.

Components are **standalone**: each one declares its own imports.

**Example:**

```ts
@Component({
  selector: 'app-product-card',
  imports: [CurrencyPipe],
  templateUrl: './product-card.html',
  styleUrl: './product-card.css',
})
export class ProductCard {
  protected product: Product = { id: 1, name: 'Mug', price: 9.9, stock: 3 };
}
```

```html
<h3>{{ product.name }}</h3>
<p>{{ product.price | currency:'EUR' }}</p>
```

**Why it's a trap:** forgetting to add a child component to `imports` gives `'app-x' is not a known element`.

#### Q18. 🟢 What are the four kinds of binding? {#template-bindings}
**Answer:** **Binding** connects the class and the HTML.

| Syntax | Direction | Meaning |
|---|---|---|
| `{{ value }}` | class → view | **interpolation**: print text |
| `[prop]="value"` | class → view | **property binding** |
| `(event)="act()"` | view → class | **event binding** |
| `[(ngModel)]="value"` | both | **two-way binding** ("banana in a box") |

**Example:**

```html
<img [src]="product.imageUrl" [alt]="product.name">
<button [disabled]="product.stock === 0" (click)="add(product)">Add</button>
<input [value]="query" (input)="search($event)">
<div [class.sold-out]="product.stock === 0" [style.width.px]="width"></div>
<td [attr.colspan]="columns"></td>
```

**Why it's a trap:** `[disabled]="'false'"` disables the button, because the text `'false'` is truthy. Also use `[attr.x]` for HTML attributes that have no DOM property.

#### Q19. 🟢 How do you write conditions and loops in a template? {#control-flow-if-for-switch}
**Answer:** With the built-in **control flow**: `@if`, `@for`, `@switch`. `@for` requires `track`: a stable key that lets Angular reuse the right DOM element when the list changes.

**Example:**

```html
@if (lines.length > 0) {
  <ul>
    @for (line of lines; track line.product.id) {
      <li>{{ $index + 1 }}. {{ line.product.name }} × {{ line.qty }}</li>
    }
  </ul>
} @else {
  <p>Your cart is empty.</p>
}

@switch (status) {
  @case ('NEW')  { <span>Waiting for payment</span> }
  @case ('PAID') { <span>Preparing</span> }
  @default       { <span>Shipped</span> }
}
```

`@for` also offers `@empty { ... }` for an empty list, and `$first`, `$last`, `$even`, `$count`. Older code writes `*ngIf` and `*ngFor`.

**Why it's a trap:** `track $index` on a list that can be reordered or filtered keeps row state on the wrong item ([S4](#list-state-wrong-row)).

#### Q20. 🟡 What can a template expression do, and what should you avoid? {#template-expressions-limits}
**Answer:** Expressions look like JavaScript but are limited: no `new`, no `;`, no access to globals such as `window` or `Math`. Keep logic in the class. Angular may evaluate an expression many times, so it must be **cheap** and must **not change anything**.

**Example:**

```ts
// Bad: recomputed every time the view is checked
// <p>{{ computeTotal() }}</p>

// Good: recomputed only when lines change
protected readonly lines = signal<CartLine[]>([]);
protected readonly total = computed(() =>
  this.lines().reduce((s, l) => s + l.product.price * l.qty, 0));
// <p>{{ total() }}</p>
```

`@let` declares a local value in a template: `@let price = product.price * 1.2;`.

**Why it's a trap:** calling a **signal** in a template (`total()`) is fine and cheap. Calling a method that filters a big list is not.

### 6. Component communication {#topic-communication}

**Think of it like this:** a parent gives a child instructions (inputs); the child rings a bell when something happens (outputs). The child never grabs things from the parent's pockets.

```html
<app-product-card [product]="mug" (added)="addToCart($event)" />
```

#### Q21. 🟢 How do parent and child components exchange data? {#input-output-functions}
**Answer:** Data goes **down** with `input()`, events go **up** with `output()`. An input is a **signal**: read it with `()`. It is read-only in the child.

**Example:**

```ts
@Component({
  selector: 'app-product-card',
  template: `
    <h3>{{ product().name }}</h3>
    <button (click)="added.emit(product())">{{ label() }}</button>
  `,
})
export class ProductCard {
  readonly product = input.required<Product>();   // the parent must give it
  readonly label = input('Add to cart');          // optional, with a default
  readonly added = output<Product>();
}
```

```ts
@Component({
  selector: 'app-product-list',
  imports: [ProductCard],
  template: `
    @for (p of products; track p.id) {
      <app-product-card [product]="p" (added)="addToCart($event)" />
    }
  `,
})
export class ProductList {
  protected products: Product[] = [];
  addToCart(product: Product): void { /* ... */ }
}
```

Older code uses the decorators `@Input()` and `@Output() added = new EventEmitter<Product>()`.

**Why it's a trap:** changing an object received as input (`product().stock--`) modifies the parent's data behind its back. Emit an event and let the owner change it.

#### Q22. 🟡 What is `model()` and two-way binding between components? {#model-two-way-binding}
**Answer:** `model()` creates a value the child can both read **and write**. It is an input plus a matching `xxxChange` output, so the parent can use `[(xxx)]`.

**Example:**

```ts
@Component({
  selector: 'app-quantity',
  template: `
    <button (click)="step(-1)">-</button> {{ qty() }} <button (click)="step(1)">+</button>
  `,
})
export class Quantity {
  readonly qty = model(1);
  step(delta: number): void { this.qty.update(q => Math.max(1, q + delta)); }
}
// parent template: <app-quantity [(qty)]="selectedQty" />
```

**Why it's a trap:** two-way binding everywhere makes it hard to know who changed a value. Keep it for form-like controls.

#### Q23. 🟡 What is content projection? {#content-projection-ng-content}
**Answer:** A component can leave a **slot** where the parent puts its own HTML. `<ng-content>` marks the slot; `select` creates several named slots. Think of a picture frame: the frame is fixed, the picture is yours.

**Example:**

```ts
@Component({
  selector: 'app-panel',
  template: `
    <header><ng-content select="[panel-title]" /></header>
    <section><ng-content>Nothing to show.</ng-content></section>
  `,
})
export class Panel {}
```

```html
<app-panel>
  <h2 panel-title>Cart</h2>
  <p>2 items</p>
</app-panel>
```

For repeated or delayed content, pass an `<ng-template>` and render it with `NgTemplateOutlet`.

**Why it's a trap:** projected content belongs to the **parent**: it is created even if the child hides the `<ng-content>` behind an `@if`, and the child's styles do not apply to it.

### 7. Directives {#topic-directives}

**Think of it like this:** a sticker you put on an existing element to give it a new behaviour, such as "glows on hover".

```html
<p appHighlight>Hover me</p>
```

#### Q24. 🟢 What is a directive, and what kinds exist? {#directive-kinds}
**Answer:** A **directive** is a class that adds behaviour to an element.

| Kind | Role | Example |
|---|---|---|
| Component | directive **with** a template | `app-product-card` |
| Attribute | changes look or behaviour of an element | `[ngClass]`, `routerLink`, `appHighlight` |
| Structural | adds or removes DOM | `*appIfRole` (and the old `*ngIf`) |

**Example:**

```ts
@Directive({
  selector: '[appHighlight]',
  host: {
    '(mouseenter)': 'active.set(true)',
    '(mouseleave)': 'active.set(false)',
    '[style.background]': "active() ? color() : ''",
  },
})
export class Highlight {
  readonly color = input('yellow', { alias: 'appHighlight' });
  protected readonly active = signal(false);
}
// <p appHighlight="lightblue">…</p>
```

The `host` object binds events and properties of the element that carries the directive. Older code uses `@HostListener` and `@HostBinding`.

**Why it's a trap:** editing `elementRef.nativeElement` directly bypasses Angular and breaks server rendering. Prefer `host` bindings.

#### Q25. 🔴 How do you write a structural directive? {#structural-directive-custom}
**Answer:** The `*` is shorthand: `<button *appIfRole="'admin'">` becomes `<ng-template [appIfRole]="'admin'"><button></ng-template>`. The directive receives the template and decides whether to create it.

**Example:**

```ts
@Directive({ selector: '[appIfRole]' })
export class IfRole {
  private readonly template = inject(TemplateRef);
  private readonly container = inject(ViewContainerRef);
  private readonly auth = inject(AuthService);
  readonly appIfRole = input.required<string>();

  constructor() {
    effect(() => {
      this.container.clear();
      if (this.auth.hasRole(this.appIfRole())) {
        this.container.createEmbeddedView(this.template);
      }
    });
  }
}
```

**Why it's a trap:** hiding a button is **not** security. The API must check the role too.

### 8. Pipes {#topic-pipes}

**Think of it like this:** a pipe is a filter on a camera lens: the scene does not change, only how you see it.

```html
{{ 9.9 | currency:'EUR' }}   <!-- €9.90 -->
```

#### Q26. 🟢 What is a pipe, and which ones are built in? {#pipes-built-in}
**Answer:** A **pipe** transforms a value for display, in the template, with `|`. Arguments follow `:`; pipes can be chained.

**Example:**

```html
<p>{{ product.name | uppercase }}</p>
<p>{{ product.price | currency:'EUR' }}</p>
<p>{{ order.createdAt | date:'dd/MM/yyyy HH:mm' }}</p>
<p>{{ rate | percent:'1.0-2' }}</p>
<pre>{{ order | json }}</pre>
<p>{{ user$ | async }}</p>   <!-- subscribes, shows the latest value, unsubscribes -->
```

Each pipe is imported from `@angular/common` and listed in `imports`.

**Why it's a trap:** to format numbers and dates for France, you must register the locale data and set `LOCALE_ID` ([Q72](#internationalisation-i18n)).

#### Q27. 🟡 How do you write a pipe, and what is pure versus impure? {#custom-pipe-pure-impure}
**Answer:** A **pure** pipe (the default) runs again only when its input **reference** or arguments change. An **impure** pipe (`pure: false`) runs at every view check, which is costly.

**Example:**

```ts
@Pipe({ name: 'stockLabel' })
export class StockLabelPipe implements PipeTransform {
  transform(stock: number, low = 5): string {
    if (stock === 0) return 'Sold out';
    return stock < low ? `Only ${stock} left` : 'In stock';
  }
}
// {{ product.stock | stockLabel:3 }}
```

**Why it's a trap:** a pure "filter" pipe does not react to `items.push(x)`, because the array reference is the same. Filter with `computed()` in the class instead.

### 9. Services and dependency injection {#topic-di}

**Think of it like this:** in a restaurant, the waiter does not grow vegetables. They ask the kitchen. A component asks a service, and Angular delivers it.

```ts
private readonly cart = inject(CartService);
```

#### Q28. 🟢 What is a service, and how do you inject it? {#services-inject}
**Answer:** A **service** is a class holding logic or data that does not belong to one screen: API calls, cart, authentication. `@Service()` registers it once for the whole application (a **singleton**). **Dependency injection** means you ask with `inject()` and never write `new`.

**Example:**

```ts
@Service()
export class CartService {
  private readonly _lines = signal<CartLine[]>([]);
  readonly lines = this._lines.asReadonly();
  readonly count = computed(() => this._lines().reduce((n, l) => n + l.qty, 0));

  add(product: Product): void {
    this._lines.update(lines =>
      lines.some(l => l.product.id === product.id)
        ? lines.map(l => l.product.id === product.id ? { ...l, qty: l.qty + 1 } : l)
        : [...lines, { product, qty: 1 }]);
  }
}

@Component({ selector: 'app-cart-badge', template: `🛒 {{ cart.count() }}` })
export class CartBadge {
  protected readonly cart = inject(CartService);
}
```

`@Injectable({ providedIn: 'root' })` is the older, still valid form. It also allows injection through the constructor, which `@Service` does not.

**Why it's a trap:** `inject()` works only while Angular creates the object (field initialiser, constructor, factory), not later inside a click handler.

#### Q29. 🟡 How does the injector hierarchy work? {#injector-hierarchy-scopes}
**Answer:** **Injectors** are nested like folders. Angular looks for a dependency on the element, then its parents, then the route, then the application. Where you **provide** a service decides how many instances exist.

| Provided in | Instances |
|---|---|
| `@Service()` | one for the app, removed from the bundle if unused |
| `Route.providers` | one per lazy feature |
| `Component.providers` | one per component instance, destroyed with it |

**Example:**

```ts
@Service({ autoProvided: false })
export class CheckoutDraft { address = signal(''); }

@Component({ selector: 'app-checkout', providers: [CheckoutDraft], template: `` })
export class Checkout {
  protected readonly draft = inject(CheckoutDraft);   // fresh for each checkout screen
}
```

**Why it's a trap:** adding a shared service to a component's `providers` creates a second, empty copy ([S6](#two-service-instances)).

#### Q30. 🔴 What are injection tokens and provider recipes? {#injection-tokens-providers}
**Answer:** Types vanish at runtime, so a value or an interface needs an **`InjectionToken`** as its key. A provider says how to build what was asked: `useClass`, `useValue`, `useFactory` or `useExisting` (an alias).

**Example:**

```ts
export const API_URL = new InjectionToken<string>('API_URL');

export abstract class Payment { abstract pay(amount: number): Promise<void>; }

providers: [
  { provide: API_URL, useValue: 'https://api.shop.example' },
  { provide: Payment, useClass: FakePayment },          // swap for tests or demos
]

const url = inject(API_URL);
```

`inject(X, { optional: true })` returns `null` instead of failing.

**Why it's a trap:** `NullInjectorError: No provider for X` means nothing in the chain provides `X`: often a missing `provideHttpClient()` or a missing provider in a test.

### 10. Signals {#topic-signals}

**Think of it like this:** a spreadsheet. Change cell A1 and every cell whose formula uses A1 updates by itself.

```ts
const price = signal(10);
const qty = signal(2);
const total = computed(() => price() * qty());   // 20
qty.set(3);                                      // total() is now 30
```

#### Q31. 🟢 What is a signal? {#signals-basics}
**Answer:** A **signal** is a box holding a value that knows who reads it. Read it by calling it (`count()`), replace it with `set`, derive the next value with `update`. When it changes, Angular redraws only what depends on it.

**Example:**

```ts
@Component({
  selector: 'app-counter',
  template: `<button (click)="increment()">{{ count() }}</button>`,
})
export class Counter {
  protected readonly count = signal(0);
  increment(): void { this.count.update(c => c + 1); }
}
```

**Why it's a trap:** writing `{{ count }}` without `()` refers to the signal function itself, not the number.

#### Q32. 🟢 What are `computed` and `effect`? {#computed-effect}
**Answer:**

- `computed` = a value **derived** from other signals. It is lazy (calculated when read) and cached.
- `effect` = **an action** run when signals it reads change: logging, saving to `localStorage`, driving a non-Angular library.

**Example:**

```ts
readonly lines = signal<CartLine[]>([]);
readonly total = computed(() =>
  this.lines().reduce((s, l) => s + l.product.price * l.qty, 0));

constructor() {
  effect(() => localStorage.setItem('cart', JSON.stringify(this.lines())));
}
```

**Why it's a trap:** using `effect` to copy one signal into another. That is what `computed` is for; the effect version runs later, can loop and is harder to follow.

#### Q33. 🟡 What is `linkedSignal`? {#linked-signal}
**Answer:** A value that is **writable** like a signal but **resets** when its source changes. Example: the selected delivery option stays as the user chose it, until the list of options changes.

**Example:**

```ts
readonly options = input.required<string[]>();
readonly selected = linkedSignal(() => this.options()[0]);

choose(option: string): void { this.selected.set(option); }
```

**Why it's a trap:** `signal(this.options()[0])` reads the input once, at creation, and never follows it.

#### Q34. 🟡 Why does changing an array inside a signal not update the screen? {#signal-immutability-equality}
**Answer:** A signal compares the new value with the old one by **reference** (`Object.is`). `push` keeps the same array, so nothing appears to have changed. Create a new array or object: this is **immutability**.

**Example:**

```ts
const items = signal<string[]>([]);

items().push('mug');                        // bad: no notification
items.update(list => [...list, 'mug']);     // good

items.update(list => list.filter(i => i !== 'mug'));             // remove
lines.update(ls => ls.map(l => l.product.id === id ? { ...l, qty } : l));  // change one
```

You can pass a custom comparison: `signal(value, { equal: (a, b) => a.id === b.id })`.

**Why it's a trap:** the bug is intermittent: another change may redraw the view and make the mutation appear.

#### Q35. 🔴 How do signals know their dependencies, and what is `untracked`? {#signal-dependency-tracking-untracked}
**Answer:** While a `computed`, `effect` or template runs, every signal **read** is recorded. Dependencies are **dynamic**: a signal read only in one branch counts only when that branch runs. Reads after an `await` are not tracked. `untracked` reads a value without subscribing to it.

**Example:**

```ts
effect(() => {
  const id = this.productId();                  // tracked: re-run when it changes
  const user = untracked(() => this.userName()); // read, but not tracked
  this.analytics.view(id, user);
});
```

**Why it's a trap:** `if (this.enabled() && this.value())` does not track `value` while `enabled` is false. That is correct behaviour, but surprises people.

### 11. Lifecycle and DOM access {#topic-lifecycle}

**Think of it like this:** a component is born, lives and leaves. Set up the room when you arrive, and switch off the lights when you go.

```ts
ngOnInit()    { /* arrive */ }
ngOnDestroy() { /* leave  */ }
```

#### Q36. 🟢 What are the lifecycle hooks? {#lifecycle-hooks}
**Answer:**

| Order | Hook | Use it for |
|---|---|---|
| 1 | `constructor` | `inject()` and field setup; inputs are **not** ready |
| 2 | `ngOnChanges` | react to decorator or signal input changes (rarely needed with signals) |
| 3 | `ngOnInit` | one-time start, inputs ready |
| 4 | `ngAfterContentInit` | projected content ready |
| 5 | `ngAfterViewInit` | own view ready |
| 6 | `ngOnDestroy` | clean up timers, listeners, subscriptions |

With signals, `computed` and `effect` replace most uses of `ngOnChanges`.

**Example:**

```ts
export class Clock {
  protected readonly now = signal(new Date());

  constructor() {
    const id = setInterval(() => this.now.set(new Date()), 1000);
    inject(DestroyRef).onDestroy(() => clearInterval(id));
  }
}
```

**Why it's a trap:** reading a required input in the constructor throws, because the parent has not provided it yet.

#### Q37. 🟡 How do you reach a DOM element safely? {#view-queries-after-render}
**Answer:** Mark it with `#name` and query it with `viewChild()` (a signal). Touch the DOM after it has been drawn, with `afterNextRender`, which runs only in the browser.

**Example:**

```ts
@Component({
  selector: 'app-search',
  template: `<input #box placeholder="Search">`,
})
export class Search {
  private readonly box = viewChild.required<ElementRef<HTMLInputElement>>('box');

  constructor() {
    afterNextRender(() => this.box().nativeElement.focus());
  }
}
```

`viewChildren` returns a list; `contentChild` queries projected content. Older code uses `@ViewChild`.

**Why it's a trap:** `document.getElementById` can find another instance's element and fails on the server.

### 12. Routing {#topic-routing}

**Think of it like this:** the router is a receptionist: it reads the address and shows you to the right room.

```ts
export const routes: Routes = [{ path: 'cart', component: Cart }];
```

#### Q38. 🟢 How do routes and navigation work? {#router-basics}
**Answer:** A **route** maps a URL to a component. `<router-outlet />` is the place where it is drawn. `routerLink` navigates without reloading the page.

**Example:**

```ts
export const routes: Routes = [
  { path: '', component: Home, title: 'Shop' },
  { path: 'products', component: ProductList },
  { path: 'products/:id', component: ProductDetail },   // :id is a parameter
  { path: '**', component: NotFound },                  // last: catch-all
];
```

```ts
@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <nav><a routerLink="/products" routerLinkActive="active">Products</a></nav>
    <router-outlet />
  `,
})
export class App {}
```

From code: `inject(Router).navigate(['/products', 42])`.

**Why it's a trap:** order matters: the first match wins. Also a plain `href` reloads the whole application.

#### Q39. 🟢 How do you read route and query parameters? {#route-params-input-binding}
**Answer:** Enable `withComponentInputBinding()`: parameters arrive as component inputs with the same name.

**Example:**

```ts
provideRouter(routes, withComponentInputBinding());

@Component({ selector: 'app-product-detail', template: `{{ id() }}` })
export class ProductDetail {
  readonly id = input.required<string>();     // from /products/:id
  readonly page = input<string>();            // from ?page=2
}
```

The traditional way is `inject(ActivatedRoute)` and its `paramMap` observable.

**Why it's a trap:** parameters are always **strings**. Use `numberAttribute` as a transform if you need a number. Going from `/products/1` to `/products/2` reuses the component, so code that reads the id only in `ngOnInit` never refreshes ([S8](#detail-page-not-refreshing)).

#### Q40. 🟡 What is lazy loading? {#lazy-loading-routes}
**Answer:** **Lazy loading** downloads a screen's code only when the user goes there, so the first load is smaller.

**Example:**

```ts
export const routes: Routes = [
  {
    path: 'checkout',
    loadComponent: () => import('./checkout/checkout').then(m => m.Checkout),
  },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.routes').then(m => m.adminRoutes),
  },
];
```

`withPreloading(PreloadAllModules)` fetches lazy code quietly after startup.

**Why it's a trap:** importing the lazy component statically somewhere else pulls it back into the main bundle.

#### Q41. 🟡 What are guards and resolvers? {#guards-resolvers}
**Answer:** A **guard** decides whether navigation may happen (`canActivate`, `canMatch`, `canDeactivate`, `canActivateChild`). A **resolver** loads data before the screen appears. Both are plain functions.

**Example:**

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  return auth.isLoggedIn()
    || inject(Router).createUrlTree(['/login'], { queryParams: { back: state.url } });
};

export const productResolver: ResolveFn<Product> =
  route => inject(ProductApi).byId(Number(route.paramMap.get('id')));

{ path: 'products/:id', component: ProductDetail,
  canActivate: [authGuard], resolve: { product: productResolver } }
```

**Why it's a trap:** guards only improve the user experience; the server enforces access. A slow resolver makes clicks feel broken: often show the page with a loading state instead.

### 13. Forms {#topic-forms}

**Think of it like this:** a paper form with a clerk checking each box: empty, wrong format, too short.

```html
<input type="email" required>
```

#### Q42. 🟢 Which kinds of forms does Angular offer? {#forms-kinds}
**Answer:**

| Kind | Where the logic lives | Use for |
|---|---|---|
| **Signal Forms** | a signal model in TypeScript | new code (stable since Angular 22) |
| **Reactive Forms** | `FormGroup` objects in TypeScript | most existing applications |
| **Template-driven** | the template, with `ngModel` | very small forms |

A **template-driven** example:

```ts
@Component({
  selector: 'app-newsletter',
  imports: [FormsModule],
  template: `
    <form #f="ngForm" (ngSubmit)="subscribe()">
      <input name="email" type="email" required email [(ngModel)]="address">
      <button [disabled]="f.invalid">Subscribe</button>
    </form>
  `,
})
export class Newsletter {
  protected address = '';
  subscribe(): void { console.log(this.address); }
}
```

**Why it's a trap:** every `ngModel` inside a `<form>` needs a `name`, otherwise it fails.

#### Q43. 🟢 How do Reactive Forms work? {#reactive-forms-typed}
**Answer:** You describe the form in TypeScript with `FormGroup` and `FormControl`, then connect the template. They are **typed**.

**Example:**

```ts
@Component({
  selector: 'app-checkout-form',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>Name <input formControlName="name"></label>
      <label>Email <input formControlName="email" type="email"></label>
      @if (form.controls.email.touched && form.controls.email.hasError('email')) {
        <p role="alert">Invalid email</p>
      }
      <button>Pay</button>
    </form>
  `,
})
export class CheckoutForm {
  private readonly fb = inject(NonNullableFormBuilder);
  protected readonly form = this.fb.group({
    name: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
  });

  submit(): void {
    if (this.form.invalid) { this.form.markAllAsTouched(); return; }
    console.log(this.form.getRawValue());   // { name: string; email: string }
  }
}
```

`FormArray` handles a variable number of fields; `valueChanges` is an observable of changes.

**Why it's a trap:** `form.value` leaves out **disabled** controls; `getRawValue()` includes them.

#### Q44. 🟡 How do Signal Forms work? {#signal-forms}
**Answer:** Your data is a signal. `form()` builds a tree of fields around it, with rules declared in one place. `[formField]` connects an input. Typing updates the signal, and setting the signal updates the input.

**Example:**

```ts
import { email, form, FormField, required } from '@angular/forms/signals';

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `
    <label>Email <input type="email" [formField]="f.email"></label>
    @if (f.email().touched()) {
      @for (error of f.email().errors(); track error.kind) {
        <p role="alert">{{ error.message }}</p>
      }
    }
    <label>Password <input type="password" [formField]="f.password"></label>
    <button [disabled]="f().invalid()" (click)="save()">Sign in</button>
  `,
})
export class Login {
  protected readonly model = signal({ email: '', password: '' });
  protected readonly f = form(this.model, path => {
    required(path.email, { message: 'Email is required' });
    email(path.email, { message: 'Invalid email' });
    required(path.password, { message: 'Password is required' });
  });

  save(): void { console.log(this.model()); }
}
```

`f.email` is the field; calling it, `f.email()`, gives its state: `value`, `valid`, `touched`, `dirty`, `errors`.

**Why it's a trap:** Signal Forms were experimental in Angular 21: examples written then may not compile today.

#### Q45. 🟡 How do you write custom and asynchronous validators? {#custom-async-validators}
**Answer:** A validator receives a value and returns an error or nothing. An **asynchronous** validator asks a server ("is this username taken?").

**Example:**

```ts
// Reactive Forms: compare two fields on the group
export const samePassword: ValidatorFn = group =>
  group.get('password')?.value === group.get('confirm')?.value ? null : { mismatch: true };

export function uniqueEmail(api: UserApi): AsyncValidatorFn {
  return control => api.exists(control.value).pipe(map(taken => taken ? { taken: true } : null));
}
new FormControl('', { asyncValidators: uniqueEmail(api), updateOn: 'blur' });

// Signal Forms
validate(path.confirm, ({ value, valueOf }) =>
  value() === valueOf(path.password) ? undefined : { kind: 'mismatch', message: 'Passwords differ' });
```

**Why it's a trap:** an async validator on every keystroke floods the server. Use `updateOn: 'blur'` or a debounce, and check again on the server at submit.

### 14. HTTP {#topic-http}

**Think of it like this:** ordering by post. You send a letter, carry on with your day, and react when the answer arrives, or when it is lost.

```ts
http.get<Product[]>('/api/products').subscribe(products => console.log(products));
```

#### Q46. 🟢 How do you call an API? {#httpclient-basics}
**Answer:** Register `provideHttpClient()` and inject `HttpClient` in a service. Methods return an **Observable** (a stream of values, see [RxJS](#topic-rxjs)). Nothing is sent until someone **subscribes**.

**Example:**

```ts
@Service()
export class ProductApi {
  private readonly http = inject(HttpClient);

  list(page = 1): Observable<Page<Product>> {
    return this.http.get<Page<Product>>('/api/products', { params: { page } });
  }
  byId(id: number): Observable<Product> {
    return this.http.get<Product>(`/api/products/${id}`);
  }
  create(body: NewProduct): Observable<Product> {
    return this.http.post<Product>('/api/products', body);
  }
}
```

**Why it's a trap:** `api.create(x)` without `subscribe` does nothing; subscribing twice sends two requests ([S10](#duplicate-http-requests)).

#### Q47. 🟡 How do you handle errors? {#http-error-handling}
**Answer:** A failed request sends an **error** into the stream as `HttpErrorResponse`. `status === 0` means the request never got an answer (offline, CORS). Retry only **idempotent** reads (safe to repeat).

**Example:**

```ts
list(): Observable<Product[]> {
  return this.http.get<Product[]>('/api/products').pipe(
    retry({ count: 2, delay: 500 }),
    catchError((err: HttpErrorResponse) => {
      const message = err.status === 0 ? 'No connection' : `Server error ${err.status}`;
      return throwError(() => new Error(message));
    }),
  );
}
```

**Why it's a trap:** `catchError(() => of([]))` turns a broken backend into "you have no products". Keep errors visible.

#### Q48. 🟡 What is an HTTP interceptor? {#http-interceptors}
**Answer:** A function every request passes through, like a security desk at the entrance: add a token, log, show a spinner, handle `401`. Requests are immutable, so you `clone` them.

**Example:**

```ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.token();
  const isOurApi = req.url.startsWith('/api/');

  const request = token && isOurApi
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;

  return next(request).pipe(
    tap({ error: (e: HttpErrorResponse) => { if (e.status === 401) auth.logout(); } }),
  );
};

provideHttpClient(withInterceptors([authInterceptor]));
```

**Why it's a trap:** adding the token to **every** URL leaks it to third-party servers.

#### Q49. 🟡 What are `resource` and `httpResource`? {#resource-httpresource}
**Answer:** They load asynchronous data **as signals**: `value()`, `isLoading()`, `error()`. When a signal they depend on changes, the previous request is cancelled and a new one starts. `httpResource` uses `HttpClient` (so interceptors apply); `resource` takes any promise-based loader.

**Example:**

```ts
@Component({ selector: 'app-product-detail', templateUrl: './product-detail.html' })
export class ProductDetail {
  readonly id = input.required<string>();
  protected readonly product = httpResource<Product>(() => `/api/products/${this.id()}`);
}
```

```html
@if (product.isLoading()) {
  <p>Loading…</p>
} @else if (product.error()) {
  <button (click)="product.reload()">Retry</button>
} @else if (product.hasValue()) {
  <h1>{{ product.value().name }}</h1>
}
```

**Why it's a trap:** they are for **reading**. For `POST`, `PUT` or `DELETE` use `HttpClient`, then `reload()`. Reading `value()` in the error state throws: check `hasValue()`.

### 15. RxJS {#topic-rxjs}

**Think of it like this:** a promise is one parcel. An **observable** is a subscription to a magazine: many issues can arrive over time, until you cancel.

```ts
const clicks$ = fromEvent(button, 'click');
const sub = clicks$.subscribe(() => console.log('clicked'));
sub.unsubscribe();
```

#### Q50. 🟢 What is an Observable, and how does it differ from a Promise? {#observable-vs-promise}
**Answer:**

| | Promise | Observable |
|---|---|---|
| Values | one | zero, one or many |
| Starts | immediately | at `subscribe` |
| Cancel | not built in | `unsubscribe` |
| Tools | `then`, `await` | operators |

By convention a variable holding an observable ends with `$`.

**Example:**

```ts
const numbers$ = new Observable<number>(subscriber => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.complete();
});
numbers$.subscribe({
  next: n => console.log(n),
  error: e => console.error(e),
  complete: () => console.log('done'),
});
```

`firstValueFrom(obs$)` turns an observable into a promise.

**Why it's a trap:** after an `error` the stream is finished; no more values arrive.

#### Q51. 🟢 What are operators? Which ones should you know? {#rxjs-operators}
**Answer:** An **operator** is a step on a conveyor belt: it takes a stream and returns a new one. You chain them with `pipe`.

| Operator | Does |
|---|---|
| `map` | transform each value |
| `filter` | keep some values |
| `tap` | side effect, value unchanged |
| `debounceTime` | wait for a pause |
| `distinctUntilChanged` | ignore repeats |
| `catchError` | recover from an error |
| `combineLatest` | latest value of several streams |
| `forkJoin` | wait for all to complete, like `Promise.all` |
| `shareReplay` | share one result between subscribers |

**Example:**

```ts
forkJoin({ user: userApi.me(), orders: orderApi.list() })
  .pipe(map(({ user, orders }) => `${user.name}: ${orders.length} orders`))
  .subscribe(console.log);
```

**Why it's a trap:** `combineLatest` emits nothing until **every** source has emitted once.

#### Q52. 🟡 `switchMap`, `mergeMap`, `concatMap`, `exhaustMap`: which one? {#higher-order-mapping}
**Answer:** Each starts a new request for every incoming value; they differ when one is still running.

| Operator | While one runs, a new value… | Use for |
|---|---|---|
| `switchMap` | cancels the old one | search as you type |
| `mergeMap` | runs in parallel | independent uploads |
| `concatMap` | waits its turn | saves that must keep order |
| `exhaustMap` | is ignored | "Pay" or "Login" button |

**Example:**

```ts
protected readonly query = new FormControl('', { nonNullable: true });
protected readonly results$ = this.query.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.api.search(q).pipe(catchError(() => of([])))),
);
```

**Why it's a trap:** `catchError` **inside** `switchMap` keeps the search alive; outside, one failure ends it forever. And `switchMap` on a save can cancel a write.

#### Q53. 🟡 How do you avoid memory leaks? {#unsubscribe-memory-leaks}
**Answer:** A **leak** is a listener that stays after its screen is gone. In order of preference: the `async` pipe or `toSignal` (automatic), then `takeUntilDestroyed`, then manual `unsubscribe`. `HttpClient` observables complete on their own, but cancelling them on leave still avoids late updates.

**Example:**

```ts
export class Ticker {
  constructor() {
    interval(1000)
      .pipe(takeUntilDestroyed())       // in a constructor / field initialiser
      .subscribe(n => console.log(n));
  }
}
```

Elsewhere, pass it explicitly: `takeUntilDestroyed(this.destroyRef)`.

**Why it's a trap:** put `takeUntilDestroyed` **last** in the pipe, otherwise inner streams created later survive.

#### Q54. 🔴 Subjects, hot and cold streams, and signal interop {#subjects-hot-cold-interop}
**Answer:** A **cold** observable starts its work for each subscriber (HTTP). A **hot** one shares a source that runs anyway (clicks). A **Subject** is both an observer and an observable: you push values into it. `BehaviorSubject` remembers the latest value; `ReplaySubject` remembers several.

Signals suit **state**; RxJS suits **events over time**. Bridge them with `toSignal` and `toObservable`.

**Example:**

```ts
export class SearchPage {
  private readonly api = inject(ProductApi);
  protected readonly query = signal('');
  protected readonly results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      switchMap(q => this.api.search(q)),
    ),
    { initialValue: [] as Product[] },
  );
}
```

**Why it's a trap:** `toSignal` subscribes immediately and needs an `initialValue` (or the type includes `undefined`). An observable error is re-thrown when the signal is read.

### 16. State management {#topic-state}

**Think of it like this:** **state** is what the app remembers. A note in your pocket (one component), a board in the kitchen (a service), or an accounting ledger where every change is written down (a store).

```ts
readonly count = signal(0);
```

#### Q55. 🟢 Where should state live? {#where-state-lives}
**Answer:** As close as possible to where it is used.

| State | Home |
|---|---|
| Open/closed panel | a signal in the component |
| Filters and page number | the URL |
| Cart, logged-in user | a service with signals |
| Server data | `httpResource` or a service that caches |
| Large shared state with complex rules | a store (NgRx) |

**Example:** the pattern that covers most applications: private writable signal, public read-only view, methods to change it (see `CartService` in [Q28](#services-inject)).

**Why it's a trap:** copying the same data into several places. Store it once and `compute` the rest.

#### Q56. 🟡 What is NgRx Store and when is it worth it? {#ngrx-store}
**Answer:** **NgRx** keeps state in one **store** with a one-way loop:

```text
component → action → reducer → new state → selector → component
                 ↘ effect (HTTP) → another action
```

An **action** says what happened; a **reducer** is a pure function computing the new state; a **selector** reads a slice; an **effect** talks to the outside world.

**Example:**

```ts
export const CartActions = createActionGroup({
  source: 'Cart',
  events: { 'Add': props<{ product: Product }>(), 'Clear': emptyProps() },
});

export const cartFeature = createFeature({
  name: 'cart',
  reducer: createReducer(
    { products: [] as Product[] },
    on(CartActions.add, (s, { product }) => ({ ...s, products: [...s.products, product] })),
    on(CartActions.clear, s => ({ ...s, products: [] })),
  ),
});

// app.config.ts:  provideStore(), provideState(cartFeature)
// component:
private readonly store = inject(Store);
protected readonly products = this.store.selectSignal(cartFeature.selectProducts);
add(product: Product): void { this.store.dispatch(CartActions.add({ product })); }
```

Worth it when many features change the same data and you need traceability and DevTools replay.

**Why it's a trap:** the boilerplate costs more than it gives in a small app.

#### Q57. 🟡 What is the NgRx Signal Store? {#ngrx-signal-store}
**Answer:** A lighter store built on signals (`@ngrx/signals`): state, derived values and methods in one definition, without actions or reducers.

**Example:**

```ts
export const CartStore = signalStore(
  { providedIn: 'root' },
  withState({ products: [] as Product[] }),
  withComputed(({ products }) => ({
    total: computed(() => products().reduce((s, p) => s + p.price, 0)),
  })),
  withMethods(store => ({
    add(product: Product): void {
      patchState(store, { products: [...store.products(), product] });
    },
  })),
);

// component
protected readonly cart = inject(CartStore);   // cart.total()
```

**Why it's a trap:** `patchState` still needs new arrays and objects, not mutations.

### 17. Styling {#topic-styling}

**Think of it like this:** each component has its own wardrobe: its clothes do not end up on the neighbours.

```ts
@Component({ selector: 'app-tag', template: `<span>New</span>`, styles: `span { color: red }` })
export class Tag {}
```

#### Q58. 🟢 How are component styles isolated? {#view-encapsulation}
**Answer:** By default (**emulated encapsulation**) Angular adds a unique attribute to the component's elements and to its CSS rules, so `span { }` only hits this component. `:host` targets the component's own tag. Global rules go in `styles.css`.

**Example:**

```css
:host { display: block; }
:host(.featured) { border: 2px solid gold; }
.title { font-weight: bold; }
```

Other modes: `None` (global) and `ShadowDom` (the browser's native isolation).

**Why it's a trap:** you cannot style a child component's internals from the parent. `::ng-deep` forces it but leaks everywhere and is discouraged; use CSS variables (`--card-bg`) that the child reads.

#### Q59. 🟢 Angular Material, Bootstrap or Tailwind? {#material-tailwind-bootstrap}
**Answer:**

| Tool | What it is | Good for |
|---|---|---|
| **Angular Material** | ready-made accessible components | tables, dialogs, date pickers |
| **Angular CDK** | the behaviour without the look | custom design systems |
| **Bootstrap** | CSS with a 12-column grid | familiar layouts (`ng-bootstrap` for widgets) |
| **Tailwind CSS** | small utility classes | custom design quickly |

**Example:**

```bash
ng add @angular/material
```

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-3">   <!-- Tailwind layout -->
  <button matButton="filled">Pay</button>             <!-- Material component -->
</div>
```

Layout basics: **flexbox** for one direction, **grid** for two; design for small screens first.

**Why it's a trap:** overriding a library's internal classes breaks at the next upgrade. Use its theming.

### 18. Change detection and performance {#topic-performance}

**Think of it like this:** after something happens, a guard checks which rooms need repainting. The fewer rooms they must inspect, the faster the building.

```ts
count.set(1);   // Angular now knows which view to refresh
```

#### Q60. 🟡 What is change detection? `OnPush` and `Eager`? {#change-detection-onpush}
**Answer:** **Change detection** is how Angular updates the DOM when data changes.

- **`OnPush`** (the default since Angular 22): a component is checked when an input changes by reference, one of its events fires, a signal it reads changes, an `async` pipe emits, or it is marked for check.
- **`Eager`** (formerly `Default`): checked on every detection pass.

**Example:**

```ts
export class Stats {
  private readonly cdr = inject(ChangeDetectorRef);
  protected label = '';                 // plain field
  protected readonly total = signal(0); // signal: no extra work needed

  constructor() {
    setTimeout(() => {
      this.total.set(5);                // view updates
      this.label = 'done';              // alone, this would not be noticed
      this.cdr.markForCheck();
    }, 1000);
  }
}
```

**Why it's a trap:** mutating an input object does not change its reference, so an `OnPush` child stays stale.

#### Q61. 🔴 What are Zone.js and zoneless? {#zonejs-zoneless}
**Answer:** **Zone.js** is a library that patches browser functions (timers, events, promises) so Angular knows "something happened" and checks the tree. **Zoneless** (the default for new applications since Angular 21) removes it: Angular refreshes only when told, by signals, events, the `async` pipe or `markForCheck`. The result is a smaller bundle, clearer stack traces and fewer wasted checks.

**Example:**

```ts
// In a zoneless app
this.products = await loader();                 // plain field: screen may stay old
this.productsSignal.set(await loader());        // signal: screen updates
```

**Why it's a trap:** code that worked "by magic" with Zone.js (assigning a field in a `setTimeout`) silently stops updating after migration.

#### Q62. 🟡 What is `@defer`? {#defer-blocks}
**Answer:** `@defer` loads part of a template, and its code, later: when visible, on interaction, on idle or on a condition.

**Example:**

```html
@defer (on viewport) {
  <app-reviews [productId]="id()" />
} @placeholder {
  <p>Reviews</p>
} @loading (minimum 300ms) {
  <p>Loading…</p>
} @error {
  <p>Could not load reviews.</p>
}
```

**Why it's a trap:** the deferred component must be standalone and not used elsewhere in the same file, or it lands in the main bundle. A placeholder of another size makes the page jump.

#### Q63. 🟡 How do you make a slow Angular application fast? {#performance-checklist}
**Answer:** **Measure first** (Angular DevTools profiler, Chrome Performance tab, Lighthouse), then fix the real cause:

1. Load less: lazy routes, `@defer`, check bundle size and budgets.
2. Check less: `OnPush`, signals, `computed` instead of methods in templates.
3. Draw less: `track` by id, pagination or **virtual scrolling** (only visible rows exist).
4. Images: `NgOptimizedImage` (`ngSrc`), with width and height.

**Example:**

```ts
@Component({
  selector: 'app-catalog',
  imports: [ScrollingModule],   // from @angular/cdk/scrolling
  template: `
    <cdk-virtual-scroll-viewport itemSize="48" style="height: 400px">
      <div *cdkVirtualFor="let p of products()">{{ p.name }}</div>
    </cdk-virtual-scroll-viewport>
  `,
})
export class Catalog {
  readonly products = input.required<Product[]>();
}
```

**Why it's a trap:** optimising without a measurement usually fixes the wrong thing.

### 19. Server-side rendering and hydration {#topic-ssr}

**Think of it like this:** instead of shipping furniture in a box for the customer to assemble, you deliver it assembled, then plug in the lamps.

```bash
ng new shop --ssr
```

#### Q64. 🟡 What are CSR, SSR, prerendering and hydration? {#ssr-hydration}
**Answer:**

- **CSR** (client-side): the browser builds the page. Simple; slower first view.
- **SSR** (server-side): a Node server builds the HTML on each request. Faster first view, better for search engines.
- **Prerendering (SSG)**: HTML built once, at build time.
- **Hydration**: the browser reuses the server's HTML and attaches behaviour. **Incremental hydration** (default since Angular 22) wakes parts up only when needed.

**Example:**

```ts
export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  { path: 'products/:id', renderMode: RenderMode.Server },
  { path: 'account/**', renderMode: RenderMode.Client },
];
```

**Why it's a trap:** SSR adds a server to run and monitor. An internal back-office rarely needs it.

#### Q65. 🔴 What breaks with server-side rendering? {#ssr-pitfalls}
**Answer:** The server has no `window`, `document` or `localStorage`. And if server and browser produce **different** HTML, hydration fails.

**Example:**

```ts
// Bad: crashes on the server
protected theme = localStorage.getItem('theme');

// Good: runs only in the browser, after rendering
protected readonly theme = signal('light');
constructor() {
  afterNextRender(() => this.theme.set(localStorage.getItem('theme') ?? 'light'));
}
```

**Why it's a trap:** `Date.now()`, `Math.random()`, time zones and manual DOM edits create mismatches.

### 20. Testing {#topic-testing}

**Think of it like this:** a smoke detector. You write it once, and it warns you every time something starts burning.

```ts
expect(total([])).toBe(0);
```

#### Q66. 🟢 Which tests do you write, with which tools? {#testing-levels}
**Answer:**

| Level | Tests | Tool |
|---|---|---|
| Unit | functions, pipes, services | **Vitest** (default for new projects) |
| Component | a component and its template | `TestBed`, Angular Testing Library |
| End to end | a user journey in a real browser | Playwright, Cypress |

Many small fast tests, few end-to-end ones. Older projects use Karma and Jasmine.

**Example:**

```ts
describe('StockLabelPipe', () => {
  const pipe = new StockLabelPipe();
  it('says sold out', () => expect(pipe.transform(0)).toBe('Sold out'));
  it('warns when low', () => expect(pipe.transform(2)).toBe('Only 2 left'));
});
```

**Why it's a trap:** testing private methods ties tests to the implementation. Test what a user or caller can see.

For keeping an end-to-end suite reliable, see [React Q78](react-typescript.md#keep-playwright-cypress-end-end).

#### Q67. 🟡 How do you test a component? {#testing-components}
**Answer:** `TestBed` builds a small Angular around it. Set inputs, wait for the view to settle, then read the DOM and click like a user.

**Example:**

```ts
it('emits the product on click', async () => {
  const fixture = TestBed.createComponent(ProductCard);
  const mug: Product = { id: 1, name: 'Mug', price: 9.9, stock: 3 };
  fixture.componentRef.setInput('product', mug);

  let emitted: Product | undefined;
  fixture.componentInstance.added.subscribe(p => (emitted = p));

  await fixture.whenStable();
  const element: HTMLElement = fixture.nativeElement;
  element.querySelector('button')!.click();

  expect(element.textContent).toContain('Mug');
  expect(emitted).toEqual(mug);
});
```

**Why it's a trap:** asserting right after a change, before the view is updated. In zoneless tests, prefer `await fixture.whenStable()`.

#### Q68. 🟡 How do you test services and HTTP calls? {#testing-http}
**Answer:** Replace the network with `HttpTestingController`: check the request, then send a fake answer. Replace other services with fakes through providers.

**Example:**

```ts
it('loads products', () => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],
  });
  const api = TestBed.inject(ProductApi);
  const http = TestBed.inject(HttpTestingController);

  let total = -1;
  api.list().subscribe(page => (total = page.total));

  http.expectOne('/api/products?page=1').flush({ items: [], total: 0 });
  http.verify();                      // no unexpected request
  expect(total).toBe(0);
});
```

**Why it's a trap:** `provideHttpClient()` must come **before** `provideHttpClientTesting()`.

### 21. Security, accessibility, internationalisation {#topic-security}

**Think of it like this:** a shop needs locks, a ramp at the door and signs people can read.

```html
<button type="button">Add to cart</button>
```

#### Q69. 🟡 How does Angular protect against XSS? {#xss-sanitization}
**Answer:** **XSS** (cross-site scripting) is an attacker's script running in your page. Angular **escapes** interpolated text and **sanitises** HTML bound with `[innerHTML]`. You lose the protection if you call `bypassSecurityTrust…`, write to `nativeElement.innerHTML`, or build templates from user input.

**Example:**

```ts
comment = '<img src=x onerror="alert(1)">';
// {{ comment }}              shows the text as is
// [innerHTML]="comment"      keeps the image, removes onerror

this.sanitizer.bypassSecurityTrustHtml(comment);   // dangerous: never with user data
```

Add a **Content Security Policy** header as a second barrier.

**Why it's a trap:** "Angular prevents XSS" is true only until someone bypasses it.

#### Q70. 🔴 How do you handle authentication and CSRF? {#auth-csrf}
**Answer:** Usual flow: **OAuth 2.0 / OpenID Connect** with PKCE, done by a tested library. A token in `localStorage` can be stolen by any XSS; an **`HttpOnly` cookie** (often through a **BFF**, Backend For Frontend) cannot be read by script. Cookies are sent automatically, so protect against **CSRF** (another site making your browser send a request): `SameSite` plus a CSRF token.

**Example:**

```ts
// Reads the XSRF-TOKEN cookie and sends it back in the X-XSRF-TOKEN header
// on same-origin mutating requests
provideHttpClient(withXsrfConfiguration({ cookieName: 'XSRF-TOKEN', headerName: 'X-XSRF-TOKEN' }));
```

**Why it's a trap:** there is no secret in a frontend: everything in the bundle is public. More in [Security](security.md).

#### Q71. 🟢 What are the accessibility basics? {#accessibility-basics}
**Answer:** **Accessibility** (a11y) means usable by everyone, including with keyboard or screen reader. Use real elements (`button`, `a`, `label`), give images an `alt`, keep focus visible, ensure contrast, announce errors. The CDK provides focus trapping and announcements; **Angular Aria** provides headless accessible patterns.

**Example:**

```html
<!-- bad: no keyboard, no role -->
<div (click)="add()">Add</div>

<!-- good -->
<button type="button" (click)="add()" [attr.aria-label]="'Add ' + name()">+</button>
<label for="qty">Quantity</label> <input id="qty" type="number">
<p aria-live="polite">{{ message() }}</p>
```

**Why it's a trap:** after a route change, a screen-reader user hears nothing: set a page `title` and move focus to the heading.

#### Q72. 🟡 How do you translate and localise an application? {#internationalisation-i18n}
**Answer:** **i18n** = translating texts and formatting dates and numbers per country. Angular's built-in `@angular/localize` produces **one build per language**. Libraries such as Transloco or ngx-translate switch language at runtime.

**Example:**

```html
<h1 i18n="@@cartTitle">Your cart</h1>
<p>{{ total | currency:'EUR' }}</p>
```

```ts
registerLocaleData(localeFr);
providers: [{ provide: LOCALE_ID, useValue: 'fr-FR' }]
```

```bash
ng add @angular/localize
ng extract-i18n
```

**Why it's a trap:** gluing sentences from pieces breaks in other languages. Use placeholders and plural rules (ICU): `{count, plural, =0 {empty} =1 {one item} other {# items}}`.

### 22. Tooling, build and deployment {#topic-tooling}

**Think of it like this:** you write a recipe with notes; the build produces the sealed, compact meal that customers receive.

```bash
ng build
```

#### Q73. 🟢 What does `ng build` do? {#build-aot}
**Answer:** It compiles templates **ahead of time** (**AOT**: at build, not in the browser), removes unused code (**tree-shaking**), splits lazy chunks, minifies, and adds a hash to file names so browsers can cache them for long. The output is static files in `dist/`, served by any web server or CDN.

**Example:**

```jsonc
// angular.json: fail the build when the bundle grows too much
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" }
]
```

```nginx
location / { try_files $uri $uri/ /index.html; }   # SPA routes
```

**Why it's a trap:** without that fallback, refreshing `/products/1` returns `404`.

#### Q74. 🟡 How do you configure environments? {#environments-configuration}
**Answer:** **Build-time** replacement (`environment.ts` files) bakes values into the bundle. **Runtime** configuration loads a JSON file at startup, so the same build runs in test and production.

**Example:**

```ts
export const APP_CONFIG = new InjectionToken<{ apiUrl: string }>('APP_CONFIG');

// main.ts
const config = await fetch('/config.json').then(r => r.json());
bootstrapApplication(App, {
  providers: [...appConfig.providers, { provide: APP_CONFIG, useValue: config }],
});
```

In development, a **proxy** (`proxy.conf.json`) avoids CORS errors.

**Why it's a trap:** API keys in `environment.ts` are readable by anyone.

#### Q75. 🟡 How do you upgrade Angular? {#upgrading-angular}
**Answer:** One **major** version at a time, with `ng update`, which also rewrites code (**schematics**). Keep tests green between steps and follow the update guide on angular.dev.

**Example:**

```bash
ng update @angular/core@21 @angular/cli@21    # from 20
git commit -am "Angular 21"
ng update @angular/core@22 @angular/cli@22
ng generate @angular/core:control-flow        # optional modernisation
ng generate @angular/core:signal-input-migration
```

**Why it's a trap:** check Node and TypeScript requirements and third-party libraries **before** starting; they are the usual blockers.

### 23. Architecture and legacy code {#topic-architecture}

**Think of it like this:** organise the shop by department (shoes, books), not by object type (all shelves here, all price tags there).

```text
app/products/  app/cart/  app/checkout/  app/shared/
```

#### Q76. 🟡 How do you structure a large application? {#feature-architecture}
**Answer:** By **feature**, each lazy-loaded. Inside a feature, separate **smart** components (get data, decide) from **presentational** ones (inputs in, events out). `shared` holds reusable UI; `core` holds app-wide services. Features do not import each other's internals.

**Example:**

```text
app/
  core/            auth, interceptors
  shared/ui/       button, price
  products/
    data/          product-api.ts
    pages/         product-list.ts     (smart)
    components/    product-card.ts     (presentational)
    products.routes.ts
```

For several applications, an **Nx** monorepo enforces boundaries.

**Why it's a trap:** a `shared` folder that imports features becomes a knot.

#### Q77. 🟡 `NgModule` or standalone? {#ngmodule-vs-standalone}
**Answer:** An **`NgModule`** is a box declaring which components belong together and what they can use. It was mandatory before Angular 14. **Standalone** components import what they need directly, and are the default today.

**Example:**

```ts
@NgModule({
  declarations: [ProductList, ProductCard],   // non-standalone
  imports: [CommonModule, HttpClientModule],
  bootstrap: [App],
})
export class AppModule {}
// In such a project, those components need  standalone: false
```

Migrate with `ng generate @angular/core:standalone`.

**Why it's a trap:** both styles can coexist: a standalone component can be imported into a module.

#### Q78. 🟡 What legacy syntax will you meet, and what replaces it? {#legacy-syntax-migration}
**Answer:**

| Old | Current |
|---|---|
| `NgModule` | standalone |
| `*ngIf`, `*ngFor`, `ngSwitch` | `@if`, `@for`, `@switch` |
| `@Input()`, `@Output()` | `input()`, `output()`, `model()` |
| `@ViewChild` | `viewChild()` |
| constructor injection | `inject()` |
| `@Injectable({ providedIn: 'root' })` | `@Service()` |
| `BehaviorSubject` for state | `signal()` |
| `@HostListener` / `@HostBinding` | `host: {}` |
| class guards and interceptors | functions |
| Zone.js, `Default` strategy | zoneless, `OnPush` |

**Example:**

```ts
// Before
@Input() product!: Product;
constructor(private cart: CartService) {}

// After
readonly product = input.required<Product>();
private readonly cart = inject(CartService);
```

**Why it's a trap:** rewriting everything at once. Migrate feature by feature, with tests.

#### Q79. 🔴 Design exercise: a product search page. How would you build it? {#design-search-page}
**Answer:** Ask first: how many products, which filters, SEO needed, offline? Then:

- **URL** holds query, filters and page, so the page can be shared and refreshed.
- **Data**: `httpResource` driven by those inputs; it cancels outdated requests. Debounce typing.
- **States**: loading, empty, error with retry, results.
- **Components**: smart page; presentational filters, list, card.
- **Performance**: server pagination, lazy route, optimised images.
- **Quality**: labelled controls, announced result count, component and end-to-end tests.

**Example:**

```ts
@Component({ selector: 'app-search-page', template: `` })
export class SearchPage {
  readonly q = input<string>();                 // ?q=mug
  readonly page = input<string>();              // ?page=2
  private readonly router = inject(Router);

  protected readonly results = httpResource<Page<Product>>(() => ({
    url: '/api/products',
    params: { q: this.q() ?? '', page: this.page() ?? '1' },
  }));

  search(q: string): void {
    this.router.navigate([], { queryParams: { q, page: 1 }, replaceUrl: true });
  }
}
```

**Why it's a trap:** jumping to a state library before asking what the requirements are.

## 🎯 Real-world scenarios {#scenarios}

The scenarios follow the order of the topics. Say your own diagnosis before opening each answer.

### S1. The build passes, but production crashes on a missing field {#api-shape-crash}
- **Symptoms:** `TypeError: Cannot read properties of undefined` in error tracking, although the interface says the field is always there.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** types disappear at runtime. `http.get<User>()` is an unchecked claim about the response ([Q9](#generics-basics)).
- **Example:**

  ```ts
  this.http.get<User>('/api/me').subscribe(u => u.email.toLowerCase());  // API omitted email
  ```

- **Resolution:** validate at the boundary (type guard or Zod) and type the field as optional if it can be.
- **Prevention:** generate client types from the OpenAPI contract and add contract tests.

</details>

### S2. A new component renders as an empty tag {#unknown-element-imports}
- **Symptoms:** the build reports `'app-product-card' is not a known element`, or the tag stays empty.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a standalone component must import what its template uses.
- **Example:**

  ```ts
  @Component({
    selector: 'app-product-list',
    imports: [],                       // ProductCard is missing
    template: `<app-product-card />`,
  })
  export class ProductList {}
  ```

- **Resolution:** add `ProductCard` to `imports`.
- **Prevention:** do not silence it with `CUSTOM_ELEMENTS_SCHEMA`.

</details>

### S3. `ExpressionChangedAfterItHasBeenCheckedError` {#expression-changed-after-checked}
- **Symptoms:** error `NG0100` in development, often after adding a child that updates its parent.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a value used by the view changed **during** the same rendering pass: a child hook writes to parent state already drawn.
- **Example:**

  ```ts
  ngAfterViewInit() {
    this.parent.title = 'Details';   // the parent already rendered the old title
  }
  ```

- **Resolution:** move the value to its real owner, or derive it with `computed`. Do not hide it with `setTimeout`.
- **Prevention:** keep data flowing from parent to child.

</details>

### S4. Ticks and typed text move to the wrong row {#list-state-wrong-row}
- **Symptoms:** after sorting or deleting, a checkbox or typed value appears on another product.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `track $index` identifies rows by position, so DOM elements and child state stay where they were.
- **Example:**

  ```html
  @for (line of lines(); track $index) {
    <app-cart-row [line]="line" />
  }
  ```

- **Resolution:** track a stable id: `track line.product.id`.
- **Prevention:** review every `track $index`.

</details>

### S5. The cart badge does not update {#signal-mutation-stale-view}
- **Symptoms:** clicking "Add" changes the data (visible in the console) but the number on screen stays.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the array inside the signal was mutated, so its reference is unchanged ([Q34](#signal-immutability-equality)).
- **Example:**

  ```ts
  add(line: CartLine) { this.lines().push(line); }
  ```

- **Resolution:** `this.lines.update(lines => [...lines, line]);`
- **Prevention:** expose read-only signals and `ReadonlyArray` types.

</details>

### S6. The cart is empty on the checkout page {#two-service-instances}
- **Symptoms:** products added on one page are missing on another, without a reload.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the component lists `CartService` in `providers`, so it receives its own new instance.
- **Example:**

  ```ts
  @Component({ selector: 'app-checkout', providers: [CartService], template: `` })
  export class Checkout {}
  ```

- **Resolution:** remove the local provider.
- **Prevention:** provide shared services only at the root.

</details>

### S7. Memory and requests grow with each navigation {#subscription-leak}
- **Symptoms:** the app slows down over time; one timer tick triggers several identical requests.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a subscription survives the component. Each visit adds another.
- **Example:**

  ```ts
  ngOnInit() {
    interval(5000).subscribe(() => this.refresh());
  }
  ```

- **Resolution:** `interval(5000).pipe(takeUntilDestroyed(this.destroyRef))`.
- **Prevention:** prefer `async`, `toSignal` and resources over manual `subscribe`.

</details>

### S8. The detail page keeps showing the previous product {#detail-page-not-refreshing}
- **Symptoms:** clicking a "related product" changes the URL but not the content.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the router reuses the component for the same route, so `ngOnInit` does not run again.
- **Example:**

  ```ts
  ngOnInit() {
    const id = this.route.snapshot.paramMap.get('id');   // read once
    this.load(id);
  }
  ```

- **Resolution:** react to the parameter: an `id` input with `httpResource`, or `paramMap` with `switchMap`.
- **Prevention:** test navigation from one item to another.

</details>

### S9. Search results do not match what was typed {#search-race-condition}
- **Symptoms:** typing quickly sometimes shows the results of an earlier word.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** every keystroke sends a request and responses arrive out of order.
- **Example:**

  ```ts
  this.query.valueChanges.subscribe(q =>
    this.api.search(q).subscribe(r => this.results.set(r)));
  ```

- **Resolution:** `debounceTime` and `switchMap`, which cancels the previous request.
- **Prevention:** never nest `subscribe` calls.

</details>

### S10. One click sends the same request several times {#duplicate-http-requests}
- **Symptoms:** the network tab shows three identical `GET /api/me`.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** an HTTP observable is cold: each `async` pipe or `subscribe` sends a request.
- **Example:**

  ```html
  <p>{{ (user$ | async)?.name }}</p>
  <img [src]="(user$ | async)?.avatar">
  ```

- **Resolution:** subscribe once (`@if (user$ | async; as user)`), use `toSignal`, or `shareReplay` in the service.
- **Prevention:** watch the network tab during review.

</details>

### S11. The screen no longer updates after going zoneless {#zoneless-view-not-updating}
- **Symptoms:** data loads, but appears only after the user clicks somewhere.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** a plain field is assigned in an asynchronous callback; nothing tells Angular.
- **Example:**

  ```ts
  async ngOnInit() {
    this.products = await this.api.load();
  }
  ```

- **Resolution:** store it in a signal (or use a resource).
- **Prevention:** write component tests that await `whenStable()` instead of forcing detection.

</details>

### S12. The first load takes several seconds {#large-initial-bundle}
- **Symptoms:** poor LCP (time until the main content shows); the main JavaScript file is several megabytes.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** everything is loaded up front. Inspect with `ng build --stats-json` and a bundle analyser.
- **Example:**

  ```ts
  { path: 'admin', component: AdminDashboard }   // charts and editors in the main bundle
  ```

- **Resolution:** lazy-load routes, `@defer` heavy widgets, import only what is used.
- **Prevention:** bundle budgets in CI.

</details>

### S13. Server rendering fails or the page flickers {#ssr-window-hydration}
- **Symptoms:** `ReferenceError: window is not defined` on the server, or hydration mismatch errors.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** browser-only APIs used during rendering, or different output on server and client.
- **Example:**

  ```ts
  protected readonly wide = window.innerWidth > 800;
  ```

- **Resolution:** read browser values in `afterNextRender`; prefer CSS media queries for layout.
- **Prevention:** run the production SSR build in end-to-end tests.

</details>

### S14. A user sees an admin page they should not {#guard-is-not-security}
- **Symptoms:** a normal user calls an admin API directly and gets data.

> 🧠 **Try first:** Before opening the answer, write your first three hypotheses and the command or metric you would check for each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** protection existed only in the frontend: a guard and a hidden button.
- **Example:**

  ```ts
  { path: 'admin', component: Admin, canActivate: [adminGuard] }   // UI only
  ```

- **Resolution:** check authorisation on every API endpoint.
- **Prevention:** add server tests asserting `403` for normal users.

</details>

## 🎤 Oral quiz {#oral-quiz}

Ten questions picked across the levels. Answer each **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Then open the answer and score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. [Q8. 🟡 What are unions, narrowing and discriminated unions?](#discriminated-unions-narrowing)
2. [Q21. 🟢 How do parent and child components exchange data?](#input-output-functions)
3. [Q29. 🟡 How does the injector hierarchy work?](#injector-hierarchy-scopes)
4. [Q32. 🟢 What are `computed` and `effect`?](#computed-effect)
5. [Q41. 🟡 What are guards and resolvers?](#guards-resolvers)
6. [Q48. 🟡 What is an HTTP interceptor?](#http-interceptors)
7. [Q52. 🟡 `switchMap`, `mergeMap`, `concatMap`, `exhaustMap`: which one?](#higher-order-mapping)
8. [Q61. 🔴 What are Zone.js and zoneless?](#zonejs-zoneless)
9. [S5. The cart badge does not update](#signal-mutation-stale-view)
10. [S9. Search results do not match what was typed](#search-race-condition)

## 📌 Cheat-sheet {#cheat-sheet}

### TypeScript

> **Start here:** types help while writing and vanish when running.

- `unknown` over `any`; validate outside data.
- Literal unions over `enum`; discriminated unions for states.
- Generics keep types; `Pick`, `Omit`, `Partial`, `Record` avoid copies.
- `strict` on; `!` and `as` are warnings to yourself.

### Components and templates

> **Start here:** inputs down, events up.

- Standalone: list what the template uses in `imports`.
- `{{ }}` text, `[ ]` property, `( )` event, `[( )]` both.
- `@if`, `@for` (with `track id`), `@switch`, `@defer`, `@let`.
- `input()`, `output()`, `model()`, `<ng-content>`.
- Directive = behaviour on an element; pipe = display transformation, pure by default.

### Services and signals

> **Start here:** ask with `inject()`; store once, derive the rest.

- `@Service()` = one instance; component `providers` = one per component.
- `signal` state, `computed` derived, `linkedSignal` resettable, `effect` outside world.
- New array or object on every change.

### Routing, forms, HTTP

> **Start here:** shareable state in the URL, server checks everything.

- `loadComponent` for lazy routes; guards are UX only.
- Signal Forms for new code, Reactive Forms in existing code.
- Interceptors for tokens and errors; `httpResource` to read, `HttpClient` to write.

### RxJS

> **Start here:** nothing happens until you subscribe.

- `switchMap` search, `concatMap` order, `mergeMap` parallel, `exhaustMap` ignore.
- `async`, `toSignal`, `takeUntilDestroyed`.
- Put `catchError` inside the inner stream.

### Performance, quality, delivery

> **Start here:** measure first.

- `OnPush` and zoneless by default; signals tell Angular what changed.
- Lazy routes, `@defer`, `track`, virtual scroll, budgets.
- Tests: Vitest, `TestBed`, `HttpTestingController`, a few Playwright journeys.
- Never bypass sanitising with user data; no secrets in the bundle.
- Upgrade one major at a time with `ng update`.
