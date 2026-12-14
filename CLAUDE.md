# Instructions pour Claude — Nexora Travaux

Réponds toujours en français, simplement : le gérant n'est pas développeur et travaille souvent sur iPad ou téléphone.

**Avant toute chose, lis `docs/REPRISE.md`** : état du site, hébergement, DNS, règles métier, choix de design et liste des choses à faire.

## Règles
1. `main` = site en ligne. Tout envoi sur `main` est publié automatiquement par GitHub Pages en ~1 minute. Ne pousser sur `main` qu'après vérification dans un navigateur (voir § 6 de `docs/REPRISE.md`).
2. Ne jamais inventer d'information légale (SIRET, adresse, avis, chiffres) : laisser un marqueur `[À compléter : …]`.
3. Ne jamais publier l'adresse personnelle du gérant : seule l'adresse de domiciliation est publique.
4. Ne pas modifier les règles du parrainage (constante `COMMISSION` dans `src/pages.mjs`) sans accord explicite : ce sont des promesses publiques.
5. Respecter la palette (bleu = accent, vert = argent et contact) et les contraintes « premier écran sans défiler » et « fenêtre de devis sans défilement ».
6. Ne pas réactiver Netlify, ni conseiller l'hébergement ou le « SSL gratuit » d'IONOS.
7. Mettre à jour `docs/REPRISE.md` (§ 7 historique, § 8 à faire) après chaque lot de modifications.
