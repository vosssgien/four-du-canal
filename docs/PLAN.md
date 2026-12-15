# Plan de réalisation

État : **validé par Pierre le 2026-12-14.** Phase en cours : 3 (maquette)

## 1. Principe technique
Niveau 3 du brief, en no-code (recommandation de la note de cadrage). Proposition de stack, proche de celle de `crossfit-maignon` pour réutiliser ce qui a marché :
- **Page du concours** : HTML / CSS statique, hébergée gratuitement sur Cloudflare Pages et reliée au dépôt GitHub. Le site WordPress de la cliente n'y renvoie que par un lien.
- **Inscription** : formulaire Tally (gratuit) intégré à la page, envoyé vers le registre ; fermeture au 60e inscrit et blocage des doublons réglés dans Tally.
- **Notation** : un formulaire Tally par juré, protégé par mot de passe, envoyé vers la table des notes. Les jurés n'ouvrent jamais Airtable (phase 0 : pas de droits par juré dans Airtable gratuit).
- **Registre et classement** : Airtable (offre gratuite, 3 éditeurs : Mme Passion, Anne, le responsable du site). Une table des inscrits (saisie par Anne possible), une table des notes (une fiche par candidat et par juré, 3 critères), un classement calculé, une vue publique partagée (prénom + initiale, rang, note), téléchargement CSV désactivé.
- **E-mails simulés** : des champs calculés (formules) dans la table des inscrits donnent, pour chaque e-mail, le contenu, le déclencheur et le destinataire ; une vue liste les rappels de la veille. Aucune automatisation (quota gratuit de 100 exécutions par mois insuffisant), rien n'est envoyé, et c'est affiché clairement.

**Phase 0 terminée le 2026-12-14** : résultats et sources dans DECISIONS.md.

À vérifier en phase 0, avant de s'engager (sur les sites officiels) :
1. fermeture du formulaire Tally au 60e inscrit dans l'offre gratuite ;
2. envoi Tally vers Airtable dans l'offre gratuite ;
3. droits par juré dans les interfaces Airtable gratuites ;
4. vue publique Airtable limitée à certains champs (prénom, initiale, rang, note) ;
5. quota d'exécutions des automatisations Airtable gratuites par mois, comparé au besoin (environ 60 confirmations et 60 rappels simulés, plus les tests) ;
6. données personnelles chez les prestataires (Tally, Airtable, Cloudflare) : usage autorisé pour des noms, e-mails et téléphones, contrat de sous-traitance (DPA) disponible, lieu d'hébergement des données et encadrement des transferts hors UE. Ce point peut changer le choix d'outil.

## 2. Phases

Chaque phase se termine par un résultat **vérifiable** (test, rendu, démonstration).

