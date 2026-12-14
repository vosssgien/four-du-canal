# Contexte du projet

## Objectif
Exercice Uncode School. Aider Le Four du Canal, pâtisserie indépendante, à organiser un concours amateur (samedi 2 janvier 2027, calendrier fictif) pour se faire connaître des jeunes du quartier : environ 50 inscrits, 60 au plus. Utilisateurs : la propriétaire (Mme Passion), Anne (responsable de boutique), les deux pâtissiers jurés, les candidats et le public.

## Périmètre
Niveau 3 du brief, détaillé dans la note de cadrage (section 5).
- **Inclus :** page séparée du concours reliée au site WordPress existant par un lien ; inscription en ligne (déclarations sur l'honneur, question « Comment avez-vous connu Le Four du Canal ? ») ; registre unique des inscrits avec saisie par Anne des inscriptions caisse et téléphone, plafond de 60 et doublons ; grille de notation pour 3 jurés (3 critères sur 10) avec calcul du classement ; e-mails de confirmation et de rappel en mode simulé ; publication du classement validé (prénom + initiale).
- **Exclu :** refonte du site existant, vérification d'identité ou d'âge, liste d'attente automatisée, gestion des contestations dans l'outil, envoi réel d'e-mails, paiement, suivi de fréquentation en boutique.

## Stack technique
Choisie en phase 0 le 2026-12-14 (voir DECISIONS.md). Recommandation de la note de cadrage : no-code total (budget de quelques centaines d'euros, mise en ligne sous une semaine, pas de technicien).
- Page : HTML / CSS statique sur Cloudflare Pages (gratuit), reliée au dépôt GitHub
- Formulaires : Tally (gratuit) pour l'inscription et la notation des jurés ; registre et classement : Airtable (gratuit, données aux États-Unis, annoncé)
- E-mails simulés : champs calculés Airtable, sans envoi ni automatisation

## Commandes utiles
| Action | Commande |
|---|---|
| Installer | |
| Lancer | En ligne : https://four-du-canal.pages.dev (déploiement automatique à chaque push sur `main`, dossier `src/`) |
| Tester | |
| Build | |

## Liens
- Brief Notion : https://app.notion.com/p/CAS-PRATIQUE-LE-FOUR-DU-CANAL-43212a5f51a98381bd7d01f38fb80893 (copie dans `docs/brief/`)
- Entretien simulé : `docs/brief/entretien-simule-2026-12-14.md` (source de référence)
- Note de cadrage (Notion, livrable) : https://app.notion.com/p/43612a5f51a981b19907e273a8c41086 (dans Formation Uncode School > Le Four du Canal)
- Projet voisin réutilisable : `Projets/crossfit-maignon` (landing + inscriptions + classement)
