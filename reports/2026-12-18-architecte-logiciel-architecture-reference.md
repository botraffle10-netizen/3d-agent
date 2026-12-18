# Architecture de référence — futur dépôt de machine à sous Stake Engine

- **Agent** : architecte-logiciel
- **Date** : 2026-12-18
- **Mission** : vague 1 (2026-12-18), ordre transmis par la session principale (aucun fichier de mission vague 1 trouvé dans `reports/missions/`)
- **Statut** : ⚠️ RÉSERVES

## Résumé (3 lignes max)
Proposition : un dépôt de jeu séparé en `math/` (SDK Python), `contract/` (schémas JSON des books), `frontend/` (Svelte + PixiJS), `assets/`, avec la CI qui valide les books contre ce contrat.
Réserve : les faits sur Stake Engine (SDK, format des books, API RGS, versions) n'ont pas pu être vérifiés en ligne. Ils sont marqués HYPOTHÈSE / « à vérifier ».
Aucun paramètre mathématique n'est fixé. 6 décisions attendent le client (section finale).

---

## Ce qui a été fait réellement

Fichiers lus (lecture seule) :
- `CLAUDE.md`, `reports/TEMPLATE.md`, `reports/README.md`, `reports/STATUS.md`
- `scripts/build.py` (39 lignes), `scripts/validate_skills.py` (197 lignes)
- `.github/workflows/validate-skills.yml`, `.gitignore`
- `tests/runner-contract.test.mjs` (l. 1-40), `skills/meshy-3d-generation/references/delivery.md` (l. 100-124)
- Liste de `.claude/agents/`, `skills/*/references/`, `reports/*` ; recherche de « stake|svelte|pixi|book|RGS » dans `.claude/agents/*.md`

Commandes lancées : `git status --short`, `git log --oneline | head -5`, `ls`, `cat -n`, `wc -l`, `grep` (sorties résumées dans « Constats »).

Tentative refusée : `gh api repos/StakeEngine/math-sdk` et `.../web-sdk` pour vérifier les dépôts publics Stake Engine. **Permission refusée.** Donc rien de ce qui concerne Stake Engine n'a été vérifié pendant cette mission.

Seul fichier écrit : ce rapport.

---

## Résultats

### A. Constats dans le dépôt actuel (sourcés)

