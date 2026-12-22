# Arbres & tas

**En mots simples :** un **arbre** ressemble à un arbre généalogique : chaque nœud a des enfants. Un **arbre binaire de recherche (BST)** garde les petites valeurs à gauche, les grandes à droite. Un **tas** donne toujours en premier le plus petit (ou le plus grand). Un **trie** range les mots lettre par lettre.

**Dans la vraie vie :** les dossiers de votre ordinateur (arbre), la file des urgences (tas), la saisie automatique d'un téléphone (trie).

**À utiliser quand** vous entendez : « profondeur », « chemin », « ancêtre », « niveau par niveau », « top K », « commence par ».

## Arbres binaires

### Arbres {#trees}

**Reconnaissez-les quand** vous voyez un arbre binaire, un ABR, une profondeur, des chemins, des ancêtres. La plupart
des réponses sont un **DFS récursif** qui renvoie quelque chose de chaque sous-arbre, ou un **BFS** pour les
questions niveau par niveau.

```java
record TreeNode(int val, TreeNode left, TreeNode right) {}
```

**Modèle (post-ordre : combiner les réponses des enfants).**

```java
int maxDepth(TreeNode node) {
    if (node == null) return 0;                                   // cas de base
    return 1 + Math.max(maxDepth(node.left()), maxDepth(node.right()));
}
```

**Exemple résolu : parcours par niveaux (BFS).**

```java
List<List<Integer>> levels(TreeNode root) {
    List<List<Integer>> out = new ArrayList<>();
    if (root == null) return out;
    Deque<TreeNode> queue = new ArrayDeque<>(List.of(root));
    while (!queue.isEmpty()) {
        List<Integer> level = new ArrayList<>();
        for (int size = queue.size(); size > 0; size--) {   // figer d'abord la taille du niveau
            TreeNode n = queue.poll();
            level.add(n.val());
            if (n.left() != null) queue.offer(n.left());
            if (n.right() != null) queue.offer(n.right());
        }
        out.add(level);
    }
    return out;
}
```

**Exemple résolu : diamètre (réponse ≠ valeur de retour).** La récursion renvoie la profondeur, mais met à jour un
meilleur global avec « profondeur gauche + profondeur droite » à chaque nœud.

```java
int best = 0;
int diameter(TreeNode root) { depth(root); return best; }
int depth(TreeNode n) {
    if (n == null) return 0;
    int l = depth(n.left()), r = depth(n.right());
    best = Math.max(best, l + r);
    return 1 + Math.max(l, r);
}
```

**Pièges :** valider un ABR avec des bornes `int` échoue sur des nœuds `Integer.MIN_VALUE` (utilisez `long` ou des
bornes nullables) ; profondeur de récursion sur un arbre dégénéré (en forme de liste) ; confondre pré/in/post-ordre
(le parcours infixe d'un ABR est trié).

**Pour aller plus loin :** invert binary tree, lowest common ancestor, path sum, serialize/deserialize, K-th smallest in
a BST.

#### Q32. 🟢 Parcours d'un arbre binaire (préfixe, infixe, suffixe, récursifs et itératifs), hauteur, validation d'un BST et plus petit ancêtre commun. {#binary-tree-traversals-height-bst-lca}
**Réponse :** Préfixe = racine, gauche, droite ; infixe = gauche, racine, droite (ordre **trié** pour un BST) ; suffixe = gauche, droite, racine. La version itérative remplace la pile d'appels par un `ArrayDeque` (le suffixe s'obtient en faisant un préfixe « racine, droite, gauche » puis en retournant le résultat). Toutes ces opérations sont en O(n). Pour valider un BST, on propage des **bornes** (min, max) vers le bas ; le plus petit ancêtre commun (LCA) est le premier nœud qui voit p et q de part et d'autre.

**Exemple :**

