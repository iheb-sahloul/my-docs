# Deux pointeurs, fenêtre glissante & sommes préfixes

**En mots simples :** au lieu de tester toutes les paires avec deux boucles imbriquées, on déplace deux repères sur les données sans jamais revenir en arrière.

**Dans la vraie vie :** deux personnes cherchant sur une étagère triée en partant des deux bouts ; la fenêtre d'un train qui montre quelques maisons à la fois ; un relevé bancaire dont le solde cumulé donne le total d'un mois par une soustraction.

**À utiliser quand** vous entendez : « trié », « paire », « en place », « contigu », « plus longue sous-chaîne », « somme entre i et j ».

## Deux pointeurs

### Deux pointeurs {#two-pointers}

**Reconnaissez-le quand** l'entrée est **triée** (ou peut l'être), qu'on cherche une paire/un triplet, qu'on compare
les deux extrémités, ou qu'il faut travailler **en place**.

**Modèle (extrémités opposées) :**

```java
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    if (good(a[lo], a[hi])) { /* enregistrer */ lo++; hi--; }
    else if (needBigger(a[lo], a[hi])) lo++;
    else hi--;
}
```

**Exemple résolu : paire de somme cible dans un tableau trié.**

```java
int[] pairSum(int[] sorted, int target) {
    int lo = 0, hi = sorted.length - 1;
    while (lo < hi) {
        int sum = sorted[lo] + sorted[hi];
        if (sum == target) return new int[] { lo, hi };
        if (sum < target) lo++; else hi--;
    }
    return new int[0];
}
// O(n) en temps, O(1) en mémoire ; chaque étape écarte un candidat qui ne peut faire partie d'aucune réponse
```

**Exemple résolu : supprimer les doublons en place (pointeurs dans le même sens).** Retourne la nouvelle longueur ;
`slow` marque la fin du préfixe dédoublonné.

```java
int removeDuplicates(int[] sorted) {
    if (sorted.length == 0) return 0;
    int slow = 0;
    for (int fast = 1; fast < sorted.length; fast++)
        if (sorted[fast] != sorted[slow]) sorted[++slow] = sorted[fast];
    return slow + 1;
}
// [1,1,2,3,3] -> 3, le tableau commence par [1,2,3]. O(n) en temps, O(1) en mémoire
```

**Exemple résolu : container with most water.** Déplacez le mur le plus bas : la surface est plafonnée par lui, le
garder ne peut jamais aider.

```java
int maxArea(int[] h) {
    int lo = 0, hi = h.length - 1, best = 0;
    while (lo < hi) {
        best = Math.max(best, Math.min(h[lo], h[hi]) * (hi - lo));
        if (h[lo] < h[hi]) lo++; else hi--;
    }
    return best;
}
```

**Pièges :** l'utiliser sur une entrée non triée sans la trier (et perdre les indices d'origine) ; `lo <= hi` vs
`lo < hi` ; sauter les doublons dans 3-sum (`while (lo < hi && a[lo] == a[lo + 1]) lo++`).

**Pour aller plus loin :** valid palindrome, 3-sum, sort colors (drapeau hollandais), squares of a sorted array, trapping
rain water.

#### Q17. 🟢 Une chaîne est-elle un palindrome, en ignorant la casse et les caractères non alphanumériques ? {#string-palindrome-ignoring-case-non}
**Réponse :** Deux pointeurs `i`, `j` aux deux extrémités ; sautez les caractères où `!Character.isLetterOrDigit`, comparez en minuscules, avancez vers le centre. O(n) en temps, O(1) en espace ; ne construisez pas de copie nettoyée sauf demande.

## Pointeurs lent et rapide

Un pointeur avance de 1, l'autre de 2. Quand le rapide atteint la fin, le lent est au milieu. Dans une boucle, le rapide finit par rattraper le lent.

### Pointeurs lent & rapide {#fast-slow-pointers}

**Reconnaissez-le quand** vous travaillez sur une liste chaînée (ou une fonction `next = f(x)`) et cherchez un cycle,
le milieu ou le K-ième depuis la fin, en mémoire O(1).

```java
// ListNode est défini dans la section Listes chaînées plus bas
boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;   // fast gagne un pas par tour, il rattrape forcément slow dans le cycle
    }
    return false;
}

ListNode middle(ListNode head) {        // 1-2-3-4-5 -> 3 ; 1-2-3-4 -> 3 (second milieu)
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    return slow;
}
```

**Exemple résolu : happy number** (pas de liste, mais la même astuce de cycle sur `n -> somme des carrés des chiffres`).

