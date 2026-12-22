# Full Stack & DevOps

Ce module suit une application depuis votre ordinateur jusqu'à la production. Il est organisé comme un **parcours d'apprentissage** : lisez-le de haut en bas si vous débutez, ou allez directement à un thème si vous révisez. Chaque thème commence par une analogie en langage courant, puis va de la question de base (🟢) au piège posé aux profils seniors (🟡) et à la question ouverte (🔴). Les commandes sont détaillées dans les notes [Linux](../notes/linux.md), [Git](../notes/git.md), [Docker](../notes/docker.md), [Kubernetes](../notes/kubernetes.md) et [Terraform](../notes/terraform.md).

**Légende :** 🟢 fondamentaux · 🟡 piège senior · 🔴 expert / ouvert. `Q` = question détaillée, `S` = scénario réel, `R` = question posée en entretien.

**Exemple fil rouge :** une petite boutique en ligne. Le front est en **React**, l'API en **Spring Boot**, la base de données est **PostgreSQL**.

```text
navigateur  ->  fichiers React (HTML, JS, CSS)
            ->  https://shop.example.com/api/orders  ->  Spring Boot  ->  PostgreSQL
```

## 🧭 Parcours

1. [La vue d'ensemble](#topic-big-picture)
2. [Linux](#topic-linux)
3. [Réseau et HTTP](#topic-network)
4. [Git](#topic-git)
5. [Outils de build](#topic-build)
6. [Docker](#topic-docker)
7. [CI/CD](#topic-cicd)
8. [Kubernetes](#topic-kubernetes)
9. [Livrer sans risque](#topic-releases)
10. [Configuration et secrets](#topic-config)
11. [Infrastructure as code](#topic-iac)
12. [Observabilité et dépannage](#topic-observability)

Entraînez-vous ensuite avec les [scénarios réels](#scenarios), les [questions posées en entretien](#reported), le [quiz oral](#oral-quiz) et le [cheat-sheet](#cheat-sheet).

## 📘 Thèmes

### 1. La vue d'ensemble {#topic-big-picture}

**L'image à retenir :** une chaîne de restaurants. Une recette est écrite (le code), cuisinée toujours de la même façon (le build), emballée dans des boîtes identiques (le conteneur), livrée aux restaurants (le déploiement), et quelqu'un vérifie que les clients sont servis (la supervision).

#### Q1. 🟢 Comment le code passe-t-il de votre ordinateur à l'utilisateur ? {#code-laptop-to-user}
**Réponse :** dans une équipe classique, chaque changement suit la même route :

1. Vous écrivez le code et l'enregistrez avec **Git** (l'historique du code).
2. Vous ouvrez une **pull request** (PR) : des collègues relisent le changement avant qu'il rejoigne la branche `main`.
3. La **CI** (intégration continue : un serveur qui s'exécute automatiquement à chaque push) construit le code et lance les tests.
4. Le résultat est empaqueté une seule fois en **artefact** : un jar, ou une **image de conteneur** (l'application et tout ce qu'il lui faut pour tourner).
5. La **CD** (livraison continue) déploie cet artefact en **staging** (une copie pour répéter), puis en **production** (ce qu'utilisent les vrais utilisateurs).
6. La **supervision** dit si ça fonctionne. Sinon, on revient à la version précédente (**rollback**).

**DevOps** n'est pas d'abord un intitulé de poste : cela veut dire que ceux qui construisent le logiciel se soucient aussi de la façon dont il tourne.

**Exemple :**

```mermaid
flowchart LR
    A[Ordinateur] -->|git push| B[Pull request]
    B --> C[CI : build + tests]
    C --> D[(Registre d'images)]
    D --> E[Staging]
    E --> F[Production]
    F --> G[Supervision]
    G -->|bug ou idée| A
```

**Pourquoi c'est un piège :** « ça marche sur ma machine », c'est l'étape 1 sur 6. Une fonctionnalité est terminée quand elle tourne en production et que vous pouvez voir qu'elle fonctionne.

#### Q2. 🟢 Comment le front React, l'API et la base de données s'articulent-ils ? {#react-api-database-fit-together}
**Réponse :**

- Le code React est **construit** en fichiers statiques (HTML, JavaScript, CSS). Un serveur web ou un **CDN** (des serveurs proches des utilisateurs qui gardent des copies des fichiers) se contente de les envoyer.
- Ces fichiers s'exécutent **dans le navigateur de l'utilisateur**. Le navigateur appelle ensuite l'API en HTTP.
- L'API (Spring Boot) vérifie la requête, applique les règles métier et lit ou écrit dans la base.
- **Seule l'API parle à la base de données.** Le navigateur, jamais.
- Un **développeur full stack** sait suivre une fonctionnalité à travers toutes ces couches.

**Exemple :**

```text
1. GET https://shop.example.com/          -> le serveur web renvoie index.html + app.js
2. app.js s'exécute : fetch("/api/orders/123")
3. Spring Boot : SELECT ... FROM orders WHERE id = 123
4. 200 {"id":123,"status":"PAID"}         -> React l'affiche
```

**Pourquoi c'est un piège :** tout ce qui part dans le bundle JavaScript est public. Un mot de passe de base ou une clé d'API privée placés dans une variable d'environnement React sont lisibles par chaque visiteur.

### 2. Linux {#topic-linux}

**L'image à retenir :** un immeuble. Les programmes sont des locataires (**processus**), chacun a une carte d'identité (**utilisateur**), n'entre que dans certaines pièces (**droits**) et se joint par une porte numérotée (**port**).

Les serveurs et les conteneurs tournent sous Linux : ces quelques notions reviennent partout ensuite.

#### Q3. 🟢 Qu'est-ce qu'un processus, et comment l'arrêter proprement ? {#linux-process-signals}
**Réponse :**

- Un **processus** est un programme en cours d'exécution. Il a un numéro, le **PID**.
- On l'arrête en lui envoyant un **signal** (un court message du système) :
    - `SIGTERM` (15) : « termine et sors, s'il te plaît ». Le programme peut l'intercepter et faire le ménage.
    - `SIGKILL` (9) : « arrête-toi tout de suite ». Le programme ne peut pas l'intercepter : rien n'est sauvegardé ni logué.
- En se terminant, un processus renvoie un **code de sortie** : `0` = succès, le reste = échec. Un code supérieur à 128 veut dire « tué par un signal » : `143` = 128 + 15, `137` = 128 + 9.

**Exemple :**

```bash
ps aux | grep java        # trouver le processus et son PID
kill 4211                 # envoie SIGTERM : Spring Boot ferme ses connexions et sort
kill -9 4211              # envoie SIGKILL : dernier recours seulement
echo $?                   # code de sortie de la dernière commande
```

**Pourquoi c'est un piège :** utiliser `kill -9` par habitude. Les requêtes en cours sont coupées et aucun code d'arrêt ne s'exécute.

#### Q4. 🟢 Comment fonctionnent les utilisateurs et les droits de fichiers sous Linux ? {#linux-users-permissions}
**Réponse :**

- Chaque fichier a un **propriétaire**, un **groupe** et des droits pour trois publics : propriétaire, groupe, autres.
- Trois droits : **r** (lire), **w** (écrire), **x** (exécuter, ou entrer dans un dossier).
- En chiffres : r = 4, w = 2, x = 1. Donc `640` = le propriétaire lit et écrit, le groupe lit, les autres rien.
- **root** est l'administrateur et peut tout faire. Faites tourner les applications avec un utilisateur normal, pour qu'une application piratée ne puisse pas tout faire.

**Exemple :**

```bash
ls -l app.conf            # -rw-r----- 1 shop shop 512 app.conf
chmod 640 app.conf        # définir les droits
chown shop:shop app.conf  # définir propriétaire et groupe (droits d'administrateur requis)
chmod +x deploy.sh        # rendre un script exécutable
```

**Pourquoi c'est un piège :** « corriger » un `Permission denied` avec `chmod 777` laisse n'importe quel utilisateur ou processus modifier le fichier.

#### Q5. 🟢 Un serveur se comporte mal : comment vérifier ports, logs, variables d'environnement et disque ? {#linux-ports-logs-env-disk}
**Réponse :** quatre questions rapides couvrent la plupart des cas :

- **Est-ce qu'il écoute ?** Un **port** est une porte numérotée sur une machine (80 HTTP, 443 HTTPS, 5432 PostgreSQL, 8080 un port applicatif courant).
- **Que dit-il ?** Lisez les **logs**, les lignes que le programme écrit sur ce qu'il fait.
- **Comment est-il configuré ?** Une **variable d'environnement** est une valeur nommée donnée à un processus à son démarrage.
- **La machine est-elle pleine ?** Un disque plein ou plus de mémoire libre cassent les programmes de façon étrange.

**Exemple :**

```bash
ss -ltnp                          # ports en écoute et processus derrière chacun
tail -f /var/log/shop/app.log     # suivre un fichier de log
journalctl -u shop -n 100         # logs d'un service systemd (systemd démarre et relance les services)
env | grep DB_                    # variables d'environnement de votre shell
df -h                             # espace disque libre
free -h                           # mémoire libre
```

**Pourquoi c'est un piège :** redémarrer d'abord. Le redémarrage peut détruire les preuves, et le problème revient.

### 3. Réseau et HTTP {#topic-network}

**L'image à retenir :** envoyer un colis. On cherche l'adresse (**DNS**), on se rend à l'immeuble (**adresse IP**), on sonne à la bonne porte (**port**), on vérifie l'identité de qui ouvre (**TLS**), puis on remet sa demande (**HTTP**).

#### Q6. 🟢 Que sont le DNS, les adresses IP, les ports et TCP ? {#dns-ip-port-tcp}
**Réponse :**

- Une **adresse IP** identifie une machine sur un réseau, par exemple `203.0.113.10`.
- Un **port** identifie un programme sur cette machine.
- Le **DNS** (Domain Name System) est l'annuaire : il transforme `shop.example.com` en adresse IP. Les réponses sont gardées en cache pendant une durée appelée **TTL**.
- **TCP** est le protocole qui transporte les données de façon fiable : il ouvre une connexion, garde l'ordre et renvoie ce qui se perd. **UDP** envoie sans ces garanties.
- `localhost` (`127.0.0.1`) veut dire « cette même machine ».

**Exemple :**

```bash
dig +short shop.example.com        # DNS : nom -> adresse IP
nc -vz shop.example.com 443        # puis-je ouvrir une connexion TCP vers ce port ?
```

Lire l'erreur indique où chercher :

```text
Could not resolve host   -> problème de DNS
Connection refused       -> machine jointe, rien n'écoute sur ce port
Connection timed out     -> aucune réponse : pare-feu, mauvaise adresse, machine arrêtée
```

**Pourquoi c'est un piège :** un changement DNS n'est pas instantané : les machines gardent l'ancienne adresse jusqu'à expiration du TTL.

#### Q7. 🟢 Que sont HTTPS et les certificats TLS ? {#https-tls-certificates}
**Réponse :**

- **HTTP** est le protocole du web : un client envoie une requête, un serveur renvoie une réponse.
- **HTTPS** est HTTP à l'intérieur de **TLS**, qui chiffre l'échange et prouve qui est le serveur.
- Le serveur présente un **certificat** : « cette clé appartient à `shop.example.com`, valable jusqu'à telle date », signé par une **autorité de certification** (AC) à laquelle les navigateurs font confiance.
- Les certificats **expirent**. Renouvelez-les automatiquement (voir S20).
- **mTLS** (TLS mutuel) : les deux côtés présentent un certificat, souvent entre services.

**Exemple :**

```bash
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

**Pourquoi c'est un piège :** désactiver la vérification des certificats (`curl -k`, un client Java qui accepte tout) pour « que ça marche » supprime la protection : quelqu'un placé au milieu peut se faire passer pour le serveur.

#### Q8. 🟢 Que montre `curl -v` d'un appel HTTPS, étape par étape ? {#curl-verbose-https-request-steps}
**Réponse :** `curl` est un client HTTP en ligne de commande. Avec `-v` (verbose), il montre tout ce qui se passe entre la saisie d'une URL et la réponse :

1. **Résolution DNS** : le nom devient une adresse IP.
2. **Connexion TCP** (ou **QUIC**, sur UDP, pour HTTP/3).
3. **Handshake TLS** : le certificat est vérifié (nom, dates, chaîne jusqu'à une autorité de confiance) et les clés de chiffrement sont convenues.
4. **Requête HTTP**, puis **réponse**.

HTTP/2 envoie plusieurs requêtes à la fois sur une seule connexion TCP. HTTP/3 passe sur QUIC pour qu'un paquet perdu ne bloque plus toutes les autres requêtes (**blocage en tête de ligne**).

**Exemple :**

```text
$ curl -v https://api.example.com/trades/T1
*   Trying 203.0.113.10:443...                          <- DNS résolu, ouverture de la connexion TCP
* Connected to api.example.com
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 <- handshake TLS terminé
* Server certificate: subject: CN=api.example.com       <- certificat vérifié
> GET /trades/T1 HTTP/2                                 <- requête
> Host: api.example.com
> Authorization: Bearer eyJhbGciOi...
< HTTP/2 200                                            <- réponse
< content-type: application/json
< cache-control: max-age=60
```

**Pourquoi c'est un piège :** coller une sortie `curl -v` dans un ticket sans retirer l'en-tête `Authorization` donne votre jeton à tout le monde.

#### Q9. 🟡 Quelle est la différence entre un reverse proxy et un load balancer ? {#reverse-proxy-load-balancer}
**Réponse :**

- Un **reverse proxy** est la porte d'entrée : il reçoit les requêtes et les transmet au bon serveur derrière lui. Il peut aussi gérer HTTPS, servir les fichiers statiques, compresser et limiter les requêtes.
- Un **load balancer** (répartiteur de charge) partage les requêtes entre plusieurs copies de la même application et cesse d'utiliser celles qui échouent à leur **health check** (une requête de test).
- Un même outil fait souvent les deux : **nginx**, HAProxy, Traefik, ou un load balancer cloud.
- **502** : le proxy a reçu une mauvaise réponse, ou aucune, de l'application. **504** : l'application a répondu trop lentement.

**Exemple :**

```nginx
upstream api { server app1:8080; server app2:8080; }   # répartition de charge

server {
    listen 80;
    root /usr/share/nginx/html;                        # les fichiers React construits
    location /     { try_files $uri /index.html; }     # les routes React survivent au rafraîchissement
    location /api/ {                                   # reverse proxy vers Spring Boot
        proxy_pass http://api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Pourquoi c'est un piège :** derrière un proxy, l'application voit l'adresse du proxy et du HTTP en clair. Sans les en-têtes `X-Forwarded-*`, les redirections et les IP clientes loguées sont fausses.

> **Sujets voisins, traités dans le module API REST :** pourquoi le navigateur lève une [erreur CORS](rest-api.md#cors-csrf-basics), comment gérer les [gros envois et téléchargements](rest-api.md#file-upload-download), et comment [pousser des mises à jour](rest-api.md#push-updates-sse-websocket) (polling, SSE, WebSocket).

### 4. Git {#topic-git}

**L'image à retenir :** les sauvegardes d'un jeu vidéo. Chaque **commit** en est une, une **branche** est une partie parallèle, et le merge réunit deux parties.

#### Q10. 🟢 À quoi ressemble le travail quotidien avec Git et les pull requests ? {#git-daily-workflow-pull-requests}
**Réponse :**

- Un **dépôt** (repository) contient le projet et son historique. **Remote** = la copie partagée (GitHub, GitLab).
- Vous travaillez sur votre propre **branche**, pour que `main` fonctionne toujours.
- Un changement suit : modifier, **stage** (`add` : choisir quoi enregistrer), **commit** (enregistrer en local), **push** (envoyer), ouvrir une **pull request**, obtenir une relecture et une CI verte, fusionner.
- De petits commits et de petites pull requests sont relus plus vite et plus faciles à annuler.

**Exemple :**

```bash
git switch main && git pull              # partir du code le plus récent
git switch -c feat/order-filter          # nouvelle branche
git add src/OrderController.java
git commit -m "feat: filter orders by status"
git push -u origin feat/order-filter     # puis ouvrir la pull request
```

**Pourquoi c'est un piège :** `git add .` sans lire `git status` avant commite des mots de passe, des dossiers de build et des fichiers de debug. Listez-les dans `.gitignore`.

#### Q11. 🟢 Comment résoudre un conflit et annuler une erreur dans Git ? {#git-conflicts-undo}
**Réponse :**

- Un **conflit** survient quand deux branches ont modifié les mêmes lignes. Git marque les deux versions ; vous gardez le bon résultat, retirez les marqueurs, faites `add` et continuez.
- Pour annuler, choisissez selon la situation :

| Situation | Commande |
|---|---|
| Jeter une modification locale non commitée | `git restore fichier` |
| Retirer un fichier du stage | `git restore --staged fichier` |
| Corriger le dernier commit (non poussé) | `git commit --amend` |
| Annuler un commit déjà poussé | `git revert <hash>` (ajoute un commit inverse) |
| Retrouver un commit « perdu » | `git reflog` |

**Exemple :**

```text
<<<<<<< HEAD
int pageSize = 20;
=======
int pageSize = 50;
>>>>>>> feat/order-filter
```

```bash
git add OrderController.java && git rebase --continue   # ou : git merge --continue
```

**Pourquoi c'est un piège :** `git reset --hard` et `git push --force` détruisent du travail, le vôtre ou celui des collègues. Sur une branche partagée, utilisez `git revert`.

#### Q12. 🟡 Merge ou rebase : quelle différence, et Git Flow ou trunk-based ? {#git-merge-vs-rebase-git-flow-trunk-based}
**Réponse :**

- Le **merge** réunit deux branches et conserve l'historique réel, avec un **commit de merge**.
- Le **rebase** rejoue vos commits au-dessus de l'autre branche. L'historique est linéaire, mais les commits sont réécrits (nouveaux **hashs**, leurs identifiants).
- Règle : rebasez votre branche locale sur `main` pour la mettre à jour. Ne rebasez **jamais** une branche que d'autres ont déjà récupérée. `git reflog` retrouve l'état précédent en cas d'erreur.
- **Git Flow** utilise des branches longues (`develop`, `release`, `hotfix`) : adapté aux livraisons planifiées.
- **Trunk-based** utilise des branches courtes fusionnées souvent dans `main`, avec des **feature flags** pour cacher le travail inachevé : adapté au déploiement continu.

**Exemple :**

```text
git merge feature                      git rebase main (sur feature), puis git merge --ff-only feature
*   M  Merge branch 'feature'          * C'  feature : commit 2   (nouveaux hashs)
|\                                     * B'  feature : commit 1
| * C  feature : commit 2              * D   main : commit
| * B  feature : commit 1              * A
* | D  main : commit
|/
* A
```

**Pourquoi c'est un piège :** rebaser une branche partagée laisse chaque collègue avec un historique qui ne correspond plus.

#### Q13. 🟡 Comment utiliser `git bisect` pour trouver le commit qui a introduit un bug ? {#git-bisect-find-commit-introduced}
**Réponse :** `bisect` fait une **recherche dichotomique** dans l'historique : il coupe l'intervalle en deux à chaque étape.

1. `git bisect start`, puis marquez un commit cassé (`bad`) et un commit sain (`good`).
2. Git extrait le commit du milieu. Vous le testez et répondez `good` ou `bad`.
3. Répétez jusqu'à ce qu'il reste un seul commit. 200 commits demandent environ 8 étapes.
4. `git bisect reset` vous ramène où vous étiez.

Si un script sait distinguer le bon du mauvais (code de sortie 0 ou non), `git bisect run` fait tout seul.

**Exemple :**

```bash
git bisect start
git bisect bad HEAD
git bisect good v2.3.0
git bisect run ./run-failing-test.sh
git bisect reset
```

**Pourquoi c'est un piège :** lire 200 commits pour deviner le coupable, ou tester à la main ce qu'un script pourrait tester.

### 5. Outils de build {#topic-build}

**L'image à retenir :** une recette avec sa liste d'ingrédients. L'outil va chercher les ingrédients, cuisine toujours dans le même ordre et produit le même plat.

#### Q14. 🟢 À quoi servent Maven, Gradle et npm ? {#build-tools-maven-gradle-npm}
**Réponse :** un **outil de build** télécharge les **dépendances** (les bibliothèques utilisées), compile, teste et empaquette.

- **Java :** **Maven** (`pom.xml`, étapes fixes : `compile`, `test`, `package`, `verify`, `install`, `deploy`) ou **Gradle** (`build.gradle.kts`, des tâches, plus de cache).
- **JavaScript :** **npm** (`package.json` liste les dépendances et les scripts). Un **bundler** comme Vite transforme les sources React en quelques petits fichiers pour le navigateur.
- Utilisez le **wrapper** (`./mvnw`, `./gradlew`) pour que tout le monde, CI comprise, ait la même version de l'outil.

**Exemple :**

```bash
./mvnw clean verify        # compilation, tests unitaires et d'intégration -> target/shop.jar
java -jar target/shop.jar

npm ci                     # installe exactement ce que dit le lock file
npm test
npm run build              # -> dist/ (fichiers statiques)
```

**Pourquoi c'est un piège :** sauter les tests (`-DskipTests`) pour « gagner du temps » dans un pipeline livre du code que personne n'a vérifié.

#### Q15. 🟡 Que sont les artefacts, les versions et les lock files, et pourquoi comptent-ils ? {#artifacts-versions-lock-files}
**Réponse :**

- Un **artefact** est le produit d'un build : un jar, un dossier de fichiers statiques, une image de conteneur. Il est rangé dans un **dépôt** ou un **registre** (Nexus, Artifactory, un registre Docker).
- **Versionnage sémantique** `MAJEURE.MINEURE.CORRECTIF` : la majeure casse la compatibilité, la mineure ajoute, le correctif répare. Une version Maven `-SNAPSHOT` peut changer ; une release, jamais.
- Un **lock file** (`package-lock.json`) enregistre la version exacte de chaque dépendance, y compris indirecte, pour que deux builds soient identiques.

**Exemple :**

```json
"dependencies": { "react": "^19.0.0" }
```

`^19.0.0` accepte toute version `19.x`. Le lock file fige celle réellement installée ; `npm ci` installe celle-là et échoue si les deux fichiers ne concordent pas.

**Pourquoi c'est un piège :** ne pas commiter le lock file, ou utiliser `latest` / `SNAPSHOT` en production : le même commit peut alors produire deux programmes différents.

### 6. Docker {#topic-docker}

**L'image à retenir :** les conteneurs maritimes. Quel que soit le contenu, la boîte a une forme standard : tout bateau, grue ou camion peut la transporter. Une **image** est le modèle scellé de la boîte ; un **conteneur** est une boîte en service.

#### Q16. 🟢 Qu'est-ce qu'un conteneur, et en quoi diffère-t-il d'une machine virtuelle ? {#container-fundamentally-differ-virtual-machine}
**Réponse :**

- Un **conteneur** empaquette une application avec ses dépendances et **partage le noyau de l'hôte** (le cœur du système d'exploitation). C'est un processus isolé : les **namespaces** Linux lui cachent le reste de la machine et les **cgroups** limitent son CPU et sa mémoire.
- Une **machine virtuelle** (VM) imite le matériel et fait tourner un système complet avec son propre noyau.

| | Conteneur | VM |
|---|---|---|
| Démarre en | millisecondes à secondes | dizaines de secondes à minutes |
| Taille | petite | grosse |
| Isolation | plus faible (noyau partagé) | plus forte (noyau propre) |

**Exemple :**

```bash
docker run -d --memory=256m --cpus=0.5 --name web nginx
ps aux | grep "nginx: master"    # sur un hôte Linux, le conteneur est un processus ordinaire
docker exec web uname -r         # affiche la version du noyau de l'HÔTE
```

**Pourquoi c'est un piège :** « un conteneur est une petite VM ». Une faille du noyau touche tous les conteneurs de l'hôte.

#### Q17. 🟢 Quelles commandes Docker utilise-t-on tous les jours ? {#docker-everyday-commands}
**Réponse :**

- Un **Dockerfile** est la recette écrite. `build` en fait une **image** ; `run` démarre un **conteneur** à partir de l'image.
- `-p 8080:80` publie un port (**hôte:conteneur**). `-d` exécute en arrière-plan. `-e` définit une variable d'environnement.
- Pour comprendre un problème : `ps`, `logs`, `exec`, `inspect`.

**Exemple :**

```bash
docker build -t shop-api:1.4.2 .
docker run -d --name api -p 8080:8080 -e DB_HOST=db shop-api:1.4.2
docker ps -a                  # tous les conteneurs, y compris arrêtés
docker logs -f api            # suivre la sortie
docker exec -it api sh        # un shell dans le conteneur
docker stop api && docker rm api
```

**Pourquoi c'est un piège :** réparer à la main dans un conteneur en marche. La réparation disparaît avec le conteneur ; modifiez le Dockerfile et reconstruisez.

#### Q18. 🟢 Comment fonctionnent les couches d'image et le cache de build ? {#docker-image-layers-build-caching}
**Réponse :**

- Chaque ligne `RUN`, `COPY` ou `ADD` crée une **couche**, une tranche en lecture seule empilée sur la précédente.
- Docker met les couches **en cache** : si une ligne et ses fichiers d'entrée n'ont pas changé, elle n'est pas réexécutée.
- Après la première ligne modifiée, **toutes** les couches suivantes sont reconstruites.
- Placez donc ce qui change rarement au début (les dépendances) et ce qui change souvent à la fin (votre code).

**Exemple :**

```dockerfile
FROM node:22-slim
WORKDIR /app
# Change rarement : reconstruit seulement si le lock file change
COPY package.json package-lock.json ./
RUN npm ci
# Change à chaque commit : seules cette ligne et les suivantes sont reconstruites
COPY . .
RUN npm run build
```

**Pourquoi c'est un piège :** `COPY . .` avant `npm ci` retélécharge toutes les dépendances à la moindre modification du code.

#### Q19. 🟡 Que résout un build multi-étapes ? {#dockerfile-instruction-order-matter-both}
**Réponse :**

- Construire demande des outils lourds : un **JDK** (compilateur), Maven et son cache, ou `node_modules`. Exécuter en demande bien moins : un **JRE** (le seul moteur Java) et le jar.
- Un Dockerfile **multi-étapes** construit dans une première étape, puis copie seulement le résultat dans une petite image finale.
- L'image est plus petite, plus rapide à transférer et contient moins de choses attaquables.
- Avec un bon ordre des lignes (Q18), on obtient des builds rapides et de petites images.

**Exemple :**

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN ./mvnw -q package

FROM eclipse-temurin:21-jre-alpine
COPY --from=build /app/target/app.jar /app.jar
CMD ["java", "-jar", "/app.jar"]
```

**Pourquoi c'est un piège :** « le build passe, l'image tourne, c'est fini ». Une image à une seule étape expédie en silence toute la chaîne d'outils en production.

#### Q20. 🟡 `CMD` ou `ENTRYPOINT`, et pourquoi ne pas tourner en root ? {#cmd-entrypoint-non-root}
**Réponse :**

- `ENTRYPOINT` est le programme toujours exécuté. `CMD` donne des arguments par défaut (ou une commande par défaut) que `docker run` peut remplacer.
- Utilisez la **forme exec** `["java", "-jar", "/app.jar"]` : votre programme devient le processus 1 et reçoit `SIGTERM`. En **forme shell** `java -jar /app.jar`, un shell peut le recevoir à sa place et l'application est tuée sans s'arrêter proprement.
- Par défaut, un conteneur tourne en **root**. Ajoutez `USER` pour qu'une application piratée ait peu de droits.

**Exemple :**

```dockerfile
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S app && adduser -S app -G app
COPY app.jar /app.jar
USER app
ENTRYPOINT ["java", "-jar", "/app.jar"]
CMD ["--spring.profiles.active=prod"]
```

**Pourquoi c'est un piège :** un mot de passe écrit dans un Dockerfile (`ENV`, ou un `.env` copié) reste dans l'image pour quiconque peut la télécharger. Ajoutez un `.dockerignore` et passez les secrets à l'exécution.

#### Q21. 🟢 Où doivent vivre les données : volumes, bind mounts ou le conteneur lui-même ? {#docker-volumes-bind-mounts-container}
**Réponse :**

- Un conteneur a une fine **couche d'écriture** au-dessus de l'image. Elle **disparaît quand le conteneur est supprimé**.
- Un **volume nommé** est un stockage géré par Docker qui survit au conteneur. C'est le choix par défaut pour une base de données ; il se sauvegarde.
- Un **bind mount** branche un dossier de votre machine dans le conteneur. Pratique en développement (les modifications sont visibles tout de suite), mais il dépend des dossiers et des droits de l'hôte, et il est plus lent sur macOS et Windows.
- Un montage **tmpfs** ne vit qu'en mémoire : pour les secrets ou les fichiers temporaires.
- Kubernetes a la même idée : `emptyDir` (temporaire) et `PersistentVolumeClaim` (durable).

**Exemple :**

```bash
# Volume nommé : les données survivent à docker rm
docker run -d --name db -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=secret postgres:17
docker rm -f db
# Bind mount pour le développement
docker run --rm -v "$(pwd)/src:/app/src" -p 3000:3000 shop-web-dev
# En mémoire seulement
docker run --rm --tmpfs /run/secrets:rw,size=1m shop-api
```

**Pourquoi c'est un piège :** une base sans volume perd tout au `docker rm`. `docker compose down -v` supprime aussi les volumes.

#### Q22. 🟢 Comment les conteneurs communiquent-ils, et qu'est-ce qu'un registre ? {#docker-networking-registry}
**Réponse :**

- Sur un **réseau** défini par vous, les conteneurs se joignent **par leur nom**.
- `localhost` dans un conteneur désigne **ce conteneur**, pas votre machine. Pour joindre votre machine, utilisez `host.docker.internal` (intégré à Docker Desktop ; à ajouter avec `--add-host` sous Linux).
- Publier un port (`-p`) ne sert qu'à être joint depuis l'extérieur.
- Un **registre** stocke des images (Docker Hub, GitHub, AWS ECR). On fait `push` après le build et `pull` pour exécuter. Un **tag** (`1.4.2`) peut être déplacé ; un **digest** (`sha256:…`) désigne toujours la même image.

**Exemple :**

```bash
docker network create shop
docker run -d --name db  --network shop -e POSTGRES_PASSWORD=secret postgres:17
docker run -d --name api --network shop -e DB_HOST=db shop-api:1.4.2
docker tag shop-api:1.4.2 registry.example.com/shop-api:1.4.2
docker push registry.example.com/shop-api:1.4.2
```

**Pourquoi c'est un piège :** déployer `latest`. On ne sait pas quelle version tourne, et deux machines peuvent en exécuter deux différentes.

#### Q23. 🟢 Qu'est-ce que Docker Compose ? {#docker-compose-basics}
**Réponse :**

- **Compose** décrit plusieurs conteneurs dans un fichier YAML et les démarre ensemble : toute votre stack sur votre ordinateur en une commande.
- Chaque **service** est joignable par son nom.
- `depends_on` seul attend seulement que le conteneur **démarre**. Ajoutez un **healthcheck** pour attendre qu'il soit **prêt**.

**Exemple :**

```yaml
services:
  db:
    image: postgres:17
    environment: { POSTGRES_PASSWORD: secret }
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
  api:
    build: .
    environment: { DB_HOST: db, DB_PASSWORD: secret }
    ports: ["8080:8080"]
    depends_on:
      db: { condition: service_healthy }
volumes:
  pgdata:
```

```bash
docker compose up -d --build
docker compose logs -f api
docker compose down          # ajoutez -v seulement pour supprimer les données
```

**Pourquoi c'est un piège :** Compose est parfait pour le développement et une seule machine. Il ne déplace pas les conteneurs ailleurs quand une machine meurt ; c'est le travail de Kubernetes.

#### Q24. 🟡 Un conteneur sort avec le code 137 : comment diagnostiquer ? {#diagnosing-docker-container-exits-code}
**Réponse :**

- `137` = 128 + 9 : le processus a reçu `SIGKILL` (Q3). Il a été tué de l'extérieur et n'a rien pu écrire dans ses logs.
- Cause la plus fréquente : l'**OOM killer** (Out Of Memory). Le conteneur a dépassé sa limite mémoire, ou la machine n'en avait plus.
- Vérifiez `State.OOMKilled` avec `docker inspect`.
    - `true` : augmentez la limite si elle était trop basse, ou corrigez une **fuite mémoire** si l'usage ne fait que monter.
    - `false` : regardez les logs système (`dmesg`, `journalctl -k`), un `docker stop` qui a dépassé son délai, ou un orchestrateur qui supprime le conteneur.

**Exemple :**

```bash
$ docker inspect api --format '{{.State.OOMKilled}}'
true
```

**Pourquoi c'est un piège :** croire qu'un log vide signifie un bug mystérieux. Après `SIGKILL`, un log vide est exactement ce qu'on attend.

#### Q25. 🟡 Pourquoi une application marche-t-elle sur votre machine mais pas dans un conteneur ? {#might-application-fail-only-inside}
**Réponse :** le code est le même, pas ce qui l'entoure :

- **Réseau :** `localhost` désigne maintenant le conteneur lui-même.
- **Fichiers :** l'utilisateur du conteneur n'a peut-être pas les mêmes droits sur un dossier monté.
- **Configuration :** une variable d'environnement ou un fichier existe sur votre machine mais n'a jamais été donné au conteneur.
- **Image :** une image minimale (comme Alpine) n'a pas une bibliothèque ou une police que votre machine avait.

**Exemple :**

```yaml
environment:
  DB_HOST: localhost   # faux : le conteneur cherche la base en lui-même
  # DB_HOST: db        # juste : le nom du service
```

**Pourquoi c'est un piège :** « même code, donc même environnement ». Un conteneur a son propre réseau, ses fichiers et ses bibliothèques système.

### 7. CI/CD {#topic-cicd}

**L'image à retenir :** une chaîne de montage automobile. Chaque voiture passe les mêmes contrôles dans le même ordre ; une voiture défectueuse est arrêtée tôt, avant qu'on gaspille peinture et moteur.

- **CI** (intégration continue) : chaque push est construit et testé automatiquement.
- **Livraison continue** : le résultat est toujours prêt à partir ; une personne décide quand.
- **Déploiement continu** : chaque changement qui passe part seul en production.

#### Q26. 🟢 À quoi ressemble un premier pipeline de CI ? {#first-ci-pipeline}
**Réponse :** un **pipeline** est une liste d'étapes automatiques gardée dans un fichier du dépôt.

- Un **déclencheur** le lance (push, pull request).
- Un **job** s'exécute sur un **runner** (une machine ou un conteneur propre).
- Un job est une liste d'**étapes** : récupérer le code, installer les outils, construire, tester.
- Si une étape échoue, le pipeline est rouge et la fusion doit être bloquée.

La même idée, trois outils courants : **GitHub Actions** (`.github/workflows/*.yml`), **GitLab CI** (`.gitlab-ci.yml`), **Jenkins** (`Jenkinsfile`, un serveur que vous hébergez et entretenez vous-même).

**Exemple :**

```yaml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]
jobs:
  api:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '21', cache: maven }
      - run: ./mvnw -B verify
```

**Pourquoi c'est un piège :** un pipeline souvent rouge « sans raison » finit ignoré. Corrigez tout de suite les tests instables (**flaky**).

#### Q27. 🟢 Quelles étapes faut-il dans un bon pipeline, et que veut dire « fail fast » ? {#stages-solid-ci-cd-pipeline}
**Réponse :** de la moins coûteuse à la plus coûteuse :

1. Lint / analyse statique (vérifie le code sans l'exécuter)
2. Tests unitaires
3. Build
4. Tests d'intégration (avec une vraie base)
5. Scan de sécurité et de dépendances
6. Déploiement en staging, puis **smoke tests** (quelques vérifications que l'essentiel marche)
7. Déploiement en production, souvent avec validation manuelle ou canary

**Fail fast** (échouer vite) : lancer d'abord les contrôles rapides qui attrapent la plupart des erreurs, pour que le développeur le sache en quelques secondes et non après 20 minutes.

**Exemple :**

```yaml
stages: [lint, unit-test, build, integration-test, security-scan, deploy-staging, deploy-prod]
```

**Pourquoi c'est un piège :** garder les étapes dans l'ordre où elles ont été ajoutées au fil des ans : une faute de frappe attend derrière 20 minutes de tests.

#### Q28. 🟢 Quels niveaux de tests tournent dans un pipeline ? {#test-levels-in-pipeline}
**Réponse :**

| Niveau | Vérifie | Vitesse | Combien |
|---|---|---|---|
| **Unitaire** | une classe ou fonction, dépendances simulées | millisecondes | beaucoup |
| **Intégration** | votre code avec une vraie base ou un vrai broker | secondes | quelques-uns |
| **Bout en bout** | un vrai parcours utilisateur dans un navigateur | lent, fragile | peu |

Cette forme est la **pyramide des tests**. **Testcontainers** démarre un vrai PostgreSQL dans Docker le temps des tests.

**Exemple :**

```java
@Container @ServiceConnection
static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:17");
```

**Pourquoi c'est un piège :** tester avec une base en mémoire (H2) et découvrir en production que PostgreSQL se comporte autrement. Courir après un pourcentage de couverture en est un autre : une ligne peut être exécutée sans être vérifiée.

#### Q29. 🟡 Comment vérifier la sécurité des dépendances et des images ? {#dependency-image-scanning}
**Réponse :** l'essentiel du code que vous livrez a été écrit par d'autres.

- **Scan des dépendances :** trouve les bibliothèques avec une faille connue, listée comme **CVE** (identifiant public d'une vulnérabilité). Outils : Dependabot, Renovate (mises à jour), Trivy, OWASP Dependency-Check.
- **Scan d'image :** la même chose pour les paquets système de l'image.
- **Scan de secrets :** trouve les mots de passe et clés commités par erreur.
- **SBOM** (Software Bill of Materials) : la liste de tout ce que contient votre logiciel, pour répondre vite à « sommes-nous touchés ? ».

**Exemple :**

```bash
trivy fs --exit-code 1 --severity HIGH,CRITICAL .
trivy image --exit-code 1 --severity HIGH,CRITICAL shop-api:1.4.2
```

**Pourquoi c'est un piège :** un scan qui ne fait qu'afficher des avertissements n'est jamais lu. Faites échouer le build sur les failles graves, avec une exception écrite et datée tant qu'il n'y a pas de correctif.

#### Q30. 🟡 Comment les changements de base de données passent-ils dans le pipeline ? {#database-migrations-pipeline}
**Réponse :**

- Une **migration** est un script versionné qui modifie le schéma de la base. **Flyway** ou **Liquibase** exécute chacun une seule fois, dans l'ordre, et retient lesquels sont passés.
- Les migrations vivent dans Git à côté du code. Ne modifiez jamais la base à la main.
- Ne modifiez jamais une migration déjà exécutée ; écrivez-en une nouvelle.
- Pendant un déploiement, ancienne et nouvelle application tournent en même temps, donc on procède par étapes : **étendre** (ajouter la colonne), **migrer** (copier les données, déployer le code qui l'utilise), **contracter** (supprimer l'ancienne colonne plus tard). Voir [Persistance Q64](persistence-sql-postgres.md#safely-add-null-column-50).

**Exemple :**

```sql
-- V7__add_order_status.sql  (étendre : l'ancien code continue de marcher)
ALTER TABLE orders ADD COLUMN status text;
```

**Pourquoi c'est un piège :** renommer ou supprimer une colonne en une seule livraison : l'ancienne version, encore en marche ou restaurée par un rollback, casse (S15).

#### Q31. 🟢 GitLab CI, Nexus, Ansible : à quoi sert chacun ? {#gitlab-ci-nexus-ansible-delivery-chain}
**Réponse :**

- **GitLab CI** exécute le pipeline décrit dans `.gitlab-ci.yml` : `stages`, `jobs`, `rules` (quand exécuter), `cache` (réutiliser les téléchargements), `artifacts` (fichiers conservés, comme le jar et les rapports de tests), `services` (conteneurs d'appoint), sur des **runners**.
- **Nexus** stocke les artefacts : un **proxy** de Maven Central (plus rapide, et fonctionne quand le site est indisponible), un dépôt **releases** (ne change jamais), un dépôt **snapshots**, un registre Docker privé. `mvn deploy` publie, grâce à `distributionManagement` dans le `pom.xml` ; les mots de passe restent dans `settings.xml`, jamais dans Git.
- **Ansible** configure des serveurs en SSH, sans agent à installer. Un **playbook** décrit l'état voulu et est **idempotent** : le relancer ne change rien si tout est déjà en place. Il utilise un inventaire (quelles machines), des rôles (parties réutilisables) et `ansible-vault` pour les secrets.
- **Terraform crée** les machines ; **Ansible configure** ce qui tourne dessus.

**Exemple :**

```yaml
stages: [test, package]
variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
cache:
  key: { files: [pom.xml] }
  paths: [.m2/repository]
test:
  stage: test
  image: maven:3.9-eclipse-temurin-21
  services:
    - name: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
      alias: es
      variables: { discovery.type: single-node, xpack.security.enabled: "false" }
  script: mvn -B verify -Des.url=http://es:9200
  artifacts:
    reports: { junit: target/surefire-reports/*.xml }
package:
  stage: package
  image: maven:3.9-eclipse-temurin-21
  script: mvn -B deploy -DskipTests -s ci-settings.xml   # les tests ont déjà tourné plus haut
  rules: [ { if: $CI_COMMIT_TAG } ]
```

**Pourquoi c'est un piège :** modifier un serveur à la main après qu'Ansible l'a configuré. La prochaine exécution, ou le prochain serveur, n'aura pas votre changement.

#### Q32. 🔴 Concevez un pipeline pour un service de paiement sans coupure et avec rollback rapide. {#design-ci-cd-pipeline-deployment}
**Réponse :**

1. **Fail fast :** lint et tests unitaires (Q27).
2. **Tests d'intégration** avec une vraie base temporaire et des simulateurs pour les fournisseurs externes.
3. **Scans obligatoires :** les services de paiement sont des cibles.
4. **Construire une seule image immuable**, taguée avec le hash du commit, jamais `latest`, et promouvoir cette même image partout.
5. **Canary** (Q50) : envoyer un peu de trafic réel vers la nouvelle version, comparer taux d'erreur et latence ; **abandon automatique** au-delà de seuils stricts.
6. **Base de données :** migrations additives seulement, pour que l'ancienne et la nouvelle version marchent ([Persistance Q64](persistence-sql-postgres.md#safely-add-null-column-50)).
7. **Rollback** en une commande testée ; garder l'ancienne version en marche un moment pour qu'il soit instantané.
8. **Alertes** sur le chemin de paiement ([Observabilité Q8](observability.md#put-three-pillars-observability-practice)) : le rollback automatique ne vaut que le signal qu'il lit.

**Exemple :**

```yaml
jobs:
  build:
    steps:
      - run: ./mvnw -B verify
      - run: trivy fs --exit-code 1 --severity HIGH,CRITICAL .
      - run: |
          docker build -t reg.io/pay:${{ github.sha }} .
          docker push reg.io/pay:${{ github.sha }}
  deploy-prod:
    needs: build
    steps:
      # canary 5% -> 25% -> 100%, abandon si le taux d'erreur est mauvais (Argo Rollouts)
      - run: kubectl argo rollouts set image pay pay=reg.io/pay:${{ github.sha }}
# Rollback : kubectl argo rollouts undo pay
```

**Pourquoi c'est un piège :** un rollback jamais répété échoue généralement le jour où on en a besoin (R8).

#### Q33. 🔴 Comment garantir que ce que vous avez testé est exactement ce que vous livrez ? {#design-environment-promotion-dev-staging}
**Réponse :** **construire une fois, promouvoir le même artefact.**

- Une image par commit, identifiée par son **digest**, signée.
- dev, staging et production ne diffèrent que par la **configuration** fournie au déploiement. Jamais de reconstruction par environnement : la production exécuterait un programme que personne n'a testé.
- **Une promotion est un changement dans Git** (**GitOps**, avec Argo CD ou Flux) : une pull request relue place le nouveau digest dans l'environnement suivant. Vous avez un historique, et le rollback est un `git revert`.
- Des **portes** entre environnements : tests, migration sur des données réalistes, smoke tests, puis canary.
- Gardez les environnements semblables (même chart, valeurs différentes). Utilisez des **environnements de prévisualisation** temporaires par pull request.
- Préférez le trunk-based avec des **feature flags** à une branche longue par environnement, qui dérive.
- Compromis : une copie parfaite de la production coûte cher ; décidez ce qui doit correspondre (versions, topologie, volume de données).

**Exemple :**

```text
CI (une fois) : build -> reg.io/pay@sha256:ab12...
gitops-repo/envs/dev/values.yaml      image.digest: sha256:ab12...
gitops-repo/envs/staging/values.yaml  image.digest: sha256:ab12...   <- PR « promouvoir ab12 »
gitops-repo/envs/prod/values.yaml     image.digest: sha256:77fe...   <- PR suivante, après validation
```

**Pourquoi c'est un piège :** reconstruire « le même code » pour la production peut tirer des dépendances ou des images de base plus récentes.

### 8. Kubernetes {#topic-kubernetes}

**L'image à retenir :** le responsable d'une flotte de conteneurs. Vous ne dites pas « démarre ce conteneur sur cette machine ». Vous dites « je veux 3 copies de l'API de la boutique, en permanence », et Kubernetes fait en sorte que ça reste vrai.

#### Q34. 🟢 Qu'est-ce que Kubernetes, et quelles sont ses parties principales ? {#kubernetes-architecture-basics}
**Réponse :**

- **Kubernetes** (K8s) fait tourner des conteneurs sur un groupe de machines, le **cluster**.
- Vous décrivez l'**état voulu** en YAML ; des **contrôleurs** le comparent à la réalité et corrigent l'écart.
- **Plan de contrôle** (le cerveau) : l'**API server** (toute commande passe par lui), **etcd** (la base du cluster), le **scheduler** (choisit une machine), le **controller manager** (exécute les boucles de contrôle).
- **Nœuds** (les travailleurs) : **kubelet** (démarre les conteneurs et rend compte), un **runtime de conteneurs**, **kube-proxy** ou équivalent (règles réseau).
- `kubectl` est le client en ligne de commande.

**Exemple :**

```bash
kubectl apply -f deployment.yaml   # « voici ce que je veux »
kubectl get nodes
kubectl get pods -o wide           # ce qui tourne vraiment, et où
```

**Pourquoi c'est un piège :** adopter Kubernetes pour une petite application. Une plateforme managée ou Docker Compose sur une machine peut suffire.

#### Q35. 🟢 Qu'est-ce qu'un Pod, et pourquoi ne pas lancer directement des conteneurs ? {#kubernetes-pod-doesn-kubernetes-just}
**Réponse :**

- Un **Pod** est la plus petite chose que Kubernetes exécute : un ou plusieurs conteneurs placés ensemble sur le même nœud.
- Ils partagent une adresse IP (ils se parlent par `localhost`) et peuvent partager du stockage.
- En général, un seul conteneur applicatif. Un **sidecar** est un assistant à côté de lui (envoi des logs, proxy).
- Kubernetes planifie, surveille et multiplie le Pod comme **une seule unité**.

**Exemple :**

```yaml
apiVersion: v1
kind: Pod
metadata: { name: web }
spec:
  containers:
    - name: app
      image: shop-api:1.4.2
      ports: [{ containerPort: 8080 }]
      volumeMounts: [{ name: logs, mountPath: /var/log/app }]
    - name: log-shipper
      image: fluent/fluent-bit:3.1
      volumeMounts: [{ name: logs, mountPath: /var/log/app }]
  volumes:
    - name: logs
      emptyDir: {}      # naît et meurt avec le Pod
```

**Pourquoi c'est un piège :** créer des Pods nus. Si le nœud meurt, rien ne les recrée ; utilisez un Deployment.

#### Q36. 🟢 Que sont un Deployment et un ReplicaSet ? {#kubernetes-deployment-replicaset}
**Réponse :**

- Un **ReplicaSet** maintient un nombre donné de Pods identiques : l'un meurt, un autre est créé.
- Un **Deployment** gère des ReplicaSets. Changer l'image crée un nouveau ReplicaSet et déplace les Pods progressivement ; l'ancien est gardé pour le **rollback**.
- On écrit des Deployments ; on n'écrit presque jamais de ReplicaSets.
- Des **labels** (petites étiquettes) et des **selectors** (un filtre sur les étiquettes) relient ces objets.

**Exemple :**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: orders }
spec:
  replicas: 3
  selector: { matchLabels: { app: orders } }
  template:
    metadata: { labels: { app: orders } }
    spec:
      containers:
        - name: app
          image: registry.example.com/orders:1.4.2
          ports: [{ containerPort: 8080 }]
```

```bash
kubectl rollout status deploy/orders
kubectl rollout undo deploy/orders      # retour à la version précédente
```

**Pourquoi c'est un piège :** `kubectl edit` en production. Le prochain déploiement depuis Git écrase votre changement.

#### Q37. 🟢 Pourquoi l'IP d'un Pod n'est-elle pas stable, et qu'apporte un Service ? {#isn-kubernetes-pod-ip-address}
**Réponse :**

- Les Pods apparaissent et disparaissent (plantage, mise à jour, panne de nœud), et chaque nouveau a une nouvelle IP.
- Un **Service** donne un nom et une IP virtuelle stables, et répartit les requêtes entre les Pods correspondant à son selector.
- Types :
    - `ClusterIP` (par défaut) : joignable à l'intérieur du cluster seulement.
    - `NodePort` : ouvre un port fixe sur chaque nœud.
    - `LoadBalancer` : demande au cloud un load balancer externe.

**Exemple :**

```yaml
apiVersion: v1
kind: Service
metadata: { name: orders-svc }
spec:
  selector: { app: orders }
  ports: [{ port: 80, targetPort: 8080 }]
# les autres applications appellent http://orders-svc, jamais une IP de Pod
```

**Pourquoi c'est un piège :** garder une IP de Pod dans la configuration « parce que ça marchait à mon test ». Ça casse au prochain redémarrage.

#### Q38. 🟢 Qu'est-ce qu'un Ingress ? {#kubernetes-ingress}
**Réponse :**

- Un **Ingress** est un ensemble de règles de routage HTTP de l'extérieur vers les Services : par nom d'hôte et chemin, avec HTTPS.
- Il lui faut un **contrôleur d'Ingress** (nginx, Traefik, celui du cloud) pour appliquer les règles. Sans lui, rien ne se passe.
- C'est le reverse proxy de Q9, configuré en YAML. La **Gateway API** est son successeur plus récent.

**Exemple :**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: shop }
spec:
  tls: [{ hosts: [shop.example.com], secretName: shop-tls }]
  rules:
    - host: shop.example.com
      http:
        paths:
          - { path: /api, pathType: Prefix, backend: { service: { name: orders-svc, port: { number: 80 } } } }
          - { path: /,    pathType: Prefix, backend: { service: { name: web-svc,    port: { number: 80 } } } }
```

**Pourquoi c'est un piège :** un Service `LoadBalancer` par application coûte un load balancer cloud chacun ; un seul Ingress peut en servir beaucoup.

#### Q39. 🟢 Quelle est la différence entre un ConfigMap et un Secret ? {#kubernetes-configmap-secret-common-misunderstanding}
**Réponse :**

- Les deux fournissent de la configuration aux Pods, en variables d'environnement ou en fichiers.
- **ConfigMap :** les réglages ordinaires. **Secret :** mots de passe, jetons, clés.
- Un Secret est seulement **encodé en base64** (une autre façon d'écrire le même texte), **pas chiffré**. Qui peut le lire peut le décoder.
- Protégez-le : activez le **chiffrement au repos** dans etcd, limitez qui peut lire les Secrets (**RBAC**), et pour des garanties plus fortes utilisez un gestionnaire de secrets (Q54).

**Exemple :**

```bash
$ kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
SuperSecretPassword123
```

**Pourquoi c'est un piège :** « c'est un Secret, donc c'est sûr », puis commiter son YAML dans Git.

#### Q40. 🟡 Que sont les probes liveness, readiness et startup ? {#kubernetes-liveness-readiness-startup-probes}
**Réponse :** une **probe** est une vérification de santé régulière.

| Probe | Question | En cas d'échec |
|---|---|---|
| **Liveness** | Est-il bloqué pour de bon ? | conteneur redémarré |
| **Readiness** | Peut-il servir des requêtes maintenant ? | retiré du Service, pas redémarré |
| **Startup** | A-t-il fini de démarrer ? | les autres probes attendent ; redémarré s'il n'y arrive jamais |

- La liveness doit être simple et ne doit **pas** dépendre de la base : redémarrer l'application ne répare pas la base.
- Sans readiness, le trafic arrive avant que l'application soit prête (S4).
- Spring Boot fournit `/actuator/health/liveness` et `/actuator/health/readiness`.

**Exemple :**

```yaml
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30          # jusqu'à 150 s pour démarrer
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
```

**Pourquoi c'est un piège :** une liveness agressive redémarre une application saine mais occupée et transforme un pic de charge en panne.

#### Q41. 🟡 Que se passe-t-il si un Pod n'a ni requests ni limits de ressources ? {#happens-kubernetes-pod-has-resource}
**Réponse :**

- Une **request** est ce que le scheduler réserve pour le Pod. Une **limit** est le maximum qu'il peut utiliser.
- Le CPU se compte en cœurs (`250m` = un quart de cœur) ; la mémoire en octets (`Mi`).
- **Sans request :** le scheduler place les Pods à l'aveugle ; sans request ni limit, le Pod est `BestEffort`, le premier **évincé** (supprimé) quand un nœud manque de mémoire.
- **Sans limit :** une fuite peut consommer tout le nœud et gêner les autres (**voisin bruyant**, S11).
- Au-delà de la limite mémoire, le conteneur est tué (137). Au-delà de la limite CPU, il est seulement ralenti (**throttling**, S17).

**Exemple :**

```yaml
resources:
  requests: { memory: "512Mi", cpu: "250m" }
  limits:   { memory: "512Mi" }
```

**Pourquoi c'est un piège :** « ça marche sans en développement ». Les deux problèmes n'apparaissent que quand le nœud est chargé.

#### Q42. 🟡 Comment l'Horizontal Pod Autoscaler décide-t-il de mettre à l'échelle ? {#horizontal-pod-autoscaler-hpa-decide}
**Réponse :**

- Le **HPA** ajoute ou retire des Pods pour garder une mesure proche d'une cible.
- En gros : `nouveaux replicas = actuels × (mesure / cible)`.
- L'usage CPU est mesuré **en pourcentage de la request** : sans request CPU, il ne peut rien calculer.
- Si l'application passe son temps à **attendre** (une base, un autre service), le CPU reste bas pendant qu'elle se noie. Mettez à l'échelle sur une meilleure mesure : requêtes par seconde, longueur de file.

**Exemple :**

```bash
kubectl autoscale deploy/orders --cpu-percent=70 --min=2 --max=10
kubectl get hpa
# NAME    REFERENCE           TARGETS         MINPODS  MAXPODS  REPLICAS
# orders  Deployment/orders   <unknown>/70%   2        10       2        <- pas de request : ne montera jamais
```

**Pourquoi c'est un piège :** « le HPA est configuré, donc ça passe à l'échelle ». Prouvez-le avec un test de charge.

#### Q43. 🟡 Comment fonctionne un rolling update, et comment éviter les erreurs pendant ? {#kubernetes-rolling-update-maxsurge-maxunavailable}
**Réponse :**

- Un **rolling update** remplace les anciens Pods par les nouveaux petit à petit.
- `maxSurge` : combien de Pods en plus peuvent exister pendant la mise à jour. `maxUnavailable` : combien peuvent manquer.
- Pour arrêter un Pod, Kubernetes le retire du Service **et** envoie `SIGTERM` à peu près en même temps. Des requêtes peuvent encore arriver un instant.
- Donc : attendre quelques secondes dans un hook `preStop`, terminer les requêtes en cours (`server.shutdown=graceful`), le tout dans `terminationGracePeriodSeconds`, après quoi vient `SIGKILL`. Voir [Spring S16](spring-architecture.md#deployment-causes-burst-failed-requests).

**Exemple :**

```yaml
strategy:
  rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
template:
  spec:
    terminationGracePeriodSeconds: 30
    containers:
      - name: app
        lifecycle:
          preStop:
            exec: { command: ["sleep", "5"] }
```

**Pourquoi c'est un piège :** croire que gérer `SIGTERM` suffit à obtenir zéro erreur.

#### Q44. 🟡 Que sont les StatefulSets, DaemonSets, Jobs et CronJobs ? {#kubernetes-statefulset-daemonset-job-cronjob}
**Réponse :**

| Type | Pour quoi | Exemple |
|---|---|---|
| **Deployment** | des copies interchangeables | une API |
| **StatefulSet** | des copies avec un nom fixe et leur propre disque | un cluster de base de données, Kafka |
| **DaemonSet** | un Pod sur chaque nœud | collecteur de logs ou de métriques |
| **Job** | une tâche exécutée une fois jusqu'au succès | un import de données |
| **CronJob** | un Job planifié | un rapport nocturne |

**Exemple :**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: report }
spec:
  schedule: "0 2 * * *"            # chaque jour à 02:00
  concurrencyPolicy: Forbid        # pas d'exécutions qui se chevauchent
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers: [{ name: report, image: shop-report:1.0 }]
```

**Pourquoi c'est un piège :** héberger sa base de production dans Kubernetes sans savoir la sauvegarder et la restaurer. Une base managée est souvent le meilleur choix.

#### Q45. 🟡 Comment fonctionne le stockage dans Kubernetes ? {#kubernetes-storage-volumes}
**Réponse :**

- Les fichiers d'un Pod disparaissent avec lui.
- Un **PersistentVolume** (PV) est un vrai disque. Un **PersistentVolumeClaim** (PVC) est une demande de disque : « 10 Gi, lecture et écriture ».
- Une **StorageClass** crée le disque automatiquement quand une demande apparaît.
- Un disque bloc cloud appartient en général à **une zone** et n'est monté que par un nœud à la fois.

**Exemple :**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: uploads }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
```

```yaml
# dans la spec du Pod
volumes:
  - name: data
    persistentVolumeClaim: { claimName: uploads }
```

**Pourquoi c'est un piège :** supprimer un claim peut supprimer le disque et ses données, selon la **reclaim policy** de la classe. Et un disque n'est pas une sauvegarde.

#### Q46. 🟡 Que sont les namespaces, le RBAC et les NetworkPolicies ? {#kubernetes-namespaces-rbac-networkpolicy}
**Réponse :**

- Un **namespace** est un dossier dans le cluster, pour une équipe ou un environnement. Il sépare les noms et les droits, **pas** le réseau.
- **RBAC** (contrôle d'accès par rôles) : un **Role** liste les actions permises ; un **RoleBinding** le donne à un utilisateur ou à un **ServiceAccount** (l'identité d'un Pod). Donnez le minimum de droits nécessaire.
- Par défaut, **chaque Pod peut parler à tous les Pods**. Une **NetworkPolicy** restreint cela, si le plugin réseau du cluster la prend en charge.

**Exemple :**

```yaml
# seuls les Pods orders peuvent joindre la base
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: db-from-orders }
spec:
  podSelector: { matchLabels: { app: db } }
  ingress:
    - from: [{ podSelector: { matchLabels: { app: orders } } }]
      ports: [{ port: 5432 }]
```

```bash
kubectl auth can-i delete pods -n prod --as=system:serviceaccount:prod:orders
```

**Pourquoi c'est un piège :** accorder `cluster-admin` pour faire disparaître une erreur.

#### Q47. 🟡 Comment garder un service disponible pendant les drains de nœuds et les pannes de zone ? {#keep-kubernetes-service-available-during}
**Réponse :** trois replicas sur le même nœud ne font pas de la haute disponibilité.

- **Interruptions planifiées** (le **drain** d'un nœud, vidé avant maintenance) : un **PodDisruptionBudget** (PDB) refuse une éviction qui laisserait trop peu de Pods. Il ne fait rien contre les plantages.
- **Perte d'un nœud ou d'une zone :** répartissez les copies avec des **topology spread constraints** ou de l'**anti-affinity** (« pas sur le même nœud »).
- Aussi : 3 replicas ou plus, des readiness probes, un arrêt progressif (Q43).
- Pièges : un PDB qui exige tous les replicas bloque toute mise à niveau (S21) ; une anti-affinity stricte avec plus de replicas que de nœuds laisse des Pods `Pending` ; les règles de répartition ne s'appliquent qu'au placement (le **descheduler** rééquilibre).

**Exemple :**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: orders }
spec:
  maxUnavailable: 1
  selector: { matchLabels: { app: orders } }
---
# dans la spec de Pod du Deployment
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway   # DoNotSchedule si c'est obligatoire
    labelSelector: { matchLabels: { app: orders } }
```

**Pourquoi c'est un piège :** la disponibilité vient de **l'endroit** où sont les Pods et de la façon dont on peut les interrompre, pas seulement de leur nombre.

#### Q48. 🟢 Quel problème Helm résout-il ? {#problem-helm-solve-raw-kubernetes}
**Réponse :**

- Le YAML brut est copié pour dev, staging et production avec de petites différences, et rien ne le regroupe en une version.
- **Helm** est un gestionnaire de paquets : un **chart** est un ensemble de modèles, un `values.yaml` par environnement les remplit, et chaque installation est une **release** numérotée qu'on peut annuler.
- **Kustomize** (intégré à `kubectl`) est une alternative plus simple : une base plus des correctifs.
- Pour une application simple, du YAML brut suffit.

**Exemple :**

```bash
helm upgrade --install orders ./chart -f values-prod.yaml
helm history orders
helm rollback orders 4
```

**Pourquoi c'est un piège :** ajouter des modèles là où rien ne varie.

#### Q49. 🟡 Un Pod ne fonctionne pas : quelles commandes lancez-vous, et dans quel ordre ? {#pod-isn-working-first-kubectl}
**Réponse :** d'abord **dans quel état** il est, puis **pourquoi**.

1. `get pods -o wide` : statut, redémarrages, nœud.

| Statut | Signification |
|---|---|
| `Pending` | ne peut pas être placé |
| `ImagePullBackOff` | problème d'image ou d'accès au registre |
| `CrashLoopBackOff` | démarre puis meurt, en boucle |
| `Running` mais `0/1` prêt | la readiness probe échoue |

2. `describe pod` : lire les **Events** en bas (placement, probes, image) et **Last State** (code de sortie, `OOMKilled`).
3. `logs`, avec `--previous` pour l'instance plantée et `-c` pour choisir un conteneur.
4. `exec` pour tester de l'intérieur ; `debug` si l'image n'a pas de shell.
5. Problème de trafic : `get endpoints <service>`. Vide = mauvais selector ou Pods pas prêts.
6. Ensuite `get events`, `top`, `rollout status`.

**Exemple :**

```bash
$ kubectl get pods -o wide
NAME          READY   STATUS             RESTARTS      AGE
api-7d9f-x2k  0/1     CrashLoopBackOff   5 (40s ago)   4m
$ kubectl describe pod api-7d9f-x2k | tail -15
    Last State:  Terminated  Reason: OOMKilled  Exit Code: 137
$ kubectl logs api-7d9f-x2k --previous
$ kubectl get endpoints api
$ kubectl debug -it api-7d9f-x2k --image=busybox --target=app
```

**Pourquoi c'est un piège :** modifier des choses avant d'avoir lu les Events et les logs précédents.

### 9. Livrer sans risque {#topic-releases}

**L'image à retenir :** changer une recette dans un restaurant plein. On peut passer table par table, remplacer toute la cuisine d'un coup, ou faire goûter quelques clients d'abord.

#### Q50. 🟡 Comparez les déploiements rolling, blue-green et canary. {#compare-blue-green-canary-rolling}
**Réponse :**

| Stratégie | Comment | Avantage | Coût |
|---|---|---|---|
| **Rolling** | remplacer les Pods petit à petit (défaut de Kubernetes) | simple, peu cher | une mauvaise version sert des utilisateurs ; rollback progressif |
| **Blue-green** | deux environnements complets, bascule de tout le trafic d'un coup | bascule et rollback instantanés | double infrastructure pendant le changement |
| **Canary** | une petite part du trafic réel d'abord, puis plus | meilleure vérification en conditions réelles | plus d'outillage |

Dans les trois cas, le schéma de base doit fonctionner avec les deux versions (S15).

**Exemple :**

```text
Rolling    : ancien -> [ancien, nouveau] -> nouveau
Blue-green : [blue] -> [blue + green testé] -> [green]
Canary     : ancien 95 % / nouveau 5 % -> 75/25 -> nouveau 100 %
```

**Pourquoi c'est un piège :** choisir la stratégie à la mode sans en payer le coût. Un rolling update bien testé suffit souvent.

#### Q51. 🟡 Que sont les feature flags, et comment revenir en arrière ? {#feature-flags-rollback}
**Réponse :**

- **Déployer** = le code est en production. **Publier** = les utilisateurs voient la fonctionnalité. Un **feature flag** (un interrupteur lu à l'exécution) sépare les deux.
- On peut activer une fonctionnalité pour certains utilisateurs, et la couper en quelques secondes sans déployer.
- **Rollback** = revenir à la version précédente : redéployer l'image précédente, ou `git revert` en GitOps.
- Le code revient facilement en arrière ; **les données, non**. Quand c'est impossible, on **avance** (roll forward) avec un correctif.
- Supprimez les vieux flags : chacun double les cas à tester.

**Exemple :**

```java
if (flags.isEnabled("new-checkout", user)) {
    return newCheckout.pay(order);
}
return oldCheckout.pay(order);
```

```bash
kubectl rollout undo deploy/orders
```

**Pourquoi c'est un piège :** un flag laissé des années que personne n'ose retirer.

#### Q52. 🟡 Que sont le GitOps et les métriques DORA ? {#gitops-dora-metrics}
**Réponse :**

- **GitOps :** Git contient l'état voulu des environnements. Un outil dans le cluster (Argo CD, Flux) l'applique et corrige les changements manuels. On déploie en fusionnant.
- Les **métriques DORA** mesurent la qualité de livraison d'une équipe :
    1. **Fréquence de déploiement.**
    2. **Délai de mise en production** d'un changement, depuis le commit.
    3. **Taux d'échec des changements :** part des déploiements qui causent un problème.
    4. **Temps de rétablissement du service.**
- Les deux premières mesurent la vitesse, les deux dernières la stabilité. Les bonnes équipes améliorent les deux, surtout par de **petits changements**.

**Exemple :**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: orders, namespace: argocd }
spec:
  project: default
  source: { repoURL: https://git.example.com/shop/gitops.git, path: envs/prod, targetRevision: main }
  destination: { server: https://kubernetes.default.svc, namespace: prod }
  syncPolicy: { automated: { prune: true, selfHeal: true } }
```

**Pourquoi c'est un piège :** faire des métriques des objectifs individuels. Les gens se mettent alors à tricher sur les chiffres.

### 10. Configuration et secrets {#topic-config}

**L'image à retenir :** le même appareil utilisé dans plusieurs pays : la machine est identique, seul l'adaptateur de prise change. La clé du coffre n'est pas scotchée sur la machine.

#### Q53. 🟢 Comment configurer la même application pour plusieurs environnements ? {#configuration-per-environment}
**Réponse :**

- L'**image ne change jamais** ; seuls changent les réglages donnés au démarrage : adresse de la base, niveau de log, feature flags.
- Utilisez des **variables d'environnement** ou des fichiers montés. C'est l'une des règles des **twelve-factor apps** (une liste connue de bonnes pratiques pour les applications cloud).
- Spring Boot lit `application.yml`, puis laisse les variables d'environnement l'emporter : `SPRING_DATASOURCE_URL` définit `spring.datasource.url`.
- Un build React est statique : les valeurs sont figées **au moment du build**. Pour les varier par environnement, utilisez la même URL relative (`/api`) ou chargez un petit fichier de config au démarrage.
- Arrêtez-vous au démarrage, avec un message clair, s'il manque un réglage obligatoire.

**Exemple :**

```yaml
# application.yml
spring:
  datasource:
    url: ${DB_URL}                      # obligatoire
    password: ${DB_PASSWORD}
logging.level.root: ${LOG_LEVEL:INFO}   # INFO par défaut
```

**Pourquoi c'est un piège :** des `if (env.equals("prod"))` disséminés dans le code : la production exécute alors des chemins que personne n'a testés.

#### Q54. 🔴 Comment gérer les secrets : Secrets Kubernetes, Vault ou external secrets operator ? {#application-secrets-managed-kubernetes-kubernetes}
**Réponse :** les risques : secrets commités dans Git, lisibles par trop de monde, jamais changés, et aucune trace de qui les a lus.

- Les Secrets Kubernetes bruts ne sont que du base64 (Q39) : il faut le chiffrement au repos, un RBAC strict, et ils doivent bien venir de quelque part.
- Gardez la source de vérité dans un **gestionnaire de secrets** (AWS Secrets Manager, Azure Key Vault, Google Secret Manager, HashiCorp Vault).
- L'**External Secrets Operator** ou le pilote CSI Secrets Store les copie dans le cluster avec l'identité propre de l'application : aucun mot de passe écrit dans le YAML.
- **Sealed Secrets** ou **SOPS** gardent des secrets *chiffrés* dans Git si vous n'avez pas de gestionnaire.
- **Vault** sait créer des **identifiants à durée courte** à la demande et tient des journaux d'audit détaillés, mais il faut l'exploiter.
- Règles : une identité par application avec le minimum de droits ; préférez les fichiers aux variables d'environnement (les variables apparaissent dans les dumps de crash et `docker inspect`) ; faites recharger à l'application un secret modifié ; faites une rotation régulière, et immédiate après une fuite ; scannez les dépôts (S9).

**Exemple :**

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: db-credentials }
spec:
  refreshInterval: 1h
  secretStoreRef: { name: aws-sm, kind: ClusterSecretStore }
  target: { name: db-credentials }
  data:
    - secretKey: password
      remoteRef: { key: prod/payments/db, property: password }
```

**Pourquoi c'est un piège :** supprimer du code un secret qui a fuité ne suffit pas ; il reste dans l'historique Git. **Changez le secret** d'abord.

### 11. Infrastructure as code {#topic-iac}

**L'image à retenir :** le plan d'un architecte. Au lieu de construire chaque pièce à la main et de mémoire, on écrit le plan et le constructeur produit la même maison à chaque fois.

#### Q55. 🟢 Qu'est-ce que Terraform, et comment ça marche ? {#terraform-basics}
**Réponse :**

- **Infrastructure as code** (IaC) : serveurs, réseaux et bases sont décrits dans des fichiers, relus et versionnés comme du code.
- **Terraform** (ou son fork open source OpenTofu) est **déclaratif** : vous écrivez ce que vous voulez, il trouve les étapes.
- Un **provider** parle à un cloud ; une **resource** est une chose à créer.
- `init` télécharge les providers, `plan` montre ce qui changerait, `apply` l'exécute, `destroy` supprime tout.

**Exemple :**

```hcl
provider "aws" {
  region = "eu-west-3"
}

resource "aws_s3_bucket" "uploads" {
  bucket = "shop-uploads-prod"
}
```

```bash
terraform init
terraform plan -out=tfplan   # lisez-le avant d'appliquer
terraform apply tfplan
```

**Pourquoi c'est un piège :** appliquer sans lire le plan. `-/+` veut dire « détruire puis recréer » : sur une base, c'est une perte de données.

#### Q56. 🟡 Que sont le state Terraform et le drift ? {#terraform-state-drift}
**Réponse :**

- Le **state** est la mémoire de Terraform : quel objet réel correspond à quelle ligne de code.
- Gardez-le **distant, partagé, verrouillé et chiffré** (par exemple dans un bucket S3), jamais dans Git : il peut contenir des secrets.
- **Drift** (dérive) = la réalité ne correspond plus au code, en général parce que quelqu'un a cliqué dans la console.
- Corrigez en décidant quel côté a raison : mettre le code à jour, ou appliquer pour le rétablir. On adopte des objets existants avec `import`.
- Protégez les ressources critiques avec `prevent_destroy`.

**Exemple :**

```hcl
terraform {
  backend "s3" {
    bucket       = "shop-tfstate"
    key          = "prod/terraform.tfstate"
    region       = "eu-west-3"
    encrypt      = true
    use_lockfile = true
  }
}
```

```bash
terraform plan -detailed-exitcode   # code de sortie 2 = il y a des différences (contrôle de drift en CI)
```

**Pourquoi c'est un piège :** deux personnes qui appliquent en même temps avec chacune un state local. Résultat : des ressources en double ou orphelines.

### 12. Observabilité et dépannage {#topic-observability}

**L'image à retenir :** le tableau de bord d'une voiture. Les voyants disent que quelque chose ne va pas, les jauges disent à quel point, et le rapport du mécanicien dit pourquoi. Le sujet complet est dans [Observabilité & performance](observability.md).

#### Q57. 🟢 Que sont les logs, les métriques, les traces et les health checks ? {#logs-metrics-traces-health}
**Réponse :** l'**observabilité**, c'est pouvoir comprendre ce que fait le système à partir de ce qu'il émet.

| Signal | Répond à | Exemples d'outils |
|---|---|---|
| **Métrique** : un nombre dans le temps | y a-t-il un problème ? de quelle ampleur ? | Prometheus + Grafana |
| **Trace** : le chemin d'une requête à travers les services | où part le temps ? | OpenTelemetry, Jaeger |
| **Log** : un événement écrit par l'application | que s'est-il passé exactement ? | Elasticsearch/Kibana, Loki |
| **Health check** | cette instance est-elle utilisable ? | Spring Actuator |

Un **trace id** commun dans chaque ligne de log les relie.

**Exemple :**

```json
{"time":"2026-03-02T10:02:01.442Z","level":"ERROR","traceId":"4bf92f35","msg":"payment refused","orderId":123}
```

**Pourquoi c'est un piège :** loguer des mots de passe, des jetons ou des données personnelles.

#### Q58. 🟡 Sur quoi alerter, et que faire pendant un incident ? {#alerting-incident-handling}
**Réponse :**

- Alertez sur ce que **ressentent les utilisateurs** : taux d'erreur, latence, disponibilité. Pas sur chaque pic de CPU (S22).
- **SLO** (objectif de niveau de service) : la cible, par exemple « 99,9 % des requêtes réussissent ». Le **budget d'erreur** est la part d'échecs qu'il autorise encore.
- Pendant un incident : **rétablir le service d'abord** (rollback, flag coupé, mise à l'échelle), communiquer, puis chercher la cause racine.
- Ensuite, un **post-mortem sans blâme** : ce qui s'est passé, pourquoi c'était possible, quelles actions l'empêchent.
- Un **runbook** est la procédure écrite pour une alerte connue.

**Exemple :**

```yaml
- alert: HighErrorRate
  expr: |
    sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
      / sum(rate(http_server_requests_seconds_count[5m])) > 0.05
  for: 5m
  annotations: { runbook: "https://wiki.example.com/runbooks/api-errors" }
```

**Pourquoi c'est un piège :** déboguer pendant une heure alors qu'un rollback d'une minute aurait aidé les utilisateurs.

#### Q59. 🟡 Quelle méthode suivre pour dépanner n'importe quel problème de production ? {#troubleshooting-method}
**Réponse :** le même schéma pour chaque problème :

1. **Symptôme :** qu'est-ce qui échoue exactement, pour qui, depuis quand ?
2. **Qu'est-ce qui a changé ?** Déploiement, configuration, trafic, données, certificat.
3. **Stopper les dégâts** si des utilisateurs souffrent (rollback, flag coupé).
4. **Localiser la couche**, de l'extérieur vers l'intérieur (tableau ci-dessous).
5. **Une hypothèse à la fois**, vérifiée par une commande ou un graphe.
6. **Corriger, vérifier, prévenir** (test, alerte, règle).

**Exemple :**

| Couche | Vérification |
|---|---|
| DNS | `dig shop.example.com` |
| TLS | `openssl s_client -connect shop.example.com:443` |
| Load balancer / Ingress | ses logs, `502` / `504` |
| Service | `kubectl get endpoints` |
| Pod | `kubectl get pods`, `describe`, `logs --previous` |
| Application | métriques, traces, logs |
| Base / dépendance | requêtes lentes, pool de connexions, son propre tableau de bord |

**Pourquoi c'est un piège :** changer plusieurs choses à la fois : on ne sait plus ce qui a réparé, ni ce qui a aggravé.

#### Q60. 🟡 La latence bondit juste après un déploiement : que vérifiez-vous, et dans quel ordre ? {#api-latency-jumps-right-after}
**Réponse :** **stabiliser d'abord, diagnostiquer ensuite.**

1. **Confirmer et délimiter :** est-ce que ça commence avec le déploiement ? Quels endpoints, Pods, utilisateurs ? Regardez le **p95** et le **p99** (le temps sous lequel finissent 95 % et 99 % des requêtes), pas la moyenne.
2. **Limiter les dégâts :** rollback ou arrêt du canary (Q50) ; garder la mauvaise version en staging pour l'étudier.
3. **Ce qui a changé :** code, montée de version d'une dépendance ou de la JVM, configuration, flags, migration (index manquant, verrou, voir [Persistance Q63](persistence-sql-postgres.md#safe-process-schema-migration-production)), replicas et limits.
4. **Suivre une requête :** les métriques disent *où*, les traces *quelle étape*, les logs *pourquoi*.
5. **Suspects habituels :** démarrage à froid (caches et pools vides, readiness trop tôt), nouveau **N+1** (une requête par ligne) ou index manquant, pool de connexions réduit, throttling CPU, timeout ou retry modifié, appel devenu synchrone, verrou sur un chemin chargé, trop de logs.
6. **Corriger et protéger :** reproduire avec un profiler ou un test de charge, ajouter un contrôle en CI, écrire le post-mortem.

**Exemple :**

```text
12:03 déploiement v2.14 -> 12:05 p95 /appointments 180 ms -> 2,4 s, p50 inchangé, erreurs stables
Trace : 2,1 s dans "SELECT ... FROM appointment WHERE patient_id = ?"  (lit toute la table)
Diff : la nouvelle requête filtre sur une colonne sans index
Action : rollback (12:11, p95 revenu à 190 ms) -> ajout de l'index CONCURRENTLY -> redéploiement en canary
```

**Pourquoi c'est un piège :** chercher le bug pendant que les utilisateurs souffrent. Et un p95 en hausse avec un p50 stable veut dire que seules **certaines** requêtes sont lentes : trouvez lesquelles.

#### Q61. 🔴 Racontez comment vous ramenez le p95 d'un endpoint de 9 secondes à 250 ms. {#reducing-endpoint-p95-latency-9}
**Réponse :** **mesurer, supposer, changer une chose, re-mesurer.**

1. **Référence et cible :** le p95 est à 9 s, l'objectif à 300 ms. Reproduire avec un test de charge sur des données réalistes.
2. **Trouver la partie lente sans deviner :** les traces montrent 8,4 s au même endroit ; un **profiler** (JFR, async-profiler), le log des requêtes lentes et `EXPLAIN (ANALYZE, BUFFERS)` la désignent ([Persistance Q51](persistence-sql-postgres.md#read-analyze-output-diagnose-slow), [Java Q90](java-core-jvm.md#profile-slow-cpu-hungry-java)).
3. **Causes habituelles :** N+1 ([Persistance Q68](persistence-sql-postgres.md#n-1-query-problem-name)), index manquant, filtrage en mémoire, pas de pagination, appels l'un après l'autre, attente d'une connexion, conversion d'objets énormes.
4. **Corriger la plus grosse part d'abord :** retirer 8,4 s sur 9 vaut mieux que polir les 0,6 restantes.
5. **Vérifier :** même charge, mêmes données, même machine ; comparer p50/p95/p99, débit, erreurs, usage de la base ; les tests passent toujours ([Spring Q86](spring-architecture.md#load-test-rest-api-gatling)).
6. **Dire les compromis :** un index ralentit les écritures, un cache peut être périmé.
7. **Le garder :** alerte p95 et budget de performance en CI.

**Exemple :**

```java
// Avant : 1 requête pour la liste + 2 par ligne (N+1), environ 800 requêtes
List<Appointment> list = repo.findByDay(day);
list.forEach(a -> dto.add(a.getDoctor().getName(), a.getPatient().getName()));

// Après : une seule requête, les seules colonnes utiles, paginée
@Query("""
  select new com.acme.AppointmentRow(a.id, a.start, d.name, p.name)
  from Appointment a join a.doctor d join a.patient p
  where a.day = :day order by a.start""")
Page<AppointmentRow> findRows(LocalDate day, Pageable pageable);
```

```sql
CREATE INDEX CONCURRENTLY idx_appt_day_start ON appointment (day, start_at);
```

```text
              avant    après correction N+1   + index   + DTO/page   + cache/parallèle
p95           9,0 s          1,2 s            0,30 s      0,18 s          0,12 s
requêtes BDD  801            3                3           2               1
```

**Pourquoi c'est un piège :** un résultat sans référence ni chiffres avant/après ressemble à de la chance. Dites aussi ce que vous n'avez **pas** fait (pas de cache prématuré, pas de réécriture).

#### Q62. 🔴 « Ça marche sur ma machine » mais échoue en CI ou en production : comment déboguer ? {#debugging-machine-fails-ci-production}
**Réponse :**

1. **Reproduire là où ça échoue**, si vous pouvez y ouvrir un shell.
2. **Comparer les deux environnements :** configuration et variables (Q53, [Spring S1](spring-architecture.md#service-perfectly-local-development-but), [Spring S3](spring-architecture.md#changes-application-properties-don-seem)), versions de l'image, du système et des bibliothèques, droits sur les fichiers, **fuseau horaire et locale** (les conteneurs sont souvent en UTC avec une locale minimale).
3. **Une régression récente ?** `git bisect` (Q13), lancé là où ça échoue.
4. **Corriger la cause :** rapprocher les environnements (lancer le même conteneur en local), ou retirer du code l'hypothèse cachée.

**Exemple :**

```bash
docker run --rm shop-api:ci-4812 env | sort > ci.env ; env | sort > local.env ; diff ci.env local.env
docker run --rm shop-api:ci-4812 sh -c 'date; locale; cat /etc/os-release | head -2'
kubectl debug -it pod/api-7d9f --image=busybox --target=app -- sh
git bisect start HEAD v1.8.0 && git bisect run ./ci-repro.sh
```

**Pourquoi c'est un piège :** deviner depuis son ordinateur au lieu de regarder l'environnement qui échoue.

## 🎯 Scénarios réels {#scenarios}

Regroupés dans le même ordre que les thèmes. Avant d'ouvrir une réponse, écrivez vos trois premières hypothèses.

### Réseau et Git

### S20. Les utilisateurs voient soudain des alertes de sécurité et les clients d'API échouent avec `x509: certificate has expired` {#users-suddenly-get-browser-security}
- **Symptômes :** à 02:14 un samedi, le navigateur affiche `NET::ERR_CERT_DATE_INVALID`, les appels des partenaires échouent, les appels mTLS internes aussi. Rien n'a été déployé.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** regarder le certificat réellement servi, puis chercher pourquoi le renouvellement a échoué : challenge cert-manager bloqué par une redirection ou un pare-feu, identifiants DNS expirés, limite de débit, certificat manuel dans l'agenda de personne, certificat renouvelé **non rechargé** par le serveur, ou autorité interne/intermédiaire expirée.
- **Exemple :**

  ```bash
  echo | openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -issuer -subject
  kubectl get certificate,certificaterequest,order,challenge -A
  kubectl describe challenge <name>   # "Waiting for HTTP-01 challenge propagation: 404"
  ```

- **Résolution :** rétablir d'abord le service (`cmctl renew`, ou installer un certificat à la main et recharger), puis corriger la cause. Revérifier chaque point d'entrée, aussi depuis l'extérieur.
- **Prévention :** renouvellement automatique (cert-manager/ACME), alertes 30, 14 et 7 jours avant expiration, un inventaire incluant les certificats internes et clients, des serveurs qui rechargent leurs certificats.

</details>

### S7. Un bug est apparu quelque part dans deux mois de commits {#regression-reported-but-unclear-last}
- **Symptômes :** cassé aujourd'hui, fonctionnait il y a deux mois, des centaines de commits entre les deux.
- **Diagnostic/résolution :** `git bisect` (Q13) : environ 9 étapes pour 300 commits.
- **Exemple :**

  ```bash
  git bisect start && git bisect bad HEAD && git bisect good v3.4.0
  git bisect run ./reproduce.sh
  ```

- **Prévention :** des commits petits et ciblés, et un moyen automatique de reproduire un bug.

### Docker

### S1. Un conteneur meurt sans cesse avec le code 137 et les logs ne montrent rien {#container-repeatedly-dies-exit-code}
- **Symptômes :** `docker ps -a` affiche `Exited (137)` ; aucun message d'arrêt.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `OOMKilled: true` veut dire que la limite mémoire a été dépassée et que le noyau a envoyé `SIGKILL` (Q24).
- **Exemple :**

  ```bash
  docker inspect mycontainer --format '{{.State.OOMKilled}}'   # true
  ```

- **Résolution :** usage stable mais limite trop basse : l'augmenter. Usage qui monte toujours : une fuite mémoire à corriger dans le code (scénarios S5, S21 de [Java](java-core-jvm.md)).
- **Prévention :** test de charge avant de choisir les limites ; alerter quand la mémoire **approche** de la limite.

</details>

### S2. L'application démarre mais n'atteint pas sa base, seulement en conteneur {#application-starts-successfully-but-immediately}
- **Symptômes :** même code et même configuration fonctionnent sur un ordinateur.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `localhost` dans le conteneur, c'est le conteneur lui-même (Q22).
- **Exemple :**

  ```yaml
  services:
    app:
      environment:
        - DB_HOST=localhost   # faux. Correction : DB_HOST=db
    db:
      image: postgres:17
  ```

- **Résolution :** utiliser le nom du service, ou `host.docker.internal` si la base tourne vraiment sur l'hôte.
- **Prévention :** ne jamais coder `localhost` en dur ; rendre les adresses configurables.

</details>

### S14. Les images ont tellement grossi que pipelines et déploiements sont lents {#docker-images-have-grown-large}
- **Symptômes :** build, push et pull prennent des minutes de plus qu'avant.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** l'image finale contient les outils de build (JDK, cache Maven, `node_modules` de développement).
- **Exemple :**

  ```bash
  docker images | grep myapp        # myapp 1.8GB
  docker history myapp:latest       # quelle couche est lourde ?
  ```

- **Résolution :** build multi-étapes (Q19), petite image de base d'exécution, `.dockerignore`.
- **Prévention :** multi-étapes par défaut ; suivre la taille des images en CI.

</details>

### CI/CD

### S8. La CI est verte mais la fonctionnalité casse en production {#ci-passes-cleanly-every-check}
- **Symptômes :** tous les tests et contrôles passent, les vrais utilisateurs ont une erreur.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le test et la production diffèrent : un simulateur qui se comporte mieux que le vrai service, une autre valeur de configuration ou de flag, ou simplement un chemin qu'aucun test ne couvre.
- **Exemple :**

  ```yaml
  PAYMENT_GATEWAY_URL: http://mock-gateway:8080   # le simulateur ne fait jamais de timeout ; le vrai, si
  ```

- **Résolution :** écrire un test qui échoue comme la production, corriger, et rapprocher l'environnement de test pour cette dépendance.
- **Prévention :** lister régulièrement les différences entre test et production.

</details>

### S15. Après un rollback, l'ancienne version échoue encore, car la base a changé {#after-blue-green-deployment-rolled}
- **Symptômes :** revenir à la version précédente devrait tout réparer, mais elle échoue maintenant sur la base.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** la migration de la nouvelle version n'est pas compatible avec l'ancien code. Le rollback de l'application n'annule pas le schéma.
- **Exemple :**

  ```sql
  ALTER TABLE orders DROP COLUMN legacy_status;   -- l'ancienne version l'utilise encore
  ```

- **Résolution :** annuler la migration est risqué dès qu'il y a de nouvelles données ; restaurer la colonne ou corriger en avançant. La prochaine fois, faire des changements additifs ([Persistance Q64](persistence-sql-postgres.md#safely-add-null-column-50)).
- **Prévention :** pour chaque migration, demander : « la version précédente peut-elle encore tourner dessus ? » (Q30)

</details>

### Kubernetes

### S3. Un Pod est en `CrashLoopBackOff` {#kubernetes-pod-repeatedly-enters-crashloopbackoff}
- **Symptômes :** le Pod redémarre avec un délai croissant et ne reste jamais debout.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `logs --previous` montre en général la raison : réglage manquant, exception au démarrage, dépendance injoignable. Pas de logs : `describe` et chercher `OOMKilled`.
- **Exemple :**

  ```bash
  $ kubectl logs orders-7d9f8-x2k4p --previous
  Error: required env var DATABASE_URL is not set
  $ kubectl describe pod orders-7d9f8-x2k4p | grep -A3 "Last State"
  ```

- **Résolution :** corriger l'erreur de démarrage, les limits ou le ConfigMap/Secret manquant.
- **Prévention :** échouer au démarrage avec un message qui nomme ce qui manque.

</details>

### S18. Un déploiement est bloqué en `ImagePullBackOff` {#new-deployment-stuck-imagepullbackoff-errimagepull}
- **Symptômes :** les nouveaux Pods ne démarrent pas, les anciens continuent de servir, le pipeline dit toujours « succès » car le YAML a été accepté.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** lire les Events de `describe pod` : tag faux ou jamais poussé, identifiants du registre absents ou expirés, pas d'accès réseau au registre, limite de débit (`toomanyrequests`), ou mauvaise architecture processeur (`no matching manifest`).
- **Exemple :**

  ```text
  Warning  Failed  kubelet  Failed to pull image "registry.example.com/orders:1.4.2": ... 401 Unauthorized
  ```

- **Résolution :** pousser le tag, renouveler le secret de pull, ouvrir le réseau, mettre les images de base en miroir, ou construire pour les deux architectures. Puis vérifier `kubectl rollout status`.
- **Prévention :** déployer seulement après un push réussi ; faire **attendre le rollout** par le pipeline et échouer au-delà d'un délai.

</details>

### S4. Des erreurs `502`/`503` quand les nouveaux Pods arrivent {#during-rollout-burst-502-503}
- **Symptômes :** erreurs seulement pendant les déploiements, sur les nouveaux Pods.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** la readiness probe est absente ou trop faible : le trafic arrive avant que l'application soit prête.
- **Exemple :**

  ```yaml
  # readinessProbe : (aucune)  -> trafic dès que le processus démarre
  ```

- **Résolution :** ajouter une readiness probe qui ne réussit que quand l'application peut vraiment servir (Q40).
- **Prévention :** tester un rollout sous charge en staging.

</details>

### S5. Des erreurs quand les anciens Pods sont arrêtés {#deployment-causes-burst-errors-specifically}
- **Symptômes :** contrairement à S4, les erreurs coïncident avec l'**arrêt** des Pods.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le Pod cesse d'accepter des connexions avant que le Service l'ait retiré de sa liste.
- **Exemple :**

  ```yaml
  terminationGracePeriodSeconds: 30
  # lifecycle.preStop : (aucun)
  ```

- **Résolution :** une courte attente en `preStop` et un arrêt progressif (Q43).
- **Prévention :** envoyer un trafic de test continu pendant un déploiement en staging et exiger zéro erreur.

</details>

### S10. L'autoscaling ne réagit pas alors que le service est surchargé {#autoscaling-doesn-kick-despite-service}
- **Symptômes :** latence et erreurs montent, pas le nombre de replicas.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** pas de request CPU (pas de référence), ou le CPU n'est pas le goulot car l'application attend autre chose (Q42).
- **Exemple :**

  ```bash
  kubectl get hpa orders-hpa     # TARGETS <unknown>/70%
  ```

- **Résolution :** définir des requests ; mettre à l'échelle sur les requêtes en cours ou la longueur de file.
- **Prévention :** vérifier par un test de charge que la mise à l'échelle a vraiment lieu.

</details>

### S11. Un Pod glouton ralentit ou évince des Pods sans rapport {#one-misbehaving-pod-causes-unrelated}
- **Symptômes :** des services sains se dégradent parce qu'autre chose sur le même nœud prend toute la mémoire ou le CPU.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** ce Pod n'a pas de limits (Q41).
- **Exemple :**

  ```bash
  kubectl top pods --sort-by=memory
  # batch-job-x  1800m  7500Mi   <- sans limite
  # orders-api    120m   180Mi   <- évincé alors qu'il est sain
  ```

- **Résolution :** poser des limits, puis corriger la cause de cette consommation.
- **Prévention :** exiger requests et limits par une politique d'admission (Kyverno, OPA), pas seulement en revue de code.

</details>

### S17. Le p99 vaut 10× la médiane, le CPU paraît bas et il n'y a aucune erreur {#latency-spikes-every-few-seconds}
- **Symptômes :** p99 2 s, médiane 80 ms, dents de scie régulières ; graphe CPU vers 40 %.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** **throttling CPU**. Une limite CPU s'applique par tranche de 100 ms : avec `500m`, l'application peut utiliser 50 ms de CPU, les brûle en 20 ms avec beaucoup de threads, puis attend, gelée. La moyenne le cache. Vérifier `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`, ou `nr_throttled` dans `/sys/fs/cgroup/cpu.stat`.
- **Exemple :**

  ```yaml
  resources:
    requests: { cpu: "250m", memory: "512Mi" }
    limits:   { cpu: "500m", memory: "512Mi" }
  ```

- **Résolution :** relever ou retirer la limite CPU en gardant une request réaliste (garder les limites mémoire) ; adapter les pools de threads JVM aux cœurs (`-XX:ActiveProcessorCount`). Vérifier que le throttling est proche de 0.
- **Prévention :** alerter sur le taux de throttling ; tester en charge avec les réglages de production.

</details>

### S19. Des appels vers des hôtes externes prennent parfois exactement 5 secondes, seulement dans le cluster {#calls-external-hosts-take-5}
- **Symptômes :** délais aléatoires de 5 s ou « unknown host » ; 50 ms depuis un ordinateur.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le DNS. Avec `ndots:5`, un nom de moins de 5 points est d'abord essayé avec chaque suffixe du cluster : une résolution devient plusieurs requêtes. Un paquet perdu ou un CoreDNS surchargé donne un **timeout de 5 s du résolveur** (les anciens noyaux perdent aussi des paquets DNS UDP sous charge). Tester avec `time nslookup` dans le Pod et lire les métriques CoreDNS.
- **Exemple :**

  ```text
  # /etc/resolv.conf dans le Pod
  search default.svc.cluster.local svc.cluster.local cluster.local
  options ndots:5
  ```

- **Résolution :** ajouter un point final (`api.partner.com.`) ou baisser `ndots`, réutiliser les connexions, ajouter des réplicas CoreDNS, ajouter NodeLocal DNSCache.
- **Prévention :** surveiller latence et erreurs de CoreDNS ; garder le DNS sur la checklist d'incident.

</details>

### S21. Une mise à niveau du cluster reste bloquée car un nœud ne se vide pas {#cluster-upgrade-hangs-hours-because}
- **Symptômes :** `Cannot evict pod as it would violate the pod's disruption budget`, répété pendant des heures.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** `kubectl get pdb -A` et chercher `ALLOWED DISRUPTIONS 0` : `minAvailable` égal au nombre de replicas, un seul replica avec `minAvailable: 1`, des Pods déjà en mauvaise santé, un volume lié à une zone pleine, ou des Pods sans contrôleur.
- **Exemple :**

  ```yaml
  spec:
    minAvailable: 1          # avec replicas: 1, aucune éviction n'est jamais permise
    selector: { matchLabels: { app: reports } }
  ```

- **Résolution :** passer à 2 replicas ou assouplir le PDB, réparer les Pods malades, relancer le drain. Dernier recours : supprimer le Pod et accepter une courte coupure.
- **Prévention :** préférer `maxUnavailable: 1`, au moins 2 replicas, une politique qui refuse les PDB impossibles, mettre à niveau le staging d'abord.

</details>

### Livraisons, secrets et exploitation

### S12. Un canary provoque des erreurs aléatoires qu'aucune des deux versions n'explique seule {#canary-release-causes-intermittent-errors}
- **Symptômes :** la même requête réussit parfois, échoue parfois, selon le Pod.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** l'ancienne et la nouvelle version ne sont pas compatibles sur quelque chose de partagé : contrat d'API, format de message ou schéma.
- **Exemple :**

  ```java
  // la nouvelle version exige un champ que les anciens clients n'envoient pas
  record ReserveRequest(String orderId, int quantity, String warehouseId) {}
  ```

- **Résolution :** abandonner le canary ; rendre le changement compatible dans les deux sens, puis réessayer.
- **Prévention :** vérifier la compatibilité avant toute livraison canary ou blue-green.

</details>

### S16. Une bascule blue-green coupe les connexions longues {#load-balancer-switch-during-blue}
- **Symptômes :** les clients WebSocket et long-polling sont déconnectés au moment de la bascule.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** les nouvelles connexions vont vers green, mais celles ouvertes sur blue sont coupées au lieu d'être vidées.
- **Exemple :**

  ```text
  bascule -> blue supprimé aussitôt -> les clients WebSocket subissent un reset brutal, sans trame de fermeture
  ```

- **Résolution :** **connection draining** : les nouvelles connexions vont vers green, blue reste un moment et ferme proprement les siennes pour que les clients se reconnectent.
- **Prévention :** traiter les connexions longues comme une exigence de la stratégie de livraison.

</details>

### S9. Le mot de passe de base d'un Secret Kubernetes est collé dans un chat {#database-credentials-kubernetes-secret-end}
- **Symptômes :** quelqu'un partage la sortie de `kubectl get secret -o yaml`, en la croyant protégée.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** le base64 n'est pas du chiffrement (Q39).
- **Exemple :**

  ```bash
  kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
  ```

- **Résolution :** changer le mot de passe tout de suite ([Spring S10](spring-architecture.md#secrets-scanner-security-review-flags)), puis supprimer le message.
- **Prévention :** former l'équipe, chiffrer au repos, limiter qui peut lire les Secrets.

</details>

### S6. Les requêtes d'un seul client ralentissent l'API pour tous {#single-client-excessive-request-volume}
- **Symptômes :** latence et erreurs montent ; une clé d'API envoie l'essentiel du trafic.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** pas de **rate limiting** ([API REST Q19](rest-api.md#http-caching-rate-limiting-api)) : un client abusif ou bogué (qui réessaie sans pause) prend tous les threads et connexions.
- **Exemple :**

  ```text
  api-key-a7f3: 480 000 requêtes/heure
  api-key-b2e1:   1 200 requêtes/heure
  ```

- **Résolution :** limiter par client maintenant, puis aider ce client à corriger ses réessais.
- **Prévention :** des limites de débit dès la première version.

</details>

### S13. Une panne met des heures à être localisée parmi de nombreux services {#outage-diagnosed-slowly-because-unclear}
- **Symptômes :** chaque équipe regarde son tableau de bord ; personne ne voit où la requête échoue.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** pas de **trace id** commun ni de tracing distribué ([Spring S15](spring-architecture.md#bug-spans-multiple-microservices-unclear)).
- **Exemple :**

  ```text
  service-a.log: 10:02:01.442 request received
  service-b.log: 10:02:01.503 forwarded to inventory     # la même requête ? impossible à dire
  ```

- **Résolution :** cette fois, comparer les logs à la main, puis ajouter le tracing partout.
- **Prévention :** propagation des traces, logs structurés centralisés et métriques standard dès le départ ([Observabilité Q15](observability.md#design-observability-stack-new-microservices)).

</details>

### S22. Le téléphone d'astreinte sonne toute la nuit pour des alertes qui se résolvent seules {#call-phone-rings-dozens-times}
- **Symptômes :** « CPU > 80 % » se déclenche 30 fois par nuit ; on coupe le son du canal ; un vrai incident a attendu 25 minutes.

> 🧠 **À essayer d'abord :** trois hypothèses et comment vérifier chacune.

<details markdown="1">
<summary>Afficher diagnostic, résolution & prévention</summary>

- **Diagnostic :** compter combien d'alertes ont demandé une action. Le bruit vient d'alertes sur des causes plutôt que sur les symptômes utilisateurs, de fenêtres trop courtes, de l'absence de `for:`, et de nombreuses alertes pour une seule panne.
- **Exemple :**

  ```yaml
  - alert: HighCPU        # réveille même quand aucun utilisateur n'est touché
    expr: avg(rate(container_cpu_usage_seconds_total[1m])) > 0.8
    for: 1m
  ```

- **Résolution :** alerter sur les symptômes et la **consommation du budget d'erreur** ([Observabilité Q14](observability.md#slos-error-budgets-drive-release)), grouper et inhiber les alertes liées, supprimer celles sur lesquelles personne n'agit.
- **Prévention :** un runbook et un responsable par alerte ; revoir la qualité des alertes après chaque semaine d'astreinte.

</details>

## 🗣️ Questions posées en entretien {#reported}

Des questions rapportées d'entretiens réels, avec de courtes réponses modèles. Dites chaque réponse à voix haute.

### Dépannage

#### R1. Comment déboguez-vous une erreur 404 Not Found ? {#debug-404-found-error}
**Réponse :** 404 = route ou ressource introuvable. Vérifiez l'URL et la méthode (orthographe, casse, slash final, chemin de base), la version déployée, les règles de routage et de réécriture de l'Ingress ou de la gateway, le DNS, et l'existence de l'objet (mauvais id ?). Appelez le service directement, sans la gateway, pour trouver la couche ; puis lisez ses logs d'accès.

### Scénarios de production ouverts

#### R2. Un déploiement a réussi mais les utilisateurs voient toujours l'ancienne version. Par où commencez-vous ? {#deployment-succeeded-but-traffic-going}
**Réponse :** suivez la requête depuis l'utilisateur : cache du navigateur et du CDN, DNS, cible du load balancer, **selector et labels du Service** (`kubectl get endpoints` montre où va vraiment le trafic), état du rollout, image réellement exécutée (`describe pod`), readiness des nouveaux Pods, poids blue-green ou canary, un feature flag, sessions collantes.

#### R3. Les Pods paraissent sains mais les utilisateurs ont des 504. Que faites-vous ? {#kubernetes-app-healthy-per-kubectl}
**Réponse :** `Running` veut seulement dire que le processus tourne. Vérifiez readiness et endpoints, le timeout de l'Ingress face au temps de réponse réel, traces et logs des étapes lentes, le throttling CPU, des pools de connexions ou de threads épuisés, une base ou dépendance lente, le retard de l'autoscaling, DNS et NetworkPolicies. Appelez le service avec `curl` depuis l'intérieur du cluster pour isoler la couche.

#### R4. Votre facture AWS a triplé en une nuit sans déploiement. Que faites-vous ? {#aws-bill-spiked-3x-overnight}
**Réponse :** 1) Cost Explorer groupé par service, compte, région et type d'usage. 2) Descendre aux ressources : NAT gateway et transfert de données, requêtes S3, autoscaling emballé, machines oubliées, logs. 3) CloudTrail : qui a créé quoi ; suspecter des identifiants volés (minage de cryptomonnaie). 4) Stopper la dépense et changer les clés. 5) Ajouter budgets, alertes d'anomalie et tags.

#### R5. Le pipeline prend 40 minutes ; ramenez-le sous 10 sans plus de matériel. {#ci-cd-pipeline-takes-40}
**Réponse :** mesurer d'abord chaque étape. Puis mettre en cache dépendances et couches Docker, paralléliser jobs indépendants et lots de tests, ne lancer que les modules touchés, échouer vite, alléger les images, déplacer les longs tests de bout en bout après la fusion ou la nuit, et supprimer les étapes inutiles.

#### R6. L'exploitation dit que tout est stable, les développeurs disent que c'est lent, les tableaux de bord sont verts. Qui croire ? {#sre-says-infra-stable-dev}
**Réponse :** les utilisateurs. Les tableaux de bord mesurent la mauvaise chose. Regardez le p95/p99 vu par les utilisateurs, le real-user monitoring, un test de bout en bout scripté, la saturation, les dépendances et la trace d'une requête lente. Puis alertez sur ce que ressentent les utilisateurs, pour que « vert » veuille dire « sain ».

#### R7. `terraform apply` échoue à cause d'un drift sur une infrastructure critique en service. {#terraform-apply-failing-due-drift}
**Réponse :** ne pas appliquer à l'aveugle. Lire `terraform plan`, décider quel côté a raison, puis mettre le code à jour, réparer le state avec `import` ou `state mv`, ou annuler prudemment le changement manuel. Sauvegarder le state, répéter sur une copie, éviter `-target` sauf dernier recours, protéger avec `prevent_destroy`, et contrôler le drift en CI (Q56).

#### R8. Votre script de rollback échoue pendant une panne, à 5 minutes de la rupture du SLA. {#rollback-script-fails-during-production}
**Réponse :** choisir le retour sûr le plus rapide. Déclarer l'incident et répartir les rôles, puis : `kubectl rollout undo` ou redéployer la dernière bonne image, basculer un feature flag ou le trafic, faire un failover, ou offrir un service réduit. Communiquer. Ensuite, réparer le script et répéter les rollbacks.

#### R9. Une mise à niveau du cluster a réussi en staging mais cassé le DNS en production. {#kubernetes-cluster-upgrade-staging-but}
**Réponse :** rétablir d'abord : `kubectl rollout undo deploy/coredns -n kube-system` ou restaurer son ConfigMap, puis tester le DNS depuis un Pod. Ensuite chercher la différence staging/production (versions des add-ons, Corefile personnalisé, NetworkPolicy, nœuds). La prochaine fois, mettre à niveau avec de nouveaux node pools et répéter sur un cluster semblable à la production.

#### R10. Parlez d'une panne que VOUS avez causée. {#real-scenario-introduced-failure-infrastructure}
**Réponse :** une question comportementale. Utilisez **STAR** (Situation, Tâche, Action, Résultat), assumez l'erreur, expliquez comment vous l'avez vue et contenue, ce que vous avez appris et quel garde-fou vous avez ajouté. Préparez une histoire vraie.

### Dépannage en production

#### R11. Un service Spring Boot marche en dev mais plante chaque nuit à 2 h. {#service-crashes-every-night-2am}
**Réponse :** trouvez **ce qui tourne à 2 h** : tâches planifiées, imports batch, sauvegardes, maintenance de la base, expiration de jeton ou de cache. Comparez l'heure du crash aux graphes de mémoire, ramasse-miettes, threads et pool de connexions. Code 137 (`OOMKilled`), `OutOfMemoryError` ou liveness en échec ? Coupables habituels : un job qui charge tout en mémoire, une **fuite de connexions**, un pool de threads saturé. Activez `-XX:+HeapDumpOnOutOfMemoryError`, puis paginez ou traitez en flux, bornez les pools, déplacez le job dans son propre worker.

#### R12. Le temps de réponse est de 20 ms, mais de 8 s en charge, sans erreurs. {#latency-spikes-8s-under-load-no-errors}
**Réponse :** pas d'erreurs et des temps longs = de l'**attente**. Trouvez l'attente de quoi : pool de threads ou de connexions (`hikaricp_connections_pending`), pauses du ramasse-miettes, verrous ou requêtes lentes en base, appel aval sans timeout, throttling CPU, bloc `synchronized`. Utilisez la trace d'une requête lente, des thread dumps pendant le pic et un test de charge. 8 s est souvent la valeur d'un timeout, qui désigne le coupable.

#### R13. Une livraison du vendredi rend tout lent le lundi, sans changement depuis. {#friday-deploy-slow-by-monday-no-code-change}
**Réponse :** quelque chose s'accumule ou change avec le temps : une fuite (mémoire, connexions, fichiers, threads), des données qui grossissent et changent un plan de requête, un cache expiré, une tâche hebdomadaire, le trafic du lundi, un certificat ou un jeton, un disque plein. Comparez les graphes de vendredi et lundi, revoyez ce qui a été livré (flags, migrations, index), et faites un rollback ou désactivez si la tendance le désigne.

#### R14. Tout va bien avec 100 lignes, ça échoue à grande échelle ; les tableaux de bord sont verts. {#works-with-100-rows-fails-at-scale-green-dashboards}
**Réponse :** croire les utilisateurs. « Vert » veut souvent dire des moyennes et des health checks qui cachent les requêtes les plus lentes. Vérifiez le p99 par endpoint, le real-user monitoring et la latence du load balancer. Pour le passage à l'échelle, cherchez boucles en O(n²), N+1, absence de pagination, index manquant, filtrage en mémoire. Reproduisez avec des données réalistes, lisez `EXPLAIN ANALYZE`, puis ajoutez un SLO sur la latence utilisateur.

#### R15. Les applications Java demandent beaucoup plus de CPU au démarrage dans Kubernetes. {#java-needs-more-cpu-at-startup-kubernetes}
**Réponse :** le démarrage (chargement des classes, compilation, construction du contexte Spring) consomme beaucoup de CPU pendant un court moment. Laissez assez de temps avec une **startup probe**, gardez la request au niveau normal avec une limite CPU haute ou absente, envisagez le **redimensionnement de Pod sur place** (versions récentes de Kubernetes), et démarrez plus vite : moins de beans, démarrage paresseux, CDS, Spring AOT, image native GraalVM ou CRaC. Faites en sorte que l'autoscaling ignore le pic de démarrage.

#### R16. Comment exécuter un script toutes les 2 heures, et pourquoi Prometheus ou Zabbix ? {#schedule-script-every-two-hours-prometheus-zabbix}
**Réponse :** sur une machine, `cron` (`0 */2 * * *`) ou un timer systemd. Dans Kubernetes, un **CronJob** avec `concurrencyPolicy: Forbid` ; rendez le script rejouable sans danger, avec un timeout et une alerte en cas d'échec. Dans Spring, `@Scheduled` s'exécute sur **chaque** instance : ajoutez un verrou (ShedLock). **Prometheus** va chercher les métriques et convient aux environnements cloud changeants ; **Zabbix** utilise des agents et convient aux serveurs classiques et aux équipements réseau.

## 🎤 Quiz oral {#oral-quiz}

Répondez à chaque question **à voix haute en 2 à 3 minutes** sans regarder : contexte → options → décision → compromis. Notez-vous : **0** rien · **1** définition seule · **2** plus un exemple · **3** plus compromis et un piège. Sous 24/30, refaites les points faibles deux semaines plus tard.

1. Q61. Racontez comment vous ramenez le p95 d'un endpoint de 9 secondes à 250 ms.
2. Q21. Où doivent vivre les données : volumes, bind mounts ou le conteneur lui-même ?
3. Q42. Comment l'Horizontal Pod Autoscaler décide-t-il de mettre à l'échelle ?
4. Q32. Concevez un pipeline pour un service de paiement sans coupure et avec rollback rapide.
5. Q54. Comment gérer les secrets ?
6. S1. Un conteneur meurt sans cesse avec le code 137 et les logs ne montrent rien.
7. S22. Le téléphone d'astreinte sonne toute la nuit pour des alertes qui se résolvent seules.
8. Q9. Quelle est la différence entre un reverse proxy et un load balancer ?
9. Q40. Que sont les probes liveness, readiness et startup ?
10. Q50. Comparez les déploiements rolling, blue-green et canary.

## 📌 Cheat-sheet {#cheat-sheet}

### Linux et réseau

- **Signaux** — `SIGTERM` demande, `SIGKILL` impose. Code `143` = terminé, `137` = tué.
- **Droits** — r=4, w=2, x=1 ; jamais `777`.
- **Erreurs** — nom non résolu = DNS ; refusé = rien n'écoute ; timeout = pare-feu ou machine arrêtée.
- **502 / 504** — réponse mauvaise ou absente / trop lente.
- **Certificats** — renouvellement automatique, alertes à 30/14/7 jours.

### Git et builds

- **Branche partagée** — `revert`, jamais `reset` + push forcé.
- **Rebase** — seulement ses commits non partagés. **`bisect`** — trouve le mauvais commit en O(log n).
- **Builds reproductibles** — wrapper, lock file commité, `npm ci`, pas de `latest`.

### Docker

- **Conteneur vs VM** — noyau partagé : léger, isolation plus faible.
- **Cache** — les lignes qui changent peu d'abord. **Multi-étapes** — livrer le seul résultat.
- Utilisateur **non root**, `ENTRYPOINT` en forme exec, aucun secret dans les images.
- **Données** — volumes nommés ; la couche d'écriture meurt avec le conteneur ; `compose down -v` supprime les données.
- **`localhost`** — le conteneur lui-même ; utiliser les noms de services.

### CI/CD et livraisons

- **Fail fast** — contrôles peu coûteux d'abord. **Construire une fois, promouvoir la même image.**
- **Migrations** — étendre, migrer, contracter.
- **Rolling / blue-green / canary** — peu cher / bascule instantanée / test sur trafic réel.
- **Feature flag** — déployer n'est pas publier.

### Kubernetes

- **Deployment** maintient les Pods, **Service** donne un nom stable, **Ingress** fait entrer le HTTP.
- **Diagnostic** — `get pods` → `describe` → `logs --previous` → `get endpoints`.
- **Probes** — liveness redémarre, readiness retire du trafic, startup attend.
- **Ressources** — request pour placer, limit pour contenir ; la limite CPU peut brider ; le HPA a besoin des requests.
- **Zéro erreur au rollout** — readiness + `preStop` + arrêt progressif.
- **Disponibilité** — répartir entre zones ; le PDB ne protège que des interruptions planifiées.
- **Sécurité** — les Secrets ne sont pas chiffrés ; RBAC au moindre privilège ; NetworkPolicy pour restreindre le trafic.

### Infrastructure, configuration et exploitation

- **Terraform** — lire le plan ; state distant et verrouillé ; surveiller le drift.
- **Configuration** — même image, réglages différents.
- **Secrets** — gestionnaire externe ; rotation immédiate après une fuite.
- **Incidents** — rétablir d'abord, expliquer ensuite ; alerter sur les symptômes utilisateurs.
- **Latence** — mesurer, trouver la plus grosse part, corriger une chose, re-mesurer (p95/p99).
