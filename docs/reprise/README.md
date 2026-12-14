# Reprise du travail : Nexora Travaux

Point d'entrée pour reprendre le projet depuis n'importe quel ordinateur.
Mis à jour le 14 décembre 2026.

> Ce dépôt est **public** : n'écris ici ni mot de passe, ni code de vérification, ni donnée privée.

## 1. Retrouver le projet sur un autre ordinateur

- Dépôt : https://github.com/azok95220/nexora (branche `main` = site en ligne)
- Site en ligne : https://nexoratravaux.fr
- Ce dossier : `docs/reprise/` dans le dépôt

Pour reprendre avec Claude Code (web ou app) : ouvre une session sur le dépôt `azok95220/nexora`
et colle le message de [`PROMPT_REPRISE.md`](PROMPT_REPRISE.md).

Pour travailler en local :

```sh
git clone https://github.com/azok95220/nexora.git
cd nexora
npm run preview      # génère dist/ puis sert le site sur http://localhost:4321
```

Seul Node 18 ou plus est nécessaire : il n'y a aucune dépendance à installer.

## 2. État actuel (vérifié le 14 décembre 2026)

| Élément | État |
|---|---|
| Site en ligne sur `nexoratravaux.fr` | ✅ répond normalement |
| `http://` redirigé vers `https://` | ✅ (vérifié, avec et sans `www`) |
| `www.nexoratravaux.fr` renvoie vers `nexoratravaux.fr` | ✅ |
| Publication automatique | ✅ chaque envoi sur `main` publie le site (GitHub Actions → GitHub Pages) |
| Domaine et DNS | IONOS (A vers GitHub Pages, `www` en CNAME vers `azok95220.github.io`) |
| Messagerie `contact@nexoratravaux.fr` | enregistrements MX chez IONOS, **ne pas y toucher** |
| Mentions légales et confidentialité | ✅ complétées, sauf le **numéro SIRET** (encore « [À compléter] ») |
| Légende des photos avant/après | ✅ « Chantiers réalisés par notre réseau d'artisans » |
| Programme de parrainage | ✅ en ligne |

Détails techniques (structure, commandes, réglages GitHub Pages et IONOS) : voir le [`README.md`](../../README.md) à la racine.

## 3. Historique résumé

- **14 novembre 2026** : première version du programme de parrainage.
- **16 novembre** : devis en deux étapes dans un panneau, optimisation mobile, icônes du site,
  vraies photos avant/après (salle de bain, cuisine, séjour, chambre).
- **18 novembre** : publication sur GitHub Pages avec le domaine `nexoratravaux.fr`.
- **23 novembre** : HTTPS forcé et vérifié ; mentions légales et politique de confidentialité complétées.
- **27 novembre** : harmonisation visuelle, animations plus rapides, simulateur de parrainage repensé,
  pied de page compact, images de partage, légende avant/après corrigée.
- **14 décembre** : création de ce dossier de reprise.

L'historique complet est dans les commits : https://github.com/azok95220/nexora/commits/main

## 4. Ce qu'il reste à faire (par ordre d'importance)

1. **Fiche Google (Google Business Profile)** : c'est le plus gros levier pour trouver des clients, et c'est gratuit.
   - Aller sur business.google.com, puis « Ajouter votre entreprise » : Nexora Travaux.
   - Catégorie : « Entreprise de rénovation », plus les métiers réellement exercés.
   - Pas de local qui reçoit des clients : répondre « Non » au lieu à visiter, l'adresse reste cachée.
   - Zone desservie : les villes et départements réels.
   - Site : `https://nexoratravaux.fr`.
   - Validation par Google (souvent une vidéo du véhicule, des outils ou d'un chantier) : quelques jours à deux semaines.
   - *À fournir à Claude* : les zones exactes et les services réels, pour rédiger la description de la fiche.
   - Une fois la fiche validée : ajouter sur le site un bouton « Laissez-nous un avis Google ».
2. **Google Search Console** : déclarer le site, ajouter chez IONOS l'enregistrement TXT de vérification
   donné par Google, puis envoyer le plan du site `https://nexoratravaux.fr/sitemap.xml`.
3. **SIRET** : l'ajouter aux mentions légales dès qu'il est attribué (`src/pages.mjs`, champ « [À compléter] »).
4. **Avis clients** : envoyer les retours clients (avec leur accord) pour créer une section avis.
   Aucun avis inventé.
5. **Ménage chez IONOS (facultatif)** : supprimer les enregistrements TXT `_cf-custom-hostname`
   et `_openai-site-verification`, restes de l'ancien site.

## 5. Branches

| Branche | Rôle |
|---|---|
| `main` | Site en ligne. Tout envoi publie immédiatement. |
| `claude/admiring-archimedes-xwid1m` | Branche de travail de la session qui a créé ce dossier. |
| `claude/eager-shannon-u41ma0` | Déjà fusionnée dans `main`, peut être supprimée. |
| `claude/nexoratravaux-improvements-si1f0i` | Toute première version du parrainage (14 novembre), remplacée depuis par celle de `main`. Ne pas fusionner, peut être supprimée. |

## 6. Règles à respecter

- Pas de donnée inventée (avis, notes, compteurs, chiffres) présentée comme réelle.
- Ne jamais modifier les enregistrements MX chez IONOS.
- Travailler sur une branche, puis fusionner dans `main` seulement après relecture : `main` publie le site en direct.
- Vérifier le rendu avec `npm run preview` avant de publier.

## 7. Autre projet : GoMuscu

Le dépôt privé `azok95220/gomuscu` (application Flutter et Firebase) a son propre suivi :
`CLAUDE.md`, `docs/CAHIER_DES_CHARGES_GOMUSCU.md` (journal en section 15) et les branches `docs/reprise-session-*`.
Ne jamais lancer `firebase deploy` ni `tool/seed_test_accounts.mjs` depuis une session Claude.

Pour faire travailler Claude sur les fichiers du Mac : le dossier « go muscu » de l'ordinateur « Mikharma »
n'était pas proposé aux sessions cloud le 14 décembre. Le plus simple est d'ouvrir une session Claude Code
directement sur le Mac, dans l'app Claude, sur ce dossier.
