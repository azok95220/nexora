# 06 — Relancer Claude au bon endroit

## Dans une session cloud (claude.ai/code), depuis n'importe quel ordinateur

1. Ouvrir claude.ai/code et démarrer une nouvelle session.
2. Choisir le dépôt **`azok95220/nexora`** et l'environnement **« Nexora »**.
3. Coller le message ci-dessous.

## Sur un ordinateur avec Claude Code

```sh
git clone https://github.com/azok95220/nexora.git
cd nexora
claude
```

Puis coller le même message.

## Message à coller

```
Je reprends le travail sur mon site nexoratravaux.fr (dépôt azok95220/nexora).
Lis d'abord tout le dossier docs/reprise/ : état du site, décisions, liste à faire, documents et historique.
Le site en ligne correspond à la branche main, publiée sur GitHub Pages à chaque envoi.
Réponds en français, avec des mots simples.
Avant de pousser sur main, demande-moi mon accord, car cela met le site en ligne.
Commence par me résumer en 5 lignes où on en est et me proposer les 3 prochaines actions de docs/reprise/03-a-faire.md.
```

## Règles à garder

- Le site en ligne correspond à `main` : un envoi sur `main` le publie immédiatement.
- Aucun faux avis, aucun faux chiffre, aucune fausse photo.
- Ne jamais modifier les lignes MX chez IONOS.
- Tenir ce dossier à jour après chaque série de changements (état, décisions, à faire, historique).
