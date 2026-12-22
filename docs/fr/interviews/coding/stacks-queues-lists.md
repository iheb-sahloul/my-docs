# Piles, files & listes chaînées

**En mots simples :** une **pile** est une pile d'assiettes (dernier entré, premier sorti). Une **file** est la queue d'un magasin (premier entré, premier sorti). Une **liste chaînée** est une chasse au trésor : chaque indice dit où est le suivant.

**À utiliser quand** vous entendez : « annuler », « parenthèses », « prochain plus grand », « dans l'ordre d'arrivée », `ListNode`.

## Piles

### Pile / pile monotone {#stack-monotonic-stack}

**Reconnaissez-la quand** le dernier élément ouvert doit être fermé en premier (parenthèses, balises, annuler), ou
qu'il faut l'élément **suivant / précédent plus grand ou plus petit** pour chaque position.

**Exemple résolu : parenthèses équilibrées.**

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

**Modèle (pile monotone : élément suivant plus grand).** On garde les **indices** des éléments qui attendent encore
leur réponse ; la pile reste décroissante.

```java
int[] nextGreater(int[] a) {
    int[] res = new int[a.length];
    Arrays.fill(res, -1);
    Deque<Integer> stack = new ArrayDeque<>();          // indices, valeurs décroissantes du bas vers le haut
    for (int i = 0; i < a.length; i++) {
        while (!stack.isEmpty() && a[stack.peek()] < a[i]) res[stack.pop()] = a[i];
        stack.push(i);
    }
    return res;
}
// [2, 1, 2, 4, 3] -> [4, 2, 4, -1, -1]. O(n) : chaque indice est empilé et dépilé une fois
```

**Exemple résolu : daily temperatures** (jours à attendre avant un jour plus chaud) : même boucle, stockez
`i - stack.pop()` au lieu de `a[i]`.

**Pièges :** utiliser `java.util.Stack` (synchronisé, historique : utilisez `ArrayDeque`) ; `ArrayDeque` refuse
`null` ; stocker les valeurs quand il faut des distances (stockez les indices).

**Pour aller plus loin :** min stack, evaluate reverse Polish notation, largest rectangle in histogram, simplify path,
decode string.

#### Q26. 🟢 Les parenthèses d'une chaîne sont-elles équilibrées (`()[]{}`) ? {#brackets-string-balanced}
**Réponse :** Utilisez un `Deque<Character>` comme pile : empilez les ouvrantes ; sur une fermante, la pile doit être non vide et son sommet correspondre, sinon `false`. À la fin la pile doit être vide. O(n). Cas limites : chaîne vide, uniquement des fermantes, longueur impaire.

#### Q27. 🟢 Convertir une expression infixe en postfixe (shunting-yard). {#infix-to-postfix-conversion}
**Réponse :** Parcourir les jetons de gauche à droite avec une **pile d'opérateurs** : les opérandes vont directement en sortie ; pour un opérateur, dépiler vers la sortie ceux de **priorité supérieure ou égale** (associatifs à gauche) puis l'empiler ; `(` est empilée ; `)` dépile jusqu'à `(`. À la fin, tout dépiler. O(n).

```java
static String toPostfix(String expr) {
    Map<Character, Integer> prec = Map.of('+',1,'-',1,'*',2,'/',2,'^',3);
    StringBuilder out = new StringBuilder();
    Deque<Character> ops = new ArrayDeque<>();
    for (char c : expr.toCharArray()) {
        if (Character.isLetterOrDigit(c)) out.append(c);
        else if (c == '(') ops.push(c);
        else if (c == ')') { while (ops.peek() != '(') out.append(ops.pop()); ops.pop(); }
        else {                                   // opérateur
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
`^` est associatif à droite, d'où le test `c != '^'`. Évaluer le postfixe avec une seule pile d'opérandes.

## Files

#### Q28. 🟢 Implémentez une file avec deux piles, et une pile qui renvoie son minimum en O(1) (min-stack). {#stack-queue-two-stack-queue-min-stack}
**Réponse :** **File à deux piles** : on empile dans `in`, et on ne transfère vers `out` que lorsque `out` est vide ; chaque élément passe une seule fois de l'une à l'autre, donc O(1) **amorti**. **Min-stack** : une seconde pile ne garde que les minima successifs ; on y empile quand `x <=` au minimum courant (le `<=` gère les doublons du minimum). Utiliser `ArrayDeque` plutôt que `Stack`, synchronisée et héritée de `Vector`.

**Exemple :**

```java
static final class TwoStackQueue<E> {
    private final Deque<E> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void offer(E e) { in.push(e); }
    E poll() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());  // transfert seulement quand out est vide
        return out.poll();                                              // null si la file est vide
    }
}

