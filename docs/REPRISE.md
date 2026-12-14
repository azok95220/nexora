# Nexora Travaux — dossier de reprise

> **Pour reprendre le travail sur n'importe quel ordinateur :** ouvre https://claude.ai/code,
> choisis le dépôt **azok95220/nexora**, puis écris : *« Lis docs/REPRISE.md et reprends là où on s'est arrêtés. »*
> Tout ce qu'il faut savoir est dans ce fichier.

Dernière mise à jour : 14 décembre 2026.

---

## 1. En une minute

- **Le site :** https://nexoratravaux.fr — site vitrine de Nexora Travaux (intermédiaire travaux à Paris et en Île-de-France : Mikhael sélectionne les artisans, négocie les prix et suit le chantier).
- **Le code :** ce dépôt GitHub `azok95220/nexora`. La branche **`main`** est ce qui est en ligne.
- **Mise en ligne :** automatique. Tout envoi sur `main` est publié en ~1 minute par GitHub Pages (gratuit, sans limite).
- **Les demandes de clients** n'arrivent pas sur le site : les formulaires ouvrent **WhatsApp** (ou SMS / e-mail) avec un message prêt à envoyer au 06 05 57 24 82.
- **État :** site terminé et optimisé (Lighthouse mobile 100/100 partout). Il reste des actions administratives (voir § 8).

---

## 2. Où se trouve quoi

| Élément | Où | Remarque |
|---|---|---|
| Code du site | GitHub `azok95220/nexora` (public) | branche `main` = en ligne |
| Hébergement | **GitHub Pages** | réglages : dépôt → Settings → Pages (source « GitHub Actions », domaine `nexoratravaux.fr`, « Imposer HTTPS » coché) |
| Publication automatique | `.github/workflows/pages.yml` | `node build.mjs` puis publication de `dist/` |
| Nom de domaine + mails | **IONOS** (my.ionos.fr) | `contact@nexoratravaux.fr` redirige vers la boîte personnelle du gérant |
| Ancien hébergeur | Netlify (projet `melodious-naiad-c8fb00`) | **abandonné** : crédits gratuits épuisés le 18/11/2026. Ne plus l'utiliser. |
| Outil d'audit légal | `.claude/skills/conformite-legale/` | skill « En règle » (aminem2001/en-regle 1.5.0, MIT) |

### Réglages DNS chez IONOS (à ne pas modifier)

| Type | Nom | Valeur |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | azok95220.github.io |
| MX, TXT spf, CNAME dmarc / dkim / autodiscover | — | **messagerie : ne jamais toucher** |

Restes de l'ancien site ChatGPT, supprimables sans risque : les 4 lignes TXT `_cf-custom-hostname…` et `_openai-site-verification…`.

⚠️ **Ne pas activer le « SSL gratuit » proposé par IONOS** : le cadenas est déjà fourni par GitHub, et IONOS risquerait de changer les DNS vers ses serveurs (site cassé).

---

## 3. Le code en bref

Site statique fait main (HTML/CSS/JS), **sans framework ni dépendance**. Node 20+ suffit.

```
build.mjs                     génère dist/ (pages, sitemap, robots, compression du CSS)
src/data.mjs                  contenus : identité légale, téléphone, métiers, zones, projets types, avant/après
src/pages.mjs                 toutes les pages (accueil, métiers, zone, devis, parrainage, légal, 404)
src/layout.mjs                en-tête, pied de page, formulaire de devis, fenêtre de devis, SEO
src/assets/css/site.css       tout le style (les couches les plus récentes sont en fin de fichier)
src/assets/js/site.js         interactions (devis, configurateur, simulateur, avant/après, animations)
src/assets/img/chantiers/     photos avant/après réelles + variantes légères (-480, -900)
src/assets/img/og-*.jpg       images d'aperçu quand on partage le lien
src/static/                   favicon, icônes, CNAME (domaine), manifeste
tools/fonts/inter-full.woff2  police complète (la version allégée est dans src/assets/fonts)
```

Commandes :

```sh
node build.mjs                                   # génère dist/
npx --yes serve@14.2.4 dist -l 4321              # aperçu sur http://localhost:4321
```

Publier = commiter puis pousser sur `main`. Le développement se fait sur la branche `claude/eager-shannon-u41ma0`, puis elle est poussée sur `main`.

---

## 4. Contenu et règles métier

- **Identité affichée :** Nexora Travaux, téléphone 06 05 57 24 82, contact@nexoratravaux.fr. Le fondateur présenté sur le site s'appelle **Mikhael** (orthographe : M-I-K-H-A-E-L).
- **Éditeur légal :** Yanis Hadjour EI (micro-entreprise), siège à l'adresse de domiciliation 59, rue de Ponthieu, Bureau 326, 75008 Paris (Source SAS / ma-domiciliation.fr, contrat du 20/11/2026). **SIRET encore manquant.**
- **8 métiers :** électricité, plomberie, menuiserie, peinture, sols, plâtrerie, carrelage, parquet.
- **Zone :** Paris et les 8 départements d'Île-de-France (75, 77, 78, 91, 92, 93, 94, 95).
- **Marge de Nexora :** environ 10 % du chantier (sert à vérifier que le parrainage reste rentable).

