# Front-end exercises

**In plain words:** front-end live coding asks for a small working component, not an algorithm. Show the four states: **loading, error, empty, data**.

**Real life:** a search box that waits until you stop typing before asking the server.

Theory: [React & TypeScript](../react-typescript.md) · [Angular & TypeScript](../angular-typescript.md).

## Debounce

#### Q75. 🟢 Write a debounce function. {#debounce-function}
**Answer:** Each call cancels the previous timer and starts a new one, so the function runs only after a quiet moment.

```ts
function debounce<A extends unknown[]>(fn: (...args: A) => void, ms: number) {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: A) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
```

**Common mistake:** creating the debounced function again at every render, so the timer is lost.

## React

#### Q76. 🟡 Build a user search with loading, error and empty states. {#react-search-fetch-states}
**Answer:** Keep the query in state, fetch in an effect after a short delay, and **abort** the old request so a slow answer cannot replace a newer one.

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
        if (!res.ok) throw new Error(res.statusText);      // fetch does not throw on 404 or 500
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
      <input aria-label="Search users" value={query} onChange={e => setQuery(e.target.value)} />
      {status === "loading" && <p>Loading…</p>}
      {status === "error" && <p role="alert">Something went wrong.</p>}
      {status === "done" && users.length === 0 && <p>No results.</p>}
      {status === "done" && <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>}
    </>
  );
}
```

**Common mistake:** no cleanup in the effect, and using the array index as `key`.

## Angular

#### Q77. 🟡 Build the same search in Angular. {#angular-search-rxjs}
**Answer:** Turn typing into a stream: `debounceTime` waits, `distinctUntilChanged` skips repeats, `switchMap` cancels the old request.

```ts
type User = { id: number; name: string };

@Component({
  selector: "app-user-search",
  imports: [ReactiveFormsModule, AsyncPipe],
  template: `
    <input aria-label="Search users" [formControl]="query" />
    @if (users$ | async; as users) {
      @for (u of users; track u.id) { <p>{{ u.name }}</p> } @empty { <p>No results.</p> }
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
      .pipe(catchError(() => of([] as User[])))),       // inside switchMap, or the stream dies
  );
}
```

**Common mistake:** `catchError` outside `switchMap`: after one error, typing does nothing. Add a loading flag and an error message as a follow-up.

## 🏋️ Exercises

**Exercise 1.** Write `throttle(fn, ms)`: run at once, then ignore calls for `ms`.

<details markdown="1">
<summary>Show solution</summary>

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

**Exercise 2.** Build a React counter with +, − and reset, never below 0.

<details markdown="1">
<summary>Show solution</summary>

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

**Exercise 3.** Group `{ team, name }[]` by team in TypeScript.

<details markdown="1">
<summary>Show solution</summary>

```ts
function byTeam(people: { team: string; name: string }[]) {
  return people.reduce<Record<string, string[]>>((acc, p) => {
    (acc[p.team] ??= []).push(p.name);
    return acc;
  }, {});
}
```

</details>
