# claude-forge — la feuille de route

Ce qui reste à faire dans le plugin `forge` : les commandes et les skills des sessions Claude Code de l'utilisateur. Les rôles, cycles, schémas et skills des agents font partie d'agent-engine. Un point qui touche un autre projet renvoie à sa feuille de route.

| Point | Contenu | État |
|---|---|---|
| Audit des briques | Audit du 2026-10-29 : agent-engine et Foundation n'ont aucune commande Claude Code. Vérifié le 2026-10-30 : planforge, specbook et jira-sync non plus (pas de `.claude/`). Reste à chercher, dans leur code, les formats communs écrits en dur que les commandes de forge partagent (commit, pull request…) | À faire |
| Reprendre les plugins de Florian Bruniaux | La part qui sert aux sessions de l'utilisateur : commandes et skills Claude Code (licence MIT, mention de l'auteur). Source : FlorianBruniaux/claude-code-plugins. L'inventaire du 2026-10-13 portait sur les rôles et les skills des agents (ses points retenus sont dans la feuille de route d'agent-engine) : cette part reste à inventorier | Plus tard (décidé le 2026-12-07, précisé le 2026-12-12) : après l'installation de l'atelier sur le serveur de la maison |

## Liens avec les autres feuilles de route

- **agent-engine** : la bibliothèque des agents (rôles, cycles, schémas, skills), dont les formats communs du commit et
  de la pull request, est suivie dans la
  [feuille de route d'agent-engine](../../Foundation/briques/agent-engine/docs/feuille-de-route.md).
- **Foundation** : la [feuille de route de Foundation](../../Foundation/docs/feuille-de-route.md).
