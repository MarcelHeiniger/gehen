# CLAUDE.md — heure-depart (repo)

**Lis d'abord `PROJECT.md`** (point d'entrée : idée, infra, status, todo, DoD),
puis `docs/status.md` avant toute action sur ce projet.

## Quoi

Mini-app perso de Marcel : entrer heure d'arrivée + temps de travail (+ pause) → affiche l'heure de départ. Un seul fichier `index.html`, vanilla, zéro dépendance, tourne en `file://`.

## Dev / build

`open index.html`. Aucune install, aucun build, aucun test automatisé. Vérifier en runtime dans le navigateur.

## Déploiement

Email du fichier à Marcel (msmtp, `nat@webdev4u.info`) ; il l'a bookmarké dans ses navigateurs.

## Conventions

- **Temps de travail décimal** : « 5,36 » = 5,36 h (= 5 h 22), **jamais** 5 h 36. Le format h:mm s'écrit avec « : » (5:36).
- **Versioning** : bumper le commentaire de version dans `index.html` à chaque changement de comportement. Changer la clé `localStorage` (`heure-depart-vN`) uniquement quand on veut forcer un nouveau défaut chez Marcel.
- **localStorage** : la persistance vit côté navigateur de Marcel — ne jamais supposer un état serveur.
- Pas de dépendance, pas de framework, pas de build : garder le fichier unique et autonome.
