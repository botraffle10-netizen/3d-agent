# Audit : correctif des tests d'authentification (userinfo, Meshy CLI 0.8.9)

- **Agent** : auditeur
- **Date** : 2026-12-17
- **Mission** : contrôle du correctif de `tests/auth-contract.test.mjs` (rapports : `reports/2026-12-17-developpeur-tests-auth-userinfo.md`, `reports/qa/2026-12-17-testeur-qa-tests-auth-userinfo.md`)
- **Statut** : ✅ VALIDÉ (0 critique, 0 majeur, 2 mineurs, 4 infos)

## Résumé (3 lignes max)
Le contrat n'est pas affaibli. Userinfo est toléré seulement en GET, avec le même Bearer et un nombre d'appels plafonné. Les listes exactes de balance et de refresh restent exigées.
Contre-vérification : auth 9/9 réussis avec le CLI 0.8.9 (exit 0), 9/9 ignorés sans CLI. Le contrôle négatif (mauvais Bearer) donne 4 échecs, et le cas sans userinfo 9/9 réussis.
Un seul fichier est modifié, les 9 tests sont conservés (mêmes titres) et le nombre d'assertions passe de 91 à 96.

## Ce qui a été fait réellement
Lecture seule. J'ai seulement écrit ce rapport.
- `git status --short`, `git diff --stat`, `git diff tests/auth-contract.test.mjs`.
- Comptage des tests : `git show HEAD:tests/auth-contract.test.mjs | grep -c "^test("` comparé au fichier de travail, puis comparaison des titres avec `diff`.
- Comptage des `assert.` avant et après la modification.
- Lecture de `dist/internal/oauth.js:63-87` du CLI 0.8.9 (`fetchAccount`).
- Lancement de `MESHY_CLI_BIN=… node --test tests/auth-contract.test.mjs` avec le CLI réel, sans CLI, puis avec les deux copies modifiées du développeur (`cli-nouserinfo`, `cli-badbearer`). J'ai d'abord vérifié leur diff avec l'original.

## Résultats

| Commande | Résultat réel | Comparaison |
|---|---|---|
| `MESHY_CLI_BIN=<scratchpad>/meshy-cli/node_modules/meshy-cli/dist/index.js node --test tests/auth-contract.test.mjs` (Node v22.23.5, CLI `0.8.9`) | tests 9, pass 9, fail 0, skipped 0, EXIT=0 | Conforme à QA (2) : les tests 1 à 9 sont `ok` |
| La même commande sans `MESHY_CLI_BIN` | tests 9, pass 0, skipped 9 | Cohérent avec QA (3) : les 4 tests sans CLI réussis par QA (11, 12, 25, 29) sont dans d'autres fichiers |
| CLI `cli-nouserinfo` (diff : `fetchAccount` renvoie `return null` immédiatement) | pass 9, fail 0 | Conforme au rapport développeur (4) |
| CLI `cli-badbearer` (diff : `Bearer other-token`) | not ok 1, 3, 6, 9, avec le message `userinfo reuses the same session bearer`. Pass 5, fail 4 | Conforme au rapport développeur (5) |
| `git status --short` | `M tests/auth-contract.test.mjs`, avec les 2 rapports non suivis | Un seul fichier de code est modifié |
| Nombre de `test(` avant et après | 9 / 9, titres identiques (`diff` vide) | Aucun test supprimé |
| Nombre de `assert.` avant et après | 91 / 96 | Le contrat est renforcé, pas allégé |

Je n'ai pas relancé la suite de 32 tests (génération et impression). Ces fichiers ne sont pas modifiés par le diff.

## Constats

### CRITIQUE
Aucun.

### MAJEUR
Aucun.

### MINEUR
- **MIN-1 : le plafond userinfo porte sur tout le test, pas sur chaque exécution du CLI.** Le commentaire dit « at most once per CLI run » (`tests/auth-contract.test.mjs:98-101`). Pourtant `assertUserinfoOnly` compte les appels sur tout le test (`maxCalls: 2` pour 2 exécutions, l.137, l.207 et l.363). Un CLI qui ferait 2 appels userinfo dans une exécution et 0 dans l'autre passerait quand même. Le risque reste faible : l'appel est en lecture seule, avec le même Bearer, et le total est borné. Correctif possible : remettre le tableau à zéro à chaque exécution, ou corriger le commentaire.
- **MIN-2 : la tolérance de l'absence d'appel n'a pas été testée avec un vrai CLI antérieur.** Elle n'a été testée qu'avec une copie modifiée du 0.8.9 (`cli-nouserinfo`, résultat 9/9 que j'ai reproduit). La phrase du commentaire « Older 0.8.x releases do not » (l.99) n'est pas vérifiée dans ce dépôt. C'est une hypothèse, pas un constat.

### INFO
- **INF-1 : il n'y a pas de faux positif sur l'autorisation.** Les appels userinfo sont filtrés sur une égalité exacte du chemin (`req.url === USERINFO`). Tout autre chemin, ou userinfo avec des paramètres en plus, reste dans les listes exactes et fait échouer le test. Une requête POST vers userinfo est filtrée, puis rejetée par `assert.equal(call.method, 'GET')`. Le refresh reste exigé exactement une fois (`refreshBodies` n'a pas changé, et `POST /openapi/v1/oauth/token` figure dans la liste exacte). Deux nouvelles assertions exigent `device_authorization` exactement une fois (l.362 et l.461).
- **INF-2 : le contrat est renforcé dans le test 1.** La méthode HTTP est maintenant enregistrée et vérifiée (`method: 'GET'` sur les appels de balance, l.117 et l.139). Avant, elle ne l'était pas.
- **INF-3 : le comportement du CLI est confirmé.** `fetchAccount` (`dist/internal/oauth.js:69-86`) envoie un GET (méthode par défaut de `fetch`) avec `Bearer ${accessToken}` et renvoie `null` en cas d'erreur. Ne pas fournir de route userinfo dans les fixtures est donc correct.
- **INF-4 : il reste des écarts de rangement et d'environnement.** Le rapport développeur est rangé à la racine de `reports/` et non dans un sous-dossier, ce qui reste conforme à `reports/README.md` (aucun dossier développeur n'est défini). `runner-contract.test.mjs` reste ⏸ NON EXÉCUTÉ (proxy TLS, déjà signalé par QA). Aucun crédit Meshy n'a été dépensé : le serveur est local sur 127.0.0.1.

## Non fait / non vérifié
- Je n'ai pas relancé la suite de 32 tests ni `runner-contract`.
- Je n'ai pas testé avec un vrai CLI 0.8.x antérieur à userinfo, car aucun n'est installé.

## Recommandations et décisions attendues du client
- Le correctif peut passer à la validation du `directeur-technique`.
- MIN-1 n'est pas bloquant. Le corriger est facultatif, après décision.
- Le commit et le push nécessitent l'accord du client.