```java
record Node(int val, Node left, Node right) {
    Node(int val) { this(val, null, null); }
}

static void preorder(Node n, List<Integer> out) {      // racine, gauche, droite
    if (n == null) return;
    out.add(n.val());
    preorder(n.left(), out);
    preorder(n.right(), out);
}

static void inorder(Node n, List<Integer> out) {       // gauche, racine, droite : ordre trié pour un BST
    if (n == null) return;
    inorder(n.left(), out);
    out.add(n.val());
    inorder(n.right(), out);
}

static void postorder(Node n, List<Integer> out) {     // gauche, droite, racine
    if (n == null) return;
    postorder(n.left(), out);
    postorder(n.right(), out);
    out.add(n.val());
}

static List<Integer> preorderIterative(Node root) {
    List<Integer> out = new ArrayList<>();
    Deque<Node> stack = new ArrayDeque<>();
    if (root != null) stack.push(root);
    while (!stack.isEmpty()) {
        Node n = stack.pop();
        out.add(n.val());
        if (n.right() != null) stack.push(n.right());   // droite d'abord, pour dépiler la gauche en premier
        if (n.left() != null) stack.push(n.left());
    }
    return out;
}

static List<Integer> inorderIterative(Node root) {
    List<Integer> out = new ArrayList<>();
    Deque<Node> stack = new ArrayDeque<>();
    Node cur = root;
    while (cur != null || !stack.isEmpty()) {
        while (cur != null) { stack.push(cur); cur = cur.left(); }  // descendre tout à gauche
        cur = stack.pop();
        out.add(cur.val());
        cur = cur.right();
    }
    return out;
}

static List<Integer> postorderIterative(Node root) {    // préfixe inversé (racine, droite, gauche), puis on retourne
    List<Integer> out = new ArrayList<>();
    Deque<Node> stack = new ArrayDeque<>();
    if (root != null) stack.push(root);
    while (!stack.isEmpty()) {
        Node n = stack.pop();
        out.add(n.val());
        if (n.left() != null) stack.push(n.left());
        if (n.right() != null) stack.push(n.right());
    }
    Collections.reverse(out);
    return out;
}

static int height(Node n) { return n == null ? 0 : 1 + Math.max(height(n.left()), height(n.right())); }

static boolean isBst(Node n) { return isBst(n, Long.MIN_VALUE, Long.MAX_VALUE); }
private static boolean isBst(Node n, long min, long max) {  // bornes exclusives, en long pour accepter Integer.MIN_VALUE
    if (n == null) return true;
    if (n.val() <= min || n.val() >= max) return false;
    return isBst(n.left(), min, n.val()) && isBst(n.right(), n.val(), max);
}

static Node lca(Node root, Node p, Node q) {           // arbre binaire quelconque, O(n)
    if (root == null || root == p || root == q) return root;
    Node l = lca(root.left(), p, q), r = lca(root.right(), p, q);
    if (l != null && r != null) return root;           // p et q sont de part et d'autre
    return l != null ? l : r;
}
```

**Pourquoi c'est un piège :** pour `isBst`, comparer chaque nœud seulement à ses enfants directs est faux (un petit-enfant peut violer la borne de la racine). Pour un BST, le LCA se trouve en O(h) : descendre à gauche si p et q sont plus petits que le nœud, à droite s'ils sont plus grands, sinon le nœud courant est la réponse.

## Modifier un BST

#### Q33. 🟡 Comment insérer et supprimer dans un arbre binaire de recherche ? {#bst-insert-delete}
**Réponse :** **Insertion :** aller à gauche ou à droite jusqu'à une place vide. **Suppression :** sans enfant ou avec un seul, remplacer le nœud par cet enfant ; avec deux, copier la plus petite valeur du côté droit dans le nœud, puis supprimer cette valeur. Coût O(hauteur) : O(log n) si équilibré, O(n) si l'arbre ressemble à une liste. En vrai code, utilisez `TreeMap`.

```java
static final class Tree {
    int val; Tree left, right;
    Tree(int val) { this.val = val; }
}

static Tree insert(Tree root, int x) {
    if (root == null) return new Tree(x);
    if (x < root.val) root.left = insert(root.left, x);
    else if (x > root.val) root.right = insert(root.right, x);
    return root;                                          // duplicates are ignored
}

static Tree delete(Tree root, int x) {
    if (root == null) return null;
    if (x < root.val) root.left = delete(root.left, x);
    else if (x > root.val) root.right = delete(root.right, x);
    else {
        if (root.left == null) return root.right;         // 0 or 1 child
        if (root.right == null) return root.left;
        Tree next = root.right;                           // 2 children: smallest on the right
        while (next.left != null) next = next.left;
        root.val = next.val;
        root.right = delete(root.right, next.val);
    }
    return root;
}
```

**Erreur fréquente :** ne pas réaffecter le résultat (`root.left = insert(root.left, x)`).

## Tries

#### Q34. 🟡 Qu'est-ce qu'un trie et quand l'utiliser ? {#trie-prefix-tree}
**Réponse :** Un arbre où chaque pas est une lettre, avec un drapeau qui marque la fin d'un mot. Chercher un mot ou un préfixe coûte O(longueur), quel que soit le nombre de mots. Pour la saisie automatique et les dictionnaires ; un `HashSet` ne sait pas répondre « quels mots commencent par… ».

