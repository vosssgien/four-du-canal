# Journal des décisions

Chaque choix structurant est noté ici, du plus récent au plus ancien.
On ne supprime pas une décision : si elle change, on en ajoute une nouvelle qui la remplace.

## Modèle

### AAAA-MM-JJ — Titre de la décision
- **Contexte :** quel problème ou besoin
- **Décision :** ce qui a été choisi
- **Alternatives écartées :** et pourquoi
- **Conséquences :** ce que ça implique pour la suite

---

### 2026-12-14 — Livrables du projet
- **Contexte :** question posée à la création du projet (« Veux-tu qu'on rédige les livrables du projet ? »).
- **Décision :** seulement la note de cadrage (méthode Uncode, template Notion). Les autres livrables ne sont pas à reproposer.
- **Alternatives écartées :** jeu complet de livrables (vision/roadmap, architecture…) : non demandé pour cet exercice.
- **Conséquences :** le plan s'appuie sur la note de cadrage, qui sert aussi de rendu « note de cadrage » exigé par le brief.

### 2026-12-14 — Cadrage : niveau 3, no-code total, page séparée, e-mails simulés
- **Contexte :** note de cadrage rédigée avec Pierre (Notion, version 0.1).
- **Décision :** niveau 3 du brief ; e-mails de confirmation et de rappel en mode simulé (sans envoi réel) ; page du concours séparée, reliée au site WordPress par un lien (proposé, à valider par la cliente, qui préférait une page sur son site) ; recommandation no-code total ; classement publié en prénom + initiale ; ex-aequo départagés par la note d'originalité (hypothèse à valider).
- **Alternatives écartées :** niveau 2 sans e-mails (la cliente les a demandés) ; envoi réel (délivrabilité et délai d'une semaine) ; page intégrée à WordPress (responsable du site non identifié, délai) ; code sur mesure (budget, absence de technicien).
- **Conséquences :** le choix de l'outil se fait dans le plan ; les hypothèses hautes de la section 8 conditionnent la mise en ligne.

### 2026-12-14 — Stack technique (phase 0) : Cloudflare Pages + Tally + Airtable gratuits
- **Contexte :** six vérifications de la phase 0, sur les sites officiels (lecture par deux agents, points décisifs contrôlés par l'orchestrateur dans le navigateur).
- **Résultats :**
  1. Tally ferme un formulaire à un nombre de réponses : oui, gratuit (« Close forms on limit or date », https://tally.so/pricing, contrôlé).
  2. Tally vers Airtable : oui, gratuit (« Airtable integration », https://tally.so/pricing, contrôlé). Gratuit aussi : « Prevent duplicate submissions », « Password protect forms ».
  3. Droits par juré dans Airtable gratuit : non. Le filtre « current user » n'est pas un contrôle d'accès ; la visibilité par champ est réservée à Business (https://support.airtable.com/articles/2193541120-interface-designer-permissions, rapport d'agent).
  4. Vue publique partagée : disponible en gratuit (absente des fonctions non prises en charge ; « Restricted share links » réservés à Team, https://support.airtable.com/articles/2277136852-airtable-plans-overview, contrôlé). Comportement des champs masqués non documenté : à vérifier en navigation privée en phase 6.
  5. Airtable gratuit : 1000 lignes par base, 5 éditeurs, « 100 automation runs per workspace per month » (même page, contrôlé). Besoin : environ 120 e-mails simulés plus les tests : insuffisant.
  6. Données personnelles : Tally, DPA disponible, données « stored in Europe » (https://tally.so/help/gdpr). Cloudflare, DPA avec Data Privacy Framework et clauses contractuelles types (https://www.cloudflare.com/cloudflare-customer-dpa/). Airtable, DPA avec clauses contractuelles types, données hébergées aux États-Unis, résidence UE réservée à l'offre Enterprise (https://www.airtable.com/company/dpa, https://www.airtable.com/company/data-residency-faqs). Contrôlé par l'orchestrateur le 2026-12-14 : Tally « stored in Europe » et « We have a DPA available » ; DPA Airtable du 8 septembre 2026 avec « EU SCCs » ; Airtable héberge aux États-Unis par défaut (« In addition to the United States (US) », résidence UE en option).
- **Décision :** page statique sur Cloudflare Pages ; inscription par Tally (limite 60, anti-doublons) ; notation par un formulaire Tally par juré protégé par mot de passe (les jurés n'ouvrent pas Airtable) ; registre, classement et vue publique dans Airtable gratuit ; e-mails simulés par champs calculés (formules), sans automatisation. Hébergement Airtable aux États-Unis accepté pour l'exercice et annoncé aux inscrits (transfert encadré par clauses contractuelles types).
- **Alternatives écartées :** interfaces Airtable pour les jurés (pas d'isolation en gratuit) ; automatisations Airtable pour les e-mails (quota) ; outil hébergé en UE (Grist, Baserow) : non vérifié, demanderait de refaire la phase 0, écarté par Pierre.
- **Conséquences :** volume prévu 240 lignes sur 1000 (60 inscrits + 180 fiches de notes) ; 3 éditeurs sur 5 ; texte RGPD à mentionner le transfert vers les États-Unis (phase 2). La note de cadrage n'est pas réécrite pour suivre ce choix d'outil.

### 2026-12-15 — Réponses de la cliente (validation simulée)
- **Contexte :** entretien de validation mené par Pierre, réponses données par Claude en jeu de rôle (`docs/brief/entretien-validation-simule-2026-12-15.md`).
- **Décisions :** page séparée avec l'identité de la boutique ; créations apportées, notées à l'aveugle par numéro attribué dès l'inscription (jamais réattribué) ; mêmes poids, moyenne des 9 notes, égalité départagée par l'originalité puis ex aequo ; une catégorie ; périmètre = le département ; accord de publication et accord photo facultatifs (numéro à la place du nom sans accord) ; code postal facultatif ; pas de liste d'attente, mais place libérée redonnée à la main par Anne ; e-mails simulés ; contact données = propriétaire, adresse fictive en `.example`.
- **Conséquences :** deux points de conception pour la phase 4 (numéro visible sans e-mail, place redonnée malgré la fermeture Tally au 60e envoi) ; risque de calendrier sur le bouton du site (secours Instagram + affiche QR).
