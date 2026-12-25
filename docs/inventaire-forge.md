# Inventaire de forge : rôles, cycles, skills

2026-12-24 — document de travail, lu dans `claude-forge` (branche `develop`).

Cible : **un rôle** est une posture d'action, sans savoir technique ; **une skill** est un savoir (fondamental ou
technique) ; **un cycle** enchaîne des nœuds, chacun = un rôle + les skills qu'il applique.

---

## 1. Ce qui existe aujourd'hui

### Les rôles (12, dans `claude/roles/`)

| Rôle | Posture | Savoir qu'il contient (à extraire) | Devient |
|---|---|---|---|
| `architect` | concevoir, rendre un plan | preuve par test « qui exécute vraiment l'extérieur » ; documentation à prévoir ; règles d'une question claire | rôle **concepteur** |
| `concepteur-infra` | concevoir, rendre un plan | Ansible déclaratif (un état = un rôle, tout ce qui varie est une variable, aucune étape manuelle, pas de shell, un contrôle par étape) ; version exacte ; documentation d'un rôle Ansible ; règles d'une question claire (copie) | rôle **concepteur** + skills **ansible-declaratif**, **versions-epinglees** |
| `tester` | écrire les tests | **le TDD sans le nom** : test qui échoue d'abord, un test par comportement, ne jamais affaiblir un test, tests existants intouchables | rôle **auteur** (étape `tests`) + skill **tdd** |
| `coder` | écrire jusqu'au vert | « écrire des tests qui prouvent la tâche » (recouvre le TDD) ; tests existants intouchables | rôle **auteur** |
| `auteur-infra` | écrire jusqu'au vert | idempotence, `changed_when`, `no_log`, un contrôle par état, aucun secret, pas de shell, outils d'essai intouchables | rôle **auteur** + skill **ansible-declaratif** |
| `redacteur` | écrire jusqu'au vert | rédaction d'un article Markdown | rôle **auteur** + skill **redaction-article** |
| `reviewer` | relire, rendre un verdict | grille : besoin, preuve, risques, règles et documentation ; règles d'une question claire (copie) | rôle **relecteur** + skill **grille-de-relecture** |
| `relecteur-infra` | relire, rendre un verdict | grille à 6 axes : besoin, preuve, sécurité, machine réelle, règles et documentation, forme des fichiers ; question claire (copie) | rôle **relecteur** + skills **grille-de-relecture**, **ansible-declaratif** |
| `relecteur` | relire, rendre un verdict | grille d'un article : fond, clarté, ton | rôle **relecteur** + skill **redaction-article** |
| `correcteur` | diagnostiquer, prescrire | — | inchangé |
| `livreur` | livrer (commit, conflits) | — | inchangé |
| `orchestrateur` | découper, déléguer | — | inchangé |

Constat : 12 rôles pour **6 postures** (concevoir, tester, écrire, relire, corriger, livrer, plus découper). Les
variantes `-infra` et l'article ne diffèrent que par le savoir. Les « règles d'une question claire » sont recopiées
dans quatre rôles.

### Les cycles (5, dans `claude/cycles/`)

| Cycle | Enchaînement | Concept porté sans le nom | Devient |
|---|---|---|---|
| `developpement` | concevoir → tests → code → relire | **TDD** (le nœud `tests` doit rendre rouge) ; il manque l'étape *refactor* | cycle **code-tdd** : nœuds avec skills `tdd`, `solid`, `architecture-en-couches` |
| `infrastructure` | concevoir → écrire → relire | Ansible déclaratif ; aucune stratégie d'essai (machine, ordre, réutilisation) | cycle nommé d'après ce qu'il fait (Ansible, Kubernetes), avec skill **strategie-d-essai** |
| `infrastructure-court` | écrire → relire | idem, sans conception ; publié seulement sur `develop` | même cycle, sans le nœud de conception |
| `integration` | écrire → relire | tests d'intégration de la Story | cycle **integration**, skill **pyramide-des-tests** |
| `article` | rédiger → relire | rédaction | inchangé, skills explicites |