```java
static final class Trie {
    private final Map<Character, Trie> next = new HashMap<>();
    private boolean isWord;

    void add(String word) {
        Trie node = this;
        for (char c : word.toCharArray()) node = node.next.computeIfAbsent(c, k -> new Trie());
        node.isWord = true;
    }

    boolean contains(String word) { Trie n = find(word); return n != null && n.isWord; }

    boolean startsWith(String prefix) { return find(prefix) != null; }

    private Trie find(String s) {
        Trie node = this;
        for (int i = 0; node != null && i < s.length(); i++) node = node.next.get(s.charAt(i));
        return node;
    }
}
```

**Erreur fréquente :** oublier le drapeau de fin de mot : « car » semble présent parce que « cart » l'est.

## Tas

### Tas / top K {#heap-top-k}

**Reconnaissez-le quand** il faut les K plus grands/petits/fréquents, le K-ième élément, fusionner K sources triées,
ou toujours « le prochain plus petit » dans un ensemble qui change.

**Règle :** pour les K **plus grands**, gardez un **tas-min de taille K** et évincez le plus petit. O(n log K), pas
O(n log n).

**Pièges :** itérer sur une `PriorityQueue` ne donne **pas** l'ordre trié (seul `poll` le fait) ; un tas-max via
`a - b` inversé déborde (utilisez `Comparator.reverseOrder()`) ; l'alternative « tout trier » convient pour un petit
n, dites-le.

**Pour aller plus loin :** K-th largest element, K closest points to origin, find median from data stream (deux tas),
task scheduler, reorganize string.

#### Q35. 🟢 Quand un tas est-il le bon outil ? Résolvez « top K éléments les plus fréquents ». {#heap-right-tool-solve-top}
**Réponse :** Utilisez un tas quand vous avez besoin à répétition du plus petit ou du plus grand élément d'un ensemble
qui change : top K, fusion de K listes, ordonnancement, Dijkstra. Pour le top K parmi n, gardez un **tas min de taille
K** : insérez chaque candidat et retirez le minimum quand la taille dépasse K. C'est O(n log K) en temps et O(K) pour
le tas, mieux que trier tout (O(n log n)) quand K est petit.

**Exemple :**

```java
List<Integer> topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    PriorityQueue<Map.Entry<Integer, Integer>> heap =
        new PriorityQueue<>(Map.Entry.comparingByValue());          // tas min par fréquence
    for (var e : freq.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();
    }
    return heap.stream().map(Map.Entry::getKey).toList();
}
```

#### Q36. 🟡 Fusionner K listes triées, trouver le Kième plus grand dans un flux, et la médiane d'un flux de données. {#merge-k-sorted-lists-kth-largest-median-stream}
**Réponse :** Les trois utilisent des **tas**. **Fusion de K listes triées** : un min-heap contient la tête courante de chaque liste ; extraire la plus petite, l'ajouter, empiler son successeur : O(N log K) pour N nœuds au total.

```java
ListNode mergeK(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>(Comparator.comparingInt(n -> n.val));
    for (ListNode l : lists) if (l != null) pq.add(l);
    ListNode dummy = new ListNode(0), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode n = pq.poll();
        tail = tail.next = n;
        if (n.next != null) pq.add(n.next);
    }
    return dummy.next;
}
```
**Kième plus grand dans un flux** : garder un **min-heap de taille k** ; `add(x)` : empiler, et si la taille dépasse k retirer la tête ; la racine est la réponse : O(log k) par élément. **Médiane d'un flux** : deux tas, un **max-heap pour la moitié basse** et un **min-heap pour la moitié haute**, de tailles différant d'au plus 1 ; ajouter à la moitié basse, déplacer son maximum vers la haute, rééquilibrer ; la médiane est la racine du plus gros tas ou la moyenne des deux racines : O(log n) l'insertion, O(1) la médiane.

## 🏋️ Exercices

**Exercice 1.** Inversez un arbre binaire en miroir (échangez gauche et droite partout).

<details markdown="1">
<summary>Voir la solution</summary>

```java
static final class Node {
    int val; Node left, right;
    Node(int val) { this.val = val; }
    Node(int val, Node left, Node right) { this.val = val; this.left = left; this.right = right; }
}
static Node invert(Node n) {
    if (n == null) return null;
    Node tmp = n.left;
    n.left = invert(n.right);
    n.right = invert(tmp);
    return n;
}
```

</details>

**Exercice 2.** Cassez sans cesse les deux pierres les plus lourdes ; la différence revient dans le tas. Quel est le dernier poids ?

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int lastStone(int[] stones) {
    PriorityQueue<Integer> heap = new PriorityQueue<>(Comparator.reverseOrder());
    for (int s : stones) heap.add(s);
    while (heap.size() > 1) {
        int diff = heap.poll() - heap.poll();
        if (diff > 0) heap.add(diff);
    }
    return heap.isEmpty() ? 0 : heap.peek();
}
```

</details>