static final class MinStack {
    private final Deque<Integer> stack = new ArrayDeque<>(), mins = new ArrayDeque<>();
    void push(int x) {
        stack.push(x);
        if (mins.isEmpty() || x <= mins.peek()) mins.push(x);   // <= : gère les doublons du minimum
    }
    int pop() {
        int x = stack.pop();
        if (x == mins.peek()) mins.pop();
        return x;
    }
    int min() { return mins.peek(); }                           // O(1)
}
```

## Listes chaînées

### Listes chaînées {#linked-lists}

**Reconnaissez-les quand** l'entrée est un `ListNode`. Dessinez les pointeurs ; la plupart des bugs sont un `next`
perdu.

```java
class ListNode { int val; ListNode next; ListNode(int v, ListNode n) { val = v; next = n; } }
```

**Exemple résolu : inverser une liste.** Trois pointeurs : `prev`, `cur`, `next`.

```java
ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;   // sauvegarder avant d'écraser
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}
// 1->2->3 -> 3->2->1. O(n) en temps, O(1) en mémoire
```

**Exemple résolu : supprimer le N-ième nœud depuis la fin.** Avancez `fast` de N pas, puis avancez les deux.

```java
ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head), fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;
    while (fast != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}
```

**Pièges :** perdre la suite de la liste en écrasant `next` d'abord ; oublier que la tête peut changer (utilisez un
nœud factice) ; contrôles de null quand `n` dépasse la longueur.

**Pour aller plus loin :** reorder list, add two numbers, intersection of two lists, copy list with random pointer, cache
LRU ([Live coding Q52](design-concurrency.md#implement-lru-cache-o-1)).

#### Q29. 🟢 Inverser une liste simplement chaînée. {#reverse-singly-linked-list}
**Réponse :** Itérez avec trois pointeurs : `prev = null`, `cur = head` ; dans la boucle sauvegardez `next = cur.next`, posez `cur.next = prev`, avancez `prev = cur`, `cur = next` ; retournez `prev`. O(n) en temps, O(1) en espace. La version récursive coûte O(n) de pile : mentionnez le risque de profondeur.

#### Q30. 🟢 Listes chaînées : détecter un cycle (Floyd), trouver le milieu, fusionner deux listes triées. {#linked-list-cycle-middle-merge}
**Réponse :** **Floyd** (lièvre et tortue) : deux pointeurs, l'un avance de 1 et l'autre de 2 ; s'ils se rejoignent, il y a un cycle. O(n) en temps, O(1) en mémoire. Le même schéma donne le **milieu** (quand le rapide atteint la fin, le lent est au milieu). Pour la **fusion**, un nœud sentinelle évite le cas particulier de la tête. Alternative à Floyd : stocker les nœuds visités dans un `HashSet`, plus simple mais en O(n) mémoire ; c'est la réponse naïve à donner en premier.

**Exemple :**

```java
static final class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

static boolean hasCycle(ListNode head) {          // Floyd (lièvre et tortue) : O(n), O(1)
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}

static ListNode middle(ListNode head) {           // longueur paire : renvoie le second milieu
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}

static ListNode mergeLists(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;   // nœud sentinelle : pas de cas particulier pour la tête
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; } else { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = a != null ? a : b;
    return dummy.next;
}
```

Voir aussi Q29 pour inverser une liste.

## 🏋️ Exercices

**Exercice 1.** Évaluez une expression postfixe comme `["2","1","+","3","*"]` (résultat : 9).

<details markdown="1">
<summary>Voir la solution</summary>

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

**Exercice 2.** Pour chaque jour, combien de jours avant une température plus chaude (0 si jamais) ?

<details markdown="1">
<summary>Voir la solution</summary>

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
