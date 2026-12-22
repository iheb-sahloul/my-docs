# Angular & TypeScript

Ce module est ordonné comme un **parcours d'apprentissage** : commencez par le haut si vous débutez, sautez à un thème si vous révisez. Chaque thème s'ouvre sur une analogie en langage simple, puis va de la question de base (🟢) au piège demandé aux seniors (🟡) et à la question experte / internes (🔴).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel.

**Version :** les exemples utilisent **Angular 22** et **TypeScript 6**. L'ancienne syntaxe que vous croiserez dans les projets existants est signalée quand c'est utile et regroupée dans [Architecture et code hérité](#topic-architecture).

**Exemple fil rouge :** une petite boutique en ligne avec des produits, un panier et un paiement. La plupart des extraits utilisent ces types :

```ts
export interface Product { id: number; name: string; price: number; stock: number; imageUrl?: string }
export interface CartLine { product: Product; qty: number }
```

## 🧭 Parcours d'étude

Suivez les thèmes dans cet ordre ; chacun s'appuie sur le précédent.

1. [Avant de commencer : le web et JavaScript](#topic-web-js) — Q1–Q2
2. [Les bases de TypeScript](#topic-typescript) — Q3–Q7
3. [TypeScript plus loin](#topic-typescript-advanced) — Q8–Q13
4. [Qu'est-ce qu'Angular](#topic-angular-intro) — Q14–Q16
5. [Composants et templates](#topic-components) — Q17–Q20
6. [Communication entre composants](#topic-communication) — Q21–Q23
7. [Directives](#topic-directives) — Q24–Q25
8. [Pipes](#topic-pipes) — Q26–Q27
9. [Services et injection de dépendances](#topic-di) — Q28–Q30
10. [Signals](#topic-signals) — Q31–Q35
11. [Cycle de vie et accès au DOM](#topic-lifecycle) — Q36–Q37
12. [Routage](#topic-routing) — Q38–Q41
13. [Formulaires](#topic-forms) — Q42–Q45
14. [HTTP](#topic-http) — Q46–Q49
15. [RxJS](#topic-rxjs) — Q50–Q54
16. [Gestion d'état](#topic-state) — Q55–Q57
17. [Styles](#topic-styling) — Q58–Q59
18. [Détection de changements et performance](#topic-performance) — Q60–Q63
19. [Rendu côté serveur et hydratation](#topic-ssr) — Q64–Q65
20. [Tests](#topic-testing) — Q66–Q68
21. [Sécurité, accessibilité, internationalisation](#topic-security) — Q69–Q72
22. [Outillage, build et déploiement](#topic-tooling) — Q73–Q75
23. [Architecture et code hérité](#topic-architecture) — Q76–Q79

Entraînez-vous ensuite avec les [scénarios réels](#scenarios), le [quiz oral](#oral-quiz) et la [fiche mémo](#cheat-sheet).

## 📘 Thèmes essentiels (du débutant à l'expert)

### 1. Avant de commencer : le web et JavaScript {#topic-web-js}

**Pensez-y ainsi :** le HTML, ce sont les murs d'une maison, le CSS la peinture, JavaScript l'électricité. Angular est un kit de pièces préfabriquées au câblage déjà prévu.

Le [module React & TypeScript](react-typescript.md#topic-web-platform) explique en détail le navigateur, HTTP et JavaScript. Voici le minimum nécessaire pour Angular.

#### Q1. 🟢 Que faut-il savoir sur le navigateur avant d'apprendre Angular ? {#browser-minimum}
**Réponse :**

- Le serveur envoie du **HTML** ; le navigateur le transforme en **DOM** (Document Object Model : la page sous forme d'arbre d'objets).
- Le **CSS** décrit l'apparence de l'arbre. **JavaScript** modifie l'arbre pendant que l'utilisateur clique et tape.
- Le navigateur parle à votre backend par des requêtes **HTTP**, en échangeant en général du **JSON** (du texte décrivant des objets).
- Une **SPA** (Single-Page Application, application à page unique) charge une seule page HTML puis en redessine des parties en JavaScript au lieu de charger une nouvelle page. Angular est surtout utilisé ainsi.

**Exemple :**

```html
<p id="total">0 €</p>
<button onclick="document.getElementById('total').textContent = '20 €'">Add</button>
```

Angular fait cette mise à jour pour vous : vous changez une valeur, il change le DOM.

**Pourquoi c'est un piège :** tout ce qui tourne dans le navigateur peut être lu et modifié par l'utilisateur. Prix, droits et validation doivent être revérifiés sur le serveur.

#### Q2. 🟢 Quelles fonctionnalités JavaScript utilise-t-on tous les jours en Angular ? {#javascript-minimum}
**Réponse :**

| Fonctionnalité | Sens | Exemple |
|---|---|---|
| `const` / `let` | nom non réaffectable / réaffectable | `const tax = 0.2` |
| Fonction fléchée | fonction courte qui garde le `this` englobant | `p => p.price` |
| Déstructuration | extraire des valeurs d'un objet | `const { name } = product` |
| Spread `...` | copier et compléter | `{ ...line, qty: 2 }` |
| `map`, `filter`, `reduce` | transformer une liste sans la modifier | voir ci-dessous |
| `?.` et `??` | « seulement si ça existe » et « valeur par défaut si null ou undefined » | `user?.name ?? 'Guest'` |
| `async` / `await` | attendre une opération lente sans figer la page | `await fetch(url)` |
| `import` / `export` | partager du code entre fichiers | `export class Cart {}` |

**Exemple :**

```ts
const total = lines
  .filter(line => line.qty > 0)
  .reduce((sum, line) => sum + line.product.price * line.qty, 0);
```

**Pourquoi c'est un piège :** `push` modifie le tableau existant, donc les signals d'Angular ne le voient pas ([Q34](#signal-immutability-equality)). Préférez `[...items, newItem]`. Plus de détails dans les thèmes [JavaScript](react-typescript.md#topic-javascript) et [JavaScript asynchrone](react-typescript.md#topic-async).

### 2. Les bases de TypeScript {#topic-typescript}

**Pensez-y ainsi :** les types sont des étiquettes sur les bocaux de cuisine. Elles vous évitent de mettre du sel dans le bocal à sucre *pendant que vous cuisinez*. Personne ne les vérifie une fois le gâteau servi : les types disparaissent à l'exécution.

```ts
let stock: number = 10;
stock = 'many';   // erreur dans l'éditeur, avant toute exécution
```

#### Q3. 🟢 Qu'est-ce que TypeScript et pourquoi Angular l'utilise-t-il ? {#typescript-what-why}
**Réponse :** TypeScript, c'est JavaScript plus des **types**. Un **compilateur** (`tsc`) vérifie les types, puis les retire et produit du JavaScript ordinaire. Angular est écrit en TypeScript et vérifie aussi vos **templates** avec les mêmes types : une faute comme `product.pirce` fait échouer le build au lieu d'afficher une case vide au client.

**Exemple :**

```ts
function lineTotal(price: number, qty: number): number {
  return price * qty;
}
lineTotal(9.9, 2);     // ok
lineTotal('9.9', 2);   // erreur de compilation : string n'est pas un number
```

**Pourquoi c'est un piège :** les types ne protègent **pas à l'exécution**. Si l'API envoie `"9.9"` en texte, le programme tourne avec une chaîne, quoi que dise votre interface ([Q12](#unknown-any-never)).

#### Q4. 🟢 Quels sont les types de base, et qu'est-ce que l'inférence ? {#basic-types-inference}
**Réponse :**

```ts
const name: string = 'Mug';
const price: number = 9.9;              // pas de int / float distincts
const inStock: boolean = true;
const tags: string[] = ['kitchen'];
const pair: [string, number] = ['Mug', 9.9];   // tuple : positions fixes
let coupon: string | null = null;       // union : l'un ou l'autre
```

L'**inférence** signifie que TypeScript devine le type à partir de la valeur : le plus souvent vous n'écrivez rien. Annotez les **paramètres** de fonction, les types de retour publics et les conteneurs vides ; laissez l'inférence faire le reste.

**Exemple :**

```ts
let qty = 1;                  // inféré : number
const status = 'PAID';        // inféré : le type littéral 'PAID'
const items: Product[] = [];  // à annoter : un tableau vide ne dit rien
```

**Pourquoi c'est un piège :** `String`, `Number`, `Boolean` avec une majuscule sont des objets enveloppes, pas les types voulus. Toujours en minuscules.

#### Q5. 🟢 Comment typer des fonctions ? {#typing-functions}
**Réponse :** Typez chaque paramètre et, pour les fonctions publiques, le résultat. `?` rend un paramètre facultatif, `= valeur` donne un défaut, `...` rassemble le reste. `void` signifie « ne renvoie rien d'utile ». Une fonction `async` renvoie une `Promise<T>` (une valeur qui arrivera plus tard).

**Exemple :**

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

**Pourquoi c'est un piège :** un paramètre facultatif `label?: string` a le type `string | undefined` dans la fonction : il faut traiter son absence.

#### Q6. 🟢 `interface` ou `type` : comment décrire des objets ? {#interface-vs-type}
**Réponse :** Les deux décrivent la **forme** d'un objet. Une `interface` peut être étendue et rouverte ; un alias `type` peut aussi nommer des unions, des tuples et des types calculés. Règle simple : `interface` pour les objets, `type` pour le reste.

**Exemple :**

```ts
interface Product { id: number; name: string; readonly sku: string; note?: string }
interface DigitalProduct extends Product { downloadUrl: string }

type OrderStatus = 'NEW' | 'PAID' | 'SHIPPED';        // seul un type sait le faire
type ProductPreview = Pick<Product, 'id' | 'name'>;
```

`readonly` interdit la réaffectation dans votre code ; `?` marque une propriété facultative.

**Pourquoi c'est un piège :** TypeScript est **structurel** : deux types de même forme sont interchangeables, quels que soient leurs noms. C'est différent de Java, où le nom de la classe compte.

#### Q7. 🟡 Que sont les types littéraux et `enum`, et lequel préférer ? {#literal-types-vs-enum}
**Réponse :** Un **type littéral** n'autorise que des valeurs exactes : `'NEW' | 'PAID'`. Un `enum` est une construction TypeScript qui crée aussi un objet réel à l'exécution. Préférez les unions de littéraux : plus légères, identiques au JSON, avec une autocomplétion complète.

**Exemple :**

```ts
type Status = 'NEW' | 'PAID' | 'SHIPPED';

// Quand la liste est aussi nécessaire à l'exécution (liste déroulante) :
const STATUSES = ['NEW', 'PAID', 'SHIPPED'] as const;
type StatusFromList = (typeof STATUSES)[number];
```

**Pourquoi c'est un piège :** un `enum` numérique commence à `0`, donc `if (status)` est faux pour la première valeur.

### 3. TypeScript plus loin {#topic-typescript-advanced}

**Pensez-y ainsi :** un colis qui contient peut-être un livre ou une tasse. Avant de lire, vous l'ouvrez pour voir ce que c'est. TypeScript vous oblige à vérifier.

```ts
function show(value: string | number) {
  return typeof value === 'string' ? value.toUpperCase() : value.toFixed(2);
}
```

#### Q8. 🟡 Que sont les unions, le narrowing et les unions discriminées ? {#discriminated-unions-narrowing}
**Réponse :** Une **union** (`A | B`) signifie « l'un de ceux-là ». Le **narrowing** (rétrécissement) est la façon dont TypeScript apprend lequel, grâce à des tests comme `typeof`, `in`, `instanceof` ou `===`. Une **union discriminée** donne à chaque variante un champ commun avec une valeur littérale différente. Les états impossibles deviennent impossibles à écrire.

**Exemple :**

```ts
type CartState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'ready'; lines: CartLine[] };

function title(state: CartState): string {
  switch (state.status) {
    case 'loading': return 'Loading…';
    case 'error':   return state.message;          // n'existe qu'ici
    case 'ready':   return `${state.lines.length} items`;
    default: { const unreachable: never = state; return unreachable; }
  }
}
```

**Pourquoi c'est un piège :** trois booléens (`isLoading`, `hasError`, `isReady`) permettent huit combinaisons, la plupart absurdes. La ligne `never` fait échouer le build quand quelqu'un ajoute une variante et oublie le `case`.

#### Q9. 🟡 Que sont les génériques ? {#generics-basics}
**Réponse :** Un **générique** est un type avec un blanc à remplir : « une boîte de *quelque chose* ». On écrit la logique une fois en gardant le type précis. Vous en utilisez déjà : `Array<Product>`, `Promise<Product>`, `signal<number>`.

**Exemple :**

```ts
interface Page<T> { items: T[]; total: number }

function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}

// « T peut être tout ce qui a un id »
function byId<T extends { id: number }>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

const page: Page<Product> = { items: [], total: 0 };
```

**Pourquoi c'est un piège :** `http.get<Product>(url)` ne vérifie **rien**. Le générique est une promesse faite au compilateur sur des données qu'il ne voit pas.

#### Q10. 🟡 Quels types utilitaires faut-il connaître ? {#utility-types}
**Réponse :** Ils construisent un type à partir d'un autre, sans recopier les champs à la main.

| Utilitaire | Résultat |
|---|---|
| `Partial<T>` | toutes les propriétés facultatives (un patch) |
| `Required<T>` | toutes les propriétés obligatoires |
| `Readonly<T>` | aucune réaffectation |
| `Pick<T, K>` / `Omit<T, K>` | garder / retirer certaines propriétés |
| `Record<K, V>` | un objet de clés `K` et de valeurs `V` |
| `ReturnType<F>` | ce que renvoie la fonction `F` |
| `Awaited<P>` | ce que résout une promesse |

**Exemple :**

```ts
type NewProduct = Omit<Product, 'id'>;                 // le serveur crée l'id
type ProductPatch = Partial<NewProduct>;
const labels: Record<OrderStatus, string> = { NEW: 'New', PAID: 'Paid', SHIPPED: 'Shipped' };
```

**Pourquoi c'est un piège :** `Readonly` et `readonly` sont superficiels et n'existent qu'à la compilation. Les objets imbriqués restent modifiables.

#### Q11. 🟢 Comment fonctionnent les classes en TypeScript ? {#typescript-classes}
**Réponse :** Une **classe** regroupe des données et des fonctions ; `new` crée un objet à partir d'elle. `private`, `protected` et `readonly` contrôlent l'accès à la compilation ; `#champ` est privé même à l'exécution. En Angular, les composants et les services sont des classes.

**Exemple :**

```ts
class Cart {
  private lines: CartLine[] = [];

  constructor(readonly currency: string = 'EUR') {}   // déclare et affecte une propriété

  add(product: Product, qty = 1): void {
    this.lines = [...this.lines, { product, qty }];
  }

  get total(): number {
    return this.lines.reduce((sum, l) => sum + l.product.price * l.qty, 0);
  }
}
```

Dans les templates Angular, utilisez `protected` pour les membres servant seulement au template, et `private` pour le reste.

**Pourquoi c'est un piège :** passer une méthode comme callback (`setTimeout(cart.add, 100)`) fait perdre `this`. Utilisez une fonction fléchée : `setTimeout(() => cart.add(mug), 100)`.

#### Q12. 🟡 `unknown`, `any` et `never` : quelle différence ? {#unknown-any-never}
**Réponse :** `any` **désactive** la vérification de types, et se propage à tout ce qu'il touche. `unknown` signifie « je ne sais pas encore » : il faut vérifier avant d'utiliser. `never` signifie « cela ne peut pas arriver ». Utilisez `unknown` pour les données externes et validez-les.

**Exemple :**

```ts
function isProduct(value: unknown): value is Product {   // garde de type
  return typeof value === 'object' && value !== null
    && 'id' in value && typeof value.id === 'number'
    && 'price' in value && typeof value.price === 'number';
}

const data: unknown = JSON.parse(text);
if (isProduct(data)) console.log(data.price);   // sans risque ici
```

Pour de grosses API, une bibliothèque de schémas comme **Zod** ou des types générés depuis la description **OpenAPI** du backend évitent d'écrire les gardes à la main.

**Pourquoi c'est un piège :** `data as Product` fait taire le compilateur sans rien vérifier.

#### Q13. 🔴 Que sont les décorateurs et le mode `strict`, et pourquoi comptent-ils en Angular ? {#decorators-strict-mode}
**Réponse :** Un **décorateur** (`@Quelquechose`) est une étiquette sur une classe qui donne des informations supplémentaires. Angular lit `@Component`, `@Directive`, `@Pipe`, `@Service` et `@Injectable` au build pour générer du code.

`"strict": true` dans `tsconfig.json` active les vérifications importantes, surtout `strictNullChecks` (`null` n'est pas un `string`) et `noImplicitAny`. L'option `strictTemplates` d'Angular, activée par défaut, applique la même rigueur au HTML.

**Exemple :**

```jsonc
// tsconfig.json
{
  "compilerOptions": { "strict": true, "noImplicitOverride": true },
  "angularCompilerOptions": { "strictTemplates": true }
}
```

**Pourquoi c'est un piège :** `product!.name` (l'**assertion non nulle**) cache l'avertissement, pas le bug. À n'utiliser que si vous pouvez prouver que la valeur existe.

### 4. Qu'est-ce qu'Angular {#topic-angular-intro}

**Pensez-y ainsi :** React est un très bon marteau ; vous choisissez le reste de la boîte à outils. Angular est la boîte complète : écrans, navigation, formulaires, HTTP et tests sont fournis.

```ts
@Component({ selector: 'app-root', template: `<h1>{{ title }}</h1>` })
export class App {
  protected title = 'My shop';
}
```

#### Q14. 🟢 Qu'est-ce qu'Angular, et en quoi diffère-t-il de React et d'AngularJS ? {#angular-what-is}
**Réponse :** Angular est un **framework** de Google pour créer des applications web en TypeScript. Un framework fournit une structure et des pièces prêtes : composants, **injection de dépendances** (Angular vous remet les objets demandés), routeur, formulaires, client HTTP, tests et outil en ligne de commande.

| | Angular | React |
|---|---|---|
| Nature | framework complet | bibliothèque d'interface |
| Balisage | templates HTML | JSX (balisage dans JavaScript) |
| Choix à faire | peu | beaucoup |

**AngularJS** (version 1) est un autre framework, obsolète. « Angular » désigne la version 2 et les suivantes.

**Exemple :** une équipe qui a besoin du routage, des formulaires et de HTTP les trouve dans `@angular/router`, `@angular/forms` et `@angular/common/http`, publiés ensemble avec la même version.

**Pourquoi c'est un piège :** une recherche sur le web renvoie souvent d'anciennes réponses (`NgModule`, `*ngIf`). Vérifiez la version sur [angular.dev](https://angular.dev).

#### Q15. 🟢 Comment créer et lancer un projet, et à quoi servent les fichiers ? {#cli-project-structure}
**Réponse :** La **CLI** (interface en ligne de commande) `ng` crée, lance, teste et construit le projet.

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

**Pourquoi c'est un piège :** les versions récentes nomment les fichiers `product-card.ts` et les classes `ProductCard`. Les anciens projets utilisent `product-card.component.ts` et `ProductCardComponent`. Les deux fonctionnent : suivez le style du projet.

#### Q16. 🟡 Comment démarre une application Angular ? {#bootstrap-application}
**Réponse :** `main.ts` appelle `bootstrapApplication` avec le composant racine et une configuration. Les **providers** sont des recettes qui disent à l'injection de dépendances quoi créer.

**Exemple :**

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

Angular trouve `<app-root>` dans `index.html` et y dessine `App`.

**Pourquoi c'est un piège :** les anciens projets appellent `platformBrowserDynamic().bootstrapModule(AppModule)`. C'est le style `NgModule` ([Q77](#ngmodule-vs-standalone)).

### 5. Composants et templates {#topic-components}

**Pensez-y ainsi :** un composant est une brique LEGO : sa forme (HTML), sa couleur (CSS) et son comportement (TypeScript). Un écran, ce sont des briques dans des briques.

```ts
@Component({
  selector: 'app-price',
  template: `<strong>{{ amount }} €</strong>`,
})
export class Price {
  protected amount = 9.9;
}
```

#### Q17. 🟢 De quoi est fait un composant ? {#component-anatomy}
**Réponse :**

- une **classe** : les données et les actions ;
- un **template** : le HTML, en ligne ou dans `templateUrl` ;
- des **styles**, qui ne s'appliquent qu'à ce composant ;
- un **sélecteur** : la balise HTML qui l'utilise ;
- des **imports** : les autres composants, directives et pipes nécessaires au template.

Les composants sont **standalone** (autonomes) : chacun déclare ses propres imports.

**Exemple :**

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

**Pourquoi c'est un piège :** oublier d'ajouter un composant enfant aux `imports` donne `'app-x' is not a known element`.

#### Q18. 🟢 Quels sont les quatre types de liaison ? {#template-bindings}
**Réponse :** La **liaison** (binding) relie la classe et le HTML.

| Syntaxe | Sens | Signification |
|---|---|---|
| `{{ value }}` | classe → vue | **interpolation** : afficher du texte |
| `[prop]="value"` | classe → vue | **liaison de propriété** |
| `(event)="act()"` | vue → classe | **liaison d'événement** |
| `[(ngModel)]="value"` | les deux | **liaison bidirectionnelle** (« banane dans une boîte ») |

**Exemple :**

```html
<img [src]="product.imageUrl" [alt]="product.name">
<button [disabled]="product.stock === 0" (click)="add(product)">Add</button>
<input [value]="query" (input)="search($event)">
<div [class.sold-out]="product.stock === 0" [style.width.px]="width"></div>
<td [attr.colspan]="columns"></td>
```

**Pourquoi c'est un piège :** `[disabled]="'false'"` désactive le bouton, car le texte `'false'` est vrai. Utilisez aussi `[attr.x]` pour les attributs HTML sans propriété DOM.

#### Q19. 🟢 Comment écrire des conditions et des boucles dans un template ? {#control-flow-if-for-switch}
**Réponse :** Avec le **control flow** intégré : `@if`, `@for`, `@switch`. `@for` exige `track` : une clé stable qui permet à Angular de réutiliser le bon élément du DOM quand la liste change.

**Exemple :**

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

`@for` propose aussi `@empty { ... }` pour une liste vide, et `$first`, `$last`, `$even`, `$count`. L'ancien code écrit `*ngIf` et `*ngFor`.

**Pourquoi c'est un piège :** `track $index` sur une liste réordonnable ou filtrable laisse l'état d'une ligne sur le mauvais élément ([S4](#list-state-wrong-row)).

#### Q20. 🟡 Que peut faire une expression de template, et que faut-il éviter ? {#template-expressions-limits}
**Réponse :** Les expressions ressemblent à JavaScript mais sont limitées : pas de `new`, pas de `;`, pas d'accès aux globales comme `window` ou `Math`. Gardez la logique dans la classe. Angular peut évaluer une expression de nombreuses fois : elle doit être **peu coûteuse** et **ne rien modifier**.

**Exemple :**

```ts
// Mauvais : recalculé à chaque vérification de la vue
// <p>{{ computeTotal() }}</p>

// Bon : recalculé seulement quand lines change
protected readonly lines = signal<CartLine[]>([]);
protected readonly total = computed(() =>
  this.lines().reduce((s, l) => s + l.product.price * l.qty, 0));
// <p>{{ total() }}</p>
```

`@let` déclare une valeur locale dans un template : `@let price = product.price * 1.2;`.

**Pourquoi c'est un piège :** appeler un **signal** dans un template (`total()`) est normal et peu coûteux. Appeler une méthode qui filtre une grande liste ne l'est pas.

### 6. Communication entre composants {#topic-communication}

**Pensez-y ainsi :** un parent donne des consignes à son enfant (les entrées) ; l'enfant sonne une cloche quand il se passe quelque chose (les sorties). L'enfant ne fouille jamais dans les poches du parent.

```html
<app-product-card [product]="mug" (added)="addToCart($event)" />
```

#### Q21. 🟢 Comment les composants parent et enfant échangent-ils des données ? {#input-output-functions}
**Réponse :** Les données **descendent** avec `input()`, les événements **remontent** avec `output()`. Une entrée est un **signal** : on la lit avec `()`. Elle est en lecture seule dans l'enfant.

**Exemple :**

```ts
@Component({
  selector: 'app-product-card',
  template: `
    <h3>{{ product().name }}</h3>
    <button (click)="added.emit(product())">{{ label() }}</button>
  `,
})
export class ProductCard {
  readonly product = input.required<Product>();   // le parent doit la fournir
  readonly label = input('Add to cart');          // facultative, avec un défaut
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

L'ancien code utilise les décorateurs `@Input()` et `@Output() added = new EventEmitter<Product>()`.

**Pourquoi c'est un piège :** modifier un objet reçu en entrée (`product().stock--`) change les données du parent dans son dos. Émettez un événement et laissez le propriétaire le modifier.

#### Q22. 🟡 Qu'est-ce que `model()` et la liaison bidirectionnelle entre composants ? {#model-two-way-binding}
**Réponse :** `model()` crée une valeur que l'enfant peut lire **et écrire**. C'est une entrée plus une sortie `xxxChange` correspondante, donc le parent peut utiliser `[(xxx)]`.

**Exemple :**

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
// template du parent : <app-quantity [(qty)]="selectedQty" />
```

**Pourquoi c'est un piège :** mettre du bidirectionnel partout empêche de savoir qui a changé une valeur. Réservez-le aux contrôles de type formulaire.

#### Q23. 🟡 Qu'est-ce que la projection de contenu ? {#content-projection-ng-content}
**Réponse :** Un composant peut laisser un **emplacement** où le parent met son propre HTML. `<ng-content>` marque l'emplacement ; `select` en crée plusieurs, nommés. Imaginez un cadre photo : le cadre est fixe, la photo est à vous.

**Exemple :**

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

Pour un contenu répété ou différé, passez un `<ng-template>` et affichez-le avec `NgTemplateOutlet`.

**Pourquoi c'est un piège :** le contenu projeté appartient au **parent** : il est créé même si l'enfant cache le `<ng-content>` derrière un `@if`, et les styles de l'enfant ne s'y appliquent pas.

### 7. Directives {#topic-directives}

**Pensez-y ainsi :** un autocollant posé sur un élément existant pour lui donner un nouveau comportement, comme « brille au survol ».

```html
<p appHighlight>Hover me</p>
```

#### Q24. 🟢 Qu'est-ce qu'une directive, et quelles sont les familles ? {#directive-kinds}
**Réponse :** Une **directive** est une classe qui ajoute un comportement à un élément.

| Famille | Rôle | Exemple |
|---|---|---|
| Composant | directive **avec** un template | `app-product-card` |
| Attribut | change l'apparence ou le comportement d'un élément | `[ngClass]`, `routerLink`, `appHighlight` |
| Structurelle | ajoute ou retire du DOM | `*appIfRole` (et l'ancien `*ngIf`) |

**Exemple :**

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

L'objet `host` relie les événements et propriétés de l'élément qui porte la directive. L'ancien code utilise `@HostListener` et `@HostBinding`.

**Pourquoi c'est un piège :** modifier directement `elementRef.nativeElement` contourne Angular et casse le rendu serveur. Préférez les liaisons `host`.

#### Q25. 🔴 Comment écrire une directive structurelle ? {#structural-directive-custom}
**Réponse :** Le `*` est un raccourci : `<button *appIfRole="'admin'">` devient `<ng-template [appIfRole]="'admin'"><button></ng-template>`. La directive reçoit le template et décide de le créer ou non.

**Exemple :**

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

**Pourquoi c'est un piège :** masquer un bouton n'est **pas** de la sécurité. L'API doit aussi vérifier le rôle.

### 8. Pipes {#topic-pipes}

**Pensez-y ainsi :** un pipe est un filtre sur un objectif photo : la scène ne change pas, seulement la façon de la voir.

```html
{{ 9.9 | currency:'EUR' }}   <!-- €9.90 -->
```

#### Q26. 🟢 Qu'est-ce qu'un pipe, et lesquels sont intégrés ? {#pipes-built-in}
**Réponse :** Un **pipe** transforme une valeur pour l'affichage, dans le template, avec `|`. Les arguments suivent `:` ; les pipes s'enchaînent.

**Exemple :**

```html
<p>{{ product.name | uppercase }}</p>
<p>{{ product.price | currency:'EUR' }}</p>
<p>{{ order.createdAt | date:'dd/MM/yyyy HH:mm' }}</p>
<p>{{ rate | percent:'1.0-2' }}</p>
<pre>{{ order | json }}</pre>
<p>{{ user$ | async }}</p>   <!-- s'abonne, affiche la dernière valeur, se désabonne -->
```

Chaque pipe s'importe depuis `@angular/common` et se liste dans `imports`.

**Pourquoi c'est un piège :** pour formater nombres et dates à la française, il faut enregistrer les données de locale et définir `LOCALE_ID` ([Q72](#internationalisation-i18n)).

#### Q27. 🟡 Comment écrire un pipe, et que signifient pur et impur ? {#custom-pipe-pure-impure}
**Réponse :** Un pipe **pur** (par défaut) ne se réexécute que si la **référence** de son entrée ou ses arguments changent. Un pipe **impur** (`pure: false`) s'exécute à chaque vérification de la vue, ce qui coûte cher.

**Exemple :**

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

**Pourquoi c'est un piège :** un pipe pur de « filtrage » ne réagit pas à `items.push(x)`, car la référence du tableau est la même. Filtrez plutôt avec `computed()` dans la classe.

### 9. Services et injection de dépendances {#topic-di}

**Pensez-y ainsi :** au restaurant, le serveur ne cultive pas les légumes. Il demande à la cuisine. Un composant demande à un service, et Angular le livre.

```ts
private readonly cart = inject(CartService);
```

#### Q28. 🟢 Qu'est-ce qu'un service, et comment l'injecter ? {#services-inject}
**Réponse :** Un **service** est une classe contenant de la logique ou des données qui n'appartiennent pas à un seul écran : appels d'API, panier, authentification. `@Service()` l'enregistre une fois pour toute l'application (un **singleton**). L'**injection de dépendances** signifie qu'on demande avec `inject()` sans jamais écrire `new`.

**Exemple :**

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

`@Injectable({ providedIn: 'root' })` est la forme plus ancienne, toujours valide. Elle permet aussi l'injection par le constructeur, contrairement à `@Service`.

**Pourquoi c'est un piège :** `inject()` ne fonctionne que pendant la création de l'objet par Angular (initialisation de champ, constructeur, factory), pas plus tard dans un gestionnaire de clic.

#### Q29. 🟡 Comment fonctionne la hiérarchie des injecteurs ? {#injector-hierarchy-scopes}
**Réponse :** Les **injecteurs** sont imbriqués comme des dossiers. Angular cherche une dépendance sur l'élément, puis ses parents, puis la route, puis l'application. L'endroit où vous **fournissez** un service décide du nombre d'instances.

| Fourni dans | Instances |
|---|---|
| `@Service()` | une pour l'application, retiré du bundle s'il est inutilisé |
| `Route.providers` | une par fonctionnalité chargée à la demande |
| `Component.providers` | une par instance de composant, détruite avec lui |

**Exemple :**

```ts
@Service({ autoProvided: false })
export class CheckoutDraft { address = signal(''); }

@Component({ selector: 'app-checkout', providers: [CheckoutDraft], template: `` })
export class Checkout {
  protected readonly draft = inject(CheckoutDraft);   // neuf à chaque écran de paiement
}
```

**Pourquoi c'est un piège :** ajouter un service partagé aux `providers` d'un composant crée une seconde copie, vide ([S6](#two-service-instances)).

#### Q30. 🔴 Que sont les jetons d'injection et les recettes de provider ? {#injection-tokens-providers}
**Réponse :** Les types disparaissent à l'exécution : une valeur ou une interface a besoin d'un **`InjectionToken`** comme clé. Un provider dit comment construire ce qui est demandé : `useClass`, `useValue`, `useFactory` ou `useExisting` (un alias).

**Exemple :**

```ts
export const API_URL = new InjectionToken<string>('API_URL');

export abstract class Payment { abstract pay(amount: number): Promise<void>; }

providers: [
  { provide: API_URL, useValue: 'https://api.shop.example' },
  { provide: Payment, useClass: FakePayment },          // remplacé pour les tests ou démos
]

const url = inject(API_URL);
```

`inject(X, { optional: true })` renvoie `null` au lieu d'échouer.

**Pourquoi c'est un piège :** `NullInjectorError: No provider for X` signifie que rien dans la chaîne ne fournit `X` : souvent un `provideHttpClient()` manquant ou un provider oublié dans un test.

### 10. Signals {#topic-signals}

**Pensez-y ainsi :** un tableur. Changez la cellule A1 et chaque cellule dont la formule utilise A1 se met à jour toute seule.

```ts
const price = signal(10);
const qty = signal(2);
const total = computed(() => price() * qty());   // 20
qty.set(3);                                      // total() vaut maintenant 30
```

#### Q31. 🟢 Qu'est-ce qu'un signal ? {#signals-basics}
**Réponse :** Un **signal** est une boîte contenant une valeur et qui sait qui la lit. On la lit en l'appelant (`count()`), on la remplace avec `set`, on calcule la suivante avec `update`. Quand il change, Angular ne redessine que ce qui en dépend.

**Exemple :**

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

**Pourquoi c'est un piège :** écrire `{{ count }}` sans `()` désigne la fonction signal elle-même, pas le nombre.

#### Q32. 🟢 Que sont `computed` et `effect` ? {#computed-effect}
**Réponse :**

- `computed` = une valeur **dérivée** d'autres signals. Elle est paresseuse (calculée à la lecture) et mise en cache.
- `effect` = **une action** exécutée quand les signals qu'elle lit changent : journaliser, sauver dans `localStorage`, piloter une bibliothèque non Angular.

**Exemple :**

```ts
readonly lines = signal<CartLine[]>([]);
readonly total = computed(() =>
  this.lines().reduce((s, l) => s + l.product.price * l.qty, 0));

constructor() {
  effect(() => localStorage.setItem('cart', JSON.stringify(this.lines())));
}
```

**Pourquoi c'est un piège :** utiliser `effect` pour recopier un signal dans un autre. C'est le rôle de `computed` ; la version avec effect s'exécute plus tard, peut boucler et se lit mal.

#### Q33. 🟡 Qu'est-ce que `linkedSignal` ? {#linked-signal}
**Réponse :** Une valeur **modifiable** comme un signal mais qui se **réinitialise** quand sa source change. Exemple : l'option de livraison reste celle choisie par l'utilisateur, jusqu'à ce que la liste des options change.

**Exemple :**

```ts
readonly options = input.required<string[]>();
readonly selected = linkedSignal(() => this.options()[0]);

choose(option: string): void { this.selected.set(option); }
```

**Pourquoi c'est un piège :** `signal(this.options()[0])` lit l'entrée une seule fois, à la création, et ne la suit plus jamais.

#### Q34. 🟡 Pourquoi modifier un tableau dans un signal ne met-il pas l'écran à jour ? {#signal-immutability-equality}
**Réponse :** Un signal compare la nouvelle valeur à l'ancienne par **référence** (`Object.is`). `push` conserve le même tableau : rien ne semble avoir changé. Créez un nouveau tableau ou objet : c'est l'**immutabilité**.

**Exemple :**

```ts
const items = signal<string[]>([]);

items().push('mug');                        // mauvais : aucune notification
items.update(list => [...list, 'mug']);     // bon

items.update(list => list.filter(i => i !== 'mug'));             // retirer
lines.update(ls => ls.map(l => l.product.id === id ? { ...l, qty } : l));  // en modifier un
```

On peut passer sa propre comparaison : `signal(value, { equal: (a, b) => a.id === b.id })`.

**Pourquoi c'est un piège :** le bug est intermittent : un autre changement peut redessiner la vue et faire apparaître la mutation.

#### Q35. 🔴 Comment les signals connaissent-ils leurs dépendances, et qu'est-ce que `untracked` ? {#signal-dependency-tracking-untracked}
**Réponse :** Pendant l'exécution d'un `computed`, d'un `effect` ou d'un template, chaque **lecture** de signal est enregistrée. Les dépendances sont **dynamiques** : un signal lu dans une seule branche ne compte que si cette branche s'exécute. Les lectures après un `await` ne sont pas suivies. `untracked` lit une valeur sans s'y abonner.

**Exemple :**

```ts
effect(() => {
  const id = this.productId();                  // suivi : relance quand il change
  const user = untracked(() => this.userName()); // lu, mais non suivi
  this.analytics.view(id, user);
});
```

**Pourquoi c'est un piège :** `if (this.enabled() && this.value())` ne suit pas `value` tant que `enabled` est faux. C'est le comportement correct, mais il surprend.

### 11. Cycle de vie et accès au DOM {#topic-lifecycle}

**Pensez-y ainsi :** un composant naît, vit et part. On prépare la pièce en arrivant, et on éteint les lumières en partant.

```ts
ngOnInit()    { /* arrivée */ }
ngOnDestroy() { /* départ  */ }
```

#### Q36. 🟢 Quels sont les hooks du cycle de vie ? {#lifecycle-hooks}
**Réponse :**

| Ordre | Hook | Usage |
|---|---|---|
| 1 | `constructor` | `inject()` et initialisation des champs ; les entrées **ne sont pas** prêtes |
| 2 | `ngOnChanges` | réagir aux changements d'entrées (rarement utile avec les signals) |
| 3 | `ngOnInit` | démarrage unique, entrées prêtes |
| 4 | `ngAfterContentInit` | contenu projeté prêt |
| 5 | `ngAfterViewInit` | vue du composant prête |
| 6 | `ngOnDestroy` | nettoyer minuteries, écouteurs, abonnements |

Avec les signals, `computed` et `effect` remplacent la plupart des usages de `ngOnChanges`.

**Exemple :**

```ts
export class Clock {
  protected readonly now = signal(new Date());

  constructor() {
    const id = setInterval(() => this.now.set(new Date()), 1000);
    inject(DestroyRef).onDestroy(() => clearInterval(id));
  }
}
```

**Pourquoi c'est un piège :** lire une entrée obligatoire dans le constructeur lève une erreur, car le parent ne l'a pas encore fournie.

#### Q37. 🟡 Comment atteindre un élément du DOM sans risque ? {#view-queries-after-render}
**Réponse :** Marquez-le avec `#nom` et interrogez-le avec `viewChild()` (un signal). Touchez au DOM après son dessin, avec `afterNextRender`, qui ne s'exécute que dans le navigateur.

**Exemple :**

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

`viewChildren` renvoie une liste ; `contentChild` interroge le contenu projeté. L'ancien code utilise `@ViewChild`.

**Pourquoi c'est un piège :** `document.getElementById` peut trouver l'élément d'une autre instance et échoue côté serveur.

### 12. Routage {#topic-routing}

**Pensez-y ainsi :** le routeur est un réceptionniste : il lit l'adresse et vous conduit à la bonne salle.

```ts
export const routes: Routes = [{ path: 'cart', component: Cart }];
```

#### Q38. 🟢 Comment fonctionnent les routes et la navigation ? {#router-basics}
**Réponse :** Une **route** associe une URL à un composant. `<router-outlet />` est l'endroit où il est dessiné. `routerLink` navigue sans recharger la page.

**Exemple :**

```ts
export const routes: Routes = [
  { path: '', component: Home, title: 'Shop' },
  { path: 'products', component: ProductList },
  { path: 'products/:id', component: ProductDetail },   // :id est un paramètre
  { path: '**', component: NotFound },                  // en dernier : attrape-tout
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

Depuis le code : `inject(Router).navigate(['/products', 42])`.

**Pourquoi c'est un piège :** l'ordre compte : la première correspondance gagne. Et un simple `href` recharge toute l'application.

#### Q39. 🟢 Comment lire les paramètres de route et de requête ? {#route-params-input-binding}
**Réponse :** Activez `withComponentInputBinding()` : les paramètres arrivent comme des entrées du composant portant le même nom.

**Exemple :**

```ts
provideRouter(routes, withComponentInputBinding());

@Component({ selector: 'app-product-detail', template: `{{ id() }}` })
export class ProductDetail {
  readonly id = input.required<string>();     // depuis /products/:id
  readonly page = input<string>();            // depuis ?page=2
}
```

La méthode classique est `inject(ActivatedRoute)` et son observable `paramMap`.

**Pourquoi c'est un piège :** les paramètres sont toujours des **chaînes**. Utilisez `numberAttribute` comme transformation pour obtenir un nombre. Passer de `/products/1` à `/products/2` réutilise le composant : du code qui ne lit l'id que dans `ngOnInit` ne se rafraîchit jamais ([S8](#detail-page-not-refreshing)).

#### Q40. 🟡 Qu'est-ce que le lazy loading ? {#lazy-loading-routes}
**Réponse :** Le **lazy loading** (chargement à la demande) ne télécharge le code d'un écran que quand l'utilisateur y va : le premier chargement est plus léger.

**Exemple :**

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

`withPreloading(PreloadAllModules)` récupère discrètement le code différé après le démarrage.

**Pourquoi c'est un piège :** importer statiquement ailleurs le composant différé le ramène dans le bundle principal.

#### Q41. 🟡 Que sont les guards et les resolvers ? {#guards-resolvers}
**Réponse :** Un **guard** décide si la navigation est permise (`canActivate`, `canMatch`, `canDeactivate`, `canActivateChild`). Un **resolver** charge des données avant l'affichage de l'écran. Les deux sont de simples fonctions.

**Exemple :**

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

**Pourquoi c'est un piège :** les guards n'améliorent que l'expérience utilisateur ; c'est le serveur qui contrôle l'accès. Un resolver lent donne l'impression que les clics ne marchent pas : affichez souvent la page avec un état de chargement.

### 13. Formulaires {#topic-forms}

**Pensez-y ainsi :** un formulaire papier avec un employé qui vérifie chaque case : vide, mauvais format, trop court.

```html
<input type="email" required>
```

#### Q42. 🟢 Quels types de formulaires Angular propose-t-il ? {#forms-kinds}
**Réponse :**

| Type | Où vit la logique | Usage |
|---|---|---|
| **Signal Forms** | un modèle signal en TypeScript | nouveau code (stables depuis Angular 22) |
| **Reactive Forms** | des objets `FormGroup` en TypeScript | la plupart des applications existantes |
| **Template-driven** | le template, avec `ngModel` | très petits formulaires |

Un exemple **template-driven** :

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

**Pourquoi c'est un piège :** chaque `ngModel` dans un `<form>` a besoin d'un `name`, sinon cela échoue.

#### Q43. 🟢 Comment fonctionnent les Reactive Forms ? {#reactive-forms-typed}
**Réponse :** On décrit le formulaire en TypeScript avec `FormGroup` et `FormControl`, puis on le relie au template. Ils sont **typés**.

**Exemple :**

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

`FormArray` gère un nombre variable de champs ; `valueChanges` est un observable des changements.

**Pourquoi c'est un piège :** `form.value` omet les contrôles **désactivés** ; `getRawValue()` les inclut.

#### Q44. 🟡 Comment fonctionnent les Signal Forms ? {#signal-forms}
**Réponse :** Vos données sont un signal. `form()` construit autour d'elles un arbre de champs, avec les règles déclarées à un seul endroit. `[formField]` connecte un champ de saisie. La frappe met à jour le signal, et modifier le signal met à jour le champ.

**Exemple :**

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

`f.email` est le champ ; l'appeler, `f.email()`, donne son état : `value`, `valid`, `touched`, `dirty`, `errors`.

**Pourquoi c'est un piège :** les Signal Forms étaient expérimentales en Angular 21 : des exemples écrits alors peuvent ne plus compiler.

#### Q45. 🟡 Comment écrire des validateurs personnalisés et asynchrones ? {#custom-async-validators}
**Réponse :** Un validateur reçoit une valeur et renvoie une erreur ou rien. Un validateur **asynchrone** interroge un serveur (« ce nom est-il déjà pris ? »).

**Exemple :**

```ts
// Reactive Forms : comparer deux champs sur le groupe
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

**Pourquoi c'est un piège :** un validateur asynchrone à chaque frappe inonde le serveur. Utilisez `updateOn: 'blur'` ou un debounce, et revérifiez sur le serveur à la soumission.

### 14. HTTP {#topic-http}

**Pensez-y ainsi :** commander par courrier. Vous envoyez la lettre, continuez votre journée, et réagissez quand la réponse arrive, ou quand elle se perd.

```ts
http.get<Product[]>('/api/products').subscribe(products => console.log(products));
```

#### Q46. 🟢 Comment appeler une API ? {#httpclient-basics}
**Réponse :** Enregistrez `provideHttpClient()` et injectez `HttpClient` dans un service. Les méthodes renvoient un **Observable** (un flux de valeurs, voir [RxJS](#topic-rxjs)). Rien n'est envoyé tant que personne ne **s'abonne** (`subscribe`).

**Exemple :**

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

**Pourquoi c'est un piège :** `api.create(x)` sans `subscribe` ne fait rien ; s'abonner deux fois envoie deux requêtes ([S10](#duplicate-http-requests)).

#### Q47. 🟡 Comment gérer les erreurs ? {#http-error-handling}
**Réponse :** Une requête en échec envoie une **erreur** dans le flux sous forme de `HttpErrorResponse`. `status === 0` signifie qu'aucune réponse n'est arrivée (hors ligne, CORS). Ne réessayez que les lectures **idempotentes** (répétables sans risque).

**Exemple :**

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

**Pourquoi c'est un piège :** `catchError(() => of([]))` transforme un backend en panne en « vous n'avez aucun produit ». Gardez les erreurs visibles.

#### Q48. 🟡 Qu'est-ce qu'un intercepteur HTTP ? {#http-interceptors}
**Réponse :** Une fonction par laquelle passe chaque requête, comme un poste de contrôle à l'entrée : ajouter un jeton, journaliser, afficher un spinner, gérer le `401`. Les requêtes sont immuables, on les `clone` donc.

**Exemple :**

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

**Pourquoi c'est un piège :** ajouter le jeton à **toutes** les URL le divulgue à des serveurs tiers.

#### Q49. 🟡 Que sont `resource` et `httpResource` ? {#resource-httpresource}
**Réponse :** Ils chargent des données asynchrones **sous forme de signals** : `value()`, `isLoading()`, `error()`. Quand un signal dont ils dépendent change, la requête précédente est annulée et une nouvelle démarre. `httpResource` utilise `HttpClient` (les intercepteurs s'appliquent) ; `resource` accepte n'importe quel chargeur à base de promesse.

**Exemple :**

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

**Pourquoi c'est un piège :** ils servent à **lire**. Pour `POST`, `PUT` ou `DELETE`, utilisez `HttpClient`, puis `reload()`. Lire `value()` à l'état d'erreur lève une exception : testez `hasValue()`.

### 15. RxJS {#topic-rxjs}

**Pensez-y ainsi :** une promesse est un colis unique. Un **observable** est un abonnement à un magazine : plusieurs numéros peuvent arriver au fil du temps, jusqu'à résiliation.

```ts
const clicks$ = fromEvent(button, 'click');
const sub = clicks$.subscribe(() => console.log('clicked'));
sub.unsubscribe();
```

#### Q50. 🟢 Qu'est-ce qu'un Observable, et en quoi diffère-t-il d'une Promise ? {#observable-vs-promise}
**Réponse :**

| | Promise | Observable |
|---|---|---|
| Valeurs | une | zéro, une ou plusieurs |
| Démarrage | immédiat | au `subscribe` |
| Annulation | pas intégrée | `unsubscribe` |
| Outils | `then`, `await` | opérateurs |

Par convention, une variable contenant un observable se termine par `$`.

**Exemple :**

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

`firstValueFrom(obs$)` transforme un observable en promesse.

**Pourquoi c'est un piège :** après une `error`, le flux est terminé ; plus aucune valeur n'arrive.

#### Q51. 🟢 Que sont les opérateurs ? Lesquels connaître ? {#rxjs-operators}
**Réponse :** Un **opérateur** est une étape sur un tapis roulant : il prend un flux et en renvoie un nouveau. On les enchaîne avec `pipe`.

| Opérateur | Rôle |
|---|---|
| `map` | transformer chaque valeur |
| `filter` | garder certaines valeurs |
| `tap` | effet de bord, valeur inchangée |
| `debounceTime` | attendre une pause |
| `distinctUntilChanged` | ignorer les répétitions |
| `catchError` | se remettre d'une erreur |
| `combineLatest` | dernière valeur de plusieurs flux |
| `forkJoin` | attendre la fin de tous, comme `Promise.all` |
| `shareReplay` | partager un résultat entre abonnés |

**Exemple :**

```ts
forkJoin({ user: userApi.me(), orders: orderApi.list() })
  .pipe(map(({ user, orders }) => `${user.name}: ${orders.length} orders`))
  .subscribe(console.log);
```

**Pourquoi c'est un piège :** `combineLatest` n'émet rien tant que **chaque** source n'a pas émis une fois.

#### Q52. 🟡 `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` : lequel ? {#higher-order-mapping}
**Réponse :** Chacun démarre une requête pour chaque valeur entrante ; ils diffèrent quand une requête tourne encore.

| Opérateur | Pendant qu'une tourne, une nouvelle valeur… | Usage |
|---|---|---|
| `switchMap` | annule l'ancienne | recherche à la frappe |
| `mergeMap` | tourne en parallèle | envois indépendants |
| `concatMap` | attend son tour | sauvegardes à ordre préservé |
| `exhaustMap` | est ignorée | bouton « Payer » ou « Connexion » |

**Exemple :**

```ts
protected readonly query = new FormControl('', { nonNullable: true });
protected readonly results$ = this.query.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.api.search(q).pipe(catchError(() => of([])))),
);
```

**Pourquoi c'est un piège :** un `catchError` **à l'intérieur** du `switchMap` garde la recherche en vie ; à l'extérieur, un échec la termine pour toujours. Et `switchMap` sur une sauvegarde peut annuler une écriture.

#### Q53. 🟡 Comment éviter les fuites mémoire ? {#unsubscribe-memory-leaks}
**Réponse :** Une **fuite** est un écouteur qui reste après la disparition de son écran. Par ordre de préférence : le pipe `async` ou `toSignal` (automatiques), puis `takeUntilDestroyed`, puis `unsubscribe` manuel. Les observables de `HttpClient` se terminent seuls, mais les annuler en quittant évite les mises à jour tardives.

**Exemple :**

```ts
export class Ticker {
  constructor() {
    interval(1000)
      .pipe(takeUntilDestroyed())       // dans un constructeur / initialisation de champ
      .subscribe(n => console.log(n));
  }
}
```

Ailleurs, passez-le explicitement : `takeUntilDestroyed(this.destroyRef)`.

**Pourquoi c'est un piège :** placez `takeUntilDestroyed` **en dernier** dans le pipe, sinon les flux internes créés ensuite survivent.

#### Q54. 🔴 Subjects, flux chauds et froids, et interopérabilité avec les signals {#subjects-hot-cold-interop}
**Réponse :** Un observable **froid** démarre son travail pour chaque abonné (HTTP). Un **chaud** partage une source qui tourne de toute façon (clics). Un **Subject** est à la fois observateur et observable : on y pousse des valeurs. `BehaviorSubject` retient la dernière ; `ReplaySubject` en retient plusieurs.

Les signals conviennent à l'**état** ; RxJS aux **événements dans le temps**. Reliez-les avec `toSignal` et `toObservable`.

**Exemple :**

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

**Pourquoi c'est un piège :** `toSignal` s'abonne immédiatement et demande une `initialValue` (sinon le type inclut `undefined`). Une erreur de l'observable est relancée à la lecture du signal.

### 16. Gestion d'état {#topic-state}

**Pensez-y ainsi :** l'**état**, c'est ce dont l'application se souvient. Un mot dans votre poche (un composant), un tableau dans la cuisine (un service), ou un livre de comptes où chaque changement est noté (un store).

```ts
readonly count = signal(0);
```

#### Q55. 🟢 Où doit vivre l'état ? {#where-state-lives}
**Réponse :** Au plus près de l'endroit où il est utilisé.

| État | Emplacement |
|---|---|
| Panneau ouvert/fermé | un signal dans le composant |
| Filtres et numéro de page | l'URL |
| Panier, utilisateur connecté | un service avec des signals |
| Données serveur | `httpResource` ou un service avec cache |
| Gros état partagé aux règles complexes | un store (NgRx) |

**Exemple :** le motif qui couvre la plupart des applications : signal modifiable privé, vue publique en lecture seule, méthodes pour le changer (voir `CartService` en [Q28](#services-inject)).

**Pourquoi c'est un piège :** recopier les mêmes données à plusieurs endroits. Stockez-les une fois et dérivez le reste avec `computed`.

#### Q56. 🟡 Qu'est-ce que NgRx Store, et quand vaut-il le coup ? {#ngrx-store}
**Réponse :** **NgRx** garde l'état dans un seul **store** avec une boucle à sens unique :

```text
composant → action → reducer → nouvel état → selector → composant
                  ↘ effect (HTTP) → une autre action
```

Une **action** dit ce qui s'est passé ; un **reducer** est une fonction pure qui calcule le nouvel état ; un **selector** lit une portion ; un **effect** parle au monde extérieur.

**Exemple :**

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
// composant :
private readonly store = inject(Store);
protected readonly products = this.store.selectSignal(cartFeature.selectProducts);
add(product: Product): void { this.store.dispatch(CartActions.add({ product })); }
```

Il vaut le coup quand beaucoup de fonctionnalités modifient les mêmes données et qu'il faut traçabilité et rejeu dans les DevTools.

**Pourquoi c'est un piège :** le code répétitif coûte plus qu'il ne rapporte dans une petite application.

#### Q57. 🟡 Qu'est-ce que le NgRx Signal Store ? {#ngrx-signal-store}
**Réponse :** Un store plus léger bâti sur les signals (`@ngrx/signals`) : état, valeurs dérivées et méthodes dans une seule définition, sans actions ni reducers.

**Exemple :**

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

// composant
protected readonly cart = inject(CartStore);   // cart.total()
```

**Pourquoi c'est un piège :** `patchState` exige toujours de nouveaux tableaux et objets, pas des mutations.

### 17. Styles {#topic-styling}

**Pensez-y ainsi :** chaque composant a sa propre garde-robe : ses vêtements ne finissent pas chez les voisins.

```ts
@Component({ selector: 'app-tag', template: `<span>New</span>`, styles: `span { color: red }` })
export class Tag {}
```

#### Q58. 🟢 Comment les styles d'un composant sont-ils isolés ? {#view-encapsulation}
**Réponse :** Par défaut (**encapsulation émulée**), Angular ajoute un attribut unique aux éléments du composant et à ses règles CSS : `span { }` ne touche que ce composant. `:host` vise la balise du composant. Les règles globales vont dans `styles.css`.

**Exemple :**

```css
:host { display: block; }
:host(.featured) { border: 2px solid gold; }
.title { font-weight: bold; }
```

Autres modes : `None` (global) et `ShadowDom` (l'isolation native du navigateur).

**Pourquoi c'est un piège :** on ne peut pas styler l'intérieur d'un composant enfant depuis le parent. `::ng-deep` le force mais fuit partout et est déconseillé ; utilisez des variables CSS (`--card-bg`) que l'enfant lit.

#### Q59. 🟢 Angular Material, Bootstrap ou Tailwind ? {#material-tailwind-bootstrap}
**Réponse :**

| Outil | Nature | Adapté à |
|---|---|---|
| **Angular Material** | composants prêts et accessibles | tableaux, dialogues, sélecteurs de date |
| **Angular CDK** | le comportement sans l'apparence | design systems sur mesure |
| **Bootstrap** | CSS avec grille de 12 colonnes | mises en page familières (`ng-bootstrap` pour les widgets) |
| **Tailwind CSS** | petites classes utilitaires | design sur mesure rapide |

**Exemple :**

```bash
ng add @angular/material
```

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-3">   <!-- mise en page Tailwind -->
  <button matButton="filled">Pay</button>             <!-- composant Material -->
</div>
```

Bases de mise en page : **flexbox** pour une direction, **grid** pour deux ; concevez d'abord pour les petits écrans.

**Pourquoi c'est un piège :** surcharger les classes internes d'une bibliothèque casse à la mise à jour suivante. Utilisez son système de thème.

### 18. Détection de changements et performance {#topic-performance}

**Pensez-y ainsi :** après un événement, un gardien vérifie quelles pièces repeindre. Moins il en inspecte, plus l'immeuble est rapide.

```ts
count.set(1);   // Angular sait maintenant quelle vue rafraîchir
```

#### Q60. 🟡 Qu'est-ce que la détection de changements ? `OnPush` et `Eager` ? {#change-detection-onpush}
**Réponse :** La **détection de changements** est la façon dont Angular met à jour le DOM quand les données changent.

- **`OnPush`** (par défaut depuis Angular 22) : un composant est vérifié quand une entrée change de référence, qu'un de ses événements survient, qu'un signal qu'il lit change, qu'un pipe `async` émet ou qu'il est marqué à vérifier.
- **`Eager`** (anciennement `Default`) : vérifié à chaque passe de détection.

**Exemple :**

```ts
export class Stats {
  private readonly cdr = inject(ChangeDetectorRef);
  protected label = '';                 // champ simple
  protected readonly total = signal(0); // signal : rien d'autre à faire

  constructor() {
    setTimeout(() => {
      this.total.set(5);                // la vue se met à jour
      this.label = 'done';              // seul, ce changement passerait inaperçu
      this.cdr.markForCheck();
    }, 1000);
  }
}
```

**Pourquoi c'est un piège :** muter un objet d'entrée ne change pas sa référence : un enfant `OnPush` reste périmé.

#### Q61. 🔴 Que sont Zone.js et le mode zoneless ? {#zonejs-zoneless}
**Réponse :** **Zone.js** est une bibliothèque qui modifie les fonctions du navigateur (minuteries, événements, promesses) pour qu'Angular sache qu'« il s'est passé quelque chose » et vérifie l'arbre. Le mode **zoneless** (par défaut pour les nouvelles applications depuis Angular 21) la supprime : Angular ne rafraîchit que quand on le lui dit, par les signals, les événements, le pipe `async` ou `markForCheck`. Résultat : bundle plus petit, traces d'erreurs plus claires et moins de vérifications inutiles.

**Exemple :**

```ts
// Dans une application zoneless
this.products = await loader();                 // champ simple : l'écran peut rester périmé
this.productsSignal.set(await loader());        // signal : l'écran se met à jour
```

**Pourquoi c'est un piège :** le code qui marchait « par magie » avec Zone.js (affecter un champ dans un `setTimeout`) cesse silencieusement de mettre à jour l'écran après migration.

#### Q62. 🟡 Qu'est-ce que `@defer` ? {#defer-blocks}
**Réponse :** `@defer` charge une partie du template, et son code, plus tard : quand elle devient visible, sur interaction, au repos ou sur condition.

**Exemple :**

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

**Pourquoi c'est un piège :** le composant différé doit être standalone et non utilisé ailleurs dans le même fichier, sinon il atterrit dans le bundle principal. Un placeholder d'une autre taille fait sauter la page.

#### Q63. 🟡 Comment rendre rapide une application Angular lente ? {#performance-checklist}
**Réponse :** **Mesurez d'abord** (profileur Angular DevTools, onglet Performance de Chrome, Lighthouse), puis corrigez la vraie cause :

1. Charger moins : routes différées, `@defer`, vérifier la taille du bundle et les budgets.
2. Vérifier moins : `OnPush`, signals, `computed` au lieu de méthodes dans les templates.
3. Dessiner moins : `track` par id, pagination ou **défilement virtuel** (seules les lignes visibles existent).
4. Images : `NgOptimizedImage` (`ngSrc`), avec largeur et hauteur.

**Exemple :**

```ts
@Component({
  selector: 'app-catalog',
  imports: [ScrollingModule],   // depuis @angular/cdk/scrolling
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

**Pourquoi c'est un piège :** optimiser sans mesurer corrige en général la mauvaise chose.

### 19. Rendu côté serveur et hydratation {#topic-ssr}

**Pensez-y ainsi :** au lieu d'expédier un meuble en kit que le client monte, vous le livrez monté, puis branchez les lampes.

```bash
ng new shop --ssr
```

#### Q64. 🟡 Que sont CSR, SSR, prérendu et hydratation ? {#ssr-hydration}
**Réponse :**

- **CSR** (rendu côté client) : le navigateur construit la page. Simple ; premier affichage plus lent.
- **SSR** (rendu côté serveur) : un serveur Node construit le HTML à chaque requête. Premier affichage plus rapide, meilleur référencement.
- **Prérendu (SSG)** : HTML construit une fois, au build.
- **Hydratation** : le navigateur réutilise le HTML du serveur et y attache le comportement. L'**hydratation incrémentale** (par défaut depuis Angular 22) ne réveille les parties qu'au besoin.

**Exemple :**

```ts
export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  { path: 'products/:id', renderMode: RenderMode.Server },
  { path: 'account/**', renderMode: RenderMode.Client },
];
```

**Pourquoi c'est un piège :** le SSR ajoute un serveur à exploiter et surveiller. Un back-office interne en a rarement besoin.

#### Q65. 🔴 Qu'est-ce qui casse avec le rendu côté serveur ? {#ssr-pitfalls}
**Réponse :** Le serveur n'a ni `window`, ni `document`, ni `localStorage`. Et si serveur et navigateur produisent un HTML **différent**, l'hydratation échoue.

**Exemple :**

```ts
// Mauvais : plante sur le serveur
protected theme = localStorage.getItem('theme');

// Bon : s'exécute seulement dans le navigateur, après le rendu
protected readonly theme = signal('light');
constructor() {
  afterNextRender(() => this.theme.set(localStorage.getItem('theme') ?? 'light'));
}
```

**Pourquoi c'est un piège :** `Date.now()`, `Math.random()`, les fuseaux horaires et les modifications manuelles du DOM créent des divergences.

### 20. Tests {#topic-testing}

**Pensez-y ainsi :** un détecteur de fumée. On l'installe une fois, et il prévient chaque fois que quelque chose commence à brûler.

```ts
expect(total([])).toBe(0);
```

#### Q66. 🟢 Quels tests écrire, avec quels outils ? {#testing-levels}
**Réponse :**

| Niveau | Teste | Outil |
|---|---|---|
| Unitaire | fonctions, pipes, services | **Vitest** (par défaut pour les nouveaux projets) |
| Composant | un composant et son template | `TestBed`, Angular Testing Library |
| Bout en bout | un parcours utilisateur dans un vrai navigateur | Playwright, Cypress |

Beaucoup de petits tests rapides, peu de tests de bout en bout. Les anciens projets utilisent Karma et Jasmine.

**Exemple :**

```ts
describe('StockLabelPipe', () => {
  const pipe = new StockLabelPipe();
  it('says sold out', () => expect(pipe.transform(0)).toBe('Sold out'));
  it('warns when low', () => expect(pipe.transform(2)).toBe('Only 2 left'));
});
```

**Pourquoi c'est un piège :** tester des méthodes privées lie les tests à l'implémentation. Testez ce qu'un utilisateur ou un appelant voit.

Pour garder une suite de bout en bout fiable, voir [React Q78](react-typescript.md#keep-playwright-cypress-end-end).

#### Q67. 🟡 Comment tester un composant ? {#testing-components}
**Réponse :** `TestBed` construit un petit Angular autour de lui. Fixez les entrées, attendez que la vue se stabilise, puis lisez le DOM et cliquez comme un utilisateur.

**Exemple :**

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

**Pourquoi c'est un piège :** vérifier juste après un changement, avant la mise à jour de la vue. En zoneless, préférez `await fixture.whenStable()`.

#### Q68. 🟡 Comment tester les services et les appels HTTP ? {#testing-http}
**Réponse :** Remplacez le réseau par `HttpTestingController` : vérifiez la requête, puis envoyez une fausse réponse. Remplacez les autres services par des faux via les providers.

**Exemple :**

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
  http.verify();                      // aucune requête inattendue
  expect(total).toBe(0);
});
```

**Pourquoi c'est un piège :** `provideHttpClient()` doit venir **avant** `provideHttpClientTesting()`.

### 21. Sécurité, accessibilité, internationalisation {#topic-security}

**Pensez-y ainsi :** une boutique a besoin de serrures, d'une rampe à l'entrée et de panneaux lisibles.

```html
<button type="button">Add to cart</button>
```

#### Q69. 🟡 Comment Angular protège-t-il contre le XSS ? {#xss-sanitization}
**Réponse :** Le **XSS** (cross-site scripting) est le script d'un attaquant qui tourne dans votre page. Angular **échappe** le texte interpolé et **assainit** le HTML lié avec `[innerHTML]`. Vous perdez la protection si vous appelez `bypassSecurityTrust…`, écrivez dans `nativeElement.innerHTML` ou construisez des templates à partir de saisies utilisateur.

**Exemple :**

```ts
comment = '<img src=x onerror="alert(1)">';
// {{ comment }}              affiche le texte tel quel
// [innerHTML]="comment"      garde l'image, retire onerror

this.sanitizer.bypassSecurityTrustHtml(comment);   // dangereux : jamais avec des données utilisateur
```

Ajoutez un en-tête **Content Security Policy** comme seconde barrière.

**Pourquoi c'est un piège :** « Angular empêche le XSS » n'est vrai que tant que personne ne le contourne.

#### Q70. 🔴 Comment gérer l'authentification et le CSRF ? {#auth-csrf}
**Réponse :** Flux habituel : **OAuth 2.0 / OpenID Connect** avec PKCE, réalisé par une bibliothèque éprouvée. Un jeton dans `localStorage` peut être volé par n'importe quel XSS ; un **cookie `HttpOnly`** (souvent via un **BFF**, Backend For Frontend) n'est pas lisible par script. Les cookies partant automatiquement, protégez-vous du **CSRF** (un autre site fait envoyer une requête par votre navigateur) : `SameSite` plus un jeton CSRF.

**Exemple :**

```ts
// Lit le cookie XSRF-TOKEN et le renvoie dans l'en-tête X-XSRF-TOKEN
// sur les requêtes modifiantes de même origine
provideHttpClient(withXsrfConfiguration({ cookieName: 'XSRF-TOKEN', headerName: 'X-XSRF-TOKEN' }));
```

**Pourquoi c'est un piège :** il n'y a pas de secret dans un frontend : tout le bundle est public. Plus de détails dans [Sécurité](security.md).

#### Q71. 🟢 Quelles sont les bases de l'accessibilité ? {#accessibility-basics}
**Réponse :** L'**accessibilité** (a11y) signifie utilisable par tous, y compris au clavier ou avec un lecteur d'écran. Utilisez les vrais éléments (`button`, `a`, `label`), donnez un `alt` aux images, gardez le focus visible, assurez le contraste, annoncez les erreurs. Le CDK fournit le piégeage du focus et les annonces ; **Angular Aria** fournit des motifs accessibles sans style imposé.

**Exemple :**

```html
<!-- mauvais : ni clavier, ni rôle -->
<div (click)="add()">Add</div>

<!-- bon -->
<button type="button" (click)="add()" [attr.aria-label]="'Add ' + name()">+</button>
<label for="qty">Quantity</label> <input id="qty" type="number">
<p aria-live="polite">{{ message() }}</p>
```

**Pourquoi c'est un piège :** après un changement de route, l'utilisateur d'un lecteur d'écran n'entend rien : définissez un `title` de page et déplacez le focus sur le titre.

#### Q72. 🟡 Comment traduire et localiser une application ? {#internationalisation-i18n}
**Réponse :** L'**i18n** = traduire les textes et formater dates et nombres selon le pays. `@angular/localize`, intégré, produit **un build par langue**. Des bibliothèques comme Transloco ou ngx-translate changent de langue à l'exécution.

**Exemple :**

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

**Pourquoi c'est un piège :** assembler des phrases par morceaux casse dans d'autres langues. Utilisez des substitutions et des règles de pluriel (ICU) : `{count, plural, =0 {vide} =1 {un article} other {# articles}}`.

### 22. Outillage, build et déploiement {#topic-tooling}

**Pensez-y ainsi :** vous écrivez une recette annotée ; le build produit le plat scellé et compact que les clients reçoivent.

```bash
ng build
```

#### Q73. 🟢 Que fait `ng build` ? {#build-aot}
**Réponse :** Il compile les templates **à l'avance** (**AOT** : au build, pas dans le navigateur), retire le code inutilisé (**tree-shaking**), découpe les morceaux différés, minifie et ajoute une empreinte aux noms de fichiers pour un cache long. La sortie est constituée de fichiers statiques dans `dist/`, servis par n'importe quel serveur web ou CDN.

**Exemple :**

```jsonc
// angular.json : faire échouer le build si le bundle grossit trop
"budgets": [
  { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" }
]
```

```nginx
location / { try_files $uri $uri/ /index.html; }   # routes de la SPA
```

**Pourquoi c'est un piège :** sans ce repli, rafraîchir `/products/1` renvoie `404`.

#### Q74. 🟡 Comment configurer les environnements ? {#environments-configuration}
**Réponse :** Le remplacement **au build** (fichiers `environment.ts`) grave les valeurs dans le bundle. La configuration **à l'exécution** charge un fichier JSON au démarrage : le même build tourne en test et en production.

**Exemple :**

```ts
export const APP_CONFIG = new InjectionToken<{ apiUrl: string }>('APP_CONFIG');

// main.ts
const config = await fetch('/config.json').then(r => r.json());
bootstrapApplication(App, {
  providers: [...appConfig.providers, { provide: APP_CONFIG, useValue: config }],
});
```

En développement, un **proxy** (`proxy.conf.json`) évite les erreurs CORS.

**Pourquoi c'est un piège :** les clés d'API dans `environment.ts` sont lisibles par tous.

#### Q75. 🟡 Comment mettre Angular à niveau ? {#upgrading-angular}
**Réponse :** Une version **majeure** à la fois, avec `ng update`, qui réécrit aussi du code (**schematics**). Gardez les tests au vert entre les étapes et suivez le guide de mise à jour sur angular.dev.

**Exemple :**

```bash
ng update @angular/core@21 @angular/cli@21    # depuis la 20
git commit -am "Angular 21"
ng update @angular/core@22 @angular/cli@22
ng generate @angular/core:control-flow        # modernisation facultative
ng generate @angular/core:signal-input-migration
```

**Pourquoi c'est un piège :** vérifiez les versions requises de Node et TypeScript et les bibliothèques tierces **avant** de commencer ; ce sont les blocages habituels.

### 23. Architecture et code hérité {#topic-architecture}

**Pensez-y ainsi :** organisez la boutique par rayon (chaussures, livres), pas par type d'objet (toutes les étagères ici, toutes les étiquettes là).

```text
app/products/  app/cart/  app/checkout/  app/shared/
```

#### Q76. 🟡 Comment structurer une grosse application ? {#feature-architecture}
**Réponse :** Par **fonctionnalité**, chacune chargée à la demande. Dans une fonctionnalité, séparez les composants **intelligents** (vont chercher les données, décident) des composants **de présentation** (entrées, événements). `shared` contient l'interface réutilisable ; `core` les services globaux. Les fonctionnalités n'importent pas les détails internes des autres.

**Exemple :**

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

Pour plusieurs applications, un monorepo **Nx** fait respecter les frontières.

**Pourquoi c'est un piège :** un dossier `shared` qui importe des fonctionnalités devient un sac de nœuds.

#### Q77. 🟡 `NgModule` ou standalone ? {#ngmodule-vs-standalone}
**Réponse :** Un **`NgModule`** est une boîte qui déclare quels composants vont ensemble et ce qu'ils peuvent utiliser. Il était obligatoire avant Angular 14. Les composants **standalone** importent directement ce dont ils ont besoin et sont la norme aujourd'hui.

**Exemple :**

```ts
@NgModule({
  declarations: [ProductList, ProductCard],   // non standalone
  imports: [CommonModule, HttpClientModule],
  bootstrap: [App],
})
export class AppModule {}
// Dans un tel projet, ces composants exigent  standalone: false
```

Migrez avec `ng generate @angular/core:standalone`.

**Pourquoi c'est un piège :** les deux styles coexistent : un composant standalone peut être importé dans un module.

#### Q78. 🟡 Quelle ancienne syntaxe rencontrerez-vous, et par quoi la remplacer ? {#legacy-syntax-migration}
**Réponse :**

| Ancien | Actuel |
|---|---|
| `NgModule` | standalone |
| `*ngIf`, `*ngFor`, `ngSwitch` | `@if`, `@for`, `@switch` |
| `@Input()`, `@Output()` | `input()`, `output()`, `model()` |
| `@ViewChild` | `viewChild()` |
| injection par constructeur | `inject()` |
| `@Injectable({ providedIn: 'root' })` | `@Service()` |
| `BehaviorSubject` pour l'état | `signal()` |
| `@HostListener` / `@HostBinding` | `host: {}` |
| guards et intercepteurs en classes | fonctions |
| Zone.js, stratégie `Default` | zoneless, `OnPush` |

**Exemple :**

```ts
// Avant
@Input() product!: Product;
constructor(private cart: CartService) {}

// Après
readonly product = input.required<Product>();
private readonly cart = inject(CartService);
```

**Pourquoi c'est un piège :** tout réécrire d'un coup. Migrez fonctionnalité par fonctionnalité, avec des tests.

#### Q79. 🔴 Exercice de conception : une page de recherche de produits. Comment la construire ? {#design-search-page}
**Réponse :** Demandez d'abord : combien de produits, quels filtres, besoin de référencement, hors ligne ? Puis :

- L'**URL** contient la requête, les filtres et la page : la page se partage et se rafraîchit.
- **Données** : un `httpResource` piloté par ces entrées ; il annule les requêtes périmées. Debounce de la frappe.
- **États** : chargement, vide, erreur avec réessai, résultats.
- **Composants** : page intelligente ; filtres, liste et carte de présentation.
- **Performance** : pagination serveur, route différée, images optimisées.
- **Qualité** : contrôles étiquetés, nombre de résultats annoncé, tests de composants et de bout en bout.

**Exemple :**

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

**Pourquoi c'est un piège :** sauter sur une bibliothèque d'état avant d'avoir demandé les besoins.

## 🎯 Scénarios réels {#scenarios}

Les scénarios suivent l'ordre des thèmes. Formulez votre diagnostic avant d'ouvrir chaque réponse.

### S1. Le build passe, mais la production plante sur un champ absent {#api-shape-crash}
- **Symptômes :** `TypeError: Cannot read properties of undefined` dans le suivi d'erreurs, alors que l'interface dit que le champ est toujours présent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** les types disparaissent à l'exécution. `http.get<User>()` est une affirmation non vérifiée sur la réponse ([Q9](#generics-basics)).
- **Exemple :**

  ```ts
  this.http.get<User>('/api/me').subscribe(u => u.email.toLowerCase());  // l'API a omis email
  ```

- **Résolution :** validez à la frontière (garde de type ou Zod) et déclarez le champ facultatif s'il peut l'être.
- **Prévention :** générez les types clients depuis le contrat OpenAPI et ajoutez des tests de contrat.

</details>

### S2. Un nouveau composant s'affiche comme une balise vide {#unknown-element-imports}
- **Symptômes :** le build signale `'app-product-card' is not a known element`, ou la balise reste vide.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un composant standalone doit importer ce que son template utilise.
- **Exemple :**

  ```ts
  @Component({
    selector: 'app-product-list',
    imports: [],                       // ProductCard manque
    template: `<app-product-card />`,
  })
  export class ProductList {}
  ```

- **Résolution :** ajoutez `ProductCard` aux `imports`.
- **Prévention :** ne faites pas taire l'erreur avec `CUSTOM_ELEMENTS_SCHEMA`.

</details>

### S3. `ExpressionChangedAfterItHasBeenCheckedError` {#expression-changed-after-checked}
- **Symptômes :** erreur `NG0100` en développement, souvent après l'ajout d'un enfant qui met à jour son parent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** une valeur utilisée par la vue a changé **pendant** la même passe de rendu : un hook enfant écrit dans un état parent déjà affiché.
- **Exemple :**

  ```ts
  ngAfterViewInit() {
    this.parent.title = 'Details';   // le parent a déjà affiché l'ancien titre
  }
  ```

- **Résolution :** déplacez la valeur chez son vrai propriétaire, ou dérivez-la avec `computed`. Ne masquez pas avec `setTimeout`.
- **Prévention :** faites circuler les données du parent vers l'enfant.

</details>

### S4. Les cases cochées et le texte saisi changent de ligne {#list-state-wrong-row}
- **Symptômes :** après un tri ou une suppression, une case cochée ou une valeur saisie apparaît sur un autre produit.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `track $index` identifie les lignes par leur position : les éléments du DOM et l'état des enfants restent où ils étaient.
- **Exemple :**

  ```html
  @for (line of lines(); track $index) {
    <app-cart-row [line]="line" />
  }
  ```

- **Résolution :** suivez un identifiant stable : `track line.product.id`.
- **Prévention :** relisez chaque `track $index`.

</details>

### S5. Le compteur du panier ne se met pas à jour {#signal-mutation-stale-view}
- **Symptômes :** cliquer sur « Ajouter » change les données (visible dans la console) mais le nombre à l'écran reste.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le tableau contenu dans le signal a été muté : sa référence est inchangée ([Q34](#signal-immutability-equality)).
- **Exemple :**

  ```ts
  add(line: CartLine) { this.lines().push(line); }
  ```

- **Résolution :** `this.lines.update(lines => [...lines, line]);`
- **Prévention :** exposez des signals en lecture seule et des types `ReadonlyArray`.

</details>

### S6. Le panier est vide sur la page de paiement {#two-service-instances}
- **Symptômes :** les produits ajoutés sur une page manquent sur une autre, sans rechargement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le composant liste `CartService` dans `providers` : il reçoit sa propre nouvelle instance.
- **Exemple :**

  ```ts
  @Component({ selector: 'app-checkout', providers: [CartService], template: `` })
  export class Checkout {}
  ```

- **Résolution :** retirez le provider local.
- **Prévention :** ne fournissez les services partagés qu'à la racine.

</details>

### S7. La mémoire et les requêtes augmentent à chaque navigation {#subscription-leak}
- **Symptômes :** l'application ralentit avec le temps ; un tic de minuterie déclenche plusieurs requêtes identiques.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un abonnement survit au composant. Chaque visite en ajoute un.
- **Exemple :**

  ```ts
  ngOnInit() {
    interval(5000).subscribe(() => this.refresh());
  }
  ```

- **Résolution :** `interval(5000).pipe(takeUntilDestroyed(this.destroyRef))`.
- **Prévention :** préférez `async`, `toSignal` et les resources aux `subscribe` manuels.

</details>

### S8. La page de détail affiche encore le produit précédent {#detail-page-not-refreshing}
- **Symptômes :** cliquer sur un « produit similaire » change l'URL mais pas le contenu.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le routeur réutilise le composant pour la même route : `ngOnInit` ne se réexécute pas.
- **Exemple :**

  ```ts
  ngOnInit() {
    const id = this.route.snapshot.paramMap.get('id');   // lu une seule fois
    this.load(id);
  }
  ```

- **Résolution :** réagissez au paramètre : une entrée `id` avec `httpResource`, ou `paramMap` avec `switchMap`.
- **Prévention :** testez la navigation d'un élément à un autre.

</details>

### S9. Les résultats de recherche ne correspondent pas à la saisie {#search-race-condition}
- **Symptômes :** en tapant vite, on voit parfois les résultats d'un mot précédent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** chaque frappe envoie une requête et les réponses arrivent dans le désordre.
- **Exemple :**

  ```ts
  this.query.valueChanges.subscribe(q =>
    this.api.search(q).subscribe(r => this.results.set(r)));
  ```

- **Résolution :** `debounceTime` et `switchMap`, qui annule la requête précédente.
- **Prévention :** n'imbriquez jamais de `subscribe`.

</details>

### S10. Un clic envoie plusieurs fois la même requête {#duplicate-http-requests}
- **Symptômes :** l'onglet réseau montre trois `GET /api/me` identiques.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un observable HTTP est froid : chaque pipe `async` ou `subscribe` envoie une requête.
- **Exemple :**

  ```html
  <p>{{ (user$ | async)?.name }}</p>
  <img [src]="(user$ | async)?.avatar">
  ```

- **Résolution :** abonnez-vous une seule fois (`@if (user$ | async; as user)`), utilisez `toSignal`, ou `shareReplay` dans le service.
- **Prévention :** surveillez l'onglet réseau pendant la revue.

</details>

### S11. L'écran ne se met plus à jour après le passage en zoneless {#zoneless-view-not-updating}
- **Symptômes :** les données se chargent, mais n'apparaissent qu'après un clic quelque part.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un champ simple est affecté dans un callback asynchrone ; rien ne prévient Angular.
- **Exemple :**

  ```ts
  async ngOnInit() {
    this.products = await this.api.load();
  }
  ```

- **Résolution :** stockez-le dans un signal (ou utilisez une resource).
- **Prévention :** écrivez des tests de composant qui attendent `whenStable()` au lieu de forcer la détection.

</details>

### S12. Le premier chargement prend plusieurs secondes {#large-initial-bundle}
- **Symptômes :** mauvais LCP (temps avant l'affichage du contenu principal) ; le fichier JavaScript principal pèse plusieurs mégaoctets.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** tout est chargé d'emblée. Inspectez avec `ng build --stats-json` et un analyseur de bundle.
- **Exemple :**

  ```ts
  { path: 'admin', component: AdminDashboard }   // graphiques et éditeurs dans le bundle principal
  ```

- **Résolution :** routes en lazy loading, `@defer` pour les widgets lourds, n'importez que le nécessaire.
- **Prévention :** budgets de bundle en CI.

</details>

### S13. Le rendu serveur échoue ou la page clignote {#ssr-window-hydration}
- **Symptômes :** `ReferenceError: window is not defined` sur le serveur, ou erreurs de divergence à l'hydratation.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** des API propres au navigateur sont utilisées pendant le rendu, ou la sortie diffère entre serveur et client.
- **Exemple :**

  ```ts
  protected readonly wide = window.innerWidth > 800;
  ```

- **Résolution :** lisez les valeurs du navigateur dans `afterNextRender` ; préférez les media queries CSS pour la mise en page.
- **Prévention :** exécutez le build SSR de production dans les tests de bout en bout.

</details>

### S14. Un utilisateur voit une page d'administration interdite {#guard-is-not-security}
- **Symptômes :** un utilisateur normal appelle directement une API d'administration et obtient des données.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** la protection n'existait que dans le frontend : un guard et un bouton masqué.
- **Exemple :**

  ```ts
  { path: 'admin', component: Admin, canActivate: [adminGuard] }   // interface seulement
  ```

- **Résolution :** vérifiez l'autorisation sur chaque endpoint de l'API.
- **Prévention :** ajoutez des tests serveur qui attendent `403` pour les utilisateurs normaux.

</details>

## 🎤 Quiz oral {#oral-quiz}

Dix questions réparties sur les niveaux. Répondez à chacune **à voix haute en 2–3 minutes** sans regarder : contexte → options → décision → compromis. Ouvrez ensuite la réponse et notez-vous : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège. Sous 24/30, refaites les points faibles après deux semaines.

1. [Q8. 🟡 Que sont les unions, le narrowing et les unions discriminées ?](#discriminated-unions-narrowing)
2. [Q21. 🟢 Comment les composants parent et enfant échangent-ils des données ?](#input-output-functions)
3. [Q29. 🟡 Comment fonctionne la hiérarchie des injecteurs ?](#injector-hierarchy-scopes)
4. [Q32. 🟢 Que sont `computed` et `effect` ?](#computed-effect)
5. [Q41. 🟡 Que sont les guards et les resolvers ?](#guards-resolvers)
6. [Q48. 🟡 Qu'est-ce qu'un intercepteur HTTP ?](#http-interceptors)
7. [Q52. 🟡 `switchMap`, `mergeMap`, `concatMap`, `exhaustMap` : lequel ?](#higher-order-mapping)
8. [Q61. 🔴 Que sont Zone.js et le mode zoneless ?](#zonejs-zoneless)
9. [S5. Le compteur du panier ne se met pas à jour](#signal-mutation-stale-view)
10. [S9. Les résultats de recherche ne correspondent pas à la saisie](#search-race-condition)

## 📌 Cheat-sheet {#cheat-sheet}

### TypeScript

> **Commencez ici :** les types aident à l'écriture et disparaissent à l'exécution.

- `unknown` plutôt que `any` ; validez les données externes.
- Unions de littéraux plutôt que `enum` ; unions discriminées pour les états.
- Les génériques gardent les types ; `Pick`, `Omit`, `Partial`, `Record` évitent les copies.
- `strict` activé ; `!` et `as` sont des avertissements à soi-même.

### Composants et templates

> **Commencez ici :** les entrées descendent, les événements remontent.

- Standalone : listez dans `imports` ce que le template utilise.
- `{{ }}` texte, `[ ]` propriété, `( )` événement, `[( )]` les deux.
- `@if`, `@for` (avec `track id`), `@switch`, `@defer`, `@let`.
- `input()`, `output()`, `model()`, `<ng-content>`.
- Directive = comportement sur un élément ; pipe = transformation d'affichage, pur par défaut.

### Services et signals

> **Commencez ici :** demandez avec `inject()` ; stockez une fois, dérivez le reste.

- `@Service()` = une instance ; `providers` d'un composant = une par composant.
- `signal` état, `computed` dérivé, `linkedSignal` réinitialisable, `effect` monde extérieur.
- Nouveau tableau ou objet à chaque changement.

### Routage, formulaires, HTTP

> **Commencez ici :** l'état partageable dans l'URL, le serveur vérifie tout.

- `loadComponent` pour les routes différées ; les guards ne servent qu'à l'expérience utilisateur.
- Signal Forms pour le nouveau code, Reactive Forms dans l'existant.
- Intercepteurs pour jetons et erreurs ; `httpResource` pour lire, `HttpClient` pour écrire.

### RxJS

> **Commencez ici :** rien ne se passe tant qu'on ne s'abonne pas.

- `switchMap` recherche, `concatMap` ordre, `mergeMap` parallèle, `exhaustMap` ignore.
- `async`, `toSignal`, `takeUntilDestroyed`.
- Placez `catchError` dans le flux interne.

### Performance, qualité, livraison

> **Commencez ici :** mesurez d'abord.

- `OnPush` et zoneless par défaut ; les signals disent à Angular ce qui a changé.
- Routes différées, `@defer`, `track`, défilement virtuel, budgets.
- Tests : Vitest, `TestBed`, `HttpTestingController`, quelques parcours Playwright.
- Ne contournez jamais l'assainissement avec des données utilisateur ; aucun secret dans le bundle.
- Une version majeure à la fois avec `ng update`.
