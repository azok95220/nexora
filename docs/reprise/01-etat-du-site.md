# 01 — État du site (au 14 décembre 2026)

Le site est en ligne sur nexoratravaux.fr et reflète la branche `main` (dernier changement : 27 novembre 2026).

## Pages

| Page | Adresse | Rôle |
| --- | --- | --- |
| Accueil | `/` | Présentation, avant/après, mot du fondateur, configurateur de projet, méthode, zone, FAQ, formulaire de devis |
| 8 pages métiers | `/metiers/<metier>/` | Électricité, plomberie, menuiserie, peinture, sols, plâtrerie, carrelage, parquet : travaux possibles, conseils, FAQ |
| Zone d'intervention | `/zone-intervention/` | Paris et les 7 autres départements d'Île-de-France |
| Devis | `/devis/` | Formulaire seul (aussi ouvert en panneau depuis toutes les pages) |
| Parrainage | `/parrainage/` | Programme « Gagnez de l'argent en parrainant », simulateur de gains |
| Mentions légales | `/mentions-legales/` | Éditeur, hébergeur, domaine (SIRET encore manquant) |
| Confidentialité | `/confidentialite/` | Données du devis et du parrainage, droits, absence de cookies |
| Page introuvable | `404.html` | |

`sitemap.xml` et `robots.txt` sont générés automatiquement.

## Ce que le site fait

- **Devis en 2 étapes** (métiers ou projet type, puis coordonnées), qui ouvre **WhatsApp** avec un message pré-rempli. Options SMS (sur téléphone) et e-mail. Aucune donnée n'est stockée par le site.
- **Contact rapide** : barre « Appeler / WhatsApp » sur mobile, bouton WhatsApp flottant sur ordinateur.
- **Expérience immersive** : photo plein écran animée, scène « Sans Nexora / Avec Nexora », avant/après avec de vraies photos de chantiers (curseur), conversation WhatsApp animée, configurateur de projet, test de zone par code postal.
- **Référencement** : titres et descriptions par page, données structurées (entreprise, services, FAQ, fil d'Ariane), plan du site, images optimisées, police allégée.
- **Accessibilité** : le site reste lisible sans JavaScript, et les animations sont coupées si l'utilisateur a demandé à réduire les animations.

## Coordonnées affichées

- Téléphone et WhatsApp : 06 05 57 24 82
- E-mail : contact@nexoratravaux.fr (boîte IONOS)
- Zone : Paris et toute l'Île-de-France (75, 77, 78, 91, 92, 93, 94, 95)

## Parrainage tel qu'affiché sur le site

- **4 %** du montant HT pour les 2 premiers chantiers recommandés, puis **5 %** dès le 3ᵉ.
- Chantiers d'au moins **2 000 € HT**, prime plafonnée à **2 000 €** par chantier.
- Versée par virement une fois le chantier terminé et entièrement payé.
- Le parrain transmet le contact d'une personne **d'accord pour être appelée**.

⚠️ Les contrats et le tableau de suivi préparés le 16 novembre utilisent encore l'ancienne grille (3 % puis 4 %, plafond 1 500 €). Voir [03-a-faire.md](03-a-faire.md).

## Organisation du code

```
build.mjs              génère le site dans dist/ (aucune dépendance)
src/data.mjs           contenus : téléphone, e-mail, identité légale, métiers, zones, projets types
src/pages.mjs          toutes les pages
src/layout.mjs         en-tête, pied de page, formulaire, SEO commun
src/assets/css/        styles
src/assets/js/         animations, formulaire, parrainage
src/assets/img/        photo d'accueil, photos avant/après (chantiers/), images de partage
src/assets/fonts/      police Inter allégée (voir README principal pour la régénérer)
src/static/            favicon, icônes, CNAME, manifeste, _headers (Netlify)
.github/workflows/     publication automatique sur GitHub Pages
.claude/skills/        skill de conformité légale « En règle »
```

Pour changer un texte simple (téléphone, e-mail, métiers, zones, identité légale), modifier **`src/data.mjs`** puis relancer `node build.mjs`.

## Mise en ligne

- Chaque envoi sur `main` lance `.github/workflows/pages.yml`, qui génère le site puis le publie sur GitHub Pages.
- DNS chez IONOS : `@` en A vers les 4 adresses GitHub Pages, et `www` en CNAME vers `azok95220.github.io`. Le détail est dans le README principal.
- **Ne jamais toucher aux enregistrements MX chez IONOS** : ils font fonctionner la boîte mail.
- Netlify n'est plus utilisé : ses crédits gratuits sont épuisés. `netlify.toml` et `_headers` ne servent que pour un éventuel retour sur Netlify.
