# Tri & recherche

**En mots simples :** trier met les choses dans l'ordre. Une fois triées, on les trouve en coupant en deux.

**Dans la vraie vie :** deviner un nombre entre 1 et 100 avec « plus grand / plus petit » demande au plus 7 essais.

**À utiliser quand** vous entendez : « trié », « plus petite valeur telle que… », « k-ième plus petit », « classer par ».

## Recherche dichotomique

### Recherche dichotomique {#binary-search}

**Reconnaissez-la quand** l'entrée est triée, **ou** quand la réponse est un nombre dans une plage et qu'un prédicat
`ok(x)` est monotone (faux…faux vrai…vrai) : « capacité minimale », « plus petite vitesse », « jour le plus tôt ».

**Modèle (lower bound : premier indice où `ok` est vrai).** Un seul modèle, plus de devinettes sur les off-by-one :

```java
int lowerBound(int lo, int hi) {         // cherche dans [lo, hi) ; retourne hi si jamais vrai
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;    // pas de débordement de (lo + hi) / 2
        if (ok(mid)) hi = mid;           // mid peut être la réponse : on le garde
        else lo = mid + 1;               // mid ne l'est pas : on l'écarte
    }
    return lo;
}
```

**Exemple résolu : première position de `target` dans un tableau trié avec doublons.**

```java
int firstIndexOf(int[] a, int target) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid; else lo = mid + 1;
    }
    return lo < a.length && a[lo] == target ? lo : -1;
}
```

**Exemple résolu : dichotomie sur la réponse, expédier des colis en D jours.** La capacité est entre le colis le plus
lourd et le poids total ; « expédiable en D jours avec la capacité c » est monotone en `c`.

```java
int shipWithinDays(int[] weights, int days) {
    int lo = Arrays.stream(weights).max().orElseThrow();
    int hi = Arrays.stream(weights).sum() + 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (daysNeeded(weights, mid) <= days) hi = mid; else lo = mid + 1;
    }
    return lo;
}

int daysNeeded(int[] weights, int capacity) {
    int days = 1, load = 0;
    for (int w : weights) {
        if (load + w > capacity) { days++; load = 0; }
        load += w;
    }
    return days;
}
// [1..10], 5 jours -> 15. O(n log(somme)) en temps, O(1) en mémoire
```

**Pièges :** débordement de `(lo + hi) / 2` ; boucle infinie avec `lo = mid` (sûr seulement avec un milieu haut) ; un
prédicat non monotone ; oublier de vérifier que l'indice retourné est dans les bornes et correspond vraiment.

**Pour aller plus loin :** search insert position, search in rotated sorted array, find minimum in rotated array, Koko
eating bananas, median of two sorted arrays (difficile).

#### Q21. 🟢 Comment écrire une recherche dichotomique sans erreur d'un indice ? {#write-binary-search-off-one}
**Réponse :** Utilisez un seul modèle cohérent : un intervalle semi-ouvert ou fermé, une condition de boucle qui lui
correspond, et `mid = lo + (hi - lo) / 2` pour éviter le dépassement. La forme la plus réutilisable cherche le **premier
indice où une condition devient vraie** (lower bound), ce qui couvre aussi « position d'insertion », « première
version défectueuse » et la dichotomie sur la réponse (capacité minimale, vitesse minimale).

**Exemple :**

```java
// premier indice i dans [0, n] tel que a[i] >= target (n si aucun)
int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;               // semi-ouvert [lo, hi)
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid; else lo = mid + 1;
    }
    return lo;
}
```

#### Q22. 🟡 Comment chercher dans un tableau trié puis pivoté ? {#search-rotated-sorted-array}
**Réponse :** `[4,5,6,1,2]` est un tableau trié coupé puis inversé. À tout point milieu, **une des deux moitiés est encore triée**. Vérifiez si la cible est dans cette moitié : si oui cherchez-y, sinon dans l'autre. O(log n).

```java
static int searchRotated(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                                   // left half is sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                                 // right half is sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

**Erreur fréquente :** `<` au lieu de `<=` dans `a[lo] <= a[mid]`, ce qui casse les tableaux de deux éléments.

## Tri

#### Q23. 🟢 Implémentez un tri à bulles, un merge sort et un quicksort, et comparez leur complexité et leur stabilité. {#sorting-bubble-merge-quick-sort}
**Réponse :** À savoir écrire sur papier en 15 min. Le **tri à bulles** (O(n²), stable, en place) sert surtout à savoir l'expliquer ; avec un drapeau `swapped` il est O(n) sur un tableau déjà trié. Le **merge sort** coupe en deux, trie chaque moitié et fusionne : O(n log n) dans tous les cas, **stable**, mais O(n) de mémoire. Le **quicksort** partitionne autour d'un pivot : O(n log n) en moyenne, **O(n²)** dans le pire cas, en place (O(log n) de pile), **non stable** ; un pivot aléatoire évite le pire cas sur un tableau déjà trié. `Arrays.sort(int[])` utilise un dual-pivot quicksort (la stabilité n'a pas de sens pour des primitifs) ; `Arrays.sort(Object[])` et `List.sort` utilisent TimSort, stable, parce que deux objets égaux pour le comparateur restent distinguables.

**Exemple :**

```java
static void bubbleSort(int[] a) {
    for (int end = a.length - 1; end > 0; end--) {
        boolean swapped = false;
        for (int i = 0; i < end; i++) {
            if (a[i] > a[i + 1]) { swap(a, i, i + 1); swapped = true; }
        }
        if (!swapped) return;                     // déjà trié : O(n) dans le meilleur cas
    }
}