Le nom « infrastructure » est trop large : ces cycles font de l'Ansible et des manifests Kubernetes.

### Les skills (dans `claude/skills/`) et les commandes

| Élément | Ce que c'est | Utilisé par les agents ? |
|---|---|---|
| `skills/fiches-dotnet` | fiches de révision .NET pour l'humain (architecture, patterns, tests, sécurité…) | non |
| `commands/arch-check` | vérification SOLID, couches, conventions | non : lancé à la main, aucun cycle ne l'appelle |
| `commands/git-setup*`, `audit-prompts` | commandes Claude Code pour l'humain | non |

**Aucune skill n'est donnée aux agents aujourd'hui.** agent-engine lance ses agents sans les réglages de Claude Code
(`setting_sources=[]`) : une skill de forge ne leur parvient que si le moteur la leur donne. Ce mécanisme est
décidé dans agent-engine, pas codé.

### Les concepts logés hors de forge

| Où | Ce qui y est |
|---|---|
| specbook, `standards/analysis-format.md` | « Type d'architecture » : `layered`, `hexagonal`, `microservices`, `monolith`, `pipeline`, `library`, et les couches |
| planforge, `standards/context-format.md` | `context/architecture/` : les couches et **qui a le droit de dépendre de quoi** ; `conventions/` |

