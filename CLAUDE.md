# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Dépôt personnel publiant le plugin Claude Code `forge` (commandes et skills pour les sessions de l'utilisateur),
distribué par le catalogue `claude-forge` que constitue ce dépôt. Voir `README.md`.

## Repository Structure

- `.claude-plugin/marketplace.json` — le catalogue `claude-forge`
- `claude/` — le plugin `forge` : `commands/`, `skills/`. Les rôles, cycles, schémas et skills des agents
  font partie d'agent-engine (`Foundation/briques/agent-engine/src/agent_engine/bibliotheque/`)
- `install.*` / `uninstall.*` — installent ou retirent le plugin via `claude plugin`

## Règles

- Toute commande s'appelle `/forge:<nom>` : une référence à une autre commande du plugin porte ce préfixe.
- Un skill est un dossier `claude/skills/<nom>/SKILL.md` ; ses fichiers annexes sont à côté, en chemins relatifs.
- Une commande ne doit pas être rangée dans un sous-dossier de `commands/` : le plugin ne la chargerait pas.
- Ne jamais modifier à la main la `version` de `claude/.claude-plugin/plugin.json` : Release Please la fixe
  à chaque release, d'après les messages de commit (Conventional Commits : `feat` → mineure, `fix` → correctif).

## Les feuilles de route

Chaque projet a la sienne, dans son `docs/feuille-de-route.md` ; un point qui touche un autre projet renvoie à sa
feuille de route au lieu d'être recopié. forge sert les briques de Foundation : toutes sont chargées ici.

- claude-forge : @docs/feuille-de-route.md
- Foundation : @../Foundation/docs/feuille-de-route.md
- specbook : @../Foundation/briques/specbook/docs/feuille-de-route.md
- planforge : @../Foundation/briques/planforge/docs/feuille-de-route.md
- agent-engine : @../Foundation/briques/agent-engine/docs/feuille-de-route.md
- jira-sync : @../Foundation/briques/jira-sync/docs/feuille-de-route.md

## Second cerveau

`projet: claude-forge` (règle des captures : `CLAUDE.md` global).
