# GOLDLINE GAMES — Organigramme

```
                              CLIENT (propriétaire, iPhone)
                                          │
                       PDG — session principale de Claude Code
             (organise, délègue, lance les agents en parallèle, tranche, rend compte)
                                          │
   ┌───────────────┬──────────────┬───────┴───────┬──────────────┬──────────────┐
DIRECTION      INGÉNIERIE     MATHS & DESIGN   ART & AUDIO       QUALITÉ      BUSINESS
technical-     ai-engineer    rtp-             artistic-         qa-manager   financial-
 director      phaser-         mathematician    director         game-tester   manager
project-        developer     probability-     3d-designer       security-    marketing-
 manager       javascript-     analyst         3d-animator        auditor      manager
                developer     game-designer    ui-ux-designer                 competitor-
               backend-                        sound-designer                  analyst
                developer
```

## Les 20 agents

| # | Agent | Pôle | Mission | Périmètre d'écriture | Outils |
|---|---|---|---|---|---|
| 01 | `technical-director` | Direction | Architecture, revue de code, verdict GO / NO-GO | `reports/validations/`, `reports/architecture/` | Read, Grep, Glob, Bash, Write |
| 02 | `artistic-director` | Art & audio | Bible artistique, validation des visuels, originalité | `docs/art/`, `reports/art/` | Read, Grep, Glob, Write |
| 03 | `project-manager` | Direction | Ordres de mission, priorités, TASKS.md, ROADMAP.md | `TASKS.md`, `ROADMAP.md`, `reports/missions/` | Read, Grep, Glob, Write, Edit |
| 04 | `financial-manager` | Business | Coûts, budget, demandes d'accord de dépense | `reports/finance/` | Read, Grep, Glob, Write |
| 05 | `qa-manager` | Qualité | Plans de tests, contre-vérification, conformité | `reports/qa/` | Read, Grep, Glob, Bash, Write |
| 06 | `ai-engineer` | Ingénierie | Agents, skills, hooks, outils IA | `.claude/`, `skills/` (avec accord) | Read, Grep, Glob, Edit, Write, Bash |
| 07 | `phaser-developer` | Ingénierie | Client de jeu Phaser 3 | `games/<jeu>/client/` | Read, Grep, Glob, Edit, Write, Bash |
| 08 | `javascript-developer` | Ingénierie | Scripts, outils, tests JavaScript | `scripts/`, `tests/`, `tools/` | Read, Grep, Glob, Edit, Write, Bash |
| 09 | `backend-developer` | Ingénierie | Moteur, serveur, Math SDK, books | `games/<jeu>/math/`, `games/<jeu>/server/` | Read, Grep, Glob, Edit, Write, Bash |
| 10 | `rtp-mathematician` | Maths & design | RTP, paytable, volatilité, gain max | `math/`, `reports/math/` | Read, Grep, Glob, Bash, Write |
| 11 | `probability-analyst` | Maths & design | Contre-vérification indépendante, simulations | `math/verification/`, `reports/math/` | Read, Grep, Glob, Bash, Write |
| 12 | `game-designer` | Maths & design | Concept, mécaniques, spécifications | `docs/design/`, `reports/design/` | Read, Grep, Glob, Write |
| 13 | `3d-designer` | Art & audio | Assets 3D (Meshy après accord de coût) | `assets/3d/` | Read, Grep, Glob, Write, Bash |
| 14 | `3d-animator` | Art & audio | Rigging, animations, séquencement | `assets/animations/` | Read, Grep, Glob, Edit, Write, Bash |
| 15 | `ui-ux-designer` | Art & audio | Écrans, contrôles, accessibilité mobile | `docs/ui/`, `design/mockups/` | Read, Grep, Glob, Write |
| 16 | `sound-designer` | Art & audio | Audio, feuille de sons, licences | `assets/audio/` | Read, Grep, Glob, Write, Bash |
| 17 | `game-tester` | Qualité | Exécution réelle des tests et playtests | `reports/tests/` | Read, Grep, Glob, Bash, Write |
| 18 | `security-auditor` | Qualité | Failles, secrets, dépendances, contrôle des affirmations | `reports/audits/` | Read, Grep, Glob, Bash, Write |
| 19 | `marketing-manager` | Business | Positionnement, lancement (brouillons seulement) | `marketing/`, `reports/marketing/` | Read, Grep, Glob, Write |
| 20 | `competitor-analyst` | Business | Veille marché sourcée | `reports/market/` | Read, Grep, Glob, Write, WebSearch, WebFetch |

`<jeu>` est le dossier désigné par l'ordre de mission. Hors de son périmètre, chaque agent est en lecture seule.

## Circuits de travail

**Nouvelle fonctionnalité** :
1. project-manager prépare la mission.
2. technical-director valide l'architecture.
3. Les développeurs concernés travaillent, en parallèle.
4. game-tester teste, puis qa-manager contre-vérifie et security-auditor audite.
5. technical-director rend le verdict.

**Maths d'un jeu** :
1. game-designer exprime les besoins.
2. rtp-mathematician conçoit les maths.
3. probability-analyst contre-vérifie.
4. Le client donne son accord.
5. backend-developer câble les paramètres.
6. game-tester et qa-manager vérifient.

**Visuels et audio** :
1. artistic-director rédige la bible.
2. 3d-designer, 3d-animator, ui-ux-designer et sound-designer travaillent, en parallèle.
3. financial-manager estime le coût, puis le client donne son accord avant toute génération payante.
4. artistic-director valide.
5. phaser-developer intègre.

**Lancement** :
1. competitor-analyst et marketing-manager préparent, en parallèle.
2. Le client donne son accord avant toute publication.

## Contrôles croisés

- Aucune modification de code n'est livrée sans game-tester, qa-manager et security-auditor.
- Aucune valeur mathématique n'est validée sans deux mathématiciens (rtp-mathematician puis probability-analyst).
- Aucune dépense sans une estimation du financial-manager et l'accord du client.

## Résolution des conflits

Chaque agent expose sa position avec ses preuves. Le PDG tranche dans cet ordre :
1. sécurité et conformité ;
2. exactitude ;
3. avis du technical-director ;
4. délais.

Chaque décision est consignée dans `reports/decisions/`.
