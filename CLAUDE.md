# CLAUDE.md — gehen (repo)

**Lis d'abord `PROJECT.md`** (point d'entrée : idée, infra, status, todo, DoD),
puis `docs/status.md` avant toute action sur ce projet.

## Quoi

Mini-app perso de Marcel : entrer heure d'arrivée + temps de travail (+ pause) → affiche l'heure de départ. Un seul fichier `index.html`, vanilla, zéro dépendance, tourne en `file://`.

## Dev / build

`open index.html`. Aucune install, aucun build, aucun test automatisé. Vérifier en runtime dans le navigateur.

## Déploiement

Email du fichier à Marcel (msmtp, `nat@webdev4u.info`) ; il l'a bookmarké dans ses navigateurs.

## Conventions

- **Format du temps de travail = switch explicite** (h:mm ⇄ décimal), depuis v1.3. En mode **h:mm** (défaut), « 5:36 » / « 5,36 » = 5 h 36. En mode **décimal**, « 5,6 » = 5,6 h. Le switch convertit la valeur en préservant la durée réelle. Ne PAS revenir à l'auto-détection par ponctuation (ambiguë — cf. `docs/decisions/0002`).
- **Pause** : box minutes = source de vérité du calcul ; la plage « de → à » ne fait que remplir cette box (et la verrouille tant qu'elle est renseignée).
- **Versioning** : bumper le commentaire de version dans `index.html` à chaque changement de comportement. Changer la clé `localStorage` (`gehen-vN`) uniquement quand on veut forcer un nouveau défaut chez Marcel.
- **localStorage** : la persistance vit côté navigateur de Marcel — ne jamais supposer un état serveur.
- Pas de dépendance, pas de framework, pas de build : garder le fichier unique et autonome.
- **Commentaires du code en anglais** (dev language ; repo public partagé à GEWA, doit rester lisible par un dev junior). Les docs projet (`docs/`, `PROJECT.md`) restent en français.
