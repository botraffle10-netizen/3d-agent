# Organisation de GOLDLINE GAMES

- **Rédigé par** : redacteur-technique
- **Date** : 2026-12-18
- **Sources** : `CLAUDE.md`, `.claude/agents/*.md` (20 fichiers), `reports/README.md`, `reports/TEMPLATE.md`, `reports/STATUS.md`
- **Statut** : ⚠️ RÉSERVES (incohérences relevées, voir la fin du document)

## Résumé (3 lignes)

20 agents plus la session principale (directeur général), répartis en 6 pôles.
Circuit : cadrage → conception → exécution → contrôle → validation, tout est tracé dans `reports/`.
Maths, suppression de code, publication, push sur `main` et crédits payants : accord du client obligatoire.

---

## 1. Organigramme

Légende des outils (frontmatter `tools:` de chaque fichier agent) :
**R** Read · **Gr** Grep · **Gl** Glob · **E** Edit · **W** Write · **B** Bash

Aucun agent n'a l'outil Agent : seule la session principale lance les agents (`CLAUDE.md`, section Orchestration).

### Direction

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| *session principale* | Directeur général : organise, délègue, tranche, rend compte | — | — |
| directeur-technique | Revue, consolidation, verdict GO / NO-GO | `reports/` | R Gr Gl B W |
| chef-projet | Ordres de mission, priorités, dépendances | `reports/` | R Gr Gl W |
| directeur-artistique | Bible artistique, cohérence, originalité | `reports/`, `docs/art/` | R Gr Gl W |

### Ingénierie

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| architecte-logiciel | Architecture ; avis obligatoire avant modification importante | `reports/` | R Gr Gl B W |
| developpeur | Programmation générale, correctifs, outillage | Code | R Gr Gl E W B |
| developpeur-frontend | Interface (TypeScript, Svelte, PixiJS) | Code | R Gr Gl E W B |
| developpeur-backend | Moteur, Math SDK Python, books, RGS | Code | R Gr Gl E W B |
| ingenieur-devops | CI, builds, environnements ; ne déploie jamais | CI, scripts | R Gr Gl E W B |

### Game design

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| game-designer | Mécaniques et spécifications | `reports/` (ou `docs/` si mission) | R Gr Gl W |
| expert-mathematique | RTP, probabilités, volatilité, simulations | Scripts de calcul (`reports/` ou `math/`) | R Gr Gl B W |

### Art & audio

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| designer-3d | Modèles 3D, textures, animations (Meshy) | Assets | R Gr Gl W B |
| designer-ux-ui | Écrans, contrôles, parcours, accessibilité | `reports/`, `docs/design/` | R Gr Gl W |
| animateur-vfx | Animations, particules, célébrations de gain | Code d'animation | R Gr Gl E W B |
| sound-designer | Audio, mixage, intégration | Assets | R Gr Gl W B |

### Qualité

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| testeur-qa | Exécute les tests, rapporte les résultats réels | `reports/qa/` | R Gr Gl B W |
| auditeur | Bugs, erreurs, contre-vérification | `reports/audits/` | R Gr Gl B W |
| expert-securite | Secrets, dépendances, CI, intégrité du hasard | `reports/` | R Gr Gl B W |
| expert-conformite | Règles Stake, jeu responsable, textes obligatoires | `reports/` | R Gr Gl B W |
| analyste-performance | Budgets et mesures de performance | `reports/` | R Gr Gl B W |

### Documentation

| Agent | Rôle | Écrit | Outils |
|---|---|---|---|
| redacteur-technique | `docs/`, README, règles du jeu, notes de version | Docs (.md, textes) | R Gr Gl E W |

---

## 2. Circuit de travail

Source : `CLAUDE.md` (Orchestration) et fichiers agents cités.

