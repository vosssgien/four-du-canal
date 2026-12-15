# Textes de la page et des formulaires (phase 2)

État : **validé par Pierre le 2026-12-14, mis à jour le 2026-12-15** avec les réponses de l'entretien de validation (validation simulée : `docs/brief/entretien-validation-simule-2026-12-15.md`).

Sources : entretien simulé du 14/12, entretien de validation simulé du 15/12, note de cadrage (Notion). Ce qui reste inconnu est marqué **[À CONFIRMER]** et reste visible dans la page tant que ce n'est pas levé. Ce qui dépend d'un choix de conception est marqué **[À DÉCIDER : phase 4]**.

Ton : direct et chaleureux, tutoiement (cible : les jeunes du quartier).

---

## 1. Bandeau d'exercice (tout en haut)

> Exercice de formation (Uncode School). La pâtisserie Le Four du Canal, le concours, l'adresse et les personnes sont fictifs. Aucune inscription n'est réelle.

## 2. En-tête

**Titre :** Le grand concours de pâtisserie amateur du Four du Canal

**Accroche :** Tu fais des gâteaux qui rendent tout le monde heureux ? Viens le prouver à nos pâtissiers.

**Infos clés (sous l'accroche) :**
- Samedi 2 janvier 2027, de 9 h à 12 h 30
- Au Four du Canal, 14 quai du Canal
- Gratuit, 60 places

**Bouton :** Je m'inscris (descend jusqu'au formulaire)

## 3. Le concours en bref

Le Four du Canal organise son premier concours amateur. L'idée est simple : tu prépares ta meilleure création chez toi, tu l'apportes le matin, notre jury la goûte, et les trois premiers repartent avec un lot.

Pas de recette imposée. Classique, revisitée ou complètement folle : c'est toi qui choisis.

**Ce que tu apportes :**
- une seule création, assez grande pour que trois personnes la goûtent ;
- la liste de ses ingrédients sur un papier, pour les allergies (fruits à coque surtout) ;
- ton numéro de candidat, écrit sur une étiquette, **sans ton nom** : le jury note à l'aveugle.

Nous n'avons pas de place au frais pour les créations. Si la tienne craint la chaleur, transporte-la au frais : elle sera goûtée dans la matinée.

## 4. Qui peut participer ?

- Tu as 18 ans ou plus.
- Tu habites le département.
- Tu n'es pas pâtissier ou pâtissière de métier.

L'inscription est gratuite. Les places sont limitées à 60, à cause de la taille de notre fournil. Le formulaire se ferme dès que les 60 places sont prises.

Tu peux aussi t'inscrire en boutique ou par téléphone : c'est la même liste.

## 5. Comment se passe la matinée ?

1. **9 h** : accueil des candidats par la porte du fournil (pas par la boutique). Tu poses ta création sur la table avec ton numéro.
2. Le jury passe devant chaque création, goûte et note.
3. **Vers midi** : annonce du classement et remise des lots, dans la boutique et sur le quai. Tes proches sont les bienvenus, un café est offert.

Le matin, le fournil est réservé aux candidats et au jury. Le public ne goûte pas les créations.

## 6. Le jury et les critères

Trois personnes notent chaque création : Mme Passion, la propriétaire, et deux pâtissiers de l'équipe. Elles ne voient que ton numéro, pas ton nom.

Chaque juré donne trois notes sur 10, qui comptent autant l'une que l'autre :
- **le goût** ;
- **l'aspect visuel** ;
- **l'originalité**.

Ta note finale est la moyenne des neuf notes. En cas d'égalité, la note d'originalité départage. Si l'égalité reste, les candidats sont ex aequo et partagent le lot.

## 7. Les prix

