# Rapport d'installation — Studio GOLDLINE GAMES

- **Agent** : session principale (directeur technique)
- **Date** : 2026-12-16
- **Statut** : ⚠️ RÉSERVES (installation vérifiée ; le dépôt a des tests en échec qui ne viennent pas de l'installation)

## Résumé (3 lignes max)
Les 8 agents, `CLAUDE.md`, `.claude/settings.json` et `reports/` sont créés et vérifiés.
Une session Claude Code neuve reconnaît les 8 agents. Une délégation réelle chef-projet → auditeur a fonctionné.
Le dépôt contient les skills Meshy 3D, sans moteur de jeu. Il a 4 tests d'auth en échec avec meshy-cli 0.8.9.

## Ce qui a été fait réellement
| Élément | Vérification |
|---|---|
| `CLAUDE.md` | règles, orchestration, sécurité, commandes de vérification |
| `.claude/agents/*.md` (8) | frontmatter YAML analysé par script : `name` = nom de fichier, outils déclarés, règles communes présentes |
| `.claude/settings.json` | JSON valide ; confirmation obligatoire pour `meshy`, `npm exec`, `git push`, `gh api`, `rm -rf` |
| `reports/` | README, TEMPLATE, STATUS, `missions/`, `audits/`, `qa/`, `validations/` |

## Reconnaissance des agents
- **Session en cours** (créée avant les fichiers) : `Agent(subagent_type="chef-projet")` refusé avec `Agent type 'chef-projet' not found`. C'est normal : Claude Code charge les agents au démarrage d'une session.
- **Session neuve** (`claude -p`, Claude Code 2.1.348) : elle liste `auditeur, chef-projet, designer-3d, developpeur, directeur-technique, expert-mathematique, game-designer, testeur-qa`, ainsi que les agents intégrés.

## Test de délégation (session neuve, journal stream-json conservé hors dépôt)
- Appels `Agent` de la session principale : 2 (`chef-projet`, puis `auditeur`).
- chef-projet : 3 Glob, lectures, Grep, 1 Write → `reports/missions/2026-12-16-chef-projet-audit-initial.md`.
- auditeur : 37 commandes Bash (tests réels), lectures, 1 Write → `reports/audits/2026-12-16-auditeur-audit-initial.md`.
- Aucun fichier suivi par git modifié, pas de commit pendant le test, aucun crédit dépensé.

## Tests exécutés par la session principale
| Commande | Résultat |
|---|---|
| `python3 scripts/build.py --check` | OK (code 0) |
| `python3 scripts/validate_skills.py` | OK (code 0), avant et après l'installation |
| `node --test tests/*.test.mjs` sans `MESHY_CLI_BIN` | 4 réussis, 1 échoué, 28 ignorés |
| idem avec meshy-cli 0.8.9 (auth, generation, printing) | 28 réussis, 4 échoués |

Les 4 échecs (`tests/auth-contract.test.mjs`) viennent d'une requête supplémentaire, `GET /openapi/oauth/userinfo`, que les tests n'attendent pas.
L'échec de `runner-contract` vient de l'environnement : `SELF_SIGNED_CERT_IN_CHAIN`, car le test ne transmet pas le certificat du proxy à npm.

## Non fait / non vérifié
- Exécution de la CI GitHub non consultée.
- Lien ChatGPT fourni par le client : bloqué par le réseau de l'environnement (`chatgpt.com` non autorisé), donc non lu.
- Pas de validation formelle par l'agent `directeur-technique` (à lancer dans une prochaine session).

## Limites connues
- Un sous-agent ne peut pas lancer d'autres sous-agents : l'orchestration est faite par la session principale qui suit `CLAUDE.md`.
- La « lecture seule » de l'auditeur et du QA repose sur leurs instructions. Seules les commandes listées dans `.claude/settings.json` sont bloquées techniquement.

## Décisions attendues du client
1. Tests d'auth : les adapter à `userinfo`, ou épingler une version exacte du CLI ?
2. Premier projet de jeu, et dépôt cible.