| Étape | Qui | Produit | Où |
|---|---|---|---|
| 1. Cadrage | chef-projet | Ordre de mission | `reports/missions/` |
| 2. Conception | architecte-logiciel | Dossier d'architecture, avis APPROUVÉ / À REVOIR / REJETÉ | `reports/` |
| 3. Exécution | agents concernés, lancés par la session principale | Code, specs, assets + rapport | `reports/` (racine) |
| 4. Contrôle | testeur-qa, puis auditeur | Résultats de tests ; audit | `reports/qa/`, `reports/audits/` |
| 4 bis. Selon sujet | expert-securite, expert-conformite, analyste-performance | Rapports spécialisés | `reports/` ou `reports/audits/` |
| 5. Validation | directeur-technique | Verdict GO / GO AVEC RÉSERVES / NO-GO | `reports/validations/` |
| 5 bis. Synthèse | session principale | Mise à jour du statut, rapport de direction | `reports/STATUS.md` |

Points clés :
- La conception (étape 2) est obligatoire **avant** l'écriture du code pour toute modification importante.
- Les tâches indépendantes sont lancées **en parallèle** (plusieurs appels dans un même message).
- Toute modification de code passe par testeur-qa **puis** auditeur.
- Le directeur-technique ne donne GO que si : tests QA réellement exécutés et verts, audit sans point bloquant ouvert, aucune modification mathématique non validée, aucune suppression non autorisée (`.claude/agents/directeur-technique.md`).
- **Mode autonome** : le directeur général analyse, planifie, développe, teste et corrige sans demander de validation pour chaque petite tâche, dans le respect des règles de sécurité.

Format des rapports (`reports/TEMPLATE.md`) :
- Nom : `AAAA-MM-JJ-<agent>-<sujet>.md`.
- En tête : résumé de 3 lignes max et statut ✅ VALIDÉ, ⚠️ RÉSERVES, ❌ BLOQUANT ou ⏸ NON EXÉCUTÉ.
- Sections : ce qui a été fait réellement, résultats sourcés, non fait / non vérifié, décisions attendues du client.

---

## 3. Résolution des conflits

Un agent en désaccord expose **les deux positions avec preuves** dans son rapport.
Le directeur général tranche selon cet ordre :

1. Sécurité et conformité
2. Exactitude (tests, maths validées)
3. Avis de l'architecte
4. Délais

La décision et sa raison sont consignées dans `reports/decisions/`.

---

## 4. Règles de sécurité non négociables

Reprises de `CLAUDE.md`, pour tous les agents :

