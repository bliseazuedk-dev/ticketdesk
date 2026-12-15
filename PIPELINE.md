# Pipeline TicketDesk

## Schéma
(commit → lint → tests → build → scan → staging → production → supervision)
Annote chaque étape avec une phrase : qui la déclenche, ce qui se passe en cas d'échec.

## Tableau
| Étape | Automatisée aujourd'hui ? | Outil ou séance où on l'ajoutera |
|---|---|---|
| Commit et push | oui | Git / GitHub (S02) |
| Lint (style, syntaxe) | ? | ShellCheck, S02 |
| Tests unitaires | oui | unittest, GitHub Actions |
| Build d'une image | non | Docker, S04 |
| Scan de sécurité | non | DevSecOps, S08 |
| Déploiement staging / prod | non | S07 |
| Supervision | non | S09 |
