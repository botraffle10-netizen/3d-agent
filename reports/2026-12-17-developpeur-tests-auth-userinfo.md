# Tests auth : tolérer l'appel userinfo du CLI Meshy 0.8.9

- **Agent** : developpeur
- **Date** : 2026-12-17
- **Mission** : décision client « Adapter les tests » (MAJ-1 de `reports/audits/2026-12-16-auditeur-audit-initial.md`)
- **Statut** : ✅ VALIDÉ (côté développeur ; à confirmer par testeur-qa puis auditeur)

## Résumé (3 lignes max)
Seul `tests/auth-contract.test.mjs` est modifié (+30/-6). L'appel `GET /openapi/oauth/userinfo` est accepté qu'il soit présent ou absent, mais uniquement en GET, avec le même Bearer et un nombre d'appels plafonné.
Avec le CLI 0.8.9 : 32/32 tests passent. Sans userinfo : 9/9 passent. Avec un mauvais Bearer : 4/9 échouent, comme attendu.

## Ce qui a été fait réellement
- Lu `tests/auth-contract.test.mjs` et le CLI 0.8.9 `dist/internal/oauth.js:63-87` (`fetchAccount`). Si l'appel userinfo échoue (404, JSON inattendu), le CLI renvoie `null` et continue. Les fixtures n'avaient donc pas besoin d'une route userinfo et **n'ont pas été changées** pour cette route.
- Ajout de la constante `USERINFO` et de la fonction `assertUserinfoOnly(calls, { bearer, maxCalls })`. Elle exige que chaque appel soit un `GET`, avec le Bearer attendu, et que le nombre d'appels soit `<= maxCalls` (un appel au plus par exécution du CLI).
- Test 1 (profil réutilisé, ancienne l.123) : la méthode HTTP est maintenant enregistrée. Liste exacte hors userinfo = 2 × `GET /openapi/v1/balance` avec `Bearer synthetic-access-token`. Userinfo : 2 appels maximum, même Bearer.
- Test 3 (refresh, ancienne l.192) : liste exacte hors userinfo = 1 `POST /oauth/token` + 2 balance avec le jeton renouvelé. Userinfo : 2 appels maximum, avec `Bearer synthetic-rotated-access`. L'assertion `refreshBodies` (un seul refresh) n'a pas changé.
- Test 6 (device login, ancienne l.343) : après la connexion, liste exacte hors userinfo = `['GET /openapi/v1/balance']`. Ajouts : une seule `device_authorization` au total, et userinfo avec `Bearer synthetic-device-access` (2 appels maximum).
- Test 9 (Chine, ancienne l.438) : chaque requête est soit sous `/openapi/v1/`, soit `GET /openapi/oauth/userinfo`. Ajouts : une seule `device_authorization`, et userinfo avec `Bearer synthetic-cn-access` (1 appel maximum).
- Aucun test supprimé. Aucun autre fichier de code modifié. Pas de commit, pas de push.

## Résultats (sorties réelles)
1. `MESHY_CLI_BIN=/tmp/claude-0/s/782897151552/scratchpad/meshy-cli/node_modules/meshy-cli/dist/index.js node --test tests/auth-contract.test.mjs tests/generation-recipes.test.mjs tests/printing-recipes.test.mjs`
   → `# tests 32 / # pass 32 / # fail 0 / # skipped 0`. Les tests 1, 3, 6 et 9 sont `ok`.
2. `python3 scripts/validate_skills.py` → `Validated CLI skills: /home/user/3d-agent`
3. `python3 scripts/build.py --check` → `Shared references are in sync`
4. Cas « CLI sans userinfo » : copie du CLI dans le scratchpad (`cli-nouserinfo`) où `fetchAccount` renvoie `null` immédiatement. `node --test tests/auth-contract.test.mjs` → `# tests 9 / # pass 9 / # fail 0 / # skipped 0`.
5. Contrôle négatif : copie du CLI (`cli-badbearer`) où userinfo envoie `Bearer other-token`. Résultat : `not ok` 1, 3, 6 et 9, avec le message `userinfo reuses the same session bearer` (`# pass 5 / # fail 4`). Le contrat sur le jeton est donc bien vérifié.

## Non fait / non vérifié
- `tests/runner-contract.test.mjs` est ⏸ NON EXÉCUTÉ, sur consigne (échec d'environnement connu : certificat du proxy).
- Aucun vrai CLI 0.8.x sans userinfo n'a été testé. Ce cas a été simulé par une copie modifiée du CLI 0.8.9.
- Les plafonds `maxCalls` (1 appel userinfo au plus par exécution du CLI) viennent du comportement observé dans le 0.8.9. Une future version qui appellerait userinfo plusieurs fois par commande ferait échouer ces tests, ce qui est voulu.

## Recommandations et décisions attendues du client
- Faire passer le changement par testeur-qa puis auditeur avant tout commit.
- Les copies de CLI modifiées (`/tmp/claude-0/s/782897151552/scratchpad/cli-nouserinfo` et `/tmp/claude-0/s/782897151552/scratchpad/cli-badbearer`) restent dans le scratchpad, hors du dépôt, et peuvent servir à refaire la vérification.
