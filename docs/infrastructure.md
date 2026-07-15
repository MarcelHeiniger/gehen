# Infrastructure — heure-depart

> ⚠️ **SANITIZED — aucun secret ici.** Ce fichier part dans le zip remis à un externe.
> Ce projet n'a de toute façon **aucun secret** (pas de serveur, pas d'API, pas de compte).

## Stack technique
- **Langage / framework :** HTML + CSS + JavaScript vanilla, un seul fichier (`index.html`). Zéro dépendance, zéro build.
- **Base de données :** aucune — état persisté via `localStorage` du navigateur (clé `heure-depart-v2`).
- **Dépendances externes / services :** aucune.

## Où ça tourne
| Environnement | Hébergeur / serveur | URL | Notes |
|---------------|---------------------|-----|-------|
| Prod          | navigateur MacBook Air de Marcel | `file://` (bookmark local) | Marcel a bookmarké la page dans tous ses navigateurs |
| Source        | Mac mini (macmini-claude) | `~/_Business/_Projects/heure-depart/repo/index.html` | Source de vérité du code |

## Déploiement
Aucun pipeline. « Déployer » = envoyer `index.html` à Marcel par email (msmtp, expéditeur `nat@webdev4u.info`) ; il remplace le fichier bookmarké. Une nouvelle version = bump commentaire + email.

## DNS / domaines
Aucun — l'app tourne en `file://`, pas de domaine.

## CI / tests
Aucune CI. Test = ouvrir `index.html`, saisir une arrivée + un temps de travail, vérifier le calcul de départ.

## Sauvegardes / restauration
Le code vit dans `repo/` (git local sur le Mac mini) + Time Machine du Mac mini. Aucune donnée runtime à sauvegarder (localStorage côté navigateur de Marcel, jetable).
