# React & TypeScript

Ce module est ordonné comme un **parcours d'apprentissage** : commencez par le haut si vous débutez, sautez à un thème si vous révisez. Chaque thème s'ouvre sur une analogie en langage simple, puis va de la question de base (🟢) au piège demandé aux seniors (🟡) et à la question experte / internes (🔴).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel, `R` = question posée en entretien réel.

## 🧭 Parcours d'étude

Suivez les thèmes dans cet ordre ; chacun s'appuie sur le précédent.

1. [La plateforme web : navigateur, HTML, HTTP](#topic-web-platform) — Q1–Q5
2. [L'essentiel de JavaScript](#topic-javascript) — Q6–Q12, R6, R8–R9
3. [JavaScript asynchrone](#topic-async) — Q13–Q15, R4–R5, R7
4. [Les bases de TypeScript](#topic-typescript) — Q16–Q23, R3
5. [Les bases de React : JSX, composants, props, listes](#topic-react-basics) — Q24–Q28, R10
6. [State et événements](#topic-state-events) — Q29–Q34, R12
7. [Formulaires](#topic-forms) — Q35–Q36, R2
8. [Effets et refs](#topic-effects) — Q37–Q43, R1
9. [Partager logique et state : hooks personnalisés, context, reducer](#topic-sharing) — Q44–Q48, R11
10. [Styles](#topic-styling) — Q49–Q51
11. [Routage](#topic-routing) — Q52
12. [Chargement de données et état serveur](#topic-data) — Q53–Q57
13. [Librairies d'état client](#topic-state-libraries) — Q58–Q59
14. [Erreurs, Suspense et React 19](#topic-errors-suspense) — Q60–Q62
15. [Rendu et performance](#topic-performance) — Q63–Q69
16. [TypeScript avancé dans React](#topic-typescript-react) — Q70–Q74
17. [Tests](#topic-testing) — Q75–Q78
18. [Accessibilité et internationalisation](#topic-a11y-i18n) — Q79–Q81
19. [Sécurité frontend](#topic-security) — Q82–Q84
20. [Outils, build et déploiement](#topic-tooling) — Q85–Q88
21. [Next.js et stratégies de rendu](#topic-nextjs) — Q89–Q92
22. [Architecture et exercices de conception](#topic-architecture) — Q93, R13–R14

Entraînez-vous ensuite avec les [scénarios réels](#scenarios), le [quiz oral](#oral-quiz) et la [cheat-sheet](#cheat-sheet).

## 📘 Thèmes essentiels (du débutant à l’expert)

### 1. La plateforme web : navigateur, HTML, HTTP {#topic-web-platform}

**Pensez-y ainsi :** le HTML, ce sont les murs d'une maison, le CSS la peinture, JavaScript l'électricité. Le navigateur est l'artisan qui lit les plans et peut recâbler pendant que vous y habitez.

```html
<button class="primary">Pay</button>   <!-- structure -->
<style>.primary { color: white; background: navy; }</style>   <!-- apparence -->
<script>document.querySelector('button').onclick = () => alert('Paid');</script>  <!-- comportement -->
```

#### Q1. 🟢 Que se passe-t-il entre la saisie d'une URL et l'affichage d'une page React ? {#url-to-rendered-page}
**Réponse :**

1. Le **DNS** transforme le nom de domaine en adresse IP.
2. Le navigateur ouvre une connexion sécurisée (**TCP + TLS**, le « S » de HTTPS) et envoie une **requête HTTP**.
3. Le serveur, ou un **CDN** (réseau de serveurs proches des utilisateurs), répond avec du HTML.
4. Le navigateur lit le HTML et construit le **DOM** (Document Object Model : la page sous forme d'arbre d'objets). Il lit le CSS et construit le **CSSOM** (les règles de style).
5. DOM + CSSOM → **layout** (position de chaque boîte) → **paint** (les pixels).
6. Le navigateur télécharge et exécute JavaScript. Dans une app React rendue côté client, le HTML est presque vide : React construit le DOM à ce moment-là.

**Exemple :**

```html
<!-- index.html d'une app React construite avec Vite -->
<body>
  <div id="root"></div>                          <!-- vide : l'utilisateur ne voit encore rien -->
  <script type="module" src="/src/main.tsx"></script>
</body>
```

```tsx
// main.tsx : React remplit la div vide
createRoot(document.getElementById('root')!).render(<App />);
```

**Pourquoi c'est un piège :** on dit « React charge la page ». C'est le navigateur qui le fait ; React ne démarre qu'après le téléchargement et l'exécution de son JavaScript. D'où l'importance de la taille du bundle, et le rendu HTML côté serveur dans certaines apps ([Q91](#spa-ssr-ssg-react-server)).

#### Q2. 🟢 Qu'est-ce que le DOM, et pourquoi React ne vous demande-t-il pas de le modifier à la main ? {#dom-declarative-vs-imperative}
**Réponse :** le DOM est l'arbre d'objets vivant que le navigateur dessine. Le JavaScript simple le modifie de façon **impérative** : « trouve cet élément, change son texte, ajoute cette classe ». React est **déclaratif** : vous décrivez à quoi l'écran doit ressembler pour les données actuelles, et React trouve les modifications du DOM à faire. Vous changez les données, l'écran suit. L'avantage : l'écran ne peut pas diverger des données parce que vous avez oublié une mise à jour.

**Exemple :**

```js
// Impératif : il faut penser à chaque endroit à mettre à jour
count++;
document.querySelector('#count').textContent = count;
document.querySelector('#badge').hidden = count === 0;
```

```tsx
// Déclaratif : décrire le résultat une fois
return (
  <>
    <span>{count}</span>
    {count > 0 && <Badge />}
  </>
);
```

**Pourquoi c'est un piège :** modifier le DOM à la main dans une app React (`element.innerHTML = ...`) est écrasé ou casse au rendu suivant. Quand vous avez vraiment besoin du DOM (focus, scroll, librairie de graphiques), utilisez une ref ([Q42](#dom-ref-focus-measure)).

#### Q3. 🟢 Que faut-il savoir sur HTTP quand on est développeur frontend ? {#http-basics-methods-status}
**Réponse :** HTTP, c'est une requête et une réponse. Une requête a une **méthode**, une URL, des **en-têtes** et parfois un corps.

| Méthode | Sens | Répétable sans risque ? |
|---|---|---|
| `GET` | lire | oui |
| `POST` | créer / faire quelque chose | non |
| `PUT` | remplacer | oui |
| `PATCH` | modifier une partie | pas garanti |
| `DELETE` | supprimer | oui |

« Répétable sans risque » se dit **idempotent** : le faire deux fois donne le même état qu'une fois. Codes de statut par famille : `2xx` succès, `3xx` redirection, `4xx` erreur du client (`400` invalide, `401` non connecté, `403` interdit, `404` introuvable, `409` conflit, `429` trop de requêtes), `5xx` erreur du serveur.

**Exemple :**

```ts
const res = await fetch('/api/orders', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ productId: 42, qty: 1 }),
});
if (res.status === 409) showMessage('This item was just sold out');
```

**Pourquoi c'est un piège :** un double clic sur « Payer » envoie deux `POST`. Désactiver le bouton aide l'utilisateur, mais seul le serveur peut garantir un seul paiement (clé d'idempotence, voir [REST API](rest-api.md)).

#### Q4. 🟡 Qu'est-ce que CORS, et pourquoi ma requête marche dans Postman mais échoue dans le navigateur ? {#cors-browser-same-origin}
**Réponse :** une **origine** est schéma + domaine + port (`https://app.example.com:443`). La **same-origin policy** du navigateur empêche une page de *lire* les réponses d'une autre origine, pour qu'un site malveillant ne lise pas vos données bancaires avec vos cookies. **CORS** est la façon dont un serveur dit « cette autre origine peut me lire », avec l'en-tête `Access-Control-Allow-Origin`. Pour les requêtes qui ne sont pas « simples » (corps JSON, en-tête personnalisé, `PUT`, `DELETE`), le navigateur envoie d'abord un **preflight** `OPTIONS` pour demander la permission. Postman n'est pas un navigateur : il n'applique rien de tout cela. La correction se fait sur le **serveur** (ou un proxy de développement), jamais dans le code React.

**Exemple :**

```ts
// vite.config.ts : en développement, le navigateur ne parle qu'à localhost:5173
export default defineConfig({
  server: { proxy: { '/api': 'http://localhost:8080' } },
});
```

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

**Pourquoi c'est un piège :** `mode: 'no-cors'` semble « corriger » l'erreur mais donne une réponse illisible. CORS n'est pas non plus de l'authentification : il protège les utilisateurs de navigateurs, pas votre API contre des scripts.

#### Q5. 🟢 Cookies, `localStorage` et `sessionStorage` : quelle différence ? {#cookies-localstorage-sessionstorage}
**Réponse :**

| | Envoyé automatiquement au serveur | Vit jusqu'à | Lisible par JavaScript |
|---|---|---|---|
| Cookie | oui, avec chaque requête concernée | sa date d'expiration | oui, sauf `HttpOnly` |
| `localStorage` | non | suppression | oui |
| `sessionStorage` | non | fermeture de l'onglet | oui |

Cookies `HttpOnly; Secure; SameSite` pour les sessions, `localStorage` pour les préférences sans enjeu (thème), `sessionStorage` pour les brouillons d'un onglet. `localStorage` ne stocke que des chaînes.

**Exemple :**

```ts
localStorage.setItem('prefs', JSON.stringify({ theme: 'dark' }));
const prefs = JSON.parse(localStorage.getItem('prefs') ?? '{}');
```

**Pourquoi c'est un piège :** tout ce que JavaScript peut lire, un JavaScript injecté peut le voler. N'y mettez pas de tokens sans peser ce risque ([Q83](#token-storage-auth-frontend)).

### 2. L'essentiel de JavaScript {#topic-javascript}

**Pensez-y ainsi :** une variable est une étiquette collée sur une boîte, pas la boîte elle-même. Deux étiquettes peuvent être sur la même boîte : un changement par l'une se voit par l'autre.

```js
const cart = { items: 1 };
const sameCart = cart;      // deuxième étiquette, même boîte
sameCart.items = 2;
console.log(cart.items);    // 2
```

#### Q6. 🟢 `var`, `let`, `const` : quelle différence, et qu'est-ce que le hoisting ? {#var-let-const-hoisting}
**Réponse :** `const` ne peut pas être **réassigné**, `let` si. Les deux n'existent que dans le bloc `{ }` où ils sont déclarés. `var` est ancien : il ignore les blocs et appartient à toute la fonction. Le **hoisting** signifie que les déclarations sont connues depuis le début de leur portée : un `var` lu trop tôt vaut `undefined` ; un `let` ou `const` lu trop tôt lève une erreur (« temporal dead zone ») ; une déclaration `function` peut être appelée avant d'apparaître. Utilisez `const` par défaut, `let` pour réassigner, jamais `var`.

**Exemple :**

```js
console.log(a); // undefined  (var est remonté, pas encore affecté)
var a = 1;

console.log(b); // ReferenceError
let b = 1;

const user = { name: 'Lina' };
user.name = 'Sam';     // permis : const protège l'étiquette, pas le contenu
user = {};             // TypeError : réassignation
```

**Pourquoi c'est un piège :** « `const` rend immuable » est faux. Pour cela, on copie au lieu de muter ([R12](#react-reset-state-avoid-mutating-state-what-happens-on-update)).

#### Q7. 🟢 Que sont la portée et les closures ? {#scope-closures}
**Réponse :** la **portée** (scope) est l'endroit où une variable est visible. Une **closure** est une fonction qui se souvient des variables qui l'entourent, même après la fin de la fonction externe. Elle est partout en React : chaque gestionnaire d'événement et chaque effet est une closure sur les valeurs d'un rendu.

**Exemple :**

```js
function makeCounter() {
  let count = 0;                 // privé : personne à l'extérieur ne peut y toucher
  return () => ++count;          // cette fonction « capture » count
}

const next = makeCounter();
next(); // 1
next(); // 2
```

**Pourquoi c'est un piège :** une closure garde les variables *auxquelles elle avait accès à sa création*. En React, chaque rendu crée de nouvelles variables, donc une ancienne fonction voit toujours les anciennes valeurs : la stale closure ([Q40](#stale-closure-useeffect-dependency-array)).

#### Q8. 🟡 Comment fonctionne `this`, et pourquoi les fonctions fléchées sont-elles différentes ? {#this-arrow-functions}
**Réponse :** dans une fonction normale, `this` dépend de **la façon dont elle est appelée** : `obj.method()` → `obj` ; appel simple → `undefined` dans les modules et en mode strict ; `new Fn()` → le nouvel objet. Une **fonction fléchée** n'a pas son propre `this` : elle prend celui de l'endroit où elle est écrite. Les composants fonction React n'utilisent pas `this` du tout, ce qui supprime toute une famille de bugs.

**Exemple :**

```js
const timer = {
  name: 'tea',
  start()  { setTimeout(function () { console.log(this?.name); }, 10); }, // pas timer : appelée par le minuteur
  start2() { setTimeout(() => console.log(this.name), 10); },             // 'tea' : la fléchée garde this
};

const { start2 } = timer;
start2(); // TypeError : this vaut undefined, la méthode a perdu son objet
```

**Pourquoi c'est un piège :** passer `obj.method` comme callback le détache. Écrivez `() => obj.method()` ou utilisez `bind`.

#### Q9. 🟢 Que sont la déstructuration, spread, rest, `?.` et `??` ? {#destructuring-spread-optional-chaining}
**Réponse :** la **déstructuration** sort des valeurs d'un objet ou d'un tableau dans des variables. Le **spread** (`...x` à droite) copie le contenu dans un nouvel objet ou tableau. Le **rest** (`...x` à gauche) rassemble ce qui reste. `?.` s'arrête et renvoie `undefined` quand quelque chose manque. `??` donne une valeur de repli seulement pour `null` ou `undefined`.

**Exemple :**

```js
const product = { id: 1, name: 'Pen', price: 0, stock: { qty: 3 } };

const { name, ...others } = product;          // name = 'Pen', others = {id, price, stock}
const cheaper = { ...product, price: 1 };     // copier, puis remplacer
const list = [...[1, 2], 3];                  // [1, 2, 3]

product.supplier?.email;                      // undefined, pas de plantage
product.price || 10;                          // 10  (faux : 0 est un vrai prix)
product.price ?? 10;                          // 0   (juste)
```

**Pourquoi c'est un piège :** le spread est une copie **superficielle**. `cheaper.stock` est le même objet que `product.stock` ; copiez chaque niveau modifié.

#### Q10. 🟢 Quelles méthodes de tableau sont indispensables au quotidien ? {#array-methods-map-filter-reduce}
**Réponse :**

| Méthode | Renvoie | Modifie l'original ? |
|---|---|---|
| `map` | un nouveau tableau, même longueur | non |
| `filter` | les éléments qui passent | non |
| `find` | le premier qui passe | non |
| `some` / `every` | `true` / `false` | non |
| `reduce` | une valeur construite à partir de tous | non |
| `toSorted`, `toReversed` | une copie triée / inversée | non |
| `push`, `splice`, `sort`, `reverse` | variable | **oui** |

En React, le state ne doit pas être modifié sur place : préférez les lignes « non ».

**Exemple :**

```js
const cart = [{ name: 'Pen', price: 2, qty: 3 }, { name: 'Bag', price: 30, qty: 1 }];

cart.map(i => i.name);                               // ['Pen', 'Bag']
cart.filter(i => i.price > 10);                      // [Bag]
cart.reduce((sum, i) => sum + i.price * i.qty, 0);   // 36
cart.toSorted((a, b) => a.price - b.price);          // nouveau tableau
```

**Pourquoi c'est un piège :** `[10, 1, 5].sort()` donne `[1, 10, 5]`, car il compare du texte. Passez toujours un comparateur pour des nombres.

#### Q11. 🟡 Que sont les prototypes et les classes en JavaScript ? {#prototypes-classes}
**Réponse :** chaque objet a un lien caché vers un autre objet, son **prototype**. Quand une propriété est absente de l'objet, JavaScript remonte cette chaîne. `class` est une écriture plus agréable : les méthodes sont stockées une fois sur le prototype et partagées par toutes les instances. En React moderne, on écrit rarement des classes ; les error boundaries sont l'exception principale ([Q60](#react-error-boundaries-catch-explicitly)).

**Exemple :**

```js
class Animal {
  #name;                                   // champ privé
  constructor(name) { this.#name = name; }
  speak() { return `${this.#name} makes a sound`; }
}
class Dog extends Animal {
  speak() { return super.speak() + ': woof'; }
}

const d = new Dog('Rex');
Object.hasOwn(d, 'speak');                 // false : elle est sur le prototype
d.speak();                                 // 'Rex makes a sound: woof'
```

**Pourquoi c'est un piège :** les classes JavaScript ressemblent à celles de Java mais sont des prototypes en dessous : les méthodes peuvent être remplacées à l'exécution, et `this` dépend toujours de l'appel ([Q8](#this-arrow-functions)).

#### Q12. 🟢 Comment fonctionnent les modules ES (`import` / `export`) ? {#es-modules-import-export}
**Réponse :** chaque fichier est un **module** avec sa propre portée. Il partage avec `export` et utilise avec `import`. Un fichier a autant d'exports **nommés** qu'il veut et au plus un export **par défaut**. `import()` (avec parenthèses) charge un module plus tard, à la demande : c'est la base du code splitting ([Q61](#suspense-enable-code-splitting)).

**Exemple :**

```ts
// money.ts
export const format = (n: number) => `${n.toFixed(2)} €`;
export default function total(items: number[]) { return items.reduce((a, b) => a + b, 0); }

// cart.ts
import total, { format } from './money';
const { jsPDF } = await import('jspdf');   // téléchargé seulement quand cette ligne s'exécute
```

**Pourquoi c'est un piège :** les fichiers « barrel » (`index.ts` qui réexporte tout) semblent propres mais peuvent entraîner tout le dossier dans votre bundle.

#### R6. 🟢 Égalité faible (`==`) ou stricte (`===`) : quelle différence, et y a-t-il un impact sur les performances ? {#loose-vs-strict-equality}
**Réponse :** `===` compare la valeur **et le type**. `==` **convertit** d'abord les types, avec des règles surprenantes. Utilisez toujours `===` ; la seule exception admise est `x == null`, qui signifie « null ou undefined ». La différence de vitesse est négligeable : choisissez pour la justesse. `Object.is` est comme `===` mais traite `NaN` égal à `NaN` et `-0` différent de `0` ; React l'utilise pour comparer le state.

**Exemple :**

```js
0 == '0';              // true
[] == false;           // true
null == undefined;     // true
0 === '0';             // false
NaN === NaN;           // false
Object.is(NaN, NaN);   // true
({}) === ({});         // false : deux objets différents
```

#### R8. 🟡 Que se passe-t-il quand on fait un clonage profond avec `JSON.parse(JSON.stringify(obj))` ? {#deep-clone-json-parse-stringify-pitfalls}
**Réponse :** cela ne marche que pour des données purement JSON. `undefined`, fonctions et symboles **disparaissent** ; une `Date` devient une chaîne ; `Map` et `Set` deviennent `{}` ; `NaN` et `Infinity` deviennent `null` ; les instances de classes perdent leurs méthodes ; les références circulaires et `BigInt` **lèvent une erreur**. Utilisez `structuredClone`, intégré (gère dates, maps, sets et cycles, mais pas les fonctions ni les prototypes). Souvent, la meilleure réponse est de ne pas cloner en profondeur : copiez seulement le chemin modifié.

**Exemple :**

```js
const src = { when: new Date(), tags: new Set(['a']), note: undefined };

JSON.parse(JSON.stringify(src)); // { when: '2026-01-01T…', tags: {} }   note a disparu
structuredClone(src);            // Date et Set préservés

const next = { ...state, user: { ...state.user, name: 'Sam' } }; // copier seulement ce qui change
```

#### R9. 🟡 Comment optimiser de gros traitements `map`/`filter`/`reduce` ? {#optimise-large-map-filter-reduce}
**Réponse :** **mesurez d'abord** : quelques milliers d'éléments comptent rarement. Ensuite : remplacez une recherche dans une boucle par une `Map` (O(n²) → O(n)) ; arrêtez-vous tôt avec `find`/`some` ; fusionnez les passes si le profilage le montre ; mémoïsez le résultat pour ne pas le recalculer à chaque rendu ; déplacez le travail très lourd dans un **Web Worker** (un thread en arrière-plan) ; et n'*affichez* pas 10 000 lignes ([Q68](#large-data-table-becomes-noticeably)).

**Exemple :**

```js
// Lent : pour chaque commande, parcourir tous les utilisateurs
orders.map(o => ({ ...o, user: users.find(u => u.id === o.userId) }));

// Rapide : construire l'index une fois
const byId = new Map(users.map(u => [u.id, u]));
orders.map(o => ({ ...o, user: byId.get(o.userId) }));
```

### 3. JavaScript asynchrone {#topic-async}

**Pensez-y ainsi :** un seul cuisinier. Pendant que les pâtes cuisent, il ne fixe pas la casserole : il coupe les oignons et revient quand le minuteur sonne.

```js
console.log('1. put water on');
setTimeout(() => console.log('3. pasta ready'), 0);
console.log('2. chop onions');
```

#### Q13. 🟢 Que sont les promesses et `async`/`await` ? {#promises-async-await}
**Réponse :** une **promesse** est une valeur qui arrivera plus tard. Elle est **en attente**, puis **tenue** (avec un résultat) ou **rejetée** (avec une erreur). `async`/`await` est une façon lisible de les utiliser : `await` met en pause cette fonction (pas toute la page) jusqu'à la résolution, et les erreurs se capturent avec `try`/`catch`.

**Exemple :**

```js
async function loadProfile(id) {
  try {
    const user = await getUser(id);
    const orders = await getOrders(user.id);   // a besoin de user : il faut attendre
    return { user, orders };
  } catch (e) {
    console.error('Loading failed', e);
    throw e;                                    // ne pas avaler les erreurs
  }
}
```

**Pourquoi c'est un piège :** oublier `await` donne la promesse au lieu de la valeur (`if (isAdmin())` est toujours vrai), et votre `try` ne capture jamais son erreur.

#### Q14. 🟡 `Promise.all`, `allSettled`, `race`, `any` : quand utiliser chacune ? {#promise-all-allsettled-race}
**Réponse :** lancez les requêtes indépendantes **ensemble** ; les attendre une par une crée une « cascade ».

| Méthode | Se termine quand | Usage |
|---|---|---|
| `all` | toutes réussissent, ou la première échoue | tout est requis |
| `allSettled` | toutes sont finies, succès ou non | widgets optionnels |
| `race` | la première est finie | un délai maximal |
| `any` | le premier succès | plusieurs miroirs |

**Exemple :**

```js
// 2 s + 2 s = 4 s
const a = await getUser();
const b = await getOrders();

// 2 s au total
const [user, orders] = await Promise.all([getUser(), getOrders()]);

const results = await Promise.allSettled([getNews(), getWeather()]);
results.filter(r => r.status === 'fulfilled').map(r => r.value);
```

**Pourquoi c'est un piège :** `array.forEach(async ...)` n'attend rien. Utilisez `for...of` (une par une) ou `await Promise.all(array.map(...))` (ensemble).

#### Q15. 🟢 Comment bien utiliser `fetch` : erreurs, annulation, délai ? {#fetch-errors-abort}
**Réponse :** `fetch` n'est rejeté que si la requête est impossible (réseau coupé, CORS, abandon). Un `404` ou `500` est une promesse **réussie** : vérifiez `res.ok`. Pour annuler, passez un `AbortSignal` : d'un `AbortController`, ou `AbortSignal.timeout(ms)`.

**Exemple :**

```ts
async function getJson(url: string, signal?: AbortSignal) {
  const res = await fetch(url, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

const controller = new AbortController();
getJson('/api/products', controller.signal);
controller.abort();                                   // la promesse est rejetée avec AbortError

getJson('/api/products', AbortSignal.timeout(5000));  // abandonner après 5 s
```

**Pourquoi c'est un piège :** sans vérifier `res.ok`, une page d'erreur est traitée comme des données et plante bien plus loin avec un message confus.

#### R4. 🟡 Expliquez l'event loop JavaScript et l'exécution des tâches asynchrones. {#js-event-loop-async-tasks}
**Réponse :** JavaScript s'exécute sur **un seul thread** avec une **pile d'appels**. Le navigateur gère minuteurs et réseau en arrière-plan et place votre callback dans une file quand c'est fini. L'**event loop** : quand la pile est vide, exécuter **toutes les microtâches** (`.then`, code après `await`), puis **une macrotâche** (`setTimeout`, clic, réseau), puis éventuellement redessiner, et recommencer.

**Exemple :**

```js
console.log('A');
setTimeout(() => console.log('B'), 0);          // macrotâche
Promise.resolve().then(() => console.log('C')); // microtâche
console.log('D');
// A D C B
```

**Pourquoi c'est un piège :** une longue boucle bloque tout : ni clics ni affichage. `setTimeout(fn, 0)` n'est pas « maintenant », et des microtâches sans fin empêchent aussi l'affichage. Découpez le travail long ou utilisez un Web Worker.

#### R5. 🟢 Debounce et throttle : quelle différence et quand les utiliser ? {#debounce-vs-throttle}
**Réponse :** **debounce** : attendre que les événements **s'arrêtent** pendant N ms, puis exécuter une fois (champ de recherche). **Throttle** : exécuter **au plus une fois** toutes les N ms tant que les événements arrivent (scroll, mouvement de souris). Debounce quand seule la valeur finale compte ; throttle pour des mises à jour régulières.

**Exemple :**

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

En React, une fonction debouncée doit rester la même entre les rendus : appliquez plutôt le debounce à la **valeur** avec un hook ([R13](#design-reusable-form-dropdown-debounce-hook)).

#### R7. 🟡 Comment déboguer du code asynchrone complexe, et comment écrire un émetteur d'événements ? {#debug-async-code-custom-event-emitter}
**Réponse :** **débogage :** utilisez `async`/`await` pour des piles lisibles ; placez des points d'arrêt et « pause on exceptions » ; loggez un identifiant de requête pour suivre un flux ; cherchez un `await` manquant, un `forEach` avec `async`, des réponses dans le désordre ; regardez l'onglet Network. Un **émetteur d'événements** permet à des parties du programme de s'abonner à des événements nommés.

**Exemple :**

```js
class Emitter {
  #h = new Map();
  on(e, fn) {
    if (!this.#h.has(e)) this.#h.set(e, new Set());
    this.#h.get(e).add(fn);
    return () => this.off(e, fn);                    // renvoie « unsubscribe »
  }
  off(e, fn)     { this.#h.get(e)?.delete(fn); }
  once(e, fn)    { const off = this.on(e, (...a) => { off(); fn(...a); }); return off; }
  emit(e, ...a)  { [...(this.#h.get(e) ?? [])].forEach(fn => fn(...a)); } // copie : on peut se désabonner sans risque
}
```

### 4. Les bases de TypeScript {#topic-typescript}

**Pensez-y ainsi :** les types sont des étiquettes sur les bocaux de cuisine. Elles vous empêchent de mettre du sel dans le bocal de sucre *pendant que vous cuisinez*. Personne ne les vérifie quand le gâteau est servi : les types disparaissent à l'exécution.

```ts
let sugarGrams: number = 100;
sugarGrams = 'a lot';   // erreur dans l'éditeur, avant toute exécution
```

#### Q16. 🟢 Qu'est-ce que TypeScript, et quels sont les types de base ? {#typescript-basic-types-inference}
**Réponse :** TypeScript est JavaScript plus des **types**, vérifiés avant l'exécution puis supprimés. Types de base : `string`, `number`, `boolean`, `null`, `undefined`, tableaux (`string[]`), tuples (`[string, number]`) et objets. Souvent, on ne les écrit pas : TypeScript les **infère** à partir de la valeur. Typez les paramètres de fonctions et les contrats publics, laissez l'inférence faire le reste.

**Exemple :**

```ts
let city = 'Paris';                         // inféré : string
const roles: string[] = [];
const point: [number, number] = [48.8, 2.3];

function total(price: number, qty = 1): number {
  return price * qty;
}
total('3');                                 // erreur : string n'est pas number
```

**Pourquoi c'est un piège :** les types ne donnent **aucune protection à l'exécution**. Les données d'une API peuvent être n'importe quoi ([S1](#app-crashes-production-runtime-type), le scénario).

#### Q17. 🟢 Comment typer des objets et des fonctions ? {#typing-objects-functions}
**Réponse :** décrivez la forme d'un objet avec `type` ou `interface`. `?` marque une propriété optionnelle, `readonly` interdit la réassignation. Un type de fonction liste paramètres et retour. TypeScript utilise le **typage structurel** : tout objet ayant la bonne forme est accepté, quel que soit son nom.

**Exemple :**

```ts
type Product = {
  readonly id: number;
  name: string;
  description?: string;                      // string | undefined
};

type Formatter = (p: Product) => string;
const label: Formatter = p => `${p.name} (#${p.id})`;

const fromApi = { id: 1, name: 'Pen', color: 'blue' };
label(fromApi);                              // OK : il a au moins id et name
```

**Pourquoi c'est un piège :** avec le typage structurel, `UserId` et `OrderId`, tous deux `string`, peuvent être intervertis sans erreur.

#### Q18. 🟢 Que sont les unions et le narrowing ? {#unions-narrowing}
**Réponse :** une **union** (`A | B`) signifie « l'un de ceux-ci ». Avant d'utiliser quelque chose de propre à `A`, on **affine** (narrowing) : on vérifie lequel on a avec `typeof`, `in`, `===`, `instanceof` ou `Array.isArray`. TypeScript suit vos `if`.

**Exemple :**

```ts
type Status = 'idle' | 'loading' | 'error';       // seulement ces trois mots

function format(id: string | number) {
  if (typeof id === 'number') return id.toFixed(0); // ici : number
  return id.toUpperCase();                          // ici : string
}

type Card = { last4: string };
type Paypal = { email: string };
const show = (m: Card | Paypal) => ('email' in m ? m.email : `**** ${m.last4}`);
```

**Pourquoi c'est un piège :** `value!` (assertion non null) et `value as X` font taire le compilateur sans rien vérifier. Affinez plutôt.

#### Q19. 🟢 Que sont les génériques ? {#generics-basics}
**Réponse :** un **générique** est un type avec une case à remplir plus tard, écrite `<T>`. Il garde le lien entre entrée et sortie : « le type qui entre est celui qui sort ». Sans lui, on utiliserait `any` et on perdrait l'information. `extends` limite ce que `T` peut être.

**Exemple :**

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
first([1, 2]);        // number | undefined
first(['a']);         // string | undefined

function byId<T extends { id: number }>(items: T[], id: number) {
  return items.find(i => i.id === id);   // T a forcément un id
}
```

**Pourquoi c'est un piège :** un `<T>` utilisé une seule fois (`parse<T>(s: string): T`) ne vérifie rien : c'est un `as T` déguisé.

#### Q20. 🟡 Quels types utilitaires faut-il connaître ? {#utility-types-partial-pick-omit}
**Réponse :** des aides intégrées qui dérivent un nouveau type d'un type existant, pour ne pas recopier les champs.

| Utilitaire | Résultat |
|---|---|
| `Partial<T>` / `Required<T>` | tous les champs optionnels / requis |
| `Pick<T, K>` / `Omit<T, K>` | garder / retirer des champs |
| `Record<K, V>` | objet à clés `K` et valeurs `V` |
| `Readonly<T>` | pas de réassignation |
| `ReturnType<F>`, `Awaited<P>` | retour d'une fonction / valeur d'une promesse |

**Exemple :**

```ts
type User = { id: string; name: string; password: string };

type PublicUser = Omit<User, 'password'>;
type UserPatch  = Partial<Pick<User, 'name' | 'password'>>;
type ByCountry  = Record<'fr' | 'tn', PublicUser[]>;
type Loaded     = Awaited<ReturnType<typeof getUser>>;
```

**Pourquoi c'est un piège :** `Omit` ne change que le **type**. L'objet contient toujours le mot de passe à l'exécution : c'est au serveur de ne pas l'envoyer.

#### Q21. 🟢 TypeScript `interface` ou `type` : quelle différence pratique, et quand choisir l'un ou l'autre ? {#typescript-interface-type-practical-pick}
**Réponse :** pour la forme d'un objet, ils font presque pareil. Différences : une `interface` peut être déclarée deux fois et **fusionne** (utile pour étendre les types d'une librairie) et utilise `extends` ; `type` peut aussi nommer des unions, tuples, intersections (`A & B`) et types mappés ou conditionnels. Règle courante : `interface` pour les contrats d'objets destinés à être étendus, `type` pour le reste. La cohérence compte plus que le choix.

**Exemple :**

```ts
interface User { id: string }
interface Admin extends User { role: 'admin' }
interface Window { appVersion: string }          // fusionne avec le Window global

type Status = 'idle' | 'loading' | 'error';      // seul type sait le faire
type Audited = User & { updatedAt: Date };
```

#### R3. 🟢 `type` ou `interface` en TypeScript. {#type-interface-typescript}
**Réponse :** la version courte à dire à voix haute : les deux décrivent des formes ; `interface` s'étend et fusionne ; `type` fait aussi les unions et compositions. Réponse complète : [Q21](#typescript-interface-type-practical-pick).

#### Q22. 🟢 Pourquoi `unknown` est-il considéré plus sûr que `any` en TypeScript ? {#unknown-considered-safer-any-typescript}
**Réponse :** `any` **désactive** la vérification : tout est permis, même l'absurde. `unknown` accepte n'importe quelle valeur mais ne permet de **rien** en faire avant d'avoir vérifié ce que c'est. Utilisez `unknown` pour les données que vous ne contrôlez pas : JSON analysé, réponse d'API, erreur d'un `catch`.

**Exemple :**

```ts
function shout(x: any)      { return x.toUpperCase(); }   // compile, plante avec un nombre
function safeShout(x: unknown) {
  if (typeof x === 'string') return x.toUpperCase();      // la vérification est obligatoire
  return '';
}

try { pay(); }
catch (e) {                                               // e est unknown en mode strict
  const message = e instanceof Error ? e.message : 'Unknown error';
}
```

**Pourquoi c'est un piège :** `any` se propage en silence : un seul `any` venu de `JSON.parse` rend non vérifié tout ce qui en dérive.

#### Q23. 🟡 Quelles options de `tsconfig` comptent ? {#tsconfig-strict-options}
**Réponse :** `tsconfig.json` configure le compilateur. La clé est `strict: true`, qui inclut `strictNullChecks` (il faut gérer `null`/`undefined`) et `noImplicitAny`. Aussi utiles : `noUncheckedIndexedAccess` (`array[0]` peut valoir `undefined`), `jsx: "react-jsx"`, et `paths` pour les alias d'import. Vite retire les types **sans les vérifier** : lancez `tsc --noEmit` en CI.

**Exemple :**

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

**Pourquoi c'est un piège :** « l'app tourne, donc les types sont bons ». Sans vérification des types en CI, les erreurs de types arrivent en production.

### 5. Les bases de React : JSX, composants, props, listes {#topic-react-basics}

**Pensez-y ainsi :** les composants sont des briques LEGO. On construit de petites briques (un bouton, un prix), on les assemble en plus grandes (une fiche produit) et on les réutilise partout. Les props sont les options choisies quand on prend une brique.

```tsx
const Price = ({ value }: { value: number }) => <strong>{value} €</strong>;
const Card = () => <article><h2>Pen</h2><Price value={2} /></article>;
```

#### Q24. 🟢 Qu'est-ce qu'un composant, et comment les composants se composent-ils avec `children` ? {#component-composition-children}
**Réponse :** un **composant** est une fonction qui reçoit des **props** et renvoie ce qu'il faut afficher. Son nom commence par une majuscule. On construit les écrans en plaçant des composants les uns dans les autres. La prop spéciale `children` est ce que vous écrivez entre les balises ouvrante et fermante : le composant devient un cadre pour n'importe quel contenu. React préfère cette **composition** à l'héritage.

**Exemple :**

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

**Pourquoi c'est un piège :** ne déclarez jamais un composant *à l'intérieur* d'un autre ([S4](#every-keystroke-form-field-loses), le scénario).

#### Q25. 🟢 Qu'est-ce que JSX, et vers quoi compile-t-il réellement ? {#jsx-compile}
**Réponse :** **JSX** est une syntaxe proche du HTML dans JavaScript. Un outil de build transforme chaque balise en appel de fonction qui renvoie un **objet simple** décrivant ce que vous voulez (type et props). Ce n'est pas un nœud DOM ; React les crée plus tard. D'où les règles : `{ }` contient n'importe quelle expression JavaScript ; on écrit `className` et `htmlFor` ; on renvoie une seule racine (ou un fragment `<>…</>`) ; une balise en minuscule est un élément HTML, en majuscule c'est votre composant.

**Exemple :**

```jsx
// ce que vous écrivez
const el = <Button color="blue">Save</Button>;

// ce qui est généré (React 17+)
import { jsx as _jsx } from 'react/jsx-runtime';
const el2 = _jsx(Button, { color: 'blue', children: 'Save' });

// le résultat : { type: Button, props: { color: 'blue', children: 'Save' }, key: null }
```

**Pourquoi c'est un piège :** `if` et `for` sont des instructions, elles ne vont pas dans `{ }` : utilisez `? :`, `&&` ou `map`.

#### Q26. 🟢 Comment faire un rendu conditionnel ? {#conditional-rendering}
**Réponse :** avec du JavaScript ordinaire : un `return` anticipé, le ternaire `cond ? a : b`, ou `cond && a`. `null`, `undefined` et les booléens n'affichent rien. Retirer un élément détruit aussi son state ; pour seulement le cacher, utilisez CSS ou `<Activity>` ([Q43](#activity-useeffectevent)).

**Exemple :**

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

**Pourquoi c'est un piège :** `{count && <Badge />}` affiche un `0` quand `count` vaut 0, car `0` est une valeur que React affiche. Écrivez `count > 0 && …`.

#### Q27. 🟢 Quelle différence entre props et state, et pourquoi les données ne descendent-elles que dans un sens ? {#props-state-data-flow-down}
**Réponse :** les **props** sont ce qu'un composant *reçoit* de son parent : en lecture seule. Le **state** est ce qu'un composant *possède* et peut changer ; le changer redessine le composant. Les données **descendent** (parent → enfant) par les props. Pour répondre, l'enfant appelle une fonction fournie par le parent. Ainsi, pour chaque valeur à l'écran, on trouve l'unique composant qui la possède.

**Exemple :**

```tsx
function Parent() {
  const [count, setCount] = useState(0);               // possédé par Parent
  return <Child count={count} onAdd={() => setCount(c => c + 1)} />;
}

function Child({ count, onAdd }: { count: number; onAdd: () => void }) {
  // count++;                                          // ne jamais modifier les props
  return <button onClick={onAdd}>{count}</button>;     // les données descendent, l'événement remonte
}
```

**Pourquoi c'est un piège :** copier une prop dans le state crée deux versions de la vérité ([Q41](#copying-prop-local-state-via)).

#### Q28. 🟢 Pourquoi React re-rend-il, et comment les keys affectent-elles la réconciliation d'une liste ? {#react-re-render-keys-affect}
**Réponse :** un **rendu**, c'est React qui appelle votre composant pour obtenir la nouvelle description. Il a lieu quand le state du composant change, qu'un contexte lu change, ou que son **parent re-rend** (même à props égales). React compare ensuite la nouvelle description avec l'ancienne (**réconciliation**) et ne modifie dans le DOM que ce qui diffère. Dans une liste, la **`key`** dit à React quel élément est lequel d'un rendu à l'autre. Utilisez un identifiant stable issu de vos données.

**Exemple :**

```jsx
{items.map((item, index) => <Row key={index} item={item} />)}   // fragile : la position n'est pas l'identité
{items.map(item => <Row key={item.id} item={item} />)}          // stable
```

**Pourquoi c'est un piège :** les keys par index semblent correctes jusqu'à ce qu'on supprime ou réordonne : le texte saisi en ligne 1 apparaît alors en ligne 2.

#### R10. 🟡 Quelle différence entre un node, un element et un component React, et à quoi servent les Fragments, les Portals et `forwardRef` ? {#react-node-element-component-fragments-portals-forwardref}
**Réponse :**

- **Component** : une fonction qui renvoie de l'UI (`Button`).
- **Element** : l'objet décrivant une utilisation (`<Button />`).
- **Node** : tout ce que React peut afficher : element, chaîne, nombre, `null`, tableau.
- **Fragment** (`<>…</>`) : grouper sans balise DOM en plus ; `<Fragment key={…}>` dans les listes.
- **Portal** (`createPortal`) : afficher ailleurs dans le DOM (une modale dans `body`), tout en gardant contexte et événements comme sur place.
- **`forwardRef`** : permet au parent d'atteindre le nœud DOM d'un enfant. Depuis React 19, `ref` est une prop normale : inutile dans le nouveau code.

**Exemple :**

```tsx
function Modal({ children }: { children: React.ReactNode }) {
  return createPortal(<div role="dialog">{children}</div>, document.body);
}

// React 19 : ref est une simple prop
function TextInput({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}
```

### 6. State et événements {#topic-state-events}

**Pensez-y ainsi :** le state est un tableau blanc. On ne repeint pas la pièce : on écrit une nouvelle valeur et React photographie à nouveau le tableau. Chaque photo (rendu) montre les valeurs de cet instant.

```tsx
const [likes, setLikes] = useState(0);
return <button onClick={() => setLikes(likes + 1)}>{likes}</button>;
```

#### Q29. 🟢 Que sont les hooks, et quel problème ont-ils résolu par rapport aux composants classe ? {#hooks-problem-solve-class-components}
**Réponse :** les **hooks** sont des fonctions commençant par `use` qui donnent à un composant fonction une mémoire (`useState`), des effets (`useEffect`) et plus. Avant, il fallait des classes, où une même fonctionnalité (s'abonner puis se désabonner) était éclatée entre plusieurs méthodes de cycle de vie. Avec les hooks, le code lié reste ensemble, et on peut le déplacer dans un **hook personnalisé** réutilisable.

**Exemple :**

```tsx
// Classe : une préoccupation à deux endroits
componentDidMount()    { chat.subscribe(this.props.id, this.onMsg); }
componentWillUnmount() { chat.unsubscribe(this.props.id, this.onMsg); }

// Hooks : regroupé et réutilisable
function useChat(id: string, onMsg: (m: string) => void) {
  useEffect(() => {
    chat.subscribe(id, onMsg);
    return () => chat.unsubscribe(id, onMsg);
  }, [id, onMsg]);
}
```

#### Q30. 🟢 Comment fonctionnent les événements en React ? {#events-handling}
**Réponse :** passez une fonction à `onClick`, `onChange`, `onSubmit`… React lui donne un objet événement qui se comporte comme celui du navigateur. Passez la fonction, ne l'appelez pas. `event.preventDefault()` empêche l'action par défaut (un formulaire qui recharge la page) ; `event.stopPropagation()` empêche l'événement de **remonter** (bubbling) vers les parents. En interne, React écoute une fois à la racine et distribue.

**Exemple :**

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

**Pourquoi c'est un piège :** `onClick={remove(id)}` s'exécute pendant le rendu, pas au clic. Écrivez `onClick={() => remove(id)}`.

#### Q31. 🟡 Quand le state est-il mis à jour, et qu'est-ce que le batching ? {#state-updates-batching-functional}
**Réponse :** `setX` ne change pas la variable que vous avez déjà. Il demande à React de **re-rendre** avec la nouvelle valeur. Pendant un rendu, la valeur est un **instantané** figé. React **regroupe** (batching) plusieurs mises à jour faites ensemble en un seul rendu. Quand la valeur suivante dépend de la précédente, passez une fonction : `setX(prev => …)`.

**Exemple :**

```tsx
function onClick() {             // count vaut 0
  setCount(count + 1);
  setCount(count + 1);
  console.log(count);            // 0 : toujours l'ancien instantané
}                                // résultat : 1

function onClickFixed() {
  setCount(c => c + 1);
  setCount(c => c + 1);
}                                // résultat : 2
```

**Pourquoi c'est un piège :** lire le state juste après l'avoir modifié, pour l'envoyer au serveur, envoie l'ancienne valeur. Calculez la nouvelle valeur dans une variable et utilisez-la.

#### R12. 🟡 Comment réinitialiser le state d'un composant, pourquoi ne jamais le muter, et que se passe-t-il dans React à sa mise à jour ? {#react-reset-state-avoid-mutating-state-what-happens-on-update}
**Réponse :** **réinitialiser :** changez la `key` du composant ; React jette l'ancien et en crée un nouveau. **Ne jamais muter :** React compare avec `Object.is` ; si vous faites un `push` dans le même tableau, c'est « la même valeur » et rien ne se redessine forcément. Créez un nouvel objet ou tableau. **Ce qui se passe :** `setState` planifie un rendu → React appelle le composant → compare l'ancien et le nouvel arbre → **commit** dans le DOM → layout effects → affichage → `useEffect`.

**Exemple :**

```tsx
setTodos([...todos, todo]);                                  // ajouter
setTodos(todos.filter(t => t.id !== id));                    // retirer
setTodos(todos.map(t => t.id === id ? { ...t, done: true } : t)); // en modifier un
setForm({ ...form, address: { ...form.address, city } });    // imbriqué : copier chaque niveau

<ProfileForm key={userId} />                                 // nouvel utilisateur = formulaire neuf
```

Pour un state très imbriqué, la librairie `immer` permet d'écrire des mutations sur un brouillon.

#### Q32. 🟡 Quelles sont les règles des hooks, et pourquoi un hook ne peut-il pas être appelé conditionnellement ? {#rules-hooks-hook-called-conditionally}
**Réponse :** appelez les hooks seulement au **niveau supérieur** d'un composant ou d'un hook personnalisé : jamais dans un `if`, une boucle, une fonction imbriquée ou après un `return` anticipé. React ne connaît pas les hooks par leur nom mais par leur **ordre** : « le 1er state, le 2e state ». Si une condition en saute un, tous les suivants reçoivent les mauvaises données. (`use` est l'exception : [Q62](#react-19-actions-useactionstate-useoptimistic).)

**Exemple :**

```jsx
function Profile({ showBio }) {
  if (showBio) {
    const [bio, setBio] = useState('');   // faux : l'ordre dépend maintenant d'une prop
  }
  const [name, setName] = useState('');   // tantôt 1er, tantôt 2e
}
// Correction : toujours déclarer, et mettre la condition dans le JSX
```

**Pourquoi c'est un piège :** cela peut marcher jusqu'au jour où la condition change pendant que la page est ouverte. Activez la règle lint `react-hooks/rules-of-hooks`.

#### Q33. 🟢 `useState` ou `useRef` : quand utiliser chacun ? {#usestate-useref-each}
**Réponse :** changer un **state** redessine l'écran : pour ce que l'utilisateur voit. Une **ref** (`useRef`) est une boîte `{ current }` qui survit aux rendus et dont la modification ne redessine **rien** : pour un identifiant de minuteur, un nœud DOM, ou une valeur utile seulement dans les gestionnaires.

**Exemple :**

```tsx
function Stopwatch() {
  const [elapsed, setElapsed] = useState(0);                 // affiché → state
  const timer = useRef<number | undefined>(undefined);       // pas affiché → ref
  const [running, setRunning] = useState(false);

  function toggle() {
    if (running) clearInterval(timer.current);
    else timer.current = window.setInterval(() => setElapsed(e => e + 1), 1000);
    setRunning(!running);
  }
  return <button onClick={toggle}>{elapsed}s</button>;
}
```

**Pourquoi c'est un piège :** afficher `ref.current` donne un affichage périmé, car rien ne se redessine.

#### Q34. 🟡 Qu'est-ce que le « prop drilling », et comment choisir entre remonter le state et le colocaliser ? {#prop-drilling-decide-lifting-state}
**Réponse :** **colocaliser** : gardez le state dans le composant le plus bas qui en a besoin. **Remonter** au parent commun le plus proche seulement quand deux composants doivent le partager. Le **prop drilling** consiste à faire traverser une valeur à des couches qui ne s'en servent pas. Avant d'ajouter une librairie, essayez la **composition** (passer l'élément tout prêt en `children`), puis Context ([Q47](#performance-pitfall-react-context-become)).

**Exemple :**

```jsx
// Drilling : Layout et Sidebar ne font que transmettre `user`
<Layout user={user} />  →  <Sidebar user={user} />  →  <Avatar user={user} />

// Composition : ils n'ont pas besoin de connaître `user`
<Layout sidebar={<Sidebar><Avatar user={user} /></Sidebar>} />
```

**Pourquoi c'est un piège :** tout remonter « au cas où » re-rend toute l'app et couple des composants sans rapport.

### 7. Formulaires {#topic-forms}

**Pensez-y ainsi :** un input contrôlé est une dictée (React écrit chaque lettre) ; un input non contrôlé est un formulaire papier (on le lit quand l'utilisateur le remet).

```tsx
<input value={name} onChange={e => setName(e.target.value)} />  // contrôlé
<input name="name" defaultValue="" />                           // non contrôlé
```

#### Q35. 🟢 Quelle différence entre un input contrôlé et non contrôlé ? {#controlled-uncontrolled-form-input}
**Réponse :** **contrôlé** : la valeur vit dans le state React (`value` + `onChange`). On peut valider ou formater pendant la saisie ; chaque frappe re-rend. **Non contrôlé** : la valeur vit dans le DOM ; on la lit à l'envoi avec `FormData` ou une ref. Commencez en non contrôlé pour les formulaires simples ; contrôlez les champs dont vous avez besoin pendant la saisie.

**Exemple :**

```tsx
// Contrôlé
const [email, setEmail] = useState('');
<input type="email" value={email} onChange={e => setEmail(e.target.value)} />

// Non contrôlé : lu une fois
<form onSubmit={e => {
  e.preventDefault();
  const data = new FormData(e.currentTarget);
  login(String(data.get('email')));
}}>
  <label>Email <input type="email" name="email" required /></label>
  <button>Sign in</button>
</form>
```

**Pourquoi c'est un piège :** `value={user?.name}` démarre à `undefined` (non contrôlé) puis devient une chaîne : React avertit. Utilisez `value={user?.name ?? ''}`. Un `value` sans `onChange` donne un champ impossible à remplir.

#### R2. 🟢 Composants contrôlés ou non contrôlés. {#controlled-uncontrolled-components}
**Réponse :** à dire à voix haute : contrôlé = le state React fait foi, validation facile, plus de rendus ; non contrôlé = le DOM garde la valeur, moins coûteux pour les gros formulaires (React Hook Form fonctionne ainsi). Réponse complète : [Q35](#controlled-uncontrolled-form-input).

#### Q36. 🟡 Comment construire un grand formulaire en React sans problèmes de rendus ni de validation ? {#build-large-form-react-re}
**Réponse :** utilisez **React Hook Form** : les inputs restent non contrôlés, la saisie ne re-rend pas tout le formulaire. Écrivez les règles une fois sous forme de **schéma** (Zod) : vous obtenez la vérification à l'exécution et le type TypeScript. Affichez les erreurs à la perte de focus ou à l'envoi. Replacez les erreurs `400` du serveur sur les bons champs. Le serveur doit revalider : c'est la seule vérification fiable.

**Exemple :**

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

**Pourquoi c'est un piège :** un seul objet `useState` pour cinquante champs passe en démo et rame en production. Une validation seulement côté client est contournée par un appel direct à l'API. Les Actions de React 19 couvrent les formulaires simples ([Q62](#react-19-actions-useactionstate-useoptimistic)).

### 8. Effets et refs {#topic-effects}

**Pensez-y ainsi :** le rendu, c'est dessiner un tableau ; un **effet**, c'est brancher quelque chose une fois le tableau accroché (une socket, un minuteur). Tout ce que vous branchez, vous devez le débrancher.

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);   // brancher
  return () => clearInterval(id);       // débrancher
}, []);
```

#### Q37. 🟢 Quel est le cycle de vie d'un composant, et comment `useEffect` l'exprime-t-il ? {#component-lifecycle-mount-update-unmount}
**Réponse :** un composant est **monté** (apparaît), **mis à jour** (re-rendu) et **démonté** (disparaît). Avec les hooks, pensez « garder ceci synchronisé » plutôt que méthodes de cycle de vie. Le **tableau de dépendances** dit quand resynchroniser :

| Écrit | L'effet s'exécute |
|---|---|
| `useEffect(fn)` | après chaque rendu |
| `useEffect(fn, [])` | après le montage seulement |
| `useEffect(fn, [a, b])` | après le montage et quand `a` ou `b` changent |

Le **nettoyage** renvoyé s'exécute avant l'exécution suivante et au démontage. En développement, **StrictMode** monte, démonte et remonte pour révéler les nettoyages manquants.

**Exemple :**

```tsx
useEffect(() => {
  const room = chat.join(roomId);   // s'exécute pour roomId = 'a'
  return () => room.leave();        // quitte 'a' avant de rejoindre 'b'
}, [roomId]);
```

**Pourquoi c'est un piège :** les dépendances ne sont pas une liste que vous choisissez : c'est chaque prop, state ou valeur locale lue par l'effet.

#### Q38. 🟢 Quand la logique va-t-elle dans un gestionnaire d'événement, et quand dans `useEffect` ? {#logic-belong-event-handler-useeffect}
**Réponse :** demandez **pourquoi** le code s'exécute. L'utilisateur a fait quelque chose → **gestionnaire d'événement**. Le composant est à l'écran et doit rester synchronisé avec l'extérieur de React (serveur, socket, minuteur, API du navigateur) → **effet**. La valeur se calcule à partir des props ou du state → **calculez-la** pendant le rendu : ni state ni effet.

**Exemple :**

```tsx
function Cart({ items }: { items: Item[] }) {
  const total = items.reduce((s, i) => s + i.price, 0);  // calculé

  const order = () => api.post('/orders', items);        // action de l'utilisateur

  useEffect(() => {                                      // monde extérieur
    const ws = new WebSocket('wss://example.com/stock');
    return () => ws.close();
  }, []);

  return <button onClick={order}>Pay {total} €</button>;
}
```

**Pourquoi c'est un piège :** « quand `submitted` devient vrai, envoyer le formulaire » dans un effet ajoute un rendu, cache la cause et peut envoyer deux fois.

#### Q39. 🟢 Pourquoi `useEffect` a-t-il besoin d'une fonction de nettoyage, et que se passe-t-il si on l'omet pour un abonnement ? {#useeffect-need-cleanup-function-happens}
**Réponse :** un effet peut s'exécuter plusieurs fois, et le composant disparaîtra un jour. La fonction qu'il renvoie défait ce qu'il a fait. Sans elle, chaque exécution **ajoute** un minuteur ou un écouteur, et ils continuent tous après la disparition du composant : messages en double, mémoire et batterie gaspillées.

**Exemple :**

```jsx
useEffect(() => {
  const onResize = () => setWidth(window.innerWidth);
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}, []);
```

**Pourquoi c'est un piège :** démonter un composant n'arrête rien tout seul. Minuteurs, écouteurs et abonnements appartiennent au navigateur, pas à React.

#### Q40. 🟡 Qu'est-ce qu'une stale closure dans `useEffect`, et quel est le lien avec le tableau de dépendances ? {#stale-closure-useeffect-dependency-array}
**Réponse :** chaque rendu a ses propres variables. La fonction d'un effet voit les variables du rendu qui l'a **créée** ([Q7](#scope-closures)). Si une valeur manque dans les dépendances, l'effet n'est pas recréé et continue de lire l'ancienne. Correction : listez ce que vous lisez, ou supprimez le besoin de le lire (`setCount(c => c + 1)`).

**Exemple :**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => console.log(count), 1000); // toujours 0
    return () => clearInterval(id);
  }, []);                                                   // correction : [count]

  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

**Pourquoi c'est un piège :** faire taire l'avertissement `exhaustive-deps` transforme un avertissement visible en bug de timing invisible.

#### Q41. 🟡 Pourquoi copier une prop dans un state local via `useEffect` est-il un anti-pattern ? {#copying-prop-local-state-via}
**Réponse :** cela crée **deux sources de vérité**. L'écran s'affiche d'abord avec l'ancienne copie, puis l'effet la met à jour, puis nouveau rendu. Et si l'utilisateur modifiait la copie, une nouvelle prop **écrase** sa saisie. Pour seulement afficher, utilisez la prop. Pour un brouillon modifiable, initialisez le state depuis la prop et donnez une `key` au composant.

**Exemple :**

```jsx
// Anti-pattern
const [name, setName] = useState(user.name);
useEffect(() => { setName(user.name); }, [user.name]);

// Affichage seul
const title = user.name.toUpperCase();

// Brouillon modifiable : nouvel utilisateur = nouveau formulaire
<EditUser key={user.id} user={user} />
function EditUser({ user }) {
  const [name, setName] = useState(user.name);
  /* ... */
}
```

#### Q42. 🟢 Comment utiliser une ref pour atteindre un élément du DOM ? {#dom-ref-focus-measure}
**Réponse :** créez une ref et placez-la sur un élément : une fois le DOM mis à jour, `ref.current` est ce nœud. Pour le focus, le scroll, les mesures, la lecture média ou une librairie non React. Lisez-la dans les gestionnaires et les effets, **pas pendant le rendu**. `useImperativeHandle` permet d'exposer une petite API (`{ open() }`) au lieu du nœud entier ; à utiliser rarement.

**Exemple :**

```tsx
function SearchBox() {
  const input = useRef<HTMLInputElement>(null);

  useEffect(() => { input.current?.focus(); }, []);

  return <input ref={input} type="search" aria-label="Search" />;
}
```

**Pourquoi c'est un piège :** modifier via la ref ce que React contrôle (texte, enfants) casse le rendu suivant.

#### R1. 🟡 `useEffect` ou `useLayoutEffect`. {#useeffect-uselayouteffect}
**Réponse :** `useEffect` s'exécute en général **après l'affichage** par le navigateur : il ne retarde pas l'écran ; c'est le choix par défaut. `useLayoutEffect` s'exécute après la mise à jour du DOM mais **avant l'affichage** : uniquement pour mesurer et ajuster la mise en page et éviter un saut visible. Il bloque l'affichage : qu'il reste court.

**Exemple :**

```tsx
useLayoutEffect(() => {
  const { height } = tooltip.current!.getBoundingClientRect();
  setPlacement(height > spaceAbove ? 'below' : 'above');   // pas de scintillement
}, [spaceAbove]);
```

#### Q43. 🔴 Que sont `<Activity>` et `useEffectEvent` ? {#activity-useeffectevent}
**Réponse :** deux ajouts de React 19.2. `<Activity mode="hidden">` **cache** une partie de l'UI en conservant son state et son DOM, et arrête ses effets jusqu'à ce qu'elle réapparaisse (idéal pour des onglets). `useEffectEvent` crée une fonction qu'un effet peut appeler pour lire les **dernières** valeurs sans redémarrer quand elles changent.

**Exemple :**

```tsx
<Activity mode={tab === 'search' ? 'visible' : 'hidden'}>
  <SearchPanel />   {/* la recherche saisie survit au changement d'onglet */}
</Activity>

function Chat({ roomId, theme }: Props) {
  const onConnected = useEffectEvent(() => toast('Connected', theme)); // toujours le dernier thème

  useEffect(() => {
    const c = connect(roomId);
    c.on('open', onConnected);
    return () => c.close();
  }, [roomId]);                  // changer de thème ne reconnecte pas
}
```

**Pourquoi c'est un piège :** n'appelez un effect event que depuis des effets, ne le mettez jamais dans les dépendances, et ne l'utilisez pas juste pour faire taire le linter.

### 9. Partager logique et state : hooks personnalisés, context, reducer {#topic-sharing}

**Pensez-y ainsi :** un hook personnalisé est une **recette** (chaque cuisinier fait son propre plat) ; un contexte est une **station de radio** (tous ceux qui l'écoutent entendent la même chose).

```tsx
const online = useOnline();           // recette : logique réutilisable
const theme = useContext(ThemeContext); // radio : valeur partagée
```

#### Q44. 🟢 Comment écrire un hook personnalisé ? {#custom-hooks}
**Réponse :** un **hook personnalisé** est une fonction dont le nom commence par `use` et qui appelle d'autres hooks. Il partage de la **logique**, pas des données : deux composants qui l'appellent ont deux states séparés. Extrayez-en un quand deux composants répètent le même state + effet, ou quand un composant mélange trop de préoccupations.

**Exemple :**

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

**Pourquoi c'est un piège :** attendre que deux appels partagent une valeur. Pour cela, utilisez un contexte ou un store.

#### Q45. 🟢 Comment fonctionne Context ? {#context-api-basics}
**Réponse :** Context transmet une valeur à tout composant sous un **provider**, sans props intermédiaires. Trois étapes : le créer, le fournir, le lire avec `useContext`. Bon pour le thème, la langue, l'utilisateur courant. En React 19, on écrit directement `<ThemeContext value={…}>`.

**Exemple :**

```tsx
const ThemeContext = createContext<'light' | 'dark'>('light');   // défaut

function App() {
  return (
    <ThemeContext value="dark">
      <Page />            {/* aucune prop theme */}
    </ThemeContext>
  );
}

function Button() {
  const theme = useContext(ThemeContext);    // 'dark'
  return <button className={theme}>OK</button>;
}
```

**Pourquoi c'est un piège :** le contexte est un moyen de livraison, pas un gestionnaire de state. Et chaque lecteur re-rend quand la valeur change.

#### Q46. 🟢 Quand `useReducer` est-il plus adapté que `useState` ? {#usereducer-fit-better-usestate}
**Réponse :** un **reducer** est une fonction `(state, action) => nouveauState`. On **dispatch** une action qui dit ce qui s'est passé ; le reducer décide ce qui change. Utile quand plusieurs valeurs changent ensemble, quand l'état suivant a une vraie logique, ou quand plusieurs endroits déclenchent les mêmes transitions. Il est pur, donc facile à tester. Pour un booléen, `useState` suffit.

**Exemple :**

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

**Pourquoi c'est un piège :** muter `state` dans le reducer (`state.items.push`) n'affiche rien.

#### Q47. 🟡 Quel est le piège de performance de React Context, et quand devient-il un vrai problème ? {#performance-pitfall-react-context-become}
**Réponse :** quand la valeur fournie change, **tous** les composants qui lisent ce contexte re-rendent, même s'ils n'utilisent qu'un champ inchangé. Cela coûte quand la valeur change souvent et a beaucoup de lecteurs. Un objet inline `value={{ user, theme }}` est nouveau à chaque rendu, ce qui aggrave les choses. Corrections : découper en petits contextes, mémoïser la valeur (`useMemo` ou React Compiler), ou utiliser un store avec sélecteurs ([Q59](#decide-context-usereducer-dedicated-state)).

**Exemple :**

```tsx
// Nouvel objet à chaque rendu → tous les lecteurs re-rendent
<AppContext value={{ user, theme }}>

// Mieux : des valeurs séparées et stables
<UserContext value={user}>
  <ThemeContext value={theme}>
    <App />
  </ThemeContext>
</UserContext>
```

**Pourquoi c'est un piège :** « le contexte est lent » est trop simple. Il convient très bien aux valeurs qui changent rarement.

#### R11. 🟡 Que sont les higher-order components, les render props, le pattern Flux, et les composants de présentation ou conteneurs ? {#react-hoc-flux-presentational-container}
**Réponse :**

- **HOC** : une fonction qui prend un composant et en renvoie un enrichi (`withAuth(Page)`).
- **Render prop** : un composant appelle une fonction que vous lui donnez pour décider quoi afficher.
- **Flux** : les données circulent dans un sens : action → reducer → store → vue. Redux et `useReducer` le suivent.
- **Présentation / conteneur** : un composant ne fait que dessiner, un autre charge et détient le state.

Aujourd'hui, les **hooks personnalisés** remplacent la plupart des HOC, render props et conteneurs.

**Exemple :**

```tsx
const withAuth = <P extends object>(Page: React.ComponentType<P>) => (props: P) =>
  useUser() ? <Page {...props} /> : <Login />;             // HOC

<List items={users} renderItem={u => <b>{u.name}</b>} />   // render prop

const user = useUser();                                     // la façon moderne
```

#### Q48. 🔴 À quoi sert `useSyncExternalStore` ? {#usesyncexternalstore}
**Réponse :** il abonne un composant à des données qui vivent **hors de React** (API du navigateur, store tiers) d'une façon cohérente pendant le rendu concurrent. On lui donne une fonction `subscribe` et une fonction `getSnapshot`. Les librairies de store l'utilisent en interne ; on l'écrit rarement dans le code applicatif.

**Exemple :**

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
    () => navigator.onLine,   // sur le client
    () => true,               // sur le serveur
  );
}
```

**Pourquoi c'est un piège :** `getSnapshot` doit renvoyer la même valeur tant que rien n'a changé. Renvoyer un nouvel objet à chaque fois boucle à l'infini.

### 10. Styles {#topic-styling}

**Pensez-y ainsi :** chaque élément est un colis : le contenu, le papier bulle (`padding`), le carton (`border`), et l'espace jusqu'au colis suivant (`margin`).

```css
.card { padding: 16px; border: 1px solid #ddd; margin: 8px; }
```

#### Q49. 🟢 Que sont le box model, la spécificité et la cascade ? {#css-box-model-specificity}
**Réponse :** le **box model**, c'est contenu + padding + border + margin. Avec `box-sizing: border-box`, `width` inclut padding et border, ce à quoi on s'attend. Quand deux règles visent le même élément, la plus **spécifique** gagne (style inline > `#id` > `.class` > `balise`) ; à égalité, la dernière gagne. C'est la **cascade**.

**Exemple :**

```css
*, *::before, *::after { box-sizing: border-box; }

p        { color: black; }
.warning { color: orange; }   /* bat p */
#total   { color: red; }      /* bat .warning */
```

**Pourquoi c'est un piège :** `!important` gagne aujourd'hui et déclenche une guerre demain. Baissez plutôt la spécificité de l'autre règle.

#### Q50. 🟢 Flexbox ou Grid, et comment rendre une page responsive ? {#flexbox-grid-responsive}
**Réponse :** **Flexbox** dispose les éléments dans **une direction** (ligne ou colonne) : barres d'outils, centrage. **Grid** organise **lignes et colonnes** ensemble : mises en page, galeries. **Responsive** signifie qui s'adapte à l'écran : concevez d'abord pour mobile, puis ajoutez des règles `@media (min-width: …)` ; utilisez des unités relatives (`rem`, `%`, `fr`).

**Exemple :**

```css
.toolbar { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }

.gallery {                       /* autant de colonnes que possible, sans media query */
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr));
  gap: 1rem;
}

.layout { display: grid; }
@media (min-width: 768px) { .layout { grid-template-columns: 240px 1fr; } }
```

**Pourquoi c'est un piège :** oublier `<meta name="viewport" content="width=device-width, initial-scale=1">` fait afficher aux téléphones une page de bureau minuscule.

#### Q51. 🟡 Comment choisir une approche de style en React ? {#styling-approaches-css-modules-tailwind}
**Réponse :**

| Approche | Atout | Attention |
|---|---|---|
| CSS simple | rien à installer | les noms globaux se percutent |
| **CSS Modules** | noms de classes locaux au fichier | plus de fichiers |
| **Tailwind** (classes utilitaires) | rapide, échelle de design cohérente | longues listes de classes |
| **CSS-in-JS** (styled-components) | styles selon les props | coût à l'exécution, gênant avec les Server Components |
| Librairie de composants (MUI, shadcn/ui) | pièces prêtes et accessibles | limites de personnalisation |

Choisissez-en une par projet. Gardez couleurs et espacements en **design tokens** (variables CSS).

**Exemple :**

```tsx
// Button.module.css → .primary { background: var(--color-brand); }
import styles from './Button.module.css';
<button className={styles.primary}>Pay</button>

// Tailwind
<button className="rounded bg-blue-700 px-4 py-2 text-white">Pay</button>

// style inline : seulement pour les valeurs calculées à l'exécution
<div style={{ width: `${progress}%` }} />
```

**Pourquoi c'est un piège :** construire des classes Tailwind dynamiquement (`` `bg-${color}-500` ``) ne marche pas : l'outil ne voit que les noms de classes complets.

### 11. Routage {#topic-routing}

**Pensez-y ainsi :** l'URL est l'adresse d'une pièce de votre app. Donnez l'adresse à un ami : il doit arriver dans la même pièce.

```tsx
<Route path="/orders/:id" element={<OrderPage />} />
```

#### Q52. 🟢 Comment fonctionne le routage côté client dans une SPA React, et que mettre dans l'URL ? {#client-side-routing-react-spa}
**Réponse :** une **SPA** (single-page application) charge une seule page HTML. Un **routeur** (React Router, TanStack Router) lit l'URL et affiche le composant correspondant, via l'API History, sans rechargement. Les **routes imbriquées** partagent un layout via `<Outlet />`. Les **loaders** chargent les données avant le rendu. Mettez dans l'URL ce qui doit être **mis en favori, partagé ou restauré avec Retour** : identifiants, filtres, tri, page. Le serveur doit répondre `index.html` aux chemins inconnus, sinon un rafraîchissement donne un 404.

**Exemple :**

```tsx
const router = createBrowserRouter([
  { path: '/', element: <AppLayout />, children: [        // layout avec <Outlet />
    { path: 'orders', element: <OrdersPage />, loader: ordersLoader },
    { path: 'orders/:id', element: <OrderDetail /> },
    { path: '*', element: <NotFound /> },
  ]},
]);

const { id } = useParams();                        // /orders/42 → '42'
const [params, setParams] = useSearchParams();     // ?status=PAID&page=2
setParams({ status: 'PAID', page: '1' });
```

**Pourquoi c'est un piège :** une « route protégée » ne fait que cacher un écran. L'API doit quand même vérifier les droits : n'importe qui peut l'appeler.

### 12. Chargement de données et état serveur {#topic-data}

**Pensez-y ainsi :** les données du serveur sont la **photocopie** d'un document conservé ailleurs. Votre copie vieillit ; vous devez décider quand en redemander une fraîche.

```tsx
const { data, isPending } = useQuery({ queryKey: ['orders'], queryFn: getOrders });
```

#### Q53. 🟢 Comment charger des données dans un composant, avec états de chargement et d'erreur ? {#fetch-data-in-component}
**Réponse :** à la main : un effet qui fait le fetch, du state pour le résultat et l'erreur, la vérification `res.ok`, et un `AbortController` pour annuler quand l'entrée change ou que le composant disparaît. Dans une vraie app, utilisez une librairie (React Query, SWR) ou le loader du framework : ils ajoutent cache, déduplication et nouvelles tentatives.

**Exemple :**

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

**Pourquoi c'est un piège :** sans annulation, une réponse lente pour l'ancien identifiant arrive en dernier et écrase la bonne.

#### Q54. 🟢 Qu'apporte React Query (TanStack Query), et comment fonctionnent les mutations ? {#react-query-basics-mutations}
**Réponse :** il traite les données serveur comme un **cache**. `useQuery` lit : il donne `data`, `isPending`, `error`, partage une seule requête entre composants et recharge quand les données sont périmées. `useMutation` écrit (créer, modifier, supprimer). Après une écriture, on demande au cache de recharger avec `invalidateQueries`.

**Exemple :**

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

**Pourquoi c'est un piège :** copier `data` dans un `useState` le fige : votre copie ne se rafraîchit jamais.

#### Q55. 🟡 Comment fonctionnent les query keys de React Query, et pourquoi sont-elles une source classique de données périmées ou fausses ? {#query-keys-react-query-tanstack}
**Réponse :** la **query key** est le nom d'une entrée de cache. Même clé = mêmes données, une seule requête. Donc **chaque entrée du fetch doit être dans la clé** ; sinon la page 2 affiche la page 1. `staleTime` = durée pendant laquelle la donnée est considérée fraîche (0 par défaut). `gcTime` = durée de conservation d'une donnée inutilisée (5 minutes par défaut). Structurez les clés du général au précis, pour en invalider plusieurs d'un coup.

**Exemple :**

```tsx
// Faux : tous les filtres partagent une entrée
useQuery({ queryKey: ['orders'], queryFn: () => api.orders({ status, page }) });

// Correct
const orderKeys = {
  all: ['orders'] as const,
  list: (status: string, page: number) => ['orders', 'list', { status, page }] as const,
};
useQuery({ queryKey: orderKeys.list(status, page), queryFn: () => api.orders({ status, page }), staleTime: 30_000 });

qc.invalidateQueries({ queryKey: orderKeys.all });   // toutes les requêtes de commandes
```

**Pourquoi c'est un piège :** une mauvaise clé ne lève aucune erreur : elle affiche des données plausibles d'une autre requête, seulement pour certains parcours. La règle lint `@tanstack/eslint-plugin-query` le détecte.

#### Q56. 🟡 Comment pousser des données en direct vers une app React : polling, SSE ou WebSocket ? {#websocket-sse-polling}
**Réponse :**

- **Polling** : redemander toutes les N secondes. Le plus simple ; un peu de retard et de gaspillage.
- **SSE** (Server-Sent Events) : une longue réponse HTTP, serveur → client, qui se reconnecte seule. Notifications, progression.
- **WebSocket** : connexion permanente dans les deux sens. Chat, collaboration.

Dans tous les cas, ouvrez dans un effet, fermez dans le nettoyage, et à la reconnexion rechargez ce qui a été manqué.

**Exemple :**

```tsx
useQuery({ queryKey: ['job', id], queryFn: () => getJob(id), refetchInterval: 5000 }); // polling

useEffect(() => {
  const events = new EventSource('/api/notifications');                               // SSE
  events.onmessage = () => qc.invalidateQueries({ queryKey: ['notifications'] });
  return () => events.close();
}, [qc]);
```

**Pourquoi c'est un piège :** supposer que la connexion ne tombe jamais. Les téléphones changent de réseau sans arrêt.

#### Q57. 🔴 Concevez une couche d'accès aux données typée avec des génériques TypeScript, avec une vraie gestion d'erreurs. {#design-typed-api-client-data}
**Réponse :** une seule fonction fait les requêtes pour tout le monde. Elle vérifie `res.ok`, puis **valide le JSON avec un schéma** (Zod) : les types TypeScript seuls ne prouvent rien sur la réponse d'un serveur. Elle renvoie une **union discriminée** ([Q72](#prefer-discriminated-union-several-boolean)) pour que l'appelant traite chaque échec. Chaque endpoint tient ensuite en une ligne.

**Exemple :**

```ts
type Result<T> =
  | { status: 'ok'; data: T }
  | { status: 'http-error'; code: number }
  | { status: 'invalid' }
  | { status: 'network-error' };

async function api<T>(url: string, schema: z.ZodType<T>, init?: RequestInit): Promise<Result<T>> {
  try {
    const res = await fetch(url, init);                       // rejeté seulement en cas d'échec réseau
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

Avec React Query, faites un `throw` en cas d'échec dans `queryFn`, pour que les nouvelles tentatives et `error` fonctionnent.

**Pourquoi c'est un piège :** `const user = (await res.json()) as User` a l'air typé et ne vérifie rien.

### 13. Librairies d'état client {#topic-state-libraries}

**Pensez-y ainsi :** les props, c'est passer un mot à son voisin ; un store, c'est un panneau d'affichage dans le hall que tout le monde peut lire, chacun ne surveillant que sa ligne.

```tsx
const count = useCart(s => s.items.length);
```

#### Q58. 🟢 À quoi ressemblent Redux Toolkit et Zustand ? {#redux-toolkit-zustand-basics}
**Réponse :** les deux gardent le state dans un **store** hors des composants ; un composant lit une tranche avec un **sélecteur** et ne re-rend que si elle change. **Redux Toolkit** (le Redux moderne) a des slices, des actions et d'excellents devtools : bon pour les grandes équipes. **Zustand** est un petit store à base de hooks avec peu de code.

**Exemple :**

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
    added: (state, action: PayloadAction<Item>) => { state.items.push(action.payload); }, // Immer : sans danger
  },
});
const count = useSelector((s: RootState) => s.cart.items.length);
dispatch(cartSlice.actions.added(item));
```

**Pourquoi c'est un piège :** un sélecteur qui construit un nouveau tableau ou objet à chaque fois (`s => s.items.filter(…)`) re-rend à chaque changement.

#### Q59. 🟡 Comment choisir entre Context + `useReducer` et une librairie dédiée (Redux, Zustand, React Query) ? {#decide-context-usereducer-dedicated-state}
**Réponse :** demandez d'abord **de quel type de state** il s'agit.

| State | Outil |
|---|---|
| Utilisé par un seul composant | `useState` |
| Partagé par des voisins | le remonter |
| Vient du serveur | React Query / SWR / loader du framework |
| Doit survivre à un lien ou un rafraîchissement | l'URL |
| Change rarement, lu partout (thème, utilisateur) | Context |
| Côté client, volumineux, change souvent | Zustand ou Redux |

**Exemple :**

```tsx
const { data: orders } = useQuery({ queryKey: ['orders'], queryFn: getOrders }); // serveur
const [cart, dispatch] = useReducer(cartReducer, initialCart);                    // petit state client
const count = useCart(s => s.items.length);                                       // state partagé très sollicité
```

**Pourquoi c'est un piège :** mettre les données serveur dans un store global oblige à réécrire à la main cache, rechargement et erreurs. Nommez la contrainte qui motive le choix, pas votre librairie préférée.

### 14. Erreurs, Suspense et React 19 {#topic-errors-suspense}

**Pensez-y ainsi :** les boundaries sont des portes coupe-feu. `Suspense` est le panneau « veuillez patienter » ; une error boundary empêche l'incendie d'une pièce de brûler tout l'immeuble.

```tsx
<ErrorBoundary><Suspense fallback={<Spinner />}><Reviews /></Suspense></ErrorBoundary>
```

#### Q60. 🟡 Qu'attrapent réellement les error boundaries React, et qu'est-ce qui leur échappe ? {#react-error-boundaries-catch-explicitly}
**Réponse :** une **error boundary** affiche un repli au lieu de faire planter toute l'app quand quelque chose **en dessous lève une erreur pendant le rendu**, dans une méthode de cycle de vie ou un constructeur. Elle n'attrape **pas** : les gestionnaires d'événements, le code asynchrone (`setTimeout`, promesses), le rendu côté serveur, ni ses propres erreurs. Ce doit être un composant classe (ou utilisez le paquet `react-error-boundary`).

**Exemple :**

```jsx
class ErrorBoundary extends React.Component {
  state = { failed: false };
  static getDerivedStateFromError() { return { failed: true }; }
  componentDidCatch(error) { reportError(error); }          // envoyer au monitoring
  render() { return this.state.failed ? <p>Something went wrong</p> : this.props.children; }
}

<button onClick={() => { throw new Error('boom'); }} />     // NON attrapé : utiliser try/catch
```

**Pourquoi c'est un piège :** une seule boundary autour de l'app n'est pas un filet pour tout. Placez-en une autour de chaque zone indépendante, et gérez vous-même les erreurs des gestionnaires.

#### Q61. 🟢 Qu'est-ce que `Suspense`, et comment permet-il le code splitting ? {#suspense-enable-code-splitting}
**Réponse :** `Suspense` affiche un repli tant que quelque chose en dessous n'est **pas prêt**. Avec `React.lazy`, le code d'un composant est placé dans un fichier séparé (**chunk**) téléchargé seulement à sa première apparition : le premier chargement s'allège. Les frameworks et librairies utilisent aussi Suspense pour les données.

**Exemple :**

```tsx
const Editor = lazy(() => import('./Editor'));     // chunk séparé

function Page() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Edit</button>
      {open && (
        <Suspense fallback={<Spinner />}>
          <Editor />                                  {/* téléchargé maintenant */}
        </Suspense>
      )}
    </>
  );
}
```

**Pourquoi c'est un piège :** `Suspense` seul ne découpe rien, et il ne **voit pas** un `fetch` fait dans un effet. Déclarez `lazy` hors du composant.

#### Q62. 🔴 Que changent les Actions de React 19, `useActionState`, `useOptimistic` et `use`, et où sont les pièges ? {#react-19-actions-useactionstate-useoptimistic}
**Réponse :** ils intègrent « envoi → attente → erreur → mise à jour » à React.

- **Action** : une fonction async donnée à `<form action={…}>` ou `startTransition` ; React suit son exécution.
- `useActionState(fn, initial)` → `[state, action, isPending]`.
- `useFormStatus()` : un enfant du formulaire lit « est-ce en cours ? ».
- `useOptimistic` : afficher tout de suite le résultat attendu ; retour au state réel à la fin de l'action.
- `use(promesse ou contexte)` : la lire pendant le rendu ; suspend tant que la promesse est en attente, et peut être appelé dans un `if`.

**Exemple :**

```tsx
function AddTodo({ todos, addTodo }: { todos: Todo[]; addTodo: (t: string) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic(todos,
    (current, title: string) => [...current, { id: 'temp', title }]);

  async function action(formData: FormData) {
    const title = String(formData.get('title'));
    addOptimistic(title);       // visible tout de suite
    await addTodo(title);       // attendre avec await, sinon l'élément disparaît aussitôt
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

// use() : la promesse doit être stable (créée par un parent, un framework ou un cache)
const user = use(userPromise);     // bon
const bad = use(fetch('/me'));     // nouvelle promesse à chaque rendu : ne finit jamais
```

**Pourquoi c'est un piège :** garder vos anciens drapeaux `isLoading` à côté crée deux vérités. Une valeur optimiste est une **supposition** : le serveur peut la refuser.

### 15. Rendu et performance {#topic-performance}

**Pensez-y ainsi :** un re-rendu, c'est relire une recette, pas recuisiner. Lire ne coûte pas cher ; inquiétez-vous seulement si la recette est énorme ou relue des centaines de fois par seconde.

```tsx
const visible = useMemo(() => bigList.filter(matches), [bigList, matches]);
```

#### Q63. 🟡 Que se passe-t-il pendant le render et le commit, et qu'est-ce que le virtual DOM ? {#render-commit-virtual-dom}
**Réponse :** **render** : React appelle les composants et construit un arbre d'objets (souvent appelé **virtual DOM**). **Diff** : il le compare au précédent ; un type d'élément différent remplace tout le sous-arbre, le même type est mis à jour ; les keys associent les éléments de liste. **Commit** : il applique les changements au vrai DOM. En interne (**Fiber**), le rendu est découpé en petites unités interruptibles. Le rendu doit donc être **pur** : mêmes entrées, même sortie, aucun effet de bord.

**Exemple :**

```tsx
// Impur : modifie quelque chose à l'extérieur pendant le rendu
let nextId = 0;
function Row() { return <li id={`row-${nextId++}`} />; }   // différent à chaque rendu

// Pur
function Row2() { const id = useId(); return <li id={id} />; }
```

**Pourquoi c'est un piège :** « un re-rendu reconstruit le DOM » est faux. Si rien ne diffère, le DOM n'est pas touché.

#### Q64. 🟡 Quand `React.memo` aide-t-il, et pourquoi ne fait-il parfois rien, en silence ? {#react-memo-help-sometimes-silently}
**Réponse :** `memo(Component)` saute un re-rendu si chaque prop est la même que la fois précédente (comparaison à un niveau, par référence). Il aide un composant lent dont les props changent rarement. Il ne sert à rien si le parent crée un **nouvel** objet, tableau ou fonction à chaque rendu : une nouvelle référence est « différente ». Stabilisez aussi ces props.

**Exemple :**

```jsx
const Row = memo(function Row({ id, onSelect }) { /* ... */ });

// inutile : une nouvelle fonction à chaque fois
<Row id={1} onSelect={() => select(1)} />

// fonctionne : fonction stable
const onSelect = useCallback(id => select(id), []);
<Row id={1} onSelect={onSelect} />
```

**Pourquoi c'est un piège :** ajouter `memo` donne l'impression d'optimiser. Vérifiez dans le Profiler que les rendus s'arrêtent vraiment.

#### Q65. 🟡 Que résolvent `useMemo` et `useCallback`, et quel est leur mauvais usage courant ? {#problem-usememo-usecallback-each-solve}
**Réponse :** `useMemo` mémorise une **valeur** calculée ; `useCallback` mémorise une **fonction**. Les deux ne recalculent que si les dépendances changent. Pour un travail vraiment coûteux, ou pour garder une référence stable pour `memo` ou les dépendances d'un autre hook. Le mauvais usage : tout envelopper — plus de code, plus de mémoire, aucun gain.

**Exemple :**

```jsx
const sorted = useMemo(() => heavySort(rows), [rows]);     // coûteux : justifié
const save = useCallback(() => api.save(id), [id]);        // passé à un enfant memo

const label = useMemo(() => `${first} ${last}`, [first, last]);  // inutile
```

**Pourquoi c'est un piège :** une mémoïsation avec un objet inline dans ses dépendances recalcule à chaque fois.

#### Q66. 🔴 Qu'est-ce que le React Compiler ? {#react-compiler}
**Réponse :** un outil de build (stable depuis la version 1.0) qui **ajoute la mémoïsation pour vous** : il analyse les composants et met en cache valeurs et éléments. Vous écrivez du code simple et avez bien moins besoin de `useMemo`, `useCallback` et `memo`. Il s'appuie sur les règles de React (rendu pur, règles des hooks) ; il ignore les composants qu'il ne peut pas prouver sûrs.

**Exemple :**

```bash
npm install -D babel-plugin-react-compiler
```

```tsx
// Écrit sans memo : le compilateur met en cache ce qu'il peut
function List({ items, query }: Props) {
  const visible = items.filter(i => i.name.includes(query));
  return visible.map(i => <Row key={i.id} item={i} />);
}
```

**Pourquoi c'est un piège :** il ne corrige ni les effets lents, ni les listes DOM énormes, ni les cascades réseau. Et muter pendant le rendu casse ses hypothèses.

#### Q67. 🔴 Quel problème résolvent `startTransition` et le rendu concurrent ? {#problem-starttransition-concurrent-rendering-solve}
**Réponse :** une mise à jour lourde peut figer la saisie. Le **rendu concurrent** permet à React d'**interrompre** un rendu pour traiter l'urgent. `startTransition` marque une mise à jour comme non urgente. `useDeferredValue` fait de même pour une valeur reçue : l'écran montre l'ancien résultat pendant que le nouveau se prépare.

**Exemple :**

```tsx
function Search() {
  const [query, setQuery] = useState('');
  const deferred = useDeferredValue(query);      // prend du retard quand c'est chargé

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />  {/* urgent */}
      <SlowResults query={deferred} />           {/* mémoïsé, donc peut être sauté */}
    </>
  );
}

// ou : const [isPending, startTransition] = useTransition();
// startTransition(() => setTab('reports'));
```

**Pourquoi c'est un piège :** ne mettez jamais le state de l'input lui-même dans une transition. Les transitions changent la priorité, elles n'accélèrent pas le travail, et ne sont pas un debounce.

#### Q68. 🔴 Un grand tableau de données devient saccadé au scroll ou au filtrage. Comment diagnostiquer et corriger ? {#large-data-table-becomes-noticeably}
**Réponse :**

1. **Mesurer** avec le Profiler de React DevTools : quoi re-rend, combien de temps, pourquoi.
2. Trop de nœuds DOM ? **Virtualiser** : ne dessiner que les lignes visibles (TanStack Virtual, react-window). Souvent le plus gros gain.
3. Chaque ligne re-rend à chaque frappe ? Vérifier les props instables, descendre le state, utiliser `memo` ou le compilateur.
4. Tri ou filtrage à chaque rendu ? Mémoïser, ou le faire sur le serveur avec pagination.
5. Saisie encore lente ? `useDeferredValue`.

**Exemple :**

```tsx
function Table({ rows }: { rows: Item[] }) {
  const parent = useRef<HTMLDivElement>(null);
  const virtual = useVirtualizer({
    count: rows.length, getScrollElement: () => parent.current, estimateSize: () => 36,
  });
  return (
    <div ref={parent} style={{ height: 600, overflow: 'auto' }}>
      <div style={{ height: virtual.getTotalSize(), position: 'relative' }}>
        {virtual.getVirtualItems().map(v => (       // environ 20 lignes, pas 10 000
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

**Pourquoi c'est un piège :** saupoudrer des `memo` sans mesurer. La virtualisation casse aussi la recherche « dans la page » du navigateur : pensez à l'accessibilité.

#### Q69. 🔴 Comment mesurer et améliorer la performance frontend en production ? {#measure-improve-frontend-performance-production}
**Réponse :** mesurez les **vrais utilisateurs** avec les **Core Web Vitals** (librairie `web-vitals`), au 75e percentile :

| Métrique | Question | Bon | Corrections typiques |
|---|---|---|---|
| **LCP** | quand le contenu principal est-il visible ? | < 2,5 s | serveur plus rapide, images plus légères et préchargées, moins de JS/CSS bloquant |
| **INP** | à quelle vitesse réagissent clics et saisie ? | < 200 ms | découper les longues tâches, transitions, virtualisation |
| **CLS** | la page saute-t-elle ? | < 0,1 | largeur/hauteur des images, espace réservé, polices stables |

Découpez aussi le code par route, analysez le bundle et fixez un budget de taille en CI.

**Exemple :**

```text
Mobile p75:  LCP 4.1 s   INP 380 ms
LCP element: 1.8 MB PNG discovered late by JavaScript
  → preload + AVIF + srcset            LCP 2.2 s
INP: a filter re-renders 5,000 rows on each key
  → useDeferredValue + virtualisation  INP 140 ms
```

**Pourquoi c'est un piège :** un score Lighthouse sur un portable rapide dit peu de chose d'un téléphone d'entrée de gamme dans un train.

### 16. TypeScript avancé dans React {#topic-typescript-react}

**Pensez-y ainsi :** de bons types sont un moule : seule la bonne forme entre, les combinaisons fausses ne peuvent même pas s'écrire.

```ts
type Alert = { kind: 'success' } | { kind: 'error'; message: string };
```

#### Q70. 🟢 Comment typer les props, les événements, le state et les refs ? {#typing-props-events-hooks}
**Réponse :** typez les props avec un `type`. `children` est `React.ReactNode`. Pour accepter tous les attributs d'un élément HTML, utilisez `React.ComponentProps<'button'>`. Les gestionnaires inline sont inférés ; séparés, ils utilisent `React.ChangeEvent<…>`, `React.FormEvent<…>`. Ne typez `useState` que si la première valeur ne suffit pas. Les refs DOM commencent à `null`.

**Exemple :**

```tsx
type Props = React.ComponentProps<'button'> & { loading?: boolean };

function Button({ loading, children, ...rest }: Props) {
  return <button disabled={loading} {...rest}>{loading ? '…' : children}</button>;
}

const [user, setUser] = useState<User | null>(null);
const input = useRef<HTMLInputElement>(null);
const onChange = (e: React.ChangeEvent<HTMLInputElement>) => setName(e.target.value);
```

**Pourquoi c'est un piège :** `props: any` ou `e: any` retire l'aide exactement là où les erreurs arrivent.

#### Q71. 🟡 Donnez un usage pratique des génériques TypeScript dans une base de code React. {#practical-case-typescript-generics-react}
**Réponse :** un composant ou hook réutilisable qui fonctionne avec **n'importe quel type d'élément** tout en sachant lequel : liste, select, tableau. Le type circule des données passées jusqu'aux callbacks.

**Exemple :**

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
        onSelect={u => open(u.email)} />   // u est un User, avec autocomplétion
```

**Pourquoi c'est un piège :** `useApi<User>(url)` paraît sûr mais `<User>` est une promesse de votre part, pas une vérification. Validez les données ([Q57](#design-typed-api-client-data)).

#### Q72. 🟡 Pourquoi préférer une union discriminée à plusieurs booléens pour l'état d'une requête ? {#prefer-discriminated-union-several-boolean}
**Réponse :** quatre drapeaux (`isLoading`, `isError`, `data`, `error`) permettent des mélanges impossibles, comme en chargement **et** en échec. Une **union discriminée** est une union dont chaque membre a une étiquette commune (`status`). Seules les formes listées existent, et tester l'étiquette donne les bons champs.

**Exemple :**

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
    case 'success': return <p>{state.data.name}</p>;   // data n'existe qu'ici
    case 'error':   return <p>{state.error}</p>;
  }
}
```

**Pourquoi c'est un piège :** chaque nouveau drapeau double le nombre de combinaisons à envisager.

#### Q73. 🔴 Qu'apportent `as const`, `satisfies` et la vérification exhaustive avec `never` ? {#const-satisfies-exhaustive-never-check}
**Réponse :** `as const` garde les valeurs littérales exactes (`'draft'`, pas `string`) et les rend en lecture seule pour le compilateur. `satisfies` **vérifie** une valeur contre un type **sans oublier** son type précis. Une vérification `never` fait échouer le build quand un nouveau membre d'union n'est pas traité.

**Exemple :**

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
      const missing: never = s;                      // erreur si un statut est ajouté
      throw new Error(`Unhandled ${missing}`);
    }
  }
}
```

**Pourquoi c'est un piège :** `as const` ne gèle rien à l'exécution (`Object.freeze` le fait). Préférez les unions de littéraux à `enum`, qui génère du code.

#### Q74. 🔴 Comment typer un `Button` polymorphe avec une prop `as` ? {#type-design-system-component-supports}
**Réponse :** le composant doit accepter les props de **l'élément qu'il rend** : `href` pour `<a>`, pas pour `<button>`. Rendez-le générique sur le type d'élément et fusionnez vos props avec les siennes. C'est puissant et coûte en lisibilité : dans une app, deux composants (`Button`, `ButtonLink`) sont souvent préférables ; dans un design system public, le générique se justifie.

**Exemple :**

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
<Button href="/home">Home</Button>            // erreur : pas de href sur <button>
```

**Pourquoi c'est un piège :** `as="div"` avec `onClick` perd le clavier et le lecteur d'écran. Limitez les éléments autorisés.

### 17. Tests {#topic-testing}

**Pensez-y ainsi :** on teste une voiture en la conduisant, pas en vérifiant quelles vis le mécanicien a utilisées.

```tsx
await user.click(screen.getByRole('button', { name: 'Add to cart' }));
expect(screen.getByText('1 item')).toBeVisible();
```

#### Q75. 🟢 Quels types de tests frontend existent, et avec quels outils ? {#testing-types-vitest-rtl-playwright}
**Réponse :**

| Niveau | Vérifie | Outils | Quantité |
|---|---|---|---|
| Statique | types, erreurs évidentes | TypeScript, ESLint | partout |
| Unitaire | fonctions pures, reducers | Vitest, Jest | beaucoup |
| Composant / intégration | un morceau d'écran, comme un utilisateur | React Testing Library + **MSW** (simule le serveur au niveau réseau) | l'essentiel de la valeur |
| Bout en bout | toute l'app dans un vrai navigateur | Playwright, Cypress | quelques parcours critiques |

**Exemple :**

```ts
// unitaire
test('total', () => expect(total([2, 3])).toBe(5));

// bout en bout (Playwright)
test('user can pay', async ({ page }) => {
  await page.goto('/cart');
  await page.getByRole('button', { name: 'Pay' }).click();
  await expect(page.getByText('Payment received')).toBeVisible();
});
```

**Pourquoi c'est un piège :** courir après 100 % de couverture avec des tests qui ne vérifient rien d'utile.

#### Q76. 🟡 Que faut-il réellement tester dans un composant React, selon la philosophie de React Testing Library ? {#test-react-component-per-react}
**Réponse :** le **comportement**, tel que l'utilisateur le voit : rendre, trouver les éléments par rôle, label ou texte, agir, vérifier ce qui apparaît ou ce qui est appelé. Ne testez pas les noms de state, les hooks utilisés ni la structure interne : ces tests cassent au moindre refactoring inoffensif.

**Exemple :**

```tsx
test('shows an error for an invalid email', async () => {
  const user = userEvent.setup();
  render(<SignupForm />);

  await user.type(screen.getByLabelText('Email'), 'not-an-email');
  await user.click(screen.getByRole('button', { name: 'Sign up' }));

  expect(await screen.findByRole('alert')).toHaveTextContent('Invalid email');
});
```

« Plus vos tests ressemblent à la façon dont le logiciel est utilisé, plus ils vous donnent confiance. »
Rendez le composant, interagissez comme un utilisateur (`userEvent.click`, `userEvent.type`), et vérifiez ce que
l'utilisateur voit, pas le state ni les méthodes internes. Ciblez dans cet ordre : `getByRole` (avec un nom
accessible), `getByLabelText`, `getByText`, et seulement ensuite `getByTestId`. Cibler par rôle sert aussi de contrôle
d'accessibilité : si vous ne trouvez pas le bouton par rôle et nom, un lecteur d'écran non plus. Utilisez `findBy*`
pour les éléments qui apparaissent de façon asynchrone plutôt que des attentes manuelles.

**Pourquoi c'est un piège :** quand les tests cassent sans raison visible pour l'utilisateur, l'équipe cesse de leur faire confiance.

#### Q77. 🟡 Comment mocker les appels HTTP dans les tests frontend ? {#mock-http-calls-frontend-tests}
**Réponse :** Mockez à la **frontière réseau**, pas à la frontière de module. Mock Service Worker (MSW) intercepte
`fetch` et XHR et renvoie les réponses de handlers que vous définissez : votre composant, votre bibliothèque de
data-fetching (React Query, SWR) et la sérialisation tournent pour de vrai. Mocker `fetch` ou votre module d'API à la
main saute ce code et tend à dériver du vrai contrat. Définissez des handlers par scénario (succès, 500, réponse
lente, liste vide) et réutilisez-les dans Storybook et en développement local.

**Exemple :**

```ts
server.use(
  http.get('/api/orders', () => HttpResponse.json([], { status: 200 })),
);
render(<OrdersPage />);
expect(await screen.findByText(/no orders yet/i)).toBeInTheDocument();
```

**Pourquoi c'est un piège :** `jest.mock('../api')` teste que le composant appelle une fonction, pas qu'il gère la vraie
forme de réponse, l'état de chargement et les erreurs.

#### Q78. 🟡 Comment garder une suite end-to-end Playwright/Cypress rapide et fiable ? {#keep-playwright-cypress-end-end}
**Réponse :** Ne couvrez que les parcours utilisateur critiques ; descendez tout le reste en tests de composants et
d'API. Rendez chaque test **indépendant** : il crée ses propres données via l'API (pas via l'UI) et ne dépend pas de ce
qu'un autre test a laissé. Utilisez des **sélecteurs robustes** (rôle et nom accessible, ou `data-testid`), jamais des
chemins CSS. Appuyez-vous sur les assertions à attente automatique de l'outil plutôt que sur des timeouts fixes. Stubbez
au niveau réseau les tiers que vous ne contrôlez pas (sandbox de paiement, email). Exécutez en parallèle avec des
comptes isolés, enregistrez traces et vidéos en cas d'échec, et suivez l'instabilité par test. Limitez les retries à
un et traitez un succès au retry comme un signal d'instabilité à corriger.

**Exemple :**

```ts
test('checkout with a saved card', async ({ page, request }) => {
  const user = await createUserWithCart(request);          // préparation via l'API, pas l'UI
  await loginAs(page, user);
  await page.getByRole('button', { name: 'Checkout' }).click();
  await expect(page.getByRole('heading', { name: 'Order confirmed' })).toBeVisible();
});
```

### 18. Accessibilité et internationalisation {#topic-a11y-i18n}

**Pensez-y ainsi :** un bâtiment avec seulement des escaliers convient à la plupart et exclut certains. L'accessibilité est la rampe ; la traduction, les panneaux dans la langue du visiteur.

```tsx
<button aria-label="Close">×</button>
```

#### Q79. 🟢 Que signifie concrètement l'accessibilité (a11y) pour une app React ? {#accessibility-a11y-practice-react-app}
**Réponse :** utilisez d'abord le **bon élément HTML** : `<button>` pour les actions, `<a href>` pour la navigation, `<label>` pour les champs, des titres dans l'ordre. Clavier et lecteur d'écran sont alors gratuits. Ensuite : tout fonctionne au clavier et le focus est visible ; on déplace le focus avec soin dans les modales et aux changements de page ; les images ont un `alt` ; on ne s'appuie pas sur la seule couleur ; contraste d'au moins 4,5:1 ; les mises à jour sont annoncées avec `aria-live`. Les attributs **ARIA** sont un dernier recours.

**Exemple :**

```tsx
<div onClick={save}>Save</div>                      // ni focus, ni clavier, ni rôle
<button type="button" onClick={save}>Save</button>  // les trois

<label htmlFor="email">Email</label>
<input id="email" aria-invalid={!!error} aria-describedby={error ? 'email-error' : undefined} />
{error && <p id="email-error" role="alert">{error}</p>}
```

**Pourquoi c'est un piège :** c'est une obligation légale sur de nombreux marchés (European Accessibility Act, juin 2025), et corriger après coup coûte bien plus. Vérifiez avec `eslint-plugin-jsx-a11y`, axe, et un passage au clavier seul.

#### Q80. 🔴 Comment construire un sélecteur de créneaux accessible pour prendre rendez-vous ? {#build-accessible-slot-picker-booking}
**Réponse :** utilisez les contrôles natifs : chaque jour est un `<fieldset>` avec une `<legend>` (la date complète), chaque créneau un bouton radio avec son label. Clavier, lecteur d'écran et envoi de formulaire marchent sans code spécifique. Indiquez le fuseau horaire s'il peut différer. Annoncez « chargement », « aucune disponibilité » et les erreurs dans une zone `aria-live`. Si le créneau vient d'être pris (`409`), gardez les autres choix, rafraîchissez et déplacez le focus sur le message.

**Exemple :**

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

**Pourquoi c'est un piège :** une grille de `<div>` cliquables a l'air correcte et ne marche qu'à la souris.

#### Q81. 🔴 Comment gérer traductions, dates et fuseaux horaires dans une app React utilisée dans plusieurs pays ? {#handle-translations-dates-time-zones}
**Réponse :**

- **Texte** : une librairie i18n (react-intl, i18next) avec règles de pluriel et variables ; ne jamais coller des chaînes ; charger un bundle de langue à la fois.
- **Dates** : l'API envoie un instant en UTC ISO-8601 (`2026-10-19T08:00:00Z`) plus le **fuseau** du lieu (`Europe/Paris`). Formater avec `Intl`.
- **Nombres et montants** : `Intl.NumberFormat`.

**Exemple :**

```tsx
const when = new Intl.DateTimeFormat(locale, {
  dateStyle: 'medium', timeStyle: 'short', timeZone: appointment.timeZone,
}).format(new Date(appointment.start));

new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(12.5); // 12,50 €

<FormattedMessage id="slots" values={{ count }}
  defaultMessage="{count, plural, =0 {No slot} one {# slot} other {# slots}}" />
```

**Pourquoi c'est un piège :** formater dans le fuseau du navigateur (un patient à Lisbonne voit un rendez-vous parisien décalé d'une heure), et `new Date('2026-10-19')`, lu comme minuit UTC, qui peut afficher la veille.

### 19. Sécurité frontend {#topic-security}

**Pensez-y ainsi :** le navigateur est la maison de l'utilisateur, pas la vôtre. Tout ce que vous y envoyez peut être lu et modifié ; seul le serveur est votre bureau fermé à clé.

```ts
if (user.isAdmin) showDeleteButton(); // confort seulement : le serveur doit aussi vérifier
```

#### Q82. 🟡 Qu'est-ce que le XSS, et comment React vous protège-t-il ? {#xss-react-protection}
**Réponse :** le **XSS** (cross-site scripting), c'est le script d'un attaquant qui s'exécute dans votre page et peut agir au nom de l'utilisateur. React **échappe** le texte dans `{ }` : `<script>` s'affiche comme du texte. Les trous : `dangerouslySetInnerHTML`, les liens construits avec des données utilisateur (URL `javascript:`), l'écriture dans le DOM via des refs, et les paquets vulnérables. Nettoyez le HTML avec DOMPurify et ajoutez un en-tête **Content-Security-Policy**.

**Exemple :**

```tsx
<p>{comment}</p>                                          // sûr : affiché comme du texte

<div dangerouslySetInnerHTML={{ __html: comment }} />     // dangereux
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(comment) }} />

const safeHref = /^https?:\/\//i.test(url) ? url : '#';
<a href={safeHref}>Website</a>
```

**Pourquoi c'est un piège :** « React protège du XSS » n'est vrai que pour le texte. Voir [Security](security.md).

#### Q83. 🟡 Où stocker les tokens d'authentification dans le navigateur ? {#token-storage-auth-frontend}
**Réponse :** `localStorage` est facile mais tout script injecté peut le lire. Un **cookie `HttpOnly`** est illisible par JavaScript ; ajoutez `Secure` et `SameSite`, et protégez contre le CSRF. Une option solide pour le web est un **BFF** (backend for frontend) : votre serveur garde les tokens OAuth, le navigateur n'a qu'un cookie de session. Si un token doit rester dans le navigateur, gardez-le de courte durée en mémoire. Pour la connexion, utilisez le flux OAuth authorization code avec **PKCE**.

**Exemple :**

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

```ts
fetch('/api/me', { credentials: 'include' });   // le navigateur ajoute le cookie
```

**Pourquoi c'est un piège :** aucun stockage ne vous sauve du XSS : l'attaquant peut toujours envoyer des requêtes au nom de l'utilisateur. `HttpOnly` empêche le vol du token, pas l'abus de la session.

#### Q84. 🟡 Qu'est-ce que le CSRF ? {#csrf-protection}
**Réponse :** **CSRF** (cross-site request forgery) : un autre site fait envoyer par votre navigateur une requête à votre banque, et le navigateur **ajoute vos cookies** automatiquement. Défenses : cookies `SameSite=Lax` ou `Strict`, un **token CSRF** secret que l'autre site ne peut pas lire, vérification de l'en-tête `Origin`, et ne jamais modifier des données avec `GET`.

**Exemple :**

```html
<!-- sur evil.example -->
<form action="https://bank.example/transfer" method="POST">
  <input name="amount" value="1000" />
</form>
<script>document.forms[0].submit();</script>
```

```ts
fetch('/transfer', { method: 'POST', headers: { 'X-CSRF-Token': token }, body });
```

**Pourquoi c'est un piège :** CORS n'empêche pas cela : il bloque la *lecture* de la réponse, pas l'*envoi* d'une requête simple.

### 20. Outils, build et déploiement {#topic-tooling}

**Pensez-y ainsi :** vous écrivez dans un langage confortable ; une usine le traduit, l'emballe et le compresse en quelque chose de petit que tous les navigateurs comprennent.

```bash
npm create vite@latest shop -- --template react-ts
```

#### Q85. 🟢 Que sont npm, `package.json` et le fichier de verrouillage ? {#npm-package-json-lockfile}
**Réponse :** **npm** (ou pnpm, yarn) installe les librairies. `package.json` liste ce que vous voulez et vos scripts. Le **lock file** enregistre les versions exactes installées, pour que tout le monde ait les mêmes : commitez-le. `dependencies` servent à l'app, `devDependencies` seulement à construire et tester. La version `^1.4.0` accepte les `1.x` plus récentes que `1.4.0`.

**Exemple :**

```json
{
  "scripts": { "dev": "vite", "build": "tsc --noEmit && vite build", "test": "vitest" },
  "dependencies": { "react": "^19.2.0", "react-dom": "^19.2.0" },
  "devDependencies": { "vite": "^7.0.0", "typescript": "^5.9.0", "vitest": "^4.0.0" }
}
```

```bash
npm ci        # CI : installer exactement le lock file
npm audit     # vulnérabilités connues
```

**Pourquoi c'est un piège :** chaque dépendance est du code que vous livrez et auquel vous faites confiance. Vérifiez taille et maintenance avant d'en ajouter.

#### Q86. 🟢 Que fait Vite (ou un bundler) ? {#vite-bundler-build}
**Réponse :** les navigateurs ne comprennent pas le TSX. En **développement**, Vite sert vos fichiers presque tels quels, en les traduisant à la demande, avec le **HMR** (l'écran se met à jour à l'enregistrement, en gardant le state). Pour la **production**, il **bundle** : assemble et découpe les fichiers, retire le code inutilisé (**tree shaking**), minifie et ajoute un hash aux noms pour un cache permanent. Create React App est déprécié.

**Exemple :**

```text
src/*.tsx  ──vite build──▶  dist/index.html
                            dist/assets/index-8f3a1c.js      (first load)
                            dist/assets/Editor-02be9d.js     (lazy chunk)
```

**Pourquoi c'est un piège :** Vite retire les types sans les vérifier : gardez `tsc --noEmit` dans le build.

#### Q87. 🟢 À quoi servent ESLint et Prettier ? {#eslint-prettier}
**Réponse :** **ESLint** trouve les **bugs** probables et les mauvais patterns. **Prettier** décide du **formatage**, pour que personne n'en débatte. Pour React, activez `eslint-plugin-react-hooks` (règles des hooks et dépendances) et `jsx-a11y`. Lancez les deux dans l'éditeur et en CI.

**Exemple :**

```js
// eslint.config.js
import js from '@eslint/js';
import ts from 'typescript-eslint';
import hooks from 'eslint-plugin-react-hooks';

export default [js.configs.recommended, ...ts.configs.recommended, hooks.configs.flat.recommended];
```

**Pourquoi c'est un piège :** un `// eslint-disable-next-line` sans raison cache souvent un vrai bug.

#### Q88. 🟡 Comment fonctionnent les variables d'environnement, et comment déployer une SPA ? {#env-variables-deployment}
**Réponse :** les variables frontend sont **remplacées au build** et visibles par tous : n'y mettez jamais de secret. Avec Vite, seuls les noms commençant par `VITE_` sont exposés. Déployez le dossier `dist` sur un CDN ou un serveur web ; répondez `index.html` aux chemins inconnus ; cachez longtemps les assets avec hash et pas du tout `index.html`. Une pipeline CI lance lint, vérification des types, tests, build, puis déploiement.

**Exemple :**

```ts
const apiUrl = import.meta.env.VITE_API_URL;   // public
```

```nginx
location /assets/ { add_header Cache-Control "public, max-age=31536000, immutable"; }
location / {
  try_files $uri /index.html;                  # routes côté client
  add_header Cache-Control "no-cache";
}
```

**Pourquoi c'est un piège :** un build par environnement (à cause des valeurs figées) signifie que vous ne déployez pas ce que vous avez testé. Chargez la configuration à l'exécution pour un seul artefact. Après un déploiement, d'anciens onglets peuvent demander des chunks disparus : conservez-les ou rechargez.

### 21. Next.js et stratégies de rendu {#topic-nextjs}

**Pensez-y ainsi :** un restaurant peut cuisiner à la commande (SSR), préparer des sandwichs le matin (SSG), ou vous donner les ingrédients pour cuisiner vous-même (SPA).

```tsx
export default async function Page() { return <h1>{(await getProduct()).name}</h1>; }
```

#### Q89. 🟢 Qu'est-ce que Next.js, et comment fonctionne l'App Router ? {#nextjs-app-router-basics}
**Réponse :** **Next.js** est un **framework** React : routage, rendu serveur, chargement de données et build en un. Dans l'**App Router**, les dossiers sont des URL : `page.tsx` est une page, `layout.tsx` enveloppe ses enfants, `loading.tsx` et `error.tsx` sont les boundaries Suspense et d'erreur, `[id]` est une partie dynamique, `route.ts` un endpoint d'API. Les composants sont des **Server Components** sauf si le fichier commence par `'use client'`.

**Exemple :**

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

**Pourquoi c'est un piège :** mettre `'use client'` partout refait une SPA avec plus de complexité.

#### Q90. 🔴 Comment fonctionnent les Server Actions et le cache dans Next.js ? {#nextjs-server-actions-caching}
**Réponse :** une **Server Action** est une fonction serveur (`'use server'`) appelable depuis un formulaire ou un composant client : pas de route d'API à écrire. C'est un **endpoint public** : vérifiez l'authentification et validez l'entrée à l'intérieur. **Cache** : depuis Next.js 15, `fetch` n'est pas mis en cache par défaut. Dans Next.js 16 avec `cacheComponents` activé, on le demande avec `'use cache'`, on fixe une durée avec `cacheLife`, on étiquette les entrées et on les rafraîchit avec `updateTag` (tout de suite) ou `revalidateTag` (en arrière-plan).

**Exemple :**

```tsx
// lecture, mise en cache
async function getProducts() {
  'use cache';
  cacheLife('hours');
  cacheTag('products');
  return db.product.findMany();
}

// écriture
async function createProduct(formData: FormData) {
  'use server';
  await requireAdmin();                              // ne jamais faire confiance à l'appelant
  const data = ProductSchema.parse(Object.fromEntries(formData));
  await db.product.create({ data });
  updateTag('products');                             // la prochaine lecture est fraîche
}

<form action={createProduct}>…</form>
```

**Pourquoi c'est un piège :** les comportements de cache par défaut ont changé entre les versions 14, 15 et 16. Précisez la version dont vous parlez. Mettre en cache des données propres à un utilisateur sous une clé partagée les expose aux autres.

#### Q91. 🔴 SPA, SSR, SSG ou React Server Components : comment choisir une stratégie de rendu ? {#spa-ssr-ssg-react-server}
**Réponse :** décidez **page par page**, selon le SEO, la fraîcheur, la personnalisation et l'infrastructure.

| Stratégie | HTML construit | Convient à | Coût |
|---|---|---|---|
| **SPA** | dans le navigateur | apps derrière connexion | premier chargement plus lent, SEO faible |
| **SSG** | au build | docs, marketing | périmé jusqu'au rebuild |
| **ISR** | au build, puis rafraîchi | catalogues | règles de cache |
| **SSR** | à chaque requête | pages fraîches, publiques ou personnelles | un serveur à exploiter |

Avec SSR/SSG, la page est visible avant d'être cliquable : l'**hydratation** est React qui attache ses gestionnaires au HTML du serveur. Les **Server Components** sont une idée distincte : des composants qui n'envoient jamais de JavaScript.

**Exemple :**

```text
Online shop:   home, blog        → SSG
               product pages     → ISR
               search results    → SSR
               back office       → SPA
```

**Pourquoi c'est un piège :** choisir le SSR « pour la performance » pour un tableau de bord interne ajoute un serveur sans bénéfice.

#### Q92. 🔴 Quand adopter les React Server Components, et que coûtent-ils ? {#adopt-react-server-components-rsc}
**Réponse :** un **Server Component** s'exécute seulement sur le serveur. Il peut lire une base directement, et son code et ses librairies ne sont **pas** envoyés au navigateur. Il ne peut utiliser ni state, ni effets, ni gestionnaires d'événements : ceux-ci vont dans des **Client Components** (`'use client'`). Gains : bundle plus petit, moins de requêtes en chaîne, streaming. Coûts : deux environnements à comprendre, seules des props sérialisables traversent la frontière, un framework obligatoire, un serveur, des règles de cache.

**Exemple :**

```tsx
// Server Component : secrets et librairies lourdes restent ici
export default async function Page() {
  const product = await db.product.find(1);
  return (
    <section>
      <h1>{product.name}</h1>
      <AddToCart id={product.id} />   {/* seules des données simples traversent */}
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

**Pourquoi c'est un piège :** un `'use client'` haut dans l'arbre envoie au navigateur tout ce qu'il importe. Descendez-le vers les feuilles.

### 22. Architecture et exercices de conception {#topic-architecture}

**Pensez-y ainsi :** une ville n'est pas une maison géante. Donnez à chaque quartier des frontières claires, des routes communes (le design system) et des règles.

```text
src/features/{cart,search,account}/   src/shared/{ui,api}/
```

#### Q93. 🔴 Quand les micro-frontends sont-ils une bonne idée, et quelles sont les alternatives ? {#micro-frontends-good-idea-alternatives}
**Réponse :** les **micro-frontends** découpent une app web en parties construites et déployées séparément. Ils résolvent un problème de **personnes** (de nombreuses équipes qui se bloquent aux livraisons) ou une migration progressive. Ils ne rendent rien plus rapide ni plus simple : risque de React dupliqué, UI incohérente, authentification et routage plus difficiles, plus de pipelines. Essayez d'abord : un **monorepo modulaire** aux frontières imposées, un design system versionné, des feature flags.

**Exemple :**

```js
// Module Federation : le shell charge l'app d'une autre équipe à l'exécution
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { checkout: 'checkout@https://cdn.example.com/checkout/remoteEntry.js' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },  // un seul React
});
```

**Pourquoi c'est un piège :** les adopter avec une seule équipe donne tous les coûts sans le bénéfice. Découpez par domaine métier, jamais par composant.

#### R13. 🔴 Concevez un formulaire validé réutilisable, un dropdown multi-sélection avec recherche et un hook `useDebounce`. {#design-reusable-form-dropdown-debounce-hook}
**Réponse :**

- **Formulaire** : prendre un schéma et des définitions de champs ; React Hook Form + Zod ; erreurs liées avec `aria-describedby` ; désactiver l'envoi pendant l'attente.
- **Multi-sélection** : contrôlé (`value`, `options`, `onChange`) ; state local pour la recherche et l'ouverture ; clavier (flèches, Entrée, Échap, Retour arrière) ; pattern ARIA **combobox** (ou une librairie éprouvée) ; virtualiser les longues listes.
- **Hook de debounce** : retarder la valeur et annuler le minuteur dans le nettoyage.

**Exemple :**

```tsx
function useDebounce<T>(value: T, ms = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), ms);
    return () => clearTimeout(t);          // la frappe suivante annule celle-ci
  }, [value, ms]);
  return debounced;
}

const q = useDebounce(query);
useQuery({ queryKey: ['users', q], queryFn: () => search(q), enabled: q.length > 1 });
```

#### R14. 🔴 Architecturez un dashboard de 100+ pages, une librairie de composants partagée par plusieurs équipes, et un frontend pour 1M+ utilisateurs par jour. {#architect-dashboard-component-library-1m-users}
**Réponse :** commencez par interroger sur les utilisateurs, les équipes, le SEO et les appareils. Puis :

- **100+ pages** : dossiers par fonctionnalité aux frontières imposées ; routes chargées à la demande ; React Query pour les données serveur ; peu de state global ; un client d'API partagé ; des error boundaries par widget ; tableaux virtualisés.
- **Librairie partagée** : son propre paquet versionné ; design tokens ; primitives accessibles ; Storybook ; versionnage sémantique et politique de dépréciation.
- **1M+ utilisateurs** : CDN avec fichiers hashés ; SSR/SSG pour les pages publiques ; budgets de performance et mesure sur utilisateurs réels ; suivi des erreurs ; feature flags avec déploiement progressif ; un backend for frontend pour combiner les appels.

**Exemple :**

```text
apps/dashboard
packages/ui          design system (Storybook)
packages/api-client  types generated from OpenAPI
packages/config      eslint, tsconfig
```

**Pourquoi c'est un piège :** énumérer des outils sans dire quel problème chacun résout.

## 🎯 Scénarios réels {#scenarios}

Les scénarios suivent l'ordre des thèmes. Énoncez votre propre diagnostic avant d'ouvrir chaque réponse.

### S1. Le build TypeScript passe, mais la production plante avec une erreur de type {#app-crashes-production-runtime-type}
- **Symptômes :** le build annonce 0 erreur, pourtant le suivi d'erreurs montre `TypeError: Cannot read properties of undefined` sur une valeur que les types disaient toujours présente.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** les types sont supprimés à l'exécution. Cherchez `as` et `any` près du plantage : une donnée extérieure (API, `localStorage`, librairie non typée) a été déclarée avec une forme que personne n'a vérifiée.
- **Exemple :**

  ```ts
  const user = JSON.parse(text) as User;   // le compilateur vous croit
  user.email.toLowerCase();                // plantage : l'API n'a pas envoyé email
  ```

- **Résolution :** valider à la frontière avec un schéma (Zod), pour que les mauvaises données échouent là, avec un message clair.
- **Prévention :** en revue, questionner chaque `as SomeType` sur une donnée extérieure. Par défaut : `unknown` plus validation ([Q22](#unknown-considered-safer-any-typescript), [Q57](#design-typed-api-client-data)).

</details>

### S2. Un build propre, mais l'app plante sur la réponse d'une API tierce {#typescript-build-clean-but-app}
- **Symptômes :** une API partenaire renvoie parfois `null` dans un champ que votre interface déclare `string`, et une méthode de chaîne dessus plante.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** l'interface a été écrite à la main d'après un exemple de réponse et plaquée sur le JSON. Les types TypeScript sont effacés au build (la même idée que [Java Q37](java-core-jvm.md#type-erasure-break)) : rien ne vérifie la vraie réponse.
- **Exemple :**

  ```ts
  interface ApiUser { id: string; email: string }
  const user = (await res.json()) as ApiUser;
  user.email.toLowerCase();   // email vaut null pour les comptes non vérifiés
  ```

- **Résolution :** valider la réponse avec un schéma, apprendre la vraie nullabilité et la typer (`string | null`) pour que le compilateur oblige à la traiter.
- **Prévention :** traiter toute API non maîtrisée comme `unknown` tant qu'elle n'est pas validée.

</details>

### S3. Après réordonnancement d'une liste, coches et textes saisis passent sur les mauvaises lignes {#items-reorderable-list-occasionally-show}
- **Symptômes :** dans une liste en glisser-déposer, ou après suppression d'une ligne au milieu, une case cochée ou une valeur saisie apparaît sur un autre élément.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** la `key` est l'index du tableau. React associe les lignes par key : après un réordonnancement, il garde le state de chaque ligne à la même **position** et lui donne seulement d'autres données.
- **Exemple :**

  ```jsx
  {todos.map((todo, i) => <TodoRow key={i} todo={todo} />)}
  ```

- **Résolution :** utiliser un identifiant stable des données : `key={todo.id}`.
- **Prévention :** interdire par lint les keys par index. Elles ne sont sûres que pour une liste jamais réordonnée, filtrée ni amputée.

</details>

### S4. Un champ de formulaire perd le focus après chaque caractère {#every-keystroke-form-field-loses}
- **Symptômes :** on tape une lettre et le curseur disparaît. Le bug est apparu après qu'on a « rangé » le code en extrayant un sous-composant.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un composant est déclaré **à l'intérieur** d'un autre. Chaque rendu du parent crée une nouvelle fonction, donc React voit un nouveau type de composant : il retire l'ancien input (avec focus et state) et en crée un autre. Confirmez avec un effet `[]` dans l'enfant : il s'exécute à chaque frappe.
- **Exemple :**

  ```tsx
  function Settings() {
    const [name, setName] = useState('');
    function NameField() {                       // nouveau type à chaque rendu
      return <input value={name} onChange={e => setName(e.target.value)} />;
    }
    return <NameField />;
  }
  ```

- **Résolution :** déclarer le composant au niveau supérieur du fichier et passer les valeurs en props.
- **Prévention :** activer `react/no-unstable-nested-components`.

</details>

### S5. Un composant re-rend sans fin et fige l'onglet {#component-enters-infinite-re-render}
- **Symptômes :** l'onglet ne répond plus ; la console affiche « Maximum update depth exceeded » ou « Too many re-renders ».

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** chercher un `setState` appelé pendant le rendu, ou un effet qui met à jour une valeur présente dans ses propres dépendances. Aussi une dépendance qui est un nouvel objet à chaque rendu.
- **Exemple :**

  ```jsx
  function Broken() {
    const [count, setCount] = useState(0);
    setCount(count + 1);       // rendu → set → rendu → set …
    return <div>{count}</div>;
  }
  ```

- **Résolution :** déplacer la mise à jour dans un gestionnaire d'événement. Si elle relève vraiment d'un effet, ajouter une condition. Si la valeur se calcule, la calculer au lieu de la stocker.
- **Prévention :** garder les règles lint des hooks actives ; ne pas les faire taire.

</details>

### S6. Un compteur avec `setInterval` reste bloqué sur la même valeur {#counter-displayed-via-setinterval-inside}
- **Symptômes :** un minuteur lancé dans `useEffect` devrait compter, mais il passe à 1 et y reste.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** une stale closure ([Q40](#stale-closure-useeffect-dependency-array)). Avec `[]`, le callback a été créé une fois et voit toujours le premier `count`.
- **Exemple :**

  ```jsx
  useEffect(() => {
    const id = setInterval(() => setCount(count + 1), 1000);  // toujours 0 + 1
    return () => clearInterval(id);
  }, []);
  ```

- **Résolution :** utiliser `setCount(c => c + 1)` : plus besoin de lire `count`, donc `[]` est correct. Ajouter `count` aux dépendances marche aussi mais relance le minuteur à chaque fois.
- **Prévention :** traiter les avertissements `exhaustive-deps` comme des bugs.

</details>

### S7. Le même appel d'API part deux fois quand un composant apparaît {#api-endpoint-called-twice-single}
- **Symptômes :** en développement, l'onglet Network montre le même `GET` deux fois. L'équipe ignore si la production fait pareil.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `StrictMode` monte, démonte et remonte **en développement seulement**, pour révéler les effets sans nettoyage. Si la production appelle aussi deux fois, cherchez une dépendance qui change ou un composant monté deux fois.
- **Exemple :**

  ```text
  GET /api/user  200   first mount
  GET /api/user  200   StrictMode's second mount
  ```

- **Résolution :** rendre l'effet sûr à exécuter deux fois (abandon dans le nettoyage), ou utiliser React Query, qui mutualise les requêtes identiques. Un `POST` déclenché par l'utilisateur va dans le gestionnaire, pas dans un effet.
- **Prévention :** ne pas retirer `StrictMode` pour masquer le symptôme.

</details>

### S8. « Can't perform a React state update on an unmounted component » {#console-repeatedly-logs-perform-react}
- **Symptômes :** l'avertissement apparaît quand les utilisateurs quittent vite une page sur un réseau lent.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** une requête ou un abonnement lancé par le composant se termine après sa disparition. **React 18 a supprimé cet avertissement** : le voir signale une version plus ancienne. La mise à jour elle-même est inoffensive ; le nettoyage manquant pas forcément (requêtes inutiles, abonnements vivants, réponses dans le désordre).
- **Exemple :**

  ```jsx
  useEffect(() => { getUser(id).then(setUser); }, [id]);   // rien ne l'annule
  ```

- **Résolution :** abandonner la requête ou se désabonner dans le nettoyage ([Q15](#fetch-errors-abort)). Si elle est impossible à annuler, poser un drapeau `ignore` dans le nettoyage et le tester.
- **Prévention :** tout effet qui démarre quelque chose dit comment l'arrêter. N'ajoutez pas de drapeaux `isMounted` juste pour faire taire un message.

</details>

### S9. Une valeur affichée diverge de la prop qu'elle devrait montrer {#component-displayed-value-silently-drifts}
- **Symptômes :** un formulaire d'édition montre parfois d'anciennes données, ou la saisie de l'utilisateur est soudain écrasée.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** une prop est copiée dans le state et resynchronisée par un effet ([Q41](#copying-prop-local-state-via)) : deux sources de vérité.
- **Exemple :**

  ```jsx
  const [draft, setDraft] = useState(props.value);
  useEffect(() => { setDraft(props.value); }, [props.value]);  // efface la saisie de l'utilisateur
  ```

- **Résolution :** affichage seul → utiliser la prop directement. Brouillon modifiable → initialiser une fois et donner `key={entity.id}` au composant.
- **Prévention :** questionner chaque « prop → state → effet » en revue de code.

</details>

### S10. Une app ouverte longtemps ralentit jusqu'au plantage de l'onglet {#long-lived-single-page-app}
- **Symptômes :** un dashboard ouvert toute la journée devient lent ; la mémoire grimpe à chaque rafraîchissement ou changement de page ; des gestionnaires se déclenchent plusieurs fois.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** comparer deux **heap snapshots** (DevTools → Memory) avant et après une action répétée. Causes habituelles : écouteurs, intervalles ou sockets jamais retirés ; listes qui ne font que grandir ; caches au niveau module retenant d'anciennes données.
- **Exemple :**

  ```tsx
  useEffect(() => {
    const onMessage = (m: Message) => setMessages(all => [...all, m]);  // grossit sans fin
    socket.on('message', onMessage);                                    // jamais retiré
  }, []);
  ```

- **Résolution :** retirer l'écouteur au nettoyage (`return () => socket.off('message', onMessage)`), ne garder que les N derniers éléments, abandonner les requêtes. Remesurer : la mémoire reste stable.
- **Prévention :** garder `StrictMode`, ajouter un test d'endurance pour les écrans longue durée, vérifier que chaque `subscribe` a son `unsubscribe`.

</details>

### S11. Faire descendre une nouvelle valeur sur cinq niveaux donne un énorme diff {#refactor-pass-new-value-five}
- **Symptômes :** pour donner une valeur à un composant profond, chaque composant sur le chemin doit changer, alors qu'aucun ne l'utilise.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le prop drilling ([Q34](#prop-drilling-decide-lifting-state)) est devenu coûteux.
- **Exemple :**

  ```jsx
  <Page locale={locale}><Layout locale={locale}><Sidebar locale={locale}>
    <Widget locale={locale} />
  </Sidebar></Layout></Page>
  ```

- **Résolution :** d'abord la composition (`children`). Pour des valeurs lues partout et rarement modifiées (utilisateur, thème, langue), Context ; pour un state volumineux ou très changeant, un store ([Q59](#decide-context-usereducer-dedicated-state)).
- **Prévention :** en ajoutant une valeur, se demander quels composants en ont vraiment besoin.

</details>

### S12. Basculer le mode sombre re-rend toute l'application {#changing-small-piece-app-wide}
- **Symptômes :** changer un réglage global fait re-rendre et saccader de grandes parties de la page sans rapport.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** un seul gros contexte contient tout ; chaque lecteur re-rend quand une partie change ([Q47](#performance-pitfall-react-context-become)).
- **Exemple :**

  ```jsx
  <AppContext value={{ theme, user, flags }}>   {/* nouvel objet à chaque rendu */}
    <App />
  </AppContext>
  ```

- **Résolution :** découper en `ThemeContext`, `UserContext`, `FlagsContext` ; mémoïser chaque valeur. Pour un thème, des variables CSS sur `<html>` évitent souvent tout re-rendu.
- **Prévention :** ne regrouper dans un contexte que ce qui change ensemble.

</details>

### S13. La recherche affiche parfois les résultats d'une requête plus ancienne {#search-results-occasionally-show-results}
- **Symptômes :** après une saisie rapide, la liste revient aux résultats d'un mot plus court, alors que le champ montre le mot entier.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** une **race condition** : les réponses n'arrivent pas dans l'ordre des requêtes. Une réponse lente pour « pa » arrive après celle de « panier ».
- **Exemple :**

  ```jsx
  useEffect(() => {
    fetch(`/search?q=${query}`).then(r => r.json()).then(setResults);
  }, [query]);
  ```

- **Résolution :** abandonner la requête précédente dans le nettoyage, ou utiliser React Query avec `query` dans la clé. Le debounce réduit le nombre de requêtes mais ne corrige pas l'ordre.
- **Prévention :** tout fetch piloté par une entrée qui change vite doit prévoir les réponses dans le désordre.

</details>

### S14. Après modification d'une fiche, la liste montre encore l'ancienne donnée {#after-editing-record-list-page}
- **Symptômes :** vous renommez un client, revenez à la liste et voyez l'ancien nom jusqu'au rechargement.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le cache ignore que votre écriture a changé la liste ([Q55](#query-keys-react-query-tanstack)). Rien ne l'a invalidée, ou la clé d'invalidation ne correspond pas à celle de la liste. Les DevTools de React Query montrent la liste encore « fresh ».
- **Exemple :**

  ```tsx
  const update = useMutation({ mutationFn: api.updateCustomer });   // aucune gestion du cache
  // liste : ['customer-list', { page }]     détail : ['customer', id]
  ```

- **Résolution :** restructurer les clés en `['customers','list',…]` et `['customers','detail',id]`, puis invalider `['customers']` dans `onSuccess`. Pour un retour immédiat, `setQueryData` avec la fiche renvoyée.
- **Prévention :** garder une fabrique de clés près des fonctions d'API ; pour chaque mutation, demander « quels écrans affichent ceci ? ».

</details>

### S15. Un bouton « like » optimiste clignote et affiche un mauvais compte {#like-button-optimistic-update-flickers}
- **Symptômes :** au double clic, le compte monte et descend ; sur un mauvais réseau, il affiche « aimé » alors que rien n'est enregistré.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** trois choses manquent : annuler les rechargements qui écrasent la supposition, **revenir en arrière** en cas d'échec, et gérer plusieurs clics dont les réponses arrivent dans le désordre.
- **Exemple :**

  ```tsx
  useMutation({
    mutationFn: api.like,
    onMutate: id => {
      qc.setQueryData<Post>(['post', id], p => p && { ...p, likes: p.likes + 1 });
    },                              // ni annulation, ni sauvegarde, ni onError
  });
  ```

- **Résolution :** dans `onMutate`, `cancelQueries`, sauvegarder l'ancienne valeur et écrire la supposition ; dans `onError`, la restaurer ; dans `onSettled`, invalider. Envoyer l'état voulu (`liked: true`) plutôt que « +1 », pour qu'une nouvelle tentative ne compte pas double.
- **Prévention :** un seul pattern partagé pour les mises à jour optimistes, et un test avec une réponse simulée lente et en échec.

</details>

### S16. Une erreur dans `onClick` n'est pas attrapée par l'error boundary {#error-thrown-inside-button-onclick}
- **Symptômes :** l'app a une error boundary, pourtant un bug dans un gestionnaire de clic n'affiche aucun repli : juste une erreur en console et un bouton sans effet.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** les boundaries n'attrapent que les erreurs levées pendant le rendu et le cycle de vie ([Q60](#react-error-boundaries-catch-explicitly)). Les gestionnaires s'exécutent en dehors.
- **Exemple :**

  ```jsx
  <ErrorBoundary>
    <button onClick={() => { throw new Error('boom'); }}>Pay</button>
  </ErrorBoundary>
  ```

- **Résolution :** `try`/`catch` dans le gestionnaire et message à l'écran. Pour l'envoyer volontairement à la boundary, stocker l'erreur dans le state et la lever au rendu, ou utiliser `showBoundary` de `react-error-boundary`.
- **Prévention :** écrire la règle dans les conventions d'équipe et ajouter un suivi d'erreurs global.

</details>

### S17. La saisie dans un champ est lente {#typing-text-input-feels-laggy}
- **Symptômes :** les lettres apparaissent avec un retard visible, surtout sur une grande page.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** profiler une frappe. Le state est haut dans l'arbre : une partie lourde re-rend avant que la lettre s'affiche.
- **Exemple :**

  ```jsx
  function Page() {
    const [text, setText] = useState('');
    return (<>
      <input value={text} onChange={e => setText(e.target.value)} />
      <ExpensiveChart data={text} />
    </>);
  }
  ```

- **Résolution :** descendre le state près de l'input ; si la partie lourde a besoin de la valeur, passer `useDeferredValue(text)` à un composant mémoïsé.
- **Prévention :** garder le state des formulaires le plus local possible, et profiler avant d'ajouter un debounce.

</details>

### S18. Un tableau devient saccadé avec quelques milliers de lignes {#large-table-becomes-visibly-janky}
- **Symptômes :** fluide avec 100 lignes, images perdues et filtrage lent avec 5 000.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le Profiler montre toutes les lignes qui re-rendent, et toutes existent dans le DOM alors qu'une vingtaine est visible.
- **Exemple :**

  ```text
  keystroke in filter → 4,000 <Row> renders, ~20 visible
  ```

- **Résolution :** virtualiser la liste ([Q68](#large-data-table-becomes-noticeably)), mémoïser le filtrage, ou paginer côté serveur.
- **Prévention :** convenir d'un nombre de lignes au-delà duquel on virtualise ou pagine.

</details>

### S19. Un refactoring sans changement visible casse beaucoup de tests {#refactor-doesn-change-any-user}
- **Symptômes :** renommer un state ou passer à `useReducer` casse des dizaines de tests, alors que l'écran se comporte pareil.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** les tests vérifient l'**implémentation** (state interne, arbre de composants) au lieu du comportement ([Q76](#test-react-component-per-react)).
- **Exemple :**

  ```jsx
  expect(wrapper.instance().state.isOpen).toBe(true);   // casse au refactoring
  expect(screen.getByRole('dialog')).toBeVisible();     // résiste
  ```

- **Résolution :** les réécrire pour agir comme un utilisateur : trouver par rôle ou label, cliquer, taper, vérifier ce qui est visible.
- **Prévention :** préférer `getByRole` et `getByLabelText` à `getByTestId`.

</details>

### S20. Le premier chargement est lent et il y a un seul énorme fichier JavaScript {#initial-page-load-time-slow}
- **Symptômes :** la page d'accueil met des secondes ; l'analyseur de bundle montre un gros fichier contenant l'administration et l'éditeur.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** aucun code splitting : chaque visiteur télécharge toutes les fonctionnalités.
- **Exemple :**

  ```bash
  npx source-map-explorer dist/assets/index-*.js   # build avec source maps
  ```

- **Résolution :** découper par route avec `React.lazy` + `Suspense` ([Q61](#suspense-enable-code-splitting)) ; charger éditeurs et graphiques lourds quand l'utilisateur les ouvre.
- **Prévention :** surveiller la taille du bundle en CI.

</details>

### S21. Le bundle initial a triplé après une modification « anodine » {#initial-javascript-bundle-doubled-after}
- **Symptômes :** le fichier principal passe de 300 Ko à 900 Ko ; la modification n'importait qu'une icône et une fonction.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** ouvrir un analyseur de bundle. Coupables typiques : un fichier **barrel**, une librairie CommonJS non tree-shakable, ou un module lourd importé statiquement.
- **Exemple :**

  ```ts
  import { format } from 'lodash';          // toute la librairie
  import { Icon } from '@/components';      // barrel : peut tout entraîner
  import { HugeChart } from './HugeChart';  // dans le premier chargement
  ```

- **Résolution :** `lodash-es` ou chemins `lodash/…`, importer depuis le fichier du composant, charger à la demande les parties lourdes, déclarer correctement `sideEffects` dans vos paquets.
- **Prévention :** un budget de taille qui fait échouer la pull request (`size-limit`).

</details>

### S22. « Text content does not match server-rendered HTML » {#console-shows-text-content-match}
- **Symptômes :** sur une page rendue côté serveur, la console signale une erreur d'hydratation ; les utilisateurs voient brièvement une mauvaise heure ou un en-tête déconnecté.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le premier rendu client doit produire le même HTML que le serveur. Suspects : `new Date()`, `Math.random()`, `window`/`localStorage`, formatage selon la langue ou le fuseau, imbrication invalide (`<div>` dans `<p>`).
- **Exemple :**

  ```tsx
  function Greeting() {
    const hour = new Date().getHours();             // serveur et utilisateur diffèrent
    const theme = localStorage.getItem('theme');    // n'existe pas sur le serveur
    return <p className={theme ?? 'light'}>{hour < 12 ? 'Good morning' : 'Good afternoon'}</p>;
  }
  ```

- **Résolution :** rendre d'abord une valeur sûre côté serveur puis la mettre à jour dans un effet ; `useId` pour les identifiants ; transmettre heure et langue depuis le serveur ; charger sans SSR les widgets purement client. `suppressHydrationWarning` seulement pour une différence isolée inévitable.
- **Prévention :** lancer les tests de bout en bout sur le build de production et échouer sur les erreurs d'hydratation.

</details>

### S23. La suite end-to-end échoue 10 % du temps, et l'équipe ignore désormais ses échecs {#end-end-suite-fails-10}
- **Symptômes :** Les runs end-to-end nocturnes sont rouges presque tous les matins ; les relances passent en général ;
  une vraie régression a été livrée la semaine dernière parce que son échec a été écarté comme « encore instable ».

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Classer les 30 derniers échecs à partir des traces : timing (attentes fixes, animations), données
  de test partagées (deux tests utilisant le même compte), instabilité d'environnement (une dépendance en panne) et
  sélecteurs cassés par des changements d'UI. En général, deux ou trois causes expliquent la plupart des échecs.
- **Exemple :**

  ```text
  12 échecs : utilisateur partagé "e2e@test.com" modifié par un test parallèle
   8 échecs : waitForTimeout(2000) trop court en CI
   5 échecs : timeout de la sandbox de paiement
   5 échecs : vrais bugs
  ```

- **Résolution :** Donner à chaque test ses propres données créées via l'API, remplacer les attentes fixes par des
  assertions web-first, stubber la sandbox de paiement, et descendre les parcours non critiques en tests de composants.
- **Prévention :** Publier un tableau de bord d'instabilité par test, mettre en quarantaine avec responsable et
  échéance, plafonner la taille de la suite, et faire qu'un run end-to-end rouge bloque la release tant que personne
  ne l'a trié.

</details>

### S24. Un bug visuel part en prod alors que des tests snapshot couvrent le composant, parce que le snapshot a simplement été mis à jour {#snapshot-tests-rubber-stamped}
- **Symptômes :** Le bouton de paiement disparaît sur mobile ; la PR contenait un diff `__snapshots__` de 900 lignes approuvé avec « snapshots mis à jour ».

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Les gros snapshots échouent à chaque changement, donc l'équipe lance `-u` par réflexe. Ils vérifient « rien n'a changé », pas « le comportement est correct », et personne ne lit un diff DOM de 900 lignes.
- **Résolution :** Remplacez les gros snapshots de composants par des assertions de comportement (Testing Library : `getByRole('button', { name: /payer/i })` est visible et actif), gardez de petits snapshots inline uniquement pour des sorties sérialisées stables, et ajoutez des captures de régression visuelle (Playwright) sur les pages clés, relues comme des images.
- **Prévention :** Règle de revue : toute mise à jour de snapshot est justifiée dans la PR ; règle de lint qui limite la taille des snapshots ; CI qui échoue si les snapshots changent sans le label `snapshot-update`.

</details>

## 🎤 Quiz oral {#oral-quiz}

Dix questions réparties sur les niveaux. Répondez à chacune **à voix haute en 2–3 minutes** sans regarder : contexte → options → décision → compromis. Ouvrez ensuite la réponse et notez-vous : **0** vide · **1** définition seule · **2** plus un exemple · **3** plus compromis et piège. Sous 24/30, refaites les points faibles après deux semaines.

1. [Q7. 🟢 Que sont la portée et les closures ?](#scope-closures)
2. [R4. 🟡 Expliquez l'event loop JavaScript et l'exécution des tâches asynchrones.](#js-event-loop-async-tasks)
3. [Q28. 🟢 Pourquoi React re-rend-il, et comment les keys affectent-elles la réconciliation d'une liste ?](#react-re-render-keys-affect)
4. [Q40. 🟡 Qu'est-ce qu'une stale closure dans `useEffect`, et quel est le lien avec le tableau de dépendances ?](#stale-closure-useeffect-dependency-array)
5. [Q47. 🟡 Quel est le piège de performance de React Context, et quand devient-il un vrai problème ?](#performance-pitfall-react-context-become)
6. [Q55. 🟡 Comment fonctionnent les query keys de React Query, et pourquoi sont-elles une source classique de données périmées ou fausses ?](#query-keys-react-query-tanstack)
7. [Q68. 🔴 Un grand tableau de données devient saccadé au scroll ou au filtrage. Comment diagnostiquer et corriger ?](#large-data-table-becomes-noticeably)
8. [Q83. 🟡 Où stocker les tokens d'authentification dans le navigateur ?](#token-storage-auth-frontend)
9. [S5. Un composant re-rend sans fin et fige l'onglet](#component-enters-infinite-re-render)
10. [S14. Après modification d'une fiche, la liste montre encore l'ancienne donnée](#after-editing-record-list-page)

## 📌 Cheat-sheet {#cheat-sheet}

### Web, JavaScript, TypeScript

> **Commencez ici :** le navigateur n'a qu'un thread, copiez au lieu de muter, et les types n'existent pas à l'exécution.

- **Chargement d'une page** : DNS → HTTP → HTML → DOM + CSSOM → layout → paint → JavaScript.
- **CORS** : le serveur autorise l'origine ; rien à corriger dans React. Ce n'est pas de l'authentification.
- **`const`** protège le nom, pas le contenu ; le spread est superficiel.
- **Closure** : une fonction se souvient des variables qui l'entourent.
- **Event loop** : code synchrone, puis toutes les microtâches, puis une macrotâche.
- **`fetch`** : vérifier `res.ok` ; annuler avec `AbortSignal` ; requêtes indépendantes avec `Promise.all`.
- **`unknown` plutôt que `any`** ; unions + narrowing ; valider les données extérieures avec un schéma.

### Bases de React

> **Commencez ici :** les props descendent, les événements remontent, le state pilote l'écran.

- **JSX** = appels de fonctions qui renvoient des objets. **`key`** = identifiant stable, jamais l'index d'une liste changeante.
- **Jamais** de composant déclaré dans un composant.
- Le **state** est un instantané par rendu ; `setX(prev => …)` ; ne jamais muter.
- **Hooks** : niveau supérieur seulement, même ordre à chaque rendu.
- **`useState`** redessine, **`useRef`** non.
- **Formulaires** : contrôlé pour réagir à la saisie ; React Hook Form + Zod pour les grands ; revalider côté serveur.

### Effets et partage

> **Commencez ici :** action utilisateur → gestionnaire ; système extérieur → effet avec nettoyage ; dérivable → calculer.

- **Dépendances** = tout ce que l'effet lit. **Nettoyage** = défaire.
- **Stale closure** : ajouter la dépendance ou utiliser une mise à jour fonctionnelle.
- **Ne pas** synchroniser des props dans le state ; `key` pour réinitialiser.
- Les **hooks personnalisés** partagent la logique, pas le state. **Context** re-rend tous les lecteurs. **Reducer** pour les transitions liées.

### Styles et routage

> **Commencez ici :** flexbox pour une direction, grid pour deux, l'état partageable dans l'URL.

- `box-sizing: border-box` ; mobile d'abord ; CSS Modules ou Tailwind.
- Une route protégée cache un écran ; c'est l'API qui protège les données.

### Données et état

> **Commencez ici :** les données serveur vont dans React Query, pas dans votre propre `useState`.

- La **query key** liste chaque entrée ; invalider après les écritures.
- **`staleTime`** fraîcheur, **`gcTime`** durée de vie des données inutilisées.
- **Optimiste** : annuler, sauvegarder, écrire, revenir en arrière, invalider.
- **Stores** : sélectionner la plus petite tranche.

### Erreurs, React 19 et performance

> **Commencez ici :** mesurer d'abord ; corriger la vraie cause.

- **Error boundaries** : erreurs de rendu seulement, ni gestionnaires ni asynchrone.
- **Lazy + Suspense** : premier chargement plus léger.
- **React 19** : Actions, `useActionState`, `useOptimistic`, `use` (promesse stable).
- **`memo`** échoue avec de nouveaux objets ou fonctions ; le React Compiler automatise l'essentiel.
- **Grandes listes** : virtualiser. **Web Vitals** : LCP < 2,5 s, INP < 200 ms, CLS < 0,1.

### Qualité, sécurité, livraison

> **Commencez ici :** tester le comportement, utiliser de vrais éléments HTML, ne rien croire du navigateur.

- **Tests** : Testing Library par rôle ; MSW pour l'API ; quelques parcours Playwright.
- **A11y** : `button`, `label`, clavier, focus, contraste.
- **i18n** : ISO-8601 UTC + fuseau du lieu ; `Intl`.
- **XSS** : jamais de `dangerouslySetInnerHTML` non nettoyé. **CSRF** : `SameSite` + token. **Tokens** : cookie `HttpOnly` ou BFF.
- **Build** : `tsc --noEmit` en CI ; les variables d'env frontend sont publiques.
- **Next.js** : serveur par défaut, `'use client'` aux feuilles, les Server Actions sont des endpoints publics.
- Les **micro-frontends** résolvent l'organisation des équipes, pas la vitesse.
- **RTL** — cibler par rôle/label/texte ; `userEvent` ; `findBy*` pour l'asynchrone. *Les requêtes par rôle servent aussi de contrôle d'accessibilité.*
- **MSW** — mocker le HTTP au niveau réseau ; réutiliser les handlers dans Storybook et en dev.
- **Playwright/Cypress** — peu de parcours, données propres via l'API, sélecteurs robustes, attente automatique, un retry max.
