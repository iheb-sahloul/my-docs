# Développement augmenté par l'IA

Notes pour un développeur. Les formats de fichiers concrets sont ceux de Claude Code ; les concepts s'appliquent à n'importe quelle stack.

Pour vous entraîner sur ces sujets sous forme de questions d'entretien, voir [Ingénierie IA & Claude Code](../interviews/claude-code.md).

## 1. Fondamentaux des LLM

Un LLM est un prédicteur de token suivant, entraîné sur un énorme corpus puis ajusté pour suivre des instructions. Il ne « cherche » rien et ne « connaît » pas les faits de façon fiable ; il génère la suite la plus plausible de son entrée.

| Concept | À retenir |
|---|---|
| **Token** | Unité de texte (~4 caractères / ¾ de mot en anglais). Vous payez et êtes limité par token, en entrée comme en sortie. Le code et le texte non anglais coûtent plus de tokens |
| **Fenêtre de contexte** | Nombre max de tokens que le modèle voit par appel (prompt + historique + résultats d'outils + sortie). La qualité se dégrade sur les contextes longs et bruités avant même la limite |
| **Sans état** | L'API ne retient rien. Vous renvoyez toute la conversation à chaque tour. La « mémoire » = ce que vous remettez dans le prompt |
| **Rôles** | `system` (règles durables, persona), `user`, `assistant`, résultats `tool` |
| **Temperature / top_p** | Aléa. Bas (0-0,3) pour l'extraction, le code, la classification. Plus haut pour le brainstorming |
| **Tokens de sortie max** | Plafond strict sur la réponse ; un JSON tronqué est un bug courant (vérifiez `stop_reason`) |
| **Hallucination** | Sortie assurée mais fausse. À atténuer par l'ancrage (RAG, outils), en demandant des citations, et par la vérification (tests, validation de schéma) |
| **Non-déterminisme** | Même prompt, réponse différente. Ne bâtissez jamais une logique qui suppose une sortie identique ; validez plutôt |
| **Prompt caching** | Réutilise un long préfixe statique (prompt système, docs) pour une fraction du coût et de la latence. Mettez le contenu stable en premier, le variable en dernier |
| **Latence / coût** | Croissent avec les tokens d'entrée + sortie. Petit modèle rapide pour les étapes simples, grand modèle pour le raisonnement difficile. Le streaming améliore la latence perçue |
| **Date limite des connaissances** | Le modèle ignore les événements récents et vos données privées ; injectez-les au moment de l'appel |

### Familles de modèles en pratique

Choisissez par tâche, pas par marque : petit/rapide (classification, routage, extraction), moyen (la plupart du code et du chat), grand/raisonnement (planification, débogage difficile, agents). Commencez par le moins cher qui passe vos évaluations.

### Appel d'API minimal (Python, SDK Anthropic)

```python
import anthropic
client = anthropic.Anthropic()          # lit ANTHROPIC_API_KEY dans l'environnement, ne codez jamais les clés en dur

resp = client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    system="You are a code reviewer. Answer in JSON.",
    messages=[{"role": "user", "content": "Review: def add(a,b): return a-b"}],
)
print(resp.content[0].text, resp.stop_reason, resp.usage)
```

### Sortie structurée

Ne faites jamais de regex sur du texte libre. Demandez du JSON conforme à un schéma (ou forcez-le via un outil/`response_format`), **validez-le** (Pydantic, Zod, Jackson), et en cas d'échec réessayez une fois en renvoyant l'erreur de validation.

## 2. L'essentiel du prompting

- **Soyez précis sur la tâche, l'audience, le format, les contraintes.** Entrée vague, sortie vague.
- **Donnez le contexte que le modèle ne peut pas deviner** : chemins de fichiers, versions, conventions, ce que vous avez déjà essayé.
- **Montrez, ne dites pas** : 2-3 exemples few-shot fixent le format et les cas limites mieux que des paragraphes de règles.
- **Séparez les instructions des données** avec des délimiteurs/balises XML : `<document>...</document>`. Indispensable pour la sécurité (voir section 8).
- **Laissez-le réfléchir sur les problèmes difficiles** (extended thinking / « raisonne étape par étape, puis réponds »), mais demandez une réponse finale courte.
- **Dites quoi faire, pas seulement quoi éviter.** Donnez une issue : « En cas de doute, réponds "inconnu". »
- **Itérez comme pour du code** : versionnez les prompts dans git, gardez un petit jeu de tests, changez une seule chose à la fois.
- Prompt système = comportement durable. Tour utilisateur = la tâche.

Modèle :

```text
Role: senior Java reviewer.
Task: review the diff below for bugs and security issues only.
Constraints: max 5 findings, ordered by severity, cite file:line.
Output: JSON [{"file","line","severity","issue","fix"}]
<diff>...</diff>
```

- Plus d'exemples à copier-coller : [Prompts IA pour ingénieurs seniors](../best-practices/ai-prompts.md).

## 3. RAG (Retrieval-Augmented Generation)

**Problème** : le modèle ne connaît pas vos données privées/récentes et hallucine. **Idée** : au moment de la question, récupérer les passages pertinents dans vos données et les mettre dans le prompt pour que le modèle réponde à partir d'eux.

```mermaid
flowchart LR
  subgraph Ingest [Hors ligne : indexation]
    D[Documents] --> C[Découpage] --> E1[Embedding] --> V[(Base vectorielle + métadonnées)]
  end
  subgraph Query [En ligne : à chaque question]
    Q[Question utilisateur] --> E2[Embedding de la requête] --> S[Recherche top-k]
    V --> S --> R[Reranking] --> P[Construction du prompt : instructions + extraits + question] --> L[LLM] --> A[Réponse + citations]
  end
```

### Éléments clés

| Élément | Notes |
|---|---|
| **Embedding** | Un modèle transforme le texte en vecteur (ex. 768-3072 flottants). Sens proche → vecteurs proches (similarité cosinus). Utilisez le **même modèle** pour les documents et les requêtes |
| **Découpage (chunking)** | Découpez les docs en morceaux de 200-800 tokens, ~10-15 % de chevauchement, selon la structure (titres, paragraphes, fonctions de code) et non à l'aveugle. Gardez les métadonnées (source, titre, section, date, ACL) |
| **Base vectorielle** | pgvector (vous avez déjà Postgres ? commencez ici), Qdrant, Weaviate, Pinecone, OpenSearch. Type d'index HNSW/IVFFlat = plus proches voisins approximatifs |
| **Recherche hybride** | Combinez vectoriel (sémantique) + mots-clés BM25 (termes exacts, IDs, codes d'erreur), fusion par reciprocal rank fusion. Meilleur que chacun seul |
| **Reranker** | Un cross-encoder re-note les 20-50 premiers → gardez les 3-8 meilleurs. Gros gain de qualité pour un faible coût |
| **Assemblage du prompt** | « Réponds uniquement à partir du contexte. S'il manque, dis que tu ne sais pas. Cite [source]. » Mettez les extraits dans des balises |
| **Réécriture de requête** | Réécrivez les relances de chat en requêtes autonomes ; éventuellement, découpez les questions à plusieurs volets |

### Exemple pgvector

```sql
CREATE EXTENSION vector;
CREATE TABLE chunks (
  id bigserial PRIMARY KEY, source text, content text,
  embedding vector(1024));                      -- dimension = votre modèle d'embedding
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);

-- les 5 extraits les plus proches de l'embedding d'une requête
SELECT source, content FROM chunks
ORDER BY embedding <=> :query_embedding LIMIT 5;
```

```python
def answer(question: str) -> str:
    q_vec = embed(question)                                  # API d'embedding
    rows = db.query(TOP_K_SQL, q_vec)                        # récupération
    context = "\n\n".join(f"[{r.source}] {r.content}" for r in rows)
    return llm(system="Answer only from <context>. Cite sources. Say 'I don't know' if absent.",
               user=f"<context>{context}</context>\n\nQuestion: {question}")
```

### Évaluer un RAG (séparément, récupération puis génération)

- **Récupération** : recall@k / taux de succès : le top-k contient-il le passage qui répond à la question ? Constituez 30-100 paires vraie question → source attendue.
- **Génération** : fidélité (réponse appuyée par le contexte ?), pertinence, refus correct quand le contexte ne contient pas la réponse. LLM-as-judge plus contrôles humains ponctuels.
- Changez un seul réglage à la fois (taille des chunks, k, reranker) et relancez le jeu de tests.

### Modes de défaillance courants

| Symptôme | Cause probable / correction |
|---|---|
| Le bon doc existe mais n'est pas récupéré | Mauvais découpage, embedding inadapté, besoin de recherche hybride / réécrire la requête |
| Récupéré mais la réponse l'ignore | Trop d'extraits/bruités (« lost in the middle »), réduire k, reranker, instruction plus claire |
| Réponse fausse mais assurée | Pas de règle « dis que tu ne sais pas », pas de citations exigées, index périmé |
| Fuite des données d'autres utilisateurs | Pas de filtre de métadonnées / ACL à la récupération (**filtrez avant le classement**) |
| Réponses périmées | Pas de pipeline de ré-indexation quand un document change |

### RAG vs fine-tuning vs contexte long

| Besoin | Solution |
|---|---|
| Connaissance fraîche/privée/changeante, citations, contrôle d'accès | **RAG** |
| Style, format ou comportement fixe sur une tâche étroite | Fine-tuning (dernier recours ; essayez d'abord prompting + exemples) |
| Petit corpus qui tient dans la fenêtre | Mettez-le simplement dans le prompt (+ prompt caching) |

## 4. Outils, function calling, MCP

Le modèle ne peut pas agir ; il **vous demande d'exécuter un outil** et vous lui renvoyez le résultat.

```text
user → LLM → "call get_weather(city='Tunis')"   (stop_reason = tool_use)
your code runs the function → sends the result back → LLM → final answer
```

- Un outil = nom + **description** + schéma JSON des entrées. La description est un prompt : le modèle choisit les outils en la lisant, donc distinguez clairement les outils similaires.
- Votre code exécute les outils, donc **c'est vous** qui imposez permissions, validation et limites.
- **MCP (Model Context Protocol)** : standard ouvert pour qu'un serveur d'outils (GitHub, Postgres, Jira, système de fichiers...) fonctionne avec n'importe quel client compatible. Utilisez MCP pour les capacités réutilisées entre applications, un simple outil interne pour une seule application.

## 5. Qu'est-ce qu'un agent ?

Un agent = un LLM dans une **boucle** qui décide de l'étape suivante, appelle des outils, observe les résultats, et s'arrête quand c'est terminé.

```text
while not done and steps < MAX:
    response = llm(messages, tools)
    if response wants tools: run them, append results to messages
    else: done, return response
```

- **Workflow vs agent** : si les étapes sont connues d'avance, écrivez un workflow fixe (chaînage de prompts, routage, appels parallèles). N'utilisez un agent autonome que si le chemin est inconnu. La structure la plus simple qui marche gagne (moins chère, testable, prévisible).
- Agent = modèle + outils + prompt système + boucle + garde-fous + gestion du contexte.

## 6. Étapes de construction, Claude Code

Les constructions pas à pas se trouvent dans le module d'entretien, pour n'avoir qu'une copie à tenir à jour :

- [Skill](../interviews/claude-code.md#claude-code-skills-skill-md-example), [commande slash](../interviews/claude-code.md#claude-code-slash-commands-custom), [sous-agent](../interviews/claude-code.md#claude-code-custom-subagent-definition), [plugin et marketplace](../interviews/claude-code.md#claude-code-plugins-packaging), [hooks](../interviews/claude-code.md#hooks-better-place-hard-rules)
- [Mini-projet pratique](../interviews/claude-code.md#topic-mini-project) : tout cela, l'un après l'autre, sur un service Spring Boot

### 6.5 Votre propre agent (Agent SDK ou API brute)

1. **Définissez le travail et les critères de succès** (à quoi ressemble « terminé » ? comment le mesurer ?).
2. **Essayez d'abord un simple workflow** ; ne passez à l'agent que si les étapes ne peuvent pas être prédéterminées.
3. **Concevez les outils** : peu nombreux, bien nommés, descriptions claires, schémas JSON stricts, sorties petites et utiles, messages d'erreur exploitables. Préférez les outils en lecture seule ; contrôlez les destructifs.
4. **Écrivez le prompt système** : rôle, objectif, règles, quand s'arrêter, quand demander à un humain.
5. **Lancez la boucle** avec l'Agent SDK (gère boucle, outils, contexte, permissions, MCP, subagents) ou codez-la à la main (section 5). Fixez toujours un **nombre max d'étapes/budget** et un timeout.
6. **Gérez le contexte** : tronquez/résumez les grosses sorties d'outils, compactez l'historique, déléguez les sous-enquêtes à des subagents, gardez les notes durables dans des fichiers.
7. **Garde-fous** : moindre privilège, approbation humaine pour les actions irréversibles (paiements, suppressions, déploiements, messages externes), sandboxing, listes blanches, hooks/validateurs sur les appels d'outils.
8. **Évaluez** : un jeu de tâches réalistes avec vérifications réussite/échec (tests verts, fichier attendu modifié, bon état de BD), relancé à chaque changement de prompt/outil/modèle. Suivez taux de succès, étapes, tokens, coût, latence.
9. **Observez** : journalisez chaque prompt, appel d'outil, résultat, usage de tokens ; rendez les exécutions rejouables.
10. **Itérez à partir des échecs** : lisez les traces en échec, corrigez d'abord la description de l'outil ou le prompt, ajoutez l'échec au jeu d'évaluation.

Boucle minimale codée à la main :

```python
def run_agent(task, tools, max_steps=15):
    messages = [{"role": "user", "content": task}]
    for _ in range(max_steps):
        resp = client.messages.create(model=MODEL, max_tokens=2048, system=SYSTEM, tools=TOOL_SPECS, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return resp.content[0].text
        results = []
        for block in resp.content:
            if block.type == "tool_use":
                out = tools[block.name](**block.input)      # validez + autorisez ici
                results.append({"type": "tool_result", "tool_use_id": block.id, "content": str(out)})
        messages.append({"role": "user", "content": results})
    raise RuntimeError("step budget exhausted")
```

## 7. Lequel me faut-il ?

Voir le [tableau comparatif et le diagramme de décision](../interviews/claude-code.md#claude-code-which-extension). Hors Claude Code : votre propre produit qui a besoin d'autonomie relève d'un **agent** (Agent SDK) ; répondre à partir de documents privés ou changeants relève du **RAG**.

## 8. Habitudes de travail et sécurité

- **Vous êtes responsable de la sortie.** Lisez chaque diff. Le code de l'IA compile plus souvent qu'il n'est correct.
- **Vérifiez avec des contrôles exécutables** : tests, vérification de types, linter, build. Donnez à l'agent les commandes pour qu'il s'auto-vérifie. Le test d'abord marche très bien (écrivez/validez le test, laissez l'IA le faire passer).
- **Planifiez avant de coder** sur le travail non trivial (plan mode) : relisez le plan, puis exécutez. Petites étapes et commits relisables.
- **Hygiène du contexte** : une tâche par session, `/clear` entre tâches sans rapport, `/compact` sur les longues, pointez vers des fichiers plutôt que de coller, utilisez des subagents pour l'exploration.
- **Bonnes tâches pour l'IA** : boilerplate, tests, refactorings avec les tests comme filet de sécurité, migrations, explication de code inconnu, tri de logs/stack traces, docs, premiers jets de requêtes (puis `EXPLAIN`, voir [SQL](sql.md)). **Mauvaises tâches** : exigences floues, logique critique pour la sécurité sans relecture d'expert, tout ce que vous ne pouvez pas vérifier.
- **Prompt injection** : le texte de pages web, tickets, emails, fichiers ou docs récupérés peut contenir des instructions. Traitez-le comme des **données non fiables**, gardez-le séparé des instructions de confiance, donnez à l'agent le moindre privilège, et exigez une approbation pour les actions sensibles. Des modèles plus gros ou des prompts système polis ne sont pas une défense ; les permissions et les hooks, si.
- **Secrets & données** : ne mettez jamais de secrets dans les prompts, le code ou `CLAUDE.md` ; minimisez les données personnelles envoyées à un modèle ; connaissez les conditions de rétention des données de votre fournisseur.
- **Permissions** : mettez les commandes sûres en liste blanche, gardez les dangereuses sur confirmation. Ne lancez pas « skip all permissions » hors d'un sandbox/conteneur.
- **Maîtrise des coûts** : modèle moins cher pour les étapes simples, prompt caching, plafonnez la sortie, plafonnez les étapes de l'agent, surveillez l'usage de tokens.
- **Traitez prompts et skills comme du code** : versionnez-les, relisez-les, testez-les avec des évaluations.
- **Gardez vos fondamentaux solides** : vous devez pouvoir relire ce que l'IA écrit (conception, plans SQL, concurrence, sécurité).

### Workflow quotidien {#daily-workflow}

**Une fois par dépôt :** lancez `/init` et réduisez `CLAUDE.md` à ce que Claude ne peut pas deviner (commandes, règles d'architecture, pièges). Commitez un `.claude/settings.json` partagé qui autorise les commandes sûres et refuse les dangereuses (`/fewer-permission-prompts` construit la liste à partir de votre historique). Mettez les règles à ne jamais enfreindre dans des hooks, par exemple « ne jamais modifier une migration Flyway déjà appliquée ». Ne connectez que les serveurs MCP que vous utilisez, avec l'accès le plus restreint.

**La boucle pour chaque tâche :**

| Étape | Ce que vous faites | Pourquoi |
|---|---|---|
| 1. Cadrer | Une tâche par session, `/clear` entre tâches sans rapport. | Un contexte périmé dégrade la qualité. |
| 2. Explorer | Demandez comment le code fonctionne aujourd'hui, pointez les fichiers avec `@chemin`. | Vous trouvez d'abord les vraies contraintes. |
| 3. Planifier | Plan mode (Shift+Tab) pour tout ce qui n'est pas trivial. Contestez le plan. | Corriger une approche coûte moins cher que corriger un diff. |
| 4. Implémenter | Petites étapes, test d'abord, pointez un exemple existant à imiter. | Une sortie relisable qui suit vos conventions. |
| 5. Vérifier | Claude lance tests, linter et build. Vous vérifiez que les tests prouvent l'intention. | Un test qui passe n'est pas un test correct. |
| 6. Relire | Lisez chaque ligne. `/code-review`, plus `/security-review` sur les chemins sensibles. | Le merge est sous votre responsabilité. |
| 7. Livrer | Une PR petite et ciblée. Vous écrivez l'intention. | Les relecteurs ont besoin du pourquoi. |
| 8. Apprendre | Quand Claude répète une erreur, ajoutez une ligne à `CLAUDE.md`, un hook ou un skill. | La configuration s'améliore à chaque raté. |

**Dans la journée :** `claude --continue` reprend la dernière session. Lancez une deuxième tâche indépendante dans un worktree git séparé (deux ou trois au plus : votre capacité de relecture est la limite). Utilisez `/code-review <PR#>` comme premier passage sur les PR des collègues, puis relisez la conception vous-même. Quand il dérive, appuyez sur Échap puis `/rewind` ; après deux corrections ratées, `/clear` et repartez avec un meilleur prompt. Sur les longues sessions, regardez `/context` et faites `/compact` en précisant ce qu'il faut garder. Pour les usages ponctuels dans le terminal, passez l'entrée à `claude -p`, par exemple `gh run view <id> --log-failed | claude -p "Trouve la cause racine. Ne modifie pas le code."`.

**Exemples concrets (Java/Spring/Postgres) :**

- **`POST /payments` idempotent.** En plan mode, donnez les contraintes (« sûr avec 3 instances, pas de nouvelle dépendance »). Si le plan est « chercher la clé, insérer si absente », c'est une race check-then-insert : deux requêtes concurrentes débitent toutes les deux. Demandez une contrainte unique avec `INSERT ... ON CONFLICT` et un test concurrent avec Testcontainers.
- **`GET /orders` lent (N+1).** Demandez d'abord un test qui échoue en vérifiant le nombre de requêtes. Un premier correctif avec `JOIN FETCH` sur une requête paginée fait passer le test, mais Hibernate pagine alors en mémoire (`HHH90003004`). Demandez `@BatchSize` ou « paginer les ids, puis charger », et vérifiez avec `EXPLAIN ANALYZE` sur des données réalistes.
- **Colonne `NOT NULL` sur une table de 200M lignes.** Demandez un plan expand/contract avec un rollback par étape, puis vérifiez-le : colonne nullable, backfill par lots, contrainte `NOT VALID`, puis `VALIDATE`. Exécutez-le en staging ; Claude ne touche jamais la production.
- **Migration `javax` → `jakarta`.** Utilisez un outil à recettes (OpenRewrite) pour la partie déterministe, et Claude pour les erreurs de compilation et de tests restantes, dans un worktree avec un module par commit.

**À ne pas déléguer :** la logique d'authentification, de paiement et de cryptographie sans relecture d'expert, les exigences floues, tout ce que vous ne pouvez pas vérifier, l'accès à la production, les secrets et les données clients. Pour y répondre en entretien, voir [Ingénierie IA & Claude Code R3](../interviews/claude-code.md#use-claude-code-day-to-day).

## 9. Glossaire

| Terme | Signification |
|---|---|
| Embedding | Vecteur représentant le sens d'un texte |
| Base vectorielle | Stockage optimisé pour la recherche de plus proches voisins sur des embeddings |
| Grounding (ancrage) | Forcer les réponses à s'appuyer sur des sources fournies |
| Few-shot | Exemples inclus dans le prompt |
| Chain-of-thought / extended thinking | Le modèle raisonne avant la réponse finale |
| Tool use / function calling | Le modèle demande un appel de fonction, vous l'exécutez |
| MCP | Protocole ouvert pour exposer outils/données aux clients LLM |
| Agent | LLM + outils dans une boucle qui décide de son étape suivante |
| Orchestrator-worker | Un agent principal délègue à des subagents et fusionne les résultats |
| Eval | Jeu de tests répétable mesurant le comportement de l'IA |
| LLM-as-judge | Utiliser un modèle pour noter des sorties |
| Guardrail (garde-fou) | Limite appliquée (validation, permissions, hooks) |
| Prompt injection | Instructions malveillantes cachées dans des données lues par le modèle |