| # | Constat | Source |
|---|---|---|
| C1 | Pas de moteur de jeu, pas de table de paiement, pas de paramètre mathématique | `CLAUDE.md:11` ; aucun dossier `math/`, `frontend/` ou `games/` dans `ls` |
| C2 | `docs/` n'existe pas, alors que `CLAUDE.md:16` renvoie vers `docs/ORGANISATION.md` et que la fiche architecte prévoit `docs/ARCHITECTURE.md` (`.claude/agents/architecte-logiciel.md:14`) | `ls docs` : « No such file or directory » |
| C3 | Incohérence : « huit agents » (`CLAUDE.md:3`) mais « 20 agents » (`CLAUDE.md:14`). 20 fichiers dans `.claude/agents/` | `ls .claude/agents` |
| C4 | `scripts/build.py` : synchronisation de copies d'octets identiques entre skills, avec un mode `--check` qui échoue si une copie est périmée | `scripts/build.py:9-26`, `:30` |
| C5 | `scripts/validate_skills.py` : validateur « fail-fast » (`require()` → `ValueError` → exit 1), schémas externes épinglés par commit + SHA-256 | `scripts/validate_skills.py:20-24`, `:35-37`, `:132-143`, `:191-197` |
| C6 | Ce validateur est entièrement spécifique aux skills Meshy (noms en dur, version 0.9.8, CLI 0.8.6) : on ne peut pas le réutiliser tel quel | `scripts/validate_skills.py:17`, `:26`, `:28` |
| C7 | CI : un seul workflow, `permissions: contents: read`, `concurrency` avec annulation, Python 3.12, Node 22.12. Actions épinglées par tag majeur (`@v4`, `@v5`), **pas par SHA** | `.github/workflows/validate-skills.yml:9-14`, `:20-31` |
| C8 | La CI joint le registre npm (runner-contract) : une dépendance réseau dans les tests | `.github/workflows/validate-skills.yml:43-47` ; `tests/runner-contract.test.mjs:9-13` |
| C9 | Les tests utilisent `node:test`, sans framework externe, avec un HOME isolé et une API loopback | `tests/runner-contract.test.mjs:1-7`, `:24-41` |
| C10 | Une livraison Meshy laisse un fichier `*_meta.json` à côté du modèle **qui contient des URL signées** : il ne doit pas être collé (donc pas commité) | `skills/meshy-3d-generation/references/delivery.md:112-116` |
| C11 | Les formats GLB/glTF sont ceux que la chaîne Meshy prend en charge pour la suite (rigging, UV) | `delivery.md:143` (lu par grep) |
| C12 | `.gitignore` ignore `config.json`, `sessions/`, `__pycache__/`… mais aucun motif `*_meta.json`, `*.zst`, `library/` ni `node_modules/` | `.gitignore` (13 lignes) |
| C13 | Organisation `reports/` en place : `missions/`, `audits/`, `qa/`, `validations/`, `decisions/` | `reports/README.md` ; `ls reports` |
| C14 | Les fiches agents annoncent déjà la cible technique : « Svelte 5, PixiJS v8, Stake Engine Web SDK » et « Python 3.12+, Stake Engine Math SDK, RGS, génération et compression des books » | `.claude/agents/developpeur-frontend.md:9`, `.claude/agents/developpeur-backend.md:9` |
| C15 | Arbre de travail modifié et non commité (8 fiches agents, `CLAUDE.md`, `tests/auth-contract.test.mjs`) | `git status --short` |

### B. Hypothèses sur Stake Engine (NON VÉRIFIÉES, à confirmer sur la documentation officielle)

Ces points viennent de mes connaissances générales, pas d'une source consultée pendant cette mission :

- H1 — Le Math SDK est un dépôt Python public (`StakeEngine/math-sdk`). Chaque jeu y est un dossier (`games/<jeu>/`) qui contient en général `game_config.py`, une logique d'état (`gamestate.py`, `game_override.py`…) et un point d'entrée `run.py`.
- H2 — Les sorties publiables, par mode de mise, seraient : `books_<mode>.jsonl.zst` (événements de chaque partie, compressés zstd), `lookUpTable_<mode>_0.csv` (id de partie, poids, gain) et un `index.json` qui liste les modes, leur coût et les fichiers associés.
- H3 — Le Web SDK est un monorepo (`StakeEngine/web-sdk`) : pnpm + turborepo, Svelte 5, PixiJS 8, Storybook.
- H4 — L'API RGS exposerait des points de type `authenticate`, `play`, `end-round`, `event`. Le résultat de `play` contient le book (la liste des événements) de la partie tirée côté serveur.
- H5 — Les montants seraient des entiers mis à l'échelle (par exemple des micro-unités). Le facteur exact est à vérifier.

**Conséquence** : toute l'architecture ci-dessous isole ces hypothèses derrière un **contrat versionné** (`contract/`), pour qu'une correction de H1 à H5 ne touche qu'un seul endroit.

### C. Proposition : arborescence du futur dépôt de jeu

> PROPOSÉ. Rien de ceci n'existe. Nom de dépôt indicatif : `goldline-<jeu>`.