À séparer : la **définition** du concept (ce qu'est une architecture en couches, hexagonale…) va dans une skill de
forge ; le **choix du projet** (il est en couches, voici ses couches) reste un fait du projet. Où vit ce choix :
décision à prendre.

---

## 2. Les concepts à ajouter (que le projet n'a pas encore)

Les trois premiers de chaque liste sont ceux qui auraient évité des problèmes du premier epic.

### Code

- **TDD complet** : rouge → vert → *refactor* (l'étape de remaniement manque au cycle) ; tests ajoutés pour les cas
  découverts en route (exceptions, cas limites).
- **Pyramide des tests** : beaucoup de tests unitaires, moins d'intégration, peu de bout en bout ; chacun a son
  moment dans le cycle.
- **Couverture** : un seuil (80 % est courant) mesuré, non une promesse ; la couverture des branches plutôt que
  des lignes.
- **SOLID**, **architecture en couches**, **hexagonale** (ports et adaptateurs) — déjà définis ailleurs, à
  rapatrier.
- **Doublures de test** : mock, stub, fake ; quand en utiliser, quand tester le vrai (base, réseau).
- **Clean Code** : nommage, fonctions courtes, une responsabilité ; **DRY, KISS, YAGNI**.
- **Gestion des erreurs** : *fail fast*, exceptions typées, pas d'erreur avalée.
- **Patrons de conception** et **catalogue de remaniements** (refactoring).
- **Sécurité applicative** : OWASP Top 10, validation des entrées, secrets.
- **Observabilité** : journaux structurés, métriques.
- **Versions** : SemVer, Conventional Commits, dépendances épinglées.

### Infrastructure (Ansible, Kubernetes)

- **Stratégie d'essai d'infrastructure** : étages statiques (lint, `yamllint`, validation des manifests par
  schéma), rendu, essai des rôles (Molecule), puis **cluster d'essai gardé** (une machine ou un cluster léger
  `k3d`/`kind` créé une fois) où chaque essai déploie le service **dans un namespace**, le teste, puis **retire le
  service** ; une machine neuve seulement en fin d'epic. C'est exactement ce qui a manqué.
- **Miroir d'images** (registre cache) : un essai complet passait l'essentiel de son temps à retélécharger.
- **Idempotence et convergence**, **dérive** (*drift*) : rejouer ne change rien, l'état réel revient à l'état décrit.
- **Infrastructure immuable** (*cattle, not pets*) : on remplace, on ne répare pas à la main.
- **GitOps** : l'état voulu est dans Git, un outil le fait converger (Argo CD, Flux).
- **Environnements** : éphémère ou persistant, parité entre essai et production, promotion d'un étage à l'autre.
- **Kubernetes** : sondes (*liveness*, *readiness*, *startup*), *requests/limits*, namespaces, RBAC au moindre
  privilège, NetworkPolicies, secrets externes, volumes (PV, PVC, StorageClass), Helm ou Kustomize, mise à jour
  progressive et retour arrière, PodDisruptionBudget.
- **Sauvegarde et restauration** : règle 3-2-1, **restauration testée**, RPO et RTO (perte et durée acceptables).
- **Chaîne d'approvisionnement** : images épinglées par empreinte (*digest*), analyse de vulnérabilités.
- **Application 12 facteurs** : configuration par l'environnement, processus sans état, journaux en flux.

### Transverses (gestion du travail)

- **Definition of Ready** : un ticket n'entre dans un epic que s'il est prêt (critères testables, dépendances
  connues, preuve possible sur l'environnement d'essai). C'est le contrôle qui a manqué en amont.
- **Definition of Done** : ce qui doit être vrai pour qu'un ticket soit fini (tests, documentation, relecture).
- **Critères d'acceptation testables** : forme *Étant donné / Quand / Alors* (BDD).
- **ADR** (Architecture Decision Record) : une décision, son contexte, ses conséquences — le format de
  `decisions.md`, à donner aux agents.
- **Intégration continue** et stratégie de branches (trunk-based, branches courtes).

---

## 3. Comment passer de l'existant à la cible

1. **Mécanisme des skills dans agent-engine** (préalable) : un nœud de cycle déclare ses skills, le moteur les
   donne à l'agent avec son rôle. Sans lui, rien de ce qui suit n'atteint un agent.
2. **Extraire le savoir des rôles** vers des skills, ligne à ligne (tableau du §1) : `tdd`, `ansible-declaratif`,
   `grille-de-relecture`, `poser-une-question`, `versions-epinglees`, `redaction-article`.
3. **Réduire les rôles** aux postures : concepteur, auteur, relecteur, correcteur, livreur, orchestrateur.
4. **Réécrire les cycles** : chaque nœud nomme son rôle et ses skills ; renommer les cycles d'après ce qu'ils font ;
   ajouter l'étape *refactor* au cycle TDD.
5. **Écrire les skills nouvelles** (§2), en commençant par celles qui règlent le premier epic : stratégie d'essai
   d'infrastructure (cluster gardé, namespace, retrait du service), miroir d'images, Definition of Ready.
6. **Rapatrier les définitions** de specbook et planforge (types d'architecture, couches) dans des skills ;
   specbook et planforge ne gardent que le choix du projet.

## 4. Ce qui est décidé (2026-12-24)

### La structure

- **Rôle** = qui agit (une posture, sans savoir technique). **Skill** = ce qu'il faut savoir. **Cycle** = les étapes
  dans l'ordre : pour chacune, un rôle, ses skills, le livrable que le programme vérifie, les outils permis et
  l'étape suivante selon le résultat.
- Le **programme** agent-engine suit le cycle. À chaque étape, il crée un agent (une session Claude) : d'abord les
  consignes (rôle + skills de l'étape + règles du projet), puis la tâche (ticket, contexte de l'epic, ce que les
  étapes précédentes ont produit). La session se ferme à la fin de l'étape.
- Le choix des skills appartient au **cycle**, jamais au rôle ni à l'orchestrateur.

### Les rôles

| Aujourd'hui | Devient | État |
|---|---|---|
| `architect`, `concepteur-infra` | **concepteur** | décidé |
| `coder`, `auteur-infra`, `redacteur` | **auteur** | décidé |
| `tester` | **supprimé** : l'étape `tests` est tenue par l'auteur avec la skill `tdd` ; la contrainte (seuls des tests, qui échouent) reste portée par l'étape, dans une session distincte de celle du code | décidé |
| `reviewer`, `relecteur-infra`, `relecteur` | **relecteur** | décidé |
| `correcteur`, `livreur`, `orchestrateur` | inchangés | décidé |

### Les cycles

| Aujourd'hui | Devient | Changement |
|---|---|---|
| `developpement` | **code** | ajout d'une étape `remaniement` (le *refactor* du TDD) ; skills par étape |
| `infrastructure` | **ansible** | skills `ansible-declaratif`, `strategie-d-essai` |
| `infrastructure-court` | **ansible-court** | publié dans forge ; la copie gardée par le projet d'essai est retirée |
| `integration` | **integration** | skills par étape |
| `article` | **article** | skills par étape |

### La chaîne des briques

- Tout projet, nouveau ou en cours, d'où qu'il vienne, passe par specbook, puis planforge, puis agent-engine.
  Chaque nouvelle fonctionnalité repasse par specbook.
- agent-engine ne travaille que sur un projet structuré par planforge (`context/`, `tasks/`, Jira) : pas de tickets
  écrits à la main.
- planforge ne part que d'un `docs/` validé ; sans lui, `bootstrap` s'arrête et indique la commande specbook.
- Un projet déjà en cours entre par specbook : ce qui existe est déposé dans `knowledge/inbox/`.

### Abandonné

- Les fichiers `docs/contrat.md` par brique : les contrats existent déjà (`contrat-taches` d'agent-engine,
  `BIBLIOTHEQUE-AGENT-ENGINE.md`, `schemas/`).
- Faire accepter à agent-engine des tickets qui ne sortent pas de planforge.

---

## 5. Les travaux, brique par brique

### agent-engine

1. **Le mécanisme des skills** (préalable à tout le reste) : un champ `skills` dans une étape de cycle (`CycleNode`,
   `domain/models.py`, qui refuse aujourd'hui tout champ inconnu) ; le programme lit chaque skill dans forge et
   l'ajoute aux consignes de l'agent de l'étape.
2. **L'étape `remaniement`** du cycle `code` : un nouveau type de livrable (le code change, les tests restent verts
   et intacts), ou le livrable `fichiers` avec cette contrainte.
3. **Les cycles renommés** : les projets qui citent un ancien nom (`cycle:` dans `agent.yaml`) reçoivent le nouveau ;
   l'ancien nom est refusé avec un message qui donne le nouveau, ou accepté un temps comme alias.
4. **Les corrections du bilan**, déjà écrites dans sa feuille de route : reprise d'après le disque, plafonds par
   unité de coût, une action par nature de panne, question « à clarifier » qui part vraiment, trois niveaux de
   vérification, relecture qui garde ses verdicts, protection des contrôles par lignes, battement et durées
   mesurées, tests en parallèle.
5. **À relire dans sa feuille de route** : « Rendre les décisions du contrat dans le ticket » et « La carte du
   ticket donne `docs/architecture/` » supposaient planforge facultatif. Avec la chaîne obligatoire, elles
   redeviennent justes ; les vérifier.

### claude-forge

1. **Extraire le savoir des rôles vers des skills** (tableau du §1) : `tdd`, `ansible-declaratif`,
   `grille-de-relecture` (commune, plus une partie par domaine : code, Ansible, article), `poser-une-question`
   (aujourd'hui recopiée dans quatre rôles), `versions-epinglees`, `redaction-article`.
2. **Réduire les rôles** aux postures (tableau ci-dessus) et supprimer les variantes.
3. **Réécrire les cycles** avec leurs nouveaux noms et les skills de chaque étape ; ajouter `remaniement` au cycle
   `code` ; publier `ansible-court`.
4. **Écrire les skills nouvelles** (§2), dans cet ordre : stratégie d'essai d'infrastructure (cluster gardé,
   service déployé dans un namespace, testé puis retiré, machine neuve seulement en fin d'epic), miroir d'images,
   Definition of Ready, puis les fondamentaux du code (SOLID, architecture en couches, pyramide des tests,
   doublures, Clean Code, gestion des erreurs).
5. **Rapatrier les définitions** des types d'architecture et des couches, aujourd'hui dans specbook et planforge.
6. **Les corrections du bilan**, déjà écrites dans sa feuille de route : l'auteur connaît la grille qui le juge, la
   phrase commune sur le contrôle d'origine, la relecture qui converge, un contrat de bibliothèque qui ne casse pas
   à chaque ajout. Elles se placent désormais dans les skills et les rôles réduits.
7. **Version** : renommer des rôles et des cycles casse les projets et agent-engine ; c'est une nouvelle série du
   plugin, publiée par Release Please (jamais de `version` écrite à la main), avec agent-engine réglé dessus.

### specbook

1. Une commande qui remplit `knowledge/inbox/` à partir d'un projet existant (README, documents, structure du code,
   configuration).
2. Une forme de `docs/` pour l'infrastructure (aujourd'hui pensée pour une application).
3. Les types d'architecture restent un **choix** du projet ; leur définition part dans forge.

### planforge

1. `bootstrap` refuse un projet sans `docs/` validé, et dit la commande specbook à lancer.
2. Les couches de `context/architecture/` restent le **choix** du projet ; leur définition part dans forge.

(Leurs feuilles de route ont été remises à leur état d'avant le report du bilan ; ces points sont à y écrire.)

### Foundation et agentic-os

- La règle de la chaîne (§4) dans la documentation de Foundation et dans `Organisation\decisions.md`.
- Les décisions du 2026-12-24 dans `decisions.md` : autonomie bornée, machine d'essai commune, `executant: humain`,
  question imprévue, chaîne obligatoire, structure rôle / skill / cycle.

---

## 6. Tranché ensuite (2026-12-24)

1. **Le rôle testeur est supprimé** : six rôles (concepteur, auteur, relecteur, correcteur, livreur, orchestrateur).
2. **Le choix du projet vit dans `docs/architecture/`** (specbook), validé par Maxime : son type d'architecture,
   sa stratégie d'essai, les skills qu'il demande. planforge le reporte dans `context/`, `agent init` le traduit en
   profil. Une seule source, en amont.
3. **Une skill est un dossier avec un `SKILL.md`** (nom, description, puis le contenu), fichiers annexes permis :
   le format des skills de Claude Code, déjà utilisé par forge.
4. **Les commandes pour l'humain restent** ; le contenu d'`arch-check` (SOLID, couches) devient aussi une skill
   donnée au concepteur et au relecteur, pour n'avoir qu'une définition.

## 7. Fait ensuite (2026-12-25) : la bibliothèque passe dans agent-engine

1. **Rôles, cycles, schémas et skills des agents quittent claude-forge** : ils sont dans
   `Foundation/briques/agent-engine/src/agent_engine/bibliotheque/` (`roles/`, `cycles/`, `schemas/`,
   `agent-skills/<nom>/SKILL.md`), lus directement dans le paquet. Plus d'appel à `claude plugin list`, plus de
   série de forge à suivre ; la clé `plugin` d'`agent.yaml` est refusée. La version de la bibliothèque est celle
   d'agent-engine (2.0.0, changement cassant). claude-forge ne garde que les commandes et les skills des sessions
   Claude Code de Maxime.
2. **Six rôles** (concepteur, auteur, relecteur, correcteur, livreur, orchestrateur) et **cinq cycles** (`code`,
   `ansible`, `ansible-court`, `integration`, `article`). Un ancien nom est refusé avec le nouveau.
3. **Six skills d'agent**, extraites des anciens rôles : `poser-une-question`, `tdd`, `ansible-declaratif`,
   `relecture-ansible`, `versions-epinglees`, `redaction-article`. Chaque nœud de cycle nomme les siennes.
   Le dossier s'appelle `agent-skills/` pour ne pas se confondre avec `.claude/skills/`, que Claude Code charge
   dans les sessions de l'utilisateur.
4. **`update.py`**, à côté d'`install.py` : met à jour une installation placée sur une version publiée (relit les
   versions, montre le CHANGELOG, avertit d'une version majeure, demande, puis réinstalle). Sur une branche, il ne
   fait rien.

Restent des §5 : l'étape `remaniement`, les skills nouvelles (§2), la grille de relecture commune, la skill
`arch-check`, les points de specbook, planforge et Foundation, et l'adaptation des projets qui citent encore la clé
`plugin` ou un ancien nom.

## 8. Plus tard

- Le ménage des dossiers `docs/` (documents périmés ou sans usage).
- L'envoi des feuilles de route dans un projet Jira central (epics, stories, bugs liés aux problèmes des projets).
