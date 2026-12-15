# Entretien de validation (simulé), 2026-12-15

**Validation simulée : entretien d'exercice, réponses données par Claude en jeu de rôle (Mme Passion), questions posées par Pierre.** Personnes, adresse et dates fictives. Ce fichier ne modifie pas le brief : il s'ajoute aux pièces d'origine.

## Réponses de Mme Passion

1. **Date, heure, adresse** : samedi 2 janvier 2027, de 9 h à 12 h 30 environ (annonce du classement en fin de matinée). Le Four du Canal, 14 quai du Canal (adresse fictive). Les candidats entrent par la porte du fournil, pas par la boutique.
2. **Création apportée ou faite sur place** : apportée, déjà faite. Pas d'accès aux fours. Une seule création par personne, assez grande pour 3 jurés, avec la liste des ingrédients posée à côté (allergènes, fruits à coque). Pas de chaîne du froid sur place. Le plafond de 60 vient de la place sur les tables et pour circuler.
3. **« La région »** : le département. Simple déclaration, pas de justificatif. Elle demande un champ **code postal** pour savoir d'où viennent les inscrits ; Pierre accepte, en champ **facultatif**.
4. **Public** : pas de public dans le fournil le matin (huis clos). Familles et amis bienvenus vers midi pour l'annonce, dans la boutique et sur le quai, café offert. Le public ne goûte pas les créations.
5. **Accord de publication** : facultatif. Sans accord, le candidat apparaît sous son numéro (« Candidat n° 23 »).
   **Photos** (soulevé par elle) : accord distinct et facultatif pour être pris en photo et publié par la boutique. Sans accord, seule la création est photographiée. Photos de la foule seulement de loin, personne reconnaissable.
6. **Notation anonyme** : oui, par numéro. Étiquette avec le numéro et la liste d'ingrédients, sans nom. Anne garde la correspondance numéro / nom jusqu'à la fin des notes. Numéro **attribué dès l'inscription** (choix de Pierre), y compris pour les inscriptions en caisse ou par téléphone. Un numéro libéré par un désistement n'est jamais redonné.
7. **Lots** : 1er : une matinée au fournil avec l'équipe, un bon d'achat de 50 €, et sa création vendue une semaine en boutique avec son prénom (avec son accord pour la recette et le prénom, réglé le jour J). 2e : bon de 30 €. 3e : bon de 20 €. Tous les candidats : une viennoiserie et un mot de remerciement.
8. **Contact données personnelles** : la propriétaire, par l'e-mail de la boutique et à l'adresse de la boutique. Sur la page : adresse fictive non routable (`contact@le-four-du-canal.example`). Procédure de suppression proposée par Pierre et acceptée (vérifier l'identité, effacer partout dont le cahier, numéro à la place du nom dans le classement si demandé, noter la date, confirmer par écrit, répondre sous un mois). Elle demande **une fiche d'une page avec captures** pour le faire dans l'outil.
9. **Page séparée** : acceptée, avec son nom, son logo et ses couleurs (elle envoie logo et photos). Bouton sur son site : le proche ne vient que le dimanche (20/12, après la mise en ligne du 18/12). Elle l'appelle pour qu'il le pose dans la semaine ; en attendant, lien sur Instagram et affiche avec QR code à la caisse dès le 18.
10. **Règles** : les 3 critères ont le même poids ; note finale = moyenne des 9 notes ; égalité départagée par l'originalité ; si l'égalité persiste, ex aequo et lot partagé. Une seule catégorie.
11. **Liste d'attente** : pas de liste d'attente, mais une place libérée par un désistement peut être redonnée à la main par Anne.
12. **E-mails** : simulés. Elle demande où les candidats verront leur numéro, puisqu'aucun e-mail n'est reçu.
13. **Inscriptions en caisse et par téléphone** : continuent ; Anne les saisit dans l'outil, cahier compris. **12 noms dans le cahier** (comptés par elle le 14/12).

## Hypothèses de la note de cadrage (section 8)

| Hypothèse | Résultat |
|---|---|
| Concours le samedi 2 janvier 2027 au matin (haute) | Validée (9 h à 12 h 30) |
| Page séparée reliée par un lien (haute) | Validée (nom, logo, couleurs) |
| Le responsable du site peut ajouter un lien (haute) | Validée avec réserve : le proche, à appeler ; date non garantie avant le 18/12, secours Instagram + affiche QR |
| Anne saisit les inscriptions caisse et téléphone (haute) | Validée, cahier compris (12 noms) |
| Prénom + initiale, avec accord (haute) | Validée, numéro si refus |
| Même poids, moyenne des 9 notes (haute) | Validée |
| Égalité départagée par l'originalité (moyenne) | Validée, puis ex aequo et lot partagé |
| Une seule catégorie (moyenne) | Validée |
| Pas de liste d'attente (moyenne) | Modifiée : place libérée redonnée à la main par Anne |
| E-mails simulés suffisants (moyenne) | Validée, mais le numéro doit être visible ailleurs |
| Déclaration sur l'honneur suffit (basse) | Validée (pas de justificatif) |
| Ouvert à toute la région (basse) | Précisée : le département |

## Points ouverts pour la phase 4 (architecture)
- Où le candidat voit-il son numéro, sans e-mail réel ?
- Comment Anne redonne-t-elle une place libérée, alors que Tally ferme au 60e envoi ?
- Durée de conservation de 3 mois : non posée, reste proposée.
- Adresse du site WordPress : non donnée.
