# 03 — À faire

Classé du plus urgent au moins urgent. Cocher au fur et à mesure.

## Urgent : légal et cohérence

- [ ] **Renseigner le SIRET** dans `src/data.mjs` (`site.legal.siret`) dès réception, puis relancer `node build.mjs` et publier. Tant qu'il est vide, la mention « [À compléter : numéro SIRET] » apparaît en jaune sur la page Mentions légales.
- [ ] **Clarifier le nom affiché.** Le site présente « Mikhael » comme fondateur, alors que l'éditeur légal est l'entrepreneur individuel inscrit dans `src/data.mjs`. Vérifier que c'est voulu (même personne sous un autre prénom, associé…) et que tout reste cohérent et exact, sur le site comme dans les contrats.
- [ ] **Aligner les contrats et le tableau de suivi sur la grille actuelle du site.** Ils datent du 16 novembre et prévoient 3 % puis 4 % et un plafond de 1 500 €, alors que le site affiche 4 % puis 5 % et un plafond de 2 000 €. Ils écrivent aussi « Mickaël » au lieu de « Mikhael ». Liens dans [04-documents-et-liens.md](04-documents-et-liens.md).
- [ ] **Faire relire les deux contrats** (artisan partenaire, apporteur d'affaires) par un avocat ou un expert-comptable avant toute signature.
- [ ] **Vérifier la rentabilité du parrainage** : avec une commission artisan de 10 %, une prime de 5 % laisse 50 % de la commission à Nexora. Négocier au moins 12 à 15 % auprès des artisans, ou revoir la grille.
- [ ] **Signer un contrat avec chaque artisan** comprenant la clause de non-contournement (24 mois), avant de lui envoyer des clients.
- [ ] **Assurance responsabilité civile professionnelle** pour Nexora.

## Parrainage : règles de protection à reprendre

La branche de travail contient des règles anti-abus qui n'ont pas été reprises dans la version en ligne (commits `ebcf8c3` et `ba464c9`) :

- un seul parrain par client : le premier enregistré l'emporte ;
- pas d'auto-parrainage, ni pour soi ni pour quelqu'un de son foyer ;
- un projet découpé en plusieurs devis compte comme un seul ;
- prime ajustée en cas d'annulation ou de remboursement ;
- syndics, architectes et maîtres d'œuvre exclus, car il leur est interdit de toucher une commission ;
- pas de spam ni de publicité au nom de Nexora, un seul niveau de parrainage ;
- SIRET exigé au-delà de 3 primes par an ; client informé qu'il a été recommandé.

- [ ] Ajouter ces conditions à la page `/parrainage/`, sous forme d'un bloc « Conditions du programme ». La FAQ actuelle en couvre une partie.

## Pour obtenir plus de devis

- [ ] Créer la fiche **Google Business Profile** (gratuite). C'est le levier le plus fort pour être trouvé localement.
- [ ] Déclarer le site dans **Google Search Console** et y envoyer `https://nexoratravaux.fr/sitemap.xml`.
- [ ] Passer sur **WhatsApp Business** : message d'accueil automatique, étiquettes (nouveau, visite, devis, signé), réponses rapides.
- [ ] Récolter des **avis clients** dès les premiers chantiers, puis ajouter une section « Avis » sur le site.
- [ ] Ajouter de nouveaux avant/après réels au fil des chantiers (`src/assets/img/chantiers/` + `transformations` dans `src/data.mjs`).

## Plus tard

- [ ] Statistiques de visite sans cookie (outil respectueux de la vie privée).
- [ ] Articles de conseil (prix d'une salle de bain à Paris, rénovation électrique avant une vente…).
- [ ] Page « Devenir artisan partenaire ».
- [ ] Logo plus distinctif que le « N ».