- **1er** : une matinée au fournil avec notre équipe, un bon d'achat de 50 € et ta création vendue une semaine en boutique, avec ton prénom sur l'étiquette (si tu es d'accord).
- **2e** : un bon d'achat de 30 €.
- **3e** : un bon d'achat de 20 €.

Et chaque candidat repart avec une viennoiserie.

## 8. Le classement

Le classement est publié sur cette page et affiché en boutique après la validation de Mme Passion. Il montre ton prénom et l'initiale de ton nom, avec ton rang et ta note. Si tu ne veux pas que ton nom apparaisse, tu figures sous ton numéro de candidat.

Une fois publié, il n'est plus modifié, sauf erreur évidente. En cas de contestation, c'est Mme Passion qui tranche.

## 9. Formulaire d'inscription (Tally)

**Titre :** Inscris-toi

| Champ | Type | Obligatoire | Aide ou message d'erreur |
|---|---|---|---|
| Prénom | texte | oui | « Indique ton prénom. » |
| Nom | texte | oui | « Indique ton nom. » |
| E-mail | e-mail | oui | « Indique une adresse e-mail valide, par exemple prenom@exemple.fr. » Sert à te confirmer l'inscription et à te rappeler le concours la veille. |
| Téléphone | téléphone | oui | « Indique un numéro de téléphone, par exemple 06 12 34 56 78. » Sert seulement à te joindre en cas d'imprévu le jour du concours. |
| Code postal | texte (5 chiffres) | non | « Facultatif. Nous aide à savoir si le concours touche le quartier. » |
| Comment as-tu connu Le Four du Canal ? | choix unique | oui | Choix : Je suis déjà client ou cliente / Par le bouche-à-oreille / Par Internet ou les réseaux sociaux / En passant devant la boutique / Je ne connaissais pas la boutique avant ce concours |
| Je certifie avoir 18 ans ou plus. | case à cocher | oui | « Le concours est réservé aux personnes majeures. » |
| Je certifie habiter le département et ne pas être pâtissier ou pâtissière de métier. | case à cocher | oui | « Ces conditions sont obligatoires pour participer. » |
| J'accepte que mon prénom et l'initiale de mon nom apparaissent dans le classement publié sur le site et en boutique. | case à cocher | non | « Sans cet accord, tu apparais sous ton numéro de candidat. » |
| J'accepte d'être pris ou prise en photo le jour du concours, et que la boutique publie ces photos (vitrine, réseaux). | case à cocher | non | « Sans cet accord, seule ta création est photographiée. » |
| J'ai lu comment mes données sont utilisées (lien vers la section 11). | case à cocher | oui | |

**Bouton d'envoi :** Valider mon inscription

**Formulaire complet (60 inscrits) :**
> Les 60 places sont prises. Merci pour ton intérêt ! Une place peut se libérer : demande en boutique. Et viens encourager les candidats vers midi, le 2 janvier, pour l'annonce des résultats.

**Inscription déjà faite avec cet e-mail :**
> Tu es déjà inscrit ou inscrite avec cette adresse e-mail.

## 10. Écran de confirmation

> **C'est noté, ton inscription est enregistrée !**
> Ton numéro de candidat : **[À DÉCIDER : phase 4, où et comment le candidat obtient son numéro sans e-mail réel]**
> Tu vas recevoir un e-mail de confirmation (simulé dans cet exercice : aucun e-mail n'est réellement envoyé).
> Rendez-vous le samedi 2 janvier à 9 h, 14 quai du Canal, par la porte du fournil.

## 11. Tes données (information RGPD, sous le formulaire)

> **Qui est responsable ?** Le Four du Canal, représenté par sa propriétaire, 14 quai du Canal, contact@le-four-du-canal.example (adresse fictive, exercice).
> **Pourquoi ?** Pour gérer ton inscription au concours, te confirmer ta place, te rappeler la date la veille, te joindre en cas d'imprévu et publier le classement (prénom et initiale du nom, seulement avec ton accord). Le code postal, facultatif, sert à savoir d'où viennent les participants. Les photos ne sont publiées qu'avec ton accord. Tes données ne servent à rien d'autre : pas de publicité sans ton accord séparé.
> **Qui les voit ?** Seulement l'équipe de la boutique qui organise le concours. Jamais les autres candidats ni le public.
> **Où sont-elles ?** Le formulaire est géré par Tally (données stockées en Europe). La liste des inscrits est gérée par Airtable, dont les données sont **hébergées aux États-Unis**. Ce transfert est encadré par les clauses contractuelles types de la Commission européenne.
> **Combien de temps ?** Elles sont supprimées 3 mois après le concours **[À CONFIRMER : durée proposée, non validée]**.
> **Tes droits :** tu peux demander à consulter, corriger ou supprimer tes données, ou retirer tes accords (classement, photos), en écrivant à contact@le-four-du-canal.example. Nous te répondons sous un mois. Tu peux aussi saisir la CNIL (cnil.fr).

## 12. Formulaire de notation des jurés (Tally, un par juré, protégé par mot de passe)

**Titre :** Notation : [nom du juré]

| Champ | Type | Obligatoire | Aide |
|---|---|---|---|
| Numéro du candidat | nombre (1 à 60, ou plus si des places sont redonnées) | oui | « Le numéro est sur l'étiquette de la création. » |
| Goût | note de 0 à 10 | oui | |
| Aspect visuel | note de 0 à 10 | oui | |
| Originalité | note de 0 à 10 | oui | |

**Bouton :** Enregistrer ma note
**Confirmation :** « Note enregistrée. Tu ne verras pas les notes des autres jurés avant la clôture. »

## 13. E-mails simulés (aucun envoi réel)

**E-mail de confirmation**
- Déclencheur : inscription enregistrée.
- Destinataire : l'adresse e-mail de l'inscrit.
- Objet : Ton inscription au concours du Four du Canal est confirmée
- Texte :
> Bonjour [Prénom],
> C'est confirmé : tu participes au concours de pâtisserie amateur du Four du Canal, le samedi 2 janvier 2027 à 9 h, 14 quai du Canal (entrée par la porte du fournil).
> Ton numéro de candidat : [Numéro]. Écris-le sur l'étiquette de ta création, sans ton nom.
> N'oublie pas la liste des ingrédients.
> Un empêchement ? Préviens-nous en répondant à cet e-mail, pour libérer ta place.
> À très vite,
> L'équipe du Four du Canal

**E-mail de rappel**
- Déclencheur : la veille du concours, le 1er janvier 2027.
- Destinataire : chaque inscrit.
- Objet : C'est demain ! Le concours du Four du Canal
- Texte :
> Bonjour [Prénom],
> Petit rappel : le concours, c'est demain à 9 h, 14 quai du Canal, par la porte du fournil.
> Ton numéro : [Numéro]. Pense à l'étiquette et à la liste des ingrédients.
> On a hâte de goûter ta création !
> L'équipe du Four du Canal

## 14. Pied de page

- Le Four du Canal, pâtisserie indépendante, 14 quai du Canal (adresse fictive)
- Lien : retour au site de la boutique **[À CONFIRMER : adresse du site WordPress]**
- Mentions légales · Données personnelles · Accessibilité (pages fictives, exercice)

---

## Reste à lever
1. Durée de conservation de 3 mois (proposée, non posée à la cliente).
2. Adresse du site WordPress.
3. **[Phase 4]** Où le candidat voit son numéro sans e-mail réel.
4. **[Phase 4]** Comment Anne redonne une place libérée alors que Tally ferme au 60e envoi.