### Programme de parrainage (promis publiquement)

| Règle | Valeur |
|---|---|
| Chantiers 1 et 2 recommandés | **4 %** du montant HT |
| À partir du 3ᵉ chantier | **5 %** du montant HT |
| Minimum | chantier d'au moins **2 000 € HT** |
| Maximum | **2 000 €** par chantier |
| Versement | par virement, **une fois le chantier terminé et payé** par le client |

Ces valeurs sont centralisées dans `src/pages.mjs` (constante `COMMISSION`). Le simulateur les lit automatiquement.

### Photos avant / après

Ce sont de **vrais chantiers** (confirmé par le gérant). Légende : « Chantiers réalisés par notre réseau d'artisans ». Garder les originaux comme preuve.

---

## 5. Choix de design à respecter

- **Couleurs :** fond sombre unique bleu nuit, fond clair unique blanc cassé. **Bleu** = seule couleur d'accent. **Vert** = argent et contact uniquement (boutons devis / WhatsApp, pastille « Gagnez de l'argent en parrainant », montants gagnés). Rouge = erreurs de formulaire seulement.
- **Premier écran sans défiler** (titre, projets types, bouton « Faire mon devis gratuit », WhatsApp, appel), vérifié de 1920×969 à 375×553.
- **Fenêtre de devis sans défilement interne**, en 2 étapes (métiers, puis coordonnées), ouverte par tous les boutons « devis » du site.
- **Page parrainage :** le haut et le formulaire tiennent dans l'écran sur ordinateur.
- **Animations courtes** (environ 0,5 à 0,7 s), textes toujours lisibles (la scène « Sans / Avec Nexora » garde les deux phrases affichées).
- **Pied de page compact**, sans grand logo.
- **Performance :** les sections hors écran utilisent `content-visibility` ; un saut vers une ancre force le rendu complet (voir `site.js`, « Liens vers une section »).

---

## 6. Vérifications faites avant chaque publication

Pour toute modification, contrôler dans un vrai navigateur (Playwright est disponible dans les sessions Claude) :

1. Les 9 pages se chargent sans erreur JavaScript ni lien cassé, sans débordement horizontal (390 px et 1440 px).
2. Le premier écran de l'accueil tient sans défiler sur ~13 tailles d'écran.
3. La fenêtre de devis tient sans défilement interne (2 étapes, ~12 tailles).
4. Parcours devis complet jusqu'au lien WhatsApp ; formulaire de parrainage ; simulateur (ex. 30 000 € au 3ᵉ chantier = 1 500 €).
5. Les ancres (`/#faq`, `/parrainage/#simulateur`…) arrivent pile sur la section.
6. Lighthouse mobile sur le site en ligne (actuel : 100 / 100 / 100 / 100).

---

## 7. Historique résumé

| Date | Étape |
|---|---|
| 10–14/11/2026 | Reprise du site ChatGPT : refonte statique, puis refonte immersive ; mise en ligne sur Netlify et branchement du domaine IONOS |
| 15/11 | Programme de parrainage (plusieurs barèmes testés), prénom Mikhael corrigé, avant/après illustré |
| 16/11 | Optimisation (défilement fluide, mobile), devis en 2 étapes dans une fenêtre, icônes, vraies photos avant/après, barème 4 % / 5 % |
| 18/11 | Premier écran et fenêtre de devis sans défilement ; **crédits Netlify épuisés → passage à GitHub Pages** |
| 23/11 | Mentions légales et confidentialité complétées (domiciliation) |
| 27/11 | Pied de page compact, harmonisation des couleurs et tailles, animations plus rapides, simulateur repensé, performances (Lighthouse 100), images de partage, légende « chantiers réalisés » |
| 14/12 | Création de ce dossier de reprise |

Détail complet : `git log` sur la branche `main`.

---

## 8. Ce qui reste à faire

**En attente du gérant**
- [ ] **SIRET** (14 chiffres, sur l'avis de situation INSEE) → à mettre dans `src/data.mjs`, champ `legal.siret`. Obligatoire avant la promotion.
- [ ] Signer le contrat de domiciliation (vérifié : rien d'anormal ; points d'attention : résiliation seulement après transfert du siège, aucun remboursement, garder la preuve du prix payé).
- [ ] Préciser qui est « Mikhael » par rapport à l'éditeur (même personne, associé, prénom d'usage ?).

**Prochaines étapes conseillées**
- [ ] **Fiche Google Business Profile** (le plus gros levier pour la clientèle locale).
- [ ] **Google Search Console** : déclarer le site et envoyer `https://nexoratravaux.fr/sitemap.xml` (une ligne TXT à ajouter chez IONOS).
- [ ] Ajouter des **avis clients réels** (avec leur accord).
- [ ] Faire relire les règles du parrainage par un professionnel (rétrocommissions, déclaration des gains).
- [ ] Audit complet avec le skill « En règle » (dire « lance l'audit de conformité »).
- [ ] Facultatif : supprimer chez IONOS les 4 lignes TXT de l'ancien site ChatGPT.
