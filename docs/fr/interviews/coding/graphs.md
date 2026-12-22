# Graphes

**En mots simples :** un graphe, ce sont des points (**nœuds**) reliés par des traits (**arêtes**). Une grille est aussi un graphe : chaque case touche ses voisines.

**Dans la vraie vie :** un plan de métro, des amis sur un réseau social, des tâches à faire avant d'autres.

**À utiliser quand** vous entendez : « connecté », « plus court chemin », « dépend de », « îles », « réseau ».

## Représenter un graphe

#### Q37. 🟢 Comment stocker un graphe en code ? {#graph-representation}
**Réponse :** En général une **liste d'adjacence** : pour chaque nœud, la liste de ses voisins. Mémoire O(V + E). Une matrice `boolean[V][V]` répond « sont-ils reliés ? » en O(1) mais coûte O(V²). Une arête **orientée** va dans un sens (suivre), une arête **non orientée** dans les deux (amis).

```java
static Map<Integer, List<Integer>> build(int[][] edges, boolean directed) {
    Map<Integer, List<Integer>> g = new HashMap<>();
    for (int[] e : edges) {
        g.computeIfAbsent(e[0], k -> new ArrayList<>()).add(e[1]);
        if (!directed) g.computeIfAbsent(e[1], k -> new ArrayList<>()).add(e[0]);
    }
    return g;
}
```

**Erreur fréquente :** oublier l'arête inverse dans un graphe non orienté.

## BFS, DFS et ordonnancement

Le **BFS** explore en cercles autour du départ, il trouve donc le moins d'étapes. Le **DFS** suit un chemin jusqu'au bout avant d'en essayer un autre. Un **tri topologique** ordonne les tâches pour que chacune vienne après ce dont elle a besoin.

### BFS / DFS sur graphes et grilles {#bfs-dfs-graphs-grids}

**Reconnaissez-les quand** vous voyez une grille, un réseau, des dépendances, « connecté », « atteignable », ou « plus
court chemin » avec des arêtes de même poids.

- **BFS** (file) : plus court chemin dans un graphe **non pondéré**, niveau par niveau.
- **DFS** (récursion ou pile) : composantes connexes, détection de cycle, exploration de tous les chemins.
- **Tri topologique** : un ordre qui respecte les dépendances.

**Modèle (BFS sur grille avec distance) :**

```java
static final int[][] DIRS = { {1, 0}, {-1, 0}, {0, 1}, {0, -1} };

int shortestPath(char[][] grid, int sr, int sc, int tr, int tc) {   // '#' = mur
    int rows = grid.length, cols = grid[0].length;
    int[][] dist = new int[rows][cols];
    for (int[] row : dist) Arrays.fill(row, -1);
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[] { sr, sc });
    dist[sr][sc] = 0;                                    // marquer visité à l'ajout dans la file, pas au retrait
    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        if (cur[0] == tr && cur[1] == tc) return dist[tr][tc];
        for (int[] d : DIRS) {
            int r = cur[0] + d[0], c = cur[1] + d[1];
            if (r < 0 || c < 0 || r >= rows || c >= cols || grid[r][c] == '#' || dist[r][c] != -1) continue;
            dist[r][c] = dist[cur[0]][cur[1]] + 1;
            queue.offer(new int[] { r, c });
        }
    }
    return -1;
}
// O(rows · cols) en temps et en mémoire
```

**Exemple résolu : course schedule (tri topologique, algorithme de Kahn).** Peut-on suivre tous les cours étant
donné des paires `[cours, prérequis]` ? Retourne un ordre, ou une liste vide s'il y a un cycle.

```java
List<Integer> courseOrder(int n, int[][] prereqs) {
    List<List<Integer>> next = new ArrayList<>();
    for (int i = 0; i < n; i++) next.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] p : prereqs) { next.get(p[1]).add(p[0]); indegree[p[0]]++; }

    Deque<Integer> ready = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indegree[i] == 0) ready.offer(i);
    List<Integer> order = new ArrayList<>();
    while (!ready.isEmpty()) {
        int c = ready.poll();
        order.add(c);
        for (int d : next.get(c)) if (--indegree[d] == 0) ready.offer(d);
    }
    return order.size() == n ? order : List.of();      // des restes = un cycle
}
// O(V + E)
```

