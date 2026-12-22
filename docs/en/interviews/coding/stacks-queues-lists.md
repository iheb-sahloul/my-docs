# Stacks, queues & linked lists

**In plain words:** a **stack** is a pile of plates (last in, first out). A **queue** is a line at a shop (first in, first out). A **linked list** is a treasure hunt: each clue says where the next one is.

**Use it when** you hear: "undo", "matching brackets", "next greater", "in arrival order", `ListNode`.

## Stacks

### Stack / monotonic stack {#stack-monotonic-stack}

**Recognise it when** the latest opened thing must be closed first (brackets, tags, undo), or you need the **next / previous
greater or smaller** element for each position.

**Worked example: balanced brackets.**

```java
boolean isBalanced(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    Map<Character, Character> open = Map.of(')', '(', ']', '[', '}', '{');
    for (char c : s.toCharArray()) {
        if (open.containsValue(c)) stack.push(c);
        else if (open.containsKey(c) && (stack.isEmpty() || stack.pop() != open.get(c))) return false;
    }
    return stack.isEmpty();
}
// "([]{})" -> true, "(]" -> false, "((" -> false
```

**Template (monotonic stack: next greater element).** Keep **indices** of elements still waiting for their answer;
the stack stays decreasing.

```java
int[] nextGreater(int[] a) {
    int[] res = new int[a.length];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();          // indices, values decreasing from bottom to top
    for (int i = 0; i < a.length; i++) {
        while (!stack.isEmpty() && a[stack.peek()] < a[i]) res[stack.pop()] = a[i];
        stack.push(i);
    }
    return res;
}
// [2, 1, 2, 4, 3] -> [4, 2, 4, -1, -1]. O(n): each index is pushed and popped once
```

**Worked example: daily temperatures** (days to wait for a warmer day): same loop, store `i - stack.pop()` instead
of `a[i]`.

**Pitfalls:** using `java.util.Stack` (synchronized, legacy: use `ArrayDeque`); `ArrayDeque` refuses `null`;
storing values when you need distances (store indices).

**More to practise:** min stack, evaluate reverse Polish notation, largest rectangle in histogram, simplify path, decode
string.

#### Q26. 🟢 Are the brackets in a string balanced (`()[]{}`)? {#brackets-string-balanced}
**Answer:** Use a `Deque<Character>` as a stack: push openers; on a closer, the stack must be non-empty and its top must match, else `false`. At the end the stack must be empty. O(n). Edge cases: empty string, only closers, odd length.

#### Q27. 🟢 Convert an infix expression to postfix (shunting-yard). {#infix-to-postfix-conversion}
**Answer:** Scan tokens left to right with an **operator stack**: operands go straight to the output; for an operator, pop operators of **higher or equal precedence** (for left-associative) to the output, then push it; `(` is pushed; `)` pops until `(`. At the end, pop everything. O(n).

```java
static String toPostfix(String expr) {
    Map<Character, Integer> prec = Map.of('+',1,'-',1,'*',2,'/',2,'^',3);
    StringBuilder out = new StringBuilder();
    Deque<Character> ops = new ArrayDeque<>();
    for (char c : expr.toCharArray()) {
        if (Character.isLetterOrDigit(c)) out.append(c);
        else if (c == '(') ops.push(c);
        else if (c == ')') { while (ops.peek() != '(') out.append(ops.pop()); ops.pop(); }
        else {                                   // operator
            while (!ops.isEmpty() && ops.peek() != '(' && 
                   (prec.get(ops.peek()) > prec.get(c) || (prec.get(ops.peek()) == prec.get(c) && c != '^')))
                out.append(ops.pop());
            ops.push(c);
        }
    }
    while (!ops.isEmpty()) out.append(ops.pop());
    return out.toString();
}
// "a+b*(c-d)" -> "abcd-*+"
```
`^` is right-associative, hence the `c != '^'` check. Evaluate postfix with a single operand stack.

## Queues

#### Q28. 🟢 Implement a queue with two stacks, and a stack that returns its minimum in O(1) (min-stack). {#stack-queue-two-stack-queue-min-stack}
**Answer:** **Two-stack queue**: push onto `in`, and transfer to `out` only when `out` is empty; each element moves from one to the other once, so O(1) **amortized**. **Min-stack**: a second stack keeps only the successive minima; push onto it when `x <=` the current minimum (the `<=` handles duplicates of the minimum). Use `ArrayDeque` rather than `Stack`, which is synchronized and inherited from `Vector`.

