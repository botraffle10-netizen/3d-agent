# Audit CI et scripts : épinglage, permissions, échec runner-contract derrière proxy TLS

- **Agent** : ingenieur-devops
- **Date** : 2026-12-18
- **Mission** : vague 1, ordre de la session principale du 2026-12-18 (pas de fichier dans `reports/missions/`)
- **Statut** : ⚠️ RÉSERVES

## Résumé (3 lignes max)
Le workflow unique a des permissions minimales correctes, mais rien n'est épinglé : actions par tag, pip sans version, `meshy-cli@0.8` en plage. C'est cette plage qui a fait entrer la dérive 0.8.9.
Cause de l'échec runner-contract : la liste blanche d'environnement du test (runner-contract.test.mjs:35-42) retire à npm le proxy et le CA, et `HOME` est redirigé. npm ne fait donc pas confiance au CA du proxy.
Reproduction locale ⏸ NON EXÉCUTÉE (Bash refusé). 11 constats, chacun avec un diff proposé. Aucun fichier du dépôt n'a été modifié.

## Ce qui a été fait réellement
- Lus : `CLAUDE.md`, `.github/workflows/validate-skills.yml` (seul workflow présent, via `ls -la .github/workflows`), `scripts/build.py`, `scripts/validate_skills.py`, `tests/runner-contract.test.mjs`, `reports/TEMPLATE.md`, `reports/STATUS.md`, `reports/audits/2026-12-16-auditeur-audit-initial.md` (l.44-63), `/root/.ccr/README.md`, plus l'extrait `npm exec` de `skills/meshy-3d-generation/references/setup.md`.
- Recherchés (Glob) : `package.json`, `package-lock.json`, `.nvmrc`, `.node-version`, `requirements*.txt`, `pyproject.toml`, `.npmrc`, `.github/dependabot.yml`. Résultat : **aucun fichier trouvé**.
- Commandes Bash : seule la première a abouti (`ls`, `cat -n` des fichiers ci-dessus, `git log`, `git status`). Toutes les suivantes ont été **refusées par le système de permissions** : `printenv | grep …` (variables proxy/CA), `node --version; npm --version; python3 --version`, `npm config get cafile`.
- Fichier écrit : ce rapport, rien d'autre.

## Résultats

### Analyse de l'échec runner-contract (proxy TLS)

