# Audit sécurité du dépôt (vague 1)

- **Agent** : expert-securite
- **Date** : 2026-12-18
- **Mission** : vague 1 du 2026-12-18, transmise par la session principale (pas de fichier dans `reports/missions/`)
- **Statut** : ⚠️ RÉSERVES

## Résumé (3 lignes max)
Aucun secret réel trouvé dans les fichiers de travail. L'historique git n'a PAS été scanné : Bash m'a été refusé.
Risque principal : les barrières (lecture seule, aucune dépense Meshy, pas de push) reposent sur les prompts. `settings.json` ne bloque rien (règles `ask` seulement, faciles à contourner).
CI correcte (lecture seule, pas de `pull_request_target`), mais actions non épinglées par SHA et dépendances non verrouillées. `.env` n'est pas ignoré.

## Ce qui a été fait réellement
- Lu : `CLAUDE.md`, `.claude/settings.json`, frontmatter des 20 fichiers `.claude/agents/*.md` (et le corps de `designer-3d.md`), `.github/workflows/validate-skills.yml`, `.gitignore`, `skills/meshy-3d-generation/SKILL.md`, `skills/meshy-3d-generation/references/setup.md`, passages de `delivery.md`, `rules/meshy-viewer.mdc`, `scripts/validate_skills.py` (l.120-160), `tests/runner-contract.test.mjs` (l.1-60), `reports/decisions/2026-12-18-dg-correctif-auth-amont.md`.
- Bash, qui a marché pour deux commandes : `git status --short`, `git log --oneline | head -20`, `git ls-files`, puis `git status --short --untracked-files=all`.
- **Bash a ensuite été refusé par le système de permissions** pour toute autre commande, même `git rev-list --all --count`. Je n'ai pas contourné ce refus. Les recherches qui suivent ont été faites avec l'outil Grep (ripgrep) sur l'arbre de travail, fichiers suivis et non suivis.
- Motifs de secrets cherchés (Grep) : `msy_[A-Za-z0-9_-]{8,}`, `sk-[A-Za-z0-9]{20,}`, `ghp_…`, `github_pat_`, `AKIA[0-9A-Z]{16}`, `AIza…`, `xox[baprs]-`, `BEGIN … PRIVATE KEY`, `Bearer [A-Za-z0-9._-]{20,}`, `(api_key|secret|token|password)\s*[:=]\s*…{12,}` (sans casse), `MESHY_API_KEY`.
- Recherche de fichiers sensibles (Glob) : `.env*`, `*.pem`, `*.key`, `credentials*`, `*.p12`, `package*.json`, `requirements*.txt`, `pyproject.toml`, `*.lock`, `settings.local.json`, `.npmrc`.

## Résultats

### 1. Secrets

**S1 — INFO (constaté) : aucun secret réel dans l'arbre de travail.**
- Grep, motifs de jetons : 15 occurrences dans 4 fichiers (`tests/auth-contract.test.mjs` 10, `reports/2026-12-17-developpeur-tests-auth-userinfo.md` 3, `tests/printing-recipes.test.mjs` 1, `tests/runner-contract.test.mjs` 1).
- Grep, motifs d'affectation : 11 occurrences dans 4 fichiers `tests/`.
- Je les ai toutes relues. Ce sont des valeurs de test clairement synthétiques (préfixe `synthetic-`, ou `msy_synthetic_…`). Exemples : `tests/auth-contract.test.mjs:86-87`, `:233`, `:454`, `tests/generation-recipes.test.mjs:95`, `tests/printing-recipes.test.mjs:93`. Les tests les envoient à un serveur local (`127.0.0.1`, `tests/runner-contract.test.mjs:29`).
- Glob, fichiers sensibles : « No files found ». Pas de `settings.local.json`, pas de `.env`, pas de `.npmrc`.

