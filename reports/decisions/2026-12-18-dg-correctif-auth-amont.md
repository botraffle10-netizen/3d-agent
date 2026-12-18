# Décision : adopter le correctif amont des tests d'auth

- **Décideur** : directeur général (session principale)
- **Date** : 2026-12-18
- **Statut** : ✅ APPLIQUÉ (à contrôler par testeur-qa et auditeur)

## Résumé (3 lignes max)
Deux correctifs couvrent le même problème (appel `userinfo` du CLI Meshy 0.8.9) : le nôtre (`ae2110a`) et celui de la branche amont `origin/fix/auth-contract-account-lookup` (`af2875f`, 2026-12-01).
On adopte la version amont pour `tests/auth-contract.test.mjs`. Notre version reste dans l'historique git.

## Conflit
| Critère | Notre version (`ae2110a`) | Version amont (`af2875f`) |
|---|---|---|
| Plafond userinfo | total par test | **par commande** (règle aussi MIN-1) |
| Contrôle | GET + même Bearer | GET + même Bearer, égalité stricte |
| Origine | studio | mainteneurs Meshy, branche non fusionnée |
| CLI 0.8.9 | 9 sur 9 | 9 sur 9 |
| CLI 0.8.6 | 9 sur 9 | 9 sur 9 |

## Raison
Règle de priorité de `CLAUDE.md` : les deux versions sont exactes, donc on départage au critère suivant. La version amont est plus stricte, et elle évitera un conflit au prochain alignement sur `main` amont.

## Preuves (commandes réellement lancées)
- `git show origin/fix/auth-contract-account-lookup:tests/auth-contract.test.mjs`, exécuté sur une copie avec meshy-cli 0.8.9 et 0.8.6 : 9 réussis sur 9 dans les deux cas.
- Après remplacement dans le dépôt, avec meshy-cli 0.8.9 : `node --test tests/auth-contract.test.mjs tests/generation-recipes.test.mjs tests/printing-recipes.test.mjs`. Résultat : 32 réussis, 0 échec, 0 ignoré.
- `build.py --check` et `validate_skills.py` : OK.