```
goldline-<jeu>/
├── CLAUDE.md                     # règles du studio (copie adaptée de ce dépôt)
├── .claude/agents/               # mêmes 20 agents (copie ou sous-module, décision D2)
├── docs/
│   ├── ARCHITECTURE.md           # dérivé de ce rapport, une fois validé
│   ├── ORGANISATION.md
│   └── game-info/                # règles du jeu affichées au joueur (redacteur + conformité)
├── contract/                     # FRONTIÈRE maths ↔ front ↔ RGS (source unique)
│   ├── VERSION                   # semver du contrat
│   ├── schemas/
│   │   ├── index.schema.json     # forme de index.json
│   │   ├── book.schema.json      # une ligne de books_<mode>.jsonl
│   │   ├── events/*.schema.json  # un schéma par type d'événement (reveal, winInfo, …)
│   │   └── rgs/*.schema.json     # réponses RGS utilisées par le front (play, end-round…)
│   ├── fixtures/                 # petits books d'exemple, SANS valeur mathématique réelle
│   └── codegen/                  # génération des types TS (et éventuellement Python) depuis les schémas
├── math/                         # Math SDK (Python) — domaine expert-mathematique + developpeur-backend
│   ├── pyproject.toml            # dépendances épinglées + fichier de verrouillage
│   ├── vendor/ ou dépendance git épinglée sur math-sdk (décision D3)
│   ├── game/
│   │   ├── game_config.py        # EMPLACEMENT : symboles, rouleaux, paylines/ways, modes de mise
│   │   ├── paytable.py           # EMPLACEMENT VIDE : tables de paiement (validation math + client)
│   │   ├── reels/                # EMPLACEMENT VIDE : bandes de rouleaux (CSV)
│   │   ├── gamestate.py          # logique de partie → émission des événements
│   │   └── events.py             # SEULE fonction qui construit les événements (conforme à contract/)
│   ├── run.py                    # simulations + génération des books
│   ├── optimization/             # réglage du RTP (exécuté uniquement par expert-mathematique)
│   ├── tests/                    # pytest : déterminisme, conformité au schéma, invariants
│   └── out/                      # SORTIE générée, NON commitée (voir « Ne pas faire »)
├── frontend/                     # domaine developpeur-frontend / animateur-vfx / designer-ux-ui
│   ├── package.json + pnpm-lock.yaml
│   ├── src/
│   │   ├── lib/contract/         # types GÉNÉRÉS depuis contract/ (ne jamais éditer à la main)
│   │   ├── lib/rgs/              # client RGS : seule couche réseau, aucune logique de jeu
│   │   ├── lib/book-player/      # lecteur d'événements : file d'attente, séquencement, saut/turbo
│   │   ├── lib/state/            # stores Svelte (solde, mise, mode, état de la partie)
│   │   ├── scene/                # PixiJS : rouleaux, symboles, VFX (aucun calcul de gain)
│   │   ├── ui/                   # composants Svelte : HUD, mise, menus, règles, jeu responsable
│   │   ├── layout/               # adaptation mobile : portrait/paysage, safe areas, DPR
│   │   └── audio/
│   ├── static/assets/            # assets finaux optimisés (copiés depuis assets/, voir D4)
│   └── tests/                    # vitest (unitaire) + Playwright (rendu mobile) — à vérifier
├── assets/                       # SOURCES art & audio (hors bundle)
│   ├── 3d/<asset>/
│   │   ├── source.glb            # livraison Meshy (Git LFS, décision D4)
│   │   ├── preview.png
│   │   └── ASSET.md              # task ID, ressource, coût en crédits, licence, auteur (SANS URL signée)
│   ├── 2d/  └── audio/
├── tools/                        # outillage repris de ce dépôt (voir section E)
│   ├── validate_books.py
│   ├── check_contract.py
│   └── budgets.py
├── tests/                        # tests transverses node:test (contrat de bout en bout)
├── reports/                      # même organisation que ce dépôt
└── .github/workflows/
    ├── math.yml   ├── frontend.yml   ├── contract.yml   └── assets.yml
```

### D. Frontières de modules (PROPOSÉ)