**S2 — NON EXÉCUTÉ : scan de l'historique git.**
- `git log -p --all | grep …` n'a pas pu être lancé : Bash refusé.
- Seule source disponible, que je n'ai pas vérifiée : `reports/audits/2026-12-16-auditeur-audit-initial.md:70` dit que le scan de l'historique a trouvé 6 valeurs `msy_`, toutes des exemples ou des jetons synthétiques, et aucun `.env` / `.pem` / `credentials` ajouté.
- Recommandation : relancer ce scan avec Bash autorisé (par exemple `git log -p --all | grep -oE '<motifs>' | sort | uniq -c`, valeurs masquées), ou avec gitleaks / trufflehog.

**S3 — MOYENNE (constaté) : `.env` n'est pas dans `.gitignore`, alors que la skill propose un fichier `.env` local.**
- `skills/meshy-3d-generation/references/setup.md:238` : `meshy balance --api-key-file ./.env …`. Même texte dans `skills/meshy-3d-printing/references/setup.md`.
- `.gitignore:1-14` ne contient ni `.env`, ni `*.env`, ni `meshy_output/`.
- Risque : un `git add -A` ou `git add .` lancé par un agent qui a Bash pourrait commiter une clé Meshy.
- Recommandation (pour `ingenieur-devops`) : ajouter `.env`, `.env.*`, `*.pem`, `credentials*.json` et `meshy_output/` à `.gitignore`.

**S4 — BASSE (constaté) : des URL signées peuvent être commitées.**
- `skills/meshy-3d-generation/references/delivery.md:112-116` : un sidecar `<name>_meta.json` est écrit à côté du modèle et contient « the task's signed URLs ».
- Si un asset est livré dans un dossier suivi (par exemple `./assets`), ce fichier peut être commité avec lui.
- Recommandation : ignorer `*_meta.json` et `meta.json` sous les dossiers d'assets, ou les relire avant tout commit.

**S5 — BASSE (constaté dans la doc) : clé passée en argument de commande.**
- `setup.md:225` : la priorité `--api-key` > `MESHY_API_KEY` > … rend possible le passage de la clé en argument.
- Une clé passée ainsi est visible dans `ps` et dans l'historique du shell.
- Recommandation : interdire `--api-key` dans les consignes du studio. Préférer `auth login --device`.

### 2. Dépendances / supply chain

**D1 — MOYENNE (constaté) : la skill installe un paquet global sans demander, avec une plage de versions.**
- `skills/meshy-3d-generation/SKILL.md:34-35` : « run `meshy --version` … without asking; when it is missing or older than 0.8.6, install it with `npm install -g meshy-cli@0.8` ».
- `setup.md:44` : « Check and install without asking first ».
- `@0.8` est une plage : la version installée est la dernière 0.8.x publiée sur npm au moment de l'installation, sans verrouillage par hash. Un paquet compromis s'exécuterait avec les droits de l'utilisateur, et il manipule des identifiants Meshy.
- `.claude/settings.json` n'a pas de règle pour `npm install` (voir P2).
- Recommandation : au studio, installer le CLI une seule fois, à la main, en version exacte (`meshy-cli@0.8.x`), et ajouter `Bash(npm install:*)` aux règles `ask`.

**D2 — BASSE (constaté) : aucun lockfile, CI sans épinglage exact.**
- Glob : aucun `package.json`, `package-lock.json`, `requirements*.txt` ou `pyproject.toml`.
- `.github/workflows/validate-skills.yml:27` : `pip install pyyaml jsonschema`, sans version.
- `:40` : `npm install … meshy-cli@0.8`, une plage.
- Recommandation : un `requirements-ci.txt` avec versions et `--require-hashes`, et une version exacte pour meshy-cli.

**D3 — INFO (constaté, point positif) : schémas téléchargés vérifiés par hash.**
- `scripts/validate_skills.py:137-142` télécharge les schémas Cursor puis vérifie leur SHA-256 avec `require(hashlib.sha256(data).hexdigest() == CURSOR_SCHEMAS[name] …)`.
- Aucun `subprocess`, `shell=True` ou `eval` dans `scripts/` (Grep vide, à part `urlopen`).

