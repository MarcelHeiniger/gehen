# heure-depart

Mini-app perso : entrer l'heure d'arrivée + le temps de travail (+ pause) → affiche l'heure de départ. Un seul fichier HTML, aucune dépendance.

**Lire d'abord [`PROJECT.md`](PROJECT.md)** (idée, infra, status, todo, DoD).

## Structure

```
index.html          → toute l'app (HTML + CSS + JS inline)
Heure de départ.app → wrapper macOS optionnel (ouvre index.html dans le navigateur)
docs/               → PROJECT docs (idea, infrastructure, status, todo, DoD, decisions)
```

## Dev

```sh
open index.html     # c'est tout — pas d'install, pas de build
```

Édition : tout est dans `index.html`. Bumper le commentaire de version (`KEY`/en-tête) si le comportement change ; changer la clé `localStorage` (`heure-depart-vN`) casse volontairement la mémoire pour appliquer un nouveau défaut.

## Déploiement

Pas de pipeline. Envoyer `index.html` à Marcel par email ; il l'a bookmarké dans ses navigateurs et remplace le fichier local. Voir [`docs/infrastructure.md`](docs/infrastructure.md).