Sortie brute (relevée par l'auditeur le 2026-12-16, `reports/audits/2026-12-16-auditeur-audit-initial.md:48-59`, **pas relancée par moi**) :
```
npm error code SELF_SIGNED_CERT_IN_CHAIN
npm error request to https://registry.npmjs.org/meshy-cli failed, reason: self-signed certificate in certificate chain
duration_ms: 70324.985366
```

Cause probable, lue dans le code :
1. **Liste blanche d'environnement** (`tests/runner-contract.test.mjs:35-36`). Le sous-processus `npm` (l.46, `spawn(npm, args, { env, … })`) ne reçoit que `PATH`, `SystemRoot`, `SYSTEMROOT`, `WINDIR` et `PATHEXT`. Il perd donc `NODE_EXTRA_CA_CERTS`, `SSL_CERT_FILE`, `npm_config_cafile` / `NPM_CONFIG_CAFILE`, `HTTPS_PROXY` / `https_proxy` et `NO_PROXY`. Or `/root/.ccr/README.md:5-7` dit que les outils trouvent le CA du proxy par ces « variables d'environnement CA standard ».
2. **`HOME` redirigé** (l.37-38, `HOME: home, USERPROFILE: home`). Si le conteneur déclare `cafile` ou `https-proxy` dans `~/.npmrc`, npm ne lit plus ce fichier. Seul le npmrc global (`$PREFIX/etc/npmrc`) reste lu. Je n'ai pas pu vérifier où le conteneur déclare sa configuration : `npm config get cafile` a été refusé.
3. Résultat : la connexion TLS vers `registry.npmjs.org` est ré-terminée par le proxy, qui présente son propre certificat, et Node ne connaît pas ce CA. D'où `SELF_SIGNED_CERT_IN_CHAIN`. Les 70 s viennent des tentatives répétées de npm (`fetch-retries`) avant l'abandon. Ce point est déduit, pas mesuré.
4. Ce n'est **pas un bug du code des skills** : c'est le harnais de test qui ne fait pas suivre la configuration réseau de l'hôte. Le choix d'isoler l'environnement est voulu (l.9-13) pour la config du CLI et les identifiants. Le proxy et le CA relèvent du transport, pas de cette config : les faire suivre ne casse pas cette isolation.
5. **Sur GitHub Actions (runner hébergé, sans proxy TLS)**, la cause ne s'applique pas et le test devrait passer. Je n'ai **pas vérifié** le dernier run CI : `gh run list` n'a pas été lancé, Bash était refusé. La réserve de `STATUS.md:7` (« à vérifier par la CI ») reste ouverte.

Point d'attention pour le correctif : le CLI parle au serveur loopback en `http://127.0.0.1` (l.31, l.40). Si l'on fait suivre le proxy, il faut aussi imposer `NO_PROXY=127.0.0.1,localhost`. Il ne faut **pas** faire suivre `HTTP_PROXY` : le proxy du studio ne le gère pas (README.md:48-52, erreur 405), et un client qui l'appliquerait au loopback casserait le test.

### Constats

| # | Gravité | Constat | Preuve |
|---|---|---|---|
| C1 | **Haute** | runner-contract ne peut pas passer derrière un proxy TLS : proxy et CA ne sont pas transmis à npm | tests/runner-contract.test.mjs:35-38, 46 |
| C2 | **Haute** | CLI installé par plage `meshy-cli@0.8`, sans verrou : chaque run prend le dernier 0.8.x (cause de la dérive 0.8.9 du 2026-12-16). Les dépendances transitives ne sont pas verrouillées non plus | validate-skills.yml:40 ; aucun lockfile (Glob) |
| C3 | Moyenne | Actions épinglées par tag mobile, pas par SHA | validate-skills.yml:20, 22, 29 |
| C4 | Moyenne | `pip install pyyaml jsonschema` sans version ni empreinte | validate-skills.yml:27 ; aucun requirements (Glob) |
| C5 | Basse | `runs-on: ubuntu-latest` : l'image change sans prévenir | validate-skills.yml:18 |
| C6 | Basse | Pas de `timeout-minutes` : le plafond par défaut d'un job est de 360 min. Chaque `npm exec` du test peut durer jusqu'à 180 s, et il y en a 4 | validate-skills.yml:17-18 ; runner-contract.test.mjs:48 |
| C7 | Basse | `actions/checkout` garde le jeton dans `.git/config` (`persist-credentials` vaut true par défaut), alors qu'aucune étape n'en a besoin | validate-skills.yml:20 |
| C8 | Basse | `cancel-in-progress: true` annule aussi les runs de `main` quand deux pushs se suivent : un commit de `main` peut rester sans résultat | validate-skills.yml:9-11 |
| C9 | Basse | Aucun cache : pip, npm (`$RUNNER_TEMP`), schémas Cursor téléchargés à chaque run depuis raw.githubusercontent.com (vérifiés par empreinte, c'est bien) | validate-skills.yml ; validate_skills.py:134-142 |
| C10 | Info | Commentaire périmé : il cite `meshy-cli@0.8.5`, alors que le test et la doc épinglent 0.8.6 (déjà signalé en MIN-1 de l'audit initial, pas encore corrigé) | validate-skills.yml:43-44 ; runner-contract.test.mjs:20 ; validate_skills.py:28 |
| C11 | Info | Pas de Dependabot pour les actions, ni de job planifié pour détecter la dérive amont. La version du CLI est dupliquée à 4 endroits | validate_skills.py:28 ; runner-contract.test.mjs:20 ; setup.md:53 ; validate-skills.yml:40 |

Points conformes : `permissions: contents: read` au niveau du workflow (l.13-14) ; déclencheurs `pull_request`, `push` sur `main` et `workflow_dispatch` (l.3-7), sans `pull_request_target` ; aucun secret utilisé ; schémas Cursor épinglés par commit et contrôlés par SHA-256 (validate_skills.py:20-24, 142) ; `build.py` n'utilise que la bibliothèque standard.

### Diffs proposés (NON APPLIQUÉS)

**C1 : faire suivre la configuration réseau à npm, sans toucher à l'isolation du CLI.** Le fichier appartient à `developpeur` ; l'avis d'`architecte-logiciel` est requis, puisque l'intention d'isolation est documentée l.9-13.
```diff
--- a/tests/runner-contract.test.mjs
+++ b/tests/runner-contract.test.mjs
@@ -33,8 +33,17 @@ async function harness(t, handler) {
   await Promise.all([home, config, generation, printing, NPM_CACHE].map(dir => mkdir(dir, { recursive: true })));
   const env = {};
   for (const key of ['PATH', 'SystemRoot', 'SYSTEMROOT', 'WINDIR', 'PATHEXT']) if (process.env[key]) env[key] = process.env[key];
+  // Host transport only (egress proxy and its CA), never CLI config or credentials: lets the one
+  // registry fetch work behind a TLS-intercepting proxy. HTTP_PROXY is deliberately not forwarded
+  // so the CLI's plain-http loopback calls can never be proxied.
+  for (const key of ['HTTPS_PROXY', 'https_proxy', 'NODE_EXTRA_CA_CERTS', 'SSL_CERT_FILE',
+    'npm_config_cafile', 'NPM_CONFIG_CAFILE', 'npm_config_https_proxy', 'NPM_CONFIG_HTTPS_PROXY',
+    'npm_config_registry', 'NPM_CONFIG_REGISTRY']) if (process.env[key]) env[key] = process.env[key];
+  const noProxy = [process.env.NO_PROXY || process.env.no_proxy, '127.0.0.1', 'localhost'].filter(Boolean).join(',');
   Object.assign(env, {
+    NO_PROXY: noProxy, no_proxy: noProxy,
     HOME: home, USERPROFILE: home, npm_config_cache: NPM_CACHE, npm_config_update_notifier: 'false',
```
Vérification locale proposée après application (⏸ NON EXÉCUTÉE ici) :
```bash
NODE_EXTRA_CA_CERTS=/root/.ccr/ca-bundle.crt npm_config_cafile=/root/.ccr/ca-bundle.crt \
  node --test tests/runner-contract.test.mjs
```
La vérification TLS reste active : on ajoute un CA de confiance, on ne désactive rien.

**C2 : CLI à version exacte.** La version cible est une décision du DG, à prendre avec `developpeur` : 0.8.9 est celle que les tests d'auth tolèrent depuis le correctif du 2026-12-17. La détection de dérive passe dans un job planifié séparé, voir C11.
```diff
--- a/.github/workflows/validate-skills.yml
+++ b/.github/workflows/validate-skills.yml
@@ -38,9 +38,12 @@
       - name: Install supported CLI into isolated prefix
+        env:
+          # Exact version for reproducible runs; bump deliberately. Upstream drift is caught by the scheduled job.
+          MESHY_CLI_VERSION: "0.8.9"
         run: |
-          npm install --prefix "$RUNNER_TEMP/meshy-cli" meshy-cli@0.8 --no-audit --no-fund
+          npm install --prefix "$RUNNER_TEMP/meshy-cli" "meshy-cli@${MESHY_CLI_VERSION}" --save-exact --no-audit --no-fund
           echo "MESHY_CLI_BIN=$RUNNER_TEMP/meshy-cli/node_modules/meshy-cli/dist/index.js" >> "$GITHUB_ENV"
```
Pour verrouiller aussi les dépendances transitives : commiter un `ci/meshy-cli/package.json` et son `package-lock.json`, puis utiliser `npm ci --prefix ci/meshy-cli`. Ce sont deux nouveaux fichiers : décision attendue.

**C3, C5, C6, C7, C8 : durcissement du workflow.** Les SHA ne sont **pas** renseignés : je n'ai pas pu les résoudre (Bash refusé), et je n'en invente pas. Pour les obtenir : `gh api repos/actions/checkout/git/ref/tags/v4.2.2 --jq .object.sha`, en déréférençant le tag s'il est annoté.
```diff
--- a/.github/workflows/validate-skills.yml
+++ b/.github/workflows/validate-skills.yml
@@ -8,7 +8,8 @@
 concurrency:
   group: ${{ github.workflow }}-${{ github.ref }}
-  cancel-in-progress: true
+  # Cancel superseded PR runs only; every commit on main keeps its result.
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
@@ -16,15 +17,18 @@
 jobs:
   validate:
-    runs-on: ubuntu-latest
+    runs-on: ubuntu-24.04
+    timeout-minutes: 20
     steps:
-      - uses: actions/checkout@v4
+      - uses: actions/checkout@<SHA40> # v4.x.y
+        with:
+          persist-credentials: false
 
-      - uses: actions/setup-python@v5
+      - uses: actions/setup-python@<SHA40> # v5.x.y
         with:
           python-version: "3.12"
+          cache: pip
+          cache-dependency-path: ci/requirements.txt
@@
-      - uses: actions/setup-node@v4
+      - uses: actions/setup-node@<SHA40> # v4.x.y
         with:
           node-version: "22.12"
```

**C4 : dépendances Python épinglées.** Nouveau fichier `ci/requirements.txt`. Les versions ci-dessous sont des exemples **à confirmer** par `pip index versions pyyaml` et `pip index versions jsonschema` (non lancés). Option plus stricte : `pip-compile --generate-hashes`, puis `--require-hashes`, qui verrouille aussi `attrs`, `referencing`, `rpds-py`, etc.
```diff
--- /dev/null
+++ b/ci/requirements.txt
@@ -0,0 +1,2 @@
+pyyaml==6.0.2
+jsonschema==4.23.0
--- a/.github/workflows/validate-skills.yml
+++ b/.github/workflows/validate-skills.yml
@@
       - name: Install validator dependencies
-        run: pip install pyyaml jsonschema
+        run: python -m pip install -r ci/requirements.txt
```

**C9 : cache des schémas Cursor** (facultatif ; la clé suit le commit épinglé dans validate_skills.py:20).
```diff
+      - uses: actions/cache@<SHA40> # v4.x.y
+        with:
+          path: ${{ runner.temp }}/cursor-schemas
+          key: cursor-schemas-5229aad76c37451561c5b81a9b5072ae1c549a5b
       - name: Validate skills and shared references
+        env:
+          CURSOR_SCHEMA_CACHE: ${{ runner.temp }}/cursor-schemas
         run: |
```

**C10 : commentaire.**
```diff
-      # documented `npm exec --package=meshy-cli@0.8.5` entry point, so it reaches the npm
+      # documented `npm exec --package=meshy-cli@0.8.6` entry point, so it reaches the npm
```

**C11 : Dependabot pour les actions** (nouveau fichier ; il ouvrira des PR, sans jamais fusionner).
```diff
--- /dev/null
+++ b/.github/dependabot.yml
@@ -0,0 +1,6 @@
+version: 2
+updates:
+  - package-ecosystem: github-actions
+    directory: /
+    schedule:
+      interval: weekly
```
Complément proposé : un `schedule:` hebdomadaire qui installe `meshy-cli@0.8` (la plage) pour détecter la dérive amont, séparé du job de PR qui reste épinglé.

### Comment lancer chaque vérification en local
```bash
python3 scripts/build.py --check
python3 -m pip install -r ci/requirements.txt   # après C4 ; sinon : pip install pyyaml jsonschema
python3 scripts/validate_skills.py               # télécharge les schémas Cursor via le proxy (urllib lit HTTPS_PROXY)
npm install --prefix /tmp/meshy-cli meshy-cli@0.8.9 --no-audit --no-fund
MESHY_CLI_BIN=/tmp/meshy-cli/node_modules/meshy-cli/dist/index.js node --test tests/*.test.mjs
```
Derrière le proxy du studio, runner-contract ne passera qu'une fois C1 appliqué, avec `NODE_EXTRA_CA_CERTS=/root/.ccr/ca-bundle.crt` exporté.

## Non fait / non vérifié
- **Reproduction locale de runner-contract : ⏸ NON EXÉCUTÉE.** Raison : toutes mes commandes Bash après la première ont été refusées par le système de permissions de la session. La seule sortie brute disponible est celle de l'auditeur du 2026-12-16 (citée plus haut).
- Valeurs réelles de `HTTPS_PROXY`, `NODE_EXTRA_CA_CERTS`, `npm config get cafile` et contenu de `~/.npmrc` : NON VÉRIFIÉS (commandes refusées). On ne sait donc pas si le CA est fourni par variable d'environnement ou par `~/.npmrc` ; la cause 1 et la cause 2 restent toutes deux possibles, et le diff C1 ne couvre que la première. Si le CA vient de `~/.npmrc`, il faudra aussi `npm_config_cafile`, déjà inclus dans le diff, mais exporté explicitement.
- Versions locales de Node, npm et Python : NON VÉRIFIÉES (commande refusée).
- Statut des runs GitHub Actions (`gh run list`) : NON VÉRIFIÉ.
- SHA des actions et dernières versions de pyyaml/jsonschema : NON RÉSOLUS, d'où les espaces réservés `<SHA40>` et les versions « à confirmer ».
- Aucun diff n'a été appliqué ni testé : tout le volet CI est NON EXÉCUTÉ.

## Recommandations et décisions attendues du client
1. **C1** (à faire en premier) : accepter que le test transmette le proxy et le CA de l'hôte à npm. La vérification TLS reste active, et cela débloque runner-contract dans le conteneur du studio. À faire valider par `architecte-logiciel`, puis implémenter par `developpeur`.
2. **C2** : choisir la version exacte du CLI pour la CI (proposition : 0.8.9) et dire si un lockfile `ci/meshy-cli/` peut être ajouté.
3. **C3/C4/C11** : accord pour créer `ci/requirements.txt` et `.github/dependabot.yml`, et pour épingler les actions par SHA (résolution à faire avec `gh`).
4. Ensuite : passage par `testeur-qa`, puis `expert-securite` (épinglage, `persist-credentials`), puis `auditeur`. Rien n'est poussé sur `main` sans accord.
