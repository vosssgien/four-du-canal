# Conventions

## Nommage
- Fichiers et dossiers : `kebab-case`, sans espaces ni accents
- Variables et fonctions : selon l'usage du langage (camelCase en JS/TS, snake_case en Python)
- Noms explicites : pas d'abréviations obscures

## Code
- Une fonction = une responsabilité
- Pas de code mort ni de code commenté laissé « au cas où »
- Pas de secrets (mots de passe, clés API) dans le code : utiliser un fichier `.env` non versionné
- Les commentaires expliquent le **pourquoi**, pas le **quoi**

## Structure
- Pas de fichiers temporaires ou de brouillons à la racine du projet
- Les fichiers générés (build, cache, dépendances) sont exclus de git via `.gitignore`

## Git
- Messages de commit courts et explicites, au présent (« Ajoute la page de connexion »)
- Un commit = un changement cohérent
- Travailler sur une branche pour toute fonctionnalité non triviale

## Spécifique au projet
<!-- Ajouter ici les règles propres à ce projet. -->