```java
boolean isHappy(int n) {
    int slow = n, fast = next(n);
    while (fast != 1 && slow != fast) { slow = next(slow); fast = next(next(fast)); }
    return fast == 1;
}
int next(int n) { int s = 0; for (; n > 0; n /= 10) s += (n % 10) * (n % 10); return s; }
```

**Pièges :** tester `fast.next.next` sans tester `fast.next` ; un `HashSet<Node>` marche aussi mais coûte O(n) en
mémoire, dites-le.

**Pour aller plus loin :** linked list cycle II (début du cycle), remove N-th node from end, palindrome linked list, find
the duplicate number.

## Fenêtre glissante

### Fenêtre glissante {#sliding-window}

**Reconnaissez-la quand** la réponse est un sous-tableau ou une sous-chaîne **contigu(ë)**, avec des mots comme « plus
long », « plus court », « au plus K distincts », « de taille K », et que la condition est **monotone** (agrandir la
fenêtre ne peut que la rendre « plus » invalide).

**Modèle (taille variable) :**

```java
int left = 0, best = 0;
for (int right = 0; right < n; right++) {
    add(a[right]);                       // 1. agrandir
    while (!valid()) remove(a[left++]);  // 2. réduire jusqu'à redevenir valide
    best = Math.max(best, right - left + 1);  // 3. enregistrer
}
```

**Exemple résolu : taille fixe, somme max de K éléments consécutifs.**

```java
long maxSumOfK(int[] a, int k) {
    long window = 0;
    for (int i = 0; i < k; i++) window += a[i];
    long best = window;
    for (int i = k; i < a.length; i++) {
        window += a[i] - a[i - k];      // glisser : ajouter le nouveau, retirer le plus ancien
        best = Math.max(best, window);
    }
    return best;
}
// O(n) au lieu de O(n·k)
```

**Exemple résolu : plus longue sous-chaîne avec au plus K caractères distincts.**

```java
int longestKDistinct(String s, int k) {
    Map<Character, Integer> count = new HashMap<>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        count.merge(s.charAt(right), 1, Integer::sum);
        while (count.size() > k) {
            char c = s.charAt(left++);
            if (count.merge(c, -1, Integer::sum) == 0) count.remove(c);
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
// "eceba", k = 2 -> 3 ("ece"). O(n) : chaque caractère entre et sort une seule fois de la fenêtre
```

**Exemple résolu : plus petite fenêtre contenant tous les caractères de `t`.** Variante « plus courte » : on réduit
**tant que c'est valide** et on enregistre dans la boucle.

```java
String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), left = 0, bestStart = 0, bestLen = Integer.MAX_VALUE;
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)]-- > 0) missing--;
        while (missing == 0) {
            if (right - left + 1 < bestLen) { bestLen = right - left + 1; bestStart = left; }
            if (++need[s.charAt(left++)] > 0) missing++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
// "ADOBECODEBANC", "ABC" -> "BANC". O(|s| + |t|)
```

**Pièges :** les nombres négatifs cassent les fenêtres « somme ≤ K » (réduire ne fait plus baisser la somme : utilisez
les sommes préfixes) ; enregistrer le meilleur en dehors ou dans la boucle de réduction (plus long = après, plus
court = dedans).

**Pour aller plus loin :** longest substring without repeating characters, longest repeating character replacement,
permutation in string, max consecutive ones III, fruit into baskets.

#### Q18. 🟢 Que sont les patterns two pointers et sliding window ? Résolvez « plus longue sous-chaîne sans caractère répété ». {#two-pointer-sliding-window-patterns}
**Réponse :** Les **two pointers** avancent depuis les deux extrémités (tableaux triés, palindromes) ou à des vitesses
différentes (détection de cycle). Une **fenêtre glissante** maintient un intervalle `[left, right]` qui respecte une
condition : on étend `right`, et quand la condition casse, on avance `left` jusqu'à ce qu'elle soit de nouveau vraie.
Chaque indice entre et sort une seule fois, donc c'est O(n). Pour la plus longue sous-chaîne sans répétition, gardez
le dernier indice de chaque caractère et faites sauter `left` après une répétition.

**Exemple :**

```java
int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int best = 0;
    for (int left = 0, right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (last.containsKey(c) && last.get(c) >= left) left = last.get(c) + 1;
        last.put(c, right);
        best = Math.max(best, right - left + 1);
    }
    return best;   // "abcabcbb" -> 3
}
```

## Sommes préfixes

#### Q19. 🟢 Comment répondre vite à de nombreuses questions « somme de i à j » ? {#prefix-sums-range-queries}
**Réponse :** Calculez le total cumulé une fois (O(n)). Chaque somme devient une soustraction, O(1). Avec un `HashMap` des totaux, on compte aussi les sous-tableaux de somme K (voir la page hachage).