| Module | Possède | N'a PAS le droit de | Agent responsable |
|---|---|---|---|
| `contract/` | Forme des données échangées | Contenir des valeurs mathématiques | architecte (avis), developpeur-backend (écriture) |
| `math/game/` | Règles, tirages, émission des événements | Importer quoi que ce soit du front | developpeur-backend ; paramètres = expert-mathematique + client |
| `math/optimization/` | Réglage RTP / volatilité | Être lancé en CI pour modifier les sorties | expert-mathematique |
| `frontend/lib/rgs` | Appels réseau, auth, gestion d'erreurs | Calculer un gain ou choisir un résultat | developpeur-frontend |
| `frontend/lib/book-player` | Ordre et timing de lecture des événements | Modifier un événement reçu | developpeur-frontend |
| `frontend/scene`, `ui` | Rendu, animation, interface | Lire le RGS directement (passe par les stores) | frontend, animateur-vfx, designer-ux-ui |
| `assets/` | Sources art et audio | Contenir des secrets, des `*_meta.json` ou des URL signées | designer-3d, sound-designer |

**Règle centrale (sécurité)** : le front est un **lecteur** de books. Il n'a aucun RNG de jeu et ne calcule jamais un gain : il affiche les `winInfo` / totaux fournis par le book et contrôle leur cohérence (assertion en dev, journal d'erreur en prod). Cette règle est à faire vérifier par `expert-securite` (sa fiche le prévoit : `.claude/agents/expert-securite.md:13`).

### E. Flux de données (PROPOSÉ)

```
[expert-math + client valident les paramètres]
        │
        ▼
math/game/*.py ──run.py──► simulations ──► math/out/<mode>/
                                            ├─ books_<mode>.jsonl.zst   (H2)
                                            ├─ lookUpTable_<mode>_0.csv (H2)
                                            └─ index.json               (H2)
        │                                           │
        │ validate_books.py (schéma contract/ +     │ téléversement manuel par le client
        │ invariants + empreintes SHA-256)          ▼ (jamais par un agent, règle 5)
        ▼                                   Stake Engine / RGS
reports/qa/ (statistiques mesurées,                 │ play → book d'une partie (H4)
jamais inventées)                                   ▼
                                  frontend/lib/rgs ──► book-player ──► stores ──► scene/ui (PixiJS)
contract/schemas ──codegen──► frontend/lib/contract (types TS)
contract/fixtures ──► mode « replay » du front (Storybook / dev) sans RGS
```

Points clés :
1. **Une seule source de vérité pour les événements** : `contract/schemas`. Python valide ses sorties dessus, TypeScript génère ses types dessus. Une dérive casse la CI des deux côtés.
2. **Mode replay** : le front se développe sur des `fixtures/` et sur des books locaux, sans RGS ni crédits. C'est aussi ce que l'analyste-performance utilise pour mesurer.
3. **Empreintes** : `validate_books.py` écrit un manifeste SHA-256 des fichiers publiés. Le rapport de validation cite ces empreintes, pour pouvoir vérifier que ce qui a été téléversé est bien ce qui a été validé.

### F. CI proposée (PROPOSÉ)

Reprend les bonnes pratiques constatées (C7) et corrige leurs limites :

| Workflow | Déclencheur | Étapes |
|---|---|---|
| `contract.yml` | changement dans `contract/` | validation des schémas, régénération des types et `git diff --exit-code` (même principe que `build.py --check`, C4) |
| `math.yml` | `math/**`, `contract/**` | lint, pytest, **petite** simulation à graine fixe (nombre de parties réduit), validation des books contre le schéma, test de déterminisme (2 exécutions → mêmes empreintes) |
| `frontend.yml` | `frontend/**`, `contract/**` | typecheck, vitest, build, **budgets** (taille du bundle, poids des assets) |
| `assets.yml` | `assets/**` | absence de `*_meta.json` et d'URL signées, poids/polygones dans les budgets, `ASSET.md` présent |

Règles CI :
- `permissions: contents: read` (déjà le cas, C7) ; **actions épinglées par SHA** (amélioration par rapport à C7) ; pas de secret nécessaire.
- La CI ne publie **rien** et ne téléverse aucun book (règle 5 de `CLAUDE.md`).
- Les simulations complètes (millions de parties) se lancent hors CI, par expert-mathematique, avec un rapport sourcé dans `reports/`.
- Valeurs des budgets : **à fixer par analyste-performance**. Aucune valeur n'est proposée ici.
- Tests réseau isolés et signalés (leçon de C8).

