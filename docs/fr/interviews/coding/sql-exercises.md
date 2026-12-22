# Exercices SQL

**En mots simples :** SQL pose des questions à des tables. `WHERE` filtre les lignes, `GROUP BY` fait des groupes, `HAVING` filtre les groupes, `JOIN` met des tables côte à côte.

**Dans la vraie vie :** un tableur d'employés et un autre de services, reliés par le numéro de service.

Théorie : [Persistance & SQL](../persistence-sql-postgres.md) · [Optimisation SQL](../../notes/sql.md).

Tables utilisées : `dept(id, name)`, `emp(id, name, email, dept_id, salary)`.

## Jointures

#### Q78. 🟢 Listez chaque service avec son nombre d'employés, y compris les services vides. {#sql-left-join-count}
**Réponse :** `LEFT JOIN` garde tous les services. `count(e.id)` ignore le côté absent : un service vide donne 0.

```sql
SELECT d.name, count(e.id) AS employees
FROM dept d
LEFT JOIN emp e ON e.dept_id = d.id
GROUP BY d.id, d.name;
```

**Erreur fréquente :** `count(*)`, qui donne 1 pour un service vide.

## Groupes

#### Q79. 🟢 Quels services ont un salaire moyen supérieur à 50 000 ? {#sql-group-by-having}
**Réponse :** Une condition sur un groupe va dans `HAVING`, pas dans `WHERE`.

```sql
SELECT dept_id, avg(salary) AS average
FROM emp
GROUP BY dept_id
HAVING avg(salary) > 50000;
```

## Classement

#### Q80. 🟡 Trouvez le deuxième plus haut salaire, et le top 3 par service. {#sql-window-functions-ranking}
**Réponse :** Une **fonction de fenêtrage** classe les lignes sans les fusionner. `DENSE_RANK` donne le même rang aux salaires égaux, sans trou.

```sql
SELECT max(salary) FROM emp WHERE salary < (SELECT max(salary) FROM emp);

SELECT * FROM (
  SELECT name, dept_id, salary,
         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS r
  FROM emp
) ranked
WHERE r <= 3;
```

**Erreur fréquente :** utiliser le résultat de la fenêtre dans le `WHERE` de la même requête ; passez par une sous-requête.

## Doublons

#### Q81. 🟡 Trouvez les e-mails en double et supprimez les lignes en trop. {#sql-find-delete-duplicates}
**Réponse :** Regrouper pour les trouver. Pour supprimer, garder le plus petit id de chaque e-mail. Puis ajouter une contrainte `UNIQUE` pour que cela ne se reproduise pas.

```sql
SELECT email, count(*) FROM emp GROUP BY email HAVING count(*) > 1;

DELETE FROM emp a
USING emp b
WHERE a.email = b.email AND a.id > b.id;   -- PostgreSQL
```

## 🏋️ Exercices

**Exercice 1.** Les services sans employé.

<details markdown="1">
<summary>Voir la solution</summary>

```sql
SELECT d.name FROM dept d
WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id);
```

</details>

**Exercice 2.** Les employés payés au-dessus de la moyenne de leur service.

<details markdown="1">
<summary>Voir la solution</summary>

```sql
SELECT name FROM (
  SELECT name, salary, avg(salary) OVER (PARTITION BY dept_id) AS average
  FROM emp
) t
WHERE salary > average;
```

</details>

**Exercice 3.** Le total cumulé des salaires, ordonné par id.

<details markdown="1">
<summary>Voir la solution</summary>

```sql
SELECT id, salary, sum(salary) OVER (ORDER BY id) AS running_total
FROM emp;
```

</details>
