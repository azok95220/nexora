# Dossier de reprise — Nexora Travaux

Ce dossier permet de reprendre le travail sur **nexoratravaux.fr** depuis n'importe quel ordinateur, avec ou sans Claude.
Dernière mise à jour : 14 décembre 2026.

## Par où commencer

| Je veux… | Lire |
| --- | --- |
| Comprendre où en est le site | [01-etat-du-site.md](01-etat-du-site.md) |
| Savoir pourquoi les choses sont comme elles sont | [02-decisions.md](02-decisions.md) |
| Savoir quoi faire ensuite | [03-a-faire.md](03-a-faire.md) |
| Retrouver les contrats, le tableau de suivi et les liens | [04-documents-et-liens.md](04-documents-et-liens.md) |
| Voir l'historique des changements | [05-historique.md](05-historique.md) |
| Relancer Claude au bon endroit | [06-relancer-claude.md](06-relancer-claude.md) |

## En 30 secondes

- **Le site** : site vitrine statique (HTML/CSS/JS, sans framework), 15 pages, généré par `node build.mjs`.
- **En ligne** : publié automatiquement sur **GitHub Pages** à chaque envoi sur la branche `main`, sous le domaine `nexoratravaux.fr` (domaine et messagerie chez **IONOS**).
- **Le but** : obtenir des demandes de devis par **WhatsApp**, être bien classé sur Google en Île-de-France, et faire connaître le **parrainage**.
- **Le modèle** : Nexora met les clients en relation avec des artisans partenaires, négocie et suit le chantier. Nexora est payé par une commission versée par l'artisan ; le devis est gratuit pour le client.

## Récupérer le projet sur un autre ordinateur

```sh
git clone https://github.com/azok95220/nexora.git
cd nexora
node build.mjs          # génère le site dans dist/
npm run preview         # le sert sur http://localhost:4321
```

Il faut seulement **Node.js** (version 18 ou plus). Aucune dépendance à installer.

Le site en ligne correspond toujours à la branche **`main`**. La branche de travail `claude/nexoratravaux-improvements-si1f0i` contient en plus ce dossier de reprise.