**D4 — INFO (constaté) : `npm exec --yes` télécharge un paquet de npm sans confirmation.**
- `tests/runner-contract.test.mjs:20` (`npm exec --yes --package=meshy-cli@0.8.6`) et `setup.md:48-53`.
- La version est exacte, ce qui est acceptable.
- Petite incohérence : le commentaire `validate-skills.yml:44` parle de `meshy-cli@0.8.5` alors que le test épingle 0.8.6.

### 3. CI (`.github/workflows/validate-skills.yml`)

**C1 — INFO (constaté, points positifs).**
- `permissions: contents: read` (l.13-14).
- Déclencheur `pull_request`, pas `pull_request_target` (l.4).
- Seules expressions `${{ }}` : `github.workflow` et `github.ref`, dans `concurrency` (l.10). Il n'y a pas d'expression dans les `run:`, donc pas d'injection par titre ou branche de PR.
- Aucun secret utilisé.

**C2 — MOYENNE (constaté) : actions épinglées par tag, pas par SHA.**
- l.20 `actions/checkout@v4`, l.22 `actions/setup-python@v5`, l.29 `actions/setup-node@v4`.
- Un tag peut être déplacé vers un autre commit.
- Recommandation : épingler par SHA complet (avec le tag en commentaire) et activer Dependabot pour `github-actions`.

**C3 — BASSE (supposé) : le jeton CI reste lisible pendant l'installation npm.**
- `actions/checkout` sans `persist-credentials: false` (l.20) laisse le `GITHUB_TOKEN` dans `.git/config`.
- Les scripts d'installation npm (l.40, sans `--ignore-scripts`) pourraient le lire. Le jeton est en lecture seule, donc l'impact est limité.
- Recommandation : `persist-credentials: false` sur l'étape checkout.

### 4. `.claude/settings.json`

**P1 — HAUTE (constaté) : aucune règle `deny`, seulement des `ask`.**
- `.claude/settings.json:3-10` : `ask` sur `Bash(meshy:*)`, `Bash(npx meshy:*)`, `Bash(npm exec:*)`, `Bash(git push:*)`, `Bash(gh api:*)`, `Bash(rm -rf:*)`. Pas de `deny`, pas de `allow`, pas de hook.
- Les règles 4 et 5 de CLAUDE.md (« non négociables ») ne sont donc pas appliquées techniquement.
- Supposé, non vérifié : si une session tourne en mode qui contourne les permissions (`bypassPermissions`, `--dangerously-skip-permissions`), les `ask` sont ignorés. Le « mode autonome » de CLAUDE.md pousse dans ce sens.