1. **Ne jamais prétendre avoir exécuté un test qui ne l'a pas été.** Un test non lancé est noté « NON EXÉCUTÉ » avec la raison.
2. **Ne jamais inventer un résultat.** Tout chiffre, sortie ou verdict cite sa source (commande lancée, fichier:ligne, sortie brute).
3. **Ne jamais modifier les paramètres mathématiques** (RTP, poids, tables de paiement, volatilité, plafonds de gain) sans validation écrite de `expert-mathematique` ET du client.
4. **Ne jamais supprimer du code sans autorisation** explicite du client.
5. **Ne jamais publier, déployer, fusionner une PR, pousser sur `main` ni dépenser des crédits payants (Meshy, génération d'images…) sans l'accord explicite du client.**
6. Aucun secret (clé API, jeton) dans un fichier, un rapport ou un commit.
7. **Ne jamais remplacer un fichier existant sans l'avoir lu et analysé**, ni supprimer un élément important sans autorisation.

---

## 5. Piloter depuis un iPhone

### Formuler une demande
La demande va à la session principale (directeur général), qui la fait cadrer par chef-projet. Pour un ordre de mission complet, préciser si possible ce que chef-projet doit y mettre (`.claude/agents/chef-projet.md`) :
- l'objectif ;
- le périmètre (inclus / exclu) ;
- la priorité (P0 à P3) ;
- les décisions déjà prises (accord ou refus sur maths, suppression, push, crédits).

### Où lire les comptes rendus
1. **`reports/STATUS.md`** en premier : en bref, décisions attendues du client, derniers rapports.
2. Les **3 premières lignes** de chaque rapport : résumé et statut.
3. Les verdicts dans `reports/validations/` (verdict en première ligne).
4. Les arbitrages dans `reports/decisions/`.

### Ce qui exige votre accord explicite
- Modifier un paramètre mathématique (accord écrit, avec validation de expert-mathematique).
- Supprimer du code.
- Publier, déployer, fusionner une PR, pousser sur `main`.
- Dépenser des crédits payants (Meshy, génération d'images, audio payant…).
- Se connecter à un compte (designer-3d), ajouter un secret à la CI (ingenieur-devops), utiliser un asset audio sous licence inconnue (sound-designer).
- Trancher les doutes juridiques signalés par expert-conformite.

---

## 6. Incohérences relevées

| # | Écart | Preuve |
|---|---|---|
| 1 | L'intro annonce « huit agents » alors que le tableau en liste 20 | `CLAUDE.md` (intro vs section « L'équipe ») ; 20 fichiers dans `.claude/agents/` |
| 2 | `STATUS.md` indique « 8 agents » et appelle la session principale « directeur technique » (CLAUDE.md : « directeur général ») | `reports/STATUS.md:3` et `:6` |
| 3 | developpeur se dit « seul agent autorisé à modifier le code applicatif », alors que developpeur-frontend, developpeur-backend, ingenieur-devops et animateur-vfx ont Edit + Write + Bash et écrivent du code selon CLAUDE.md | `.claude/agents/developpeur.md:3` |
| 4 | La règle 7 (« ne jamais remplacer un fichier sans l'avoir lu ») manque dans les règles communes de 8 agents : auditeur, chef-projet, designer-3d, developpeur, directeur-technique, expert-mathematique, game-designer, testeur-qa | Section « Règles communes » de ces 8 fichiers |
| 5 | Agents dits « lecture seule » ou « ne modifie pas le code » mais disposant de Bash et Write (capacité technique de modifier ; seule la consigne l'interdit) : auditeur, expert-securite, expert-conformite, architecte-logiciel, directeur-technique, testeur-qa, analyste-performance | Frontmatter `tools:` de ces fichiers |
| 6 | Règle 3 affaiblie dans les fichiers agents : « validation de expert-mathematique et du client », sans le mot « écrite » | Règles communes des 20 fichiers vs `CLAUDE.md` règle 3 |
| 7 | Règle 5 incomplète dans les fichiers agents : « fusionner une PR » n'y figure pas | Règles communes des 20 fichiers vs `CLAUDE.md` règle 5 |
| 8 | `reports/README.md` ne mentionne pas le dossier `reports/decisions/`, pourtant prévu par CLAUDE.md et existant | `reports/README.md:5-11` |
| 9 | La décision existante utilise l'auteur « dg », qui n'est pas un nom d'agent du format `AAAA-MM-JJ-<agent>-<sujet>.md` | `reports/decisions/2026-12-18-dg-correctif-auth-amont.md` |
| 10 | architecte-logiciel doit faire tenir `docs/ARCHITECTURE.md`, qui n'existe pas encore | `.claude/agents/architecte-logiciel.md:14` |
| 11 | Trois échelles de verdict coexistent : statut de rapport (✅ ⚠️ ❌ ⏸), GO / GO AVEC RÉSERVES / NO-GO (directeur-technique), APPROUVÉ / À REVOIR / REJETÉ (architecte) | `CLAUDE.md` (Rapports) ; fichiers des deux agents |
| 12 | developpeur-frontend cite « animations jouées » dans son rôle, ce qui recoupe animateur-vfx (pas de frontière écrite) | `.claude/agents/developpeur-frontend.md:3` ; `animateur-vfx.md:3` |

Ces écarts sont signalés, pas corrigés : la correction de `CLAUDE.md`, des fichiers agents ou de `reports/` revient à la session principale.
