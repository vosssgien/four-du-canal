# four-du-canal — consignes pour Claude Code

Les règles générales (rôles des agents, vérification, langue) sont dans `Projets/CLAUDE.md`. Ce fichier ajoute les règles propres à ce projet.

## Avant d'agir
- Lire `docs/PLAN.md` et `docs/DECISIONS.md`, puis `docs/TODO.md` et la dernière entrée de `docs/JOURNAL.md`.
- **Ne jamais coder sans plan validé** : tant que `docs/PLAN.md` n'est pas validé par Pierre, ne pas écrire de code.
- Ne pas créer `src/` avant la phase de build.

## Pendant le travail
- Respecter `docs/CONVENTIONS.md` ; noter chaque choix structurant dans `docs/DECISIONS.md`.
- **Mettre à jour le `.gitignore` dès que la stack est choisie** (dépendances, fichiers de build, caches), puis à chaque nouvel outil.
- Le brief du client (`docs/brief/`) ne se modifie jamais : c'est la source d'origine.
- La maquette validée va dans `docs/design/` et sert de référence pour le build.

## Versioning
- Ce dossier est un dépôt Git, relié à un dépôt GitHub **privé** du même nom (jamais public).
- **Un commit + push à chaque phase de `docs/PLAN.md` validée par Pierre**, message clair en français (ex. « Phase 2 : copywriting validé »).
- Ne jamais versionner de mots de passe, clés ou fichiers `.env` : vérifier `git status` avant chaque commit.

## Fin de tâche
Mettre à jour `docs/TODO.md`, `docs/ARCHITECTURE.md` si la structure a changé, la durée réelle dans `docs/PLAN.md`, l'état du projet dans `Projets/README.md`, et ajouter une entrée dans `docs/JOURNAL.md`.

## Documentation (`docs/`)
| Fichier | Contenu | Quand le mettre à jour |
|---|---|---|
| CONTEXTE.md | Objectif, périmètre, stack, commandes utiles | Au démarrage, puis si le projet change de cap |
| ARCHITECTURE.md | Structure des dossiers, modules, flux de données | Dès qu'un module ou un dossier est ajouté, déplacé ou supprimé |
| CONVENTIONS.md | Règles de nommage, style, structure, git | Quand une nouvelle règle est adoptée |
| DECISIONS.md | Journal des choix techniques et leur raison | À chaque choix structurant |
| PLAN.md | Phases, résultat attendu et durée estimée, risques | À la création, puis à la fin de chaque phase (durée réelle) |
| TODO.md | Tâches en cours, à faire, faites | À chaque tâche commencée ou terminée |
| JOURNAL.md | Résumé de chaque session de travail | En fin de session |
| brief/ | Brief original du client, tel quel | Jamais modifié |
| design/ | Maquette validée | Quand la maquette est validée |

Règle d'or : si une information n'est que dans la conversation, elle sera perdue. Elle doit finir dans `docs/`.
