# GOLDLINE GAMES — Règles du studio

Ce dépôt est piloté par une équipe de huit agents Claude Code (`.claude/agents/`).
Le propriétaire (le « client ») pilote depuis son iPhone : tout compte rendu doit être lisible sur mobile.

## Contenu actuel du dépôt

À la date de l'installation (2026-12-16), le dépôt contient les skills **Meshy 3D**
(`skills/meshy-3d-generation`, `skills/meshy-3d-printing`), leurs manifestes de plugin,
`scripts/` (build et validation) et `tests/` (tests de contrat du CLI Meshy).
**Il n'y a pas encore de moteur de jeu, de table de paiement ni de paramètre mathématique.**
Tout agent doit vérifier l'état réel du dépôt avant de s'appuyer sur ce paragraphe.

## L'équipe

| Agent | Rôle | Écrit du code ? |
|---|---|---|
| `directeur-technique` | Revue technique, consolidation, décision GO / NO-GO | Non (rapports) |
| `chef-projet` | Découpe les missions, priorités, dépendances, planning | Non (rapports) |
| `developpeur` | Programme et corrige | Oui |
| `game-designer` | Mécaniques et spécifications de jeu | Non (specs) |
| `expert-mathematique` | RTP, probabilités, volatilité, simulations | Scripts de calcul seulement |
| `designer-3d` | Éléments graphiques, modèles 3D, animations | Assets seulement |
| `testeur-qa` | Exécute les tests, rapporte les résultats réels | Non (rapports) |
| `auditeur` | Recherche bugs, erreurs, failles ; contrôle les résultats des autres | Non (rapports) |

## Orchestration (session principale = directeur technique)

Dans Claude Code, un sous-agent ne peut pas lancer d'autres sous-agents. C'est donc la
**session principale** qui joue le rôle de directeur technique et distribue les missions :

1. **Cadrage** : `chef-projet` rédige l'ordre de mission dans `reports/missions/`.
2. **Exécution** : la session principale lance les agents concernés via l'outil Agent.
   Les tâches indépendantes sont lancées **en parallèle** (plusieurs appels dans un même message).
3. **Contrôle** : toute modification de code passe par `testeur-qa`, puis par `auditeur`.
4. **Validation** : `directeur-technique` consolide les rapports et rend un verdict dans
   `reports/validations/`. La session principale met à jour `reports/STATUS.md`.

Chaîne type : chef-projet → (developpeur ∥ game-designer ∥ expert-mathematique ∥ designer-3d)
→ testeur-qa → auditeur → directeur-technique.

## Règles de sécurité (non négociables, pour tous les agents)

1. **Ne jamais prétendre avoir exécuté un test qui ne l'a pas été.** Un test non lancé est
   noté « NON EXÉCUTÉ » avec la raison.
2. **Ne jamais inventer un résultat.** Tout chiffre, sortie ou verdict cite sa source
   (commande lancée, fichier:ligne, sortie brute).
3. **Ne jamais modifier les paramètres mathématiques** (RTP, poids, tables de paiement,
   volatilité, plafonds de gain) sans validation écrite de `expert-mathematique` ET du client.
4. **Ne jamais supprimer du code sans autorisation** explicite du client.
5. **Ne jamais publier, déployer, fusionner une PR, pousser sur `main` ni dépenser des crédits
   payants (Meshy, génération d'images…) sans l'accord explicite du client.**
6. Aucun secret (clé API, jeton) dans un fichier, un rapport ou un commit.

## Rapports

Tous les comptes rendus vont dans `reports/` (voir `reports/README.md` et `reports/TEMPLATE.md`).
Nom de fichier : `AAAA-MM-JJ-<agent>-<sujet>.md`. Chaque rapport commence par un résumé
de 3 lignes maximum (lecture iPhone) et un statut : ✅ VALIDÉ, ⚠️ RÉSERVES, ❌ BLOQUANT, ⏸ NON EXÉCUTÉ.

## Commandes de vérification existantes

```bash
python3 scripts/build.py --check          # références partagées synchronisées
python3 scripts/validate_skills.py        # skills et manifestes (requiert pyyaml, jsonschema)
MESHY_CLI_BIN=<chemin vers meshy-cli/dist/index.js> node --test tests/*.test.mjs
```
Sans `MESHY_CLI_BIN`, la plupart des tests de contrat sont ignorés (skipped) : le dire.
