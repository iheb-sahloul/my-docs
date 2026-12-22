# Trees & heaps

**In plain words:** a **tree** is a family tree: each node has children. A **binary search tree (BST)** keeps smaller values on the left, bigger on the right. A **heap** always gives you the smallest (or biggest) item first. A **trie** stores words letter by letter.

**Real life:** folders on your computer (tree), a hospital emergency queue (heap), phone autocomplete (trie).

**Use it when** you hear: "depth", "path", "ancestor", "level by level", "top K", "starts with".

## Binary trees

### Trees {#trees}

**Recognise it when** you see a binary tree, BST, depth, paths, ancestors. Most answers are a **recursive DFS** that
returns something from each subtree, or a **BFS** for level-by-level questions.

```java
record TreeNode(int val, TreeNode left, TreeNode right) {}
```

**Template (post-order: combine children's answers).**

```java
int maxDepth(TreeNode node) {
    if (node == null) return 0;                                   // base case
    return 1 + Math.max(maxDepth(node.left()), maxDepth(node.right()));
}
```

**Worked example: level-order traversal (BFS).**

```java
List<List<Integer>> levels(TreeNode root) {
    List<List<Integer>> out = new ArrayList<>();
    if (root == null) return out;
    Deque<TreeNode> queue = new ArrayDeque<>(List.of(root));
    while (!queue.isEmpty()) {
        List<Integer> level = new ArrayList<>();
        for (int size = queue.size(); size > 0; size--) {   // freeze the level size first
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

**Worked example: diameter (answer ≠ return value).** The recursion returns the depth, but updates a global best
with "left depth + right depth" at each node.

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

**Pitfalls:** BST validation with `int` bounds fails on `Integer.MIN_VALUE` nodes (use `long` or nullable bounds);
recursion depth on a degenerate (list-shaped) tree; mixing up pre/in/post-order (in-order of a BST is sorted).

**More to practise:** invert binary tree, lowest common ancestor, path sum, serialize/deserialize, K-th smallest in a BST.

#### Q32. 🟢 Binary tree traversals (pre-, in-, post-order, recursive and iterative), height, BST validation and lowest common ancestor. {#binary-tree-traversals-height-bst-lca}
**Answer:** Preorder = root, left, right; inorder = left, root, right (**sorted** order for a BST); postorder = left, right, root. The iterative version replaces the call stack with an `ArrayDeque` (postorder is obtained by doing a "root, right, left" preorder and reversing the result). All of these are O(n). To validate a BST, pass **bounds** (min, max) down the tree; the lowest common ancestor (LCA) is the first node that sees p and q on opposite sides.

**Example:**

```java
record Node(int val, Node left, Node right) {
    Node(int val) { this(val, null, null); }
}

static void preorder(Node n, List<Integer> out) {      // root, left, right
    if (n == null) return;
    out.add(n.val());
    preorder(n.left(), out);
    preorder(n.right(), out);
}

static void inorder(Node n, List<Integer> out) {       // left, root, right: sorted order for a BST
    if (n == null) return;
    inorder(n.left(), out);
    out.add(n.val());
    inorder(n.right(), out);
}

static void postorder(Node n, List<Integer> out) {     // left, right, root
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
        if (n.right() != null) stack.push(n.right());   // right first, so the left is popped first
        if (n.left() != null) stack.push(n.left());
    }
    return out;
}

static List<Integer> inorderIterative(Node root) {
    List<Integer> out = new ArrayList<>();
    Deque<Node> stack = new ArrayDeque<>();
    Node cur = root;
    while (cur != null || !stack.isEmpty()) {
        while (cur != null) { stack.push(cur); cur = cur.left(); }  // go all the way left
        cur = stack.pop();
        out.add(cur.val());
        cur = cur.right();
    }
    return out;
}