**Pièges :** marquer visité au retrait en BFS (les nœuds sont ajoutés plusieurs fois) ; une récursion profonde sur une
grille 1000×1000 fait déborder la pile (passez à une pile explicite ou au BFS) ; des arêtes pondérées demandent
Dijkstra, pas un BFS.

**Pour aller plus loin :** rotting oranges (BFS multi-source), clone graph, word ladder, Pacific Atlantic water flow,
network delay time (Dijkstra).

#### Q38. 🟢 BFS ou DFS — quand utiliser chacun ? Résolvez « nombre d'îles ». {#bfs-dfs-each-solve-number}
**Réponse :** Le **BFS** (file) explore niveau par niveau, donc il trouve le **plus court chemin dans un graphe non
pondéré** (nombre minimal de coups, degrés de séparation). Le **DFS** (récursion ou pile explicite) va d'abord en
profondeur, adapté à l'exploration des composantes connexes, la détection de cycles, le tri topologique et le
backtracking. Les deux sont en O(V + E). Dans une grille, chaque case est un nœud avec jusqu'à quatre voisins ; marquez
les cases visitées pour éviter les boucles infinies. Pour des entrées profondes, préférez en Java une pile explicite ou
le BFS pour éviter un `StackOverflowError`.

**Exemple :**

```java
int numIslands(char[][] grid) {
    int count = 0;
    int[][] dirs = { {1,0}, {-1,0}, {0,1}, {0,-1} };
    for (int r = 0; r < grid.length; r++)
        for (int c = 0; c < grid[0].length; c++) {
            if (grid[r][c] != '1') continue;
            count++;
            Deque<int[]> queue = new ArrayDeque<>(List.of(new int[] { r, c }));
            grid[r][c] = '0';
            while (!queue.isEmpty()) {
                int[] cell = queue.poll();
                for (int[] d : dirs) {
                    int nr = cell[0] + d[0], nc = cell[1] + d[1];
                    if (nr >= 0 && nr < grid.length && nc >= 0 && nc < grid[0].length && grid[nr][nc] == '1') {
                        grid[nr][nc] = '0';
                        queue.offer(new int[] { nr, nc });
                    }
                }
            }
        }
    return count;
}
```

#### Q39. 🟡 Détecter un cycle dans un graphe orienté, et résoudre Word Ladder. {#detect-cycle-directed-graph-word-ladder}
**Réponse :** **Cycle dans un graphe orienté** : DFS à trois couleurs (0 = non visité, 1 = sur le chemin courant, 2 = terminé) ; rencontrer un nœud d'état 1 signifie un **arc retour**, donc un cycle. (Alternative : tri topologique de Kahn : si moins de V nœuds sont traités, il y a un cycle.) O(V+E).

```java
boolean hasCycle(Map<Integer, List<Integer>> g, int n) {
    int[] state = new int[n];
    for (int i = 0; i < n; i++) if (state[i] == 0 && dfs(g, i, state)) return true;
    return false;
}
boolean dfs(Map<Integer, List<Integer>> g, int u, int[] s) {
    s[u] = 1;
    for (int v : g.getOrDefault(u, List.of())) {
        if (s[v] == 1) return true;
        if (s[v] == 0 && dfs(g, v, s)) return true;
    }
    s[u] = 2;
    return false;
}
```
**Word Ladder** (transformation la plus courte, une lettre à la fois, chaque mot dans un dictionnaire) est un **plus court chemin dans un graphe non pondéré → BFS** : depuis le mot de départ, générer toutes les mutations d'une lettre, garder celles du dictionnaire (en les retirant pour les marquer visitées) et compter les niveaux BFS jusqu'à la cible ; renvoyer 0 si elle n'est jamais atteinte. Un BFS bidirectionnel divise la recherche par deux. O(N · L · 26) pour N mots de longueur L.

## Union-find

