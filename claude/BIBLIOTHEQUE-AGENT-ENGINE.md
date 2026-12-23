# Bibliothèque d'agent-engine

Ce dossier `claude/` est le plugin Claude Code **`forge`**. En plus des commandes et skills de Claude Code, il
contient la **bibliothèque** du moteur de boucle agentique **agent-engine** (`D:\Projet\Agentique\Foundation\briques\agent-engine`) : les
rôles, les cycles et les schémas de livrables. Ce document dit ce qu'elle contient, comment agent-engine la
trouve, ses formats, ses règles, et ce qu'il reste à faire.

La conception complète est dans agent-engine : `D:\Projet\Agentique\Foundation\briques\agent-engine\docs\ARCHITECTURE-AGENTIQUE.md`,
section 7 « La direction du projet ».

## Sommaire

1. [Ce qu'est cette bibliothèque](#1-ce-quest-cette-bibliothèque)
2. [Ce qu'elle contient](#2-ce-quelle-contient)
3. [Les formats](#3-les-formats)
   - 3.1 [Un rôle](#31-un-rôle)
   - 3.2 [Un cycle](#32-un-cycle)
   - 3.3 [Un schéma de livrable](#33-un-schéma-de-livrable)
4. [Les règles](#4-les-règles)
5. [État actuel](#5-état-actuel)
6. [À faire dans claude-forge](#6-à-faire-dans-claude-forge)
7. [À faire dans agent-engine](#7-à-faire-dans-agent-engine)

---

## 1. Ce qu'est cette bibliothèque

agent-engine est un **programme installé sur la machine** qui exécute des **cycles** d'agents : chaque nœud
d'un cycle est une boucle « travailler → vérifier → corriger », et c'est le programme, jamais le modèle, qui
décide qu'un nœud a réussi. Le moteur ne connaît **aucun rôle ni aucun cycle par son nom** : il les lit ici.

### Comment agent-engine la trouve

La bibliothèque est **distribuée dans le plugin `forge@claude-forge`**, installé par le gestionnaire de plugins de
Claude Code (`install.ps1` / `install.sh` à la racine du dépôt). agent-engine la lit dans le dossier où ce
plugin est installé, comme Claude Code y lit les commandes et les skills :

1. exécuter `claude plugin list --json` ;
2. prendre l'entrée dont `id` vaut `forge@claude-forge` ;
3. lire `roles/`, `cycles/` et `schemas/` sous son `installPath`.

Le moteur lit d'abord le `.claude/` du projet, puis la bibliothèque du plugin ; un fichier de même nom dans
le projet l'emporte.

Forme de l'entrée, constatée le 2026-10-13 (Claude Code 2.1.284) sous l'ancien nom du catalogue, `dotfiles`.
Le catalogue s'appelle `claude-forge` depuis le 2026-10-20 : l'`id` et le dossier suivent ce nom.

```json
{
  "id": "forge@claude-forge",
  "version": "<version>",
  "scope": "user",
  "enabled": true,
  "installPath": "C:\\Users\\ghale\\.claude\\plugins\\cache\\claude-forge\\forge\\<version>"
}
```

- `installPath` est une **copie** du plugin faite par Claude Code à l'installation, à partir des fichiers
  présents sur le disque (commités ou non), pas un lien vers ce dépôt.
- La **version fait partie du chemin** : il ne faut jamais le mémoriser ni l'écrire en dur, mais le relire
  à chaque exécution.
- agent-engine ne lit ni ce dépôt (la source, qui peut contenir des modifications non publiées) ni le fichier
  interne `~/.claude/plugins/installed_plugins.json` (format non garanti) : il passe par la commande `claude`.

---

## 2. Ce qu'elle contient

```text
claude/                     le plugin « forge »
├── .claude-plugin/
│   └── plugin.json         identité et version du plugin
├── commands/, skills/      pour Claude Code (hors bibliothèque)
├── roles/                  QUI agit : les consignes d'un agent (nom libre)
│   ├── coder.md            implémente la tâche jusqu'à ce que les vérifications passent
│   ├── tester.md           écrit, avant le code, des tests qui doivent échouer
│   ├── architect.md        rend un plan structuré, sans rien modifier
│   ├── reviewer.md         rend un verdict structuré sur le changement, sans rien modifier
│   ├── orchestrateur.md    découpe une demande et délègue à run, cycle ou epic (`agent orchestre`), sans rien modifier
│   ├── livreur.md          livre un travail fait par ses outils (voir_ticket, voir_changement, commiter)
│   ├── redacteur.md        rédige un article Markdown        (exemple hors code)
│   ├── relecteur.md        rend un verdict sur un article     (exemple hors code)
│   ├── concepteur-infra.md rend le plan d'une tâche d'infrastructure déclarative (Ansible), sans rien modifier
│   ├── auteur-infra.md     écrit les rôles, playbooks et contrôles jusqu'à ce que les vérifications passent
│   ├── relecteur-infra.md  rend un verdict sur un changement d'infrastructure (besoin, preuve, sécurité)
│   └── correcteur.md       le docteur du cycle : diagnostique un blocage ou tranche une question, prescrit
│                           la solution la plus probable, sans rien modifier
├── cycles/                 L'ENCHAÎNEMENT des nœuds
│   ├── developpement.yaml  architect → tester → coder → reviewer (a_corriger, a_clarifier → coder ;
│   │                       a_corriger_tests → tester) ; correcteur
│   ├── article.yaml        redacteur → relecteur (a_corriger, a_clarifier → redacteur)
│   ├── integration.yaml    coder → reviewer : les tests d'intégration d'une Story (sa dernière tâche,
│   │                       `nature: integration`), sans nœud de tests rouges ; pris à la place de
│   │                       `developpement` pour cette tâche ; correcteur
│   ├── infrastructure.yaml concepteur-infra → auteur-infra → relecteur-infra (a_corriger, a_clarifier →
│   │                       auteur-infra) ; pas de nœud de tests : les contrôles du projet, protégés par son
│   │                       profil (`test_files`), en tiennent lieu, et le `final` du profil joue l'installation
│   │                       complète sur une machine vierge ; correcteur
│   └── infrastructure-court.yaml  auteur-infra → relecteur-infra, sans conception : pour une tâche dont le
│                           contrat donne déjà les fichiers et les critères ; le `final` du profil peut n'être
│                           qu'un essai rapide, la preuve complète allant au `final_story` ; correcteur
├── agent-skills/           CE QUE l'agent peut charger à la demande : une skill par dossier (SKILL.md), listée
│                           dans l'en-tête des rôles qui y ont droit ; à part de skills/, que Claude Code
│                           charge dans les sessions de l'utilisateur (aucune encore : écrite à la première
│                           erreur répétée d'un agent)
├── schemas/                LA FORME des livrables structurés (JSON Schema écrit en YAML)
│   ├── plan.yaml           livrable de l'architect
│   ├── verdict.yaml        livrable du reviewer et du relecteur
│   └── prescription.yaml   livrable du correcteur
└── BIBLIOTHEQUE-AGENT-ENGINE.md   ce document
```

**Ce qui n'y est pas : les profils** (comment vérifier un projet : build, tests, lint…). Un profil dépend du
projet : il est écrit dans le projet par `agent init`, après un scan par un agent, et mis à jour par
`agent init --update`. Un cycle s'appuie sur le profil du projet où il tourne.

---

## 3. Les formats

### 3.1 Un rôle

Un fichier Markdown avec un en-tête YAML, lu par agent-engine (format déjà en service) :

```markdown
---
name: tester                 # obligatoire, identique au nom du fichier
description: une phrase      # obligatoire ; aucun autre champ n'est accepté
---

## Mission … ## Règles … ## Livrable (si structuré) … ## Fin de travail …
```

Le rôle ne contient que des **consignes**. Il ne fixe pas ce qui est vérifié : c'est le **cycle** qui dit quel
livrable un nœud doit produire, et c'est le **programme** qui le vérifie. Un rôle ne contient aucun savoir de
projet : les conventions d'un projet sont dans ses règles (`<projet>/.claude/rules/`), transmises à l'agent.

### 3.2 Un cycle

Format lu par `agent cycle` (agent-engine, 2026-10-15) :

| Champ | Rôle |
|---|---|
| `name`, `description` | Identité du cycle |
| `start` | Le premier nœud |
| `nodes.<nœud>.role` | Le rôle (un fichier de `roles/`) |
| `nodes.<nœud>.livrable` | Ce que le nœud doit produire, donc comment le programme le vérifie (tableau ci-dessous) |
| `nodes.<nœud>.schema` | Le schéma de `schemas/` : obligatoire pour `document` ; `verdict` par défaut pour un livrable `verdict` |
| `nodes.<nœud>.outils` | `lecture` : Read, Glob, Grep seulement. Absent : les outils d'écriture aussi |
| `transitions.<nœud>` | Le nœud suivant selon le résultat vérifié : `valide` (`fichiers`, `document`), ou la décision du verdict (`accepte`, `a_corriger`, `a_clarifier`) ; `a_corriger_tests` (facultatif) : choisie par le programme à la place de `a_corriger` quand une remarque cite un test écrit par le cycle, vers le nœud `rouge` qui le corrige ; `fin` termine le cycle |
| `correcteur` | Facultatif : le rôle consulté quand le cycle se bloque en automatique (section suivante) |
| `limits` | `tours_par_noeud` (la boucle d'un nœud `fichiers`), `allers_retours` (retours au travail et demandes de précision), `consultations` (du correcteur, par tâche ; 2 par défaut), `reparations_ci` (d'une CI rouge, par Story ; 2 par défaut) : bornent le coût |

Les types de livrables, connus du programme :

| `livrable` | Ce que le programme vérifie | Exemple |
|---|---|---|
| `fichiers` | Les commandes `done` du profil passent, puis ses commandes `final`, le projet est modifié, les tests existants sont intacts | coder, redacteur |
| `rouge` | Seuls des fichiers de test écrits, tests existants intacts, et le profil échoue ; ces tests sont ensuite protégés pour le `coder` | tester |
| `document` | La sortie structurée respecte son schéma, puis sa cohérence avec le dépôt ; ses `questions` sont posées à l'utilisateur, puis le document est refait | architect (`plan`) |
| `verdict` | La forme (schéma `verdict`) ; `a_corriger` a au moins une remarque, `a_clarifier` au moins une question, `accepte` aucune question ; chaque remarque cite un fichier modifié | reviewer, relecteur |

Les décisions d'un verdict : `accepte` (suite du cycle), `a_corriger` (retour au travail avec les remarques),
`a_clarifier` (les questions sont posées à l'utilisateur, puis retour au travail avec ses réponses).

**Le correcteur** (décidé le 2026-12-07). En automatique, personne n'est là : un travail bloqué ne doit pas
s'arrêter. Un cycle qui déclare `correcteur` le consulte quand un nœud `fichiers` ou `rouge` n'aboutit pas
(sauf un projet déjà en échec au départ), quand les allers-retours sont épuisés sur un renvoi au travail, et
pour les questions d'un `document` ou d'un `verdict`. Il lit la tâche, le projet et le blocage, et rend une
`prescription` : `poursuivre` avec une consigne (le nœud bloqué reprend avec elle) ou des réponses (une par
question, parmi ses choix), ou `impossible`, seul arrêt. Ce que le projet ne dit pas, il le tranche par une
hypothèse. Au plus `limits.consultations` par tâche ; la dernière demande de simplifier ou de conclure
`impossible`. Questions, réponses, consultations et hypothèses sont notées par le programme dans le suivi
(Jira), au ticket puis dans le compte rendu de l'epic. En semi-automatique, l'utilisateur répond lui-même.

**Une CI rouge** (décidé le 2026-12-07). Un epic livré sur un hôte relance d'abord une fois les jobs en échec
(un test instable, une panne passagère). Encore rouge : le correcteur reçoit le journal des jobs en échec et
prescrit une réparation, faite par le cycle de l'epic sur la branche de la Story puis poussée sur la même pull
request ; au plus `limits.reparations_ci` fois par Story. Le fichier de CI (`.github/`) est intouchable : une
réparation qui le modifie est refusée. Un secret absent, un quota ou un fichier de CI faux : `impossible`.

**Un projet rouge au départ** (décidé le 2026-12-07). Ses vérifications échouent avant le travail : en automatique,
le correcteur les lit et prescrit, le rôle du premier nœud `fichiers` du cycle répare (tests protégés), puis la
tâche commence. Une fois par tâche, comptée dans `limits.consultations`. Un service absent, un secret ou un outil
de la machine : `impossible`.

### 3.3 Un schéma de livrable

Un fichier JSON Schema écrit en YAML. Il décrit la **forme** d'un livrable structuré ; le programme y ajoute
ses contrôles propres (cohérence avec le dépôt, remarques qui citent le diff).

---

## 4. Les règles

1. **Le programme décide, jamais le modèle.** Un nœud ne réussit que si son livrable est vérifié par le
   programme.
2. **Un avis peut renvoyer au travail, jamais conclure seul.** Un `verdict` `a_corriger` ou `a_clarifier`
   renvoie au travail ; un `verdict` qui accepte ne vaut que si les vérifications du projet passent aussi.
5. **Le besoin appartient à l'utilisateur.** Un agent qui hésite sur le sens de la tâche pose une question ;
   il ne devine pas.
3. **Le contrat appartient au programme.** Un rôle précise des consignes ; il ne change pas ce qui est vérifié.
4. **Tout est borné.** Tours par nœud, allers-retours et consultations du correcteur : un cycle qui
   n'aboutit pas s'arrête en échec.

---

## 5. État actuel

- La bibliothèque est publiée dans le plugin `forge@claude-forge`, version `0.6.0` (2026-10-24 : l'orchestrateur délègue aussi un epic, avec son contexte et le classement de ses tickets ; 0.5.0, 2026-10-23 : rôle `orchestrateur`, pour `agent orchestre` ; 0.4.1, 2026-10-20 : catalogue renommé `claude-forge`, anciennement `dotfiles` ; 0.4.0, 2026-10-19 : nœud `tests` du `tester`, livrable `rouge`, dans le cycle `developpement`).
- agent-engine la trouve au lancement (`claude plugin list --json`) et y lit les **rôles** (`agent run`), les
  **cycles** et les **schémas** (`agent cycle`).
- `agent cycle` exécute les quatre livrables : `fichiers`, `rouge`, `document` et `verdict`. Le livrable
  `rouge` demande `test_files` dans le profil du projet.

---

## 6. À faire dans claude-forge

1. Relire les rôles et les cycles, et les ajuster : ce sont des propositions.
2. Une modification de la bibliothèque est publiée par une release (Release Please, voir `README.md`), puis
   `install.ps1` / `install.sh` : agent-engine verra la nouvelle version au lancement suivant.

---

## 7. À faire dans agent-engine

Pour mémoire ; c'est agent-engine qui porte ces travaux :

Les livrables et la reprise d'un cycle interrompu sont faits (2026-10-19). Reste l'orchestrateur (palier 3).