static List<Integer> postorderIterative(Node root) {    // reversed preorder (root, right, left), then reverse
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
private static boolean isBst(Node n, long min, long max) {  // exclusive bounds, as long to accept Integer.MIN_VALUE
    if (n == null) return true;
    if (n.val() <= min || n.val() >= max) return false;
    return isBst(n.left(), min, n.val()) && isBst(n.right(), n.val(), max);
}

static Node lca(Node root, Node p, Node q) {           // any binary tree, O(n)
    if (root == null || root == p || root == q) return root;
    Node l = lca(root.left(), p, q), r = lca(root.right(), p, q);
    if (l != null && r != null) return root;           // p and q are on opposite sides
    return l != null ? l : r;
}
```

**Why it's a trap:** for `isBst`, comparing each node only to its direct children is wrong (a grandchild can violate the root's bound). For a BST, the LCA is found in O(h): go left if p and q are both smaller than the node, right if both are larger, otherwise the current node is the answer.

## Changing a BST

#### Q33. 🟡 How do you insert and delete in a binary search tree? {#bst-insert-delete}
**Answer:** **Insert:** go left or right until you find an empty place. **Delete:** with no child or one child, replace the node by that child; with two children, copy the smallest value of the right side into the node, then delete that value. Cost O(height): O(log n) if balanced, O(n) if the tree looks like a list. In real code use `TreeMap`.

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

**Common mistake:** not assigning the result back (`root.left = insert(root.left, x)`).

## Tries

#### Q34. 🟡 What is a trie and when do you use it? {#trie-prefix-tree}
**Answer:** A tree where each step is one letter, and a flag marks the end of a word. Looking up a word or a prefix costs O(length), however many words are stored. Use it for autocomplete and dictionary problems; a `HashSet` cannot answer "which words start with…".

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

**Common mistake:** forgetting the end-of-word flag, so "car" looks present because "cart" is.

## Heaps

### Heap / top K {#heap-top-k}

**Recognise it when** you need the K largest/smallest/most frequent, the K-th element, to merge K sorted sources, or
always "the next smallest" in a changing set.

**Rule:** for the top K **largest**, keep a **min-heap of size K** and evict the smallest. O(n log K), not O(n log n).

**Pitfalls:** iterating a `PriorityQueue` is **not** sorted order (only `poll` is); max-heap via `a - b` reversed
overflows (use `Comparator.reverseOrder()`); the alternative "sort everything" is fine for small n, say it.

**More to practise:** K-th largest element, K closest points to origin, find median from data stream (two heaps), task
scheduler, reorganize string.

#### Q35. 🟢 When is a heap the right tool? Solve "top K frequent elements". {#heap-right-tool-solve-top}
**Answer:** Use a heap when you repeatedly need the smallest or largest item of a changing set: top K, K-way merge,
scheduling, Dijkstra. For top K out of n, keep a **min-heap of size K**: push each candidate and pop when the size
exceeds K. That's O(n log K) time and O(K) heap space, better than sorting everything (O(n log n)) when K is small.

**Example:**

```java
List<Integer> topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    PriorityQueue<Map.Entry<Integer, Integer>> heap =
        new PriorityQueue<>(Map.Entry.comparingByValue());          // min-heap by count
    for (var e : freq.entrySet()) {
        heap.offer(e);
        if (heap.size() > k) heap.poll();
    }
    return heap.stream().map(Map.Entry::getKey).toList();
}
```

#### Q36. 🟡 Merge K sorted lists, find the Kth largest in a stream, and the median from a data stream. {#merge-k-sorted-lists-kth-largest-median-stream}
**Answer:** All three use **heaps**. **Merge K sorted lists**: a min-heap holds the current head of each list; poll the smallest, append it, push its successor: O(N log K) for N total nodes.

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
**Kth largest in a stream**: keep a **min-heap of size k**; `add(x)`: push, and if size > k poll; the root is the answer: O(log k) per element. **Median of a stream**: two heaps, a **max-heap for the lower half** and a **min-heap for the upper half**, sizes differing by at most 1; add to the lower heap, move its max to the upper, rebalance; the median is the root of the larger heap or the mean of both roots: O(log n) insert, O(1) median.

## 🏋️ Exercises

**Exercise 1.** Mirror a binary tree (swap left and right everywhere).

<details markdown="1">
<summary>Show solution</summary>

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

**Exercise 2.** Repeatedly smash the two heaviest stones; the difference goes back. What is the last weight?

<details markdown="1">
<summary>Show solution</summary>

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
