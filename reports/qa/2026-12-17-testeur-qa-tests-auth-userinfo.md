# QA : tests d'authentification adaptés à l'appel userinfo (Meshy CLI 0.8.9)

- **Agent** : testeur-qa
- **Date** : 2026-12-17
- **Mission** : correction de `tests/auth-contract.test.mjs` (rapport développeur : `reports/2026-12-17-developpeur-tests-auth-userinfo.md`)
- **Statut** : ✅ VALIDÉ (avec une réserve d'environnement sur `runner-contract`, sans lien avec la modification)

## Résumé (3 lignes max)
Avec le CLI 0.8.9 réel : 32 réussis / 0 échec (auth + génération + impression). Sans CLI : 4 réussis / 28 ignorés.
Non-régression : la version d'origine (HEAD) échoue sur les 4 mêmes tests, et les 4 échecs viennent de l'appel userinfo.
`runner-contract` échoue (SELF_SIGNED_CERT_IN_CHAIN, npm) : c'est un échec d'environnement, pas un échec du code.

## Ce qui a été fait réellement
Environnement : Node v22.23.5, `node <MESHY_CLI_BIN> --version` → `0.8.9`.
`MESHY_CLI_BIN=/tmp/claude-0/s/782897151552/scratchpad/meshy-cli/node_modules/meshy-cli/dist/index.js` (noté `$B` ci-dessous).
Aucun fichier du dépôt n'a été modifié. `git status --short` avant et après : seuls `M tests/auth-contract.test.mjs` et `?? reports/2026-12-17-developpeur-tests-auth-userinfo.md` (laissés par le développeur), plus ce rapport.
J'ai lu `git diff` (30 lignes ajoutées, 6 supprimées, un seul fichier).

## Résultats

| # | Commande | Code de sortie | Réussis | Échecs | Ignorés |
|---|---|---|---|---|---|
| 1a | `python3 scripts/build.py --check` | 0 | `Shared references are in sync` | – | – |
| 1b | `python3 scripts/validate_skills.py` | 0 | `Validated CLI skills: /home/user/3d-agent` | – | – |
| 2 | `MESHY_CLI_BIN=$B node --test tests/auth-contract.test.mjs tests/generation-recipes.test.mjs tests/printing-recipes.test.mjs` | 0 | 32 | 0 | 0 |
| 3 | La même commande sans `MESHY_CLI_BIN` | 0 | 4 | 0 | **28** |
| 4 | `node --test tests/runner-contract.test.mjs` | 1 | 0 | 1 | 0 |
| 5a | Version d'origine (HEAD) lancée depuis le scratchpad, `MESHY_CLI_BIN=$B` | 1 | 5 | 4 | 0 |
| 5b | Version d'origine dans une copie de l'arborescence (scratchpad, lien vers `skills/`) | 1 | 5 | 4 | 0 |

Détails :
- **(2)** Les 9 tests d'authentification sont en `ok` (numéros 1 à 9), ainsi que les tests 10 à 32. Durée : 18,3 s.
- **(3)** Seuls les tests qui n'utilisent pas le CLI réussissent : 11, 12, 25, 29. Les 28 autres sont ignorés : `Set MESHY_CLI_BIN…`.
- **(4)** Le test « the pinned temporary package is the CLI… » échoue avec `npm error code SELF_SIGNED_CERT_IN_CHAIN`. Cause : le proxy TLS de l'environnement. C'est un échec d'environnement. Le test n'a pas pu exercer le code.
- **(5a)** Les tests 1, 3, 6 et 9 échouent. Pour les tests 1, 3 et 6, le diff montre un `path: '/openapi/oauth/userinfo'` en trop. Le test 9 échoue autrement : `ENOENT … /tmp/claude-0/s/782897151552/skills/meshy-3d-generation/references/setup.md`. Il lit `../skills` relativement à son propre fichier, donc l'échec vient de l'emplacement du fichier et non de userinfo.
- **(5b)** Pour lever le doute sur le test 9, j'ai placé la copie dans `/tmp/claude-0/s/782897151552/scratchpad/orig/tests/`, avec un lien symbolique `orig/skills` vers `skills/` du dépôt (lecture seule). Les mêmes tests 1, 3, 6 et 9 échouent, et il n'y a plus aucun ENOENT. Le test 9 échoue maintenant sur `auth-contract.test.mjs:438` : `the loopback served only the device flow and the balance check`, à cause de `GET /openapi/oauth/userinfo`.
  → **Les 4 échecs d'origine sont bien causés par userinfo, et le correctif les fait tous passer.**

Lecture du diff : l'appel userinfo est accepté seulement en GET, avec le jeton (bearer) de la session, au plus 1 ou 2 fois selon le test. Les autres assertions restent strictes : nombre de flux device égal à 1, une seule demande de rafraîchissement (refresh), uniquement des appels de solde. La tolérance est donc bornée et ne masque pas un second flux d'autorisation.

## Non fait / non vérifié
- `runner-contract.test.mjs` : ⏸ **NON EXÉCUTÉ en pratique**. Le test a été lancé mais s'est arrêté au `npm install` (certificat), donc le code n'a pas été testé.
- Je n'ai pas testé si le correctif fonctionne avec une version 0.8.x antérieure, sans userinfo. Seule la 0.8.9 est installée. Les assertions acceptent l'absence d'appel (`calls.length <= maxCalls`, sans minimum), mais ce cas n'a pas été exécuté.
- Aucun appel réseau réel à Meshy, aucun crédit dépensé : les tests utilisent un serveur local sur 127.0.0.1.

## Recommandations et décisions attendues du client
- Faire passer à l'`auditeur` le contrôle du diff, puis la validation au `directeur-technique`.
- Pour la CI : relancer `runner-contract` dans un environnement sans proxy TLS, ou avec `NODE_EXTRA_CA_CERTS` / un `cafile` npm configuré.
- Test manquant suggéré : faire tourner les contrats d'authentification sur une version 0.8.x antérieure à userinfo, pour confirmer que l'absence d'appel est bien acceptée.
