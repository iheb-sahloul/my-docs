# Graphs

**In plain words:** a graph is dots (**nodes**) joined by lines (**edges**). A grid is a graph too: each cell touches its neighbours.

**Real life:** a metro map, friends on a social network, tasks that must be done before others.

**Use it when** you hear: "connected", "shortest path", "depends on", "islands", "network".

## Representing a graph

#### Q37. 🟢 How do you store a graph in code? {#graph-representation}
**Answer:** Usually an **adjacency list**: for each node, the list of its neighbours. Memory O(V + E). A matrix `boolean[V][V]` answers "are they linked?" in O(1) but costs O(V²). A **directed** edge goes one way (follows), an **undirected** one both ways (friends).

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

**Common mistake:** forgetting the reverse edge in an undirected graph.

## BFS, DFS and ordering

**BFS** explores in rings around the start, so it finds the fewest steps. **DFS** follows one path to the end before trying another. A **topological sort** orders tasks so that each comes after what it needs.

### BFS / DFS on graphs and grids {#bfs-dfs-graphs-grids}

**Recognise it when** you see a grid, a network, dependencies, "connected", "reachable", or "shortest path" with
equal edge weights.

- **BFS** (queue): shortest path in an **unweighted** graph, level by level.
- **DFS** (recursion or stack): connected components, cycle detection, exploring all paths.
- **Topological sort**: an order that respects dependencies.

**Template (grid BFS with distance):**

```java
static final int[][] DIRS = { {1, 0}, {-1, 0}, {0, 1}, {0, -1} };

int shortestPath(char[][] grid, int sr, int sc, int tr, int tc) {   // '#' = wall
    int rows = grid.length, cols = grid[0].length;
    int[][] dist = new int[rows][cols];
    for (int[] row : dist) Arrays.fill(row, -1);
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[] { sr, sc });
    dist[sr][sc] = 0;                                    // mark visited when enqueued, not when polled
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
// O(rows · cols) time and space
```

**Worked example: course schedule (topological sort, Kahn's algorithm).** Can all courses be finished given
`[course, prerequisite]` pairs? Return an order or an empty list if there is a cycle.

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
    return order.size() == n ? order : List.of();      // leftovers = a cycle
}
// O(V + E)
```

**Pitfalls:** marking visited on poll in BFS (nodes get enqueued many times); deep recursion on a 1000×1000 grid
overflows the stack (switch to an explicit stack or BFS); weighted edges need Dijkstra, not BFS.

**More to practise:** rotting oranges (multi-source BFS), clone graph, word ladder, Pacific Atlantic water flow, network
delay time (Dijkstra).

#### Q38. 🟢 BFS vs DFS — when do you use each? Solve "number of islands". {#bfs-dfs-each-solve-number}
**Answer:** **BFS** (queue) explores level by level, so it finds the **shortest path in an unweighted graph** (minimum
moves, degrees of separation). **DFS** (recursion or explicit stack) goes deep first, suited to exploring connected
components, detecting cycles, topological sort and backtracking. Both are O(V + E). For a grid, each cell is a node
with up to four neighbours; mark cells as visited to avoid infinite loops. For deep inputs, prefer an explicit stack
or BFS in Java to avoid `StackOverflowError`.

**Example:**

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

#### Q39. 🟡 Detect a cycle in a directed graph, and solve Word Ladder. {#detect-cycle-directed-graph-word-ladder}
**Answer:** **Cycle in a directed graph**: DFS with three colours (0 = unvisited, 1 = on the current path, 2 = done); meeting a node with state 1 means a **back edge**, i.e. a cycle. (Alternative: Kahn's topological sort: if fewer than V nodes are processed, there is a cycle.) O(V+E).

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
**Word Ladder** (shortest transformation, one letter at a time, each word in a dictionary) is a **shortest path in an unweighted graph → BFS**: from the start word, generate every one-letter mutation, keep those in the dictionary set (removing them to mark them visited), and count BFS levels until the target is reached; return 0 if it never is. Bidirectional BFS halves the search. O(N · L · 26) for N words of length L.

## Union-find

#### Q40. 🟡 How do you know whether two items are in the same group? {#union-find-disjoint-set}
**Answer:** **Union-find** gives each item a parent; the top of the chain names the group. `union` joins two groups, `find` returns the top. Both are almost O(1). Use it when links arrive one by one, or to detect a cycle in an undirected graph (`union` returns `false`).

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

**Common mistake:** comparing `parent[a] == parent[b]` instead of `find(a) == find(b)`.

## Dijkstra

#### Q41. 🟡 How do you find the shortest path when edges have different costs? {#dijkstra-weighted-shortest-path}
**Answer:** BFS counts steps only. **Dijkstra** always expands the cheapest known node next, using a min-heap: O((V + E) log V). It is what a map app does with travel times. It does not work with negative costs (use Bellman-Ford).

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

**Common mistake:** not skipping old heap entries, or using it with negative weights.

## 🏋️ Exercises

**Exercise 1.** Given `n` people and friendship pairs, how many friend groups are there?

<details markdown="1">
<summary>Show solution</summary>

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

**Exercise 2.** Rotting oranges (0 empty, 1 fresh, 2 rotten): each minute rot spreads to neighbours. Minutes until none is fresh, or -1.

<details markdown="1">
<summary>Show solution</summary>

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