### G. Réutilisation de ce dépôt

| Élément existant | Réutilisation proposée |
|---|---|
| `scripts/build.py` (C4) | **Principe** réutilisé : générer + `--check` pour les types TS issus de `contract/` et pour les copies des règles du jeu. Le code (40 lignes) est trop spécifique pour être copié tel quel |
| `scripts/validate_skills.py` (C5, C6) | **Patron** réutilisé pour `tools/validate_books.py` : `require()` + exit 1, schémas externes épinglés par hash (`:20-24`, `:132-143`). Le contenu n'est pas réutilisable |
| `tests/*.test.mjs` (C9) | Le style `node:test` + isolation (HOME temporaire, loopback) sert de modèle pour un **faux RGS local** qui rejoue des fixtures pendant les tests du front |
| `.github/workflows/validate-skills.yml` (C7) | Squelette (permissions, concurrency, versions Python et Node) repris dans les 4 workflows |
| `skills/meshy-3d-*` | Restent **dans ce dépôt**, utilisés comme outils de production. Le jeu ne reçoit que les fichiers livrés (`assets/3d/`). Pas de copie des skills dans le dépôt de jeu |
| `reports/` + `TEMPLATE.md` (C13) | Copiés à l'identique |
| `.claude/agents/` | Copiés ou partagés (décision D2) |

### H. Versions à épingler

Aucune version n'a pu être vérifiée en ligne pendant cette mission. Seules les lignes « constaté » ont une source.

| Composant | Proposition | Statut |
|---|---|---|
| Python | 3.12 | constaté dans la CI actuelle (`validate-skills.yml:24`) ; compatibilité avec le Math SDK **à vérifier** |
| Node | 22.12 (LTS) | constaté (`validate-skills.yml:31`) ; **à vérifier** avec le Web SDK |
| Math SDK Stake | commit git précis (pas une branche) | **à vérifier** (H1) |
| Web SDK Stake | commit ou tag précis | **à vérifier** (H3) |
| Svelte | 5.x | annoncé dans `developpeur-frontend.md:9` ; version exacte **à vérifier** |
| PixiJS | 8.x | annoncé dans `developpeur-frontend.md:9` ; version exacte **à vérifier** |
| TypeScript, Vite, vitest, Playwright | dernières versions stables à la date du chantier | **à vérifier** |
| pnpm | version imposée par le Web SDK | **à vérifier** (H3) |
| zstandard (Python) | version exigée par le Math SDK | **à vérifier** (H2) |
| Actions GitHub | épinglées par SHA | proposé |

Principe : fichiers de verrouillage commités (`pnpm-lock.yaml`, lock Python) et dépendances Stake épinglées par commit.

### I. Risques

| # | Risque | Gravité | Atténuation |
|---|---|---|---|
| R1 | Hypothèses H1-H5 fausses ou périmées (format des books, API RGS) | Haute | Vérifier sur la doc officielle avant tout code ; contrat isolé dans `contract/` |
| R2 | Le front calcule ou modifie un gain : écart entre l'affichage et le RGS, problème de conformité | Haute | Frontière D ; tests sur fixtures ; revue expert-securite et expert-conformite |
| R3 | Books lourds (plusieurs centaines de Mo, HYPOTHÈSE) commités dans git | Moyenne | `math/out/` ignoré par git ; artefacts CI ou stockage externe (D5) |
| R4 | Fichier `*_meta.json` Meshy commité : fuite d'URL signées (C10) | Moyenne | Motif `.gitignore` + contrôle dans `assets.yml` |
| R5 | Assets 3D trop lourds pour le mobile (polygones, textures) | Moyenne | Budgets fixés par analyste-performance ; étape d'optimisation `assets/` → `frontend/static/` |
| R6 | Une simulation en CI modifie les sorties sans validation mathématique | Haute | La CI ne lance que des simulations à graine fixe et réduites, et n'écrit jamais dans les sorties publiées |
| R7 | Dérive entre le fork du SDK et l'amont | Moyenne | Commit épinglé, mise à jour par une décision consignée |
| R8 | Docs d'organisation absentes ou incohérentes (C2, C3) : les agents s'appuient sur des liens morts | Faible | Corriger dans ce dépôt (redacteur-technique) avant de dupliquer |
| R9 | Licences (Math/Web SDK, assets Meshy générés) non vérifiées | Moyenne | Vérification par expert-conformite avant publication |
| R10 | Rendu 3D réel (glTF dans PixiJS) : PixiJS est un moteur 2D, l'intégration 3D demanderait une autre bibliothèque | Moyenne | Décision D6 ; prototype jetable avant tout choix |