**Example:**

```java
static final class TwoStackQueue<E> {
    private final Deque<E> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void offer(E e) { in.push(e); }
    E poll() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());  // transfer only when out is empty
        return out.poll();                                              // null if the queue is empty
    }
}

static final class MinStack {
    private final Deque<Integer> stack = new ArrayDeque<>(), mins = new ArrayDeque<>();
    void push(int x) {
        stack.push(x);
        if (mins.isEmpty() || x <= mins.peek()) mins.push(x);   // <= : handles duplicates of the minimum
    }
    int pop() {
        int x = stack.pop();
        if (x == mins.peek()) mins.pop();
        return x;
    }
    int min() { return mins.peek(); }                           // O(1)
}
```

## Linked lists

### Linked lists {#linked-lists}

**Recognise it when** the input is a `ListNode`. Draw the pointers; most bugs are a lost `next`.

```java
class ListNode { int val; ListNode next; ListNode(int v, ListNode n) { val = v; next = n; } }
```

**Worked example: reverse a list.** Three pointers: `prev`, `cur`, `next`.

```java
ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;   // save before overwriting
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}
// 1->2->3 -> 3->2->1. O(n) time, O(1) space
```

**Worked example: remove the N-th node from the end.** Move `fast` N steps ahead, then move both.

```java
ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head), fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;
    while (fast != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

**Pitfalls:** losing the rest of the list by overwriting `next` first; forgetting the head can change (use a dummy);
null checks on `n` larger than the length.

**More to practise:** reorder list, add two numbers, intersection of two lists, copy list with random pointer, LRU cache
([Live Coding Q52](design-concurrency.md#implement-lru-cache-o-1)).

#### Q29. 🟢 Reverse a singly linked list. {#reverse-singly-linked-list}
**Answer:** Iterate with three pointers: `prev = null`, `cur = head`; in the loop save `next = cur.next`, set `cur.next = prev`, advance `prev = cur`, `cur = next`; return `prev`. O(n) time, O(1) space. The recursive version is O(n) stack, so mention the depth risk.

#### Q30. 🟢 Linked lists: detect a cycle (Floyd), find the middle, merge two sorted lists. {#linked-list-cycle-middle-merge}
**Answer:** **Floyd** (tortoise and hare): two pointers, one advancing by 1 and the other by 2; if they meet, there is a cycle. O(n) time, O(1) memory. The same pattern gives the **middle** (when the fast pointer reaches the end, the slow one is at the middle). For the **merge**, a sentinel node removes the special case for the head. An alternative to Floyd is storing visited nodes in a `HashSet`: simpler but O(n) memory; it is the naive answer to give first.

**Example:**

```java
static final class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

static boolean hasCycle(ListNode head) {          // Floyd (tortoise and hare): O(n), O(1)
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}

static ListNode middle(ListNode head) {           // even length: returns the second middle
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}

static ListNode mergeLists(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;   // sentinel node: no special case for the head
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; } else { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = a != null ? a : b;
    return dummy.next;
}
```

See also Q29 for reversing a list.

## 🏋️ Exercises

**Exercise 1.** Evaluate a postfix expression such as `["2","1","+","3","*"]` (result: 9).

<details markdown="1">
<summary>Show solution</summary>

```java
static int eval(String[] tokens) {
    Deque<Integer> st = new ArrayDeque<>();
    for (String t : tokens) {
        switch (t) {
            case "+" -> st.push(st.pop() + st.pop());
            case "*" -> st.push(st.pop() * st.pop());
            case "-" -> { int b = st.pop(), a = st.pop(); st.push(a - b); }
            case "/" -> { int b = st.pop(), a = st.pop(); st.push(a / b); }
            default -> st.push(Integer.parseInt(t));
        }
    }
    return st.pop();
}
```

</details>

**Exercise 2.** For each day, how many days until a warmer temperature (0 if never)?

<details markdown="1">
<summary>Show solution</summary>

```java
static int[] warmer(int[] t) {
    int[] res = new int[t.length];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < t.length; i++) {
        while (!st.isEmpty() && t[st.peek()] < t[i]) { int j = st.pop(); res[j] = i - j; }
        st.push(i);
    }
    return res;
}
```

</details>
