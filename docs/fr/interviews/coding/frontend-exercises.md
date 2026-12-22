# Exercices front-end

**En mots simples :** le live coding front-end demande un petit composant qui marche, pas un algorithme. Montrez les quatre états : **chargement, erreur, vide, données**.

**Dans la vraie vie :** une barre de recherche qui attend que vous arrêtiez de taper avant d'interroger le serveur.

Théorie : [React & TypeScript](../react-typescript.md) · [Angular & TypeScript](../angular-typescript.md).

## Debounce

#### Q75. 🟢 Écrivez une fonction debounce. {#debounce-function}
**Réponse :** Chaque appel annule le minuteur précédent et en lance un nouveau : la fonction ne s'exécute qu'après un moment de calme.

```ts
function debounce<A extends unknown[]>(fn: (...args: A) => void, ms: number) {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: A) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
```

**Erreur fréquente :** recréer la fonction à chaque rendu, ce qui perd le minuteur.

## React

#### Q76. 🟡 Construisez une recherche d'utilisateurs avec les états chargement, erreur et vide. {#react-search-fetch-states}
**Réponse :** Garder la requête dans l'état, appeler le serveur dans un effet après un court délai, et **annuler** l'ancienne requête pour qu'une réponse lente n'écrase pas une plus récente.

```tsx
type User = { id: number; name: string };

function UserSearch() {
  const [query, setQuery] = useState("");
  const [users, setUsers] = useState<User[]>([]);
  const [status, setStatus] = useState<"idle" | "loading" | "error" | "done">("idle");

  useEffect(() => {
    if (!query) { setStatus("idle"); return; }
    const ctrl = new AbortController();
    const timer = setTimeout(async () => {
      setStatus("loading");
      try {
        const res = await fetch(`/api/users?q=${encodeURIComponent(query)}`, { signal: ctrl.signal });
        if (!res.ok) throw new Error(res.statusText);      // fetch ne lève pas sur 404 ou 500
        setUsers(await res.json());
        setStatus("done");
      } catch {
        if (!ctrl.signal.aborted) setStatus("error");
      }
    }, 300);
    return () => { clearTimeout(timer); ctrl.abort(); };
  }, [query]);

  return (
    <>
      <input aria-label="Rechercher" value={query} onChange={e => setQuery(e.target.value)} />
      {status === "loading" && <p>Chargement…</p>}
      {status === "error" && <p role="alert">Une erreur est survenue.</p>}
      {status === "done" && users.length === 0 && <p>Aucun résultat.</p>}
      {status === "done" && <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>}
    </>
  );
}
```

**Erreur fréquente :** pas de nettoyage dans l'effet, et l'indice du tableau comme `key`.

## Angular

#### Q77. 🟡 Construisez la même recherche en Angular. {#angular-search-rxjs}
**Réponse :** Traiter la saisie comme un flux : `debounceTime` attend, `distinctUntilChanged` ignore les répétitions, `switchMap` annule l'ancienne requête.

```ts
type User = { id: number; name: string };

@Component({
  selector: "app-user-search",
  imports: [ReactiveFormsModule, AsyncPipe],
  template: `
    <input aria-label="Rechercher" [formControl]="query" />
    @if (users$ | async; as users) {
      @for (u of users; track u.id) { <p>{{ u.name }}</p> } @empty { <p>Aucun résultat.</p> }
    }
  `,
})
export class UserSearch {
  private http = inject(HttpClient);
  query = new FormControl("", { nonNullable: true });
  users$ = this.query.valueChanges.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(q => this.http.get<User[]>("/api/users", { params: { q } })
      .pipe(catchError(() => of([] as User[])))),       // dans switchMap, sinon le flux meurt
  );
}
```

**Erreur fréquente :** `catchError` hors de `switchMap` : après une erreur, taper ne fait plus rien. En suite, ajoutez un indicateur de chargement et un message d'erreur.

## 🏋️ Exercices

**Exercice 1.** Écrivez `throttle(fn, ms)` : exécuter tout de suite, puis ignorer les appels pendant `ms`.

<details markdown="1">
<summary>Voir la solution</summary>

```ts
function throttle<A extends unknown[]>(fn: (...args: A) => void, ms: number) {
  let last = 0;
  return (...args: A) => {
    const now = Date.now();
    if (now - last >= ms) { last = now; fn(...args); }
  };
}
```

</details>

**Exercice 2.** Un compteur React avec +, − et remise à zéro, jamais sous 0.

<details markdown="1">
<summary>Voir la solution</summary>

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <>
      <output>{count}</output>
      <button onClick={() => setCount(c => c + 1)}>+</button>
      <button onClick={() => setCount(c => Math.max(0, c - 1))}>−</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </>
  );
}
```

</details>

**Exercice 3.** Regrouper `{ team, name }[]` par équipe en TypeScript.

<details markdown="1">
<summary>Voir la solution</summary>

```ts
function byTeam(people: { team: string; name: string }[]) {
  return people.reduce<Record<string, string[]>>((acc, p) => {
    (acc[p.team] ??= []).push(p.name);
    return acc;
  }, {});
}
```

</details>