static void mergeSort(int[] a) {
    if (a.length > 1) mergeSort(a, new int[a.length], 0, a.length - 1);
}
private static void mergeSort(int[] a, int[] tmp, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;                 // pas (lo + hi) / 2 : débordement d'int
    mergeSort(a, tmp, lo, mid);
    mergeSort(a, tmp, mid + 1, hi);
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi) tmp[k++] = a[i] <= a[j] ? a[i++] : a[j++];  // <= : garantit la stabilité
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi) tmp[k++] = a[j++];
    System.arraycopy(tmp, lo, a, lo, hi - lo + 1);
}

static void quickSort(int[] a) {
    quickSort(a, 0, a.length - 1);
}
private static void quickSort(int[] a, int lo, int hi) {
    if (lo >= hi) return;
    swap(a, ThreadLocalRandom.current().nextInt(lo, hi + 1), hi);  // pivot aléatoire : évite O(n²) sur un tableau déjà trié
    int pivot = a[hi], i = lo;
    for (int j = lo; j < hi; j++) if (a[j] < pivot) swap(a, i++, j);  // partition de Lomuto
    swap(a, i, hi);
    quickSort(a, lo, i - 1);
    quickSort(a, i + 1, hi);
}

static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```

| Tri | Moyen | Pire cas | Mémoire | Stable |
|---|---|---|---|---|
| Bulles | O(n²) | O(n²) | O(1) | oui |
| Fusion | O(n log n) | O(n log n) | O(n) | oui |
| Rapide | O(n log n) | O(n²) | O(log n) (pile d'appels) | non |

#### Q24. 🟡 Comment trouver la k-ième plus petite valeur sans tout trier ? {#quickselect-kth-element}
**Réponse :** **Quickselect** : on partitionne comme le quicksort, puis on ne continue que du côté qui contient la position k. O(n) en moyenne, O(n²) au pire, sans mémoire en plus. Trouver le 3e meilleur score n'exige pas de classer tous les joueurs.

```java
static int kthSmallest(int[] a, int k) {          // k starts at 1; reorders a
    int lo = 0, hi = a.length - 1, target = k - 1;
    while (true) {
        int r = ThreadLocalRandom.current().nextInt(lo, hi + 1);
        int t = a[r]; a[r] = a[hi]; a[hi] = t;
        int pivot = a[hi], i = lo;
        for (int j = lo; j < hi; j++)
            if (a[j] < pivot) { int x = a[i]; a[i] = a[j]; a[j] = x; i++; }
        t = a[i]; a[i] = a[hi]; a[hi] = t;
        if (i == target) return a[i];
        if (i < target) lo = i + 1; else hi = i - 1;
    }
}
```

**Erreur fréquente :** oublier que la méthode réordonne le tableau d'entrée.

#### Q25. 🟡 Peut-on trier plus vite que O(n log n) ? {#counting-bucket-sort}
**Réponse :** Oui, quand les valeurs viennent d'un petit intervalle. Le **tri par comptage** compte chaque valeur (âges 0–150) puis les réécrit : O(n + intervalle). Le **tri par seaux** range les éléments dans des seaux numérotés, par exemple « vu f fois », ce qui résout le top K en O(n).

```java
static void countingSort(int[] ages) {            // values must be in 0..150
    int[] count = new int[151];
    for (int age : ages) count[age]++;
    int i = 0;
    for (int age = 0; age <= 150; age++)
        while (count[age]-- > 0) ages[i++] = age;
}

static List<Integer> topKByBuckets(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);
    List<List<Integer>> buckets = new ArrayList<>();     // index = how many times seen
    for (int i = 0; i <= nums.length; i++) buckets.add(new ArrayList<>());
    freq.forEach((n, f) -> buckets.get(f).add(n));
    List<Integer> out = new ArrayList<>();
    for (int f = nums.length; f > 0 && out.size() < k; f--) out.addAll(buckets.get(f));
    return out.subList(0, Math.min(k, out.size()));
}
```

**Erreur fréquente :** l'utiliser quand l'intervalle est énorme (un compteur par `int` possible).

## 🏋️ Exercices

**Exercice 1.** Racine carrée entière de `n` (arrondie vers le bas), sans `Math.sqrt`.

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int sqrt(int n) {
    long lo = 0, hi = (long) n + 1;                 // first value whose square is > n
    while (lo < hi) {
        long mid = lo + (hi - lo) / 2;
        if (mid * mid > n) hi = mid; else lo = mid + 1;
    }
    return (int) (lo - 1);
}
```

</details>

**Exercice 2.** Trouvez le minimum d'un tableau trié puis pivoté (sans doublons).

<details markdown="1">
<summary>Voir la solution</summary>

```java
static int min(int[] a) {
    int lo = 0, hi = a.length - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1; else hi = mid;
    }
    return a[lo];
}
```

</details>