### J. Ce qui NE doit PAS être fait maintenant

1. Créer le dépôt de jeu ou y mettre du code tant que le client n'a pas tranché D1.
2. Fixer un RTP, des poids, une paytable, des bandes de rouleaux, une volatilité ou un plafond de gain. Les fichiers listés en C ne sont que des **emplacements vides**.
3. Lancer une génération Meshy (payante) pour des assets de jeu.
4. Téléverser des books, ou se connecter à un RGS réel ou à un compte Stake.
5. Forker ou modifier le Math SDK / Web SDK avant d'avoir vérifié H1-H5.
6. Ajouter le code du jeu dans **ce** dépôt : il est distribué comme plugin Meshy (`.claude-plugin/`, `.cursor-plugin/`), et `validate_skills.py:61` refuse les runtimes dans les skills.
7. Commiter des books, des `*_meta.json` ou des fichiers binaires lourds sans Git LFS.
8. Écrire `docs/ARCHITECTURE.md` avant la validation de ce rapport par le directeur technique.

---

## Non fait / non vérifié

- ⏸ **Vérification de Stake Engine** (Math SDK, Web SDK, format des books, API RGS, versions) : NON EXÉCUTÉE, car l'appel `gh api` a été refusé. Tout ce qui est marqué H1-H5 et « à vérifier » reste une hypothèse.
- ⏸ Aucun test lancé (`build.py --check`, `validate_skills.py`, `node --test`) : hors du périmètre d'une mission d'architecture ; je n'ai rien modifié qui puisse les affecter.
- Le contenu complet des 20 fiches agents n'a pas été relu, seulement la recherche par mots-clés.
- Aucun ordre de mission vague 1 n'a été trouvé dans `reports/missions/`.

## Recommandations et décisions attendues du client

**Décisions client :**
- **D1** — Créer un **dépôt séparé** par jeu (recommandé) plutôt que de mettre le jeu dans ce dépôt Meshy ? Si oui, quel nom, et compte GitHub privé ?
- **D2** — Agents et règles du studio : les copier dans chaque dépôt de jeu, ou les centraliser dans un dépôt « studio » partagé ?
- **D3** — Math SDK : dépendance git épinglée (recommandé) ou fork maintenu par le studio ?
- **D4** — Assets 3D sources : Git LFS (possible coût GitHub) ou stockage externe ?
- **D5** — Books générés : artefacts CI temporaires ou stockage externe archivé ?
- **D6** — Le jeu doit-il afficher de la **vraie 3D** en temps réel (il faut alors une bibliothèque 3D en plus de PixiJS) ou des **rendus 2D** des modèles Meshy (plus simple et plus léger sur mobile) ?

**Recommandations aux autres agents :**
1. Session principale : autoriser une vérification en lecture des dépôts et de la doc publics de Stake Engine (H1-H5) avant la vague 2.
2. redacteur-technique : créer `docs/ORGANISATION.md` (lien mort, C2) et corriger « huit agents » (`CLAUDE.md:3`, C3).
3. expert-securite et expert-conformite : relire la frontière « le front ne calcule aucun gain » (section D) et le risque R4.
4. analyste-performance : proposer les budgets (bundle, assets, FPS mobile) ; aucune valeur n'est fixée ici.
5. directeur-technique : verdict sur ce rapport avant toute création de dépôt.
