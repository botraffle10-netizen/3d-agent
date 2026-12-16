# Audit initial du dépôt

- **Agent** : auditeur
- **Date** : 2026-12-16
- **Mission** : [reports/missions/2026-12-16-chef-projet-audit-initial.md](../missions/2026-12-16-chef-projet-audit-initial.md)
- **Statut** : ⚠️ RÉSERVES

## Résumé (3 lignes max)
build --check et validate_skills OK. Tests : 33 lancés, 28 pass, 5 fail, 0 skip. 4 échecs auth = dérive CLI 0.8.9 (appel `userinfo`), 1 échec runner = ÉCHEC D'ENVIRONNEMENT (TLS proxy).
Aucun secret réel (placeholders et jetons synthétiques seulement). Versions 0.9.8 cohérentes partout.
0 CRITIQUE, 2 MAJEUR (tests auth vs CLI 0.8 récent, CLI non épinglé en CI), 7 MINEUR, 8 INFO.

## Ce qui a été fait réellement
Lecture seule. Seul fichier écrit : ce rapport.

| # | Commande / lecture | Résultat |
|---|---|---|
| T1 | `python3 scripts/build.py --check` | sortie `Shared references are in sync`, code 0 |
| T2 | `python3 scripts/validate_skills.py` | sortie `Validated CLI skills: /home/user/3d-agent`, code 0 |
| T1+T2 | `python3 scripts/build.py --check && python3 scripts/validate_skills.py && echo BOTH_EXIT_0` | `BOTH_EXIT_0` affiché, donc les deux codes sont 0 |
| T3 | `node --test tests/*.test.mjs` | `# tests 33 / # pass 28 / # fail 5 / # skipped 0 / # cancelled 0`, durée 82459 ms |
| T3 | `node --test tests/<fichier>` fichier par fichier (4 lancements) | totaux ci-dessous |
| T3b | `npm view meshy-cli versions --json` (lecture du registre, gratuit) | registre joignable depuis l'environnement de la session (liste jusqu'à `0.8.9`, `1.0.0`, `1.1.1`) |
| T4 | Grep motifs secrets sur le dépôt + `git log -p --all` | voir T4 |
| T5 | Lecture des manifestes, CHANGELOG, SKILL.md, setup.md ; Grep des liens relatifs | voir T5 |
| T6 | Lecture `CLAUDE.md`, `reports/README.md`, frontmatter `.claude/agents/*.md` | voir T6 |
| T7 | Lecture `tests/*.mjs`, `.github/workflows/validate-skills.yml`, `scripts/*.py` | voir constats |
| Env | `node --version` → `v22.23.5` ; `python3 --version` → `Python 3.13.18` | pyyaml et jsonschema présents (validate_skills.py les importe l.7 et l.14 et a abouti) |

## Résultats

### T3 : totaux par fichier (sortie brute `node --test <fichier>`)

| Fichier | tests | pass | fail | skip | Classification |
|---|---|---|---|---|---|
| `tests/auth-contract.test.mjs` | 9 | 5 | 4 | 0 | 4 échecs **réels** : dérive de comportement du CLI testé (voir MAJ-1) |
| `tests/generation-recipes.test.mjs` | 15 | 15 | 0 | 0 | OK |
| `tests/printing-recipes.test.mjs` | 8 | 8 | 0 | 0 | OK |
| `tests/runner-contract.test.mjs` | 1 | 0 | 1 | 0 | **ÉCHEC D'ENVIRONNEMENT** (TLS du proxy, pas un bug du code) |
| **Total** (`node --test tests/*.test.mjs`) | 33 | 28 | 5 | 0 | cohérent avec la somme par fichier |