```java
static int[] prefix(int[] a) {
    int[] p = new int[a.length + 1];
    for (int i = 0; i < a.length; i++) p[i + 1] = p[i] + a[i];
    return p;
}
// sum of a[from..to], both included
static int rangeSum(int[] p, int from, int to) { return p[to + 1] - p[from]; }
```

**Erreur fréquente :** oublier le `0` supplémentaire au début, d'où des erreurs d'un indice.

#### Q20. 🟢 Katas sur les tableaux : sous-tableau de somme maximale (Kadane), rotation, fusion de deux tableaux triés, élément majoritaire. {#array-katas-kadane-rotation-merge-majority}
**Réponse :** **Kadane** : à chaque élément, prolonger le sous-tableau courant ou repartir d'ici, O(n). **Rotation** : triple inversion (tout, puis les k premiers, puis le reste), O(n) en temps et O(1) en mémoire. **Fusion** de deux tableaux triés : deux indices, O(n + m). **Élément majoritaire** : vote de Boyer-Moore, O(n) et O(1). Si l'existence d'un majoritaire n'est pas garantie, faire une seconde passe pour compter le candidat. La solution naïve, une `HashMap` de compteurs, est en O(n) mémoire : la donner d'abord, puis optimiser.

**Exemple :**

```java
static int maxSubarray(int[] a) {                 // Kadane, O(n), tableau non vide
    int best = a[0], cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);          // prolonger le sous-tableau courant ou repartir d'ici
        best = Math.max(best, cur);
    }
    return best;                                  // partir de a[0] et non de 0 : correct si tout est négatif
}

static void rotateRight(int[] a, int k) {         // triple inversion : O(n) temps, O(1) mémoire
    int n = a.length;
    if (n == 0) return;
    k %= n;                                       // piège : k peut être plus grand que n
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}
private static void reverse(int[] a, int i, int j) { while (i < j) swap(a, i++, j--); }  // swap : voir Tris

static int[] mergeSorted(int[] a, int[] b) {      // O(n + m)
    int[] out = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) out[k++] = a[i] <= b[j] ? a[i++] : b[j++];
    while (i < a.length) out[k++] = a[i++];
    while (j < b.length) out[k++] = b[j++];
    return out;
}

static int majority(int[] a) {                    // Boyer-Moore : O(n), O(1)
    int candidate = 0, count = 0;
    for (int x : a) {
        if (count == 0) candidate = x;
        count += x == candidate ? 1 : -1;
    }
    return candidate;                             // valable seulement si un élément apparaît plus de n/2 fois
}
```

## 🎯 Scénarios réels

### S2. Votre solution passe les exemples, mais l'intervieweur dit qu'elle est trop lente pour la vraie taille d'entrée {#solution-passes-examples-but-interviewer}
- **Symptômes :** Le code est correct sur de petites entrées ; l'intervieweur évoque n = 10⁶.

> 🧠 **À essayer d'abord :** Avant d'ouvrir la réponse, écrivez vos trois premières hypothèses et la commande ou la métrique que vous vérifieriez pour chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** Calculez explicitement la complexité actuelle et trouvez le travail répété : une boucle imbriquée
  qui cherche, un `list.contains` ou `list.remove(0)` dans une boucle, une concaténation de chaînes, ou le recalcul du
  même sous-problème.
- **Exemple :**

  ```text
  pour chaque élément : if (list.contains(x))   -> O(n) dans O(n) = O(n²) = 1e12 pour n = 1e6
  remplacer par un HashSet                      -> O(n)
  ```

- **Résolution :** Nommez le goulet, choisissez la structure qui le rend O(1) ou O(log n) (ensemble de hachage, tas,
  ordre trié plus dichotomie, sommes préfixes, mémoïsation), et réénoncez la nouvelle complexité.
- **Prévention :** Demandez la taille de l'entrée dès le départ et choisissez la complexité cible avant de coder.

</details>

## 🏋️ Exercices

**Exercice 1.** Déplacez tous les zéros à la fin, sur place, en gardant l'ordre des autres valeurs.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static void moveZeros(int[] a) {
    int write = 0;
    for (int x : a) if (x != 0) a[write++] = x;
    while (write < a.length) a[write++] = 0;
}
```

</details>

**Exercice 2.** Trouvez l'indice pivot : la somme à gauche est égale à la somme à droite.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int pivot(int[] a) {
    int total = 0, left = 0;
    for (int x : a) total += x;
    for (int i = 0; i < a.length; i++) {
        if (left == total - left - a[i]) return i;
        left += a[i];
    }
    return -1;
}
```

</details>

**Exercice 3.** Plus court sous-tableau contigu de somme au moins `target` (valeurs positives). Renvoyez sa longueur, ou 0.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int minLen(int target, int[] a) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

</details>