#### Q40. 🟡 Comment savoir si deux éléments sont dans le même groupe ? {#union-find-disjoint-set}
**Réponse :** **Union-find** donne un parent à chaque élément ; le sommet de la chaîne nomme le groupe. `union` fusionne deux groupes, `find` renvoie le sommet. Les deux sont presque O(1). Utile quand les liens arrivent un par un, ou pour détecter un cycle dans un graphe non orienté (`union` renvoie `false`).

```java
static final class UnionFind {
    private final int[] parent;
    int groups;

    UnionFind(int n) {
        parent = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        groups = n;
    }

    int find(int x) {
        while (parent[x] != x) x = parent[x] = parent[parent[x]];   // shorten the path
        return x;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                                 // already connected
        parent[ra] = rb;
        groups--;
        return true;
    }
}
```

**Erreur fréquente :** comparer `parent[a] == parent[b]` au lieu de `find(a) == find(b)`.

## Dijkstra

#### Q41. 🟡 Comment trouver le plus court chemin quand les arêtes ont des coûts différents ? {#dijkstra-weighted-shortest-path}
**Réponse :** Le BFS ne compte que les étapes. **Dijkstra** développe toujours le nœud connu le moins cher, avec un tas-min : O((V + E) log V). C'est ce que fait une application de cartes avec les temps de trajet. Il ne marche pas avec des coûts négatifs (utiliser Bellman-Ford).

```java
// edges.get(u) holds {neighbour, weight}; weights must not be negative
static int[] shortest(List<List<int[]>> edges, int start) {
    int[] dist = new int[edges.size()];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;
    PriorityQueue<int[]> heap = new PriorityQueue<>(Comparator.comparingInt(e -> e[1]));
    heap.add(new int[] { start, 0 });
    while (!heap.isEmpty()) {
        int[] cur = heap.poll();
        int u = cur[0];
        if (cur[1] > dist[u]) continue;                  // old entry, skip
        for (int[] e : edges.get(u)) {
            int d = dist[u] + e[1];
            if (d < dist[e[0]]) {
                dist[e[0]] = d;
                heap.add(new int[] { e[0], d });
            }
        }
    }
    return dist;
}
```

**Erreur fréquente :** ne pas ignorer les anciennes entrées du tas, ou l'utiliser avec des poids négatifs.

## 🏋️ Exercices

**Exercice 1.** Avec `n` personnes et des paires d'amitié, combien y a-t-il de groupes d'amis ?

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int groups(int n, int[][] pairs) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (int[] p : pairs) { g.get(p[0]).add(p[1]); g.get(p[1]).add(p[0]); }
    boolean[] seen = new boolean[n];
    int count = 0;
    for (int i = 0; i < n; i++)
        if (!seen[i]) { count++; visit(g, i, seen); }
    return count;
}
static void visit(List<List<Integer>> g, int u, boolean[] seen) {
    seen[u] = true;
    for (int v : g.get(u)) if (!seen[v]) visit(g, v, seen);
}
```

</details>

**Exercice 2.** Oranges pourries (0 vide, 1 fraîche, 2 pourrie) : chaque minute la pourriture gagne les voisines. Minutes avant qu'il n'en reste aucune fraîche, ou -1.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int rot(int[][] g) {
    Deque<int[]> q = new ArrayDeque<>();
    int fresh = 0, minutes = 0;
    for (int r = 0; r < g.length; r++)
        for (int c = 0; c < g[0].length; c++) {
            if (g[r][c] == 2) q.add(new int[]{r, c});
            if (g[r][c] == 1) fresh++;
        }
    int[][] dirs = { {1,0}, {-1,0}, {0,1}, {0,-1} };
    while (fresh > 0 && !q.isEmpty()) {
        minutes++;
        for (int size = q.size(); size > 0; size--) {
            int[] cur = q.poll();
            for (int[] d : dirs) {
                int r = cur[0] + d[0], c = cur[1] + d[1];
                if (r < 0 || c < 0 || r >= g.length || c >= g[0].length || g[r][c] != 1) continue;
                g[r][c] = 2; fresh--;
                q.add(new int[]{r, c});
            }
        }
    }
    return fresh == 0 ? minutes : -1;
}
```

</details>