| Phase | Contenu | Terminé quand | Durée estimée |
|---|---|---|---|
| 0 | **Choix des outils.** Vérifier les six points ci-dessus sur les sites officiels ; Pierre valide la stack. | Stack inscrite dans DECISIONS.md, avec le résultat de chaque vérification et sa source | ~45 min, **réel ~30 min** (2 lecteurs en parallèle + contrôle des points décisifs). **Terminée le 2026-12-14** : stack validée par Pierre, avec 2 changements (notation par Tally, e-mails par formules) |
| 1 | **Environnement.** Hébergement relié au dépôt, page vide en ligne. | Une URL affiche une page vide, déployée depuis `main` | ~15 min (+ connexion de Pierre à Cloudflare), **réel ~15 min**. **Terminée le 2026-12-14** : https://four-du-canal.pages.dev |
| 2 | **Textes.** Présentation du concours, conditions, déroulé, jury et critères, infos pratiques, mentions RGPD, avec les inconnues marquées « à confirmer ». | Validation écrite de Pierre (`docs/textes.md`) | ~30 min (+ relecture), **réel ~30 min**. **Terminée le 2026-12-14** |
| 3 | **Maquette.** Page mobile et ordinateur, parcours d'inscription, écran de confirmation. **Prérequis :** réponse de Mme Passion sur la page séparée reliée par un lien (proposition de la note, section 5), car une page intégrée à WordPress change la maquette. | Validation écrite de Pierre, maquette dans `docs/design/` | ~45 min (+ relecture) |
| 4 | **Architecture.** Tables et champs, qui voit quoi (section 3 de la note), règles de calcul (moyenne, ex-aequo par l'originalité), critères d'acceptation par vue. | `docs/ARCHITECTURE.md` rempli et validé par Pierre | ~45 min (+ relecture) |
| 5 | **Niveau 1 : page + inscription.** Création du registre Airtable (table des inscrits, champs définis en phase 4), intégration de la page, formulaire Tally branché sur cette table, contrôles des champs, retour clair après envoi, plafond de 60. **Prérequis bloquant :** les hypothèses hautes de la note (section 8) sont validées par Mme Passion (validation simulée : entretien d'exercice, réponses données par Claude en jeu de rôle). | Critères d'acceptation de la page et du formulaire validés sur mobile et ordinateur ; les inscriptions de test arrivent bien dans la table des inscrits | ~1 h 45 |
| 6 | **Niveau 2 : gestion, notation, classement.** Sur le registre créé en phase 5 : saisie par Anne des inscriptions caisse et téléphone, repérage des doublons ; table des notes, formulaires Tally des jurés (un par juré, mot de passe), calcul, vue publique du classement. | Un concours test (5 candidats fictifs, 3 jurés) donne un classement juste, vérifié à la main ; le lien public du classement, ouvert en navigation privée, n'affiche que prénom, initiale, rang et note (aucune coordonnée, aucune note par juré) | ~1 h 15 |
| 7 | **Niveau 3 : e-mails simulés.** Confirmation à l'inscription, rappel la veille, par champs calculés dans Airtable (sans automatisation) et vue des rappels de la veille. | Pour chaque e-mail : contenu, déclencheur et destinataire visibles, mention « simulé » | ~45 min |
| 8 | **Conformité et vérifications.** RGPD, accessibilité, éco-conception ; 2 ou 3 vérifications du parcours et des cas d'erreur, avec résultats. | Liste de contrôle cochée, résultats notés dans `docs/verifications.md` | ~45 min |
| 9 | **Rendu.** README (comment lancer, ce qui marche vraiment), démonstration enregistrée, note de cadrage publiée par lien. | Tous les éléments de la section 5 du brief sont prêts | ~45 min (+ enregistrement de Pierre) |

**Durée totale estimée :** ~8 h 15 (hors relectures et tests de Pierre).

## 3. Risques identifiés

| Risque | Conséquence | Parade |
|---|---|---|
| Une fonction utile est payante (limite à 60, droits par juré) | Contournement ou stack à revoir | Vérification en phase 0, avant tout build |
| Données des inscrits exposées par le classement public (vue partagée qui montre trop de champs, ou clé d'accès dans la page) | Coordonnées lisibles par tous, manquement au RGPD | Jamais de clé dans la page ; vue partagée limitée à prénom, initiale, rang et note, **vérifiée en navigation privée** en phase 6 |
| Un prestataire ne convient pas pour des données personnelles (pas de DPA, hébergement hors UE sans encadrement) | Outil à remplacer en cours de route | Vérification en phase 0, avant tout build |
| Quota d'automatisations Airtable atteint | E-mails simulés qui ne se déclenchent plus | Quota vérifié en phase 0, comparé au besoin |
| Hypothèses hautes non validées (date, page séparée, saisie par Anne, format de publication, règles de calcul) | Build sur des règles fausses, à reprendre | Phase 5 bloquée tant qu'elles ne sont pas validées |
| Le lien depuis le site WordPress n'est pas posé le 18/12 : le proche ne vient que le dimanche 20/12 (constaté le 15/12, validation simulée) | Page en ligne mais peu visible pendant deux jours de la période d'inscription | Mme Passion demande au proche de poser le lien dans la semaine ; secours dès le 18/12 : lien Instagram et affiche avec QR code en caisse ; note de cadrage, section 7 |

## 4. Décisions encore ouvertes
1. ~~Stack~~ : tranchée en phase 0 (DECISIONS.md).
2. ~~Hypothèses hautes de la note (section 8)~~ : validées le 2026-12-15 (validation simulée : entretien d'exercice, réponses données par Claude en jeu de rôle, `docs/brief/entretien-validation-simule-2026-12-15.md`). La phase 5 n'est plus bloquée.
3. ~~Page séparée ou intégrée~~ : page séparée acceptée le 2026-12-15, avec le nom, le logo et les couleurs de la boutique. Prérequis de la phase 3 levé.
4. À trancher en phase 4 : où le candidat voit son numéro sans e-mail réel ; comment Anne redonne une place libérée alors que Tally ferme au 60e envoi.
5. Bouton sur le site WordPress : le proche ne vient que le dimanche 20/12, après la mise en ligne du 18/12. Secours : lien sur Instagram et affiche avec QR code dès le 18.
