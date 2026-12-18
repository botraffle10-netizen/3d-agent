# TASKS — Suivi des missions

Statuts : À FAIRE · EN COURS · EN CONTRÔLE · TERMINÉ · BLOQUÉ · DÉCISION CLIENT
Mis à jour par `project-manager` et le PDG. Une tâche n'est TERMINÉ qu'avec un rapport de contrôle.

| ID | Mission | Agent(s) | Statut | Preuve / rapport |
|---|---|---|---|---|
| T-001 | Installer l'équipe de 20 sous-agents | PDG, ai-engineer | TERMINÉ (vérification de chargement : voir REPORTS.md) | `.claude/agents/` |
| T-002 | Tests d'auth compatibles meshy-cli 0.8.9 | backend/javascript, game-tester, qa-manager | EN CONTRÔLE (32/32 réussis ; contre-vérification qa-manager à faire) | `reports/decisions/2026-12-18-dg-correctif-auth-amont.md`, `reports/qa/2026-12-18-testeur-qa-correctif-amont.md` |
| T-003 | Épingler les versions de la CI (actions par SHA, pip, meshy-cli) | ingenieur-devops → `javascript-developer` / `ai-engineer` | À FAIRE | `reports/2026-12-18-ingenieur-devops-audit-ci.md` (11 propositions) |
| T-004 | Rendre `runner-contract` testable derrière un proxy TLS | javascript-developer | À FAIRE | même rapport |
| T-005 | Garde-fous techniques des agents (hooks bloquant les écritures hors périmètre, refus des dépenses) | ai-engineer, security-auditor | À FAIRE | `reports/audits/2026-12-18-expert-securite-audit.md` |
| T-006 | Scanner l'historique git pour les secrets | security-auditor | À FAIRE (Bash refusé lors de la vague 1) | même rapport |
| T-007 | Contre-vérifier la vague 1 et rendre le verdict | qa-manager, security-auditor, technical-director | À FAIRE (interrompu : limite d'utilisation) | `reports/` du 2026-12-18 |
| T-008 | Lancer le jeu Inferno Peak | project-manager puis toute l'équipe | DÉCISION CLIENT (brief requis : le lien claude.ai est illisible ici) | — |
| T-009 | Valider l'architecture de référence d'un dépôt de jeu | technical-director | À FAIRE (6 décisions client) | `reports/2026-12-18-architecte-logiciel-architecture-reference.md` |