Échecs auth-contract (sortie brute abrégée) :
- `not ok 1 - an existing OAuth profile is reused…` (auth-contract.test.mjs:123) : `only balance checks occur; no additional authorization or refresh` ; actual contient en plus `path: '/openapi/oauth/userinfo'` avant chaque `/openapi/v1/balance`.
- `not ok 3 - expired OAuth refreshes once…` (auth-contract.test.mjs:192) : `one refresh and two reads; no new authorization flow` ; actual : `POST /openapi/v1/oauth/token`, `GET /openapi/oauth/userinfo`, `GET /openapi/v1/balance`, `GET /openapi/v1/balance`.
- `not ok 6 - device login publishes…` (auth-contract.test.mjs:343) : `no second authorization is started` ; actual `['GET /openapi/oauth/userinfo', 'GET /openapi/v1/balance']`.
- `not ok 9 - the documented China-site login…` (auth-contract.test.mjs:438) : `the loopback served only the device flow and the balance check`, `expected: true, actual: false` (la requête `/openapi/oauth/userinfo` n'est pas sous `/openapi/v1/`).

Échec runner-contract (sortie brute) :
```
not ok 1 - the pinned temporary package is the CLI, forwards flags and exit codes, and shares one session across directories
  duration_ms: 70324.985366
  location: '/home/user/3d-agent/tests/runner-contract.test.mjs:58:1'
  error: |-
    npm error code SELF_SIGNED_CERT_IN_CHAIN
    npm error errno SELF_SIGNED_CERT_IN_CHAIN
    npm error request to https://registry.npmjs.org/meshy-cli failed, reason: self-signed certificate in certificate chain
    1 !== 0
  stack: TestContext.<anonymous> (file:///home/user/3d-agent/tests/runner-contract.test.mjs:67:10)
```
Classification ÉCHEC D'ENVIRONNEMENT, justifiée : le test ne transmet au sous-processus npm que `PATH` et quelques variables Windows (runner-contract.test.mjs:35-42), donc ni la configuration proxy ni le CA du proxy du conteneur. Le même registre répond depuis la session (`npm view meshy-cli versions --json` a réussi). Le code du dépôt n'est pas en cause.

### MESHY_CLI_BIN
- `echo "$MESHY_CLI_BIN"` : **NON EXÉCUTÉ**, refusé par le système de permissions de la session (« A variable in this command can't be checked before it runs »). `printenv` et `node -p process.env…` ont aussi été refusés.
- Preuve indirecte qu'elle est définie et pointe vers un CLI 0.8.x qui fonctionne : 0 test ignoré alors que 28 tests sont conditionnés par `{ skip }` (Grep `^test\(.*\{ skip \}` : auth 9, generation 13, printing 6), et l'assertion de version `/^0\.8\.\d+$/` (auth-contract.test.mjs:80-82, generation-recipes.test.mjs:113-115, printing-recipes.test.mjs:109) passe.
- Hypothèse (non vérifiée) : elle pointe vers `/tmp/claude-0/s/782897151552/scratchpad/meshy-cli/node_modules/meshy-cli/dist/index.js` (fichier présent, `package.json` : `"version": "0.8.9"`). Ce CLI appelle bien `/openapi/oauth/userinfo` (`dist/internal/oauth.js:71`, fonction `fetchAccount`), exactement l'appel en trop observé.

### T4 : secrets
Motifs cherchés : `msy_[A-Za-z0-9_-]{6,}`, `sk-[A-Za-z0-9]{8,}`, `Bearer [A-Za-z0-9._-]{16,}`, `AKIA[0-9A-Z]{16}`, `ghp_…`, `xox[bp]-`, `-----BEGIN`, `MESHY_API_KEY`, `api[_-]?key`, `.env`.
- Arbre de travail : occurrences seulement dans `tests/` (jetons synthétiques : auth-contract.test.mjs:124, 195, 212, 217, 218, 431, 435 ; printing-recipes.test.mjs:93, 150 ; generation-recipes.test.mjs:95 ; runner-contract.test.mjs:93) et dans la doc (README.md:59-61, setup.md:225-238, CHANGELOG.md). Toutes classées **jeton synthétique de test** ou **doc**.
- Historique : `git log -p --all | grep -oE 'msy_[A-Za-z0-9_-]{6,}|sk-[A-Za-z0-9]{8,}' | sort | uniq -c` → 6 valeurs distinctes, toutes des placeholders ou jetons synthétiques (`msy_***` de type « YOUR_API_KEY », « PASTE_KEY_HERE », « dummy…test_mode », « synthetic… »). Aucun `sk-`. Aucun fichier `.env`, `.pem`, `credentials` ajouté dans l'historique (`git log --all --diff-filter=A --name-only` filtré : vide).
- Verdict : **aucun vrai secret trouvé**.

### T5 : versions et liens

| Élément | Valeur | Source |
|---|---|---|
| Plugin Claude | 0.9.8 | .claude-plugin/plugin.json:3 |
| Plugin Cursor | 0.9.8 | .cursor-plugin/plugin.json:4 |
| CHANGELOG (dernière entrée) | 0.9.8 (2026-11-18) | CHANGELOG.md:3 |
| README | « Current release: **0.9.8** » | README.md:5 |
| Validateur | `VERSION = "0.9.8"`, `MIN_CLI = "0.8.6"` | scripts/validate_skills.py:26, 28 |
| SKILL.md (×2) | CLI 0.8.x, 0.8.6 ou plus | skills/meshy-3d-generation/SKILL.md:5,10 ; skills/meshy-3d-printing/SKILL.md:5,10 |
| setup.md (×2) | `npm exec --yes --package=meshy-cli@0.8.6 -- meshy …` | skills/*/references/setup.md:53 |
| Test runner | épingle `meshy-cli@0.8.6` | tests/runner-contract.test.mjs:20 |
| Tests CLI | acceptent tout `0.8.x` | auth-contract.test.mjs:82 etc. |
| CI | installe `meshy-cli@0.8` (plage) ; commentaire cite `0.8.5` | .github/workflows/validate-skills.yml:40, 44 |
| Registre npm | plus haute 0.8.x = 0.8.9 ; 1.1.1 existe | `npm view meshy-cli versions --json` |

Liens relatifs Markdown : tous les liens des skills, README et rules pointent vers des fichiers existants (Grep `\]\([a-zA-Z.]…` + `ls`). Un seul lien cassé : reports/README.md:3 → `STATUS.md` (absent). CHANGELOG.md:469 cite `[reference.md](reference.md)` dans un passage historique entre backticks : pas un lien actif.

### T6 : cohérence studio / dépôt
- `CLAUDE.md` décrit correctement le contenu (skills, manifestes, scripts, tests, pas de moteur de jeu ni de maths) : vérifié par `ls` et Glob.
- `git status --porcelain` au début : `?? .claude/`, `?? CLAUDE.md`, `?? reports/` (fichiers du studio non versionnés).

## Constats triés par sévérité

### CRITIQUE
Aucun.

### MAJEUR
- **MAJ-1 : 4 tests auth-contract échouent contre un CLI 0.8.x récent.** tests/auth-contract.test.mjs:123, :192, :343, :438. Les tests acceptent n'importe quel 0.8.x (l.82) mais exigent une liste **exacte** de requêtes HTTP. Le CLI testé ajoute `GET /openapi/oauth/userinfo` (preuve : sortie des tests ci-dessus ; code CLI 0.8.9 `dist/internal/oauth.js:71`). Les docs disent à l'utilisateur d'installer « the newest 0.8.x » (setup.md:36, INSTALL.md:30) : la version recommandée fait échouer la suite. Ce n'est pas un défaut du produit (appel en lecture seule, même origine, pas d'endpoint payant). Il faut soit adapter les assertions (tolérer `userinfo`), soit borner la version testée. Décision pour `developpeur`.
- **MAJ-2 : CLI non épinglé en CI.** .github/workflows/validate-skills.yml:40 `npm install … meshy-cli@0.8` se résout aujourd'hui en 0.8.9 (registre). La CI reproduirait donc MAJ-1 et changerait de résultat à chaque publication 0.8.x. **Hypothèse** : CI GitHub non observée (pas d'accès aux runs).

### MINEUR
- **MIN-1 : commentaire CI périmé.** .github/workflows/validate-skills.yml:43-44 cite `meshy-cli@0.8.5` alors que le test et la doc épinglent 0.8.6 (tests/runner-contract.test.mjs:20, scripts/validate_skills.py:28).
- **MIN-2 : actions et dépendances Python non épinglées.** validate-skills.yml:21, 23, 29 (`@v4`/`@v5` par tag, pas par SHA) ; :28 `pip install pyyaml jsonschema` sans version. Les `permissions: contents: read` (l.13-14) et le déclencheur `pull_request` (pas `pull_request_target`) sont corrects.
- **MIN-3 : runner-contract ne peut pas passer derrière un proxy TLS.** tests/runner-contract.test.mjs:35-42 : la liste blanche d'environnement retire proxy et CA. Pas de `skip` possible (l.58), et un échec réseau coûte environ 70 s (`duration_ms: 70324`). Le choix est assumé (l.9-13), mais il rend la suite non reproductible dans le conteneur du studio.
- **MIN-4 : `STATUS.md` absent.** reports/README.md:3 renvoie à `STATUS.md` ; CLAUDE.md (Orchestration, étape 4) demande de le mettre à jour. Le fichier n'existe pas (`ls reports/STATUS.md` : « No such file or directory »).
- **MIN-5 : le « lecture seule » des agents n'est pas imposé techniquement.** `tools:` de auditeur.md:4, testeur-qa.md:4, directeur-technique.md:4, expert-mathematique.md:4 et designer-3d.md:4 incluent `Write` et `Bash` ; chef-projet.md:4 et game-designer.md:4 incluent `Write`. Aucun `.claude/settings.json` ne définit de règle deny (Glob `.claude/**/*` : uniquement `agents/`). `designer-3d` a `Bash` et peut lancer des commandes Meshy payantes : seul le prompt l'en empêche (designer-3d.md:13, 17). Recommandation : des règles de permission (deny `meshy` create, écriture limitée à `reports/`).
- **MIN-6 : sous-processus sans délai.** tests/auth-contract.test.mjs:420-427 (`local()` n'a pas de timer) : le test peut rester bloqué. Les timers des lignes auth-contract.test.mjs:69, printing-recipes.test.mjs:102 et :324 envoient `kill()` (SIGTERM) et non SIGKILL, contrairement à :55 et à generation-recipes.test.mjs:106.
- **MIN-7 : dépendance réseau non documentée de validate_skills.** scripts/validate_skills.py:132-143 télécharge les schémas Cursor depuis raw.githubusercontent.com (vérifiés par SHA-256, l.142, ce qui est bien), avec un cache dans le dossier temporaire du système. CLAUDE.md (« Commandes de vérification ») ne mentionne que pyyaml et jsonschema.

### INFO
- **INF-1** : aucun secret réel, ni dans l'arbre ni dans l'historique (T4).
- **INF-2** : version 0.9.8 cohérente entre les manifestes, le README, le CHANGELOG et le validateur (T5). La cohérence du CHANGELOG n'est pas vérifiée automatiquement : validate_skills.py:177-180 ne contrôle que le README et les manifestes.
- **INF-3** : sans `MESHY_CLI_BIN`, 28 des 33 tests seraient ignorés. Ce chiffre vient d'un comptage statique `{ skip }`, pas d'une exécution. runner-contract n'est pas conditionné et part toujours sur le réseau. La phrase de CLAUDE.md « la plupart des tests de contrat sont ignorés » est exacte.
- **INF-4** : les CLI 1.0.0 et 1.1.1 existent sur npm. Les skills ciblent 0.8 ; troubleshooting.md:16 traite le cas « 0.9 or newer ».
- **INF-5** : le cache npm du test runner est partagé et jamais nettoyé : `tmpdir()/meshy-skill-runner-npm-cache` (runner-contract.test.mjs:23).
- **INF-6** : `CLAUDE.md`, `.claude/` et `reports/` ne sont pas versionnés (git status initial).
- **INF-7** : expert-mathematique.md:14 place les scripts de calcul dans `reports/`, ce qui mélange code et rapports. Un dossier `math/` serait plus propre.
- **INF-8** : les tests auth vérifient que les jetons n'apparaissent ni sur stdout ni sur stderr et qu'ils sont stockés chiffrés (auth-contract.test.mjs:120-121, 181-183, 198-200). C'est une bonne pratique.

## Non fait / non vérifié
- `echo "$MESHY_CLI_BIN"` et la vérification directe du fichier : **NON EXÉCUTÉ**, refusé par les permissions. La définition est prouvée indirectement (0 skip, assertion de version passée) ; le chemin exact reste une hypothèse.
- `node <CLI> --version` direct : **NON EXÉCUTÉ**, refusé par les permissions.
- Comportement réel de la CI GitHub : **NON VÉRIFIÉ**, aucun accès aux runs. MAJ-2 reste une hypothèse.
- Contenu des caches `/tmp/meshy-3d-agent-cursor-schemas` et `/tmp/meshy-skill-runner-npm-cache` : **NON VÉRIFIÉ**, lecture hors dépôt bloquée.
- Suite lancée sans `MESHY_CLI_BIN` : **NON EXÉCUTÉ** (impossible de désactiver la variable avec les permissions accordées) ; le comptage est statique.
- `assets/logo.png` est hors périmètre ; validate_skills.py:157-161 l'a contrôlé (PNG carré d'au moins 512 px) sans erreur.

## État final du dépôt
`git status --porcelain` après écriture du rapport :
```
?? .claude/
?? CLAUDE.md
?? reports/
```
`reports/` était déjà non suivi ; ce rapport est le seul fichier ajouté dans `reports/audits/`. Aucun fichier suivi n'a été modifié.

## Recommandations et décisions attendues du client
1. **D2 (MAJ-1, MAJ-2)** : choisir entre (a) adapter les assertions auth à l'appel `userinfo` des CLI 0.8.7+ et (b) épingler une version exacte en CI et dans les tests. Mission `developpeur`, puis `testeur-qa`.
2. MIN-5 : ajouter des règles de permission Claude Code pour imposer le « lecture seule » et interdire les commandes Meshy payantes sans accord.
3. MIN-4 : créer `reports/STATUS.md` (session principale).
4. MIN-3 : décider si runner-contract peut être ignoré explicitement quand le registre est injoignable, ou s'il doit hériter du CA du proxy en environnement studio.
5. D1 : sans objet, pyyaml et jsonschema sont déjà présents.
