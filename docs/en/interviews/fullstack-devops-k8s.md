# Full Stack & DevOps

This module follows an application from your laptop to production. It is ordered as a **learning path**: read it from top to bottom if you are new, or jump to a topic if you are revising. Each topic opens with a plain-language analogy, then goes from the basic question (🟢) to the trap seniors are asked about (🟡) and the open question (🔴). Command references live in the [Linux](../notes/linux.md), [Git](../notes/git.md), [Docker](../notes/docker.md), [Kubernetes](../notes/kubernetes.md) and [Terraform](../notes/terraform.md) notes.

**Legend:** 🟢 fundamentals · 🟡 senior trap · 🔴 expert / open. `Q` = detailed question, `S` = real-world scenario, `R` = reported interview question.

**Running example:** a small online shop. The front end is **React**, the API is **Spring Boot**, the database is **PostgreSQL**.

```text
browser  ->  React files (HTML, JS, CSS)
         ->  https://shop.example.com/api/orders  ->  Spring Boot  ->  PostgreSQL
```

## 🧭 Study path

1. [The big picture](#topic-big-picture)
2. [Linux](#topic-linux)
3. [Networking and HTTP](#topic-network)
4. [Git](#topic-git)
5. [Build tools](#topic-build)
6. [Docker](#topic-docker)
7. [CI/CD](#topic-cicd)
8. [Kubernetes](#topic-kubernetes)
9. [Releasing safely](#topic-releases)
10. [Configuration and secrets](#topic-config)
11. [Infrastructure as code](#topic-iac)
12. [Observability and troubleshooting](#topic-observability)

Then practise with the [real-world scenarios](#scenarios), the [reported questions](#reported), the [oral quiz](#oral-quiz) and the [cheat-sheet](#cheat-sheet).

## 📘 Core topics

### 1. The big picture {#topic-big-picture}

**Think of it like this:** a restaurant chain. A recipe is written (code), cooked the same way every time (build), packed in identical boxes (container), delivered to the branches (deployment), and someone checks that customers are served (monitoring).

#### Q1. 🟢 How does code get from your laptop to a user? {#code-laptop-to-user}
**Answer:** in a typical team, every change takes the same road:

1. You write code and save it with **Git** (the history of the code).
2. You open a **pull request** (PR): teammates review the change before it joins the `main` branch.
3. **CI** (Continuous Integration: a server that runs automatically on every push) builds the code and runs the tests.
4. The result is packaged once as an **artifact**: a jar, or a **container image** (the app plus everything it needs to run).
5. **CD** (Continuous Delivery) deploys that artifact to **staging** (a rehearsal copy), then to **production** (what real users use).
6. **Monitoring** tells you whether it works. If not, you go back to the previous version (**rollback**).

**DevOps** is not a job title first: it means the people who build the software also care about how it runs.

**Example:**

```mermaid
flowchart LR
    A[Laptop] -->|git push| B[Pull request]
    B --> C[CI: build + test]
    C --> D[(Image registry)]
    D --> E[Staging]
    E --> F[Production]
    F --> G[Monitoring]
    G -->|bug or idea| A
```

**Why it's a trap:** "it works on my machine" is step 1 out of 6. A feature is done when it runs in production and you can see that it works.

#### Q2. 🟢 How do the React front end, the API and the database fit together? {#react-api-database-fit-together}
**Answer:**

- The React code is **built** into static files (HTML, JavaScript, CSS). A web server or a **CDN** (servers close to users that store copies of files) just sends them.
- Those files run **in the user's browser**. The browser then calls the API with HTTP.
- The API (Spring Boot) checks the request, applies the business rules and reads or writes the database.
- **Only the API talks to the database.** The browser never does.
- A **full-stack developer** can follow one feature through all of these layers.

**Example:**

```text
1. GET https://shop.example.com/          -> web server returns index.html + app.js
2. app.js runs: fetch("/api/orders/123")
3. Spring Boot: SELECT ... FROM orders WHERE id = 123
4. 200 {"id":123,"status":"PAID"}         -> React displays it
```

**Why it's a trap:** anything shipped in the JavaScript bundle is public. A database password or a private API key placed in a React environment variable can be read by every visitor.

### 2. Linux {#topic-linux}

**Think of it like this:** a building. Programs are tenants (**processes**), each with an identity card (**user**), allowed into some rooms only (**permissions**), and reachable through a numbered door (**port**).

Servers and containers run Linux, so these few notions come back everywhere below.

#### Q3. 🟢 What is a process, and how do you stop one properly? {#linux-process-signals}
**Answer:**

- A **process** is a running program. It has a number, the **PID**.
- You stop it by sending a **signal** (a short message from the system):
    - `SIGTERM` (15): "please finish and exit". The program can catch it and clean up.
    - `SIGKILL` (9): "stop now". The program cannot catch it, so nothing is saved or logged.
- When a process ends it returns an **exit code**: `0` means success, anything else means failure. A code above 128 means "killed by a signal": `143` = 128 + 15, `137` = 128 + 9.

**Example:**

```bash
ps aux | grep java        # find the process and its PID
kill 4211                 # sends SIGTERM: Spring Boot closes connections and exits
kill -9 4211              # sends SIGKILL: last resort only
echo $?                   # exit code of the last command
```

**Why it's a trap:** using `kill -9` by habit. In-flight requests are cut and no shutdown code runs.

#### Q4. 🟢 How do Linux users and file permissions work? {#linux-users-permissions}
**Answer:**

- Every file has an **owner**, a **group** and permissions for three audiences: owner, group, others.
- Three permissions: **r** (read), **w** (write), **x** (execute, or enter a directory).
- In numbers: r = 4, w = 2, x = 1. So `640` means owner read+write, group read, others nothing.
- **root** is the administrator and can do everything. Run applications as a normal user, so that a hacked app cannot do everything.

**Example:**

```bash
ls -l app.conf            # -rw-r----- 1 shop shop 512 app.conf
chmod 640 app.conf        # set permissions
chown shop:shop app.conf  # set owner and group (needs administrator rights)
chmod +x deploy.sh        # make a script executable
```

**Why it's a trap:** "fixing" a `Permission denied` with `chmod 777` lets every user and process change the file.

#### Q5. 🟢 A server misbehaves: how do you check ports, logs, environment variables and disk? {#linux-ports-logs-env-disk}
**Answer:** four quick questions cover most cases:

- **Is it listening?** A **port** is a numbered door on a machine (80 HTTP, 443 HTTPS, 5432 PostgreSQL, 8080 a common app port).
- **What does it say?** Read the **logs**, the lines the program writes about what it does.
- **How is it configured?** An **environment variable** is a named value given to a process when it starts.
- **Is the machine full?** A full disk or no free memory breaks programs in strange ways.

**Example:**

```bash
ss -ltnp                          # listening ports and the process behind each
tail -f /var/log/shop/app.log     # follow a log file
journalctl -u shop -n 100         # logs of a systemd service (systemd starts and restarts services)
env | grep DB_                    # environment variables of your shell
df -h                             # free disk space
free -h                           # free memory
```

**Why it's a trap:** restarting first. A restart can destroy the evidence, and the problem comes back.

### 3. Networking and HTTP {#topic-network}

**Think of it like this:** sending a parcel. You look up the address (**DNS**), go to the building (**IP address**), ring the right door (**port**), check the identity of who opens (**TLS**), then hand over your request (**HTTP**).

#### Q6. 🟢 What are DNS, IP addresses, ports and TCP? {#dns-ip-port-tcp}
**Answer:**

- An **IP address** identifies a machine on a network, for example `203.0.113.10`.
- A **port** identifies one program on that machine.
- **DNS** (Domain Name System) is the phone book: it turns `shop.example.com` into an IP address. Answers are cached for a time called **TTL**.
- **TCP** is the protocol that carries data reliably: it opens a connection, keeps the order and resends what is lost. **UDP** sends without these guarantees.
- `localhost` (`127.0.0.1`) means "this same machine".

**Example:**

```bash
dig +short shop.example.com        # DNS: name -> IP address
nc -vz shop.example.com 443        # can I open a TCP connection to this port?
```

Reading the error tells you where to look:

```text
Could not resolve host   -> DNS problem
Connection refused       -> machine reached, nothing listens on that port
Connection timed out     -> no answer at all: firewall, wrong address, machine down
```

**Why it's a trap:** a DNS change is not instant: machines keep the old address until the TTL expires.

#### Q7. 🟢 What are HTTPS and TLS certificates? {#https-tls-certificates}
**Answer:**

- **HTTP** is the protocol of the web: a client sends a request, a server sends a response.
- **HTTPS** is HTTP inside **TLS**, which encrypts the exchange and proves who the server is.
- The server shows a **certificate**: "this key belongs to `shop.example.com`, valid until this date", signed by a **certificate authority** (CA) that browsers trust.
- Certificates **expire**. Renew them automatically (see S20).
- **mTLS** (mutual TLS): both sides show a certificate, often between services.

**Example:**

```bash
echo | openssl s_client -connect shop.example.com:443 -servername shop.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

**Why it's a trap:** turning certificate checks off (`curl -k`, a trust-all Java client) to "make it work" removes the protection: anyone in the middle can pretend to be the server.

#### Q8. 🟢 What does `curl -v` show of an HTTPS call, step by step? {#curl-verbose-https-request-steps}
**Answer:** `curl` is a command-line HTTP client. With `-v` (verbose) it shows everything between typing a URL and getting the response:

1. **DNS resolution**: the name becomes an IP address.
2. **TCP connection** (or **QUIC**, over UDP, for HTTP/3).
3. **TLS handshake**: the certificate is checked (name, dates, chain up to a trusted authority) and encryption keys are agreed.
4. **HTTP request**, then **response**.

HTTP/2 sends many requests at once over one TCP connection. HTTP/3 runs on QUIC so that one lost packet no longer blocks all the other requests (**head-of-line blocking**).

**Example:**

```text
$ curl -v https://api.example.com/trades/T1
*   Trying 203.0.113.10:443...                          <- DNS done, TCP connection opening
* Connected to api.example.com
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 <- TLS handshake done
* Server certificate: subject: CN=api.example.com       <- certificate verified
> GET /trades/T1 HTTP/2                                 <- request
> Host: api.example.com
> Authorization: Bearer eyJhbGciOi...
< HTTP/2 200                                            <- response
< content-type: application/json
< cache-control: max-age=60
```

**Why it's a trap:** pasting `curl -v` output in a ticket without removing the `Authorization` header gives your token away.

#### Q9. 🟡 What is the difference between a reverse proxy and a load balancer? {#reverse-proxy-load-balancer}
**Answer:**

- A **reverse proxy** is a front door: it receives requests and forwards them to the right server behind it. It can also handle HTTPS, serve static files, compress and limit requests.
- A **load balancer** shares requests between several copies of the same application and stops using copies that fail their **health check** (a test request).
- One tool often does both: **nginx**, HAProxy, Traefik, or a cloud load balancer.
- **502** means the proxy got a bad answer or none from the app. **504** means the app answered too slowly.

**Example:**

```nginx
upstream api { server app1:8080; server app2:8080; }   # load balancing

server {
    listen 80;
    root /usr/share/nginx/html;                        # the built React files
    location /     { try_files $uri /index.html; }     # React routes work on refresh
    location /api/ {                                   # reverse proxy to Spring Boot
        proxy_pass http://api;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Why it's a trap:** behind a proxy the app sees the proxy's address and plain HTTP. Without the `X-Forwarded-*` headers, redirects and logged client IPs are wrong.

> **Related, covered in the REST API module:** why the browser raises a [CORS error](rest-api.md#cors-csrf-basics), how to handle [large uploads and downloads](rest-api.md#file-upload-download), and how to [push updates](rest-api.md#push-updates-sse-websocket) (polling, SSE, WebSocket).

### 4. Git {#topic-git}

**Think of it like this:** save points in a video game. Each **commit** is one, a **branch** is a separate playthrough, and merging brings two playthroughs together.

#### Q10. 🟢 What is the daily Git workflow with pull requests? {#git-daily-workflow-pull-requests}
**Answer:**

- A **repository** holds the project and its history. **Remote** = the shared copy (GitHub, GitLab).
- You work on your own **branch**, so `main` always works.
- A change goes: edit, **stage** (`add`: choose what to save), **commit** (save it locally), **push** (send it), open a **pull request**, get a review and green CI, merge.
- Small commits and small pull requests are reviewed faster and are easier to undo.

**Example:**

```bash
git switch main && git pull              # start from the latest code
git switch -c feat/order-filter          # new branch
git add src/OrderController.java
git commit -m "feat: filter orders by status"
git push -u origin feat/order-filter     # then open the pull request
```

**Why it's a trap:** `git add .` without reading `git status` first commits passwords, build folders and debug files. List them in `.gitignore`.

#### Q11. 🟢 How do you resolve a conflict and undo a mistake in Git? {#git-conflicts-undo}
**Answer:**

- A **conflict** happens when two branches changed the same lines. Git marks both versions; you keep the right result, remove the markers, `add`, and continue.
- To undo, pick by situation:

| Situation | Command |
|---|---|
| Discard a local change not yet committed | `git restore file` |
| Unstage a file | `git restore --staged file` |
| Fix the last commit (not pushed) | `git commit --amend` |
| Undo a commit already pushed | `git revert <hash>` (adds a new, opposite commit) |
| Find a "lost" commit | `git reflog` |

**Example:**

```text
<<<<<<< HEAD
int pageSize = 20;
=======
int pageSize = 50;
>>>>>>> feat/order-filter
```

```bash
git add OrderController.java && git rebase --continue   # or: git merge --continue
```

**Why it's a trap:** `git reset --hard` and `git push --force` destroy work, yours or your colleagues'. On a shared branch, use `git revert`.

#### Q12. 🟡 Merge or rebase: what is the difference, and Git Flow or trunk-based? {#git-merge-vs-rebase-git-flow-trunk-based}
**Answer:**

- **Merge** joins two branches and keeps the real history, with a **merge commit**.
- **Rebase** replays your commits on top of the other branch. The history is a straight line, but the commits are rewritten (new **hashes**, their identifiers).
- Rule: rebase your own local branch on `main` to update it. **Never** rebase a branch that others have already pulled. `git reflog` finds the previous state if you make a mistake.
- **Git Flow** uses long-lived branches (`develop`, `release`, `hotfix`): suited to scheduled releases.
- **Trunk-based** uses short branches merged often into `main`, with **feature flags** to hide unfinished work: suited to continuous deployment.

**Example:**

```text
git merge feature                      git rebase main (on feature), then git merge --ff-only feature
*   M  Merge branch 'feature'          * C'  feature: commit 2   (new hashes)
|\                                     * B'  feature: commit 1
| * C  feature: commit 2               * D   main: commit
| * B  feature: commit 1               * A
* | D  main: commit
|/
* A
```

**Why it's a trap:** rebasing a shared branch leaves every colleague with a history that no longer matches.

#### Q13. 🟡 How do you use `git bisect` to find which commit introduced a bug? {#git-bisect-find-commit-introduced}
**Answer:** `bisect` does a **binary search** in history: it cuts the range in half at every step.

1. `git bisect start`, then mark a broken commit (`bad`) and a working one (`good`).
2. Git checks out the middle commit. You test it and answer `good` or `bad`.
3. Repeat until one commit remains. 200 commits need about 8 steps.
4. `git bisect reset` returns to where you were.

If a script can tell good from bad (exit code 0 or not), `git bisect run` does it all alone.

**Example:**

```bash
git bisect start
git bisect bad HEAD
git bisect good v2.3.0
git bisect run ./run-failing-test.sh
git bisect reset
```

**Why it's a trap:** reading 200 commits to guess the culprit, or testing by hand what a script could test.

### 5. Build tools {#topic-build}

**Think of it like this:** a kitchen recipe with an ingredient list. The tool fetches the ingredients, cooks in the same order every time, and produces the same dish.

#### Q14. 🟢 What do Maven, Gradle and npm do? {#build-tools-maven-gradle-npm}
**Answer:** a **build tool** downloads the **dependencies** (libraries you use), compiles, tests and packages.

- **Java:** **Maven** (`pom.xml`, fixed steps: `compile`, `test`, `package`, `verify`, `install`, `deploy`) or **Gradle** (`build.gradle.kts`, tasks, caches more).
- **JavaScript:** **npm** (`package.json` lists dependencies and scripts). A **bundler** such as Vite turns React sources into a few small files for the browser.
- Use the **wrapper** (`./mvnw`, `./gradlew`) so everyone and CI use the same tool version.

**Example:**

```bash
./mvnw clean verify        # compile, unit and integration tests -> target/shop.jar
java -jar target/shop.jar

npm ci                     # install exactly what the lock file says
npm test
npm run build              # -> dist/ (static files)
```

**Why it's a trap:** skipping tests (`-DskipTests`) to "save time" in a pipeline ships code nobody checked.

#### Q15. 🟡 What are artifacts, versions and lock files, and why do they matter? {#artifacts-versions-lock-files}
**Answer:**

- An **artifact** is the output of a build: a jar, a folder of static files, a container image. It is stored in a **repository** or **registry** (Nexus, Artifactory, a Docker registry).
- **Semantic versioning** `MAJOR.MINOR.PATCH`: major breaks compatibility, minor adds, patch fixes. A Maven `-SNAPSHOT` version can change; a release never does.
- A **lock file** (`package-lock.json`) records the exact version of every dependency, including indirect ones, so two builds are identical.

**Example:**

```json
"dependencies": { "react": "^19.0.0" }
```

`^19.0.0` accepts any `19.x`. The lock file pins the one really installed; `npm ci` installs that one and fails if the two files disagree.

**Why it's a trap:** not committing the lock file, or using `latest` / `SNAPSHOT` in production: the same commit can then build two different programs.

### 6. Docker {#topic-docker}

**Think of it like this:** shipping containers. Whatever is inside, the box has a standard shape, so any ship, crane or truck can carry it. An **image** is the sealed box design; a **container** is one box being used.

#### Q16. 🟢 What is a container, and how does it differ from a virtual machine? {#container-fundamentally-differ-virtual-machine}
**Answer:**

- A **container** packages an application with its dependencies and **shares the host's kernel** (the core of the operating system). It is an isolated process: Linux **namespaces** hide the rest of the machine and **cgroups** limit its CPU and memory.
- A **virtual machine** (VM) imitates hardware and runs a full operating system with its own kernel.

| | Container | VM |
|---|---|---|
| Starts in | milliseconds to seconds | tens of seconds to minutes |
| Size | small | large |
| Isolation | weaker (shared kernel) | stronger (own kernel) |

**Example:**

```bash
docker run -d --memory=256m --cpus=0.5 --name web nginx
ps aux | grep "nginx: master"    # on a Linux host, the container is visible as a normal process
docker exec web uname -r         # prints the HOST's kernel version
```

**Why it's a trap:** "a container is a small VM". A kernel security hole affects every container on the host.

#### Q17. 🟢 Which Docker commands do you use every day? {#docker-everyday-commands}
**Answer:**

- A **Dockerfile** is the text recipe. `build` makes an **image** from it; `run` starts a **container** from the image.
- `-p 8080:80` publishes a port (**host:container**). `-d` runs in the background. `-e` sets an environment variable.
- To understand a problem: `ps`, `logs`, `exec`, `inspect`.

**Example:**

```bash
docker build -t shop-api:1.4.2 .
docker run -d --name api -p 8080:8080 -e DB_HOST=db shop-api:1.4.2
docker ps -a                  # all containers, including stopped ones
docker logs -f api            # follow the output
docker exec -it api sh        # shell inside the container
docker stop api && docker rm api
```

**Why it's a trap:** fixing something by hand inside a running container. The fix disappears with the container; change the Dockerfile and rebuild.

#### Q18. 🟢 How do image layers and the build cache work? {#docker-image-layers-build-caching}
**Answer:**

- Each `RUN`, `COPY` or `ADD` line creates a **layer**, a read-only slice stacked on the previous one.
- Docker **caches** layers: if a line and its input files did not change, it is not run again.
- After the first changed line, **every** following layer is rebuilt.
- So put what changes rarely first (dependencies) and what changes often last (your code).

**Example:**

```dockerfile
FROM node:22-slim
WORKDIR /app
# Changes rarely: rebuilt only when the lock file changes
COPY package.json package-lock.json ./
RUN npm ci
# Changes on every commit: only this and the next lines rebuild
COPY . .
RUN npm run build
```

**Why it's a trap:** `COPY . .` before `npm ci` downloads all dependencies again after every small code change.

#### Q19. 🟡 What does a multi-stage build solve? {#dockerfile-instruction-order-matter-both}
**Answer:**

- Building needs heavy tools: a **JDK** (compiler), Maven and its cache, or `node_modules`. Running needs much less: a **JRE** (only the Java runtime) and the jar.
- A **multi-stage** Dockerfile builds in a first stage, then copies only the result into a small final image.
- The image is smaller, faster to transfer, and contains fewer things that can be attacked.
- Together with a good line order (Q18) you get fast builds and small images.

**Example:**

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN ./mvnw -q package

FROM eclipse-temurin:21-jre-alpine
COPY --from=build /app/target/app.jar /app.jar
CMD ["java", "-jar", "/app.jar"]
```

**Why it's a trap:** "the build works, the image runs, done". A single-stage image silently ships the whole toolchain to production.

#### Q20. 🟡 `CMD` or `ENTRYPOINT`, and why not run as root? {#cmd-entrypoint-non-root}
**Answer:**

- `ENTRYPOINT` is the program that always runs. `CMD` gives default arguments (or a default command) that `docker run` can replace.
- Use the **exec form** `["java", "-jar", "/app.jar"]`: your program becomes process 1 and receives `SIGTERM`. In the **shell form** `java -jar /app.jar`, a shell may receive it instead and the app is killed without shutting down cleanly.
- By default a container runs as **root**. Add `USER` so a hacked app has few rights.

**Example:**

```dockerfile
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S app && adduser -S app -G app
COPY app.jar /app.jar
USER app
ENTRYPOINT ["java", "-jar", "/app.jar"]
CMD ["--spring.profiles.active=prod"]
```

**Why it's a trap:** a password written in a Dockerfile (`ENV`, or a copied `.env`) stays in the image for anyone who can pull it. Add a `.dockerignore` and pass secrets at run time.

#### Q21. 🟢 Where should data live: volumes, bind mounts or the container itself? {#docker-volumes-bind-mounts-container}
**Answer:**

- A container has a thin **writable layer** on top of the image. It **disappears when the container is removed**.
- A **named volume** is storage managed by Docker that survives the container. The default for databases; it can be backed up.
- A **bind mount** maps a folder of your machine into the container. Good for development (edits are visible at once), but it depends on the host's folders and file permissions, and is slower on macOS and Windows.
- A **tmpfs** mount lives in memory only: for secrets or temporary files.
- Kubernetes has the same idea: `emptyDir` (temporary) and `PersistentVolumeClaim` (lasting).

**Example:**

```bash
# Named volume: data survives docker rm
docker run -d --name db -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=secret postgres:17
docker rm -f db
# Bind mount for development
docker run --rm -v "$(pwd)/src:/app/src" -p 3000:3000 shop-web-dev
# Memory only
docker run --rm --tmpfs /run/secrets:rw,size=1m shop-api
```

**Why it's a trap:** a database without a volume loses everything on `docker rm`. `docker compose down -v` also deletes the volumes.

#### Q22. 🟢 How do containers talk to each other, and what is a registry? {#docker-networking-registry}
**Answer:**

- On a user-defined **network**, containers reach each other **by name**.
- `localhost` inside a container means **that container**, not your machine. To reach your machine, use `host.docker.internal` (built into Docker Desktop; add it with `--add-host` on Linux).
- Publishing a port (`-p`) is only needed to be reached from outside.
- A **registry** stores images (Docker Hub, GitHub, AWS ECR). You `push` after building and `pull` to run. A **tag** (`1.4.2`) can be moved; a **digest** (`sha256:…`) always means the same image.

**Example:**

```bash
docker network create shop
docker run -d --name db  --network shop -e POSTGRES_PASSWORD=secret postgres:17
docker run -d --name api --network shop -e DB_HOST=db shop-api:1.4.2
docker tag shop-api:1.4.2 registry.example.com/shop-api:1.4.2
docker push registry.example.com/shop-api:1.4.2
```

**Why it's a trap:** deploying `latest`. You cannot tell which version runs, and two machines can run different ones.

#### Q23. 🟢 What is Docker Compose? {#docker-compose-basics}
**Answer:**

- **Compose** describes several containers in one YAML file and starts them together: your whole stack on your laptop with one command.
- Each **service** is reachable by its name.
- `depends_on` alone only waits for a container to **start**. Add a **healthcheck** to wait until it is **ready**.

**Example:**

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
docker compose down          # add -v only if you want to delete the data
```

**Why it's a trap:** Compose is great for development and single machines. It does not move containers to another machine when one dies; that is Kubernetes' job.

#### Q24. 🟡 A container exits with code 137: how do you diagnose it? {#diagnosing-docker-container-exits-code}
**Answer:**

- `137` = 128 + 9: the process received `SIGKILL` (Q3). It was killed from outside and had no chance to write a log.
- Most common cause: the **OOM killer** (Out Of Memory). The container passed its memory limit, or the machine ran out.
- Check `State.OOMKilled` with `docker inspect`.
    - `true`: raise the limit if it was too small, or fix a **memory leak** if usage only climbs.
    - `false`: look at the system logs (`dmesg`, `journalctl -k`), a `docker stop` that exceeded its waiting time, or an orchestrator removing the container.

**Example:**

```bash
$ docker inspect api --format '{{.State.OOMKilled}}'
true
```

**Why it's a trap:** thinking an empty log means a mysterious bug. After `SIGKILL`, an empty log is exactly what you expect.

#### Q25. 🟡 Why can an app work on your machine but fail in a container? {#might-application-fail-only-inside}
**Answer:** the code is the same, the surroundings are not:

- **Network:** `localhost` now means the container itself.
- **Files:** the container's user may not have the same rights on a mounted folder.
- **Configuration:** an environment variable or file exists on your machine but was never given to the container.
- **Image:** a minimal image (such as Alpine) lacks a library or font your machine had.

**Example:**

```yaml
environment:
  DB_HOST: localhost   # wrong: the container looks for the database inside itself
  # DB_HOST: db        # right: the service name
```

**Why it's a trap:** "same code, so same environment". A container has its own network, files and system libraries.

### 7. CI/CD {#topic-cicd}

**Think of it like this:** a car factory line. Every car passes the same checks in the same order; a faulty one is stopped early, before paint and engine are wasted on it.

- **CI** (Continuous Integration): every push is built and tested automatically.
- **Continuous Delivery:** the result is always ready to release; a person decides when.
- **Continuous Deployment:** every change that passes goes to production by itself.

#### Q26. 🟢 What does a first CI pipeline look like? {#first-ci-pipeline}
**Answer:** a **pipeline** is a list of automatic steps kept in a file in the repository.

- A **trigger** starts it (push, pull request).
- A **job** runs on a **runner** (a clean machine or container).
- A job is a list of **steps**: get the code, install the tools, build, test.
- If a step fails, the pipeline is red and the merge should be blocked.

Same idea, three common tools: **GitHub Actions** (`.github/workflows/*.yml`), **GitLab CI** (`.gitlab-ci.yml`), **Jenkins** (`Jenkinsfile`, a server you host and maintain yourself).

**Example:**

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

**Why it's a trap:** a pipeline that is often red "for no reason" gets ignored. Fix unreliable (**flaky**) tests at once.

#### Q27. 🟢 Which stages does a good pipeline need, and what does "fail fast" mean? {#stages-solid-ci-cd-pipeline}
**Answer:** from cheapest to most expensive:

1. Lint / static analysis (checks the code without running it)
2. Unit tests
3. Build
4. Integration tests (with a real database)
5. Security and dependency scan
6. Deploy to staging, then **smoke tests** (a few checks that the basics work)
7. Deploy to production, often with a manual approval or a canary

**Fail fast** means: run the quick checks that catch most mistakes first, so the developer knows in seconds, not after 20 minutes.

**Example:**

```yaml
stages: [lint, unit-test, build, integration-test, security-scan, deploy-staging, deploy-prod]
```

**Why it's a trap:** keeping stages in the order they were added over the years, so a typo waits behind a 20-minute test suite.

#### Q28. 🟢 Which levels of tests run in a pipeline? {#test-levels-in-pipeline}
**Answer:**

| Level | Checks | Speed | How many |
|---|---|---|---|
| **Unit** | one class or function, dependencies faked | milliseconds | many |
| **Integration** | your code with a real database or broker | seconds | some |
| **End-to-end** | a real user journey in a browser | slow, fragile | few |

This shape is the **test pyramid**. **Testcontainers** starts a real PostgreSQL in Docker for the duration of the tests.

**Example:**

```java
@Container @ServiceConnection
static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:17");
```

**Why it's a trap:** testing against an in-memory database (H2) and discovering in production that PostgreSQL behaves differently. Chasing a coverage percentage is another: a line can be executed without being checked.

#### Q29. 🟡 How do you check dependencies and images for security problems? {#dependency-image-scanning}
**Answer:** most of the code you ship was written by others.

- **Dependency scan:** finds libraries with a known flaw, listed as a **CVE** (a public identifier of a vulnerability). Tools: Dependabot, Renovate (updates), Trivy, OWASP Dependency-Check.
- **Image scan:** the same for system packages inside the image.
- **Secret scan:** finds passwords and keys committed by mistake.
- **SBOM** (Software Bill of Materials): the list of everything inside your software, so you can answer "are we affected?" quickly.

**Example:**

```bash
trivy fs --exit-code 1 --severity HIGH,CRITICAL .
trivy image --exit-code 1 --severity HIGH,CRITICAL shop-api:1.4.2
```

**Why it's a trap:** a scan that only prints warnings is never read. Fail the build on serious findings, with a written, dated exception when there is no fix yet.

#### Q30. 🟡 How do database changes go through the pipeline? {#database-migrations-pipeline}
**Answer:**

- A **migration** is a versioned script that changes the database schema. **Flyway** or **Liquibase** runs each one once, in order, and remembers which ran.
- Migrations live in Git next to the code. Never change the database by hand.
- Never edit a migration that already ran; write a new one.
- During a deployment the old and new app run at the same time, so change in steps: **expand** (add the new column), **migrate** (copy data, deploy the code that uses it), **contract** (remove the old column later). See [Persistence Q64](persistence-sql-postgres.md#safely-add-null-column-50).

**Example:**

```sql
-- V7__add_order_status.sql  (expand: old code keeps working)
ALTER TABLE orders ADD COLUMN status text;
```

**Why it's a trap:** renaming or dropping a column in one release: the old version, still running or restored by a rollback, breaks (S15).

#### Q31. 🟢 GitLab CI, Nexus, Ansible: what is each one for? {#gitlab-ci-nexus-ansible-delivery-chain}
**Answer:**

- **GitLab CI** runs the pipeline from `.gitlab-ci.yml`: `stages`, `jobs`, `rules` (when to run), `cache` (reuse downloads), `artifacts` (files kept, such as the jar and test reports), `services` (helper containers), on **runners**.
- **Nexus** stores artifacts: a **proxy** of Maven Central (faster, works when the internet site is down), a **releases** repository (never changes), a **snapshots** repository, a private Docker registry. `mvn deploy` publishes, using `distributionManagement` in `pom.xml`; passwords stay in `settings.xml`, never in Git.
- **Ansible** configures servers over SSH, with no agent to install. A **playbook** describes the wanted state and is **idempotent**: running it again changes nothing if all is already right. It uses an inventory (which machines), roles (reusable parts) and `ansible-vault` for secrets.
- **Terraform creates** the machines; **Ansible configures** what runs on them.

**Example:**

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
  script: mvn -B deploy -DskipTests -s ci-settings.xml   # tests already ran above
  rules: [ { if: $CI_COMMIT_TAG } ]
```

**Why it's a trap:** editing a server by hand after Ansible configured it. The next run, or the next server, will not have your change.

#### Q32. 🔴 Design a pipeline for a payment service that needs zero downtime and fast rollback. {#design-ci-cd-pipeline-deployment}
**Answer:**

1. **Fail fast:** lint and unit tests (Q27).
2. **Integration tests** with a real, temporary database and fakes for external providers.
3. **Mandatory scans:** payment services are a target.
4. **Build one immutable image**, tagged with the commit hash, never `latest`, and promote that same image everywhere.
5. **Canary** (Q50): send a little real traffic to the new version and compare error rate and latency; **abort automatically** above strict limits.
6. **Database:** additive migrations only, so old and new versions both work ([Persistence Q64](persistence-sql-postgres.md#safely-add-null-column-50)).
7. **Rollback** in one tested command; keep the old version running for a while so it is instant.
8. **Alerts** on the payment path ([Observability Q8](observability.md#put-three-pillars-observability-practice)): automatic rollback is only as good as the signal it reads.

**Example:**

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
      # canary 5% -> 25% -> 100%, aborts on bad error rate (Argo Rollouts)
      - run: kubectl argo rollouts set image pay pay=reg.io/pay:${{ github.sha }}
# Rollback: kubectl argo rollouts undo pay
```

**Why it's a trap:** a rollback that was never rehearsed usually fails on the day you need it (R8).

#### Q33. 🔴 How do you make sure that what you tested is exactly what you ship? {#design-environment-promotion-dev-staging}
**Answer:** **build once, promote the same artifact.**

- One image per commit, identified by its **digest**, signed.
- dev, staging and production differ only in **configuration** given at deploy time. Never rebuild per environment: production would run a program nobody tested.
- **Promotion is a change in Git** (**GitOps**, with Argo CD or Flux): a reviewed pull request puts the new digest in the next environment. You get a history, and rollback is a `git revert`.
- **Gates** between environments: tests, migration on realistic data, smoke tests, then canary.
- Keep environments similar (same chart, different values). Use temporary **preview environments** per pull request.
- Prefer trunk-based development with **feature flags** over one long-lived branch per environment, which drifts.
- Trade-off: a perfect copy of production is expensive; decide what must match (versions, topology, data volume).

**Example:**

```text
CI (once): build -> reg.io/pay@sha256:ab12...
gitops-repo/envs/dev/values.yaml      image.digest: sha256:ab12...
gitops-repo/envs/staging/values.yaml  image.digest: sha256:ab12...   <- "promote ab12" PR
gitops-repo/envs/prod/values.yaml     image.digest: sha256:77fe...   <- next PR, after approval
```

**Why it's a trap:** rebuilding "the same code" for production can pull newer dependencies or base images.

### 8. Kubernetes {#topic-kubernetes}

**Think of it like this:** a manager of a fleet of containers. You do not say "start this container on that machine". You say "I want 3 copies of the shop API, always", and Kubernetes keeps making that true.

#### Q34. 🟢 What is Kubernetes, and what are its main parts? {#kubernetes-architecture-basics}
**Answer:**

- **Kubernetes** (K8s) runs containers on a group of machines, the **cluster**.
- You describe the **desired state** in YAML; **controllers** compare it with reality and correct the difference.
- **Control plane** (the brain): the **API server** (every command goes through it), **etcd** (the database of the cluster), the **scheduler** (chooses a machine), the **controller manager** (runs the control loops).
- **Nodes** (the workers): **kubelet** (starts containers and reports), a **container runtime**, **kube-proxy** or an equivalent (network rules).
- `kubectl` is the command-line client.

**Example:**

```bash
kubectl apply -f deployment.yaml   # "this is what I want"
kubectl get nodes
kubectl get pods -o wide           # what really runs, and where
```

**Why it's a trap:** adopting Kubernetes for one small application. A managed platform or Docker Compose on one machine may be enough.

#### Q35. 🟢 What is a Pod, and why not run containers directly? {#kubernetes-pod-doesn-kubernetes-just}
**Answer:**

- A **Pod** is the smallest thing Kubernetes runs: one or more containers placed together on the same node.
- They share one IP address (they talk through `localhost`) and can share storage.
- Usually there is one application container. A **sidecar** is a helper next to it (log shipper, proxy).
- Kubernetes schedules, checks and scales the Pod as **one unit**.

**Example:**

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
      emptyDir: {}      # lives and dies with the Pod
```

**Why it's a trap:** creating bare Pods. If the node dies, nothing recreates them; use a Deployment.

#### Q36. 🟢 What are a Deployment and a ReplicaSet? {#kubernetes-deployment-replicaset}
**Answer:**

- A **ReplicaSet** keeps a given number of identical Pods running: one dies, another is created.
- A **Deployment** manages ReplicaSets. Changing the image creates a new ReplicaSet and moves the Pods over gradually; the old one is kept for **rollback**.
- You write Deployments; you almost never write ReplicaSets.
- **Labels** (small name tags) and **selectors** (a filter on tags) connect these objects.

**Example:**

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
kubectl rollout undo deploy/orders      # back to the previous version
```

**Why it's a trap:** `kubectl edit` in production. The next deployment from Git overwrites your change.

#### Q37. 🟢 Why is a Pod's IP not stable, and what does a Service give you? {#isn-kubernetes-pod-ip-address}
**Answer:**

- Pods come and go (crash, update, node failure), and each new one has a new IP.
- A **Service** gives a stable name and virtual IP, and shares requests between the Pods matching its selector.
- Types:
    - `ClusterIP` (default): reachable inside the cluster only.
    - `NodePort`: opens a fixed port on every node.
    - `LoadBalancer`: asks the cloud for an external load balancer.

**Example:**

```yaml
apiVersion: v1
kind: Service
metadata: { name: orders-svc }
spec:
  selector: { app: orders }
  ports: [{ port: 80, targetPort: 8080 }]
# other apps call http://orders-svc, never a Pod IP
```

**Why it's a trap:** keeping a Pod IP in configuration "because it worked in my test". It breaks at the next restart.

#### Q38. 🟢 What is an Ingress? {#kubernetes-ingress}
**Answer:**

- An **Ingress** is a set of HTTP routing rules from outside to Services: by host name and path, with HTTPS.
- It needs an **Ingress controller** (nginx, Traefik, a cloud one) to apply the rules. Without one, nothing happens.
- It is the reverse proxy of Q9, configured with YAML. The **Gateway API** is its newer successor.

**Example:**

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

**Why it's a trap:** one `LoadBalancer` Service per application costs one cloud load balancer each; one Ingress can serve many.

#### Q39. 🟢 What is the difference between a ConfigMap and a Secret? {#kubernetes-configmap-secret-common-misunderstanding}
**Answer:**

- Both give configuration to Pods, as environment variables or files.
- **ConfigMap:** ordinary settings. **Secret:** passwords, tokens, keys.
- A Secret is only **base64-encoded** (another way of writing the same text), **not encrypted**. Anyone who can read it can decode it.
- Protect it: turn on **encryption at rest** in etcd, restrict who may read Secrets (**RBAC**), and for stronger guarantees use a secrets manager (Q54).

**Example:**

```bash
$ kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
SuperSecretPassword123
```

**Why it's a trap:** "it's a Secret, so it's safe", then committing its YAML to Git.

#### Q40. 🟡 What are liveness, readiness and startup probes? {#kubernetes-liveness-readiness-startup-probes}
**Answer:** a **probe** is a regular health check.

| Probe | Question | If it fails |
|---|---|---|
| **Liveness** | Is it stuck for good? | container restarted |
| **Readiness** | Can it serve requests now? | removed from the Service, not restarted |
| **Startup** | Has it finished starting? | other probes wait; restarted if it never does |

- Liveness should be simple and must **not** depend on the database: restarting the app does not repair the database.
- Without a readiness probe, traffic arrives before the app is ready (S4).
- Spring Boot offers `/actuator/health/liveness` and `/actuator/health/readiness`.

**Example:**

```yaml
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 30          # up to 150 s to start
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
```

**Why it's a trap:** an aggressive liveness probe restarts a healthy but busy app, turning a load peak into an outage.

#### Q41. 🟡 What happens if a Pod has no resource requests or limits? {#happens-kubernetes-pod-has-resource}
**Answer:**

- A **request** is what the scheduler reserves for the Pod. A **limit** is the maximum it may use.
- CPU is counted in cores (`250m` = a quarter of a core); memory in bytes (`Mi`).
- **No request:** the scheduler places Pods blindly; with neither requests nor limits the Pod is `BestEffort`, the first to be **evicted** (removed) when a node lacks memory.
- **No limit:** a leak can eat the whole node and disturb the others (**noisy neighbour**, S11).
- Over the memory limit, the container is killed (137). Over the CPU limit, it is only slowed down (**throttled**, S17).

**Example:**

```yaml
resources:
  requests: { memory: "512Mi", cpu: "250m" }
  limits:   { memory: "512Mi" }
```

**Why it's a trap:** "it works without them in development". Both problems appear only when the node is crowded.

#### Q42. 🟡 How does the Horizontal Pod Autoscaler decide to scale? {#horizontal-pod-autoscaler-hpa-decide}
**Answer:**

- The **HPA** adds or removes Pods to keep a measure near a target.
- Roughly: `new replicas = current × (measured / target)`.
- CPU usage is measured **as a percentage of the request**: without a CPU request it cannot compute anything.
- If the app mostly **waits** (on a database or another service), CPU stays low while it drowns. Scale on a better measure: requests per second, queue length.

**Example:**

```bash
kubectl autoscale deploy/orders --cpu-percent=70 --min=2 --max=10
kubectl get hpa
# NAME    REFERENCE           TARGETS         MINPODS  MAXPODS  REPLICAS
# orders  Deployment/orders   <unknown>/70%   2        10       2        <- no request: will never scale
```

**Why it's a trap:** "the HPA is configured, so we scale". Prove it with a load test.

#### Q43. 🟡 How does a rolling update work, and how do you avoid errors during it? {#kubernetes-rolling-update-maxsurge-maxunavailable}
**Answer:**

- A **rolling update** replaces old Pods with new ones little by little.
- `maxSurge`: how many extra Pods may exist during the update. `maxUnavailable`: how many may be missing.
- To stop a Pod, Kubernetes removes it from the Service **and** sends `SIGTERM` at about the same time. Requests may still arrive for a moment.
- So: wait a few seconds in a `preStop` hook, finish current requests (`server.shutdown=graceful`), all within `terminationGracePeriodSeconds`, after which comes `SIGKILL`. See [Spring S16](spring-architecture.md#deployment-causes-burst-failed-requests).

**Example:**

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

**Why it's a trap:** believing `SIGTERM` handling alone gives zero errors.

#### Q44. 🟡 What are StatefulSets, DaemonSets, Jobs and CronJobs? {#kubernetes-statefulset-daemonset-job-cronjob}
**Answer:**

| Kind | Use it for | Example |
|---|---|---|
| **Deployment** | interchangeable copies | an API |
| **StatefulSet** | copies with a fixed name and their own disk | a database cluster, Kafka |
| **DaemonSet** | one Pod on every node | log or metrics collector |
| **Job** | a task that runs once until it succeeds | a data import |
| **CronJob** | a Job on a schedule | a nightly report |

**Example:**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: report }
spec:
  schedule: "0 2 * * *"            # every day at 02:00
  concurrencyPolicy: Forbid        # no overlapping runs
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers: [{ name: report, image: shop-report:1.0 }]
```

**Why it's a trap:** running your own production database in Kubernetes without knowing how to back it up and restore it. A managed database is often the better choice.

#### Q45. 🟡 How does storage work in Kubernetes? {#kubernetes-storage-volumes}
**Answer:**

- A Pod's files disappear with the Pod.
- A **PersistentVolume** (PV) is a real disk. A **PersistentVolumeClaim** (PVC) is a request for one: "10 Gi, read and write".
- A **StorageClass** creates the disk automatically when a claim appears.
- A cloud block disk usually belongs to **one zone** and is mounted by one node at a time.

**Example:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: uploads }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
```

```yaml
# in the Pod spec
volumes:
  - name: data
    persistentVolumeClaim: { claimName: uploads }
```

**Why it's a trap:** deleting a claim can delete the disk and its data, depending on the class's **reclaim policy**. And a disk is not a backup.

#### Q46. 🟡 What are namespaces, RBAC and NetworkPolicies? {#kubernetes-namespaces-rbac-networkpolicy}
**Answer:**

- A **namespace** is a folder in the cluster, for a team or an environment. It separates names and permissions, **not** the network.
- **RBAC** (Role-Based Access Control): a **Role** lists allowed actions; a **RoleBinding** gives it to a user or to a **ServiceAccount** (the identity of a Pod). Give the least rights needed.
- By default **every Pod can talk to every Pod**. A **NetworkPolicy** restricts that, if the cluster's network plugin supports it.

**Example:**

```yaml
# only the orders Pods may reach the database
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

**Why it's a trap:** binding `cluster-admin` to make an error disappear.

#### Q47. 🟡 How do you keep a service available during node drains and zone failures? {#keep-kubernetes-service-available-during}
**Answer:** three replicas on the same node are not high availability.

- **Planned interruptions** (a node **drain**, meaning emptied before maintenance): a **PodDisruptionBudget** (PDB) refuses an eviction that would leave too few Pods. It does nothing against crashes.
- **Node or zone loss:** spread the copies with **topology spread constraints** or **anti-affinity** ("not on the same node").
- Also: 3 replicas or more, readiness probes, graceful shutdown (Q43).
- Traps: a PDB requiring all replicas blocks every upgrade (S21); strict anti-affinity with more replicas than nodes leaves Pods `Pending`; spread rules apply only when a Pod is placed (the **descheduler** rebalances).

**Example:**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: orders }
spec:
  maxUnavailable: 1
  selector: { matchLabels: { app: orders } }
---
# in the Deployment's Pod spec
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway   # DoNotSchedule if it is mandatory
    labelSelector: { matchLabels: { app: orders } }
```

**Why it's a trap:** availability comes from **where** Pods are and how they may be interrupted, not only from how many there are.

#### Q48. 🟢 What problem does Helm solve? {#problem-helm-solve-raw-kubernetes}
**Answer:**

- Plain YAML is copied for dev, staging and production with small differences, and nothing groups it as one version.
- **Helm** is a package manager: a **chart** is a set of templates, a `values.yaml` per environment fills them, and each installation is a numbered **release** you can roll back.
- **Kustomize** (built into `kubectl`) is a simpler alternative: a base plus patches.
- For one simple application, plain YAML is fine.

**Example:**

```bash
helm upgrade --install orders ./chart -f values-prod.yaml
helm history orders
helm rollback orders 4
```

**Why it's a trap:** adding templates where there is nothing to vary.

#### Q49. 🟡 A Pod is not working: which commands do you run, in order? {#pod-isn-working-first-kubectl}
**Answer:** first **what state** is it in, then **why**.

1. `get pods -o wide`: status, restarts, node.

| Status | Meaning |
|---|---|
| `Pending` | cannot be placed |
| `ImagePullBackOff` | image or registry login problem |
| `CrashLoopBackOff` | starts, then dies, again and again |
| `Running` but `0/1` ready | readiness probe fails |

2. `describe pod`: read **Events** at the bottom (scheduling, probes, image) and **Last State** (exit code, `OOMKilled`).
3. `logs`, with `--previous` for the crashed instance and `-c` to pick a container.
4. `exec` to test from inside; `debug` if the image has no shell.
5. Traffic problem: `get endpoints <service>`. Empty means wrong selector or Pods not ready.
6. Then `get events`, `top`, `rollout status`.

**Example:**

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

**Why it's a trap:** changing things before reading Events and the previous logs.

### 9. Releasing safely {#topic-releases}

**Think of it like this:** changing a recipe in a busy restaurant. You can switch table by table, swap the whole kitchen at once, or let a few guests taste first.

#### Q50. 🟡 Compare rolling, blue-green and canary deployments. {#compare-blue-green-canary-rolling}
**Answer:**

| Strategy | How | Good | Cost |
|---|---|---|---|
| **Rolling** | replace Pods little by little (Kubernetes default) | simple, cheap | a bad version serves some users; rollback is gradual |
| **Blue-green** | two full environments, switch all traffic at once | instant switch and rollback | double infrastructure during the change |
| **Canary** | a small share of real traffic first, then more | best real-world check | more tooling |

In all three, the database schema must work with both versions (S15).

**Example:**

```text
Rolling:    old -> [old, new] -> new
Blue-green: [blue] -> [blue + green tested] -> [green]
Canary:     old 95% / new 5% -> 75/25 -> new 100%
```

**Why it's a trap:** choosing the fashionable strategy without paying its cost. A well-tested rolling update is often enough.

#### Q51. 🟡 What are feature flags, and how do you roll back? {#feature-flags-rollback}
**Answer:**

- **Deploy** = the code is in production. **Release** = users see the feature. A **feature flag** (a switch read at run time) separates the two.
- You can switch a feature on for some users, and off in seconds without deploying.
- **Rollback** = return to the previous version: redeploy the previous image, or `git revert` in GitOps.
- Code rolls back easily; **data does not**. When that is not possible, **roll forward** (ship a fix).
- Remove old flags: each one doubles the cases to test.

**Example:**

```java
if (flags.isEnabled("new-checkout", user)) {
    return newCheckout.pay(order);
}
return oldCheckout.pay(order);
```

```bash
kubectl rollout undo deploy/orders
```

**Why it's a trap:** a flag left for years that nobody dares to remove.

#### Q52. 🟡 What are GitOps and the DORA metrics? {#gitops-dora-metrics}
**Answer:**

- **GitOps:** Git holds the wanted state of the environments. A tool in the cluster (Argo CD, Flux) applies it and corrects manual changes. You deploy by merging.
- **DORA metrics** measure how well a team delivers:
    1. **Deployment frequency:** how often you deploy.
    2. **Lead time for changes:** from commit to production.
    3. **Change failure rate:** share of deployments that cause a problem.
    4. **Time to restore service.**
- The first two measure speed, the last two stability. Good teams improve both, mostly with **small changes**.

**Example:**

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

**Why it's a trap:** turning metrics into targets for individuals. People then game the numbers.

### 10. Configuration and secrets {#topic-config}

**Think of it like this:** the same appliance used in different countries: the machine is identical, only the plug adapter changes. The key of the safe is not taped to the machine.

#### Q53. 🟢 How do you configure the same application for several environments? {#configuration-per-environment}
**Answer:**

- The **image never changes**; only settings given at start time do: database address, log level, feature flags.
- Use **environment variables** or mounted files. This is one of the **twelve-factor app** rules (a well-known checklist for cloud applications).
- Spring Boot reads `application.yml`, then lets environment variables override it: `SPRING_DATASOURCE_URL` sets `spring.datasource.url`.
- A React build is static: values are frozen **at build time**. To vary them per environment, use the same relative URL (`/api`) or load a small config file at start-up.
- Stop at start-up, with a clear message, if a required setting is missing.

**Example:**

```yaml
# application.yml
spring:
  datasource:
    url: ${DB_URL}                      # required
    password: ${DB_PASSWORD}
logging.level.root: ${LOG_LEVEL:INFO}   # INFO by default
```

**Why it's a trap:** `if (env.equals("prod"))` scattered in the code: production then runs paths nobody tested.

#### Q54. 🔴 How should secrets be managed: Kubernetes Secrets, Vault, or an external secrets operator? {#application-secrets-managed-kubernetes-kubernetes}
**Answer:** the risks: secrets committed to Git, readable by too many people, never changed, and no record of who read them.

- Plain Kubernetes Secrets are only base64 (Q39): they need encryption at rest, strict RBAC, and still have to come from somewhere.
- Keep the source of truth in a **secrets manager** (AWS Secrets Manager, Azure Key Vault, Google Secret Manager, HashiCorp Vault).
- The **External Secrets Operator** or the CSI Secrets Store driver copies them into the cluster, using the application's own identity, so no password is written in YAML.
- **Sealed Secrets** or **SOPS** keep *encrypted* secrets in Git if you have no manager.
- **Vault** can create **short-lived credentials** on demand and keeps detailed audit logs, but you must operate it.
- Rules: one identity per application with the least rights; prefer files to environment variables (variables show up in crash dumps and `docker inspect`); let the app reload a changed secret; rotate regularly and at once after a leak; scan repositories (S9).

**Example:**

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

**Why it's a trap:** deleting a leaked secret from the code is not enough; it stays in Git history. **Change the secret** first.

### 11. Infrastructure as code {#topic-iac}

**Think of it like this:** an architect's plan. Instead of building each room by hand from memory, you write the plan and the builder produces the same house every time.

#### Q55. 🟢 What is Terraform, and how does it work? {#terraform-basics}
**Answer:**

- **Infrastructure as code** (IaC): servers, networks and databases are described in files, reviewed and versioned like code.
- **Terraform** (or its open-source fork OpenTofu) is **declarative**: you write what you want, it works out the steps.
- A **provider** talks to a cloud; a **resource** is one thing to create.
- `init` downloads providers, `plan` shows what would change, `apply` does it, `destroy` removes everything.

**Example:**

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
terraform plan -out=tfplan   # read it before applying
terraform apply tfplan
```

**Why it's a trap:** applying without reading the plan. `-/+` means "destroy then recreate": on a database, that is data loss.

#### Q56. 🟡 What are Terraform state and drift? {#terraform-state-drift}
**Answer:**

- The **state** is Terraform's memory: which real object corresponds to which line of code.
- Keep it **remote, shared, locked and encrypted** (for example in an S3 bucket), never in Git: it can contain secrets.
- **Drift** = reality no longer matches the code, usually because someone clicked in the console.
- Fix drift by deciding which side is right: update the code, or apply to restore it. Existing objects are adopted with `import`.
- Protect critical resources with `prevent_destroy`.

**Example:**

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
terraform plan -detailed-exitcode   # exit code 2 = there are differences (drift check in CI)
```

**Why it's a trap:** two people applying at the same time with a local state each. The result is duplicated or orphaned resources.

### 12. Observability and troubleshooting {#topic-observability}

**Think of it like this:** a car dashboard. Warning lights say something is wrong, the gauges show how much, and the mechanic's report says why. The full subject is in [Observability & Performance](observability.md).

#### Q57. 🟢 What are logs, metrics, traces and health checks? {#logs-metrics-traces-health}
**Answer:** **observability** means you can understand what the system is doing from what it emits.

| Signal | Answers | Tool examples |
|---|---|---|
| **Metric**: a number over time | is something wrong? how much? | Prometheus + Grafana |
| **Trace**: the path of one request across services | where is the time spent? | OpenTelemetry, Jaeger |
| **Log**: one event written by the app | what happened exactly? | Elasticsearch/Kibana, Loki |
| **Health check** | is this instance usable? | Spring Actuator |

A shared **trace id** in every log line links them.

**Example:**

```json
{"time":"2026-03-02T10:02:01.442Z","level":"ERROR","traceId":"4bf92f35","msg":"payment refused","orderId":123}
```

**Why it's a trap:** logging passwords, tokens or personal data.

#### Q58. 🟡 What do you alert on, and what do you do during an incident? {#alerting-incident-handling}
**Answer:**

- Alert on what **users feel**: error rate, latency, availability. Not on every CPU peak (S22).
- **SLO** (Service Level Objective): the target, such as "99.9 % of requests succeed". The **error budget** is the failures it still allows.
- During an incident: **restore service first** (rollback, flag off, scale), communicate, then find the root cause.
- Afterwards, a **blameless post-mortem**: what happened, why it was possible, which actions prevent it.
- A **runbook** is the written procedure for a known alert.

**Example:**

```yaml
- alert: HighErrorRate
  expr: |
    sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
      / sum(rate(http_server_requests_seconds_count[5m])) > 0.05
  for: 5m
  annotations: { runbook: "https://wiki.example.com/runbooks/api-errors" }
```

**Why it's a trap:** debugging for an hour while a one-minute rollback would have helped users.

#### Q59. 🟡 Which method do you follow to troubleshoot any production problem? {#troubleshooting-method}
**Answer:** the same pattern for every problem:

1. **Symptom:** what exactly fails, for whom, since when?
2. **What changed?** Deployment, configuration, traffic, data, certificate.
3. **Stop the harm** if users suffer (rollback, flag off).
4. **Locate the layer**, from outside to inside (table below).
5. **One hypothesis at a time**, checked with a command or a graph.
6. **Fix, verify, prevent** (test, alert, rule).

**Example:**

| Layer | Check |
|---|---|
| DNS | `dig shop.example.com` |
| TLS | `openssl s_client -connect shop.example.com:443` |
| Load balancer / Ingress | its logs, `502` / `504` |
| Service | `kubectl get endpoints` |
| Pod | `kubectl get pods`, `describe`, `logs --previous` |
| Application | metrics, traces, logs |
| Database / dependency | slow queries, connection pool, its own dashboard |

**Why it's a trap:** changing several things at once: you no longer know what fixed it, or what broke it more.

#### Q60. 🟡 Latency jumps right after a deployment: what do you check, in what order? {#api-latency-jumps-right-after}
**Answer:** **stabilise first, then diagnose.**

1. **Confirm and scope:** does it start with the deployment? Which endpoints, Pods, users? Look at **p95** and **p99** (the time under which 95 % and 99 % of requests finish), not the average.
2. **Limit the damage:** roll back or stop the canary (Q50); keep the bad version in staging to study it.
3. **What changed:** code, dependency or JVM upgrade, configuration, flags, migration (missing index, lock, see [Persistence Q63](persistence-sql-postgres.md#safe-process-schema-migration-production)), replicas and limits.
4. **Follow a request:** metrics say *where*, traces say *which step*, logs say *why*.
5. **Usual suspects:** cold start (empty caches and pools, readiness too early), new **N+1** (one query per row) or missing index, smaller connection pool, CPU throttling, changed timeout or retry, a call that became synchronous, a lock in a busy path, too much logging.
6. **Fix and protect:** reproduce with a profiler or load test, add a check in CI, write the post-mortem.

**Example:**

```text
12:03 deploy v2.14 -> 12:05 p95 /appointments 180 ms -> 2.4 s, p50 unchanged, errors flat
Trace: 2.1 s in "SELECT ... FROM appointment WHERE patient_id = ?"  (reads the whole table)
Diff: the new query filters on a column that has no index
Action: rollback (12:11, p95 back to 190 ms) -> add index CONCURRENTLY -> redeploy as canary
```

**Why it's a trap:** hunting the bug while users suffer. And p95 up with p50 unchanged means only **some** requests are slow: find which ones.

#### Q61. 🔴 Walk me through reducing an endpoint's p95 from 9 seconds to 250 ms. {#reducing-endpoint-p95-latency-9}
**Answer:** **measure, guess, change one thing, measure again.**

1. **Baseline and target:** p95 is 9 s, the goal 300 ms. Reproduce with a load test on realistic data.
2. **Find the slow part, don't guess:** traces show 8.4 s in one place; a **profiler** (JFR, async-profiler), the slow-query log and `EXPLAIN (ANALYZE, BUFFERS)` name it ([Persistence Q51](persistence-sql-postgres.md#read-analyze-output-diagnose-slow), [Java Q90](java-core-jvm.md#profile-slow-cpu-hungry-java)).
3. **Usual causes:** N+1 ([Persistence Q68](persistence-sql-postgres.md#n-1-query-problem-name)), missing index, filtering in memory, no pagination, calls made one after another, waiting for a connection, converting huge objects.
4. **Fix the biggest slice first:** removing 8.4 of 9 s beats polishing the other 0.6.
5. **Verify:** same load, data and machine; compare p50/p95/p99, throughput, errors, database usage; tests still pass ([Spring Q86](spring-architecture.md#load-test-rest-api-gatling)).
6. **Say the trade-offs:** an index slows writes, a cache can be out of date.
7. **Keep it:** p95 alert and a performance budget in CI.

**Example:**

```java
// Before: 1 query for the list + 2 per row (N+1), about 800 queries
List<Appointment> list = repo.findByDay(day);
list.forEach(a -> dto.add(a.getDoctor().getName(), a.getPatient().getName()));

// After: one query, only the needed columns, paginated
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
            before    after N+1 fix   + index   + DTO/page   + cache/parallel
p95          9.0 s       1.2 s        0.30 s      0.18 s        0.12 s
DB queries   801         3            3           2             1
```

**Why it's a trap:** a result without a baseline and before/after numbers sounds like luck. Also say what you did **not** do (no early caching, no rewrite).

#### Q62. 🔴 "It works on my machine" but fails in CI or production: how do you debug it? {#debugging-machine-fails-ci-production}
**Answer:**

1. **Reproduce where it fails**, if you can get a shell there.
2. **Compare the two environments:** configuration and variables (Q53, [Spring S1](spring-architecture.md#service-perfectly-local-development-but), [Spring S3](spring-architecture.md#changes-application-properties-don-seem)), versions of image, system and libraries, file permissions, **timezone and locale** (containers often use UTC and a minimal locale).
3. **A recent regression?** `git bisect` (Q13), run where it fails.
4. **Fix the cause:** make environments alike (run the same container locally), or remove the hidden assumption from the code.

**Example:**

```bash
docker run --rm shop-api:ci-4812 env | sort > ci.env ; env | sort > local.env ; diff ci.env local.env
docker run --rm shop-api:ci-4812 sh -c 'date; locale; cat /etc/os-release | head -2'
kubectl debug -it pod/api-7d9f --image=busybox --target=app -- sh
git bisect start HEAD v1.8.0 && git bisect run ./ci-repro.sh
```

**Why it's a trap:** guessing from your laptop instead of looking at the failing environment.

## 🎯 Real-world scenarios {#scenarios}

Grouped in the same order as the topics. Before opening an answer, write your first three hypotheses.

### Networking and Git

### S20. Users suddenly get security warnings and API clients fail with `x509: certificate has expired` {#users-suddenly-get-browser-security}
- **Symptoms:** at 02:14 on a Saturday the browser shows `NET::ERR_CERT_DATE_INVALID`, partner calls fail, internal mTLS calls fail. Nothing was deployed.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** look at the certificate really served, then find why renewal failed: a cert-manager challenge blocked by a redirect or firewall, expired DNS credentials, a rate limit, a manual certificate in nobody's calendar, a renewed certificate **not reloaded** by the server, or an expired internal/intermediate authority.
- **Example:**

  ```bash
  echo | openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -issuer -subject
  kubectl get certificate,certificaterequest,order,challenge -A
  kubectl describe challenge <name>   # "Waiting for HTTP-01 challenge propagation: 404"
  ```

- **Resolution:** restore service first (`cmctl renew`, or install a certificate by hand and reload), then fix the cause. Check every endpoint again, also from outside.
- **Prevention:** automatic renewal (cert-manager/ACME), alerts 30, 14 and 7 days before expiry, an inventory including internal and client certificates, servers that reload certificates.

</details>

### S7. A bug appeared sometime in the last two months of commits {#regression-reported-but-unclear-last}
- **Symptoms:** broken now, working two months ago, hundreds of commits in between.
- **Diagnosis/resolution:** `git bisect` (Q13): about 9 steps for 300 commits.
- **Example:**

  ```bash
  git bisect start && git bisect bad HEAD && git bisect good v3.4.0
  git bisect run ./reproduce.sh
  ```

- **Prevention:** small, focused commits and an automated way to reproduce a bug.

### Docker

### S1. A container keeps dying with exit code 137 and the logs show nothing {#container-repeatedly-dies-exit-code}
- **Symptoms:** `docker ps -a` shows `Exited (137)`; no shutdown message.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `OOMKilled: true` means the memory limit was passed and the kernel sent `SIGKILL` (Q24).
- **Example:**

  ```bash
  docker inspect mycontainer --format '{{.State.OOMKilled}}'   # true
  ```

- **Resolution:** usage stable but limit too low: raise it. Usage always climbing: a memory leak to fix in code ([Java](java-core-jvm.md) scenarios S5, S21).
- **Prevention:** load test before choosing limits; alert when memory **approaches** the limit.

</details>

### S2. The app starts but cannot reach its database, only in a container {#application-starts-successfully-but-immediately}
- **Symptoms:** same code and configuration work on a laptop.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `localhost` inside the container is the container itself (Q22).
- **Example:**

  ```yaml
  services:
    app:
      environment:
        - DB_HOST=localhost   # wrong. Fix: DB_HOST=db
    db:
      image: postgres:17
  ```

- **Resolution:** use the service name, or `host.docker.internal` if the database really runs on the host.
- **Prevention:** never hardcode `localhost`; make addresses configurable.

</details>

### S14. Images have grown so big that pipelines and deployments are slow {#docker-images-have-grown-large}
- **Symptoms:** build, push and pull take minutes longer than before.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the final image contains the build tools (JDK, Maven cache, development `node_modules`).
- **Example:**

  ```bash
  docker images | grep myapp        # myapp 1.8GB
  docker history myapp:latest       # which layer is heavy?
  ```

- **Resolution:** multi-stage build (Q19), small runtime base image, `.dockerignore`.
- **Prevention:** multi-stage by default; track image size in CI.

</details>

### CI/CD

### S8. CI is green but the feature breaks in production {#ci-passes-cleanly-every-check}
- **Symptoms:** all tests and gates pass, real users hit an error.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** test and production differ: a fake that behaves better than the real service, another configuration or flag value, or simply a path no test covers.
- **Example:**

  ```yaml
  PAYMENT_GATEWAY_URL: http://mock-gateway:8080   # the fake never times out; the real one does
  ```

- **Resolution:** write a test that fails like production, fix, and bring the test environment closer for that dependency.
- **Prevention:** regularly list the differences between test and production.

</details>

### S15. After a rollback the old version still fails, because the database changed {#after-blue-green-deployment-rolled}
- **Symptoms:** switching back to the previous version should fix everything, but it now fails on the database.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the new version's migration is not compatible with the old code. Rolling back the app does not roll back the schema.
- **Example:**

  ```sql
  ALTER TABLE orders DROP COLUMN legacy_status;   -- the old version still uses it
  ```

- **Resolution:** undoing the migration is risky once new data exists; restore the column or fix forward. Next time, make changes additive ([Persistence Q64](persistence-sql-postgres.md#safely-add-null-column-50)).
- **Prevention:** for every migration ask: "can the previous version still run on this?" (Q30)

</details>

### Kubernetes

### S3. A Pod is in `CrashLoopBackOff` {#kubernetes-pod-repeatedly-enters-crashloopbackoff}
- **Symptoms:** the Pod restarts with a growing delay and never stays up.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `logs --previous` usually shows the reason: missing setting, start-up exception, unreachable dependency. No logs: `describe` and look for `OOMKilled`.
- **Example:**

  ```bash
  $ kubectl logs orders-7d9f8-x2k4p --previous
  Error: required env var DATABASE_URL is not set
  $ kubectl describe pod orders-7d9f8-x2k4p | grep -A3 "Last State"
  ```

- **Resolution:** fix the start-up error, the limits or the missing ConfigMap/Secret.
- **Prevention:** fail at start-up with a message naming what is missing.

</details>

### S18. A deployment is stuck in `ImagePullBackOff` {#new-deployment-stuck-imagepullbackoff-errimagepull}
- **Symptoms:** new Pods cannot start, old ones keep serving, the pipeline still says "success" because the YAML was accepted.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** read the Events in `describe pod`: wrong or never-pushed tag, missing or expired registry credentials, no network access to the registry, rate limit (`toomanyrequests`), or wrong processor architecture (`no matching manifest`).
- **Example:**

  ```text
  Warning  Failed  kubelet  Failed to pull image "registry.example.com/orders:1.4.2": ... 401 Unauthorized
  ```

- **Resolution:** push the tag, renew the pull secret, open the network, mirror base images, or build for both architectures. Then check `kubectl rollout status`.
- **Prevention:** deploy only after the push succeeded; make the pipeline **wait for the rollout** and fail on timeout.

</details>

### S4. Errors `502`/`503` when new Pods come online {#during-rollout-burst-502-503}
- **Symptoms:** errors only during deployments, on new Pods.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the readiness probe is missing or too weak, so traffic arrives before the app is ready.
- **Example:**

  ```yaml
  # readinessProbe: (none)  -> traffic as soon as the process starts
  ```

- **Resolution:** add a readiness probe that succeeds only when the app can really serve (Q40).
- **Prevention:** test a rollout under load in staging.

</details>

### S5. Errors when old Pods are stopped {#deployment-causes-burst-errors-specifically}
- **Symptoms:** unlike S4, errors match Pod **termination**.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** the Pod stops accepting connections before the Service has removed it from its list.
- **Example:**

  ```yaml
  terminationGracePeriodSeconds: 30
  # lifecycle.preStop: (none)
  ```

- **Resolution:** a short `preStop` sleep and graceful shutdown (Q43).
- **Prevention:** run continuous test traffic during a staging deployment and expect zero errors.

</details>

### S10. Autoscaling does not react although the service is overloaded {#autoscaling-doesn-kick-despite-service}
- **Symptoms:** latency and errors rise, the number of replicas does not.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** no CPU request (no baseline), or CPU is not the bottleneck because the app is waiting on something else (Q42).
- **Example:**

  ```bash
  kubectl get hpa orders-hpa     # TARGETS <unknown>/70%
  ```

- **Resolution:** set requests; scale on requests in progress or queue length.
- **Prevention:** check in a load test that scaling really happens.

</details>

### S11. One greedy Pod slows down or evicts unrelated Pods {#one-misbehaving-pod-causes-unrelated}
- **Symptoms:** healthy services degrade because something else on the same node uses all the memory or CPU.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** that Pod has no limits (Q41).
- **Example:**

  ```bash
  kubectl top pods --sort-by=memory
  # batch-job-x  1800m  7500Mi   <- no limit
  # orders-api    120m   180Mi   <- evicted although healthy
  ```

- **Resolution:** set limits, then fix why it consumes so much.
- **Prevention:** require requests and limits with an admission policy (Kyverno, OPA), not only in code review.

</details>

### S17. p99 is 10× the median, CPU looks low and there are no errors {#latency-spikes-every-few-seconds}
- **Symptoms:** p99 2 s, median 80 ms, regular sawtooth; CPU graph around 40 %.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** **CPU throttling**. A CPU limit is applied per 100 ms: with `500m`, the app may use 50 ms of CPU, can burn it in 20 ms with many threads, then waits frozen. The average hides it. Check `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`, or `nr_throttled` in `/sys/fs/cgroup/cpu.stat`.
- **Example:**

  ```yaml
  resources:
    requests: { cpu: "250m", memory: "512Mi" }
    limits:   { cpu: "500m", memory: "512Mi" }
  ```

- **Resolution:** raise or remove the CPU limit but keep a realistic request (keep memory limits); match JVM thread pools to the cores (`-XX:ActiveProcessorCount`). Verify throttling is near 0.
- **Prevention:** alert on the throttling ratio; load test with production settings.

</details>

### S19. Calls to external hosts sometimes take exactly 5 seconds, only in the cluster {#calls-external-hosts-take-5}
- **Symptoms:** random 5 s delays or "unknown host"; 50 ms from a laptop.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** DNS. With `ndots:5`, a name with fewer than 5 dots is first tried with each cluster suffix, so one lookup becomes several queries. A lost packet or overloaded CoreDNS gives a **5 s resolver timeout** (older kernels also drop UDP DNS packets under load). Test with `time nslookup` in the Pod and read CoreDNS metrics.
- **Example:**

  ```text
  # /etc/resolv.conf in the Pod
  search default.svc.cluster.local svc.cluster.local cluster.local
  options ndots:5
  ```

- **Resolution:** use a trailing dot (`api.partner.com.`) or lower `ndots`, reuse connections, scale CoreDNS, add NodeLocal DNSCache.
- **Prevention:** monitor CoreDNS latency and errors; keep DNS on the incident checklist.

</details>

### S21. A cluster upgrade hangs because a node will not drain {#cluster-upgrade-hangs-hours-because}
- **Symptoms:** `Cannot evict pod as it would violate the pod's disruption budget`, repeated for hours.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** `kubectl get pdb -A` and look for `ALLOWED DISRUPTIONS 0`: `minAvailable` equal to the replica count, one replica with `minAvailable: 1`, already unhealthy Pods, a volume tied to a full zone, or Pods without a controller.
- **Example:**

  ```yaml
  spec:
    minAvailable: 1          # with replicas: 1, no eviction is ever allowed
    selector: { matchLabels: { app: reports } }
  ```

- **Resolution:** scale to 2 or loosen the PDB, repair unhealthy Pods, drain again. Last resort: delete the Pod and accept a short outage.
- **Prevention:** prefer `maxUnavailable: 1`, at least 2 replicas, a policy rejecting impossible PDBs, upgrade staging first.

</details>

### Releases, secrets and operations

### S12. A canary causes random errors that neither version explains alone {#canary-release-causes-intermittent-errors}
- **Symptoms:** the same request sometimes works, sometimes fails, depending on the Pod.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** old and new versions are not compatible on something shared: API contract, message format or schema.
- **Example:**

  ```java
  // the new version requires a field that old clients do not send
  record ReserveRequest(String orderId, int quantity, String warehouseId) {}
  ```

- **Resolution:** abort the canary; make the change compatible both ways, then retry.
- **Prevention:** check compatibility before any canary or blue-green release.

</details>

### S16. A blue-green switch cuts long-lived connections {#load-balancer-switch-during-blue}
- **Symptoms:** WebSocket and long-polling clients are disconnected at the moment of the switch.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** new connections go to green, but open ones on blue are cut instead of drained.
- **Example:**

  ```text
  cutover -> blue removed at once -> WebSocket clients get a hard reset, no close frame
  ```

- **Resolution:** **connection draining**: new connections go to green, blue stays up for a while and closes connections cleanly so clients reconnect.
- **Prevention:** treat long-lived connections as a requirement of the release design.

</details>

### S9. A database password from a Kubernetes Secret is pasted in a chat {#database-credentials-kubernetes-secret-end}
- **Symptoms:** someone shares `kubectl get secret -o yaml` output, believing it is protected.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** base64 is not encryption (Q39).
- **Example:**

  ```bash
  kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
  ```

- **Resolution:** change the password now ([Spring S10](spring-architecture.md#secrets-scanner-security-review-flags)), then remove the message.
- **Prevention:** train the team, encrypt at rest, restrict who can read Secrets.

</details>

### S6. One client's requests slow down the API for everyone {#single-client-excessive-request-volume}
- **Symptoms:** latency and errors rise; one API key sends most of the traffic.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** no **rate limiting** ([REST API Q19](rest-api.md#http-caching-rate-limiting-api)), so one abusive or buggy client (retrying without pause) takes all the threads and connections.
- **Example:**

  ```text
  api-key-a7f3: 480,000 requests/hour
  api-key-b2e1:   1,200 requests/hour
  ```

- **Resolution:** limit per client now, then help that client fix its retries.
- **Prevention:** rate limits from the first release.

</details>

### S13. An outage takes hours to locate among many services {#outage-diagnosed-slowly-because-unclear}
- **Symptoms:** each team looks at its own dashboard; nobody sees where the request fails.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** no shared **trace id** and no distributed tracing ([Spring S15](spring-architecture.md#bug-spans-multiple-microservices-unclear)).
- **Example:**

  ```text
  service-a.log: 10:02:01.442 request received
  service-b.log: 10:02:01.503 forwarded to inventory     # same request? nobody can tell
  ```

- **Resolution:** compare logs by hand this time, then add tracing everywhere.
- **Prevention:** trace propagation, structured central logs and standard metrics from the start ([Observability Q15](observability.md#design-observability-stack-new-microservices)).

</details>

### S22. The on-call phone rings all night for alerts that fix themselves {#call-phone-rings-dozens-times}
- **Symptoms:** "CPU > 80 %" fires 30 times a night; people mute the channel; a real incident waited 25 minutes.

> 🧠 **Try first:** three hypotheses and how you would check each.

<details markdown="1">
<summary>Show diagnosis, resolution & prevention</summary>

- **Diagnosis:** count how many alerts needed an action. Noise comes from alerts on causes instead of user symptoms, too short windows, no `for:` duration, and many alerts for one failure.
- **Example:**

  ```yaml
  - alert: HighCPU        # pages even when no user is affected
    expr: avg(rate(container_cpu_usage_seconds_total[1m])) > 0.8
    for: 1m
  ```

- **Resolution:** alert on symptoms and **error-budget burn** ([Observability Q14](observability.md#slos-error-budgets-drive-release)), group and suppress related alerts, delete those nobody acts on.
- **Prevention:** a runbook and an owner for each alert; review alert quality after each on-call week.

</details>

## 🗣️ Reported interview questions {#reported}

Questions reported from real interviews, with short model answers. Say each answer aloud.

### Troubleshooting

#### R1. How would you debug a 404 Not Found error? {#debug-404-found-error}
**Answer:** 404 means the route or resource was not found. Check the URL and method (spelling, case, trailing slash, base path), the deployed version, the Ingress or gateway routing and rewrite rules, DNS, and whether the object exists (wrong id?). Call the service directly, without the gateway, to find the layer; then read that layer's access logs.

### Open production scenarios

#### R2. A deployment succeeded but users still get the old version. Where do you start? {#deployment-succeeded-but-traffic-going}
**Answer:** follow the request from the user inwards: browser and CDN cache, DNS, load balancer target, **Service selector and labels** (`kubectl get endpoints` shows where traffic really goes), rollout status, the image really running (`describe pod`), readiness of new Pods, blue-green or canary weights, a feature flag, sticky sessions.

#### R3. Pods look healthy but users get 504 errors. What do you do? {#kubernetes-app-healthy-per-kubectl}
**Answer:** `Running` only means the process is up. Check readiness and endpoints, the Ingress timeout against the real response time, traces and logs for slow steps, CPU throttling, exhausted connection or thread pools, a slow database or dependency, autoscaling delay, DNS and network policies. Call the service with `curl` from inside the cluster to isolate the layer.

#### R4. Your AWS bill tripled overnight with no deployment. What do you do? {#aws-bill-spiked-3x-overnight}
**Answer:** 1) Cost Explorer grouped by service, account, region and usage type. 2) Drill into resources: NAT gateway and data transfer, S3 requests, runaway autoscaling, forgotten machines, logs. 3) CloudTrail: who created what; suspect stolen credentials (crypto mining). 4) Stop the spending and rotate keys. 5) Add budgets, anomaly alerts and tags.

#### R5. The pipeline takes 40 minutes; make it under 10 without more hardware. {#ci-cd-pipeline-takes-40}
**Answer:** measure each stage first. Then cache dependencies and Docker layers, run independent jobs and test shards in parallel, run only affected modules, fail fast, slim the images, move slow end-to-end tests after merge or at night, and delete useless steps.

#### R6. Operations say all is stable, developers say it is slow, dashboards are green. Who do you believe? {#sre-says-infra-stable-dev}
**Answer:** the users. The dashboards measure the wrong thing. Look at p95/p99 as users see them, real-user monitoring, a scripted end-to-end check, saturation, dependencies and a trace of a slow request. Then alert on what users feel, so that green means healthy.

#### R7. `terraform apply` fails because of drift on critical, live infrastructure. {#terraform-apply-failing-due-drift}
**Answer:** do not apply blindly. Read `terraform plan`, decide which side is right, then update the code to match reality, `import` or `state mv` to repair the state, or revert the manual change carefully. Back up the state, rehearse on a copy, avoid `-target` except as a last resort, protect with `prevent_destroy`, and check drift in CI (Q56).

#### R8. Your rollback script fails during an outage, 5 minutes before the SLA is broken. {#rollback-script-fails-during-production}
**Answer:** pick the fastest safe way back. Declare the incident and share roles, then: `kubectl rollout undo` or redeploy the last good image, switch a feature flag or traffic, fail over, or offer a reduced service. Communicate. Afterwards, fix the script and rehearse rollbacks.

#### R9. A cluster upgrade worked in staging but broke DNS in production. {#kubernetes-cluster-upgrade-staging-but}
**Answer:** restore first: `kubectl rollout undo deploy/coredns -n kube-system` or restore its ConfigMap, then test DNS from a Pod. Then find the staging/production difference (add-on versions, custom Corefile, network policy, nodes). Next time upgrade with new node pools and rehearse on a production-like cluster.

#### R10. Tell me about a failure YOU caused in infrastructure. {#real-scenario-introduced-failure-infrastructure}
**Answer:** a behaviour question. Use **STAR** (Situation, Task, Action, Result), own the mistake, explain how you saw it and limited it, what you learned and which safeguard you added. Prepare one true story.

### Production troubleshooting

#### R11. A Spring Boot service works in dev but crashes every night at 2 am. {#service-crashes-every-night-2am}
**Answer:** find **what runs at 2 am**: scheduled jobs, batch imports, backups, database maintenance, token or cache expiry. Compare the crash time with memory, garbage collection, threads and connection pool graphs. Exit 137 (`OOMKilled`), `OutOfMemoryError` or a failing liveness probe? Usual culprits: a job loading everything into memory, a **connection leak**, a saturated thread pool. Enable `-XX:+HeapDumpOnOutOfMemoryError`, then paginate or stream, limit pools, move the job to its own worker.

#### R12. Response time is 20 ms, but 8 s under load, with no errors. {#latency-spikes-8s-under-load-no-errors}
**Answer:** no errors and long times mean **waiting**. Find for what: thread or connection pool (`hikaricp_connections_pending`), garbage collection pauses, database locks or slow queries, a downstream call without timeout, CPU throttling, a `synchronized` block. Use a trace of a slow request, thread dumps during the peak and a load test. 8 s is often the value of a timeout, which names the culprit.

#### R13. A Friday release makes everything slow on Monday, with no change since. {#friday-deploy-slow-by-monday-no-code-change}
**Answer:** something accumulates or changes with time: a leak (memory, connections, files, threads), data growth that changes a query plan, a cache that expired, a weekly job, Monday traffic, a certificate or token, a full disk. Compare Friday and Monday graphs, review what shipped (flags, migrations, indexes), and roll back or switch off if the trend points to it.

#### R14. Fine with 100 rows, fails at scale; dashboards are green. {#works-with-100-rows-fails-at-scale-green-dashboards}
**Answer:** believe the users. Green often means averages and health checks that hide the slowest requests. Check p99 per endpoint, real-user monitoring and load balancer latency. For the scale problem look for O(n²) loops, N+1 queries, no pagination, missing index, filtering in memory. Reproduce with realistic data, read `EXPLAIN ANALYZE`, then add an SLO on user latency.

#### R15. Java apps need much more CPU at start-up in Kubernetes. {#java-needs-more-cpu-at-startup-kubernetes}
**Answer:** start-up (loading classes, compiling, building the Spring context) is CPU-hungry for a short time. Give a **startup probe** enough time, keep the request at the normal level with a high or no CPU limit, consider **in-place Pod resize** (recent Kubernetes versions), and start faster: fewer beans, lazy start, CDS, Spring AOT, GraalVM native image or CRaC. Make sure autoscaling ignores the start-up peak.

#### R16. How would you run a script every 2 hours, and why Prometheus or Zabbix? {#schedule-script-every-two-hours-prometheus-zabbix}
**Answer:** on one machine, `cron` (`0 */2 * * *`) or a systemd timer. In Kubernetes, a **CronJob** with `concurrencyPolicy: Forbid`; make the script safe to run twice, with a timeout and a failure alert. In Spring, `@Scheduled` runs on **every** instance: add a lock (ShedLock). **Prometheus** pulls metrics and fits changing, cloud environments; **Zabbix** uses agents and fits classic servers and network devices.

## 🎤 Oral quiz {#oral-quiz}

Answer each **aloud in 2–3 minutes** without looking: context → options → decision → trade-offs. Score yourself: **0** blank · **1** definition only · **2** plus an example · **3** plus trade-offs and a pitfall. Below 24/30, redo the weak ones after two weeks.

1. Q61. Walk me through reducing an endpoint's p95 from 9 seconds to 250 ms.
2. Q21. Where should data live: volumes, bind mounts or the container itself?
3. Q42. How does the Horizontal Pod Autoscaler decide to scale?
4. Q32. Design a pipeline for a payment service with zero downtime and fast rollback.
5. Q54. How should secrets be managed?
6. S1. A container keeps dying with exit code 137 and the logs show nothing.
7. S22. The on-call phone rings all night for alerts that fix themselves.
8. Q9. What is the difference between a reverse proxy and a load balancer?
9. Q40. What are liveness, readiness and startup probes?
10. Q50. Compare rolling, blue-green and canary deployments.

## 📌 Cheat-sheet {#cheat-sheet}

### Linux and networking

- **Signals** — `SIGTERM` asks, `SIGKILL` forces. Exit `143` = terminated, `137` = killed.
- **Permissions** — r=4, w=2, x=1; never `777`.
- **Errors** — cannot resolve = DNS; refused = nothing listening; timed out = firewall or down.
- **502 / 504** — bad or no answer from the app / too slow.
- **Certificates** — automate renewal, alert at 30/14/7 days.

### Git and builds

- **Shared branch** — `revert`, never `reset` + force push.
- **Rebase** — only your own unshared commits. **`bisect`** — finds the bad commit in O(log n).
- **Reproducible builds** — wrapper, committed lock file, `npm ci`, no `latest`.

### Docker

- **Container vs VM** — shared kernel: light, weaker isolation.
- **Cache** — rarely changing lines first. **Multi-stage** — ship only the result.
- **Non-root** user, exec-form `ENTRYPOINT`, no secrets in images.
- **Data** — named volumes; the writable layer dies with the container; `compose down -v` deletes data.
- **`localhost`** — the container itself; use service names.

### CI/CD and releases

- **Fail fast** — cheap checks first. **Build once, promote the same image.**
- **Migrations** — expand, migrate, contract.
- **Rolling / blue-green / canary** — cheap / instant switch / real-traffic check.
- **Feature flag** — deploy is not release.

### Kubernetes

- **Deployment** keeps Pods, **Service** gives a stable name, **Ingress** routes HTTP in.
- **Triage** — `get pods` → `describe` → `logs --previous` → `get endpoints`.
- **Probes** — liveness restarts, readiness removes from traffic, startup waits.
- **Resources** — request to schedule, limit to contain; CPU limits can throttle; HPA needs requests.
- **No errors on rollout** — readiness + `preStop` + graceful shutdown.
- **Availability** — spread across zones; PDB protects only planned interruptions.
- **Security** — Secrets are not encrypted; least-privilege RBAC; NetworkPolicy to restrict traffic.

### Infrastructure, configuration and operations

- **Terraform** — read the plan; remote locked state; watch drift.
- **Configuration** — same image, different settings.
- **Secrets** — external manager; rotate at once after a leak.
- **Incidents** — restore first, explain later; alert on user symptoms.
- **Latency** — measure, find the biggest slice, fix one thing, measure again (p95/p99).