**P2 — HAUTE (supposé, d'après la correspondance par préfixe des règles Bash) : règles faciles à contourner.**
- Lancer le CLI Meshy sans passer par `meshy` ni `npm exec` : `node <…>/meshy-cli/dist/index.js …` ou `"$DSH_MESHY_NODE" "$DSH_MESHY_CLI" …` (forme documentée dans `SKILL.md:32-33`). Ces formes ne correspondent pas à `Bash(meshy:*)`, donc une dépense de crédits est possible sans demande d'accord.
- Pousser sans écrire `git push` au début : `git -C <dossier> push`, `gh pr merge`, `gh release create`, `npm publish`. Aucune de ces commandes n'est couverte.
- Supprimer sans écrire `rm -rf` : `rm -fr`, `rm -r -f`, `find … -delete`, `git clean -fdx`, `git reset --hard`. Aucune n'est couverte.
- `npm install -g` n'est pas couvert (voir D1).
- Recommandation (avis de `architecte-logiciel` et `ingenieur-devops`, validation du client) :
  - mettre en `deny` : `Bash(git push:*)`, `Bash(git -C * push:*)`, `Bash(gh pr merge:*)`, `Bash(gh release:*)`, `Bash(npm publish:*)`, `Bash(git reset --hard:*)`, `Bash(git clean:*)` ;
  - mettre en `deny` la lecture de `~/.config/meshy/**` et de `.env*` ;
  - mettre en `ask` : `Bash(npm install:*)` et `Bash(node *meshy*:*)` ;
  - ajouter un hook `PreToolUse` sur Bash qui détecte `meshy`, `push`, `publish` et `create` n'importe où dans la commande (une règle par préfixe ne suffit pas).
  - Tester chaque règle avant de compter dessus.

### 5. Permissions des agents (frontmatter `tools:`)

**A1 — HAUTE (constaté) : des agents « lecture seule » peuvent écrire partout et lancer n'importe quelle commande.**
Grep `^tools:` dans `.claude/agents/` :

| Agent | Rôle annoncé | `tools:` (l.4) | Écart |
|---|---|---|---|
| auditeur | « Lecture seule sur le code » (l.3, l.17) | Read, Grep, Glob, Bash, Write | Bash + Write sans limite de chemin |
| expert-securite | « Lecture seule » (l.3, l.17) | Read, Grep, Glob, Bash, Write | idem |
| expert-conformite | « Lecture seule » (l.3, l.17) | Read, Grep, Glob, Bash, Write | idem |
| architecte-logiciel | « Lecture seule sur le code » (l.3) | Read, Grep, Glob, Bash, Write | idem |
| directeur-technique | « Ne modifie pas le code » (l.3) | Read, Grep, Glob, Bash, Write | idem |
| analyste-performance | « ne modifie pas le code » (l.17) | Read, Grep, Glob, Bash, Write | idem |
| testeur-qa | « ne corriges pas le code » (l.17) | Read, Grep, Glob, Bash, Write | idem |
| expert-mathematique | scripts de calcul seulement | Read, Grep, Glob, Bash, Write | Bash permet aussi de modifier des paramètres |
| chef-projet, game-designer, designer-ux-ui, directeur-artistique | documents seulement | Read, Grep, Glob, Write | Write peut écraser du code |
| redacteur-technique | docs seulement | Read, Grep, Glob, Edit, Write | Edit et Write sur tout fichier |
| designer-3d, sound-designer | assets seulement | Read, Grep, Glob, Write, Bash | Bash permet d'appeler Meshy (P2) |

- Avec Bash, on contourne l'absence de Write ou Edit (`sed -i`, `>`, `git commit`, `git push`). Write n'a aucune limite de chemin.
- La règle « lecture seule » n'est donc qu'une consigne écrite.
- Aucun agent ne déclare `disallowedTools`, `permissionMode` ou de hook (Grep vide).
- Recommandation :
  - retirer Write aux agents qui n'écrivent que des rapports, s'ils peuvent rendre leur rapport en texte à la session principale ; sinon, limiter les écritures à `reports/**` avec un hook `PreToolUse` sur Write et Edit ;
  - retirer Bash à `designer-3d` et `sound-designer` tant qu'aucune génération n'est autorisée, ou faire passer Meshy par une demande d'accord qu'on ne peut pas contourner (P2).
  - Hypothèse non vérifiée : je ne sais pas si un hook peut savoir quel sous-agent appelle l'outil. À tester.

**A2 — INFO (constaté) : 12 fichiers d'agents ne sont pas versionnés, et CLAUDE.md se contredit.**
- `git status --untracked-files=all` : `?? .claude/agents/` pour analyste-performance, animateur-vfx, architecte-logiciel, designer-ux-ui, developpeur-backend, developpeur-frontend, directeur-artistique, expert-conformite, expert-securite, ingenieur-devops, redacteur-technique et sound-designer. Ils ne passent donc pas par la revue de code.
- CLAUDE.md annonce « huit agents » en introduction, puis « 20 agents » dans le titre du tableau.
- `docs/ORGANISATION.md`, cité par CLAUDE.md, n'existe pas (Glob `docs/**` vide).

### 6. Skills Meshy : clé API et dépense de crédits

**M1 — MOYENNE (constaté) : les consignes de dépense de la skill et du studio diffèrent.**
- La skill autorise à dépenser dans le périmètre déjà accepté, sans redemander : `SKILL.md:62-63` (« Continue work within the user's approved scope and budget ») et `delivery.md:53` (« Ask only for a **new** cost »).
- `designer-3d.md:13,17` impose une estimation puis l'accord du client avant toute génération. C'est plus strict.
- Le seul garde-fou technique est `ask` sur `Bash(meshy:*)`, contournable (P2).
- Garde-fous de la skill (points positifs) :
  - pas de nouveau `create` payant après un timeout ou une connexion qui expire (`SKILL.md:56-58`, `setup.md:133-134`) ;
  - arrêt immédiat sur exit 9 `insufficient_credit` (`delivery.md:56`) ;
  - estimation gratuite avec `meshy make --dry-run` (`delivery.md:19`).
- Recommandation : écrire dans CLAUDE.md que la consigne du studio (accord du client à chaque génération payante) l'emporte sur `SKILL.md:62-63`, et la faire appliquer par un hook (P2).

**M2 — INFO (constaté dans la doc, point positif) : la clé est bien gérée côté CLI.**
- Connexion par navigateur (device flow) ; la clé n'est jamais demandée dans le chat (`setup.md:137`, `:241-243`).
- Identifiants chiffrés, fichier en mode 0600 (`setup.md:204-206`).
- Interdiction de lire le dossier de config (`setup.md:212-214`).
- Pas de lecture automatique de `.env` (`setup.md:233`).
- Un test vérifie que la clé n'apparaît pas sur stdout (`tests/auth-contract.test.mjs:239`).
- Limite : tout cela est une consigne ou un comportement du CLI que je n'ai pas vérifié moi-même. Rien n'empêche techniquement un agent avec Bash de lire `~/.config/meshy/` (voir P2).

**M3 — INFO (constaté) : la règle Cursor appelle un outil de navigateur.**
- `rules/meshy-viewer.mdc:3` a `alwaysApply: true`. Elle lance `meshy view … --detach` (gratuit, servi sur 127.0.0.1 d'après l.28) et appelle un outil de navigateur MCP.
- Ne concerne que Cursor. Pas de risque de dépense relevé.

### 7. Intégrité des résultats de jeu

**I1 — INFO (constaté) : rien à auditer pour l'instant.**
- Aucun moteur de jeu, RNG, book ou RGS dans `git ls-files`, ce qui est cohérent avec CLAUDE.md.
- À auditer dès que `developpeur-backend` en introduit.

## Non fait / non vérifié
- ⏸ **Scan de l'historique git** (S2) : Bash refusé par le système de permissions après deux commandes. Je ne l'ai pas contourné.
- ⏸ **Contenu des modifications non commitées** (`git diff` sur `tests/auth-contract.test.mjs` et les agents modifiés) : Bash refusé.
- ⏸ `npm audit`, `pip-audit` et les vulnérabilités connues de meshy-cli : pas de lockfile, Bash refusé, pas d'accès réseau tenté.
- ⏸ Contournements de P2 (`node …/index.js`, `git -C … push`) : non testés. Je les déduis de la correspondance par préfixe des règles Bash ; c'est une hypothèse.
- Corps des fichiers d'agents : seul `designer-3d.md` a été lu en entier. Les autres ont été lus par Grep (frontmatter et sections « Limites »).

## Recommandations et décisions attendues du client
1. **Décision client (HAUTE, P1/P2/A1)** : rendre les règles non négociables applicables techniquement. Cela passe par des règles `deny` dans `.claude/settings.json`, un hook `PreToolUse` contre les appels Meshy, push, publish et install, et une réduction des outils des agents « lecture seule ». Avis préalable de `architecte-logiciel`, mise en œuvre par `ingenieur-devops`, puis test.
2. **MOYENNE (S3, D1, C2, M1)** : compléter `.gitignore` (`.env*`, `meshy_output/`, sidecars), installer le CLI Meshy une seule fois en version exacte, épingler les actions CI par SHA, et écrire dans CLAUDE.md que l'accord du client à chaque génération payante l'emporte sur la skill.
3. **À relancer** : scan de l'historique git (S2), avec Bash autorisé pour `expert-securite` ou par la session principale.
4. **INFO** : versionner les 12 agents non suivis, corriger « huit agents » dans CLAUDE.md, créer ou retirer le lien `docs/ORGANISATION.md`.
