# Ordre de mission : audit initial du dépôt

- **Agent** : chef-projet
- **Date** : 2026-12-16
- **Mission** : ce fichier
- **Statut** : ⏸ NON EXÉCUTÉ (ordre de mission, rien n'est encore fait)

## Résumé (3 lignes max)
Audit initial en lecture seule du dépôt par `auditeur` : skills Meshy, manifestes, scripts, tests, agents, rapports.
Trois commandes de vérification à lancer réellement ; tout test non lancé est noté NON EXÉCUTÉ.
Livrable : `reports/audits/2026-12-16-auditeur-audit-initial.md`. Priorité globale : P1.

## 1. Objectifs
| # | Objectif |
|---|---|
| O1 | Établir l'état réel du dépôt (référence pour les missions suivantes) |
| O2 | Lancer les vérifications existantes et rapporter les sorties brutes |
| O3 | Détecter secrets, incohérences, bugs et faiblesses des tests |
| O4 | Vérifier que `CLAUDE.md` et `.claude/agents/` décrivent bien le dépôt réel |

## 2. Agent assigné
| Agent | Rôle | Droits |
|---|---|---|
| `auditeur` | Exécute toute la mission | Lecture seule ; écrit uniquement `reports/audits/2026-12-16-auditeur-audit-initial.md` |

## 3. Périmètre (état constaté le 2026-12-16 par Glob)
| Inclus | Contenu |
|---|---|
| `skills/meshy-3d-generation/` | `SKILL.md` + 6 références (animation, pipelines, setup, visual-hosts, troubleshooting, delivery) |
| `skills/meshy-3d-printing/` | `SKILL.md` + 6 références (creative-lab, setup, printing, visual-hosts, troubleshooting, delivery) |
| `.claude-plugin/`, `.cursor-plugin/` | `plugin.json`, `marketplace.json` |
| `scripts/` | `build.py`, `validate_skills.py` |
| `tests/` | `auth-contract`, `runner-contract`, `generation-recipes`, `printing-recipes` (`*.test.mjs`) |
| `.github/workflows/validate-skills.yml` | CI |
| `rules/meshy-viewer.mdc` | Règle Cursor |
| Racine | `README.md`, `INSTALL.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore`, `CLAUDE.md` |
| `.claude/agents/` | 8 définitions d'agents |
| `reports/` | `README.md`, `TEMPLATE.md`, sous-dossiers |

| Exclu | Raison |
|---|---|
| `.git/` internes (sauf `git log`/`git status` en lecture) | Hors sujet |
| `assets/logo.png` | Binaire, pas d'enjeu code |
| Moteur de jeu, maths, tables de paiement | N'existent pas dans le dépôt |

## 4. Interdits (non négociables)
| # | Interdit |
|---|---|
| I1 | Aucune modification, création ou suppression hors `reports/audits/` |
| I2 | Ne PAS lancer `python3 scripts/build.py` sans `--check` (ce mode réécrit les références) |
| I3 | Aucun `git commit`, `git push`, `git checkout`, `git stash`, PR ou fusion |
| I4 | Aucun crédit Meshy, aucun appel API payant ou réel (les tests utilisent une API loopback) |
| I5 | Aucun secret recopié dans le rapport : citer fichier:ligne et masquer la valeur (`sk-***`) |
| I6 | Aucune installation de paquet persistante sans accord ; si une dépendance manque, le noter |
| I7 | Ne jamais présenter une commande non lancée comme exécutée |

## 5. Tâches
Toutes parallélisables sauf T8 (dépend de T1 à T7).

| # | Tâche | Prio | Critère d'acceptation |
|---|---|---|---|
| T1 | `python3 scripts/build.py --check` | P0 | Commande, code de sortie et sortie brute dans le rapport |
| T2 | `python3 scripts/validate_skills.py` (requiert pyyaml, jsonschema) | P0 | Idem ; si module absent : NON EXÉCUTÉ + message d'erreur exact |
| T3 | `node --test tests/*.test.mjs` avec `MESHY_CLI_BIN` déjà défini (vérifier `echo "$MESHY_CLI_BIN"` et que le fichier existe) | P0 | Totaux pass/fail/skip par fichier, sortie brute des échecs |
| T3b | Cas `tests/runner-contract.test.mjs` : il appelle `npm exec meshy-cli@0.8.6` donc le registre npm ; via le proxy du conteneur il peut échouer | P0 | Si l'échec est réseau/registre/proxy (ex. ECONNRESET, 403, E407, timeout) : classer **ÉCHEC D'ENVIRONNEMENT**, pas bug du code, avec l'extrait d'erreur |
| T4 | Recherche de secrets en dur (clés API, jetons, `msy_`, `sk-`, `Bearer`, `api_key`, `.env`) sur tout le dépôt + `git log -p` en lecture | P0 | Liste des motifs cherchés + commandes ; chaque occurrence classée (vrai secret / jeton synthétique de test / doc) sans recopier la valeur |
| T5 | Cohérence manifestes et références : versions entre `.claude-plugin/*.json`, `.cursor-plugin/*.json`, `CHANGELOG.md`, `SKILL.md` ; chemins référencés existants ; version CLI (`0.8.x` / `0.8.6`) cohérente entre docs et tests | P1 | Tableau des versions par fichier:ligne ; liens cassés listés |
| T6 | Cohérence `CLAUDE.md`, `reports/README.md` et `.claude/agents/*.md` avec l'état réel (ex. `reports/README.md` renvoie à `STATUS.md`, absent au 2026-12-16 ; outils déclarés par agent vs rôle « lecture seule ») | P1 | Chaque écart cité fichier:ligne avec sévérité |
| T7 | Qualité des tests et de la CI : tests ignorés sans `MESHY_CLI_BIN`, isolation (HOME, cache npm), timeouts, dépendances non épinglées, permissions du workflow | P2 | Constats classés CRITIQUE/MAJEUR/MINEUR/INFO avec preuve |
| T8 | Rédiger le rapport selon `reports/TEMPLATE.md` | P0 | Fichier présent, résumé 3 lignes, statut, constats triés par sévérité |

## 6. Livrable
| Chemin | Contenu |
|---|---|
| `reports/audits/2026-12-16-auditeur-audit-initial.md` | Rapport unique, format `reports/TEMPLATE.md` |

## 7. Critères d'acceptation globaux (vérifiables)
| # | Critère | Vérification |
|---|---|---|
| A1 | Le livrable existe | `ls reports/audits/2026-12-16-auditeur-audit-initial.md` |
| A2 | Aucun fichier modifié hors `reports/audits/` | `git status --porcelain` ne montre que le livrable (et cet ordre de mission) |
| A3 | Chaque chiffre/verdict cite sa source (commande ou fichier:ligne) | Lecture du rapport |
| A4 | Tout test non lancé est marqué « NON EXÉCUTÉ » avec la raison | Lecture du rapport |
| A5 | Échecs réseau de `runner-contract` classés ÉCHEC D'ENVIRONNEMENT avec extrait d'erreur | Lecture du rapport |
| A6 | Aucun secret en clair dans le rapport | `grep -nE 'msy_[A-Za-z0-9]{8,}|sk-[A-Za-z0-9]{8,}' reports/audits/2026-12-16-auditeur-audit-initial.md` vide |

## 8. Risques
| Risque | Parade |
|---|---|
| Proxy bloque npm (runner-contract) | Classer ÉCHEC D'ENVIRONNEMENT, ne pas contourner le proxy ni désactiver TLS |
| pyyaml/jsonschema absents | NON EXÉCUTÉ + erreur exacte ; pas d'install sans accord |
| `MESHY_CLI_BIN` invalide → tests skipped | Le dire explicitement avec le nombre de skips |
| Lancer `build.py` sans `--check` réécrirait des fichiers | Interdit I2 |

## 9. Décisions client nécessaires
| # | Décision | Quand |
|---|---|---|
| D1 | Autoriser ou non l'installation de pyyaml/jsonschema si absents | Seulement si T2 est bloqué |
| D2 | Suites à donner aux constats (corrections par `developpeur`) | Après le rapport d'audit |

Aucune tâche de cette mission ne touche aux maths, à la suppression de code, au déploiement ni aux crédits payants.
